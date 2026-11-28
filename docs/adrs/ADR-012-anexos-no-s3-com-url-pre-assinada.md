# ADR-012: Anexos no S3 com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima, Thiago Fonseca, Juliana Prado
- **Relações:**
  - depends on [ADR-011](ADR-011-migracao-da-infraestrutura-para-aws.md)
  - relates to [ADR-013](ADR-013-sessoes-no-redis.md) (mesmo incidente, mesma conversa)

## Contexto e problema

Desde 2019 os anexos (exames e documentos) ficavam no disco local do servidor, em storage/app/anexos, e o download passava pelo Laravel (`docs/ARQUITETURA.md`). Em 2021-08-09 o Thiago subiu uma segunda instância da aplicação atrás do balanceador. No dia seguinte a Clínica Movimento disse que "o anexo sumiu": o upload caía numa instância e o download na outra, e dava 404 "uma vez sim uma vez não". A segunda instância foi retirada até resolver.

## Opções consideradas

1. **Manter o disco local** e voltar a rodar uma instância só (paliativo aplicado no dia).
2. **Armazenamento de objetos no S3**, com download por URL pré-assinada.

## Decisão

Opção 2. Rafael: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público". O bucket tem bloqueio de acesso público e criptografia, e a aplicação usa uma role só com put/get nele (Thiago). Os cerca de 41 mil arquivos existentes foram copiados com o comando `anexos:migrar-para-s3` e apagados do disco local depois de conferidas as contagens.

**Needs Input:** as fontes não registram outra alternativa avaliada para compartilhar arquivos entre instâncias (por exemplo, disco de rede). Falta saber se houve.

## Consequências

### Positivas

- A aplicação pode rodar em várias instâncias: "testei upload e download alternando instância, tudo ok" (Marcos, 2021-08-18).
- O arquivo nunca fica público. No HEAD a URL vale 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`) e o caminho separa por clínica e agendamento (`tenants/{tenant_id}/agendamentos/{id}/...`).

### Negativas

- Dependência de um serviço externo para ler e gravar anexos.
- Em desenvolvimento é preciso um S3 local no compose (hoje adobe/s3mock, com o bucket `horalis-anexos` criado na subida) e um endpoint público separado para gerar URLs que o navegador alcance (`AWS_PUBLIC_ENDPOINT`).
- O Content-Type dos arquivos precisou de correção (`6ac7756`).

## Evidências

- Commits: `72295a3` (disco s3 e serviço s3 local no compose, 2021-08-10), `1eec607` (anexos no s3 com url temporária, 2021-08-11), `220dd2e` (comando para migrar anexos locais para o s3), `6ac7756` (content-type dos anexos), `23ac85a` (bucket criado na subida do s3 local).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (no histórico da `main`), `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19); `docs/ARQUITETURA.md` (Anexos, estado anterior).

---


