## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção 1 | 
| 3|Fluxo Principal| Fluxo de Exceção 2 | 


## Tabela de Decisão ##
|       Id Cenario         | 1                            | 2                              | 3                           |
| ---            | ---                          | ---                            | ---                         |
| Descrição      | Valido                       | Invalido                       | Invalido                    |
| Quantidade     | Valido                       | Valido                         | Invalido                    |
| Valor          | Valido                       | Valido                         | Invalido                    |
| Pos-Condição   | Pagina de produtos cadastrados| Error: "Produto ja cadastrado" | Error: Informações Invalidas|

## Teste dos Fluxos ## 
****Fluxo Principal****

| Tipo|Informação |
| --- | --- |
| **Numero**|001 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de produtos no sistema|
| **Caso de Teste**|Teste de cadastro de um produto|
| **Pre-Condição**|Operador autenticado no sistema. |
| **Procedimento**|1.O operador entra na seção de cadastrar produtos; 2. O operador insere as informações do corretas do produto; 3. Valida as informações inseridas.|
| **Resultado Esperado**|O sistema deve ter registrado o novo produto com as informações corretas e gerado um código único.|

****Fluxo de Exceção 1****

| Tipo|Informação |
| --- | --- |
| **Numero**|002 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de produtos no sistema|
| **Caso de Teste**|Teste de cadastro de um produto já existente|
| **Pre-Condição**|Operador autenticado no sistema. |
| **Procedimento**|1.O operador entra na seção de cadastrar produtos; 2. O operador insere as informações de um produto ja cadastrado; 3. Valida as informações inseridas.|
| **Resultado Esperado**|O sistema deve informar que o produto já está cadastrado e cancelar o cadastro do novo produto.|

****Fluxo de Exceção 2****

| Tipo|Informação |
| --- | --- |
| **Numero**|003 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de produtos no sistema|
| **Caso de Teste**|Teste de cadastro de um produto com informações invalidas|
| **Pre-Condição**|Informações do usuário para entrar no sistema. |
| **Procedimento**|O operador entra na seção de cadastrar produtos; 2. O operador insere as informações invalidas; 3. Valida as informações inseridas.|
| **Resultado Esperado**|O sistema deve informar que os dados são inválidos ou incompletos e exibir mensagens de erro ao lado de cada campo que contém informações incorretas ou ausentes.|

## Teste das Telas ## 

****Fluxo Principal****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/79d039a9-6a11-4579-9262-e4f5e1eb74df)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/ecec7f09-6fe9-4d49-9656-6e95a61b6cf5)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/a8da7085-cf78-4507-b6d4-b5739a888292)


****Fluxo de Exceção 1****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/e1d8814b-c490-435d-8309-9c5889f94109)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/a8d4fe7e-fcc1-4d6a-bc9d-26063878dea2)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/df8ccc46-7fe5-49c8-9d72-aabf277dd5c5)


****Fluxo de Exceção 2****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/db647b96-129c-4fc8-a654-85c3d5756085)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/fa6712da-6506-4d80-bb71-81c5a30a68b6)

