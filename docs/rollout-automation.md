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

## Database migrations

- The live API runs with `NODE_ENV=production`. PR previews and local Tilt use `development`, where
  the API makes its own schema and allows the demo login.
- In production, the `migrate` init container runs `node migrate.js` from the new image before the new
  API starts. If it fails, the new pods never become ready and the old version stays live.
- The old version runs until promotion, so each migration must also work with the previous API version.

```bash
kubectl logs -n golf -l app=golfapp-api -c migrate
```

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
