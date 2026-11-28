# ADR-004: Hospedagem em uma VPS única com deploy por script

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO)
- **Relações:**
  - superseded by [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)

## Contexto e problema

O MVP precisava de um lugar para rodar em produção a partir de julho de 2019, para três clínicas.

## Opções consideradas

1. **Uma VPS contratada pelo Rafael**, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor.
2. **Needs Input:** as fontes não registram outra opção avaliada (nuvem gerenciada, PaaS etc.).

## Decisão

Opção 1. A ata do kickoff registra: "Hospedagem: uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups" e "Envio de e-mail: SMTP do provedor da VPS por enquanto". O `docs/ARQUITETURA.md` descreve tudo numa VPS, com backup diário do banco feito pelo provedor e deploy por `scripts/deploy.sh`. O cron do servidor chamava o `schedule:run` (`scripts/crontab`).

**Needs Input:** o motivo da escolha não está nas fontes. Falta saber por que uma VPS e não outra forma de hospedagem (custo, familiaridade do Rafael, prazo).

## Consequências

### Positivas

- Infraestrutura simples e barata para três clínicas; um só servidor para manter.

### Negativas

- Banco, aplicação e cron disputam a mesma máquina. Em 2020 o Rafael recusou o driver `database` da fila porque "pesaria no Postgres, que já fica apertado na VPS de tarde" (#arquitetura, 2020-02-12).
- O SMTP da VPS ficava lento à tarde e contribuiu para os lembretes duplicados de 2020 (#arquitetura, 2020-02-11).
- Operação manual: disco em 85% por dumps antigos em 2020-05-06 (#arquitetura).

## Substituição

Substituída pela [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md). O script de deploy, o crontab e a configuração do supervisor saem em `cad4e26` (2021-06-08); a VPS foi desligada em 2021-06-30, segundo o #arquitetura de 2021-06-07.

## Evidências

- Commits: `48fa4b5` (script de deploy na vps, 2019-06-25), `e4cf1d5` (supervisor do worker na VPS, 2020-02-12), `cad4e26` (remove script de deploy da vps, 2021-06-08).
- Arquivos: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` (no histórico da `main`, removidos em `cad4e26`), `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `docs/ARQUITETURA.md` (Infraestrutura); `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12, 2020-05-06, 2021-06-07).

---


