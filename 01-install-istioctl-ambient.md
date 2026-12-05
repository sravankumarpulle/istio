# Istio Certified Associate (ICA) Lab: Ambient Mode with `istioctl`

**Course reference:** KodeKloud, *Prep Course - Istio Certified Associate (ICA) Certification*, instructor Anthony.  
**Scope:** Sidecar vs ambient, installation, L4 traffic through ztunnel, Gateway API, waypoint L7 proxy, and cleanup.  
**Environment:** Linux/macOS shell with access to a disposable Kubernetes cluster (kind, AKS, EKS, etc.).

> **Lab caution:** This walkthrough labels the `default` namespace and changes mesh configuration. Use a test cluster, not a shared production namespace. The commands below are a learning adaptation, not a transcript of the course.

## 1. Ambient mode vs sidecar mode

Istio is a service mesh that adds traffic management, identity, security, and observability without requiring each application to implement those features.

| Topic | Sidecar mode | Ambient mode |
| --- | --- | --- |
| Proxy placement | Envoy sidecar in each application pod | Shared `ztunnel` on each node; optional Envoy waypoint for L7 |
| L4 security | Sidecar Envoy | `ztunnel` (mTLS, workload identity, L4 policy and telemetry) |
| L7 traffic features | Available through Envoy sidecars | Require a waypoint proxy for the relevant destination workloads/services |
| Application pod containers | Usually app + `istio-proxy` | App only, no injected sidecar |
| Onboarding | Injection plus pod recreation typically needed | Label namespace/pod; no application restart normally needed |
| Operational trade-off | Per-pod proxy resource and lifecycle overhead | Lower per-pod overhead, but separate ztunnel and waypoint management |

**Architecture in words**

- **Sidecar:** Application pod → its Envoy sidecar → destination's Envoy sidecar → destination application.
- **Ambient L4:** Application pod → node's `ztunnel` → destination node's `ztunnel` → destination pod (mesh-to-mesh traffic).
- **Ambient L7:** Source → `ztunnel` → destination's **waypoint** (Envoy L7 processing) → destination workload, with ztunnel participating in secure transport.

**Key components:** `istiod` is the control plane; `istio-cni-node` configures transparent traffic redirection; `ztunnel` is the node-level L4 proxy; a **waypoint** is an optional destination-oriented L7 Envoy proxy. Installing a waypoint alone does **not** automatically direct all traffic through it. A workload or namespace must opt in to using it.

## 2. Prerequisites

```bash
kubectl version --client
kubectl config current-context
kubectl get nodes -o wide
kubectl auth can-i create daemonsets -n istio-system
```

You need a supported Kubernetes version, `kubectl`, `curl`, a shell, cluster permissions to install Istio and Gateway API CRDs, and outbound network access for the test.

## 3. Download Istio and export `istioctl` to PATH

```bash
# Download latest official Istio release (Linux/macOS)
curl -L https://istio.io/downloadIstio | sh -

# Enter the downloaded release directory
cd "$(find . -maxdepth 1 -type d -name 'istio-[0-9]*' | sort -V | tail -n 1)"

# Make istioctl available in this terminal session
export PATH="$PWD/bin:$PATH"

# Check CLI version
istioctl version --remote=false
```

`export PATH=...` is session-scoped. To persist it, add the **absolute path** to the Istio `bin` directory to `~/.bashrc` or `~/.zshrc`. Before installing, `istioctl version` may report that no Istio control plane is running.

## 4. Install the ambient profile

```bash
istioctl install --set profile=ambient -y

# Verify the CLI and installed control plane
istioctl version

# Inspect control-plane and data-plane components
kubectl get pods -n istio-system -o wide
kubectl get ds -n istio-system
kubectl get ds ztunnel -n istio-system
kubectl rollout status ds/ztunnel -n istio-system
kubectl rollout status ds/istio-cni-node -n istio-system
```

**Expected:** `istiod` deployment, `istio-cni-node` DaemonSet and `ztunnel` DaemonSet are ready. Usually one ztunnel and one Istio CNI pod run per eligible Linux node. `ztunnel` handles **Layer 4**, not HTTP path/header routing.

## 5. Inspect and enroll the `default` namespace

```bash
# Check existing labels before making changes
kubectl get namespace default --show-labels

# Analyze configuration; -n is the namespace flag
istioctl analyze -n default

# Enable ambient data plane (exact label key from Istio docs)
kubectl label namespace default istio.io/dataplane-mode=ambient --overwrite

# Confirm label
kubectl get namespace default --show-labels
kubectl get namespace default -L istio.io/dataplane-mode
```

> Do **not** use `istio-injection=enabled` for this lab: that is the sidecar-injection label. Avoid mixing sidecar injection and ambient enrollment without following an explicit migration procedure.

## 6. Create a test pod and observe L4 traffic

### 6.1 Start an NGINX pod

```bash
kubectl run test --image=nginx:stable --restart=Never -n default
kubectl wait --for=condition=Ready pod/test -n default --timeout=120s
kubectl get pod test -n default -o wide
kubectl get pod test -n default -o jsonpath='{.spec.containers[*].name}{"\n"}'
```

**Expected:** Only the `nginx` application container, with no `istio-proxy` sidecar.

### 6.2 Watch ztunnel logs

Open **Terminal A**:

```bash
# List ztunnel pods and their nodes
kubectl get pods -n istio-system -l app=ztunnel -o wide

# Follow all ztunnel pods (kubectl prefix support varies by version)
kubectl logs -n istio-system -l app=ztunnel --all-containers=true \
  --prefix=true --max-log-requests=20 -f --tail=50
```

If your `kubectl` version cannot follow the selector, choose the ztunnel pod **on the same node as `test`**:

```bash
kubectl logs -n istio-system <ztunnel-pod-name> -f --tail=100
```

### 6.3 Run curl from the NGINX pod

Open **Terminal B**:

```bash
# nginx:stable may not include curl; check first
kubectl exec -n default test -- sh -c 'command -v curl || command -v wget'

# If curl is present:
kubectl exec -n default test -- curl -I https://www.google.com

# If only wget is present:
kubectl exec -n default test -- wget -S --spider https://www.google.com
```

**Reliable alternative:** use an image that already contains curl:

```bash
kubectl run curl-test -n default --image=curlimages/curl \
  --restart=Never --command -- sleep 3600
kubectl wait -n default --for=condition=Ready pod/curl-test --timeout=120s
kubectl exec -n default curl-test -- curl -I https://www.google.com
```

Inspect Terminal A for connection activity. **Important:** A successful public HTTPS request proves connectivity, **not** mesh mTLS or L4 policy enforcement. External traffic may appear as TCP connections, and ztunnel access-log detail depends on logging configuration. For stronger verification of ambient enrollment:

```bash
istioctl ztunnel-config workloads -n istio-system
istioctl ztunnel-config connections -n istio-system
```

To verify *mesh-to-mesh* behavior, add a second ambient workload/service and send traffic between the two; public Google traffic is not an mTLS proof.

## 7. Install Kubernetes Gateway API CRDs

Waypoint proxies use Kubernetes Gateway API resources. Install the **standard channel** CRDs (the version below is the one documented in the referenced Istio installation guide; check compatibility when using a different Istio release):

```bash
kubectl apply --server-side -f \
  https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.1/standard-install.yaml

kubectl get crd gateways.gateway.networking.k8s.io
kubectl get crd httproutes.gateway.networking.k8s.io
kubectl get gatewayclass
```

**Note:** Installing CRDs defines Gateway API resource types. It does **not** itself create an ingress gateway or enable L7 routing for application traffic.

## 8. Deploy a waypoint proxy for Layer 7

```bash
# Create waypoint Gateway resource and its managed Envoy deployment
istioctl waypoint apply -n default

# Check Gateway readiness and generated pods
kubectl get gateway -n default
kubectl get pods -n default -o wide
istioctl waypoint list -n default
istioctl waypoint status -n default
```

**Expected:** A `waypoint` Gateway becomes ready, and a waypoint Envoy pod/deployment appears in `default`. The waypoint provides HTTP-aware **L7** processing such as routing and L7 authorization, but only for traffic explicitly configured to use it.

### 8.1 Enroll destination services to use the waypoint

```bash
# Default waypoint name is 'waypoint'; opt in services in the namespace
kubectl label namespace default istio.io/use-waypoint=waypoint --overwrite
kubectl get namespace default --show-labels
```

The default waypoint generally handles **service-addressed** traffic. Direct pod-IP traffic requires a waypoint configured for workload traffic, such as `--for workload` or `--for all`, plus appropriate enrollment. To demonstrate actual L7 processing, expose a service and apply an `HTTPRoute` or an L7 `AuthorizationPolicy`; merely creating the waypoint does not prove HTTP routing.

### 8.2 Optional: create an NGINX Service and test it

```bash
kubectl expose pod test -n default --name=test-svc --port=80 --target-port=80
kubectl exec -n default curl-test -- curl -I http://test-svc.default.svc.cluster.local
kubectl get gateway waypoint -n default
```

With namespace `istio.io/use-waypoint=waypoint` configured and the waypoint ready, service-addressed traffic to `test-svc` can traverse the destination waypoint. To validate actual L7 features, attach a matching HTTPRoute or policy and check the observed behavior.

## 9. Delete the waypoint

```bash
# Remove the namespace's waypoint enrollment first
kubectl label namespace default istio.io/use-waypoint-

# Delete the waypoint Gateway and managed proxy
istioctl waypoint delete -n default

# Confirm removal
istioctl waypoint list -n default
kubectl get gateway,pods -n default
```

After deleting the waypoint, the namespace **remains in ambient mode**, so `ztunnel` continues providing the L4 mesh data plane.

## 10. Optional lab cleanup

```bash
kubectl delete pod test curl-test -n default --ignore-not-found
kubectl delete svc test-svc -n default --ignore-not-found
kubectl label namespace default istio.io/use-waypoint- 2>/dev/null || true
kubectl label namespace default istio.io/dataplane-mode-
kubectl get namespace default --show-labels
```

Do not uninstall Istio while workloads remain enrolled in ambient mode. If this is an isolated lab and you want to remove Istio, first unenroll all ambient workloads/namespaces, then consult the official uninstall instructions. Do not delete shared Gateway API CRDs unless you know no other controllers or resources use them.

## 11. Quick revision for ICA

- **`istiod`**: mesh control plane, configuration and certificates.
- **`istio-cni-node`**: configures transparent traffic capture for ambient workloads.
- **`ztunnel`**: per-node DaemonSet; L4 identity, mTLS, L4 policy and telemetry.
- **Waypoint**: optional Envoy proxy for L7 policies and HTTP traffic management.
- **Ambient label**: `istio.io/dataplane-mode=ambient`.
- **Waypoint opt-in label**: `istio.io/use-waypoint=waypoint`.
- **L4 lab**: watch ztunnel, issue requests, inspect workload/connection state.
- **L7 lab**: install Gateway API CRDs, apply waypoint, enroll destination service(s), and test a matching L7 rule.

## References

1. [KodeKloud ICA course notes](https://notes.kodekloud.com/docs/Prep-Course-Istio-Certified-Associate-ICA-Certification)
2. [KodeKloud: Demo Install Istio Ambient Mode via CLI](https://notes.kodekloud.com/docs/Prep-Course-Istio-Certified-Associate-ICA-Certification/Installation-Configuration/Demo-Install-Istio-Ambient-Mode-via-CLI/page)
3. [KodeKloud: Ambient Mesh](https://notes.kodekloud.com/docs/Prep-Course-Istio-Certified-Associate-ICA-Certification/Introduction/Ambient-Mesh/page)
4. [Istio: Install ambient using istioctl](https://istio.io/latest/docs/ambient/install/istioctl/)
5. [Istio: Add workloads to ambient](https://istio.io/latest/docs/ambient/usage/add-workloads/)
6. [Istio: Configure waypoint proxies](https://istio.io/latest/docs/ambient/usage/waypoint/)
7. [Kubernetes Gateway API: Getting started](https://gateway-api.sigs.k8s.io/guides/getting-started/introduction/)
