# shipping-api

[Português](README.pt.md) · English

Created by the platform's `onboard-app` (platform-gitops) from its Python (FastAPI)
service skeleton. Owned by `platform`.

```
push to main ─▶ ci-templates service-release: build ▶ test ▶ scan ▶ push to ECR apps/shipping-api
             ─▶ pull request in app-gitops pinning the digest (apps/shipping-api/values.yaml)
             ─▶ merge ─▶ Argo CD deploys it in app-shipping-api, behind the gateway at /shipping-api
```

| Endpoint | |
|---|---|
| `GET /` | `{"service":"shipping-api","message":"…","pod":"<pod name>"}` |
| `GET /healthz` | 200 while the process is alive — liveness |
| `GET /readyz` | 200 while serving, 503 once shutting down — readiness |

## What the platform expects of a service

- **Listens on 8080**, with **`/healthz` and `/readyz`**: the service chart's defaults.
- **A numeric non-root user** (`USER 65532`) and **a read-only root filesystem**.
- **No HIGH or CRITICAL vulnerability with a fix available**: the release scan fails
  before anything is pushed.

## Where it lives on the platform

| | |
|---|---|
| How it runs | `apps/shipping-api/values.yaml` in app-gitops |
| Namespace and Application | `tenants/registry/shipping-api.yaml` in platform-gitops |
| API in the catalog | `openapi.json`, declared in `catalog-info.yaml` |
| Image | ECR `apps/shipping-api`, tag = commit |
| Release secrets | `ECR_PUSH_ROLE_ARN`, `GITOPS_APP_CLIENT_ID`, `GITOPS_APP_PRIVATE_KEY`, set by onboard-app |

## Locally

```bash
docker build -t shipping-api . && docker run --rm -p 8080:8080 shipping-api
curl localhost:8080/
```

The build runs the tests: a failing test fails the release before anything is pushed.

Without Docker (Python 3.13):

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest && python -m app.main
```

FastAPI's interactive API docs are at `/docs`: http://localhost:8080/docs locally,
`/shipping-api/docs` through the gateway. A new dependency goes in `requirements.txt`, pinned,
with its own dependencies (`pip freeze` from a fresh virtualenv lists them).

The catalog's APIs tab shows `openapi.json`. Regenerate it after changing an endpoint; a
test fails while it is out of date:

```bash
python -c 'import json; from app.main import app; print(json.dumps(app.openapi(), indent=2))' > openapi.json
```
