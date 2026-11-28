# ADR-005: Lembretes enviados de forma síncrona por um comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-04
- **Decisores:** Juliana Prado, Rafael Lima
- **Relações:**
  - superseded by [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O MVP prometia às clínicas um lembrete da consulta por e-mail. O kickoff já tinha definido "Lembretes: comando agendado no cron (detalhes com a Juliana)". Faltava decidir como o envio seria feito.

## Opções consideradas

1. **Comando agendado que seleciona e envia na hora**, de forma síncrona, pelo SMTP.
2. **Needs Input:** as fontes não registram alternativa avaliada na época (por exemplo fila). A única pista é o "por enquanto" do Rafael, que indica que outra forma era conhecida mas foi adiada.

## Decisão

Opção 1. O comando `php artisan lembretes:enviar`, agendado no `app/Console/Kernel.php` a cada 10 minutos, passa por todas as clínicas, busca os agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora e grava `lembrete_enviado_em`.

Motivo registrado: volume pequeno. Rafael: "por enquanto síncrono mesmo, são 3 clínicas" (#arquitetura, 2019-06-03).

## Consequências

### Positivas

- Simples: nenhum serviço novo além do cron que já existia na VPS.

### Negativas

- O tempo de execução cresce com o número de clínicas e com a lentidão do SMTP. Em fevereiro de 2020 o comando levou 14 minutos; como o cron chamava a cada 10, duas execuções pegavam os mesmos agendamentos e pacientes receberam o lembrete duas ou três vezes (#arquitetura, 2020-02-11).

## Substituição

Substituída pela [ADR-006](ADR-006-fila-redis-com-worker-dedicado-para-lembretes.md): o comando vira `lembretes:enfileirar` (`d79772d`, 2020-02-17).

## Evidências

- Commits: `2187466` (lembrete de consulta por email, 2019-06-04), `4115d91` (não mandar lembrete para agendamento cancelado), `d79772d` (o comando é substituído, 2020-02-17).
- Arquivos: `app/Console/Commands/EnviarLembretes.php`, `app/Mail/LembreteConsulta.php` (no histórico da `main`), `app/Console/Kernel.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11); `docs/ARQUITETURA.md` (Lembretes).

---


