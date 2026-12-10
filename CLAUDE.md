# CLAUDE.md

Este arquivo fornece orientações ao Claude Code (claude.ai/code) ao trabalhar com o código deste repositório. Ele apresenta a **visão geral do projeto** e aponta para a documentação detalhada de cada módulo.

## Tests

Até o momento nenhum test runner está configurado neste projeto.

---

## Visão Geral da Arquitetura

REST API em **NestJS 11 / Node.js 22 / TypeScript** com três responsabilidades principais:

1. **Authorization Server** — login JWT em duas etapas (login → seleção de instance → token com escopo), refresh tokens rotativos, blacklist para logout, proteção contra força bruta, reset de senha por e-mail.
2. **Resource Server Multi-Tenant** — cada *instance* é um tenant com seu próprio banco MySQL. Módulos de domínio (ex: `b3vendas`) conectam dinamicamente ao banco do tenant via `TenantModule`.
3. **Serviços de Infraestrutura** — arquivos no AWS S3, e-mails transacionais via AWS SES, catálogo de scripts SQL e pacotes de sistema.

---

## Módulos

| Módulo | Responsabilidade | Documentação |
|---|---|---|
| [`auth`](src/auth/CLAUDE.md) | Login em 2 etapas, JWT, refresh tokens, blacklist, reset de senha, RBAC via guards | [src/auth/CLAUDE.md](src/auth/CLAUDE.md) |
| [`user-domain`](src/user-domain/CLAUDE.md) | Agregador: `user`, `user-instance`, `user-pre`, `instance` | [src/user-domain/CLAUDE.md](src/user-domain/CLAUDE.md) |
| [`tenant`](src/tenant/CLAUDE.md) | Factory + cache de DataSources por tenant; `CfgService` para parâmetros do tenant | [src/tenant/CLAUDE.md](src/tenant/CLAUDE.md) |
| [`b3vendas`](src/b3vendas/CLAUDE.md) | Domínio de vendas: clientes, produtos, pedidos, impostos (IPI/ICMS-ST) | [src/b3vendas/CLAUDE.md](src/b3vendas/CLAUDE.md) |
| [`b3dash`](src/b3dash/CLAUDE.md) | Dashboard multi-tenant (read-only): gráficos e grids de faturamento, financeiro e estoque | [src/b3dash/CLAUDE.md](src/b3dash/CLAUDE.md) |
| [`infra`](src/infra/CLAUDE.md) | Agregador: `aws-s3`, `aws-ses`, `sql-files`, `sys-files` | [src/infra/CLAUDE.md](src/infra/CLAUDE.md) |

---

## Conceitos Transversais

### Multi-tenancy

- **Banco principal** — usuários, tenants (tabela `instance`), tokens, arquivos de sistema.
- **Banco por tenant** — dados de domínio (`cliente`, `venda`, `prd`, etc.). Cada `instance` tem `dbHost` + `dbName` próprios.
- O [`TenantModule`](src/tenant/CLAUDE.md) resolve o `dbId` em um `DataSource` cacheado. Módulos de domínio injetam `TenantService` para obter o repositório no banco correto.

### Autenticação em Duas Etapas

```
POST /auth/login     { email, password }        → JWT (30 min, sem escopo)
POST /auth/instance  { dbId }                   → JWT (180 min) + refreshToken
                                                   payload inclui: instanceId, roleBack, roleFront
                                                   ⚠ 403 se VERSAO_DB do tenant < MIN_TENANT_DB
POST /auth/refresh   { refreshToken }           → rotação (novo par)
POST /auth/logout                               → blacklist do JWT atual
```

Guards aplicados em ordem:
1. `JwtGuard` — valida assinatura + checa blacklist
2. `UserInstanceGuard` — exige `dbId` no payload (token etapa 2)
3. `RolesBackGuard` / `RolesFrontGuard` — RBAC
4. `RootGuard` — superadmin exclusivo

Detalhes em [src/auth/CLAUDE.md](src/auth/CLAUDE.md).

### Estratégia de ID das Entities

- **Banco principal:** entities geram IDs via **CUID2** (`@paralleldrive/cuid2`) em hook `@BeforeInsert()` — não há auto-increment nem UUID.
- **Banco do tenant:** entities legadas usam **IDs numéricos inteiros** (ver [`b3vendas`](src/b3vendas/CLAUDE.md)).

### Sincronização do TypeORM

- **Banco principal:** `synchronize: true` em desenvolvimento — schema aplicado na inicialização. Deve ser `false` em produção.
- **Banco do tenant:** `synchronize: false` sempre — schema governado por scripts versionados (ver `sql-files`).
- Não há arquivos de migration; alterações em produção exigem migrations explícitas.

### Schema Completo do Banco do Tenant

O esquema completo do banco de dados do tenant (253 tabelas, versão 2.38, MySQL 8.0) está documentado em:

**[`agent_docs/tenant_schema.md`](agent_docs/tenant_schema.md)**

O documento cobre: definições SQL das tabelas-chave, catálogo resumido de todas as tabelas organizadas por domínio (vendas, produtos, estoque, financeiro, fiscal, etc.), diagrama de relacionamentos do módulo `b3vendas`, funções/procedures SQL e contagem de objetos.

---

## Variáveis de Ambiente

Todas as variáveis obrigatórias são validadas na inicialização via Joi ([`src/config.schema.ts`](src/config.schema.ts)). Copie `.env.sample` para `.env` antes de executar localmente.

> `DB_HOST` é usado apenas pelo banco principal. Os bancos dos tenants são resolvidos a partir de `InstanceEntity.dbHost` — ver [src/tenant/CLAUDE.md](src/tenant/CLAUDE.md).

---

## Deploy

`deploy.sh` gerencia os deploys de produção: `git pull` → `npm install` → `nest build` → reinicialização do PM2. O PM2 gerencia o processo. Entrada em produção: `node dist/main`. **O script foi retirado do repositório remoto.**

### Ambiente de Produção ≠ Ambiente Local

| | Produção | Dev local |
|---|---|---|
| Host | VPS com Apache + Nginx | Windows 11 |
| Processo | PM2 (`node dist/main`) | `npm run start:dev` (`nest start --watch`) |
| Node.js | **22.9.0** | 22.23.1 |
| npm | **10.8.3** | 11.17.0 |

A produção roda versões **mais antigas** que o ambiente local. Código e dependências devem ser compatíveis com **Node 22.9.0 / npm 10.8.3**:

- Evite APIs, flags ou recursos do Node introduzidos após 22.9 (ex: novidades de 22.10+).
- Ao adicionar/atualizar dependências, confira o campo `engines` delas — pacotes que exigem Node > 22.9 quebram no deploy.
- **O `package-lock.json` commitado precisa estar no formato do npm 10.8.3.** O npm 11 local grava flags diferentes (ex: `devOptional` vs `dev` em `@swc/core*`); na VPS o `npm install` reescreve o lockfile, deixa a working tree suja e o `git pull` do próximo deploy pode falhar. Após qualquer `npm install`/`update`/`audit fix` local, normalize antes de commitar:
  ```bash
  npx -y npm@10.8.3 install --package-lock-only
  ```
- Os `overrides` do `package.json` (`glob` em `@nestjs/cli`/`typeorm`, `minimatch` em `@swc/cli`, `fast-xml-parser`) existem para zerar o `npm audit` sem subir majors. Só remova quando o pacote pai passar a depender de uma versão corrigida.
