# ADR-008: Lembretes por SMS através do Twilio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte, Marcos Teixeira, Juliana Prado
- **Relações:**
  - depends on [ADR-007](ADR-007-interface-canal-lembrete.md)
  - amended by [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Helena conversou com 6 clínicas: "paciente não lê e-mail". A Odonto Vila Mariana mediu faltas de 22% em fevereiro de 2020. As clínicas pediam SMS, e muitas pediam WhatsApp.

## Opções consideradas

1. **Continuar só no e-mail**, melhorando texto e horário (por exemplo, 24h e 2h antes). Proposta do Marcos.
2. **SMS por um provedor externo.**
3. **WhatsApp.**

## Decisão

Opção 2, com o Twilio. Rafael: "provedor externo, não vou inventar nada. olhei o Twilio, API simples e tem número brasileiro". O SMS é uma implementação de `CanalLembrete` ([ADR-007](ADR-007-interface-canal-lembrete.md)), ativado por `LEMBRETES_CANAL=sms`.

- Opção 1 descartada: "o paciente não abre o e-mail, não é questão de horário" (Helena); Rafael concordou: "ficar só no e-mail não resolve as faltas".
- Opção 3 adiada: "whatsapp oficial hoje é bem burocrático. sms dá pra fazer rápido" (Juliana).

**Needs Input:** as fontes não registram outros provedores de SMS comparados com o Twilio. Falta saber se houve comparação de preço ou de alternativas.

## Consequências

### Positivas

- SMS em produção nas 3 parceiras em 2020-03-16 e no restante na semana seguinte.

### Negativas

- Custo por mensagem ("uns centavos", Marcos). Em 2023 o próprio SMS foi apontado como caro e pouco lido (Rafael, #geral, 2023-09-12).
- Dependência de um provedor externo: em 2024-03-11 o Twilio ficou instável, com timeouts, e jobs ficaram presos e repetidos (#arquitetura, 2024-03-12).
- Telefones sem DDD exigiram normalização (`13eb367`, hoje em `app/Lembretes/Telefone.php`).

## Emenda

Emendada pela [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) (2023-09-12): o SMS pelo Twilio continua no HEAD, mas deixa de ser o canal principal e vira fallback do WhatsApp.

## Evidências

- Commits: `8aad430` (canal de sms, twilio, 2020-03-12), `ecca671` (config dos lembretes no env), `13eb367` (telefone sem ddd no sms).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`, `app/Lembretes/Telefone.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16; 2024-03-12); `contexto/slack/geral.md` (2023-09-12).

---


