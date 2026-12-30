# 05: Config and storage

## Keep settings out of the image

The same image should run in test and production. Only the settings change.

| | ConfigMap | Secret |
|---|---|---|
| For | Normal settings | Passwords, tokens, certificates |
| Stored as | Plain text | Base64, which is **not** encryption |
| Who can read it | Anyone with access to it | The same, so limit access with RBAC |

```console
[gowshick@homelab ~]$ oc create configmap app-settings --from-literal=MODE=practice
[gowshick@homelab ~]$ oc create secret generic app-login --from-literal=PASSWORD=change-me
[gowshick@homelab ~]$ oc set env deployment/<NAME> --from=configmap/app-settings
[gowshick@homelab ~]$ oc set volume deployment/<NAME> --add --type=secret --secret-name=app-login --mount-path=/etc/app-login
```

Don't commit real Secrets to Git. `oc extract secret/app-login --to=-` prints the values, which shows how little base64 hides.

## Do changes reach the app?

| How it's used | After you change the ConfigMap |
|---|---|
| Environment variable | Nothing happens until the pod restarts |
| Mounted file | The file changes after a short delay, but the app may need to reload it |
| Mounted with `subPath` | Nothing happens until the pod restarts |

```console
[gowshick@homelab ~]$ oc rollout restart deployment/<NAME>
```

## Storage

A container's own files are lost when the pod is replaced. Use a volume for anything worth keeping.

- **PVC:** "I need 1 GiB." The app team writes this.
- **PV:** the real disk behind it.
- **StorageClass:** creates the PV automatically.

```console
[gowshick@homelab ~]$ oc get storageclass
[gowshick@homelab ~]$ oc get pvc
[gowshick@homelab ~]$ oc set volume deployment/<NAME> --add --type=pvc --claim-size=1Gi --mount-path=/data
```

| Access mode | Meaning |
|---|---|
| ReadWriteOnce | Read and write from **one node** |
| ReadWriteMany | Read and write from many nodes. Needs shared storage such as NFS or CephFS |
| ReadOnlyMany | Read only, from many nodes |
| ReadWriteOncePod | Read and write from one pod only |

## PVC stays Pending

```console
[gowshick@homelab ~]$ oc describe pvc <NAME>
```

1. `waiting for first consumer`: normal. It binds when a pod uses it.
2. No default StorageClass, or a misspelled class name.
3. The class doesn't support the access mode you asked for.

## Deployment or StatefulSet?

Two Deployment pods that share one ReadWriteOnce volume can get stuck on different nodes. A StatefulSet gives each pod its own PVC and a fixed name, which suits databases.

For a Deployment with a ReadWriteOnce volume, use the `Recreate` strategy, so the old pod lets go of the disk first.

## Easy to get wrong

- Deleting a PVC can delete the data too. Check the reclaim policy: `oc get pv`.
- Mounting a volume over a folder hides the files the image had there.
- StatefulSet PVCs stay by default when you delete the StatefulSet.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                        CHANGE A SETTING, KEEP THE DATA
================================================================================

[ 1. CHANGE A SETTING ]
=======================
Purpose: Make sure that the app sees the new value.

  YOU CHANGE A CONFIGMAP
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. How Does the App Use It?                                                  │
│      Environment variable : restart the pods                                 │
│      Mounted file         : it changes by itself after a short delay         │
│      Mounted with subPath : restart the pods                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Restart                                                                   │
│    - oc rollout restart deployment/<NAME>                                    │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. KEEP THE DATA ]
====================
Purpose: Give the app a disk.

  THE APP NEEDS STORAGE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. PVC                                                                       │
│    - The app team asks for a size and an access mode.                        │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. StorageClass                                                              │
│    - Creates the PV automatically.                                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Pod                                                                       │
│    - Mounts the PVC. The data stays when the pod is replaced.                │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. THE PVC STAYS PENDING ]
============================
Purpose: Check in this order.

  oc describe pvc <NAME>
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. "waiting for first consumer"                                              │
│    - Normal. It binds when a pod uses it.                                    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. StorageClass                                                              │
│    - No default class, or the name is misspelled?                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Access Mode                                                               │
│    - Does the class support the one you asked for?                           │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Try it

**Task 1.** Apply [lab/settings.yaml](lab/settings.yaml). Change `MODE` to `live` and make the app see it.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc apply -f lab/settings.yaml
[gowshick@homelab ~]$ oc logs deployment/settings-demo
[gowshick@homelab ~]$ oc patch configmap app-settings -p '{"data":{"MODE":"live"}}'
[gowshick@homelab ~]$ oc rollout restart deployment/settings-demo
[gowshick@homelab ~]$ oc rollout status deployment/settings-demo
[gowshick@homelab ~]$ oc logs deployment/settings-demo
```
</details>

**Task 2.** Apply [lab/keep-data.yaml](lab/keep-data.yaml). Prove that data survives when the pod is deleted.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc apply -f lab/keep-data.yaml
[gowshick@homelab ~]$ oc rollout status deployment/keep-data
[gowshick@homelab ~]$ oc exec deployment/keep-data -- cat /data/starts.txt     # one line
[gowshick@homelab ~]$ oc delete pod -l app=keep-data
[gowshick@homelab ~]$ oc rollout status deployment/keep-data
[gowshick@homelab ~]$ oc exec deployment/keep-data -- cat /data/starts.txt     # two lines
```
</details>
