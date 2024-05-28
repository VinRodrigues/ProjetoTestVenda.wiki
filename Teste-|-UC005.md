## Tabela de Cenário ##
| Cenário|1 | 2 | 3 |
| --- | --- |---|---|
| 1|Fluxo Principal | | |
| 2|Fluxo Principal|Fluxo Alternativo A | |
| 3|Fluxo Principal|Fluxo Alternativo B | |


## Tabela de Decisão ##
| Cenário|Login| Senha| Pos-Condição|
| --- | --- |---|---|
| 1|Valido | Valido |  Pos-Condição|
| 2|Valido| Invalido|  Error: tipo invalido"senha"|
| 3|Invalido | Valido |  Error: tipo invalido"login"|

## Teste dos Fluxos ## 
****Fluxo Principal****

| Tipo|Informação |
| --- | --- |
| **Numero**|001 |
| **Criticalidade**|Baixa|
| **Objetos de Teste**| Operações referentes ao login de funcionários no sistema|
| **Caso de Teste**|Teste de login de funcionário|
| **Pre-Condição**| |
| **Procedimento**|1.O operador entra na seção de login; 2. O operador insere um login e senha corretos; 3. Operador tenta acessar o sistema.|
| **Resultado Esperado**|O sistema deve liberar o acesso.|

****Fluxo Alternativo A****

| Tipo|Informação |
| --- | --- |
| **Numero**|002 |
| **Criticalidade**|Baixa|
| **Objetos de Teste**| Operações referentes ao login de funcionários no sistema|
| **Caso de Teste**|Teste de login de funcionário|
| **Pre-Condição**|  |
| **Procedimento**|1.O operador entra na seção de login; 2. O operador insere um login incorreto e uma senha correta; 3. Operador tenta acessar o sistema.|
| **Resultado Esperado**|O sistema deve solicitar uma entrada de um login válido e interromper a função.|

****Fluxo Alternativo B****

| Tipo|Informação |
| --- | --- |
| **Numero**|003 |
| **Criticalidade**|Baixa|
| **Objetos de Teste**| Operações referentes ao login de funcionários no sistema|
| **Caso de Teste**|Teste de login de funcionário|
| **Pre-Condição**| |
| **Procedimento**|1.O operador entra na seção de login; 2. O operador insere um login correto e uma senha incorreta; 3. Operador tenta acessar o sistema.|
| **Resultado Esperado**|O sistema deve solicitar uma entrada de uma senha válida e interromper a função.|