# ControlFeed — Alimentador Automático

Sistema de controle de alimentação automática para pets, desenvolvido pela WBM Technology.

## Stack

- **Frontend**: React + TypeScript + Vite → `src/`
- **Backend**: Spring Boot (Java) + PostgreSQL → `backend/`
- **MQTT**: broker externo; browser se conecta via WebSocket; `server.js` faz bridge WS↔TCP
- **Deploy**: GitHub Actions (`.github/workflows/deploy.yml`) — push no `main` → build → abre a porta 22 só pro IP do runner (papel OIDC na AWS) → SSH no server-wbm → `~/deploy-feeder.sh` (atualiza para `origin/main`, confere que o banco é o RDS e roda `docker compose up -d --build`)
- **URL produção**: https://feeder.wbmtechnology.com.br/

## Regras gerais

- Nunca trabalhar em modo dev — somente produção
- Commits sem "Co-Authored-By: Claude"
- Após mudanças no backend, rodar `npm run build` no frontend antes do commit
- O `dist/` é versionado no git e servido pelo `server.js` (Node.js)

## Banco de dados

- **Produção**: RDS, banco `db_alimentador`, configurado pelo `.env` do servidor (`DATABASE_URL`, `DATABASE_USER`, `DB_PASSWORD`). Não há Postgres em container em produção.
- **Local**: `docker compose --profile local up -d --build` sobe um Postgres próprio (banco `feeder`, user `feeder`).

```bash
docker exec -it alimentador-postgres-1 psql -U feeder -d feeder   # só no modo local
```

## Migrations Flyway (V1–V12)

| Versão | O que faz |
|--------|-----------|
| V1     | Schema inicial (feed_history, app_user, auth_token) |
| V5     | user_email em feed_history |
| V7     | device_last_seen |
| V8     | coluna name em app_user |
| V10    | usuário hitalo |
| V11    | user_name em feed_history |
| V12    | device_label (nomes personalizados dos alimentadores) |

## Dispositivos

- `ALIMENTADOR_1` e `ALIMENTADOR_2`
- Perfil padrão: `pf: 1` (cão/pet) — modo peixe preservado no código mas inativo na UI
