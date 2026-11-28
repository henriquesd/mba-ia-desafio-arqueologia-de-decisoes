# ADR-011: Migração da infraestrutura da VPS para a AWS com serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o anúncio é do Rafael Lima; as fontes não dizem quem decidiu)
- **Relações:**
  - supersedes [ADR-004](ADR-004-hospedagem-em-vps-unica.md)

## Contexto e problema

Até 2021 tudo rodava numa VPS única ([ADR-004](ADR-004-hospedagem-em-vps-unica.md)). A decisão de sair dela aparece nas fontes **só depois de executada**: em 2021-06-07 o Rafael registra no #arquitetura que "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30". A Juliana responde "finalmente", o que sugere uma vontade antiga, mas sem dizer o motivo.

O `contexto/LEIA-ME.md` avisa que "há decisões que aparecem só depois de tomadas, sem a discussão que levou até elas". Esta é uma delas.

## Opções consideradas

1. **AWS com serviços gerenciados** (RDS para o Postgres, ElastiCache para o Redis, aplicação e worker em instâncias próprias, depois S3 e balanceador de carga).
2. **Needs Input:** as fontes não registram outras opções avaliadas (continuar na VPS com mais recursos, outro provedor de nuvem).

## Decisão

Opção 1. Sinais no código, antes e depois do anúncio:

- `69b2887` (2021-05-11): "configuração para rodar atrás do load balancer" (`TrustProxies` com `'*'` e log em `stderr`).
- `cad4e26` (2021-06-08): remove `scripts/deploy.sh`, `scripts/crontab` e a config do supervisor da VPS.
- `d93c79b` (2021-06-15): o scheduler, que antes era o cron da VPS, ganha contêiner próprio (`schedule:work`).

**Needs Input:** o motivo da migração não está em nenhuma fonte. Falta saber o que levou à saída da VPS (escala, disponibilidade, backups, custo, preparação para várias instâncias) e quem tomou a decisão.

## Consequências

### Positivas

- Banco e Redis gerenciados (RDS e ElastiCache), sem backups manuais na VPS (comparar com #arquitetura, 2020-05-06).
- Abriu caminho para várias instâncias atrás de um balanceador. Isso exigiu tirar o estado do disco local: anexos no S3 ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)) e sessões no Redis ([ADR-013](ADR-013-sessoes-no-redis.md)).
- O deploy passou a ser feito por uma pipeline (`docs/postmortems/2022-04-12-deploy-travado.md`, "Contexto da infraestrutura").

### Negativas

- Limite de conexões do RDS virou preocupação, citada como motivo para descartar "um banco por clínica" (ata de 2022-05-20).
- A primeira tentativa de segunda instância (2021-08-09) quebrou anexos e sessões, porque ainda estavam em disco local (#arquitetura, 2021-08-10).
- Ao ir para a AWS a fila continuou no Redis; não há registro de que o SQS tenha sido reavaliado, como prometido em 2020 ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

## Evidências

- Commits: `69b2887` (rodar atrás do load balancer, 2021-05-11), `cad4e26` (remove script de deploy da vps, 2021-06-08), `d93c79b` (scheduler em contêiner próprio, 2021-06-15).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `docker-compose.yml`, `scripts/deploy.sh` (no histórico da `main`).
- Rastros: `contexto/slack/arquitetura.md` (2021-06-07; 2021-08-10); `docs/postmortems/2022-04-12-deploy-travado.md` (Contexto da infraestrutura); `contexto/atas/2022-05-20-reuniao-tenancy.md` (opção b); `contexto/LEIA-ME.md`.

---


