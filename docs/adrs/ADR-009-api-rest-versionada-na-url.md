# ADR-009: API REST para o app do paciente, versionada na URL (`/api/v1`)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Marcos Teixeira
- **Relações:**
  - relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md) (a API mora no mesmo monólito)

## Contexto e problema

Em 2021-02-17 o escopo da primeira versão do app do paciente foi fechado: ver horários livres, marcar, ver os agendamentos e cancelar. Até ali tudo era Blade. O app precisava de uma API.

Um app de loja não pode ser forçado a atualizar: "tem paciente que vai ficar meses com a versão velha instalada" (Beatriz). A API não pode quebrar contrato.

## Opções consideradas

1. **REST com a versão na URL** (`/api/v1/...`).
2. **REST com a versão no header.**
3. **API GraphQL**, prevista em 2019 nos "Próximos passos" do `docs/ARQUITETURA.md`.

## Decisão

Opção 1. A API mora no mesmo monólito, em `routes/api.php`. Se o contrato mudar muito, nasce uma `/api/v2` e a v1 continua viva até o pessoal atualizar.

- Opção 2 descartada: "até seria [mais correto], mas na URL é mais fácil de enxergar no log e de rotear. e no app é só a base url" (Beatriz). Rafael: "vai de URL. simples".
- Opção 3: ver Needs Input.

## Consequências

### Positivas

- O app 3.0 continuou na `/api/v1`, sem precisar de v2 (#arquitetura, 2023-08-01). A atualização para Laravel 10 "não mudou nada pra fora" (2023-07-05).
- A versão aparece no log e nas rotas (`Route::prefix('v1')`).

### Negativas

- Toda mudança de contrato precisa ser compatível com a v1 enquanto houver app antigo instalado.
- O painel (Blade) e a API compartilham código, deploy e banco; um deploy com erro atinge os dois (como no incidente de 2022-04-12, com erro 500 em `GET /api/v1/agendamentos`).

## Divergências entre fontes

O `docs/ARQUITETURA.md` (2019) previa "App do paciente em React Native, consumindo uma API GraphQL". A conversa de 2021 escolheu REST sem citar o GraphQL. Adotei a conversa de 2021 (`contexto/slack/arquitetura.md`) como fonte da decisão, porque é contemporânea à implementação e está confirmada pelo código (`routes/api.php`, controllers em `App\Http\Controllers\Api\V1`). O documento de 2019 registra um plano, não uma decisão.

## Needs Input

- **Needs Input:** por que o plano de GraphQL de 2019 foi abandonado não aparece em nenhuma fonte. Falta saber se o GraphQL chegou a ser avaliado em 2021.

## Evidências

- Commits: `c1f87bc` (horários livres do profissional, 2021-03-09), `5d1b376` (agendamentos do paciente), `b267361` (cancelamento pelo app), `4f09b9c` (testes dos endpoints da v1), `09c6423` (reagendamento pelo app, 2024-01-16).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Resources/AgendamentoResource.php`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05, 2023-08-01); `docs/ARQUITETURA.md` (Próximos passos).

---


