## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção 1 | 
| 3|Fluxo Principal| Fluxo de Exceção 2 | 


## Tabela de Decisão ##
| Cenário| Descrição | Quantidade| Valor | Pos-Condição|
| --- | --- |---|---|---|
| 1|Valido | Valido | Valido| Pagina de produtos cadastrados|
| 2|Invalido | Valido |Valido|Error: "Produto ja cadastrado" |
| 3|Invalido | Invalido | Invalido| Error: Informações Invalidas|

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



****Fluxo de Exceção 1****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/e1d8814b-c490-435d-8309-9c5889f94109)


****Fluxo de Exceção 2****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/db647b96-129c-4fc8-a654-85c3d5756085)
