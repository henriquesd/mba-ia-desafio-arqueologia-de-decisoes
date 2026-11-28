# ADR-001: Monólito em PHP/Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Relações:**
  - relates to [ADR-009](ADR-009-api-rest-versionada-na-url.md) (a API do app nasceu dentro deste mesmo monólito)

## Contexto e problema

Em abril de 2019 a Horalis precisava entregar um MVP de agendamento para três clínicas parceiras em **três meses**, com prazo "inegociável" porque a mensalidade das parceiras começava a contar em julho. O time era de duas pessoas (Rafael e Juliana). As telas do MVP eram formulários e listagens: agenda, cadastro de pacientes, marcação e lembretes.

Qual stack e qual forma de construir o sistema permitem entregar nesse prazo com esse time?

## Direcionadores da decisão

- Prazo de três meses, sem espaço para curva de aprendizado.
- Time que domina PHP e Laravel.
- Não manter dois projetos (API + front) ao mesmo tempo.
- Interface simples, sem necessidade de front-end muito dinâmico.

## Opções consideradas

1. **Monólito PHP/Laravel com views Blade renderizadas no servidor.**
2. **Back-end em Node com uma SPA em React.**

## Decisão

Opção 1. Um único projeto Laravel, com as telas em Blade e sem front-end separado nem build de JavaScript. No primeiro dia o scaffold de front-end do skeleton (Vue, Sass, webpack.mix) foi apagado ("vamos de blade puro").

A opção 2 foi descartada porque ninguém do time tinha experiência real com Node + React e o prazo não comportava a curva de aprendizado. Rafael registrou que "pode fazer sentido rever no futuro se houver app ou front mais rico".

## Consequências

### Positivas

- MVP entregue no prazo: "MVP no ar pras três parceiras" em 2019-07-01 (#arquitetura).
- Um só repositório, um só deploy, um só processo de revisão.
- A decisão continua vigente no HEAD: painel em Blade (`resources/views`) e CSS simples em `public/css/painel.css`, sem `package.json`.
- Quando o app do paciente chegou (2021), a API foi colocada no mesmo monólito, em `routes/api.php` ([ADR-009](ADR-009-api-rest-versionada-na-url.md)), sem criar outro serviço.

### Negativas

- Toda a carga (painel, API, comandos e jobs) cresce no mesmo código e na mesma imagem de contêiner.
- O plano registrado em 2019 em `docs/ARQUITETURA.md` ("separar a agenda num microsserviço em 2020") nunca aconteceu; o documento ficou desatualizado em relação ao que foi feito.

## Divergências entre fontes

Nenhuma sobre o motivo. A ata do kickoff e o `docs/ARQUITETURA.md` concordam (monólito Laravel com Blade, sem front separado).

## Needs Input

- **Needs Input:** as fontes não dizem por que o microsserviço de agenda previsto em `docs/ARQUITETURA.md` para 2020 foi abandonado. Falta saber se houve uma decisão explícita de não separar ou se o plano apenas caiu em desuso.

## Evidências

- Commits: `c5c258b` (projeto inicial, Laravel 5.8, 2019-04-01), `92b00f0` (remove frontend do skeleton, "vamos de blade puro", 2019-04-01), `40d1dc9` (upgrade para Laravel 10 e PHP 8.2, mesma stack em 2023).
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`, `public/css/painel.css`, `docs/ARQUITETURA.md`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, decisão, motivos e alternativa descartada); `contexto/slack/arquitetura.md` (2019-07-01, MVP no ar); `docs/ARQUITETURA.md` (Visão geral).

---


