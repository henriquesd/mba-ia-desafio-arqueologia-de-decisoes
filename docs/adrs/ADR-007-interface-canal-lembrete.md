# ADR-007: Interface `CanalLembrete` para desacoplar o envio dos lembretes do provedor

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Juliana Prado, Helena Duarte
- **Relações:**
  - relates to [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md) (primeira implementação nova sobre a interface)
  - relates to [ADR-016](ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) (WhatsApp e cadeia de fallback sobre a interface)

## Contexto e problema

Em 2020-03-10 o time decidiu sair do lembrete só por e-mail e adotar SMS ([ADR-008](ADR-008-sms-via-twilio-para-lembretes.md)). A Helena pediu: "um dia vai ter WhatsApp, deixa preparado". Era preciso decidir como o job de envio ia conversar com cada provedor.

## Opções consideradas

1. **O job chama o provedor diretamente** (por exemplo, o Twilio dentro do `EnviarLembreteAgendamento`).
2. **Uma interface de canal**, com cada provedor como uma implementação, escolhida fora do job.

## Decisão

Opção 2. Rafael: "o job não chama o Twilio direto. cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela. O SMS é outra implementação. quando vier whatsapp é só mais uma". O canal era escolhido "por enquanto simples: um canal pra todo mundo, configurado no .env" (`LEMBRETES_CANAL`).

A opção 1 não foi defendida por ninguém na conversa; foi descartada pelo próprio Rafael ao propor a interface, pensando no WhatsApp.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou "como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms. quase não mexemos no job" (Marcos). Juliana: "a interface de 2020 se pagou" (#geral, 2023-09-12).
- Em desenvolvimento os canais usam um decorador `LogCanal`, sem chamar provedores reais.

### Negativas

- A escolha de canal ficou global (um canal para todas as clínicas, via `.env`); preferência por clínica ficou de fora.
- A interface ganhou métodos depois (`nome()`, `aceita()`) para suportar o fallback, mudando todas as implementações em `16d93d2`.

## Evidências

- Commits: `850b301` (interface de canal pros lembretes, 2020-03-10), `16d93d2` (fallback e fábrica de canais, 2023-09-12).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/FabricaDeCanais.php`, `app/Lembretes/Canais/LogCanal.php`, `app/Providers/AppServiceProvider.php`, `app/Lembretes/Canais/EmailCanal.php` (no histórico da `main`).
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10); `contexto/slack/geral.md` (2023-09-12).

---


