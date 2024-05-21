### _UCU003 – *Efetuar Venda*_

| Identificador|UCU003 |
| --- | --- |
| **Nome**|Efetuar Venda |
| **Atores**|Operador |
| **Sumario**| Este caso de uso permite que os operadores realizem vendas de produtos aos clientes, registrando os itens vendidos, a forma de pagamento e finalizando a venda.|
| **Complexidade**|Alta |
| **Regras Negocio**|N/D |
| **Pré-Condições**| O operador deve estar autenticado no sistema; o cliente deve estar cadastrado no sistema; os produtos a serem vendidos devem estar cadastrados no sistema.|
| **Pós-Condição**|A venda é registrada no sistema e o cupom fiscal é impresso; o estoque dos produtos vendidos é atualizado. |
| **Pontos de Inclusão**|UC005|
| **Pontos de Extensão**|N/D |
***
**Fluxo Principal**
```
1. O operador acessa a interface de venda.
2. O operador seleciona o cliente para a venda.
3. O sistema exibe a lista de produtos disponíveis para venda.
4. O operador seleciona os produtos que deseja vender, informando a quantidade de cada produto.
5. O sistema verifica se os produtos selecionados estão em estoque e se a quantidade desejada está disponível.
6. Se os produtos estiverem em estoque e a quantidade desejada estiver disponível, o sistema calcula o valor total da venda, considerando o preço de cada produto e eventuais descontos.
7. O operador informa a forma de pagamento da venda: à vista, cartão de débito, cartão de crédito ou fiado.
8. Se a venda for realizada a prazo, o sistema verifica se o cliente possui saldo disponível para cobrir o valor da venda.
9. Se a forma de pagamento for válida e o cliente tiver saldo disponível (no caso de venda a prazo), o sistema registra a venda no banco de dados, 10. 10. incluindo os produtos vendidos, a quantidade de cada produto, o valor total da venda, a forma de pagamento e a data da venda.
11. O sistema imprime o cupom fiscal da venda.
12. O sistema atualiza o estoque dos produtos vendidos.
13. O sistema exibe uma mensagem de sucesso informando que a venda foi realizada com sucesso.
```
**Fluxo Alternativo**
```
6b. Estoque não disponivel
6b1. A quantidade inserida é maior do que a disponivel no estoque.
6b2. Sistema informa que está sem estque.
6b3. O operador volta para tela inicial.

```
**Fluxo de Exceção**
```
9c. Falha no pagamento
9c1. O pagamento falha.
9c2. O sistema exibe uma mensage de erro.
9c3. O operador cancela a venda.

```