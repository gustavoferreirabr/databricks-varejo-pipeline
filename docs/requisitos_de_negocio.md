# Requisitos de negócio: painel comercial do marketplace

## Contexto

O marketplace precisa acompanhar seus resultados todo mês, e hoje as informações estão espalhadas em tabelas operacionais de pedidos, itens, pagamentos, clientes, produtos e vendedores. A área comercial não consulta essas tabelas diretamente e precisa de números confiáveis, calculados sempre da mesma forma.

*Demanda simulada, criada para o projeto de portfólio.*

## Quem solicita e como vai usar

| Quem | Como vai usar |
|---|---|
| Gerência comercial (solicitante) | Reunião mensal de resultados: vendas, categorias, vendedores e clientes |
| Marketing | Entender o comportamento de compra, a recompra e as formas de pagamento |
| Operação e logística | Acompanhar o prazo e o tempo de entrega |

## Perguntas de negócio

### Vendas

1. Quanto vendemos por mês (receita, número de pedidos e ticket médio), e como isso evolui?
2. Quais categorias de produto geram mais receita?
3. Quais vendedores e produtos concentram as vendas? (top 10 e curva ABC)
4. Quais estados mais compram?

### Clientes e marketing

5. Quantos clientes temos e quantos compraram mais de uma vez?
6. Como o cliente paga (cartão, boleto, voucher) e em quantas parcelas?
7. Quantos clientes novos entram por mês?

### Operação

8. Que percentual dos pedidos chega no prazo? Qual o tempo médio de entrega por estado?
9. Qual a nota média das avaliações, e ela cai quando o pedido atrasa?

## Regras de negócio

- **Só vendas concluídas entram nos indicadores.** Considera-se concluída a venda cujo pedido foi entregue ao cliente. Pedidos cancelados, em andamento ou indisponíveis ficam fora de todos os números.
- **Receita:** soma dos preços dos produtos vendidos. O frete é informado separadamente e não entra na receita.
- **Ticket médio:** receita dividida pelo número de pedidos concluídos.
- **Cliente:** uma pessoa, mesmo que tenha feito várias compras. **Cliente recorrente** é quem tem mais de uma compra concluída. **Cliente novo** em um mês é quem fez sua primeira compra concluída naquele mês.
- **Mês de referência:** o mês em que a compra foi feita.
- **Entrega no prazo:** pedido entregue até a data prometida ao cliente.
- **Tempo de entrega:** dias entre a compra e o recebimento pelo cliente.
- **Categoria do produto:** exibida pelo nome traduzido.
- **Forma de pagamento:** tipo de pagamento e número de parcelas escolhidos pelo cliente.
