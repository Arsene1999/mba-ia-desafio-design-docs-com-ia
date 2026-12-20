# ADR-006: Autenticação HMAC-SHA256 com secret por endpoint e rotação com 24h de carência

- **Status:** Aceito
- **Data:** não consta na reunião (reunião de quinta-feira, 09:00)
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (Produto)
- **Relacionados:** [ADR-007](./ADR-007-contrato-do-evento-payload-e-headers.md), [ADR-008](./ADR-008-reuso-dos-padroes-do-projeto.md)

## Contexto

Os eventos expõem dados de pedidos a um endpoint fora da infraestrutura da plataforma. O cliente precisa conseguir validar a origem e a integridade do payload ([09:19] Sofia). Já houve cliente que vazou secret em log de aplicação ([09:22] Diego).

Hoje o projeto não tem nenhum código de assinatura nem de geração de segredos. O logger Pino mascara `password`, `token` e similares (`src/shared/logger/index.ts:4-11`), mas não cobre campos de secret.

## Decisão

1. O **corpo do request** é assinado com **HMAC-SHA256**, e a assinatura vai no header **`X-Signature`** ([09:20] Sofia). Sofia: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h." ([09:22] Sofia).
2. Cada endpoint de webhook tem uma **secret única**, não uma secret global da plataforma ([09:21] Sofia).
3. A secret é **gerada pela plataforma e devolvida na criação** do webhook ([09:31] Marcos).
4. A tabela de configuração de webhook guarda url, secret, `customer_id` e estado ativo ([09:21] Bruno, [09:21] Sofia).
5. A secret é **rotacionável pela API**. Após a rotação, a antiga continua válida por **24 horas** em paralelo e depois deixa de valer ([09:21] Sofia).
6. A URL do webhook tem que ser `https`. URL `http` é recusada com erro de validação no schema Zod ([09:23] Sofia). Isso é validação, não decisão arquitetural própria (palavras da Sofia).
7. O código de HMAC e de geração de secret passa por revisão de segurança da Sofia, com pelo menos dois dias úteis, antes do deploy ([09:46] Sofia).

## Alternativas Consideradas

### Secret global da plataforma
- **Descartada**: "se vaza uma, vaza tudo" ([09:21] Sofia).

## Consequências

### Positivas
- O cliente valida origem e integridade com um algoritmo padrão de mercado ([09:20] Sofia).
- O vazamento de uma secret afeta só um endpoint.
- A rotação com carência permite trocar a secret sem janela de falha na validação.

### Negativas
- A secret precisa ser guardada de forma recuperável (para assinar), então não dá para guardar só um hash.
- Durante a carência de 24h, a plataforma precisa lidar com duas secrets válidas.
- Adiciona uma dependência no cronograma: a revisão de segurança antes do deploy.

### Trade-off
Aceitamos o custo de gerenciar uma secret por endpoint, com rotação e carência, em troca de isolar o impacto de um vazamento e dar ao cliente uma forma padrão de verificar os eventos.

## Questões em aberto

- **Timestamp fora da assinatura:** pelo que foi dito, assina-se só o corpo, e o `X-Timestamp` vai à parte ([09:44] Diego, [ADR-007](./ADR-007-contrato-do-evento-payload-e-headers.md)). Assim, um atacante pode reenviar o request com outro timestamp. A proteção contra replay que Diego citou não se sustenta sem incluir o timestamp no que é assinado.
- **Formato da assinatura:** hex ou base64? Com ou sem prefixo `sha256=`? Qual a janela de tolerância do timestamp?
- **Rotação em webhook de saída:** "a antiga fica válida por 24h" só tem efeito se a plataforma **enviar as duas assinaturas** nesse período. Como isso vai no header não foi definido.
- **Armazenamento:** a secret será cifrada em repouso? Com qual chave e em qual variável de ambiente?
- **Exibição e permissão:** a secret aparece só uma vez, na criação? Quem pode rotacionar?
- **Logs:** falta acrescentar campos de secret aos `redactPaths` (`src/shared/logger/index.ts:4`). Ver [ADR-008](./ADR-008-reuso-dos-padroes-do-projeto.md).
- **SSRF:** exigir `https` não impede URLs para localhost, IPs privados ou `169.254.169.254`, nem DNS rebinding. Também falta a política de redirects.
- **Isolamento por cliente:** nenhum `User` está ligado a um `Customer` (`prisma/schema.prisma:25-38`), e o CRUD está aberto a qualquer usuário autenticado ([09:37] Sofia). Um usuário pode ler ou rotacionar a secret do webhook de outro cliente.

**Encaminhamento no FDD:** o [FDD](../FDD.md) propõe respostas, marcadas "(proposto)" e pendentes de validação, para: formato da assinatura e envio das duas assinaturas na rotação (FDD-CONTRATO-10), armazenamento cifrado (seções 5 e 9), exibição da secret (FDD-CONTRATO-01 e 06), logs (FDD-INT-11) e SSRF (`WEBHOOK_INVALID_URL`, FDD-RISK-07). Seguem abertas: timestamp fora da assinatura (RFC-QA-05) e isolamento por cliente (RFC-QA-08).

## Referências

- Reunião: [09:19] Sofia; [09:20] Sofia; [09:21] Sofia, [09:21] Bruno; [09:22] Diego, [09:22] Sofia; [09:23] Sofia; [09:31] Marcos; [09:37] Sofia; [09:44] Diego; [09:46] Sofia; [09:48] Larissa.
- Código: `src/shared/logger/index.ts:4-11`; `prisma/schema.prisma:25-38`.
