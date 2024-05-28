## Tabela de Cenário ##
| Cenério|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo Alternativo | 


## Tabela de Decisão ##
| Cenério|Nome | CPF | Data | Pos-Condição|
| --- | --- |---|---|---|
| 1|Valido | Valido | Valido | Pos-Condição|
| 2|Invalido | Valido | Valido | Error: tipo invalido"nome"|

## Teste dos Fluxos ## 
****Fluxo Principal****

| Tipo|Informação |
| --- | --- |
| **Numero**|001 |
| **Criticalidade**|Media |
| **Obejtos de Teste**| Este caso de uso permite que os operadores cadastrem novos clientes no sistema, armazenando suas informações de contato e dados pessoais.|
| **Caso de Teste**|Médio |
| **Pre-Condição**|N/D |
| **Procedimento**|O operador deve estar autenticado no sistema; O cliente a ser cadastrado ainda não deve estar cadastrado no sistema. |
| **Pós-Condição**|O cliente é cadastrado no sistema e suas informações estão disponíveis para consulta e edição. |
| **Resuldado Esperado**|UC005|

****Fluxo de Exceção****

| Tipo|Informação |
| --- | --- |
| **Numero**|002 |
| **Criticalidade**|Media |
| **Obejtos de Teste**| Este caso de uso permite que os operadores cadastrem novos clientes no sistema, armazenando suas informações de contato e dados pessoais.|
| **Caso de Teste**|Médio |
| **Pre-Condição**|N/D |
| **Procedimento**|O operador deve estar autenticado no sistema; O cliente a ser cadastrado ainda não deve estar cadastrado no sistema. |
| **Pós-Condição**|O cliente é cadastrado no sistema e suas informações estão disponíveis para consulta e edição. |
| **Resuldado Esperado**|UC005|