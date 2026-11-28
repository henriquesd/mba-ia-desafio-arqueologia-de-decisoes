# ADR-002: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - relates to [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) (o isolamento por schema usa recursos do PostgreSQL)

## Contexto e problema

O MVP precisava de um banco relacional para agenda, pacientes e agendamentos. A ata do kickoff registra o banco como ponto já resolvido, sem discussão.

## Opções consideradas

1. **PostgreSQL.**
2. **Needs Input:** as fontes não registram nenhuma alternativa avaliada (por exemplo MySQL, padrão mais comum em projetos Laravel). Falta saber se alguma outra opção foi considerada.

## Decisão

PostgreSQL. A ata do kickoff diz apenas: "Banco: Postgres (o Rafael já deixou configurado)". O primeiro commit do projeto já vem com `DB_CONNECTION=pgsql`.

**Needs Input:** o motivo da escolha não aparece em nenhuma fonte. Falta saber por que o Postgres foi escolhido (experiência do Rafael, recursos como schemas e `search_path`, custo, outro motivo). Não dá para afirmar que a escolha foi feita *por causa* dos schemas: a ata trata o banco (seção 2) antes e separado do isolamento por clínica (seção 3).

## Consequências

### Positivas

- O isolamento por schema da [ADR-003](ADR-003-isolamento-por-schema-por-clinica.md) foi possível porque o Postgres tem schemas e `search_path`.
- A escolha sobreviveu a todas as mudanças de infraestrutura: VPS (2019), RDS na AWS (2021) e, no ambiente de desenvolvimento, versões 13, 15 e 16 (`ea99585`, `3962b4f`, `c83bd4a`).

### Negativas

- O código depende de recursos específicos do Postgres em vários momentos (schemas e `search_path` até 2022, `now()` do Postgres em UTC, que causou o bug dos lembretes adiantados em 2022-11-08, conforme `contexto/slack/geral.md`).

## Evidências

- Commits: `c5c258b` (projeto inicial, `.env.example` com `DB_CONNECTION=pgsql`), `c83bd4a` (postgres 16 no compose).
- Arquivos: `.env.example`, `config/database.php`, `docker-compose.yml`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"); `docs/ARQUITETURA.md` (Visão geral e Banco de dados).

---


