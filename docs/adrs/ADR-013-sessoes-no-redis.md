# ADR-013: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)
  - relates to [ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`, conforme `docs/ARQUITETURA.md`). Com a segunda instância atrás do balanceador, em 2021-08-09, usuários começaram a ser "deslogados do nada": "trocou de instância, perdeu a sessão" (Juliana, #arquitetura, 2021-08-10).

## Opções consideradas

1. **Manter a sessão em arquivo** e rodar uma instância só (paliativo aplicado no dia).
2. **Sessão no Redis** que já existia no ElastiCache.

## Decisão

Opção 2, "no mesmo movimento" dos anexos no S3 ([ADR-012](ADR-012-anexos-no-s3-com-url-pre-assinada.md)). Rafael: "a sessão vai pro Redis, que a gente já tem no ElastiCache" e "é só SESSION_DRIVER=redis, usa a conexão que já existe". O commit também mudou o cache padrão para Redis.

**Needs Input:** as fontes não registram outras opções (sessão no banco, sticky sessions no balanceador). Falta saber se foram consideradas.

## Consequências

### Positivas

- Login estável com várias instâncias; duas instâncias de volta no balanceador em 2021-08-18.
- Nenhum serviço novo: reaproveita o Redis da fila ([ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)).

### Negativas

- O Redis passa a concentrar fila, cache, travas de lembrete e sessões. Se ele cair, o painel perde as sessões além de parar a fila.

## Evidências

- Commits: `4e96d46` (sessões no redis, 2021-08-17).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18); `docs/ARQUITETURA.md` (Autenticação, estado anterior); `docs/postmortems/2022-04-12-deploy-travado.md` ("Redis gerenciado (ElastiCache) para fila e sessões").

---


