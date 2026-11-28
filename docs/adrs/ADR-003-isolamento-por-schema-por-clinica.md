# ADR-003: Isolamento dos dados das clínicas com um schema por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO), com orientação do advogado da empresa
- **Relações:**
  - superseded by [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)
  - depends on [ADR-002](ADR-002-postgresql-como-banco-de-dados.md)

## Contexto e problema

A Horalis guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável, para que um erro de programação não exponha pacientes de uma clínica para outra".

Como separar os dados de várias clínicas no mesmo sistema?

## Opções consideradas

1. **Um schema por clínica** no mesmo banco (`clinica_<slug>`), com as mesmas tabelas em cada schema.
2. **Banco único com coluna `clinica_id`** em cada tabela, filtrando nas consultas.

## Decisão

Opção 1. O schema `public` guarda só o que é comum (`tenants` e `users`). Cada clínica tem um schema `clinica_<slug>` com profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos. O middleware `DefinirSchemaTenant` troca o `search_path` da conexão para `clinica_<slug>, public` a cada requisição. As migrations da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`. Clínica nova entra com `php artisan tenants:criar`.

A opção 2 foi descartada pelo risco de vazamento: "basta uma consulta sem o filtro para mostrar dados de outra clínica".

## Consequências

### Positivas

- Uma consulta esquecida não enxerga dados de outra clínica: o isolamento vem do banco, não do código.

### Negativas

- Toda migration de tabela da clínica precisa rodar schema por schema. O tempo de deploy cresce com o número de clínicas. Em 2022-04-12 o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, com erro 500 para as clínicas ainda não migradas (`docs/postmortems/2022-04-12-deploy-travado.md`).
- Durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.
- Outras decisões tiveram de contornar o modelo: a tabela de jobs (não adotada em [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md), "em qual schema essa tabela ficaria") e os tokens da API (header `X-Clinica` para ajustar o `search_path` antes do Sanctum, 2021-02-18).

## Substituição

Substituída pela [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) (2022-05-20). O código foi removido em `827b1b7` (2022-06-28): saem `DefinirSchemaTenant`, `GerenciadorSchemas`, `TenantsMigrate` e `CriarTenant`.

## Divergências entre fontes

Nenhuma sobre o motivo. A ata do kickoff e o `docs/ARQUITETURA.md` atribuem a decisão à orientação do advogado por causa da LGPD.

## Evidências

- Commits: `3b304c1` (wip tenancy, 2019-05-06), `7a4da6a` (schema por clínica e `search_path` no middleware, 2019-05-08), `797ec44` (comando `tenants:migrate`), `47031f4` (comando `tenants:criar`), `827b1b7` (remoção, 2022-06-28).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php` (todos existem no histórico da `main` e foram removidos em `827b1b7`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3); `docs/ARQUITETURA.md` (Banco de dados e clínicas); `contexto/slack/arquitetura.md` (2019-05-14, middleware e `tenants:migrate` funcionando); `docs/postmortems/2022-04-12-deploy-travado.md`.

---


