# 08: Break-fix challenges

Four broken apps. They are original practice tasks, not exam questions. Allow **40 minutes** for all of them.

**Rules:** don't open the YAML first. Use only `oc`, change the running objects, and test again after each fix. Don't change any SCC.

| # | File | What the user reports | You're done when |
|---|---|---|---|
| 1 | [lab/01-orders.yaml](lab/01-orders.yaml) | "Orders never starts." | 2 pods are Ready |
| 2 | [lab/02-catalog.yaml](lab/02-catalog.yaml) | "The pods are running, but the site shows an error page." | The Route returns 200 |
| 3 | [lab/03-reports.yaml](lab/03-reports.yaml) | "Reports has been Pending all day." | The pod is Running |
| 4 | [lab/04-payments.yaml](lab/04-payments.yaml) | "It worked until security added a policy." | The Route returns 200 **and** the policy still exists |

## A method that works

1. `oc get pods`: what is the status?
2. `oc describe` and `oc get events`: what does OpenShift say?
3. `oc logs --previous`: what does the app say?
4. Follow the traffic: pod, endpoints, Service, Route.
5. Fix one thing, then look again. There may be another fault behind it.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                         A METHOD FOR EVERY BROKEN APP
================================================================================

[ 1. LOOK ]
===========
Purpose: Collect the clues before you change anything.

  A USER REPORTS A PROBLEM
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Status                                                                    │
│    - oc get pods                                                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. What Does OpenShift Say?                                                  │
│    - oc describe, and oc get events                                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. What Does the App Say?                                                    │
│    - oc logs --previous                                                      │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Follow the Traffic                                                        │
│    - Pod, endpoints, Service, Route.                                         │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. FIX ]
==========
Purpose: Change one thing at a time.

  YOU HAVE ONE CAUSE
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Fix One Thing                                                             │
│    - Don't change any SCC, and don't delete a policy.                        │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Test Again                                                                │
│      It works      : finished                                                │
│      It's still bad: go back to section 1. There may be another fault.       │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Answers

<details><summary>1: orders</summary>

Two faults, and the first hides the second.

1. `CreateContainerConfigError`: the ConfigMap is missing.
   `oc create configmap orders-settings --from-literal=MODE=practice`
2. `CrashLoopBackOff`: the command is misspelled (`slep`).
   `oc patch deployment orders --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/command/2","value":"echo started; exec sleep infinity"}]'`
</details>

<details><summary>2: catalog</summary>

The pods are Running but show `0/1`. The readiness probe checks port 8888, but the app listens on 8080, so the Service has no ready endpoints and the router returns 503.

`oc set probe deployment/catalog --readiness --get-url=http://:8080/`
</details>

<details><summary>3: reports</summary>

`oc describe pod` shows that no node has enough CPU. The request is `64` whole cores instead of `64m`.

`oc set resources deployment/reports --requests=cpu=64m,memory=64Mi`
</details>

<details><summary>4: payments</summary>

The policy `block-all-incoming` blocks the router as well. Add a second policy that lets the router in, and leave the first one in place:

`oc apply -f lab/04-allow-router.yaml`

Policies add together, so the app now accepts traffic from the router and nothing else.
</details>
