# Decisões arquiteturais da Horalis (2019 a 2025)

Esta pasta é a porta de entrada das decisões arquiteturais da Horalis, reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`).

Regras usadas em todas as ADRs:

- formato MADR, uma decisão por arquivo, numeradas na ordem da data da decisão;
- status do curso: `Proposed`, `Accepted`, `Rejected`, `Deprecated`, `Superseded`;
- a data é a da decisão e coincide com um commit ou rastro citado na ADR;
- cada ADR cita pelo menos um commit e um arquivo do repositório;
- o que as fontes não respondem está marcado como **Needs Input**;
- quando as fontes divergem sobre o motivo, a ADR registra a divergência e diz qual fonte adotou.

## Linha do tempo

| # | Título | Status | Data |
|---|--------|--------|------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito em PHP/Laravel com telas em Blade | Accepted | 2019-04-02 |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-02 |
| [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) | Isolamento com um schema por clínica | Superseded | 2019-04-02 |
| [ADR-004](ADR-004-hospedagem-em-vps-unica.md) | Hospedagem em uma VPS única com deploy por script | Superseded | 2019-04-02 |
| [ADR-005](ADR-005-lembretes-por-comando-agendado-sincrono.md) | Lembretes síncronos por comando agendado no cron | Superseded | 2019-06-04 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 |
| [ADR-007](ADR-007-interface-canal-lembrete.md) | Interface `CanalLembrete` para desacoplar o provedor | Accepted | 2020-03-10 |
| [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md) | Lembretes por SMS através do Twilio | Accepted | 2020-03-10 |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | API REST versionada na URL (`/api/v1`) | Accepted | 2021-02-17 |
| [ADR-010](ADR-010-autenticacao-da-api-com-sanctum.md) | Autenticação da API com Laravel Sanctum | Accepted | 2021-02-17 |
| [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md) | Migração da VPS para a AWS com serviços gerenciados | Accepted | 2021-06-07 |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com URL pré-assinada | Accepted | 2021-08-10 |
| [ADR-013](ADR-013-sessoes-no-redis.md) | Sessões do painel no Redis | Accepted | 2021-08-10 |
| [ADR-014](ADR-014-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md) | Criptografia em nível de campo para CPF e notas clínicas | Accepted | 2022-05-04 |
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | Schema único com `tenant_id` e escopo global | Accepted | 2022-05-20 |
| [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) | WhatsApp (Cloud API) como canal principal, SMS de fallback | Accepted | 2023-09-12 |

Leitura em uma frase por fase:

- **2019, MVP:** monólito Laravel/Blade, Postgres, um schema por clínica, VPS única e lembrete síncrono (ADR-001 a ADR-005).
- **2020, crescimento dos lembretes:** fila no Redis, interface de canal e SMS (ADR-006 a ADR-008).
- **2021, app e nuvem:** API REST com Sanctum, AWS, anexos no S3 e sessões no Redis para rodar várias instâncias (ADR-009 a ADR-013).
- **2022, incidente e tenancy:** criptografia de campos e troca do schema por clínica por `tenant_id` (ADR-014 e ADR-015).
- **2023, WhatsApp:** canal principal com fallback para SMS (ADR-016).
- **2024 e 2025, manutenção:** nenhuma decisão nova passou na regra dos 3 Es. Os commits e mensagens do período (ajuste de jobs, remoção do Mailhog, Postgres 16, extração do serviço de disponibilidade, entrypoint do compose, imagens com tag fixa) são ajustes, upgrades ou refatorações; os principais estão em [Candidatos avaliados que não viraram ADR](#candidatos-avaliados-que-não-viraram-adr).

## ADRs com Needs Input

| ADR | O que falta saber |
|-----|-------------------|
| [ADR-001](ADR-001-monolito-laravel-com-blade.md) | por que o microsserviço de agenda previsto para 2020 foi abandonado |
| [ADR-002](ADR-002-postgresql-como-banco-de-dados.md) | por que Postgres e quais alternativas foram avaliadas |
| [ADR-004](ADR-004-hospedagem-em-vps-unica.md) | por que uma VPS e quais alternativas houve |
| [ADR-005](ADR-005-lembretes-por-comando-agendado-sincrono.md) | se alguma alternativa (fila) foi avaliada em 2019 |
| [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) | se o SQS foi reavaliado depois da ida para a AWS |
| [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md) | se outros provedores de SMS foram comparados |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | por que o plano de GraphQL de 2019 foi abandonado |
| [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md) | o motivo da migração, as alternativas e quem decidiu |
| [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md) | se outra forma de compartilhar arquivos foi avaliada |
| [ADR-013](ADR-013-sessoes-no-redis.md) | se sessão no banco ou sticky sessions foram avaliadas |

## Divergências registradas

| ADR | Divergência | Fonte adotada |
|-----|-------------|---------------|
| [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) | Motivo da unificação: deploy (ata de 2022-05-20) contra economia no RDS (#geral, 2023-10-17) | Ata: contemporânea, escrita por participante e explícita em que economia não foi motivo |
| [ADR-009](ADR-009-api-rest-versionada-na-url.md) | `docs/ARQUITETURA.md` previa GraphQL; a conversa de 2021 escolheu REST | Conversa de 2021: contemporânea e confirmada pelo código |
| [ADR-014](ADR-014-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md) | Data de produção dos casts (ata: 17/05) contra data dos commits (10/05 e 12/05) | Commits para o código, ata para a produção |

## Relações entre as ADRs

```mermaid
graph LR
    ADR001["ADR-001 Monólito Laravel/Blade"]
    ADR002["ADR-002 PostgreSQL"]
    ADR003["ADR-003 Schema por clínica"]:::superseded
    ADR004["ADR-004 VPS única"]:::superseded
    ADR005["ADR-005 Lembrete síncrono"]:::superseded
    ADR006["ADR-006 Fila Redis + worker"]
    ADR007["ADR-007 Interface CanalLembrete"]
    ADR008["ADR-008 SMS Twilio"]
    ADR009["ADR-009 API REST /api/v1"]
    ADR010["ADR-010 Sanctum"]
    ADR011["ADR-011 AWS"]
    ADR012["ADR-012 Anexos no S3"]
    ADR013["ADR-013 Sessões no Redis"]
    ADR014["ADR-014 Criptografia de campos"]
    ADR015["ADR-015 Schema único tenant_id"]
    ADR016["ADR-016 WhatsApp + fallback SMS"]

    ADR009 -->|relates to| ADR001
    ADR003 -->|depends on| ADR002
    ADR015 -->|supersedes| ADR003
    ADR011 -->|supersedes| ADR004
    ADR006 -->|supersedes| ADR005
    ADR008 -->|depends on| ADR007
    ADR016 -->|depends on| ADR007
    ADR016 -->|amends| ADR008
    ADR010 -->|depends on| ADR009
    ADR012 -->|depends on| ADR011
    ADR013 -->|depends on| ADR011
    ADR013 -->|relates to| ADR012
    ADR015 -->|depends on| ADR014

    classDef superseded fill:#eeeeee,stroke:#999999,color:#666666,stroke-dasharray: 4 3
```

Cada seta corresponde a uma relação declarada nos metadados das duas pontas ou de uma delas:

| Seta | Metadados |
|------|-----------|
| ADR-009 → ADR-001 | ADR-001 e ADR-009: relates to |
| ADR-003 → ADR-002 | ADR-003: depends on; ADR-002: relates to |
| ADR-015 → ADR-003 | ADR-015: supersedes; ADR-003: superseded by |
| ADR-011 → ADR-004 | ADR-011: supersedes; ADR-004: superseded by |
| ADR-006 → ADR-005 | ADR-006: supersedes; ADR-005: superseded by |
| ADR-008 → ADR-007 | ADR-008: depends on; ADR-007: relates to |
| ADR-016 → ADR-007 | ADR-016: depends on; ADR-007: relates to |
| ADR-016 → ADR-008 | ADR-016: amends; ADR-008: amended by |
| ADR-010 → ADR-009 | ADR-010: depends on |
| ADR-012 → ADR-011 | ADR-012: depends on |
| ADR-013 → ADR-011 | ADR-013: depends on |
| ADR-013 → ADR-012 | ADR-012 e ADR-013: relates to |
| ADR-015 → ADR-014 | ADR-015: depends on; ADR-014: relates to |

## Candidatos avaliados que não viraram ADR

Critério: a regra dos 3 Es. Para virar ADR, a decisão precisa ser **estrutural** (muda a forma do sistema: containers, dados, contratos, integrações), **evidente** (há registro de que foi uma escolha, com alternativa ou motivo) e **estável** (sobreviveu tempo suficiente para moldar o sistema). Os itens abaixo falham em pelo menos um dos três.

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| Busca de pacientes com Laravel Scout + Meilisearch | `a08461f`, `0494bd3`, `8629f57`; revertidos em `c99efbb`, `307e564`, `a9de541`; `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Não estável.** Foi um teste com prazo de duas semanas ("é teste. duas semanas e a gente decide"), revertido em 2023-06-06. Nada dele existe no HEAD. O aprendizado (a busca no banco dá conta do volume atual) está no HLD, em Escalabilidade. |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md` (2023-01-10) | **Não estrutural.** Ferramenta de formatação de código; não muda containers, dados nem contratos. É matéria de guideline de engenharia. |
| Upgrades do Laravel e do PHP (6, 8, 9, 10) | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05) | **Não é decisão nova.** Manutenção dentro da stack escolhida na [ADR-001](ADR-001-monolito-laravel-com-blade.md). Não há alternativa avaliada; "nada [mudou pra fora], só dependência". |
| Ajuste de `timeout`, `tries` e `backoff` dos jobs | `83763e2`; `contexto/slack/arquitetura.md` (2024-03-12) | **Não estrutural.** Ajuste de configuração da fila da [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) depois de um incidente; os parâmetros mudam com a operação. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3`; `16d93d2` (o e-mail já não estava em `config/lembretes.php`) | **Não evidente e não independente.** Não há rastro do porquê; o commit só apaga a classe `EmailCanal`, que deixou de ser usada quando a [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) definiu os canais `whatsapp` e `sms`. É limpeza de código morto. |
| Remoção do Mailhog do compose | `9ca4b39` | **Não estrutural.** Ferramenta de desenvolvimento que perdeu função com o fim do e-mail. |
| Scheduler em contêiner próprio | `d93c79b` | **Não independente.** É a forma de rodar o `schedule:work` depois que o cron da VPS deixou de existir ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)). Não há rastro de alternativa avaliada. Está no HLD e no C2. |
| Evento `AgendamentoStatusAlterado` com listeners | `8aad4ed`, `9c5c3ab`, `3f24942` | **Não estrutural e não evidente.** Padrão de implementação interno do monólito (eventos síncronos do Laravel); não muda containers, dados ou contratos, e não há rastro de discussão. Está no HLD como componente. |
| Extração do serviço `Disponibilidade` | `e3b2252`, `a09664a`, `8cd4f7d` | **Não estrutural.** Refatoração interna (nível de LLD) que tirou regra duplicada dos controllers. |
| Identificação do tenant pelo dono do token na API | `9356b12` | **Não independente.** Correção da implementação da [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) na API, que já previa "identifica a clínica do usuário logado (ou do token, na API)". |
| Correção do fuso dos lembretes | `81c9949`; `contexto/slack/geral.md` (2022-11-08) | **Não é decisão.** Correção de bug. Está registrada como consequência negativa da [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md). |
| Regras de deploy (sem deploy na sexta, janela fora do horário comercial, congelamento de fim de ano) | `contexto/slack/arquitetura.md` (2020-02-14, 2022-12-15); `docs/postmortems/2022-04-12-deploy-travado.md` (Ações); `contexto/slack/geral.md` (2024-12-13) | **Não estrutural.** São regras de processo, não de arquitetura. Hash relacionado: `a3612e0` (postmortem). |
| Sentry para rastrear erros | `2bc64ae`, `4e03756` | **Não evidente.** Adotado em 2019 sem nenhuma discussão nas fontes; é ferramenta de operação, citada no HLD (Observabilidade) e no C1. |

---


