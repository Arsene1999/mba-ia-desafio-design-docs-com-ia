**Fonte da reunião:** se o arquivo `docs/prompts/first_interactions/transcricao-resumo.md` existir, leia-o na íntegra e use-o como fonte da reunião em todos os itens. Só leia o @TRANSCRICAO.md se o resumo não existir. Em seguida, explore a base de código atual deste OMS.

Não crie nem edite nenhum arquivo, com uma única exceção: o resumo da transcrição pedido no item 5. Nunca altere `src/`, `prisma/`, `tests/` nem os arquivos de configuração. Faça uma análise exploratória e me devolva um diagnóstico técnico cobrindo 4 pontos:

1. **Mapeamento do Código Atual:** Qual é a stack, arquitetura, estrutura de pastas, banco de dados e como o ciclo de vida de um Pedido (Order) funciona hoje (onde ele é criado e onde seu status muda).
2. **Padrões Existentes:** Como o sistema lida atualmente com eventos assíncronos, filas/mensageria, integrações externas (HTTP clients), autenticação, logs e tratamento de erros.
3. **Cruzamento Transcrição x Código:** Compare o que foi decidido na reunião com o código real. O que já temos pronto que pode ser reaproveitado e o que precisa ser construído do zero?
4. **Lacunas e Pontos Cegos (Gaps):** O que o time discutiu na call que ficou vago, ambíguo ou sem definição técnica suficiente para um desenvolvedor implementar (ex: formato exato do payload, política de retry, timeout, idempotência, segurança/HMAC)?
5. **Resumo técnico da transcrição** (só se o resumo ainda não existir; se existir, pule este item): leia o @TRANSCRICAO.md na íntegra e crie o arquivo `docs/prompts/first_interactions/transcricao-resumo.md`. Ele vai substituir a leitura da transcrição inteira nos próximos prompts (ADRs, RFC, FDD, PRD e Tracker), então precisa ser fiel e rastreável.

### Regras do resumo (item 5)

**Remova** o que não tem conteúdo técnico ou de produto: cumprimentos, conversa sobre atrasos e agenda, piadas, confirmações vazias ("beleza", "fechado", "anotado") e repetições. Uma confirmação só fica se for ela que fecha uma decisão.

**Mantenha**, sem perder nada:
- decisões fechadas e quem as fechou;
- requisitos funcionais e não funcionais;
- números e valores exatamente como foram ditos (intervalos, tentativas, timeouts, tamanhos, prazos, nomes de headers, tabelas e endpoints), sem arredondar nem converter;
- restrições de negócio, segurança e prazo;
- ideias **descartadas** ou **adiadas**, com o motivo;
- perguntas que ficaram sem resposta;
- menções ao código existente.

**Rastreabilidade:** toda linha do resumo começa com o timestamp e o falante originais, no formato `[hh:mm] Nome`. Se uma linha juntar várias falas, use o intervalo `[hh:mm–hh:mm] Nome1, Nome2`. Não invente, não interprete e não complete o que ficou vago. Quando a fala for ambígua, preserve a ambiguidade.

**Estrutura do arquivo:**

```markdown
# Resumo técnico da transcrição

> Fonte: `TRANSCRICAO.md` (data, duração, participantes e papéis).
> Gerado pelo prompt `docs/prompts/first_interactions/explorer.md`. A transcrição original continua sendo a fonte da verdade.

## 1. Transcrição filtrada
<Falas técnicas condensadas, em ordem cronológica, agrupadas por tema (### Contexto e motivação, ### Outbox, ### Worker, ### Retry e DLQ, ### Segurança/HMAC, ### Payload e headers, ### API de cadastro, ### Escopo e prazo, ou os temas que a reunião de fato tiver).>

## 2. Índice
### Decisões fechadas
### Requisitos funcionais
### Requisitos não funcionais e restrições
### Descartado ou adiado (com motivo)
### Perguntas sem resposta
<Uma linha por item, cada uma com o timestamp que a sustenta.>

## 3. O que foi removido
<Os intervalos de timestamp descartados, cada um com o motivo em poucas palavras, para que a filtragem possa ser auditada.>
```

Ao terminar, confira o resumo contra a transcrição: nenhum número, decisão ou item descartado pode ter ficado de fora. Me diga quantas falas a transcrição tem e quantas restaram no resumo.
