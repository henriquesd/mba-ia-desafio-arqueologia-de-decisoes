# ADR-014: Criptografia em nível de campo para CPF e notas clínicas, com hash do CPF para busca

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, com orientação de Paula Mendes (DPO, consultoria externa)
- **Relações:**
  - relates to [ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md) (é a condição para a unificação começar)

## Contexto e problema

Depois do incidente de 2022-04-12, o time passou a avaliar guardar os dados de todas as clínicas juntos ([ADR-015](ADR-015-schema-unico-com-tenant-id-e-escopo-global.md)). A Horalis consultou a DPO. Em 2022-05-03 ela respondeu por escrito: unificar não é proibido pela LGPD, mas "muda o nível de proteção que hoje vem 'de graça' pela separação".

Como proteger os dados sensíveis se a separação física por schema deixar de existir, sem quebrar a busca de pacientes por CPF que a recepção usa "o tempo todo"?

## Opções consideradas

1. **Confiar só na criptografia em repouso do RDS** (já ativa).
2. **Criptografia em nível de campo** para `cpf` e `notas_clinicas`, feita pela aplicação, com um hash com chave do CPF para a busca.

## Decisão

Opção 2, aceita pelo Rafael em 2022-05-04: "Vamos fazer a criptografia de CPF e notas clínicas antes de qualquer unificação, com o hash para a busca por CPF do jeito que você descreveu".

- `cpf` (em `Paciente`) e `notas_clinicas` (em `Agendamento`) com o cast `encrypted` do Laravel.
- Coluna `cpf_hash` com HMAC-SHA256 e chave própria (`CPF_HASH_KEY`), separada do banco, para a busca por CPF.
- Os dados existentes foram convertidos por um comando (`CriptografarDadosPacientes`).

A opção 1 foi descartada pela DPO: a criptografia de disco "protege contra outro tipo de risco (alguém levar o disco ou um backup)", mas não contra acesso pela aplicação nem contra "uma consulta mal escrita que traga registros de outra clínica".

A data é a da aceitação por e-mail (2022-05-04). A recomendação da DPO é de 2022-05-03, no mesmo arquivo de rastro.

## Consequências

### Positivas

- Quem olha a tabela direto vê só texto cifrado; só a aplicação, com a chave, lê o CPF e as notas.
- A busca por CPF continua funcionando pelo `cpf_hash` (`98ff77d`).
- Tornou a unificação aceitável para a DPO, como condição prévia.

### Negativas

- Não dá para buscar, ordenar nem filtrar por `cpf` ou `notas_clinicas` no SQL; só por igualdade no hash.
- Duas chaves para guardar e rotacionar (`APP_KEY` e `CPF_HASH_KEY`); perder a `APP_KEY` torna os campos ilegíveis.
- Mais uma etapa operacional: converter os dados existentes em todos os schemas antes da unificação (ata de 2022-05-20).

## Divergências entre fontes

Pequena divergência de datas, não de motivo. A ata de 2022-05-20 diz que "os casts e o `cpf_hash` já estão em produção desde 17/05"; os commits dos casts e do hash são de 2022-05-10 e 2022-05-12, e o de 2022-05-17 é o do comando de conversão. Adotei os commits para datar o código e a ata para datar a produção: são eventos diferentes (merge e deploy), e nenhuma das duas fontes contradiz o motivo.

## Evidências

- Commits: `1be1d22` (criptografia de cpf e notas clínicas, 2022-05-10), `98ff77d` (busca de paciente por cpf com hash, 2022-05-12), `1896d92` (comando para criptografar dados existentes, 2022-05-17), `0b019de` (testes de criptografia e busca por cpf).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md` (recomendação de 2022-05-03 e aceitação de 2022-05-04); `contexto/atas/2022-05-20-reuniao-tenancy.md` (Condição para a migração).

---


