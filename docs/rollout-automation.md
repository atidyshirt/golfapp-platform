# Rollout policy: blue/green with readiness-gated promotion

Applies to `deploy/base/services/api` and `deploy/base/services/web`.

## How a release goes live

- `previewService` sends traffic to the new version as soon as its pods exist. Inspect it at
  `golf-api-preview.<domain>` or `golf-preview.<domain>`.
- `activeService` keeps the old version live until all new pods are ready for 60 seconds
  (`minReadySeconds`). Then Argo Rollouts promotes the new version automatically.
- If the new pods crash or never become ready, the old version stays live.

The gate does not detect HTTP errors or slow responses. It does not depend on Prometheus, so a
release works when the monitoring stack is off.

## One copy of each service

`api`, `web` and `coursepack-service` each run one pod. The cluster is one Raspberry Pi, so a second
pod uses memory and does not protect against a Pi failure.

- A release still starts the new pod first. The old pod stops only after the new pod is ready, so
  two pods run for a short time.
- If a pod crashes, that service is down until the pod restarts and is ready.
- `coursepack-service` uses a canary. With one pod, the 25% and 50% steps both run one old pod and
  one new pod, so each pod gets about half of the requests.

## Manual overrides

```bash
kubectl argo rollouts get rollout golfapp-api -n golf --watch
kubectl argo rollouts abort golfapp-api -n golf
kubectl argo rollouts promote golfapp-api -n golf
kubectl argo rollouts undo golfapp-api -n golf
```

## Follow-ups

- Expose Prometheus metrics from the API, then add an error-rate gate.
- Host-aware OAuth redirects (`AWP-59`), so that a login on the preview host stays there.
