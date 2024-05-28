## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção 1 | 
| 3|Fluxo Principal| Fluxo de Exceção 2 | 


## Tabela de Decisão ##
| Cenário|Produto | Descrição | Quantidade| Valor | Pos-Condição|
| --- | --- |---|---|---|---|
| 1|Valido | Valido | Valido | Valido| Pagina de produtos cadastrados|
| 2|Invalido | Valido | Valido | Error: "Produto ja cadastrado"| |
| 3|Valido| Valido | Valido | Error: tipo invalido"nome"| |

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

****Fluxo de Exceção****

| Tipo|Informação |
| --- | --- |
| **Numero**|002 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de produtos no sistema|
| **Caso de Teste**|Teste de cadastro de um produto já existente|
| **Pre-Condição**|Operador autenticado no sistema. |
| **Procedimento**|1.O operador entra na seção de cadastrar produtos; 2. O operador insere as informações de um produto ja cadastrado; 3. Valida as informações inseridas.|
| **Resultado Esperado**|O sistema deve informar que o produto já está cadastrado e cancelar o cadastro do novo produto.|

| Tipo|Informação |
| --- | --- |
| **Numero**|003 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de produtos no sistema|
| **Caso de Teste**|Teste de cadastro de um produto com informações invalidas|
| **Pre-Condição**|Informações do usuário para entrar no sistema. |
| **Procedimento**|O operador entra na seção de cadastrar produtos; 2. O operador insere as informações invalidas; 3. Valida as informações inseridas.|
| **Resultado Esperado**|O sistema deve informar que os dados são inválidos ou incompletos e exibir mensagens de erro ao lado de cada campo que contém informações incorretas ou ausentes.|