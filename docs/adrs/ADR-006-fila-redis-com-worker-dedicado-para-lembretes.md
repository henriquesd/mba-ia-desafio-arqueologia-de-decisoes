# ADR-006: Fila no Redis com worker dedicado para o envio dos lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - supersedes [ADR-005](ADR-005-lembretes-por-comando-agendado-sincrono.md)

## Contexto e problema

Em 2020-02-11 a Clínica Movimento reclamou de lembretes duplicados. O `lembretes:enviar` ([ADR-005](ADR-005-lembretes-por-comando-agendado-sincrono.md)) levava até 14 minutos, porque o envio era síncrono, com uma conexão SMTP por e-mail, e o SMTP da VPS ficava lento à tarde. Como o cron chamava a cada 10 minutos, duas execuções se sobrepunham.

`withoutOverlapping` resolveria a duplicação, mas não o tempo: "a execução seguinte só pula e os lembretes atrasam" (Juliana). A decisão foi tirar o envio de dentro do comando. Faltava escolher a fila.

## Opções consideradas

1. **Driver `database`** (tabela `jobs` no Postgres).
2. **Redis**, com um contêiner de Redis na VPS e o worker num contêiner separado.
3. **Amazon SQS.**

## Decisão

Opção 2: "redis + worker dedicado". O comando passa a se chamar `lembretes:enfileirar`, só seleciona o que deve sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default` "pq vai ter outras coisas lá". Uma trava por agendamento no cache evita despachar o mesmo lembrete duas vezes, e o `withoutOverlapping` entra junto.

- `database` descartado: o worker faz polling e lock na tabela `jobs` o tempo todo, o que pesaria no Postgres, já apertado na VPS à tarde; e havia a dúvida de em qual schema a tabela ficaria ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)).
- SQS descartado: o sistema não estava na AWS. Rafael: "não vou abrir conta na aws só pra ter fila. se um dia a gente for pra lá a gente revê".

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos e as reclamações de duplicados pararam (#arquitetura, 2020-02-17 e 2020-02-18).
- O Redis passou a servir outras necessidades depois: cache, sessões ([ADR-013](ADR-013-sessoes-no-redis.md)) e a trava de despacho.
- Em incidentes, jobs ficam na fila e podem ser reprocessados (`docs/postmortems/2022-04-12-deploy-travado.md`, "O que funcionou").

### Negativas

- Um serviço a mais (Redis) e um processo a mais (worker) para operar.
- Timeouts entre job, worker e `retry_after` precisam ser coerentes. Em 2024-03-12 jobs ficaram presos e repetidos porque o worker matava o job antes do timeout dele (#arquitetura); foi corrigido com ajuste de configuração em `83763e2`.

## Needs Input

- **Needs Input:** depois da ida para a AWS em 2021 ([ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)) a fila continuou no Redis (ElastiCache). As fontes não dizem se a promessa de "rever" o SQS foi cumprida. Falta saber se o SQS foi reavaliado e por que o Redis ficou.

## Evidências

- Commits: `e4cf1d5` (redis e worker no docker-compose, 2020-02-12), `2fb26b9` (job de envio do lembrete), `d79772d` (`lembretes:enviar` vira `lembretes:enfileirar`), `8142e75` (evita lembrete duplicado na fila), `6252025` (tabela de failed jobs).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18; 2024-03-12).

---


