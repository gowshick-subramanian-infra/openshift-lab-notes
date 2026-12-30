# 03: Pods and images

## Container, pod, image

- **Image:** the packaged app.
- **Container:** a running copy of the image.
- **Pod:** one or more containers that share an IP address and can share volumes. OpenShift schedules pods, not single containers.

## Why an image works in Docker but not on OpenShift

By default OpenShift runs containers under the `restricted-v2` SCC. The container:

- gets a **random high user ID**, whatever the image asks for
- belongs to group **0** (root group), which has no special rights by itself
- can't gain extra privileges

So an image fails if it expects to be root, or writes to folders that only one user can write to. An image is ready for OpenShift when group 0 can write to the folders it needs, and it listens on a port above 1024.

```console
[gowshick@homelab ~]$ oc get pod <POD> -o jsonpath='{.metadata.annotations.openshift\.io/scc}{"\n"}'
[gowshick@homelab ~]$ oc exec <POD> -- id
```

**Fix the image or choose a better one.** Giving the service account the `anyuid` SCC removes a protection, so it should be a last resort that someone has approved.

## Look at an image before using it

```console
[gowshick@homelab ~]$ oc image info <IMAGE>
```

Check the exposed ports, user, entry point and architecture.

## Tag or digest?

- A **tag** such as `:1.27` can be moved to a different image later.
- A **digest** such as `@sha256:...` always means the same image.

Avoid `:latest` in production, because two pods can end up running different versions.

## Pod won't start: read the status first

| STATUS | Look at | Usual reason |
|---|---|---|
| Pending | `oc describe pod` | No node fits, or a PVC isn't bound |
| ImagePullBackOff | `oc describe pod` | Wrong name or tag, no pull secret, rate limit |
| CreateContainerConfigError | `oc describe pod` | ConfigMap or Secret is missing |
| CrashLoopBackOff | `oc logs --previous` | App exits: bad command, permissions, missing setting |
| OOMKilled | `oc describe pod` | Memory limit reached |

## Get inside a pod that keeps crashing

```console
[gowshick@homelab ~]$ oc debug deployment/<NAME>             # same pod, but starts a shell instead of the app
[gowshick@homelab ~]$ oc debug deployment/<NAME> --as-root   # needs permission; useful to compare
```

If the app starts by hand with `--as-root` but not without it, you have a permissions problem.

## Easy to get wrong

- Editing or deleting the pod when a Deployment owns it. Change the Deployment.
- Reading `oc logs` without `--previous`, and seeing only the newest attempt.
- `EXPOSE` in an image only documents a port. It doesn't open anything.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                            WHY WON'T MY POD START?
================================================================================

[ 1. READ THE STATUS ]
======================
Purpose: Let the status choose the command.

  oc get pods
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Which Status?                                                             │
│      Pending                    : oc describe pod. Node or PVC               │
│      ImagePullBackOff           : oc describe pod. Name, login, limit        │
│      CreateContainerConfigError : oc describe pod. ConfigMap or Secret       │
│      CrashLoopBackOff           : oc logs --previous                         │
│      OOMKilled                  : oc describe pod. Memory limit              │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. "PERMISSION DENIED" ]
==========================
Purpose: Check if the image expects to be root.

  THE LOG SHOWS A PERMISSION ERROR
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Know the Rule                                                             │
│    - restricted-v2 gives the container a random user ID, in group 0.         │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Test It                                                                   │
│    - oc debug deployment/<NAME>                                              │
│    - oc debug deployment/<NAME> --as-root   (needs permission)               │
│    - It works only as root: this is a permissions problem.                   │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Fix the Image                                                             │
│    - Group 0 can write to the folders. The port is above 1024.               │
│    - Or use an unprivileged image.                                           │
│    - The anyuid SCC is a last resort that someone has approved.              │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Try it

**Task.** Apply [lab/needs-root.yaml](lab/needs-root.yaml). The pod crashes. Find out why, and fix it **without** changing any SCC.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc apply -f lab/needs-root.yaml
[gowshick@homelab ~]$ oc logs deployment/webserver --previous     # "Permission denied" while creating a folder
[gowshick@homelab ~]$ oc apply -f lab/runs-as-anyone.yaml
[gowshick@homelab ~]$ oc rollout status deployment/webserver
```

The standard nginx image expects root: it writes to `/var/cache/nginx` and listens on port 80. The unprivileged image writes to `/tmp` and listens on 8080.
</details>
