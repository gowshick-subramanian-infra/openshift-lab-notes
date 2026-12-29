# 06: Keep apps healthy

## Probes

| Probe | Question it asks | If it fails |
|---|---|---|
| Startup | Has the app finished starting? | The container restarts after the allowed time |
| Readiness | Can it take traffic now? | The pod gets no traffic, but isn't restarted |
| Liveness | Is it stuck? | The container restarts |

```console
[gowshick@homelab ~]$ oc set probe deployment/<NAME> --readiness --get-url=http://:8080/ --period-seconds=5
[gowshick@homelab ~]$ oc set probe deployment/<NAME> --liveness --open-tcp=8080 --initial-delay-seconds=10
```

A liveness probe shouldn't check the database or another service. If that service goes down, every pod restarts and the problem gets worse.

## Requests and limits

- **Request:** what the scheduler reserves for the pod.
- **Limit:** the most it may use.
- Over the **memory** limit: the container is killed (OOMKilled, exit code 137).
- Over the **CPU** limit: it is slowed down, not killed.

```console
[gowshick@homelab ~]$ oc adm top pods
[gowshick@homelab ~]$ oc set resources deployment/<NAME> --requests=cpu=100m,memory=128Mi --limits=memory=256Mi
```

A sensible start: measure normal use, set the request near it, and leave room in the memory limit for busy times.

## Autoscaling

The horizontal pod autoscaler compares real CPU use with the **request**. Without a CPU request it can't calculate anything and shows `<unknown>`.

```console
[gowshick@homelab ~]$ oc get hpa
[gowshick@homelab ~]$ oc describe hpa <NAME>
```

## High availability

- Run at least two replicas.
- Spread them over nodes, so one node failure doesn't stop the app.
- Add a PodDisruptionBudget, so a node drain doesn't remove them all at once.

A budget with `minAvailable` equal to the number of replicas blocks node drains, and so blocks cluster updates. Leave room for one pod to move.

## Easy to get wrong

- A readiness probe on the wrong port: pods are Running, but the app is unreachable.
- A liveness probe with no startup probe on a slow app: it restarts for ever.
- Setting replicas by hand while an autoscaler is active. The autoscaler changes it back.

## Try it

**Task 1.** Apply [lab/too-little-memory.yaml](lab/too-little-memory.yaml). Find out why the pod restarts, and fix it.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc get pod -l app=hungry -o jsonpath='{.items[0].status.containerStatuses[0].lastState.terminated}{"\n"}'
[gowshick@homelab ~]$ oc set resources deployment/hungry --limits=memory=256Mi --requests=memory=200Mi
[gowshick@homelab ~]$ oc rollout status deployment/hungry
```

The app needs about 150 MiB, but its limit is 64 MiB.
</details>

**Task 2.** Apply [lab/healthy-app.yaml](lab/healthy-app.yaml). Remove `index.html` in one pod and watch what each probe does.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ POD=$(oc get pod -l app=healthy -o name | head -1)
[gowshick@homelab ~]$ oc exec $POD -- mv /tmp/site/index.html /tmp/site/gone.html
[gowshick@homelab ~]$ oc get pods -l app=healthy -w
[gowshick@homelab ~]$ oc get endpointslices -l kubernetes.io/service-name=healthy -o yaml | grep -E 'ready|address'
```

The pod becomes `0/1` and gets no traffic, but doesn't restart: readiness needs the page, while liveness only checks that the port is open. Put the file back and it recovers.
</details>
