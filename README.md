# Horalis: arqueologia de decisões com IA

Entrega do desafio "Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA" (MBA em Engenharia de Software com IA, Full Cycle). O enunciado original está no repositório base: <https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes> (commit `683762f`, arquivo `README.md`).

O objetivo foi reconstruir, a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`), as decisões arquiteturais da Horalis e o retrato da arquitetura de hoje, **sem inventar nada**. O que as fontes não respondem ficou marcado como **Needs Input**.

## Como navegar a entrega

| Parte | Onde | O que tem |
|---|---|---|
| Índice das decisões | [`docs/adrs/README.md`](docs/adrs/README.md) | linha do tempo, grafo Mermaid das relações, ADRs com Needs Input, divergências e candidatos que não viraram ADR |
| ADRs | [`docs/adrs/ADR-001...ADR-016`](docs/adrs/) | 16 decisões de 2019 a 2023, em MADR, com evidências |
| HLD | [`docs/HLD.md`](docs/HLD.md) | o sistema como está no HEAD: componentes, fluxos, dados, interfaces, escala, segurança, observabilidade e riscos |
| C4 | [`docs/c4/`](docs/c4/) | `horalis-c1.puml` (contexto), `horalis-c2.puml` (containers), `horalis-c3.puml` (componentes da aplicação) |

**Ordem sugerida de leitura:**

1. [`docs/adrs/README.md`](docs/adrs/README.md): visão das 16 decisões em cinco fases.
2. As ADRs que mais explicam o sistema de hoje: [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) (tenancy), [ADR-006](docs/adrs/ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md) e [ADR-016](docs/adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) (lembretes), [ADR-009](docs/adrs/ADR-009-api-rest-versionada-na-url.md) (API).
3. [`docs/HLD.md`](docs/HLD.md) e, junto, os três diagramas C4.
4. As demais ADRs, pela linha do tempo.

Para compilar os diagramas (precisa de Java e do `plantuml.jar` das releases oficiais):

```
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|---|---|
| **Claude Code** (CLI, modelo Claude Opus) | ferramenta principal: leu o PDF do enunciado, clonou o repositório, rodou `git log`/`git show` para levantar o histórico, leu os rastros e o código, propôs a lista de decisões, escreveu as ADRs, o índice, o HLD e os C4, e rodou as verificações de hashes e caminhos |
| **Terminal (git)** | fonte de verdade para conferir cada afirmação da IA: `git cat-file -e`, `git log main -- <caminho>`, `git show --stat` |

Não usei os plugins do professor (`claude-mkt-place`). Os formatos (MADR em português, status em inglês, datas `AAAA-MM-DD`, marcação `Needs Input`, citação de commits) foram dados direto no pedido, porque o enunciado avisa que o gerador de ADRs traduz status e não cita commits.

## Como o trabalho foi organizado

1. **Enunciado primeiro.** Leitura do PDF do desafio e extração dos critérios de aceite como checklist (8 a 16 ADRs, numeração por data, hash + caminho em cada ADR, relações nas duas pontas, Needs Input, divergência, 4+ candidatos descartados, C4 compilando).
2. **Clone completo** do repositório base (sem `--depth`), para ter os 163 commits.
3. **Rastros antes do código.** `contexto/LEIA-ME.md` (avisa que o material é incompleto e que "as pessoas falam de memória"), depois as duas atas, o e-mail da DPO, os dois canais do Slack, o `docs/ARQUITETURA.md` e o postmortem. Aqui saíram os **porquês** e as alternativas.
4. **Histórico do git.** `git log --reverse` completo, depois `git show --stat` nos commits que pareciam decisão (novos containers, troca de driver, remoção de mecanismo). Aqui saíram as **datas** e os **hashes**. Os commits não têm corpo de mensagem (só os três reverts), então nenhum porquê veio deles.
5. **Cruzamento.** Para cada candidato: tem rastro com motivo? tem commit que implementa? ainda existe no HEAD? foi desfeito? Isso gerou três listas: decisões com motivo nas fontes, decisões sem motivo (Needs Input) e casos que não são matéria de ADR (regra dos 3 Es).
6. **ADRs**, em ordem cronológica, com relações (supersedes, amends, depends on, relates to) escritas nas duas pontas quando é substituição ou emenda.
7. **Índice** com o grafo Mermaid montado a partir dos metadados, e não o contrário.
8. **HLD e C4 a partir do HEAD**: `docker-compose.yml`, `routes/`, `app/`, `config/` e `database/migrations/`. O `docs/ARQUITETURA.md` foi usado só como fonte histórica, porque descreve o sistema de 2019.
9. **Verificação mecânica**: todo hash citado com `git cat-file -e` e todo caminho com `git log main --oneline -- <caminho>`.

## Prompts

Prompt inicial, escrito por mim:

```text
read the challenge @Downloads\ex-mba-ab and do what is requested to do.
create a new folder to do the implementation, named "mba-ia-desafio-xxx"
(adjust the name accordingly)
```

Critério de investigação aplicado a cada decisão (adaptado da dica final do enunciado: "Toda vez que ela afirmar o porquê de uma decisão, pergunte de onde saiu"):

```text
Para cada decisão candidata, responda só com o que estiver nas fontes:
1. Qual commit (hash) implementa e qual a data dele?
2. Qual rastro (arquivo + data/hora da mensagem) registra o porquê?
3. Quais alternativas aparecem nas fontes e por que foram descartadas?
4. Alguma fonte diz um motivo diferente? Qual é mais confiável e por quê?
5. Ela passa nos 3 Es (estrutural, evidente, estável)?
Se o porquê ou as alternativas não estiverem em nenhuma fonte, escreva
"Needs Input" e diga exatamente o que falta saber. Não preencha com o
que parece razoável.
```

Prompt de verificação das evidências, rodado no fim:

```text
Extraia todos os hashes (7+ caracteres hex entre crases) e todos os
caminhos de arquivo citados em docs/adrs/ADR-*.md. Para cada hash rode
git cat-file -e <hash>; para cada caminho rode git log main --oneline --
<caminho>. Liste só o que falhar.
```

## Onde a IA errou e como percebi

1. **Mais ADRs do que o permitido.** A primeira lista de decisões tinha 17 itens, incluindo um ADR para o evento `AgendamentoStatusAlterado` (2022-10-04). O critério do enunciado é de 8 a 16. Revendo pela regra dos 3 Es, o evento é padrão de implementação interno, sem nenhum rastro de discussão (só os commits `8aad4ed` e `9c5c3ab`): não é estrutural nem evidente. **Correção:** saiu da lista de ADRs e foi para os candidatos descartados no índice, com a justificativa.
2. **Diagrama C3 com texto em itálico por acidente.** Para evitar problemas com `\` nos nomes de classe PHP (`App\Agenda\Disponibilidade`), a IA trocou as barras invertidas com `sed`, mas o resultado foi `App//Agenda//Disponibilidade`. A conferência do arquivo mostrou o `//`, que no PlantUML é marcação de *itálico* (creole). **Correção:** troca para `/` simples e nova conferência com `grep -c '//'` (zero ocorrências).
3. **Motivo "óbvio" sem fonte para o PostgreSQL.** A explicação que soa razoável é "escolheram Postgres por causa dos schemas por clínica". Nenhuma fonte diz isso: a ata do kickoff trata o banco na seção 2 ("o Rafael já deixou configurado") e o isolamento só na seção 3. **Correção:** a [ADR-002](docs/adrs/ADR-002-postgresql-como-banco-de-dados.md) ficou com Needs Input e um aviso explícito de que a ligação com os schemas não pode ser afirmada.
4. **Motivo da unificação.** Lendo só o Slack, a resposta seria "unificaram o banco para economizar no RDS" (#geral, 2023-10-17, Helena e Thiago). A ata de 2022-05-20 diz o contrário, de forma explícita: "Não foi motivo da escolha". **Correção:** a [ADR-015](docs/adrs/ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) registra a divergência e justifica por que adota a ata.
5. **Caminho do enunciado.** O pedido citava `Downloads\ex-mba-ab` como pasta; a primeira tentativa de listar a pasta falhou. O enunciado era o arquivo `Downloads/ex-mba-ab.pdf`. A pasta de trabalho `mba-ia-desafio-arqueologia-de-decisoes` já existia como um clone limpo do base, sem alterações, e foi reaproveitada.

## Restrições respeitadas

- Só foram criados ou alterados `README.md`, `docs/adrs/`, `docs/HLD.md` e `docs/c4/`. Código, configuração, testes e rastros estão como no base.
- O histórico do base está intacto (sem rebase, squash ou force push).
- Problemas encontrados no código (papéis não aplicados, tokens sem expiração, isolamento dependente do código etc.) estão na seção de riscos do [HLD](docs/HLD.md#10-riscos), não corrigidos.

---


