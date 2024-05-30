### _UC003 – *Efetuar Venda*_

| Identificador|UCU003 |
| --- | --- |
| **Nome**|Efetuar Venda |
| **Atores**|Operador |
| **Sumario**| Este caso de uso permite que os operadores realizem vendas de produtos aos clientes, registrando os itens vendidos e finalizando a venda.|
| **Complexidade**|Alta |
| **Regras Negocio**|N/D |
| **Pré-Condições**| O operador deve estar autenticado no sistema; o cliente deve estar cadastrado no sistema; os produtos a serem vendidos devem estar cadastrados no sistema.|
| **Pós-Condição**|A venda é registrada no sistema e o estoque dos produtos vendidos é atualizado. |
| **Pontos de Inclusão**|UC005|
| **Pontos de Extensão**|N/D |
***
**Fluxo Principal**
```
1. O operador acessa a interface de venda.
2. O operador seleciona o cliente.
3. O sistema exibe a lista de produtos disponíveis.
4. O operador seleciona os produtos e suas quantidades.
5. O sistema verifica o estoque dos produtos selecionados.
6. O sistema calcula o valor total da venda.
7. O sitema calcula o troco.
8. O sistema registra a venda.
8. O sistema atualiza o estoque.
9. O sistema exibe uma mensagem de sucesso

```
**Fluxo Alternativo**
```
-
```
**Fluxo de Exceção**
```
5b. Estoque não disponivel
5b1. A quantidade inserida é maior do que a disponivel no estoque.
5b2. Sistema informa que está sem estque.
5b3. O operador cancela a venda.

```