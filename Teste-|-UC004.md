## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção | 


## Tabela de Decisão ##
| Cenário|Nome | CPF | Data | Pos-Condição|
| --- | --- |---|---|---|
| 1|Valido | Valido | Valido | Pos-Condição|
| 2|Invalido | Valido | Valido | Error: tipo invalido"nome"|

## Teste dos Fluxos ## 
****Fluxo Principal****

| Tipo|Informação |
| --- | --- |
| **Numero**|001 |
| **Criticalidade**|Alta|
| **Objetos de Teste**| Operações referentes a geração de relatórios de dados relevantes |
| **Caso de Teste**|Teste de geração de relatório|
| **Pre-Condição**|Operador autenticado no sistema |
| **Procedimento**|1.O operador entra na seção de geração de relatórios; 2. O operador define os filtros e parâmetros (atualizar com os parâmetros que a gente usar); 3. Operador visualiza o relatório na tela|
| **Resultado Esperado**|O sistema deve ter gerado e mostrado o relatório com os filtros e parâmetros definidos corretamente.|

****Fluxo de Exceção****

| Tipo|Informação |
| --- | --- |
| **Numero**|002 |
| **Criticalidade**|Alta|
| **Objetos de Teste**| Operações referentes a autorização para geração de relatórios de dados relevantes |
| **Caso de Teste**|Operador não autorizado|
| **Pre-Condição**|Operador autenticado no sistema |
| **Procedimento**|1.O operador que não possui autorização necessária acessa o sistema; 2. O operador tenta gerar um relatório.|
| **Resultado Esperado**|O sistema deve emitir uma mensagem de erro "Acesso não autorizado".|