# Fine-grained RBAC for OpenShift Virtualization with RHACM

Running virtual machines across several OpenShift clusters changes how teams manage access. A virtualization administrator might need to maintain VMs for one application, an operations team might only need to restart them, and a support team might need read-only access. Giving all three groups the same broad role is convenient, but it grants permissions their work does not require.

The fleet virtualization console in **Red Hat Advanced Cluster Management for Kubernetes (RHACM)** brings VM management across clusters into a central view. Fine-grained role-based access control (RBAC) lets platform engineers define which users can work with which VMs, in which namespaces, and on which clusters.

This article uses RHACM 5.0 to show how those decisions fit together: define roles around daily responsibilities, assign them to specific namespaces across selected clusters, and review the hub permissions that provide access to the fleet console. Governance policies can distribute the role definitions, while access assignments determine who receives them.

## Start with the work each team performs

A useful access model begins with tasks. Consider three responsibilities:

| Access tier | Required access | Outside this tier |
| --- | --- | --- |
| VM maintainer | Read, create, and modify VMs; start, stop, and restart them | VM deletion and console/VNC access |
| Lifecycle operator | Read VMs; start, stop, and restart existing VMs | VM creation, configuration changes, deletion, and console/VNC access |
| Viewer | Read virtualization resources | Changes to VMs and access to their consoles |

These are example tiers, rather than a complete list of virtualization personas. A team responsible for guest troubleshooting might need console access. A team responsible for provisioning disks might need additional storage permissions. Grant those capabilities when the workflow requires them and review their scope separately.

The operator-provided `kubevirt.io:view` role supplies the read baseline. Custom roles can add the specific operations required by maintainers and lifecycle operators. Starting with the broader `kubevirt.io:edit` role would also include capabilities such as VM deletion and console access. Inspect the installed roles when deciding which baseline to use. [Virtualization role definitions](https://github.com/kubevirt/kubevirt/blob/main/pkg/virt-operator/resource/generate/rbac/cluster.go)

Kubernetes RBAC is additive: a narrower role does not cancel permissions granted elsewhere. Check all of a user's group memberships and bindings when assessing effective access. [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

VM maintenance also requires trust. A user who can change a VM specification might be able to reference namespace PVCs, Secrets, or ConfigMaps, supply cloud-init content, or request devices, depending on the installed configuration. Review storage, networking, and admission controls alongside RBAC. Removing the `delete` verb alone does not make VM modification harmless.

## Separate role definitions from access assignments

A role answers what someone may do. An assignment answers who may do it and where.

RHACM governance policies can distribute consistent role definitions to selected clusters. A `MulticlusterRoleAssignment` (MRA) then associates a user or group with those roles, target namespaces, and a cluster selection. This separation lets a platform team review a change to permissions independently from a change to the teams or clusters receiving them.

There are three parts to consider:

| Part | Purpose |
| --- | --- |
| Role definitions | Describe the permitted API operations; make custom roles available on the hub and relevant managed clusters |
| Workload assignments | Grant those permissions in named namespaces on selected managed clusters |
| Hub console permissions | Provide access to the fleet virtualization console and its discovery APIs |

The last part needs particular attention. Namespace-scoped assignments on managed clusters do not constrain a separate ClusterRoleBinding on the hub. A complete review must cover both the workload permissions and the hub grant.

Before configuring access, use a supported combination of RHACM and OpenShift Virtualization, install the required virtualization components, and ensure that users, groups, and memberships match across the hub and managed clusters. The [RHACM 5.0 setup procedure](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0/html/secure_clusters/securing-cluster-intro#fine-grain-enable) describes these prerequisites and the `fine-grained-rbac` component.

## Give lifecycle operators only the operations they need

For a team that restarts existing VMs, the additional role can be small:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: custom-vm-lifecycle
  labels:
    rbac.open-cluster-management.io/filter: vm-clusterroles
    clusterview.open-cluster-management.io/discoverable: 'true'
    rbac.open-cluster-management.io/custom-role: 'true'
rules:
- apiGroups: ["subresources.kubevirt.io"]
  resources:
  - virtualmachines/start
  - virtualmachines/stop
  - virtualmachines/restart
  verbs: ["update"]
```

This role adds lifecycle operations. Read access comes from a separate assignment of `kubevirt.io:view` in the same workload namespace. The labels follow the [RHACM custom-role workflow](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0/html/secure_clusters/securing-cluster-intro#fine-grain-mca-custom); distributing the role remains a separate step.

A maintainer role can add these VM permissions alongside the lifecycle rules:

```yaml
- apiGroups: ["kubevirt.io"]
  resources: ["virtualmachines"]
  verbs: ["create", "update", "patch"]
```

The distinction is easy to review: one team can change VM configuration, while the other can operate an existing VM. Neither custom rule set grants deletion or console/VNC access. Other roles assigned to the same users can still expand those permissions.

Permission to create a VM object does not necessarily cover every action in a provisioning wizard. Disk import, network attachment, and storage provisioning can require additional permissions. Test the workflow you intend to offer, starting with pre-provisioned resources where appropriate.

## Make the namespace boundary explicit

The following MRA assigns the read baseline and lifecycle role to `tenant-b-operators` in `tenant-b-namespace`. The Placement named `vm-rbac-spokes` selects the managed clusters where that access applies.

```yaml
apiVersion: rbac.open-cluster-management.io/v1beta1
kind: MulticlusterRoleAssignment
metadata:
  name: tenant-b-vm-access
  namespace: policies
spec:
  subject:
    kind: Group
    name: tenant-b-operators
  roleAssignments:
  - name: tenant-b-view
    clusterRole: kubevirt.io:view
    targetNamespaces:
    - tenant-b-namespace
    clusterSelection:
      type: placements
      placements:
      - name: vm-rbac-spokes
        namespace: policies
  - name: tenant-b-lifecycle
    clusterRole: custom-vm-lifecycle
    targetNamespaces:
    - tenant-b-namespace
    clusterSelection:
      type: placements
      placements:
      - name: vm-rbac-spokes
        namespace: policies
```

The MRA's own namespace, `policies`, is a management location on the hub. It is not the workload-access boundary. That boundary is expressed by `targetNamespaces` and the selected clusters.

**Keep `targetNamespaces` populated.** An omitted or empty value creates a cluster-wide binding instead of namespace-scoped RoleBindings. This changes the scope of the grant substantially. [RHACM binding scope](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0/html/secure_clusters/securing-cluster-intro#fine-grain-mca-binding)

Create workload namespaces through the platform's normal provisioning process. Granting access to a namespace does not require granting the team permission to create namespaces or discover all namespaces on the cluster.

Cluster selection deserves the same review as the role itself. Changing a Placement or a label used by its selectors can extend access to another cluster without changing the MRA. Limit who can make those changes and inspect the resulting placement decisions before granting access.

## Harden the hub

A shared hub can run both RHACM management services and application workloads. In that topology, a broad hub role can expose resources outside a VM administrator's assigned projects, even when managed-cluster assignments are scoped correctly.

The [RHACM 5.0 role descriptions](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0/html/secure_clusters/securing-cluster-intro#fine-grain-roles-descriptions) identify `acm-vm-fleet:view` as the prerequisite role for fleet-console visibility.

There is a RFE that requests a built-in role for VM administrators with a narrower scope. **The proposed permissions can already be configured as a custom ClusterRole.** This is a customer-managed configuration to validate against the installed versions; the role below is not a shipped RHACM role but can be added.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: acm-vm-fleet:view-vm-administrators
rules:
- apiGroups: ["clusterview.open-cluster-management.io"]
  resources: ["managedclusters"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["cluster.open-cluster-management.io"]
  resources: ["managedclusters"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["clusterview.open-cluster-management.io"]
  resources: ["userpermissions"]
  verbs: ["list"]
- apiGroups: ["instancetype.kubevirt.io"]
  resources: ["virtualmachineclusterinstancetypes"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["template.openshift.io"]
  resources: ["templates", "processedtemplates"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["cdi.kubevirt.io"]
  resources: ["datasources"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["hco.kubevirt.io"]
  resources: ["hyperconvergeds"]
  verbs: ["get", "list", "watch"]
```

This role contains no direct permissions for VMs, Pods, ConfigMaps, Secrets, namespaces, Users, or Groups. Keep the product-managed roles intact and grant the custom role to the workload groups that need the restricted console access. For example:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: tenant-b-fleet-view-restricted
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: acm-vm-fleet:view-vm-administrators
subjects:
- kind: Group
  apiGroup: rbac.authorization.k8s.io
  name: tenant-b-operators
```

VM permissions still come from the workload assignments. If teams should have no access to hub-hosted VMs, keep the self-managed hub, usually `local-cluster`, outside their workload placement and check for other hub grants.

The proposed console role still provides shared visibility. Managed-cluster discovery remains, and a ClusterRoleBinding grants its permissions for namespaced resources across the hub. That includes templates, processed templates, data sources, and HyperConverged resources. Review their contents and the cluster metadata exposed by discovery. If this exceeds the permitted scope, refine the permissions and namespace bindings, then repeat console testing. [Kubernetes binding scope](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#rolebinding-and-clusterrolebinding)

When replacing an existing broad grant, remove that grant from the affected workload users and groups. Adding the restricted binding alone leaves the broader permissions in place. Use a new binding name or delete and recreate the original binding, because Kubernetes makes `roleRef` immutable. Update any policy or GitOps source that would otherwise recreate the old grant. Preserve grants intentionally used by platform administrators.

## Lessons learnt

RHACM provides namespace-level RBAC for virtual machines across selected clusters. Teams can receive the permissions they need for their own workloads without receiving administrative access to the entire cluster.

Default virtualization roles provide a starting point. Custom roles let you tailor access to responsibilities such as VM maintenance, lifecycle operations, and read-only support.

The hub needs protection too, especially when it also hosts VMs. The custom console role shown above is an example of how to reduce hub access further. It is a customer-managed option that needs validation against your installed versions.

We recommend managing RBAC through GitOps, governance policies, and PolicyGenerator. Keep role definitions and access assignments in Git, review changes, and use policies to distribute them consistently. Verify both granted access and revocation on the target clusters.

For a worked configuration, see the [companion example](https://github.com/ch-stark/finegrainedrbacvirt/tree/acm5-rbac-reference-v3/vm-rbac-example). Its baseline console grant uses `acm-vm-fleet:view`; adapt it to the restricted hub role described here when required.
