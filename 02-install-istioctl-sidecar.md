# Istio Sidecar Mode on Amazon EKS: Hands-on README

This lab installs Istio in **sidecar mode** using Helm, deploys the Bookinfo sample, exposes it through an Istio ingress gateway, and tests routing, mTLS, observability, and troubleshooting.

> Prerequisites: existing EKS cluster, AWS CLI access, `kubectl`, `helm`, `curl`, and a working kubeconfig. Use compatible versions of Istio and Kubernetes per the [Istio support policy](https://istio.io/latest/docs/releases/supported-releases/). This guide uses chart defaults and intentionally does not pin a release; pin one version for production.

## 1. Connect to EKS

```bash
aws sts get-caller-identity
aws eks update-kubeconfig --region <aws-region> --name <eks-cluster-name>
kubectl get nodes
helm version
```

## 2. Add the Istio Helm repository

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update
helm search repo istio/base
```

## 3. Install Istio control plane (sidecar architecture)

```bash
kubectl create namespace istio-system --dry-run=client -o yaml | kubectl apply -f -
helm upgrade --install istio-base istio/base -n istio-system --wait
helm upgrade --install istiod istio/istiod -n istio-system --wait
kubectl get pods -n istio-system
```

`istiod` distributes mesh configuration, identities, and certificates. In sidecar mode, an Envoy proxy is injected alongside each opted-in application pod.

## 4. Install ingress gateway

```bash
kubectl create namespace istio-ingress --dry-run=client -o yaml | kubectl apply -f -
helm upgrade --install istio-ingressgateway istio/gateway -n istio-ingress --wait
kubectl get svc,pods -n istio-ingress
```

On EKS, the gateway Service of type `LoadBalancer` typically provisions an AWS load balancer, subject to your cluster's cloud integration, annotations, and permissions. Check the external hostname:

```bash
kubectl get svc -n istio-ingress
```

## 5. Enable sidecar injection and deploy Bookinfo

```bash
kubectl create namespace bookinfo --dry-run=client -o yaml | kubectl apply -f -
kubectl label namespace bookinfo istio-injection=enabled --overwrite
kubectl apply -n bookinfo -f https://raw.githubusercontent.com/istio/istio/release-1.28/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl get pods -n bookinfo
kubectl get pods -n bookinfo -o jsonpath='{range .items[*]}{.metadata.name}{" containers="}{range .spec.containers[*]}{.name}{" "}{end}{"\n"}{end}'
```

> **Version alignment:** The sample URL above uses the Istio `release-1.28` branch as an example. Replace it with the release branch matching your installed Istio version. Pods should show an application container plus `istio-proxy`. If injection was enabled after pod creation, restart the deployment: `kubectl rollout restart deployment -n bookinfo`.

Bookinfo traffic path: `productpage` calls `details` and `reviews`; `reviews` may call `ratings`. The sample contains reviews v1/v2/v3.

## 6. Expose Bookinfo using Gateway and VirtualService

Create `bookinfo-gateway.yaml`:

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: bookinfo
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts: ["*"]
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: bookinfo
  namespace: bookinfo
spec:
  hosts: ["*"]
  gateways: [bookinfo-gateway]
  http:
    - match:
        - uri:
            prefix: /productpage
        - uri:
            prefix: /static
        - uri:
            exact: /login
        - uri:
            exact: /logout
        - uri:
            prefix: /api/v1/products
      route:
        - destination:
            host: productpage.bookinfo.svc.cluster.local
            port:
              number: 9080
```

**Important:** The Helm gateway chart's pod labels may vary by release and custom values. Check `kubectl get pods -n istio-ingress --show-labels`; make the Gateway `selector` match the actual gateway pods. For example, if pods have `istio: ingressgateway`, the example works as written. Istio may restrict cross-namespace Gateway selection depending on `PILOT_SCOPE_GATEWAY_TO_NAMESPACE`.

```bash
kubectl apply -f bookinfo-gateway.yaml
kubectl get gateway,virtualservice -n bookinfo
kubectl get svc -n istio-ingress
# Set this to the EXTERNAL-IP/hostname from the gateway LoadBalancer Service:
export INGRESS_HOST=<gateway-load-balancer-dns>
curl -I "http://${INGRESS_HOST}/productpage"
```

If the load balancer is internal or not yet available, port-forward the ingress Service instead:

```bash
kubectl -n istio-ingress port-forward svc/istio-ingressgateway 8080:80
# In a second terminal:
curl -I http://localhost:8080/productpage
```

## 7. Example: Route all reviews traffic to v3

Create `reviews-routing.yaml`:

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: reviews
  namespace: bookinfo
spec:
  host: reviews.bookinfo.svc.cluster.local
  subsets:
    - name: v1
      labels: {version: v1}
    - name: v2
      labels: {version: v2}
    - name: v3
      labels: {version: v3}
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: reviews
  namespace: bookinfo
spec:
  hosts:
    - reviews.bookinfo.svc.cluster.local
  http:
    - route:
        - destination:
            host: reviews.bookinfo.svc.cluster.local
            subset: v3
          weight: 100
```

```bash
kubectl apply -f reviews-routing.yaml
kubectl get destinationrule,virtualservice -n bookinfo
```

Reload `/productpage`; v3 displays star ratings. To test a canary split, change the route to two destinations: v1 weight 90 and v3 weight 10. Traffic weights are approximate over multiple requests.

## 8. Enforce STRICT mutual TLS

Only enable this once **all workloads that need to communicate in the namespace have injected sidecars** and dependencies are compatible.

Create `strict-mtls.yaml`:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: bookinfo
spec:
  mtls:
    mode: STRICT
```

```bash
kubectl apply -f strict-mtls.yaml
kubectl get peerauthentication -n bookinfo
```

Istio sidecars typically use auto mTLS for in-mesh calls. `STRICT` rejects plaintext inbound traffic for covered workloads. It does **not** automatically enable HTTPS from an external client to the ingress gateway; configure TLS certificates and an HTTPS Gateway separately for that.

## 9. Verify proxy and mesh status

Install `istioctl` using the version-matched [official instructions](https://istio.io/latest/docs/setup/getting-started/#download), then:

```bash
istioctl version
istioctl proxy-status
istioctl analyze -n bookinfo
kubectl get pods -n bookinfo -o wide
kubectl logs -n bookinfo deploy/productpage-v1 -c istio-proxy --tail=50
kubectl get endpointslice -n bookinfo
```

For a selected pod:

```bash
POD=$(kubectl get pod -n bookinfo -l app=productpage -o jsonpath='{.items[0].metadata.name}')
istioctl proxy-config clusters "$POD" -n bookinfo
istioctl proxy-config routes "$POD" -n bookinfo
```

## 10. Troubleshooting checklist

| Symptom | What to check |
| --- | --- |
| Only one container in app pod | Namespace label, injection webhook, pod restart, `kubectl describe pod` |
| Gateway 404 | Gateway selector and host, VirtualService host/gateway binding, URI match |
| Gateway 503 | Service/endpoints, pod readiness, destination subset labels, upstream proxy logs |
| No external load balancer | Service type, AWS integration/controller, subnet tags, IAM, events |
| mTLS failures | Sidecar injection on both sides, PeerAuthentication, DestinationRule TLS settings |
| Proxy not synced | `istioctl proxy-status`, `istiod` logs, connectivity and version compatibility |

Useful commands:

```bash
kubectl describe svc -n istio-ingress istio-ingressgateway
kubectl get events -A --sort-by=.lastTimestamp
kubectl logs -n istio-system deploy/istiod --tail=100
kubectl describe pod -n bookinfo "$POD"
istioctl analyze -A
```

## 11. Production recommendations

- Pin matching versions for Helm charts, `istioctl`, and example manifests; follow supported upgrade paths.
- Configure ingress HTTPS, DNS, AWS load-balancer settings, network restrictions, and certificates.
- Enable sidecar injection per namespace/revision; use revision-based upgrades for safer rollouts.
- Set application and proxy CPU/memory requests and limits based on load tests.
- Deploy multiple replicas and spread critical gateway/control-plane pods across availability zones.
- Use `AuthorizationPolicy` for least privilege; mTLS alone does not define who may call whom.
- Install supported Prometheus/Grafana/Kiali integrations if needed; avoid assuming they are installed by default.
- Keep an emergency rollback procedure and validate routing and health before rollout.

## 12. Cleanup

```bash
kubectl delete namespace bookinfo
helm uninstall istio-ingressgateway -n istio-ingress
helm uninstall istiod -n istio-system
helm uninstall istio-base -n istio-system
kubectl delete namespace istio-ingress istio-system
```

> Cleanup can delete AWS load-balancer resources and may incur charges until removal completes. Check for any other workloads using the mesh before uninstalling.

## References

- [Istio Helm installation](https://istio.io/latest/docs/setup/install/helm/)
- [Istio sidecar injection](https://istio.io/latest/docs/setup/additional-setup/sidecar-injection/)
- [Istio Bookinfo example](https://istio.io/latest/docs/examples/bookinfo/)
- [Istio traffic management](https://istio.io/latest/docs/concepts/traffic-management/)
- [Istio security](https://istio.io/latest/docs/concepts/security/)
- [Istio troubleshooting](https://istio.io/latest/docs/ops/diagnostic-tools/)
