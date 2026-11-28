# HLD: Horalis no estado atual

Retrato da Horalis como ela está no HEAD do repositório (último commit de código: `989d7cc`, 2025-11-18), conferido no código. Onde a informação vem só dos rastros (produção na AWS, por exemplo), o texto diz isso. As decisões que levaram até aqui estão em [`docs/adrs/`](adrs/README.md).

> O `docs/ARQUITETURA.md` descreve o sistema de julho de 2019 (VPS, schema por clínica, lembrete síncrono por e-mail, anexos em disco local). **Ele não vale mais como retrato do sistema.** Este HLD o substitui como referência do estado atual; o arquivo antigo foi mantido como está, porque é fonte histórica.

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica (multi-tenant) de agendamento de consultas. Tecnicamente, o sistema precisa:

- servir o painel web da recepção, dos profissionais e do admin de cada clínica;
- servir uma API estável para o app do paciente, que pode ficar meses sem atualizar;
- enviar lembretes de consulta automáticos, com o menor número de faltas possível;
- manter os dados de cada clínica isolados das outras e proteger dados sensíveis de saúde (LGPD);
- fazer deploy com uma migration só, independentemente do número de clínicas (900 clínicas ativas em 2025-02, segundo o #geral).

## 2. Arquitetura geral

Um **monólito Laravel 10 (PHP 8.2)** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), empacotado numa única imagem de contêiner que roda em três papéis: aplicação web (PHP-FPM atrás do nginx), worker de fila e scheduler. O estado fica fora da aplicação: PostgreSQL, Redis e armazenamento de objetos S3.

```
Navegador (painel) ─┐
                    ├─ HTTPS ─> nginx ─ FastCGI ─> app (Laravel/PHP-FPM) ──> PostgreSQL
App do paciente ────┘                                  │      │
                                                       │      └──> Redis (sessão, cache, fila)
                                                       └──> S3 (anexos; navegador baixa por URL pré-assinada)

scheduler (schedule:work) ─> lembretes:enfileirar ─> Redis (fila notificacoes)
worker (queue:work) ─> EnviarLembreteAgendamento ─> WhatsApp Cloud API (Meta) ou SMS (Twilio)
```

| Container (`docker-compose.yml`) | Tecnologia | Papel |
|---|---|---|
| `nginx` | nginx 1.27 | servidor web; serve `public/` e repassa PHP para o `app` por FastCGI; gzip |
| `app` | PHP 8.2 FPM + Laravel 10 | painel (Blade), API `/api/v1`, `/health`; na subida espera o banco e roda `migrate` e `db:seed` |
| `worker` | mesma imagem, `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | processa jobs (lembretes) |
| `scheduler` | mesma imagem, `php artisan schedule:work` | dispara `lembretes:enfileirar` a cada 10 minutos |
| `postgres` | PostgreSQL 16 | banco único `horalis` (e `horalis_test` para testes) |
| `redis` | Redis 7.2 | fila, cache, sessões e travas |
| `s3` | `adobe/s3mock` (só em desenvolvimento) | bucket `horalis-anexos`; em produção é o S3 da AWS |

**Produção** (segundo os rastros, não versionado no repositório): AWS, com RDS (Postgres), ElastiCache (Redis), S3, duas instâncias da aplicação atrás de um balanceador de carga e um worker ([ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-aws.md)). O repositório não tem infraestrutura como código nem a definição da pipeline de deploy.

Decisões vigentes que moldam a arquitetura:

| Tema | ADR |
|---|---|
| Monólito Laravel com Blade | [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md) |
| PostgreSQL | [ADR-002](adrs/ADR-002-postgresql-como-banco-de-dados.md) |
| Fila no Redis com worker dedicado | [ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) |
| Interface de canal de lembrete | [ADR-007](adrs/ADR-007-interface-canal-lembrete.md) |
| SMS via Twilio (hoje fallback) | [ADR-008](adrs/ADR-008-sms-via-twilio-para-lembretes.md) |
| API REST `/api/v1` | [ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md) |
| Sanctum | [ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md) |
| AWS | [ADR-011](adrs/ADR-011-migracao-da-infraestrutura-para-aws.md) |
| Anexos no S3 | [ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md) |
| Sessões no Redis | [ADR-013](adrs/ADR-013-sessoes-no-redis.md) |
| Criptografia de campos | [ADR-014](adrs/ADR-014-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md) |
| Schema único com `tenant_id` | [ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) |
| WhatsApp com fallback SMS | [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) |

## 3. Componentes

Componentes do container `app` (os mesmos estão no [C3](c4/horalis-c3.puml)).

| Componente | Onde | Responsabilidade |
|---|---|---|
| Rotas e middleware HTTP | `routes/web.php`, `routes/api.php`, `app/Http/Kernel.php` | grupos `web` (sessão, CSRF) e `api` (throttle 60/min) |
| Autenticação do painel | `app/Http/Controllers/Auth/LoginController.php` | login por e-mail e senha da equipe (`users`), sessão no Redis |
| Autenticação da API | `app/Http/Controllers/Api/V1/AuthController.php` | `POST /api/v1/auth/token`: e-mail, senha, slug da clínica; emite token Sanctum por dispositivo |
| Identificação do tenant | `app/Http/Middleware/IdentificarTenant.php`, `app/Tenancy/*` | pega o `tenant_id` do usuário ou paciente autenticado e guarda em `TenantContext`; `BelongsToTenant` + `TenantScope` filtram e preenchem `tenant_id` |
| Controllers do painel | `AgendaController`, `AgendamentoController`, `PacienteController`, `ProfissionalController`, `ListaEsperaController`, `AnexoController` | telas Blade da agenda, agendamentos, pacientes, profissionais, lista de espera e anexos |
| Controllers da API v1 | `app/Http/Controllers/Api/V1/*`, `app/Http/Resources/AgendamentoResource.php` | horários livres, listar, marcar/reagendar e cancelar agendamentos do paciente |
| Serviço de disponibilidade | `app/Agenda/Disponibilidade.php` | horários livres, conflito de horário, bloqueios e feriados (`config/feriados.php`) |
| Armazenamento de anexos | `app/Anexos/ArmazenamentoAnexos.php` | grava no S3 em `tenants/{id}/agendamentos/{id}/` e gera URL temporária de 10 minutos |
| Criptografia | casts `encrypted` em `Paciente` e `Agendamento`, `app/Criptografia/HashCpf.php` | cifra `cpf` e `notas_clinicas`; `cpf_hash` (HMAC-SHA256) para busca |
| Eventos de agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/*` | ao mudar status: registra no log e, se cancelado, marca entradas da lista de espera como avisadas |
| Enfileirador de lembretes | `app/Console/Commands/EnfileirarLembretes.php` | por clínica, no fuso dela, seleciona agendamentos das próximas 24h e despacha um job por lembrete (trava no cache) |
| Job de lembrete | `app/Jobs/EnviarLembreteAgendamento.php` | fila `notificacoes`, 3 tentativas, timeout 30s, backoff 30/120/300s; envia e grava `lembrete_enviado_em` |
| Canais de lembrete | `app/Lembretes/*` | `CanalLembrete`, `FabricaDeCanais`, `CanalComFallback`, `WhatsAppCloud`, `SmsTwilio`, `LogCanal` (dev), `Telefone` (E.164) |
| Relatório de faltas | `app/Console/Commands/RelatorioFaltas.php` | `relatorios:faltas {clinica} --mes=` |
| Conversão de dados | `app/Console/Commands/CriptografarDadosPacientes.php` | comando usado na conversão de 2022 para cifrar dados existentes |

## 4. Fluxo de requisição

### 4.1 Painel (recepção marca um agendamento)

1. O navegador envia `POST /agendamentos` ao nginx, que repassa ao PHP-FPM.
2. Grupo `web`: cookies, sessão (lida no Redis), CSRF.
3. `auth` confere o login; `tenant` (`IdentificarTenant`) carrega a clínica do usuário e define o `TenantContext`.
4. `AgendamentoController@store` valida, usa `Disponibilidade::conflita` para evitar sobreposição e cria o agendamento. O `tenant_id` é preenchido pela trait `BelongsToTenant`; `notas_clinicas` é cifrada pelo cast.
5. Resposta HTML renderizada em Blade.

### 4.2 API (paciente marca pelo app)

1. `POST /api/v1/auth/token` com e-mail, senha e slug da clínica devolve um token Bearer.
2. `POST /api/v1/agendamentos` com `Authorization: Bearer`: grupo `api` (throttle), `auth:sanctum` encontra o paciente dono do token, `tenant` define a clínica a partir do `tenant_id` do paciente.
3. Dentro de uma transação, o profissional é travado (`lockForUpdate`), o conflito é checado e o agendamento é criado. Horário ocupado devolve 409.
4. Resposta JSON (`AgendamentoResource`).

### 4.3 Anexo

Upload: `POST /agendamentos/{id}/anexos` grava no S3. Download: `GET /anexos/{id}` confere login e clínica e redireciona para uma URL pré-assinada; o navegador baixa direto do S3.

### 4.4 Lembretes (assíncrono)

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`.
2. Para cada clínica, calcula o "agora" no fuso dela, busca agendamentos `agendado`/`confirmado` sem lembrete nas próximas 24h e despacha `EnviarLembreteAgendamento` na fila `notificacoes`, com trava `lembretes:enfileirado:{id}` no cache por 1 hora.
3. O `worker` executa o job: recarrega o agendamento, ignora se cancelado ou já lembrado, envia pela cadeia WhatsApp → SMS e grava `lembrete_enviado_em`.
4. WhatsApp só para paciente com `aceita_whatsapp` e telefone; se falhar ou não houver aceite, SMS. Se tudo falhar, o job lança `FalhaNoEnvioDoLembrete` e é tentado de novo (até 3 vezes); depois vai para `failed_jobs`.

## 5. Modelo de dados

Um banco PostgreSQL, **um schema (`public`)**, com `tenant_id` nas tabelas da clínica ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)).

```mermaid
erDiagram
    tenants ||--o{ users : "tem"
    tenants ||--o{ profissionais : "tem"
    tenants ||--o{ servicos : "tem"
    tenants ||--o{ pacientes : "tem"
    tenants ||--o{ agendamentos : "tem"
    profissionais ||--o{ disponibilidades : "atende em"
    profissionais ||--o{ bloqueios : "bloqueado em"
    pacientes ||--o{ agendamentos : "marca"
    profissionais ||--o{ agendamentos : "atende"
    servicos ||--o{ agendamentos : "define duração"
    agendamentos ||--o{ anexos : "tem"
    pacientes ||--o{ lista_espera : "aguarda"
    pacientes ||--o{ personal_access_tokens : "tokens do app"
```

| Tabela | Campos principais | Observações |
|---|---|---|
| `tenants` | `nome`, `slug`, `timezone` | a coluna `schema` foi removida em 2022 |
| `users` | `tenant_id`, `name`, `email`, `password`, `papel` (admin, recepcao, profissional) | equipe da clínica |
| `profissionais`, `servicos` | `tenant_id`, nome; `servicos.duracao_minutos` | |
| `disponibilidades` | `tenant_id`, `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | |
| `bloqueios` | `tenant_id`, `profissional_id` (nulo = clínica toda), `data`, `data_fim`, `motivo` | feriados vêm de `config/feriados.php` |
| `pacientes` | `tenant_id`, `nome`, `cpf` (**cifrado**), `cpf_hash`, `telefone`, `email`, `senha`, `aceita_whatsapp` | único por `(tenant_id, email)` |
| `agendamentos` | `tenant_id`, paciente, profissional, serviço, `inicio`, `fim`, `status`, `notas_clinicas` (**cifrado**), `link_teleconsulta`, `convenio`, `lembrete_enviado_em` | status: agendado, confirmado, cancelado, faltou, realizado |
| `anexos` | `tenant_id`, `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | |
| `lista_espera` | `tenant_id`, paciente, profissional (opcional), serviço, `data_desejada`, `avisado_em` | |
| `personal_access_tokens` | `tokenable` (paciente), `token`, `last_used_at`, `expires_at` | Sanctum |
| `failed_jobs`, `password_resets` | padrão do Laravel | |

Horários são gravados no horário local da clínica; o fuso de cada clínica está em `tenants.timezone`.

## 6. Interfaces públicas

### 6.1 API do app do paciente (`/api/v1`, JSON, Bearer token)

| Método e rota | Uso |
|---|---|
| `POST /api/v1/auth/token` | login do paciente (`email`, `senha`, `clinica`, `dispositivo`); devolve token |
| `GET /api/v1/horarios` | horários livres (`profissional_id`, `servico_id`, `data`); rejeita data no passado |
| `GET /api/v1/agendamentos` | agendamentos do paciente, paginados |
| `POST /api/v1/agendamentos` | marca ou reagenda; 409 se o horário foi ocupado |
| `DELETE /api/v1/agendamentos/{id}` | cancela; 404 se o agendamento é de outro paciente |

Contrato: versão na URL; a v1 não pode quebrar enquanto houver app antigo instalado ([ADR-009](adrs/ADR-009-api-rest-versionada-na-url.md)).

### 6.2 Painel web

Rotas HTML com sessão: `/login`, `/agenda`, `/agendamentos/novo`, `/agendamentos`, `/agendamentos/{id}/status`, `/agendamentos/{id}/anexos`, `/anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `/profissionais`, `/lista-espera`.

### 6.3 Operação

- `GET /health`: `{"status":"ok"}`, sem autenticação.
- Comandos: `lembretes:enfileirar`, `relatorios:faltas`.

### 6.4 Integrações de saída

| Sistema | Protocolo | Uso |
|---|---|---|
| WhatsApp Cloud API (Meta) | HTTPS/JSON, `graph.facebook.com/{versao}/{phone_number_id}/messages`, template | lembrete principal |
| Twilio | HTTPS/REST | SMS de fallback |
| Amazon S3 | HTTPS (API S3) | anexos |
| Sentry | HTTPS (SDK `sentry-laravel`) | erros |

## 7. Escalabilidade

- **Aplicação sem estado local:** sessão no Redis ([ADR-013](adrs/ADR-013-sessoes-no-redis.md)) e anexos no S3 ([ADR-012](adrs/ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Por isso a aplicação roda em mais de uma instância atrás do balanceador (duas, segundo os rastros).
- **Trabalho assíncrono:** lembretes saem da requisição e do scheduler para o worker ([ADR-006](adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)). O worker escala adicionando processos.
- **Deploy:** uma migration só para todas as clínicas ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)); o custo do deploy não cresce com o número de clínicas, mas cresce com o tamanho das tabelas compartilhadas.
- **Banco:** uma instância de Postgres para todas as clínicas; é o ponto central de escala. Índice em `tenant_id` em todas as tabelas da clínica.
- **Busca de pacientes:** feita no banco (nome com filtro; CPF por `cpf_hash`). Um teste com Meilisearch em 2023 foi revertido porque, para o volume da época (maior clínica com uns 30 mil pacientes), "a busca de hoje no banco dá conta" (#geral, 2023-06-06).
- **Lembretes:** o `lembretes:enfileirar` percorre todas as clínicas a cada 10 minutos, em sequência.

## 8. Segurança

- **Isolamento entre clínicas** na aplicação: `TenantScope` em todos os models da clínica e `IdentificarTenant` em todas as rotas autenticadas ([ADR-015](adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). Testes em `tests/Feature/Tenancy/`.
- **Dados sensíveis:** `cpf` e `notas_clinicas` cifrados com a `APP_KEY` (cast `encrypted`); busca por `cpf_hash` com HMAC e chave separada `CPF_HASH_KEY` ([ADR-014](adrs/ADR-014-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)). Os campos ficam em `$hidden` no model `Paciente`.
- **Autenticação:** painel com sessão (cookie cifrado, CSRF); API com token opaco Sanctum, revogável ([ADR-010](adrs/ADR-010-autenticacao-da-api-com-sanctum.md)). Senhas com hash (`hashed`).
- **Anexos:** bucket privado; download só por URL pré-assinada de 10 minutos, gerada depois de conferir login e clínica; tipos e tamanho validados (pdf, jpg, png, txt; até 10 MB).
- **API:** throttle de 60 requisições por minuto por usuário ou IP.
- **Proxy:** `TrustProxies` confia em todos os proxies (`'*'`), para rodar atrás do balanceador.

## 9. Observabilidade

- **Erros:** Sentry (`sentry/sentry-laravel` 4, `app/Exceptions/Handler.php`); o postmortem de 2022 cita alerta por volume de erro.
- **Logs:** `LOG_CHANNEL=stderr`, lidos pela plataforma de contêiner. Logs de domínio: mudança de status de agendamento (com usuário, de/para), aviso da lista de espera, falha de canal de lembrete (`Log::warning`).
- **Saúde:** `GET /health` para o balanceador; healthchecks no compose para Postgres, Redis e `app`.
- **Fila:** jobs que esgotam as tentativas vão para `failed_jobs` e podem ser reprocessados com `queue:retry`.
- **Não há** métricas de aplicação nem tracing (`SENTRY_TRACES_SAMPLE_RATE=0`).

## 10. Riscos

Riscos e problemas que vi no código e nos rastros. Nenhum foi corrigido aqui (fora do escopo).

| # | Risco | Evidência | Efeito possível |
|---|---|---|---|
| R1 | **Isolamento depende do código.** Consultas fora do Eloquent ou fora de uma requisição não são filtradas: o `TenantScope` só filtra quando o `TenantContext` está ativo. | `app/Tenancy/TenantScope.php`; `DB::table` em `CriptografarDadosPacientes`; `DB::raw` em `RelatorioFaltas`; comandos e jobs sem contexto | vazamento de dados entre clínicas se alguém esquecer o filtro manual |
| R2 | **Papéis não são aplicados.** `users.papel` existe (admin, recepção, profissional), mas nenhuma rota ou controller confere o papel. | `grep` por `ehAdmin`/`papel` em `app/` e `routes/` só acha o model | qualquer usuário da clínica faz tudo que o admin faz |
| R3 | **Tokens da API não expiram.** | `config/sanctum.php`: `'expiration' => null` | token de celular perdido vale até ser apagado |
| R4 | **Redis concentra fila, cache, sessões e travas.** | `.env.example`, `config/session.php`, `config/cache.php` | queda do Redis derruba login e lembretes ao mesmo tempo |
| R5 | **Dois provedores externos no caminho do lembrete**, com fallback só entre eles. | `config/lembretes.php`; instabilidade do Twilio em 2024-03-11 | lembretes atrasados ou duplicados (o envio pode ter saído antes de um timeout) |
| R6 | **Fuso horário.** Horários gravados em hora local e "agora" calculado por clínica; já houve lembrete 3h adiantado. | `Tenant::agora()`, `81c9949`, #geral 2022-11-08 | regressão se algum código novo usar `now()` do banco ou UTC |
| R7 | **Chaves no `.env.example`.** `APP_KEY` e `CPF_HASH_KEY` de desenvolvimento estão versionadas. | `.env.example` | se reaproveitadas fora do dev, dados cifrados ficam expostos |
| R8 | **`TrustProxies` com `'*'`.** | `app/Http/Middleware/TrustProxies.php` | sem o balanceador na frente, o IP do cliente pode ser forjado (afeta o throttle) |
| R9 | **Documentação de arquitetura desatualizada.** `docs/ARQUITETURA.md` descreve o sistema de 2019. | o próprio arquivo | pessoas e agentes de IA tratando como vigente o que mudou |
| R10 | **Infra de produção fora do repositório.** Não há IaC nem pipeline versionada; o que se sabe da AWS vem de Slack e postmortem. | ausência de arquivos de infra | difícil reproduzir ou auditar produção |
| R11 | **Aceite do WhatsApp só no painel.** A API v1 não expõe `aceita_whatsapp`, embora o #geral (2023-09-12) diga que entraria no app. | `routes/api.php`, `app/Http/Controllers/Api/V1/*` | paciente não consegue dar ou retirar o aceite sozinho |
| R12 | **Enfileiramento sequencial.** `lembretes:enfileirar` passa clínica por clínica a cada 10 min. | `app/Console/Commands/EnfileirarLembretes.php` | com muitas clínicas, a execução pode passar de 10 min (o `withoutOverlapping` pula a seguinte) |

---


