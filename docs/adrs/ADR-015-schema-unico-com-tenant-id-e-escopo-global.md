# ADR-015: Schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)
  - depends on [ADR-014](ADR-014-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)

## Contexto e problema

Em 2022-04-12 o deploy da release 2.14 (coluna `convenio`) ficou 5h30 rodando o `tenants:migrate` em 380 schemas, com erro 500 para as clínicas ainda não migradas. A ação principal do postmortem foi "Avaliar o modelo de multi-tenancy (responsável: Rafael)".

Qualquer opção precisava resolver dois problemas (ata de 2022-05-20):

1. o tempo de migration cresce com o número de clínicas (380 na época, previsão de passar de 600 até o fim de 2023);
2. durante o deploy existe um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

1. **(a) Manter um schema por clínica, com migrations em paralelo** (um job por schema). Protótipo da Juliana: de 5h30 para perto de 50 minutos com 8 processos.
2. **(b) Um banco por clínica.**
3. **(c) Schema único com Row Level Security (RLS) do Postgres.**
4. **(d) Schema único com `tenant_id` e escopo global na aplicação.**

## Decisão

Opção (d), proposta pelo Rafael e pelo Marcos:

- todas as tabelas da clínica ganham `tenant_id`;
- a trait `BelongsToTenant` aplica um escopo global (`TenantScope`) que filtra por `tenant_id` e preenche o campo na criação;
- o middleware `IdentificarTenant` identifica a clínica do usuário logado (ou do dono do token, na API) e guarda o tenant em `TenantContext`; jobs carregam o que precisam no payload;
- o `tenants:migrate` deixa de existir e volta a ser `php artisan migrate`.

Motivo registrado: "A migration passa a rodar uma vez só, independentemente do número de clínicas, e o deploy deixa de ter estado misto".

Opções descartadas:

- (a): "Só reduz o tempo; não muda a natureza do problema". O tempo continua crescendo, o estado misto continua e índices em paralelo podem derrubar o desempenho para todos (Thiago).
- (b): piora a migração (380 bancos) e a gestão de conexões; "o limite de conexões do RDS já é uma preocupação hoje".
- (c): conflita com o pool de conexões (uma requisição pode herdar a variável de sessão da anterior e ver outra clínica) e "ninguém do time domina RLS". Pode ser revisitada se o time ganhar experiência.

Condição: a unificação só começa depois da criptografia de campos em produção ([ADR-014](ADR-014-criptografia-em-nivel-de-campo-de-cpf-e-notas-clinicas.md)), como pediu a DPO. A migração em produção foi feita numa janela de sábado; em 2022-06-27 o Thiago confirmou "contagens batendo em todas as tabelas".

## Consequências

### Positivas

- Uma migration roda uma vez para todas as clínicas; acaba o estado misto no deploy.
- Clínica nova é só um registro em `tenants`, sem criar schema.
- Menos conexões e metadados; provavelmente uma instância de RDS menor (efeito colateral citado pelo Thiago, **não** o motivo).

### Negativas

- O isolamento deixa de vir do banco e passa a depender do código. Uma consulta fora do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. Mitigação combinada: testes de isolamento entre clínicas e revisão obrigatória desses usos.
- Fora de uma requisição (comandos e jobs) o `TenantContext` fica vazio e o escopo não filtra; o código precisa filtrar `tenant_id` à mão (ex.: `EnfileirarLembretes`).
- Bug introduzido na reescrita do comando de lembretes durante a unificação: comparação em UTC fez lembretes saírem 3h adiantados até o hotfix de 2022-11-08 (`81c9949`, #geral).
- A DPO precisa atualizar o RIPD (ação do Rafael na ata).

## Divergências entre fontes

As fontes divergem sobre **o motivo** da unificação:

- `contexto/atas/2022-05-20-reuniao-tenancy.md`: o motivo é o deploy (tempo de migration e estado misto). A economia no RDS é citada como efeito colateral e a ata registra que "**Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy".
- `contexto/slack/geral.md`, 2023-10-17: Helena, montando a apresentação para o conselho, escreve que "a unificação do banco foi pra economizar no RDS", e Thiago responde "sim, a conta caiu bastante depois disso".

**Fonte adotada: a ata.** Motivos: (1) é contemporânea à decisão e foi escrita por um participante (Marcos) logo após a reunião; (2) registra explicitamente que a economia não foi motivo, antecipando essa leitura; (3) é coerente com o postmortem, que originou a avaliação; (4) a mensagem de 2023 é de 17 meses depois, de quem não estava na reunião (Helena), e a resposta do Thiago confirma que a conta caiu (um fato), não que esse tenha sido o motivo. O `contexto/LEIA-ME.md` também avisa que "as pessoas falam de memória".

## Evidências

- Commits: `396964c` (escopo global de tenant nos models, 2022-06-07), `e75b0d0` (middleware IdentificarTenant), `08fab1a` (tabelas da clínica no schema public com tenant_id), `f60eb60` (comando para copiar os dados dos schemas), `f61f605` (testes de isolamento entre clínicas), `827b1b7` (remove schema por clínica, 2022-06-28), `9356b12` (tenant identificado pelo dono do token).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-05-20, 2022-06-27); `contexto/slack/geral.md` (2022-11-08, 2023-10-17).

---


