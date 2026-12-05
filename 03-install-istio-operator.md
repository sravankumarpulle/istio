# 03 - Install Istio using IstioOperator YAML (`istioctl`)

> **Important (modern Istio):** The **in-cluster Istio Operator controller** was deprecated in Istio 1.23 and removed in 1.24. **Do not run `istioctl operator init` on current releases.** This lab uses the still-supported **`IstioOperator` configuration format passed to `istioctl install`**. That does **not** install an operator controller. For a continuously reconciling operator, investigate ecosystem projects such as Sail Operator, or use Helm with FluxCD/Argo CD. See [Istio's deprecation announcement](https://istio.io/latest/blog/2024/in-cluster-operator-deprecation-announcement/).

## 1. Why use an Operator? Is it required for Sidecar or Ambient?

A Kubernetes Operator is a controller that watches custom resources and reconciles the desired state. It is useful for automated lifecycle management, configuration drift correction, and application-specific operational tasks. However, it adds privileged components and operational overhead.

| Installation approach | Sidecar mode | Ambient mode | Notes |
| --- | --- | --- | --- |
| Helm | Yes | Yes | Recommended for GitOps/platform operations |
| `istioctl install -f IstioOperator.yaml` | Yes | Check current release-specific ambient installation support | YAML-driven one-time install/upgrade, **not** an in-cluster controller |
| Legacy in-cluster Istio Operator | No for current Istio | No | Removed from Istio core in 1.24 |
| Third-party/ecosystem operator | Depends on operator/version | Depends on operator/version | Follow its own compatibility documentation |

**Neither sidecar nor ambient requires an operator.** Sidecar mode injects Envoy into application pods. Ambient mode uses node-level ztunnel and optional waypoint proxies. This README demonstrates **sidecar mode** with the `demo` profile. The `demo` profile is for labs, not production.

## 2. Prerequisites

- EKS cluster, `kubectl`, AWS CLI, and cluster-admin-level permissions for Istio installation.
- Version-matched `istioctl` downloaded from [official Istio releases](https://istio.io/latest/docs/setup/getting-started/#download).
- Available resources for `istiod`, gateways, and Bookinfo.

```bash
aws eks update-kubeconfig --region <region> --name <cluster-name>
kubectl get nodes
istioctl version --remote=false
kubectl create namespace istio-system --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace istio-ingress --dry-run=client -o yaml | kubectl apply -f -
kubectl create namespace istio-egress --dry-run=client -o yaml | kubectl apply -f -
```

## 3. Basic IstioOperator YAML: demo profile

Save as **`demo-basic.yaml`**:

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: demo-sidecar
spec:
  profile: demo
  namespace: istio-system
```

Validate and install:

```bash
# Check whether your istioctl release exposes this command:
istioctl validate -f demo-basic.yaml
# If 'validate' is unavailable, use:
istioctl manifest generate -f demo-basic.yaml > /tmp/istio-rendered.yaml

istioctl install -f demo-basic.yaml -y
kubectl get pods -n istio-system
kubectl get svc -n istio-system
```

**Note:** `istioctl validate -f` is version-dependent; `istioctl analyze` is for analyzing mesh/Kubernetes resources, not a drop-in validator for an installation file. `istioctl manifest generate` checks whether the installation configuration can be rendered. Some versions may require a version-matched Istio release or different API settings.

The demo profile normally installs control plane and demo gateways into `istio-system`. The next step replaces this with separate gateway namespaces. **Do not run two independent Istio control-plane installs**; update the existing installation with the revised configuration.

## 4. Update: separate ingress and egress namespaces, names, and resource limits

Save as **`demo.yaml`**:

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: demo-sidecar
spec:
  profile: demo
  namespace: istio-system
  meshConfig:
    accessLogFile: /dev/stdout
  components:
    pilot:
      enabled: true
      k8s:
        resources:
          requests:
            cpu: 250m
            memory: 512Mi
          limits:
            cpu: "1"
            memory: 1Gi
    ingressGateways:
      - name: istio-ingressgateway
        namespace: istio-ingress
        enabled: true
        label:
          istio: ingressgateway
        k8s:
          replicaCount: 2
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
          service:
            type: LoadBalancer
    egressGateways:
      - name: istio-egressgateway
        namespace: istio-egress
        enabled: true
        label:
          istio: egressgateway
        k8s:
          replicaCount: 2
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
          service:
            type: ClusterIP
```

**Resource sizing is illustrative only.** Test and tune CPU/memory for your traffic. Gateway deployment/service names and selectors depend on the selected Istio release. For production, independent gateway Helm releases are preferable to gateways coupled to the control-plane installer.

```bash
# Validate syntax / render first
istioctl validate -f demo.yaml
# If your version lacks validate:
istioctl manifest generate -f demo.yaml > /tmp/istio-demo-rendered.yaml

# Inspect changes before applying to a shared cluster
istioctl manifest generate -f demo.yaml > /tmp/istio-demo-rendered.yaml
istioctl install -f demo.yaml -y

kubectl get deploy,pods,svc -n istio-system
kubectl get deploy,pods,svc -n istio-ingress
kubectl get deploy,pods,svc -n istio-egress
kubectl get pods -A | grep istio
```

If a gateway stays in `istio-system` after the update, inspect the generated manifests and old gateway resources before deleting anything. `istioctl install` can update and prune resources, so review its output carefully.

### Check requests and limits

```bash
kubectl describe deploy istiod -n istio-system
kubectl describe deploy istio-ingressgateway -n istio-ingress
kubectl describe deploy istio-egressgateway -n istio-egress
kubectl get pods -n istio-ingress --show-labels
kubectl get svc -n istio-ingress
```

## 5. Custom Docker image from Azure Container Registry (ACR)

There are **two different image configuration cases**:

1. **Your application image:** Set `spec.template.spec.containers[].image` and `spec.template.spec.imagePullSecrets` on the application's Deployment.
2. **Istio control-plane/proxy images:** `IstioOperator.spec.hub` and `spec.tag` select the Istio image registry and version. The registry must contain the **correct Istio images**, not an arbitrary application image. Image-pull credentials must be available to the service accounts/pods that pull them.

### A. Create an ACR pull secret in your application namespace

```bash
kubectl create namespace bookinfo --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret docker-registry acr-pull-secret \
  --docker-server=myregistry.azurecr.io \
  --docker-username="$ACR_USERNAME" \
  --docker-password="$ACR_PASSWORD" \
  -n bookinfo
```

Prefer a narrowly scoped token/service principal or workload-integrated pull mechanism. Do not commit passwords or generated Secret YAML to Git. Kubernetes image pull secrets are **namespace-scoped**.

### B. Application Deployment example (`acr-app.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: bookinfo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      imagePullSecrets:
        - name: acr-pull-secret
      containers:
        - name: my-app
          image: myregistry.azurecr.io/my-app:1.0.0
          ports:
            - containerPort: 8080
          resources:
            requests: {cpu: 100m, memory: 128Mi}
            limits: {cpu: 500m, memory: 512Mi}
```

```bash
kubectl apply -f acr-app.yaml
kubectl get pods -n bookinfo
kubectl describe pod -n bookinfo -l app=my-app
```

### C. Optional: Istio images mirrored to ACR

If you mirrored **all required matching Istio images** to `myregistry.azurecr.io/istio` with the same version tag, add to `demo.yaml` under `spec`:

```yaml
  hub: myregistry.azurecr.io/istio
  tag: "<matching-istio-version>"
```

Create `acr-pull-secret` separately in **each** Istio namespace that needs it (`istio-system`, `istio-ingress`, `istio-egress`), then configure image-pull secrets on the relevant service accounts/pod templates using supported chart/installation settings for your Istio version. **`hub`/`tag` alone do not authenticate to ACR.** Verify proxy injection can pull its image in the application namespace too. Do not assume `imagePullSecrets` from the application container automatically covers all service accounts and namespaces.

## 6. Enable sidecar injection on default namespace

```bash
kubectl label namespace default istio-injection=enabled --overwrite
kubectl get namespace default --show-labels
```

This affects **new pods** in `default`; existing pods need recreation. For a safer lab, use a dedicated namespace:

```bash
kubectl label namespace bookinfo istio-injection=enabled --overwrite
```

> Avoid labeling `default` in shared/production clusters without checking workloads and injection policy. If you later use revision-based injection, remove conflicting `istio-injection` labels and use the appropriate `istio.io/rev` label.

## 7. Deploy Bookinfo from GitHub

Use a sample manifest matching your Istio release. Example for release 1.28:

```bash
kubectl apply -n bookinfo -f https://raw.githubusercontent.com/istio/istio/release-1.28/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl get pods -n bookinfo
kubectl get svc -n bookinfo
```

Or deploy to the `default` namespace you labeled:

```bash
kubectl apply -n default -f https://raw.githubusercontent.com/istio/istio/release-1.28/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl get pods -n default
```

Verify `istio-proxy` injection:

```bash
kubectl get pods -n bookinfo -o jsonpath='{range .items[*]}{.metadata.name}{" => "}{.spec.containers[*].name}{"\n"}{end}'
istioctl proxy-status
istioctl analyze -n bookinfo
```

The Bookinfo application has `productpage`, `details`, `reviews`, and `ratings`. Sidecars handle application-to-application mesh traffic; the **ingress gateway** handles incoming external traffic. Installing the gateway alone does not expose Bookinfo: configure a `Gateway` and `VirtualService` (or Kubernetes Gateway API routes) to route traffic to `productpage`.

## 8. Ingress and egress gateway behavior

- **Ingress:** external client -> AWS LoadBalancer -> ingress Envoy -> application sidecar -> pod.
- **Egress:** application sidecar -> (optional) egress Envoy -> approved external service. Installing an egress gateway does **not** automatically redirect all outbound traffic through it. Configure routing, e.g., `ServiceEntry`, `VirtualService`, and `DestinationRule`, and enforce network controls where needed.
- **East-West:** application sidecar -> application sidecar, with Istio policy and optional/strict mTLS.

For a basic test, check the ingress service's external hostname and then apply the Bookinfo gateway and routing manifests from the preceding sidecar README. The Gateway selector must match the ingress gateway pod labels in `istio-ingress`.

## 9. Troubleshooting

```bash
kubectl get events -A --sort-by=.lastTimestamp
kubectl logs -n istio-system deploy/istiod --tail=100
kubectl get pods -n istio-ingress -o wide
kubectl get pods -n istio-egress -o wide
kubectl describe pods -n bookinfo
istioctl proxy-status
istioctl analyze -A
```

| Problem | Check |
| --- | --- |
| `istioctl validate` unknown | Version-specific command; use `istioctl manifest generate -f ...` |
| Gateway pod not created | Component enabled, namespace exists, generated manifest, events |
| `ImagePullBackOff` | ACR image path/tag, secret namespace, registry credentials, pod/service account |
| No sidecar | Namespace injection label, webhook, recreate pod |
| Ingress 404 | Gateway selector, hosts, VirtualService match |
| Ingress 503 | Endpoints, readiness, service port, DestinationRule |
| Egress bypasses gateway | Missing explicit egress routing and enforcement |

## 10. Production notes and cleanup

- Prefer `default`/`minimal` profiles over `demo` for production, and decouple gateways from the control plane.
- Use Helm with FluxCD/Argo CD for version-controlled reconciliation, or a supported ecosystem operator where justified.
- Configure TLS, authentication/authorization, replica spread, PodDisruptionBudgets, monitoring, and AWS load balancer security.
- Pin Istio versions and check compatibility before upgrades.
- Only clean up dedicated lab clusters or namespaces; deleting Istio may disrupt other workloads.

```bash
# Delete Bookinfo only if this is a disposable lab namespace:
kubectl delete namespace bookinfo
# Remove the default namespace injection label if you added it:
kubectl label namespace default istio-injection-
# Uninstall Istio ONLY after verifying no other workloads depend on it:
istioctl uninstall --purge -y
```

## References

- [IstioOperator API](https://istio.io/latest/docs/reference/config/istio.operator.v1alpha1/)
- [Install with istioctl](https://istio.io/latest/docs/setup/install/istioctl/)
- [Customizing installation](https://istio.io/latest/docs/setup/additional-setup/customize-installation/)
- [Installing gateways](https://istio.io/latest/docs/setup/additional-setup/gateway/)
- [In-cluster Operator deprecation](https://istio.io/latest/blog/2024/in-cluster-operator-deprecation-announcement/)
- [Bookinfo sample](https://istio.io/latest/docs/examples/bookinfo/)
