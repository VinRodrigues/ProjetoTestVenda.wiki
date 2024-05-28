## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção 1 | 
| 3|Fluxo Principal| Fluxo de Exceção 2 | 


## Tabela de Decisão ##
| Cenário|Produto | Descrição | Quantidade| Valor | Pos-Condição|
| --- | --- |---|---|---|---|
| 1|Valido | Valido | Valido | Valido||
| 2|Invalido | Valido | Valido | Error: tipo invalido"nome"| |
| 3|Invalido | Valido | Valido | Error: tipo invalido"nome"| |

## Teste dos Fluxos ## 
****Fluxo Principal****

| Tipo|Informação |
| --- | --- |
| **Numero**|001 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de produtos no sistema|
| **Caso de Teste**|Teste de cadastro de um produto|
| **Pre-Condição**|Operador autenticado no sistema. |
| **Procedimento**|1.O operador entra na seção de cadastrar cliente; 2. O operador insere as informações do corretas do cliente; 3. Operador salva as informações inseridas.|
| **Resultado Esperado**|O sistema deve ter registrado o cliente com as informações corretas.|

****Fluxo de Exceção****

| Tipo|Informação |
| --- | --- |
| **Numero**|002 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de clientes no sistema|
| **Caso de Teste**|Teste de cadastro de um cliente com nome já existente|
| **Pre-Condição**|Informações do usuário para entrar no sistema. |
| **Procedimento**|1.O operador entra na seção de cadastrar cliente; 2. O operador insere as informações do invalidas do cliente; 3. Operador salva as informações inseridas.|
| **Resultado Esperado**|O sistema deve solicitar uma entrada de um nome válido e interromper a função.|

| Tipo|Informação |
| --- | --- |
| **Numero**|003 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de clientes no sistema|
| **Caso de Teste**|Teste de cadastro de um cliente com nome já existente|
| **Pre-Condição**|Informações do usuário para entrar no sistema. |
| **Procedimento**|1.O operador entra na seção de cadastrar cliente; 2. O operador insere as informações do invalidas do cliente; 3. Operador salva as informações inseridas.|
| **Resultado Esperado**|O sistema deve solicitar uma entrada de um nome válido e interromper a função.|