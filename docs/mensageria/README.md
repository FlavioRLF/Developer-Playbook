# Mensageria

## Conceitos essenciais

- **at-most-once:** pode perder mensagens, mas não repete a entrega;
- **at-least-once:** evita perda ao custo de possíveis duplicatas;
- **effectively-once:** efeitos duplicados são impedidos por idempotência e
  controle transacional;
- **ordenação:** normalmente é garantida somente dentro de uma partição ou
  chave;
- **backpressure:** consumidores precisam limitar trabalho conforme a
  capacidade disponível.

## Consumidor idempotente

Uma estratégia comum:

1. atribuir um identificador estável ao evento;
2. iniciar uma transação;
3. registrar o identificador processado com restrição de unicidade;
4. aplicar a mudança de domínio;
5. confirmar a transação;
6. reconhecer a mensagem conforme a semântica do broker.

### Exemplo: falha entre o commit e o ack

Há 10 unidades disponíveis de um produto. O evento `reserva-42` pede a reserva
de 2 unidades e mantém o mesmo identificador em todas as entregas.

1. **Primeira entrega:** na mesma transação do banco, o consumidor insere
   `reserva-42` no registro de eventos processados (com chave única por
   consumidor e evento) e reduz o estoque disponível de 10 para 8. O commit
   torna as duas mudanças permanentes.
2. **Falha antes do ack:** o consumidor para depois do commit, mas antes de
   confirmar o recebimento ao broker. O estoque já está em 8; para o broker,
   a entrega continua sem confirmação.
3. **Reentrega:** o broker entrega `reserva-42` novamente. Ao tentar registrar
   a chave, o consumidor identifica a duplicata. Não reduz o estoque de novo e
   envia o ack.

**Estado esperado:** duas entregas, um único registro de `reserva-42` para esse
consumidor e 8 unidades disponíveis. Se a falha ocorresse *antes* do commit,
nem a chave nem a baixa de estoque persistiriam; a reentrega poderia aplicar a
reserva.

Este exemplo descreve um padrão transacional, não a implementação do
`idempotency-lab`. A garantia vale para a mudança de estoque na mesma transação
que o registro do evento. Ela não cobre chamadas a serviços externos nem implica
entrega *exactly-once* de ponta a ponta.

## Retentativas

Use atraso exponencial com jitter e limite de tentativas. Separe:

- falhas transitórias, que podem ser tentadas novamente;
- falhas permanentes, que exigem correção ou descarte controlado;
- mensagens envenenadas, que devem ir para uma DLQ com contexto suficiente para
  análise, sem expor dados sensíveis.

## Checklist de diagnóstico

- lag por consumidor ou partição;
- taxa de publicação, consumo, erro e retentativa;
- idade da mensagem mais antiga;
- rebalanceamentos;
- tempo de processamento e timeouts;
- capacidade da DLQ;
- compatibilidade de schema;
- correlação entre mensagem e trace.
