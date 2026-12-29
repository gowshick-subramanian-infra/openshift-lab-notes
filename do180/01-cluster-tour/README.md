# 01: Cluster tour

## OpenShift and Kubernetes in short

Kubernetes runs the containers. OpenShift is Kubernetes plus the parts a company would otherwise have to add: routing, an image registry, monitoring, a web console, login, stricter security and automatic cluster updates.

| Plain Kubernetes | OpenShift adds |
|---|---|
| Namespace | **Project**: a namespace with self-service creation and default access rules |
| Ingress, needs a controller | **Route**, with a router already installed |
| Pod Security Admission | **SCC** (security context constraints) as well |
| Upgrade each part yourself | **Cluster operators** manage and update the platform |

## Who does what

- **Control plane nodes** run the API server, etcd, scheduler and controllers.
- **Compute (worker) nodes** run the applications.
- **Cluster operators** each look after one platform part, such as DNS, ingress or the console.
- Nodes run Red Hat Enterprise Linux CoreOS and are managed by the cluster. Change them through a MachineConfig, not by hand.

## Five-minute health check (admin)

```console
[gowshick@homelab ~]$ oc get clusterversion            # version, and whether an update is running
[gowshick@homelab ~]$ oc get clusteroperators          # AVAILABLE=True, DEGRADED=False is healthy
[gowshick@homelab ~]$ oc get nodes                     # every node Ready
[gowshick@homelab ~]$ oc adm top nodes                 # CPU and memory in use
[gowshick@homelab ~]$ oc get pods -A | grep -vE 'Running|Completed'
```

How to read the cluster operator columns:

| Column | Healthy | If not |
|---|---|---|
| AVAILABLE | True | The feature isn't working |
| PROGRESSING | False | A change is rolling out. Wait, then check again |
| DEGRADED | False | Something needs attention, even if it still works |

Look closer at one of them:

```console
[gowshick@homelab ~]$ oc describe clusteroperator <NAME>
```

## Check a node (admin)

```console
[gowshick@homelab ~]$ oc describe node <NODE>                  # conditions, taints, what's running
[gowshick@homelab ~]$ oc adm node-logs <NODE> -u kubelet       # kubelet log without SSH
[gowshick@homelab ~]$ oc debug node/<NODE>                     # shell on the node
sh-5.1# chroot /host                             # run this inside the debug shell
```

## Web console

- **Home → Overview:** cluster status and alerts
- **Observe → Alerting:** what is firing now
- **Compute → Nodes:** node usage and conditions
- **Workloads → Pods:** logs, events and terminal in one place

## Easy to get wrong

- A project is a namespace. `oc get ns` and `oc get projects` show the same things to an admin.
- Running pods don't prove the platform is healthy. Check the cluster operators as well.
- PROGRESSING=True during an update is normal.

## Try it

**Task 1.** Write a five-line health summary of your cluster: version, node count, unhealthy operators, failing pods and the busiest node.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc get clusterversion
[gowshick@homelab ~]$ oc get nodes --no-headers | wc -l
[gowshick@homelab ~]$ oc get clusteroperators --no-headers | awk '$3!="True" || $5!="False"'
[gowshick@homelab ~]$ oc get pods -A --no-headers | grep -vE 'Running|Completed'
[gowshick@homelab ~]$ oc adm top nodes --sort-by=cpu
```
</details>

**Task 2.** Which operator looks after Routes, and is it healthy?

<details><summary>Answer</summary>

`oc get clusteroperator ingress`. Its router pods run in the `openshift-ingress` project.
</details>
