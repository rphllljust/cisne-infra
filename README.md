# cisne-infra

Provisionamento e operação de infraestrutura do Sistema Cisne.

## Responsabilidades

| Componente | Repositório | Papel |
|------------|-------------|-------|
| PostgreSQL (serviço) | **cisne-infra** | Provisionar, backup, healthcheck |
| Schema / migrations | **cisne-backend** | Única fonte de verdade — **não duplicar aqui** |
| API | cisne-backend | Aplica migrations via release |
| Web | cisne-frontend | Consome API via `VITE_API_BASE_URL` |

## Fluxo de deploy

```
release backend → migration compatível → backend → frontend
```

## PostgreSQL local (desenvolvimento)

```bash
cp .env.example .env
docker compose -f docker/compose.yaml up -d --wait
```

Credenciais devem coincidir com `cisne-backend/.env.example`.

## Homologação (HML)

Repositórios irmãos obrigatórios: `cisne-backend`, `cisne-frontend`, `cisne-infra`.

```bash
# 1. Dependências do backend (migrations / deploy / smoke)
cd ../cisne-backend && pnpm install

# 2. Stack HML
cd ../cisne-infra
cp .env.hml.example .env.hml
# Ajustar senhas/JWT; opcionalmente CISNE_BACKEND_DIR / CISNE_FRONTEND_DIR absolutos

npm run hml:up      # Postgres + API + Web (Docker)
npm run hml:deploy  # migrations + bootstrap sintético + smoke
npm run hml:smoke   # smoke isolado (API já no ar)
npm run hml:down    # parar stack
```

| Serviço | URL local |
|---------|-----------|
| API | http://127.0.0.1:3100 |
| Web | http://127.0.0.1:5174 |
| Postgres | 127.0.0.1:5433 (`cisne_hml`) |

Build contexts (`.env.hml`): `CISNE_BACKEND_DIR=../../../cisne-backend`, `CISNE_FRONTEND_DIR=../../../cisne-frontend`.

## O que NÃO versionar

- Volumes PostgreSQL com dados reais
- Backups de produção
- `.env` com senhas reais
- Dumps SQL de produção

## Estrutura

- `docker/compose.yaml` — PostgreSQL dev
- `docker/hml/` — stack homologação
- `docker/prod/` — referência produção
- `scripts/` — deploy, readiness, backup orchestration
