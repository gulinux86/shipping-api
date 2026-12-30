# shipping-api

Português · [English](README.md)

Criado pelo `onboard-app` da plataforma (platform-gitops) a partir do skeleton de
serviço Python (FastAPI). Time dono: `platform`.

```
push na main ─▶ ci-templates service-release: build ▶ test ▶ scan ▶ push para o ECR apps/shipping-api
             ─▶ pull request no app-gitops fixando o digest (apps/shipping-api/values.yaml)
             ─▶ merge ─▶ o Argo CD faz o deploy em app-shipping-api, atrás do gateway em /shipping-api
```

| Endpoint | |
|---|---|
| `GET /` | `{"service":"shipping-api","message":"…","pod":"<nome do pod>"}` |
| `GET /healthz` | 200 enquanto o processo está vivo — liveness |
| `GET /readyz` | 200 enquanto atende, 503 depois que começa a desligar — readiness |

## O que a plataforma espera de um serviço

- **Escutar na porta 8080**, com **`/healthz` e `/readyz`**: os padrões do chart service.
- **Um usuário numérico, não root** (`USER 65532`) e **sistema de arquivos raiz
  somente leitura**.
- **Nenhuma vulnerabilidade HIGH ou CRITICAL com correção disponível**: o scan do
  release falha antes de qualquer push.

## Onde ele fica na plataforma

| | |
|---|---|
| Como ele roda | `apps/shipping-api/values.yaml` no app-gitops |
| Namespace e Application | `tenants/registry/shipping-api.yaml` no platform-gitops |
| API no catálogo | `openapi.json`, declarado no `catalog-info.yaml` |
| Imagem | ECR `apps/shipping-api`, tag = commit |
| Segredos do release | `ECR_PUSH_ROLE_ARN`, `GITOPS_APP_CLIENT_ID`, `GITOPS_APP_PRIVATE_KEY`, definidos pelo onboard-app |

## Localmente

```bash
docker build -t shipping-api . && docker run --rm -p 8080:8080 shipping-api
curl localhost:8080/
```

O build roda os testes: um teste falhando faz o release falhar antes de qualquer push.

Sem Docker (Python 3.13):

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
python -m pytest && python -m app.main
```

A documentação interativa da API (FastAPI) fica em `/docs`: http://localhost:8080/docs
localmente, `/shipping-api/docs` pelo gateway. Uma dependência nova entra no
`requirements.txt`, fixada, junto com as dela (`pip freeze` num virtualenv novo lista).

A aba APIs do catálogo mostra o `openapi.json`. Gere de novo depois de mudar um endpoint;
um teste falha enquanto ele estiver desatualizado:

```bash
python -c 'import json; from app.main import app; print(json.dumps(app.openapi(), indent=2))' > openapi.json
```
