# 02: oc commands

`oc` does everything `kubectl` does, plus OpenShift extras such as `oc login`, `oc new-app`, `oc adm` and `oc debug`.

## Where am I?

```console
[gowshick@homelab ~]$ oc whoami                 # user
[gowshick@homelab ~]$ oc whoami --show-server   # cluster
[gowshick@homelab ~]$ oc project                # current project
[gowshick@homelab ~]$ oc project <NAME>         # switch
```

Check these before changing anything. Working in the wrong project is the easiest mistake to make.

## Everyday commands

| Need | Command |
|---|---|
| List with node and IP | `oc get pods -o wide` |
| Watch changes | `oc get pods -w` |
| Full story and events | `oc describe pod <POD>` |
| Newest events last | `oc get events --sort-by=.lastTimestamp` |
| Logs of a crashed container | `oc logs <POD> --previous` |
| Shell in a pod | `oc rsh <POD>` |
| Copy a file out | `oc cp <POD>:/path/file ./file` |
| Test a port from your computer | `oc port-forward <POD> 8080:8080` |
| What can I do here? | `oc auth can-i --list` |

## Find a field without the web

```console
[gowshick@homelab ~]$ oc api-resources | grep -i route
[gowshick@homelab ~]$ oc explain route.spec.tls
[gowshick@homelab ~]$ oc explain deployment.spec.strategy --recursive
```

## Pick out exactly what you need

```console
# One value
[gowshick@homelab ~]$ oc get route <NAME> -o jsonpath='{.spec.host}{"\n"}'

# Your own columns
[gowshick@homelab ~]$ oc get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,IP:.status.podIP

# By label
[gowshick@homelab ~]$ oc get pods -l app=web

# By status
[gowshick@homelab ~]$ oc get pods -A --field-selector=status.phase=Pending
```

`status.phase` isn't the STATUS column. A pod in CrashLoopBackOff usually still has the phase `Running`, so field selectors miss it.

## Make YAML quickly

```console
[gowshick@homelab ~]$ oc create deployment web --image=<IMAGE> --dry-run=client -o yaml > web.yaml
[gowshick@homelab ~]$ oc apply -f web.yaml --dry-run=server      # ask the cluster to check it
[gowshick@homelab ~]$ oc diff -f web.yaml                        # what would change
```

## create, apply or edit?

| Command | Use it for |
|---|---|
| `oc create` | Something new. Fails if it exists |
| `oc apply` | YAML you keep in Git. Creates or updates |
| `oc edit` | A quick test. The change isn't saved in Git |
| `oc patch` | One small change in a script |

## Easy to get wrong

- `oc get all` doesn't show everything. ConfigMaps, Secrets and PVCs are missing.
- `oc delete all -l app=web` leaves the same things behind.
- `-A` means all projects. `-a` does not.

## Try it

**Task 1.** List every container image used in the current project, without duplicates.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc get pods -o jsonpath='{range .items[*].spec.containers[*]}{.image}{"\n"}{end}' | sort -u
```
</details>

**Task 2.** Show pod names and restart counts, highest last.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc get pods --sort-by='.status.containerStatuses[0].restartCount' \
  -o custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount
```
</details>
