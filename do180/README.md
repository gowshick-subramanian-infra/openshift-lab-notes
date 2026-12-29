# DO180 topics: running apps on OpenShift 4.22

Study notes on the skills an OpenShift administrator needs at the DO180 level.

| # | Topic | Main question |
|---|---|---|
| 01 | [Cluster tour](01-cluster-tour/) | Is this cluster healthy? |
| 02 | [oc commands](02-oc-commands/) | How do I find anything quickly? |
| 03 | [Pods and images](03-pods-and-images/) | Why won't my pod start? |
| 04 | [Apps and routes](04-apps-and-routes/) | How does traffic reach my app? |
| 05 | [Config and storage](05-config-and-storage/) | Where do settings and data live? |
| 06 | [Keep apps healthy](06-keep-apps-healthy/) | How does the app survive problems? |
| 07 | [Updates and rollbacks](07-updates-and-rollbacks/) | How do I change it safely? |
| 08 | [Break-fix](08-break-fix/) | Can I fix it against the clock? |

## Before you start

Commands start with my prompt, `[gowshick@homelab ~]$`. Don't copy that part.

```console
[gowshick@homelab ~]$ oc login <API-URL>
[gowshick@homelab ~]$ oc new-project notes-lab
```

On the Developer Sandbox, use the project you were given. You can't create new ones.

## Clean up

```console
[gowshick@homelab ~]$ oc delete project notes-lab
```
