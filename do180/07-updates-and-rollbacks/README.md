# 07: Updates and rollbacks

## Two ways to replace pods

| Strategy | What happens | Use when |
|---|---|---|
| RollingUpdate (default) | New pods start before old ones stop | Two versions can run together |
| Recreate | All old pods stop first, so there is downtime | They can't, or the disk allows one pod only |

- `maxSurge`: how many extra pods may exist during the update.
- `maxUnavailable`: how many may be missing.

`maxUnavailable: 0` with a good **readiness probe** is what protects users. Without the probe, OpenShift thinks a pod is ready as soon as it starts.

## Update, watch, roll back

```console
[gowshick@homelab ~]$ oc set image deployment/web web=<NEW-IMAGE>
[gowshick@homelab ~]$ oc rollout status deployment/web
[gowshick@homelab ~]$ oc rollout history deployment/web
[gowshick@homelab ~]$ oc rollout undo deployment/web
```

Make several changes as one rollout:

```console
[gowshick@homelab ~]$ oc rollout pause deployment/web
[gowshick@homelab ~]$ oc set image deployment/web web=<NEW-IMAGE>
[gowshick@homelab ~]$ oc set resources deployment/web --limits=memory=256Mi
[gowshick@homelab ~]$ oc rollout resume deployment/web
```

If you deploy with GitOps, roll back in Git. Otherwise the GitOps tool may put the bad version back.

## Image streams

An image stream is a named pointer, inside OpenShift, to an image stored somewhere else. It gives you:

- one short name to use in the project
- a history of which exact image each tag pointed to
- the option to roll out automatically when the tag changes

```console
[gowshick@homelab ~]$ oc import-image web:stable --from=docker.io/nginxinc/nginx-unprivileged:1.27 --confirm
[gowshick@homelab ~]$ oc describe imagestream web
[gowshick@homelab ~]$ oc set image-lookup web                                     # let Deployments use the short name
[gowshick@homelab ~]$ oc set triggers deployment/web --from-image=web:stable -c web
```

Move the tag to release a new version:

```console
[gowshick@homelab ~]$ oc tag docker.io/nginxinc/nginx-unprivileged:1.28 web:stable
```

Automatic triggers are handy in test. In production, many teams prefer a person or a pipeline to decide.

## Easy to get wrong

- `oc set image` needs the **container** name before the `=`, not the Deployment name. They are often the same, which hides the mistake.
- Rolling back the Deployment doesn't roll back ConfigMaps, Secrets or database changes.
- `rollout undo` twice brings you back to the bad version.
- Changing only the number of replicas doesn't create a new revision.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                              CHANGE AN APP SAFELY
================================================================================

[ 1. RELEASE ]
==============
Purpose: Replace the pods without downtime.

  A NEW IMAGE IS READY
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Start the Update                                                          │
│    - oc set image deployment/web web=<NEW-IMAGE>                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. OpenShift Starts a New Pod                                                │
│    - With maxUnavailable: 0, the old pods keep working.                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. The Readiness Probe Decides                                               │
│      Ready     : an old pod stops. Repeat for the next one.                  │
│      Not ready : the update waits. Users stay on the old pods.               │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Watch It                                                                  │
│    - oc rollout status deployment/web                                        │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. ROLL BACK ]
================
Purpose: Return to the last good version.

  THE NEW VERSION IS BAD
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Undo                                                                      │
│    - oc rollout undo deployment/web                                          │
│    - With GitOps, roll back in Git instead.                                  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Check What Didn't Go Back                                                 │
│    - ConfigMaps, Secrets and database changes stay as they are.              │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Try it

**Task 1.** Apply [lab/release.yaml](lab/release.yaml). Release a tag that doesn't exist, check that users aren't affected, then roll back.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc apply -f lab/release.yaml
[gowshick@homelab ~]$ oc rollout status deployment/release
[gowshick@homelab ~]$ oc set image deployment/release release=docker.io/nginxinc/nginx-unprivileged:no-such-tag
[gowshick@homelab ~]$ oc get pods -l app=release          # old pods still Running, the new one can't pull its image
[gowshick@homelab ~]$ oc rollout undo deployment/release
[gowshick@homelab ~]$ oc rollout status deployment/release
```

`maxUnavailable: 0` kept every old pod until a new one was ready, and none ever was.
</details>

**Task 2.** Use an image stream so that moving a tag updates the app by itself.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc import-image release:stable --from=docker.io/nginxinc/nginx-unprivileged:1.27 --confirm
[gowshick@homelab ~]$ oc set image-lookup release
[gowshick@homelab ~]$ oc set triggers deployment/release --from-image=release:stable -c release
[gowshick@homelab ~]$ oc rollout status deployment/release
[gowshick@homelab ~]$ oc tag docker.io/nginxinc/nginx-unprivileged:1.28 release:stable
[gowshick@homelab ~]$ oc rollout status deployment/release
```
</details>
