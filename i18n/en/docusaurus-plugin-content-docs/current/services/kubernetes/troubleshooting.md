---
sidebar_position: 7
title: "Troubleshooting — Kubernetes"
sidebar_label: Troubleshooting
description: "Fix common Hikube Kubernetes problems: a cluster stuck in creation, quota, a refused or expired kubeconfig, NotReady nodes, and pods or PVCs in Pending."
---

# Troubleshooting — Kubernetes

### The cluster stays in creation or changes to Error

**Cause**: provisioning of the control plane or the nodes does not complete, or the platform could not apply the last change to the cluster. In the latter case, the cluster changes to the **Error** status; it may keep running with its previous configuration.

**Solution**:

1. In **Infrastructure** > **Kubernetes**, check the cluster status. A newly created cluster goes from **Creating** to **Ready** in a few minutes. The list's status filter can show **Ready** or **Error** clusters.
2. On the detail page, check in **Node Pools** that nodes are becoming active.
3. If the status does not change, or if the cluster is in **Error**, [contact support](mailto:support@hidora.io), specifying the cluster name and the project.

The console shows the cause under the cluster status. The API gives it in `statusDetail.reason`:

| Cause shown | `statusDetail.reason` | What to do |
|---|---|---|
| **Waiting for nodes** | `nodes_not_joined` | Wait a few minutes after a creation or a change; beyond that, contact support |
| **Replacing nodes** | `nodes_replacing` | Nothing: a normal operation, for example after a change of version or instance type |
| **Quota reached** | `quota_exceeded` | Free up resources in the project, reduce the node groups or ask for more quota |
| **Node in error** | `node_failed` | Contact support if this persists |
| **Component failed** | `addon_failed` | The network, name resolution or storage of the cluster may be disrupted: contact support if this persists |
| **Change not applied** | `update_failed` | Check the last change and try again |
| **Creation failed** | `install_failed` | Check the configuration, then contact support if this persists |
| **Components unavailable** | `workloads_not_ready` | Contact support if this persists |

---

### Creating the first cluster waits on "Preparing the Kubernetes environment"

**Cause**: the first cluster of a project can only be created once the project's Kubernetes environment is ready, which takes a few minutes. A later cluster may briefly hit the same wait, during a change to the project such as a quota change.

**Solution**:

1. Keep the wizard open: it shows "Preparing the project's Kubernetes environment; creation will resume automatically." and retries the creation on its own, without losing your configuration. The **Cancel** button stops the wait.
2. If the console shows "The project's Kubernetes environment is still not ready. Your configuration is kept: try again in a few minutes.", click **Create cluster** again a few minutes later.
3. If the console shows **Error during creation** with a message asking you to contact support (for example "The project's Kubernetes environment failed to deploy. Contact support."), do not try again: [contact support](mailto:support@hidora.io), specifying the project.

If you create your clusters through the API, these cases match the error codes `70205` (environment being prepared: send the same request again a few minutes later), `70207` and `70208` (do not retry, contact support).

---

### The wizard blocks creation (quota)

**Cause**: the project does not have enough CPU, memory or storage quota. The quota is calculated on the control plane and on the **maximum number** of nodes of each group, including the node disk ("Storage quota exceeded for this project (including maximum auto-scaling)").

**Solution**:

1. Check the wizard's **Project Quotas** gauges to identify the exceeded resource.
2. Reduce the **Maximum nodes**, the instance type or the **Node disk size** of the groups.
3. If the need is real, ask support for a quota increase.

---

### The kubeconfig download fails

**Cause**: the console shows "Could not download the kubeconfig file." when the cluster is not ready yet or the service is temporarily unavailable.

**Solution**:

1. Wait until the cluster has the **Ready** status.
2. Click **Kubeconfig** again in the **Actions** section of the detail page.
3. If the error persists, contact support.

---

### The Kubeconfig button is disabled or the download is refused

**Cause**: the kubeconfig grants administrator access to the cluster; downloading it is reserved for project administrators. For other members, the **Kubeconfig** button is disabled with the note "Reserved for project administrators." If the platform refuses the request, the console shows "The kubeconfig grants administrator access to the cluster: it is reserved for project administrators."

**Solution**:

1. Contact a project administrator.
2. For limited access to the cluster, an administrator can also create a dedicated account for you with RBAC in the cluster (see [Access and tools](./how-to/toolbox.md)).

---

### Expired or invalid kubeconfig

**Cause**: `kubectl` returns `x509: certificate has expired`, `Unauthorized`, or can no longer reach the server (file from a cluster that was deleted and then recreated, for example).

**Solution**:

1. Download a new kubeconfig from the cluster detail page (**Kubeconfig** button).
2. Replace the old file:
   ```bash
   export KUBECONFIG=~/Downloads/kubeconfig-<cluster-name>.yaml
   ```
3. Check connectivity:
   ```bash
   kubectl cluster-info
   ```

---

### Nodes in NotReady state

**Cause**: one or more nodes no longer respond to the control plane. This may be due to insufficient resources, a full node disk or a kubelet failure.

**Solution**:

1. Check the state of the nodes and their conditions:
   ```bash
   kubectl get nodes
   kubectl describe node <node-name>
   ```
2. Check the events to identify the cause (`DiskPressure`, `MemoryPressure`, `PIDPressure`):
   ```bash
   kubectl get events -A --sort-by='.lastTimestamp'
   ```
3. In case of `DiskPressure`, increase the group's **Node disk size** (**Edit** > **Node groups**).
4. Check that the instance type provides enough resources for the deployed workloads.
5. If the problem persists, contact support.

---

### Pods in Pending (insufficient resources)

**Cause**: no node has enough CPU or memory to schedule the pod.

**Solution**:

1. Identify the reason for the Pending state:
   ```bash
   kubectl describe pod <pod-name>
   ```
   Look for the `FailedScheduling` message in the events.
2. Check the resources available on the nodes:
   ```bash
   kubectl top nodes
   ```
3. If the nodes are saturated while the group has reached its maximum, increase the **Maximum nodes** (**Edit** > **Node groups**), or add a group with a larger instance type.
4. If the pod is blocked on a PVC, check that the PVC is provisioned:
   ```bash
   kubectl get pvc
   ```

---

### Ingress returns 404 or does not respond

**Cause**: the Ingress resource is misconfigured, the Ingress NGINX addon is not enabled, or no node group hosts the controller.

**Solution**:

1. On the cluster detail page, check that **Ingress NGINX** appears in the **Extensions** section. Otherwise, enable it via **Edit** > **Extensions & Addons**.
2. Check that at least one node group has **Internet traffic entry (public IP)** enabled and that the controller has an external IP:
   ```bash
   kubectl get svc -A | grep ingress-nginx-controller
   ```
3. Check that `ingressClassName` is specified in your Ingress:
   ```yaml title="ingress.yaml"
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: my-app
   spec:
     ingressClassName: nginx
     rules:
       - host: app.example.com
         http:
           paths:
             - path: /
               pathType: Prefix
               backend:
                 service:
                   name: my-app-svc
                   port:
                     number: 80
   ```
4. Check that the backend (Service and pods) is working:
   ```bash
   kubectl get pods -l app=my-app
   kubectl get svc my-app-svc
   ```
5. Check that your DNS record points to the controller's external IP, and check the host and path configuration in the Ingress rule.

---

### A pod cannot reach a managed database in the project {#base-managee-injoignable}

**Cause**: depending on the client message, the database name is not yet resolved, the password is refused, or the database is not in the same project as the cluster.

**Solution**:

1. `could not translate host name` (or equivalent) in the very first minutes of the cluster: the cluster DNS is still starting. Retry the connection a minute later.
2. Check that the host used is the full name from the **Internal** zone of the **Connection and Databases** card, copied with the copy button, without shortening it.
3. `password authentication failed`: the password does not match the user. Check it, or change it from the database's **Users** tab (**Actions** → **Change Password**), then update the `Secret` that holds it.
4. Timeout: check that the database and the cluster are in the **same project**. The internal host cannot be reached from another project; for a database in another project, enable its **External access**.

---

### PVC in Pending state

**Cause**: the requested storage class does not exist in the cluster or the storage capacity is insufficient.

**Solution**:

1. List the storage classes available in the cluster:
   ```bash
   kubectl get storageclass
   ```
2. Make sure the name used in your PVC matches an existing class, for example `replicated`:
   ```yaml title="pvc.yaml"
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: my-data
   spec:
     accessModes:
       - ReadWriteOnce
     storageClassName: replicated
     resources:
       requests:
         storage: 10Gi
   ```
3. Check the events related to the PVC:
   ```bash
   kubectl describe pvc my-data
   ```
4. If the capacity is insufficient, reduce the requested size or contact Hikube support.

---

### Saving changes fails

**Cause**: the console shows an error after **Save**, for example "Conflict during the update (e.g. resource in use)." or a validation message.

**Solution**:

1. Read the message: it indicates the field to correct (for example, GPUs added to an existing group, maximum lower than minimum, invalid override YAML, version lower than the current one).
   A downgrade to a lower Kubernetes version is refused (`version downgrades are not supported`, code `70206`): choose the current version or a higher one.
2. In case of conflict, wait for the current operation on the cluster to finish, reload the edit page and try again.
3. To add GPUs, create a new node group rather than modifying an existing group without GPUs.
