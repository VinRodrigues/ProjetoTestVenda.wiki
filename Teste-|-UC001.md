## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção | 


## Tabela de Decisão ##
|      Id Cenario          | 1                     | 2                               |
| ---            | ---                   | ---                             |
| Nome           | Valido                | Invalido                        |
| CPF            | Valido                | Valido                          |
| Data           | Valido                | Valido                          |
| Pos-Condição   | Pagina dos Clientes   | Error: tipo invalido"nome"      |


## Teste dos Fluxos ## 
****Fluxo Principal****

| Tipo|Informação |
| --- | --- |
| **Numero**|001 |
| **Criticalidade**|Media |
| **Objetos de Teste**| Operações referentes ao cadastramento de clientes no sistema|
| **Caso de Teste**|Teste de cadastro de um cliente|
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
| **Pre-Condição**|Operador autenticado no sistema. |
| **Procedimento**|1.O operador entra na seção de cadastrar cliente; 2. O operador insere as informações do invalidas do cliente; 3. Operador salva as informações inseridas.|
| **Resultado Esperado**|O sistema deve solicitar uma entrada de um nome válido e interromper a função.|

## Teste dos Fluxos das Telas ## 
****Fluxo Principal****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/63e9d819-2a6c-469a-84b5-54d4eac9f9de)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/353280f7-42be-49a4-94be-6037a93be41b)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/9e3219d2-96f0-4afe-a216-d3b359327a8a)

****Fluxo de Exceção****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/63e9d819-2a6c-469a-84b5-54d4eac9f9de)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/a091fb5b-6395-4635-8f84-30d32abcf638)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/a9f1718c-7fc7-43d1-9e55-7dd4b1fc2088)

