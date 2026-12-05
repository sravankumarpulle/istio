# Istio Revision Tags and Namespace Labels

This guide explains Istio revisions, revision tags, Kubernetes namespace
labels, and how they support controlled Istio upgrades. The examples use
an Istio 1.26.3 installation with Ambient Mesh.

## 1. What is an Istio revision?

An Istio revision identifies a particular Istio control-plane
installation.

For example, two Istio control planes can coexist in the same Kubernetes
cluster:

  ----------------------------------------------------------------------------------
  Control plane           Example pod                        Revision
  ----------------------- ---------------------------------- -----------------------
  Original installation   `istiod-5889b8c87b-ldxdv`          `default`

  Revision-specific       `istiod-1-26-3-68b9494d8f-qrrkh`   `1-26-3`
  installation                                               
  ----------------------------------------------------------------------------------

Both control planes can run in the same `istio-system` namespace.

### Why is this useful?

Imagine an enterprise is running Istio 1.25.0 in production and wants to
upgrade to 1.26.3. Rather than moving every application at once, the
team can install the new control plane alongside the old one and migrate
workloads in stages.

This is the basis of a revision-based canary upgrade.

## 2. What is an Istio revision tag?

A revision tag is a human-readable alias that points to a specific Istio
revision.

For example:

``` text
TAG       REVISION
default   default
latest    1-26-3
```

Think of a revision tag as a symbolic alias:

``` text
latest
  |
  v
revision 1-26-3
  |
  v
istiod-1-26-3-68b9494d8f-qrrkh
```

Create or update the tag with:

``` bash
istioctl tag set latest --revision 1-26-3 --overwrite
```

The `--overwrite` option updates the mapping if the tag already exists.

### Why use revision tags?

Suppose several namespaces use the `latest` tag:

``` text
test       -> latest
hello      -> latest
payment    -> latest
orders     -> latest
```

Initially, the tag might point to:

``` text
latest -> 1-26-3
```

After installing and validating a newer control-plane revision, the team
can repoint the tag:

``` bash
istioctl tag set latest --revision 1-27-0 --overwrite
```

Namespaces labelled with `istio.io/rev=latest` do not need their
revision label changed just because the tag target changes.

**Important:** Changing a tag does not, by itself, migrate existing
proxies or restart workloads. Follow the appropriate rollout and
migration procedure for the data-plane mode in use.

## 3. What are namespace labels?

Kubernetes namespace labels tell Istio how to treat workloads in that
namespace.

In this example, the `test` namespace has two distinct labels:

``` yaml
apiVersion: v1
kind: Namespace
metadata:
  name: test
  labels:
    istio.io/rev: latest
    istio.io/dataplane-mode: ambient
```

The `hello` namespace can use the same labels.

  -----------------------------------------------------------------------
  Label                               Purpose
  ----------------------------------- -----------------------------------
  `istio.io/rev=latest`               Associates the namespace with the
                                      Istio revision tag named `latest`.

  `istio.io/dataplane-mode=ambient`   Enrolls eligible workloads in the
                                      namespace into Ambient Mesh.
  -----------------------------------------------------------------------

### Why set `istio.io/rev=latest`?

The revision label selects the revision tag used for revision-based
Istio control-plane association and, in sidecar mode, automatic sidecar
injection.

The Ambient enrollment label has a different purpose: it opts workloads
into Ambient Mesh. The revision label does **not** enable Ambient
traffic redirection.

Apply the labels:

``` bash
kubectl label namespace test istio.io/rev=latest --overwrite
kubectl label namespace hello istio.io/rev=latest --overwrite
```

Check them:

``` bash
kubectl get namespace test hello --show-labels
```

For a concise revision-label view:

``` bash
kubectl get namespace test hello -L istio.io/rev,istio.io/dataplane-mode
```

## 4. How the pieces fit together

The intended configuration is:

``` text
Revision tag:
  latest -> 1-26-3

Namespaces:
  test  : istio.io/rev=latest
          istio.io/dataplane-mode=ambient

  hello : istio.io/rev=latest
          istio.io/dataplane-mode=ambient

Control plane:
  istiod revision 1-26-3

Ambient data plane:
  Istio CNI + ztunnel
```

The two namespace labels have separate responsibilities:

-   `istio.io/rev=latest` selects the revision tag.
-   `istio.io/dataplane-mode=ambient` enrolls workloads in Ambient Mesh.

**Important:** Updating a namespace revision label does not
automatically migrate existing Ambient workloads to a different
control-plane revision. Check the Istio version's supported Ambient
revision-migration procedure before changing revisions in a live
environment.

## 5. Enterprise example: revision-based canary upgrade

Suppose an enterprise has these namespaces:

  Namespace    Revision label
  ------------ ----------------
  `payment`    `stable`
  `orders`     `stable`
  `customer`   `latest`
  `test`       `latest`
  `hello`      `latest`

The tags could initially point to:

``` text
stable -> 1-25-0
latest -> 1-26-3
```

The team can validate Istio 1.26.3 with test workloads while keeping
workloads assigned to `stable` on the older control-plane revision.

After testing, the team can migrate production namespaces in a
controlled sequence. Later, after installing and validating Istio
1.27.0, the team can repoint `latest`:

``` bash
istioctl tag set latest --revision 1-27-0 --overwrite
```

This is a revision-based canary upgrade approach.

### Production considerations

-   Install and validate the new control-plane revision before moving
    workloads to it.
-   Confirm that the revision tag points to the intended revision.
-   Plan workload restarts or rollouts where required; existing sidecars
    are not automatically replaced by changing a tag.
-   For Ambient Mesh, follow the documented revision and workload
    migration procedure for the installed Istio version.
-   Validate certificates, policies, telemetry, and service-to-service
    communication after migration.
-   Keep the old control plane until migration and rollback requirements
    have been satisfied.

## 6. Useful commands

  ---------------------------------------------------------------------------------------------------------
  Purpose                             Command
  ----------------------------------- ---------------------------------------------------------------------
  List revision tags                  `istioctl tag list`

  Create a tag                        `istioctl tag set latest --revision 1-26-3`

  Update an existing tag              `istioctl tag set latest --revision 1-26-3 --overwrite`

  Show namespace labels               `kubectl get ns --show-labels`

  Show selected namespace labels      `kubectl get ns test hello -L istio.io/rev,istio.io/dataplane-mode`

  Add a revision label                `kubectl label ns test istio.io/rev=latest --overwrite`

  Remove a revision label             `kubectl label ns test istio.io/rev-`

  List Istiod pods and revisions      `kubectl get pods -n istio-system -l app=istiod -L istio.io/rev`

  Check control-plane and data-plane  `istioctl version`
  versions                            
  ---------------------------------------------------------------------------------------------------------

## 7. Interview question

**Q: Why use Istio revision tags instead of assigning a revision number
directly to every namespace?**

**Suggested answer:**

"We use Istio revision tags to simplify control-plane revision
management and support canary upgrades. Instead of changing every
namespace label when we move to a new revision, we can assign a stable
tag such as `latest` to namespaces. The tag points to a specific Istio
control-plane revision. We can install a new revision, validate it, and
then update the tag mapping. This reduces manual namespace-label changes
and makes staged upgrades easier to manage. Existing workloads still
need the appropriate rollout or migration procedure."

## 8. Practical next exercise

Use the `test` and `hello` namespaces to compare revision selection with
Ambient Mesh enrollment.

1.  Check the revision tag mapping with `istioctl tag list`.
2.  Check namespace labels with
    `kubectl get ns test hello --show-labels`.
3.  Confirm Ambient enrollment and ztunnel redirection for the
    workloads.
4.  Inspect which Istiod revisions are running.
5.  Review the supported migration steps before moving an existing
    workload between revisions.

The key distinction to remember is that **revision selection** and
**Ambient Mesh enrollment** are separate configuration concerns.
