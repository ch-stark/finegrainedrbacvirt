# Fine-grained RBAC for virtualization in ACM 2.17 and 5.0

**Grant virtualization administrators the VM permissions they need across your fleet—without handing out `cluster-admin` on every managed cluster.**

This guide answers the questions teams actually ask when configuring virtualization access in Red Hat Advanced Cluster Management (ACM): which roles exist, where to bind them, which combination matches a VMware-style VM administrator, and what still surprises people in the console.

* **Official documentation:** *Secure clusters — fine-grained RBAC* (ACM 2.17 documentation)
* **Copy-paste YAML for common personas:** `examples/` in the `ch-stark/finegrainedrbacvirt` repository

> **Warning — Do not assign retired role names:** Some older documentation still lists `kubevirt.io-acm-managed:admin`, `kubevirt.io-acm-managed:view`, `kubevirt.io-acm-hub:admin`, and `kubevirt.io-acm-hub:view`. Those ClusterRoles are **not** installed on ACM 2.17, 5.0, or later. Use the live role names in this guide.

---

## Prerequisites

Before configuring fine-grained RBAC, verify that your environment meets these requirements:

* **Matching identities:** Users, groups, and group memberships must match on the hub and on every managed cluster.
* **Self-managed hub:** The hub cluster must be self-managed.
* **Virtualization installed:** OpenShift Virtualization must be installed on the hub and on every managed cluster where you plan to manage VMs.

---

## 1. Enable fine-grained RBAC on the MultiClusterHub

Fine-grained RBAC is **not** enabled by default in ACM 2.17 or ACM 5.0. The `acm-vm-fleet:*` and `acm-vm-extended:*` ClusterRoles—as well as the `MulticlusterRoleAssignment` API—appear only after you enable the `fine-grained-rbac` component on the `MultiClusterHub`. Until that component is enabled, there are no roles to bind.

By default, the resource is named `multiclusterhub` in the `open-cluster-management` namespace:

```bash
oc patch mch multiclusterhub -n open-cluster-management --type=json \
  -p='[{"op": "add", "path": "/spec/overrides/components/-", "value": {"name": "fine-grained-rbac", "enabled": true}}]'
```

> **Note:** If `spec.overrides.components` already contains a `fine-grained-rbac` entry, update that entry to `enabled: true` instead of appending a second one.

Confirm that the component is enabled and the roles exist before binding them:

```bash
oc get mch multiclusterhub -n open-cluster-management \
  -o jsonpath='{range .spec.overrides.components[?(@.name=="fine-grained-rbac")]}{.name}{" enabled="}{.enabled}{"\n"}{end}'

oc get clusterrole acm-vm-fleet:view acm-vm-extended:view
```

---

## 2. Understand the two-plane model: Hub and spoke

ACM does not grant VM access from hub configuration alone. You always bind roles in two places:

| Plane | What you bind | What it does |
| :--- | :--- | :--- |
| **Hub** | `acm-vm-fleet:view` or `acm-vm-fleet:admin` as a `ClusterRoleBinding` on the hub | Opens the **Fleet Virtualization** tab. `acm-vm-fleet:admin` is required to drive **cross-cluster live migration** from the hub. Neither role grants `virtualmachines` permissions on a managed cluster. |
| **Spoke** | `kubevirt.io:*`, `acm-vm-extended:*`, and (today) `migrations.kubevirt.io:*`, usually through a `MulticlusterRoleAssignment` | Enforces real Kubernetes RBAC on that managed cluster. The ACM cluster proxy impersonates the same user or group. If the spoke has no `RoleBinding`, opening a VM returns **Access Denied**, even when the hub list shows the VM. |

### How a console click is authorized

1. **Hub search:** The fleet list and VM summary pages read ACM Search on the hub.
2. **Proxy tunnel:** Opening a VM, modifying it, or starting a migration tunnels through the cluster proxy to the managed cluster.
3. **Spoke evaluation:** The managed cluster evaluates the `RoleBindings` and `ClusterRoleBindings` that exist locally on that cluster.

Because of this flow, a broad hub role such as `cluster-reader` fills the VM list in the UI and then fails on click-through—the spoke never agreed.

---

## 3. Live roles: Bind both, do not assume "extends"

OpenShift Virtualization installs `kubevirt.io:view`, `kubevirt.io:edit`, and `kubevirt.io:admin`. After `fine-grained-rbac` is enabled on the `MultiClusterHub`, ACM installs **companion** ClusterRoles. Those companions do **not** include `kubevirt.io` permissions—you must bind both.

When documentation states that a role "extends" `kubevirt.io`, read that as **extra ACM console APIs you bind in addition to `kubevirt.io`**, not that the ACM role already contains `kubevirt.io`.

| Role | Where | What it is | What it is not |
| :--- | :--- | :--- | :--- |
| `acm-vm-fleet:view` | Hub `ClusterRoleBinding` | See the Virtualization tab. | VM create, edit, or delete on spokes. Cross-cluster live migration. |
| `acm-vm-fleet:admin` | Hub `ClusterRoleBinding` | Console access plus cross-cluster live migration from the hub. | VM administrator on a spoke. |
| `kubevirt.io:view`, `:edit`, `:admin` | Spoke | Core virtualization APIs. `:admin` includes the `HyperConverged` resource in `openshift-cnv`. Cross-cluster live migration requires `:admin` on **source and destination**. | ACM console extras. OpenShift `cluster-admin`. |
| `acm-vm-extended:view`, `:admin` | Spoke (same namespaces as the `kubevirt.io` role) | ACM console details, troubleshooting, and configuration in the VM UI. | Core VM create, edit, or delete. |
| `acm-vm-cluster-migration:view` | Spoke (cluster-scoped, on source **and** destination) | Readiness checks for cross-cluster live migration. | Creating VMs. The hub migration UI (`acm-vm-fleet:admin`). |
| `migrations.kubevirt.io:view`, `:storagemigrate`, `:storagemigrate-multins` | Spoke (required today for in-cluster migration UI) | Storage migrate and related console panels. Easy to omit; without it, the console looks incomplete. | Cross-cluster live migration (which stays `acm-vm-fleet:admin` + `kubevirt.io:admin` + `acm-vm-cluster-migration:view`). |

To inspect the exact permissions or verify whether a grant is too broad, run these commands **on the managed cluster**:

```bash
oc describe clusterrole kubevirt.io:admin
oc describe clusterrole acm-vm-extended:admin
oc describe clusterrole migrations.kubevirt.io:view
oc auth can-i --list --as=<user>
```

---

## 4. Personas and assignment scaling

Hub bindings are `ClusterRoleBindings` on the hub, while `MulticlusterRoleAssignment` creates the spoke `RoleBindings` and `ClusterRoleBindings`.

### Example: Former VMware administrators

The most common request is full VM administration without OpenShift `cluster-admin`:

* **Hub:** Bind `acm-vm-fleet:view`. Add `acm-vm-fleet:admin` only if cross-cluster live migration is required.
* **Spoke:** Bind `kubevirt.io:admin` **and** `acm-vm-extended:admin` in the target VM namespaces. Today, also bind the three `migrations.kubevirt.io:*` roles if the in-cluster migration UI is in scope.
* **Avoid:** Do not assign `cluster-admin`, do not assign the retired `kubevirt.io-acm-managed:admin` name, and do not use hub `cluster-reader` as a substitute.

### Keeping assignments within limits

Until ACM splits the `MulticlusterRoleAssignment` payload, keep the number of assignments down:

* **Prefer groups** over creating one assignment per user.
* **Consolidate objects:** Prefer one `MulticlusterRoleAssignment` with several `roleAssignments` over many separate objects for the same subject.
* **Handle overflow carefully:** If you are already over the limit, some bindings can be placed in a per-cluster `ClusterPermission` by hand—treat that as overflow, not the primary design.
* **Never fall back to broad hub roles:** Do not work around the limit by granting `cluster-admin` or `cluster-reader` on the hub; that only restores a list of VMs the user cannot open.

---

## 5. Watch out for implicit VM access from namespace `admin`

Fine-grained RBAC **adds** explicit grants. By default, OpenShift Virtualization still **aggregates** `kubevirt.io:admin`, `:edit`, and `:view` into the built-in namespace `admin`, `edit`, and `view` ClusterRoles. As a result, a namespace `admin` can manage VMs with no ACM assignment at all.

OpenShift Virtualization 4.22 introduces an opt-out as **Developer Preview** (not covered in OpenShift product documentation). On the `HyperConverged` resource, set `spec.roleAggregationStrategy` to `Manual` (the historical default is `AggregateToDefault`).

Confirm the field on your cluster:

```bash
oc explain hyperconverged.spec.roleAggregationStrategy
```

Once set to `Manual`, an explicit `kubevirt.io:*` `RoleBinding` (or a `MulticlusterRoleAssignment`) becomes the only VM grant.

> **Important:** Flip `spec.roleAggregationStrategy` to `Manual` **after** your explicit bindings exist, or namespace admins will lose VM access. Do not patch aggregation labels off the ClusterRoles manually—the operator will put them back.

For fleet-wide steps, including a `ConfigurationPolicy` example, see `disable-role-aggregation.md` in the repository.

---

## 6. Recommended apply order

1. **Enable the component:** Turn on `fine-grained-rbac` on the `MultiClusterHub` (it is off by default).
2. **Align identities:** Ensure the same users and groups exist on the hub and on all managed clusters.
3. **Bind the hub role:** Create a hub `ClusterRoleBinding` for `acm-vm-fleet:view` or `acm-vm-fleet:admin`.
4. **Bind spoke roles:** Create a `MulticlusterRoleAssignment` in a namespace that has a `ManagedClusterSetBinding` for the `Placement` cluster set (prefer groups and fewer objects).
5. **Verify spoke bindings:** Confirm the `RoleBindings` exist on each managed cluster.
6. **Test effective permissions:** Run `oc auth can-i get virtualmachines -n <namespace> --as=<user>` on the **managed cluster**, not only on the hub.
7. **Opt out of aggregation (optional):** If you need deny-by-default VM access, set `spec.roleAggregationStrategy: Manual` on OpenShift Virtualization 4.22 or later **after** step 4.

---

## Summary

* **Two planes are mandatory:** Hub roles (`acm-vm-fleet:*`) control the Fleet Virtualization tab and cross-cluster migration UI, while spoke roles (`kubevirt.io:*`, `acm-vm-extended:*`, and `migrations.kubevirt.io:*`) enforce actual VM access.
* **Bind companions explicitly:** ACM's `acm-vm-extended:*` roles complement—rather than include—core `kubevirt.io:*` permissions.
* **Verify on the spoke:** Always test `oc auth can-i` on the managed cluster, and wait until explicit bindings are in place before opting out of default role aggregation.
