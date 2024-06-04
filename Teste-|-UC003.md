## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção | 


## Tabela de Decisão ##
|      Id Cenario              | 1                          | 2                             |
| ---                | ---                        | ---                           |
| Produto            | Valido                     | Valido                        |
| Cliente            | Valido                     | Valido                        |
| Estoque Disponivel | Valido                     | Invalido                      |
| Valor              | Valido                     | Valido                        |
| Quantidade Correta | Valido                     | Invalido                      |
| Pos-Condição       | Pagina de Produtos Vendidos| Erro "quantidade">"estoque"   |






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

## Teste das Telas ## 

****Fluxo Principal****


![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/34b7d27c-c7b5-44ce-ace6-a3ad6cdff789)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/e7b10345-7867-43cf-83a0-4f11a6086dd5)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/df6cdf67-c8fa-4816-abc3-b26137bf0e5f)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/189ac5b2-a64f-4d9c-927b-34e0994bb842)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/f63dd42f-d181-4926-a273-678269921411)

*Não Possui Notificação de venda efetuada.


****Fluxo de Exceção****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/34b7d27c-c7b5-44ce-ace6-a3ad6cdff789)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/e7b10345-7867-43cf-83a0-4f11a6086dd5)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/df6cdf67-c8fa-4816-abc3-b26137bf0e5f)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/4ca52b85-ff6e-4d91-857e-e114871a68f6)

*não possui Notificação de sem estoque.
