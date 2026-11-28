# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - amends [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md)
  - depends on [ADR-007](ADR-007-interface-canal-lembrete.md)

## Contexto e problema

Desde 2020 as clínicas pediam WhatsApp ([ADR-008](ADR-008-sms-via-twilio-para-lembretes.md)); naquela época ele foi adiado por ser "bem burocrático". Em 2023 o SMS era o único canal ativo e as faltas continuavam altas: 18% nas clínicas do piloto. Rafael: o SMS "é caro por mensagem e paciente lê muito menos que whatsapp".

## Opções consideradas

1. **Ficar só no SMS**, que já funcionava (pergunta do Thiago).
2. **WhatsApp por um BSP** (Business Solution Provider), "o caminho mais comum" segundo o Thiago.
3. **WhatsApp direto pela Cloud API da Meta.**

## Decisão

Opção 3, anunciada em 2023-09-12 para todas as clínicas, depois de um piloto com 40 clínicas em julho e agosto:

- o WhatsApp é o canal principal; o SMS fica de fallback;
- só recebe WhatsApp o paciente com `aceita_whatsapp` marcado (opt-in no cadastro). Sem aceite, ou se a mensagem falhar, sai SMS;
- implementado como mais uma implementação de `CanalLembrete` ([ADR-007](ADR-007-interface-canal-lembrete.md)), com uma cadeia (`CanalComFallback`) montada por `FabricaDeCanais` a partir de `config('lembretes.canais')` (`['whatsapp', 'sms']`).

Opções descartadas:

- (1): "o SMS é o 18% do piloto" (Rafael). No piloto com WhatsApp, as faltas caíram de 18% para 11%.
- (2): "olhamos dois BSPs. cobram por mensagem em cima do que a meta já cobra, e seria mais um intermediário guardando dado de paciente" (Juliana). E "a Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete" (Rafael).

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto.
- Nenhum intermediário a mais com dados de pacientes.
- O job quase não mudou, graças à interface de 2020.

### Negativas

- Dois provedores externos no caminho crítico do lembrete (Meta e Twilio).
- Depende de template aprovado pela Meta (`WHATSAPP_TEMPLATE`) e da versão da Graph API (`v18.0` por padrão em `config/lembretes.php`).
- O aceite ficou só no painel; no app ele entraria "na próxima versão" (Beatriz). No HEAD a API `/api/v1` não expõe esse campo.
- O e-mail deixou de ser canal: `config/lembretes.php` lista só `whatsapp` e `sms`, e a classe `EmailCanal` foi removida depois, em `5b4aca3` (2023-12-05).

## Emenda

Emenda a [ADR-008](ADR-008-sms-via-twilio-para-lembretes.md): o SMS pelo Twilio continua, mas como fallback, e não mais como o canal único configurado em `LEMBRETES_CANAL`.

## Evidências

- Commits: `174d1ba` (canal de whatsapp pela cloud api, 2023-09-05), `e1dc55f` (opt-in de whatsapp no cadastro do paciente), `16d93d2` (whatsapp como canal principal com fallback para sms, 2023-09-12), `0e38e8f` (testes do fallback).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`, `tests/Unit/CanalComFallbackTest.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10).

---


