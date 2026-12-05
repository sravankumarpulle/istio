# 04 - Istio Canary Revision Upgrade: 1.26.2 to 1.26.3 (EKS, Sidecar Mode)

## Scope and safety

This runbook upgrades an existing **Istio 1.26.2 sidecar mesh** to **1.26.3** by running two control planes side by side, migrating one workload at a time, validating, and removing the old revision last. It uses `istioctl` and `IstioOperator` configuration, **not** the removed in-cluster Istio Operator controller.

**Important:** Both versions are historical and the 1.26 release line is no longer suitable as a new production target. Use this exact version pair for a lab or a specifically approved maintenance scenario; for production, plan a supported-version upgrade. Do not blindly execute on a shared cluster.

A revision-based canary is **not** a weighted 90/10 HTTP traffic split. It controls which **Istiod revision injects and manages each pod**. An application-level canary using `VirtualService`/`DestinationRule` is a different process.

## 1. Prerequisites and change plan

- Existing working EKS cluster, `kubectl`, AWS CLI, cluster-admin access, and `curl`/`tar`.
- Existing Istio 1.26.2 installation and its **original values/configuration**, including mesh ID, trust domain, CA settings, network, hub, registry, CNI, injection templates, and gateway configuration.
- Determine whether current Istio is **unrevisioned** (`istiod`) or **revisioned** (`istiod-1-26-2`). This runbook covers both but commands requiring the old revision are conditional.
- Matching `istioctl` binaries for 1.26.2 and 1.26.3, plus sufficient nodes/resources for two Istiod instances.
- Workload replicas >= 2, readiness probes, PodDisruptionBudgets, enough capacity for surge, and a rollback window.
- Approval, incident contact, backups of configuration and manifests, dashboards, baseline error rates/latency, and a small noncritical canary namespace.
- Identify gateway lifecycle separately: Helm-managed gateways should be upgraded via Helm; do not mix ownership with `istioctl`.
- Confirm version/Kubernetes compatibility and check 1.26.3 release notes before the change.

### Download both release CLIs (Linux)

```bash
mkdir -p "$HOME/istio-upgrade" && cd "$HOME/istio-upgrade"
curl -fL https://github.com/istio/istio/releases/download/1.26.2/istio-1.26.2-linux-amd64.tar.gz -o istio-1.26.2.tar.gz
curl -fL https://github.com/istio/istio/releases/download/1.26.3/istio-1.26.3-linux-amd64.tar.gz -o istio-1.26.3.tar.gz
mkdir -p old new
tar -xzf istio-1.26.2.tar.gz -C old
tar -xzf istio-1.26.3.tar.gz -C new
export OLD_ISTIOCTL="$PWD/old/istio-1.26.2/bin/istioctl"
export NEW_ISTIOCTL="$PWD/new/istio-1.26.3/bin/istioctl"
"$OLD_ISTIOCTL" version --remote=false
"$NEW_ISTIOCTL" version --remote=false
```

For ARM64, macOS, or Windows, obtain the corresponding official archive. Verify downloaded artifacts against release checksums and organizational software-supply-chain policy.

## 2. Connect, inventory, and capture baseline

```bash
aws eks update-kubeconfig --region <aws-region> --name <eks-cluster>
kubectl config current-context
kubectl get nodes -o wide
kubectl get ns --show-labels
kubectl get deploy,svc,pods -n istio-system -o wide
kubectl get mutatingwebhookconfigurations | grep istio
kubectl get validatingwebhookconfigurations | grep istio
kubectl get pods -A -o wide
kubectl get pdb -A
kubectl get gateway,virtualservice,destinationrule,peerauthentication,authorizationpolicy -A
"$OLD_ISTIOCTL" proxy-status
"$OLD_ISTIOCTL" analyze -A
"$NEW_ISTIOCTL" x precheck
```

Record existing injection labels, **including** `istio-injection=enabled` and `istio.io/rev`, and any revision tags:

```bash
kubectl get ns -L istio-injection,istio.io/rev
"$OLD_ISTIOCTL" tag list
kubectl get deployments -n istio-system -l app=istiod -o wide
kubectl get pods -n istio-system -l app=istiod -o jsonpath='{range .items[*]}{.metadata.name}{" => "}{.spec.containers[*].image}{"\n"}{end}'
```

**Backup** (store securely, outside the cluster):

```bash
mkdir -p backup
kubectl get ns -o yaml > backup/namespaces.yaml
kubectl get mutatingwebhookconfigurations -o yaml > backup/mutatingwebhooks.yaml
kubectl get validatingwebhookconfigurations -o yaml > backup/validatingwebhooks.yaml
kubectl get deploy,svc,cm -n istio-system -o yaml > backup/istio-system.yaml
kubectl get gateway,virtualservice,destinationrule,peerauthentication,authorizationpolicy -A -o yaml > backup/mesh-policies.yaml
```

Also save your **original IstioOperator YAML or Helm values** from Git and record the current gateway Helm releases (`helm list -A`). A YAML dump is not a complete cluster restore.

## 3. Understand the revision migration

- **Old control plane:** Istio 1.26.2, perhaps `istiod` (no revision) or `istiod-1-26-2`.
- **New control plane:** Istio 1.26.3, revision `1-26-3`.
- Pods with `istio.io/rev=1-26-3` are injected by the new revision **when created**.
- Changing a namespace label **does not update existing sidecars**. Restart workload Deployments gradually.
- Both revisions can coexist during migration. Do **not** uninstall the old revision until no workloads/gateways depend on it.

## 4. Prepare the canary installation YAML

Create **`istio-1.26.3-canary.yaml`**:

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: istio-1-26-3
spec:
  profile: minimal
  namespace: istio-system
  revision: 1-26-3
  hub: docker.io/istio
  tag: 1.26.3
  meshConfig:
    accessLogFile: /dev/stdout
  components:
    pilot:
      enabled: true
      k8s:
        replicaCount: 2
        resources:
          requests:
            cpu: 250m
            memory: 512Mi
          limits:
            cpu: "1"
            memory: 1Gi
    ingressGateways:
      - name: istio-ingressgateway
        enabled: false
    egressGateways:
      - name: istio-egressgateway
        enabled: false
```

**Do not use this minimal example as a replacement for a customized production installation.** Copy the existing installation's mesh identity, trust roots/CA, CNI settings, global settings, proxy settings, topology, telemetry, and any other relevant overrides into the canary file. `minimal` deliberately does not manage gateways. If the old installation used `demo`, retain equivalent required settings rather than accidentally reverting them.

Render and inspect:

```bash
"$NEW_ISTIOCTL" manifest generate -f istio-1.26.3-canary.yaml > backup/canary-rendered.yaml
"$NEW_ISTIOCTL" x precheck
# Review generated names, namespaces, image versions, webhooks, and resource settings.
```

## 5. Install the new control plane alongside the old

```bash
"$NEW_ISTIOCTL" install -f istio-1.26.3-canary.yaml -y
kubectl rollout status deploy/istiod-1-26-3 -n istio-system --timeout=300s
kubectl get pods,svc -n istio-system -l app=istiod
kubectl get mutatingwebhookconfigurations | grep istio
"$NEW_ISTIOCTL" proxy-status
```

Expected: the existing 1.26.2 control plane **remains running**, and the new `istiod-1-26-3` is ready. If installation changes/deletes the old deployment, **stop** and inspect ownership and the rendered manifests; do not proceed with workload restarts.

## 6. Select one canary workload / namespace

For this lab, assume Bookinfo already exists in namespace `bookinfo` and is healthy. In production, prefer a separate noncritical namespace or one Deployment with controlled rollout.

```bash
kubectl get ns bookinfo --show-labels
kubectl get deploy,pods -n bookinfo
kubectl get pdb -n bookinfo
```

**Important:** Remove `istio-injection=enabled` before applying `istio.io/rev`; if both are present, legacy injection selection may take precedence.

```bash
kubectl label namespace bookinfo istio-injection- --overwrite
kubectl label namespace bookinfo istio.io/rev=1-26-3 --overwrite
kubectl get namespace bookinfo --show-labels
```

Migrate **one Deployment at a time**; ensure replicas/readiness/PDB are suitable:

```bash
kubectl rollout restart deployment/productpage-v1 -n bookinfo
kubectl rollout status deployment/productpage-v1 -n bookinfo --timeout=300s
kubectl get pods -n bookinfo -l app=productpage -o wide
```

Check the injected sidecar version and connected control plane:

```bash
kubectl get pods -n bookinfo -l app=productpage -o jsonpath='{range .items[*]}{.metadata.name}{" => "}{range .spec.containers[*]}{.name}{":"}{.image}{" "}{end}{"\n"}{end}'
"$NEW_ISTIOCTL" proxy-status
"$NEW_ISTIOCTL" analyze -n bookinfo
```

Expected: newly created `productpage` pods contain `istio-proxy` image tag **1.26.3** and show SYNCED with the new control plane. If not, stop migration.

## 7. Validate the canary before widening

```bash
kubectl get pods -n bookinfo
kubectl get endpointslice -n bookinfo
kubectl logs -n bookinfo deploy/productpage-v1 -c istio-proxy --tail=100
kubectl logs -n istio-system deploy/istiod-1-26-3 --tail=100
"$NEW_ISTIOCTL" proxy-status
```

If Bookinfo ingress was previously configured, smoke test through its existing endpoint:

```bash
export BOOKINFO_URL='https://<your-existing-bookinfo-host>/productpage'
curl -sS -o /dev/null -w 'HTTP %{http_code}; latency %{time_total}s\n' "$BOOKINFO_URL"
```

Compare **before vs after**: 5xx/4xx, p95/p99 latency, pod restarts, CPU/memory, Envoy config sync, certificate/mTLS handshakes, application logs, and business transactions. Test east-west calls (productpage -> details/reviews -> ratings), ingress, and any required egress. Maintain the canary for an agreed observation window.

### Optional: test proxy configuration

```bash
POD=$(kubectl get pod -n bookinfo -l app=productpage -o jsonpath='{.items[0].metadata.name}')
"$NEW_ISTIOCTL" proxy-config clusters "$POD" -n bookinfo
"$NEW_ISTIOCTL" proxy-config routes "$POD" -n bookinfo
"$NEW_ISTIOCTL" proxy-config listeners "$POD" -n bookinfo
"$NEW_ISTIOCTL" proxy-config secret "$POD" -n bookinfo
```

## 8. Progressive rollout to remaining workloads

For each approved namespace:

1. Confirm application health, owner approval, replica count, PDB, and rollback route.
2. Remove any conflicting `istio-injection` label.
3. Set `istio.io/rev=1-26-3`.
4. Restart one Deployment at a time; wait for healthy rollout.
5. Verify new `istio-proxy` image and proxy sync, then application metrics.
6. Move to the next service only after success.

Example:

```bash
kubectl label namespace payments istio-injection- --overwrite
kubectl label namespace payments istio.io/rev=1-26-3 --overwrite
kubectl rollout restart deployment/payments-api -n payments
kubectl rollout status deployment/payments-api -n payments --timeout=300s
kubectl get pods -n payments
"$NEW_ISTIOCTL" proxy-status
```

**Never restart every Deployment in all namespaces simultaneously.** StatefulSets, Jobs, DaemonSets, and custom controllers need their own safe rollout strategy. Namespace labels affect future pods; existing pods may continue using the old sidecar until replaced.

### Revision tags (optional advanced approach)

For future upgrades, use a stable revision tag such as `prod-stable` and bind namespaces to that tag rather than a version number. Tags must be managed explicitly and tested before moving their target. **Changing a tag's target alone does not replace running sidecars**. See the official canary upgrade guide.

## 9. Upgrade gateways separately

Gateway upgrades are **not automatically completed** by migrating application namespaces. Inventory their ownership and image versions:

```bash
helm list -A | grep -E 'istio|gateway'
kubectl get deploy,pods,svc -n istio-ingress -o wide
kubectl get deploy,pods,svc -n istio-egress -o wide
kubectl get ns istio-ingress istio-egress --show-labels
```

For Helm-managed gateway releases, use **version-matched Helm chart 1.26.3** and the original values. Prefer a parallel canary gateway with a distinct Deployment/Service, smoke test through a separate hostname, then shift external traffic deliberately using DNS/load-balancer routing. Avoid replacing the production LoadBalancer during validation. If gateways use injection, check the revision label on their pods/namespaces and restart one replica at a time after the canary control plane is ready. Do not use `istioctl install` to take over Helm-owned resources.

## 10. Rollback procedure

**Rollback early** if errors, latency, mTLS failures, missing endpoints, xDS desync, or readiness regressions exceed agreed thresholds.

### Roll back a namespace from 1.26.3 to 1.26.2

If the old control plane is **revisioned** `1-26-2`:

```bash
kubectl label namespace bookinfo istio.io/rev=1-26-2 --overwrite
kubectl rollout restart deployment/productpage-v1 -n bookinfo
kubectl rollout status deployment/productpage-v1 -n bookinfo --timeout=300s
```

If the old control plane was **unrevisioned** and uses legacy injection:

```bash
kubectl label namespace bookinfo istio.io/rev-
kubectl label namespace bookinfo istio-injection=enabled --overwrite
kubectl rollout restart deployment/productpage-v1 -n bookinfo
kubectl rollout status deployment/productpage-v1 -n bookinfo --timeout=300s
```

Verify the recreated sidecar image is 1.26.2 and application traffic is healthy. Repeat for other migrated workloads if necessary. **Do not delete the new control plane until every workload/gateway that uses it has been rolled back.** If the rollback fails, stop and escalate with captured logs and diagnostics.

## 11. Final checks and old revision cleanup

Only after all intended workloads and gateways have migrated, run:

```bash
kubectl get ns -L istio-injection,istio.io/rev
"$NEW_ISTIOCTL" proxy-status
"$NEW_ISTIOCTL" analyze -A
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{" "}{range .spec.containers[*]}{.name}{":"}{.image}{" "}{end}{"\n"}{end}' | grep istio-proxy
kubectl get deploy,pods,svc -n istio-system -l app=istiod
```

Look for any old 1.26.2 proxies, namespace selectors, gateway pods, webhook bindings, or revision tags still using the old control plane. **Do not run `istioctl uninstall --purge`**: it can remove shared resources needed by the new revision.

For an **old revisioned installation** (`1-26-2`) managed by `istioctl`, and only after confirming it is unused:

```bash
"$OLD_ISTIOCTL" uninstall --revision 1-26-2 -y
kubectl get deploy,svc -n istio-system -l app=istiod
```

For an **old unrevisioned installation**, do not guess an uninstall command. First inspect `istioctl uninstall --help`, original ownership/configuration, and the official uninstall instructions for that release. Removing unrevisioned control-plane components may impact shared cluster resources or default injection. Schedule a separate cleanup change after verifying there are no dependencies.

## 12. Troubleshooting matrix

| Symptom | Diagnosis | Safe response |
| --- | --- | --- |
| New Istiod `Pending` | `kubectl describe pod -n istio-system <pod>`; capacity, affinity, quotas | Add capacity / correct scheduling, do not migrate apps |
| New Istiod `CrashLoopBackOff` | `kubectl logs -n istio-system deploy/istiod-1-26-3 --previous`; config/CA | Correct configuration; leave old revision running |
| Webhook timeout / injection failed | `kubectl get mutatingwebhookconfigurations`; Istiod service endpoints, logs | Restore webhook reachability; stop rollouts |
| New pod still has 1.26.2 sidecar | Namespace labels, webhook selector, pod creation time | Remove conflicting label; recreate only after fixing |
| `ImagePullBackOff` | Image tag, private registry secret, EKS egress | Fix registry access and credentials |
| `proxy-status` NOT SYNCED | xDS connectivity, Istiod logs, revision mismatch | Check proxy/control-plane communication |
| HTTP 404 | Gateway hosts/selector, VirtualService URI | Inspect routing config, not necessarily an upgrade defect |
| HTTP 503 | EndpointSlices, readiness, cluster config, mTLS | Restore healthy endpoints, rollback affected workload |
| TLS/mTLS errors | Root CA, trust domain, certs, PeerAuthentication | Confirm CA continuity; rollback if needed |
| Gateway outage | Gateway pod revisions, LB targets, Service selector | Restore prior gateway release/traffic path |
| Rollout stuck | `kubectl describe pod`, PDB, capacity, readiness | Pause rollout, fix capacity or rollback |

### Diagnostic commands

```bash
kubectl get events -A --sort-by=.lastTimestamp
kubectl get pods -A -o wide
kubectl describe deployment istiod-1-26-3 -n istio-system
kubectl logs -n istio-system deploy/istiod-1-26-3 --tail=200
kubectl get endpointslice -n istio-system
kubectl get mutatingwebhookconfigurations -o yaml | grep -A 15 'istio.io/rev'
"$NEW_ISTIOCTL" proxy-status
"$NEW_ISTIOCTL" analyze -A
kubectl describe pod -n bookinfo "$POD"
kubectl logs -n bookinfo "$POD" -c istio-proxy --tail=200
kubectl top pods -A
```

For Istiod metrics, use the existing Prometheus/Grafana dashboards or port-forward the Istiod monitoring port in a secured maintenance session. Compare xDS push errors, rejected configs, CPU, memory, and proxy disconnects. Avoid exposing admin/metrics ports publicly.

## 13. Production best practices / acceptance checklist

- [ ] Approved maintenance/change plan, owner and rollback criteria.
- [ ] Exact original installation values and CA/trust configuration preserved.
- [ ] Release compatibility, checksums, and `istioctl x precheck` verified.
- [ ] 1.26.2 stays available throughout the canary.
- [ ] Canary Istiod 1.26.3 ready, webhook healthy, no unexpected resource takeover.
- [ ] Canary application sidecar image is 1.26.3, xDS SYNCED, no new 5xx/latency regression.
- [ ] mTLS, AuthorizationPolicy, ingress, egress, and business transactions validated.
- [ ] Gradual rollout with capacity/PDB/readiness controls.
- [ ] Gateways upgraded separately using their original management method.
- [ ] All old proxies/revision references audited before cleanup.
- [ ] Post-change monitoring, documentation, and incident handover complete.

## Official references

- [Istio canary upgrades](https://istio.io/latest/docs/setup/upgrade/canary/)
- [Istio 1.26.3 release notes](https://istio.io/latest/news/releases/1.26.x/announcing-1.26.3/)
- [Istio gateway installation and upgrades](https://istio.io/latest/docs/setup/additional-setup/gateway/)
- [Istio upgrade with Helm](https://istio.io/latest/docs/setup/upgrade/helm/)
- [Istio install with istioctl](https://istio.io/latest/docs/setup/install/istioctl/)
