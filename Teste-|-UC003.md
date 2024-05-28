## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção | 


## Tabela de Decisão ##
| Cenário|Produto |Cliente| Estoque Disponivel | Valor | Quantidade Correta|Pos-Condição|
| --- | --- |---|---|---|---|---|
| 1|Valido | Valido|Valido | Valido | Valido|Pagina de Produtos Vendidos|
| 2|Valido |Valido| Invalido | Valido | Invalido|Erro "quantidade">"estoque"|

## Teste dos Fluxos ## 
****Fluxo Principal****

| Tipo|Informação |
| --- | --- |
| **Numero**|001 |
| **Criticalidade**|Alta |
| **Objetos de Teste**| Operações referentes ao Venda para clientes no sistema|
| **Caso de Teste**|Teste de Venda de um produto para um cliente selecionado|
| **Pre-Condição**|Operador autenticado, cliente cadastrado, produtos cadastrados e com estoque disponível. |
| **Procedimento**| 1. Acessar interface de venda; 2. selecionar cliente; 3. selecionar produtos e quantidades; 4. verificar estoque; 5. calcular valor total; 6. registrar venda; 7. atualizar estoque; 8. exibir mensagem de sucesso.|
| **Resultado Esperado**|A venda é registrada no sistema e o estoque dos produtos vendidos é atualizado.|

****Fluxo de Exceção****

| Tipo|Informação |
| --- | --- |
| **Numero**|002 |
| **Criticalidade**|Alta |
| **Objetos de Teste**| Operações referentes ao Venda para clientes no sistema|
| **Caso de Teste**|Teste de Venda de um produto sem estoque para um cliente selecionado|
| **Pre-Condição**|Operador autenticado, cliente cadastrado, produtos cadastrados e com estoque insuficiente. |
| **Procedimento**| 1. Acessar interface de venda; 2. selecionar cliente; 3. selecionar produtos e quantidades com estoque insuficiente; 4.verificar estoque.|
| **Resultado Esperado**|O sistema informa que a quantidade inserida é maior do que a disponível no estoque, o operador cancela a venda.|