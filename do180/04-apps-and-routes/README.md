# 04: Apps and routes

## The path of a request

```text
browser → DNS → router → Route → Service → pod
```

The Route tells the router which Service a host name belongs to. The router then sends traffic straight to the pod IPs behind that Service.

## Three ways to deploy

```console
[gowshick@homelab ~]$ oc new-app --name web --image=<IMAGE>                    # quick: Deployment, Service, image stream
[gowshick@homelab ~]$ oc create deployment web --image=<IMAGE> --replicas=2    # only the Deployment
[gowshick@homelab ~]$ oc apply -f lab/web.yaml                                 # best: repeatable, kept in Git
```

`oc new-app` doesn't create a Route. Expose the Service yourself.

## Workload types

| Need | Use |
|---|---|
| Normal app | Deployment |
| Fixed names and own storage per pod | StatefulSet |
| One pod per node | DaemonSet |
| Run and finish | Job |
| Run on a schedule | CronJob |

You may still see `DeploymentConfig` in old projects. It is deprecated, so use a Deployment for new work.

## Service

```console
[gowshick@homelab ~]$ oc expose deployment web --port=80 --target-port=8080
[gowshick@homelab ~]$ oc get endpointslices -l kubernetes.io/service-name=web
```

- `port` is where the Service listens.
- `targetPort` is where the container listens.
- Inside the cluster the name is `web`, or `web.<PROJECT>.svc.cluster.local` from another project.

## Route

```console
[gowshick@homelab ~]$ oc expose service web                       # plain HTTP
[gowshick@homelab ~]$ oc create route edge web --service=web      # HTTPS with the router's certificate
[gowshick@homelab ~]$ oc get route web -o jsonpath='{.spec.host}{"\n"}'
```

| TLS type | Encryption ends at | Use when |
|---|---|---|
| Edge | The router | The app speaks plain HTTP |
| Passthrough | The pod | The app has its own certificate |
| Re-encrypt | The router, then encrypted again to the pod | Traffic must be encrypted all the way |

## A Route returns 503: check in this order

1. **Pods:** are they Running **and Ready**?
2. **Endpoints:** does the Service have any? If not, compare its selector with the pod labels.
3. **targetPort:** does it match the port the app listens on?
4. **Route:** does it name the right Service and port?
5. **NetworkPolicy:** is the router allowed in?

```console
[gowshick@homelab ~]$ oc get pods --show-labels
[gowshick@homelab ~]$ oc describe service web
[gowshick@homelab ~]$ oc get endpointslices -l kubernetes.io/service-name=web
[gowshick@homelab ~]$ oc describe route web
```

**503 from the router** means it found no working pod for that name. **404 from your app** means the traffic arrived, and the app doesn't know that path.

## Easy to get wrong

- The Route's `targetPort` is the **Service** port name, or the pod's port number. It isn't the Service's port 80.
- Testing with `http://` when the Route only accepts HTTPS.
- Exposing the Deployment and thinking it is public. `oc expose deployment` makes a Service. `oc expose service` makes a Route.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                           HOW TRAFFIC REACHES MY APP
================================================================================

[ 1. THE NORMAL PATH ]
======================
Purpose: Follow a request from the browser.

  THE BROWSER OPENS THE ADDRESS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. DNS                                                                       │
│    - Turns the host name into the address of the router.                     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Router                                                                    │
│    - Reads the Route: which Service does this host name belong to?           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Service                                                                   │
│    - Its selector decides which pods belong to it.                           │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Pod                                                                       │
│    - The router sends the request straight to the IP of a Ready pod.         │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. THE ROUTE RETURNS 503 ]
============================
Purpose: Check in this order.

  THE ROUTER FOUND NO WORKING POD
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Pods                                                                      │
│    - oc get pods --show-labels                                               │
│    - Running AND Ready?                                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Endpoints                                                                 │
│    - oc get endpointslices -l kubernetes.io/service-name=web                 │
│    - None: compare the Service selector with the pod labels.                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. targetPort                                                                │
│    - Is it the port that the app listens on?                                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Route                                                                     │
│    - oc describe route web                                                   │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 5. NetworkPolicy                                                             │
│    - Is the router allowed in?                                               │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Try it

**Task 1.** Apply [lab/web.yaml](lab/web.yaml) and open the app with `curl`.

<details><summary>Answer</summary>

```console
[gowshick@homelab ~]$ oc apply -f lab/web.yaml
[gowshick@homelab ~]$ oc rollout status deployment/web
[gowshick@homelab ~]$ curl -sI "https://$(oc get route web -o jsonpath='{.spec.host}')"
```

Add `-k` if your practice cluster uses a self-signed certificate.
</details>

**Task 2.** Apply [lab/route-503.yaml](lab/route-503.yaml). There are **two faults**. Get a 200 response.

<details><summary>Hint</summary>

Fix one fault, then check the endpoints again. The second appears only after the first is fixed.
</details>

<details><summary>Answer</summary>

1. The Service selects `app=store`, but the pods are labelled `app=shop`, so there are no endpoints:
   `oc set selector service/shop app=shop`
2. The Service sends traffic to 8081, but the app listens on 8080:
   `oc patch service shop --type=json -p='[{"op":"replace","path":"/spec/ports/0/targetPort","value":8080}]'`
</details>
