# ADR-010: Autenticação da API com tokens opacos do Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Rafael Lima, Beatriz Nogueira, Juliana Prado
- **Relações:**
  - depends on [ADR-009](ADR-009-api-rest-versionada-na-url.md)

## Contexto e problema

A API `/api/v1` ([ADR-009](ADR-009-api-rest-versionada-na-url.md)) precisava autenticar pacientes no app. Um requisito apareceu na conversa: se o paciente perde o celular ou a clínica bloqueia o paciente, o acesso precisa ser derrubado.

## Opções consideradas

1. **JWT com tymon/jwt-auth**, proposta da Beatriz (usava no emprego anterior).
2. **Laravel Sanctum**, com token opaco guardado no banco.

## Decisão

Opção 2: "REST, /api/v1, Sanctum com um token por dispositivo" (Rafael).

- Opção 1 descartada: "jwt stateless é chato de revogar" (Juliana). As saídas (blacklist no cache ou token curto com refresh) seriam "reinventar sessão em cima de jwt" (Rafael). Com o Sanctum, "revogar é apagar a linha". Beatriz concordou: "é oficial do laravel, menos uma dependência de terceiro".

## Consequências

### Positivas

- Revogação simples: apagar o registro em `personal_access_tokens`.
- Um token por dispositivo (`createToken($dados['dispositivo'] ?? 'app')` em `AuthController`).
- Sem dependência de terceiros além do framework.

### Negativas

- Cada requisição autenticada consulta o banco para validar o token.
- Com o schema por clínica ([ADR-003](ADR-003-isolamento-por-schema-por-clinica.md)), a tabela de tokens ficou no schema da clínica e o app precisou mandar o slug no login e no header `X-Clinica` (#arquitetura, 2021-02-18). Depois da unificação ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)), a clínica passou a ser identificada pelo dono do token (`9356b12`).
- No HEAD, `config/sanctum.php` tem `'expiration' => null`: os tokens não expiram sozinhos. O risco está no HLD.

## Evidências

- Commits: `4381c6b` (instala sanctum, 2021-03-02), `e75f608` (login do paciente por token, 2021-03-04), `9356b12` (tenant identificado pelo dono do token, 2022-07-12).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `app/Models/Paciente.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).

---


