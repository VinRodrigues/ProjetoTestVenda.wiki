## Tabela de Cenário ##
| Cenário|1 | 2 | 
| --- | --- |---|
| 1|Fluxo Principal | | |
| 2|Fluxo Principal|Fluxo Alternativo A | 
| 3|Fluxo Principal|Fluxo Alternativo B | 
| 4|Fluxo Principal|Fluxo Alternativo C | 


## Tabela de Decisão ##
| Cenário|Login| Senha|Privilégio| Pos-Condição|
| --- | --- |---|---|---|
| 1|Valido | Valido |Valido  |Pagina inicial|
| 2|Valido| Invalido|Valido  |Error: tipo invalido"senha"|
| 3|Invalido | Valido |Valido  |Error: tipo invalido"login"|
| 4|Valido | Valido | Invalido |Error: tipo invalido"privilégio"|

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

****Fluxo Alternativo C****

| Tipo|Informação |
| --- | --- |
| **Numero**|004 |
| **Criticalidade**|Baixa|
| **Objetos de Teste**| Operações referentes ao login de funcionários no sistema|
| **Caso de Teste**|Teste de privilégio do login de funcionário|
| **Pre-Condição**| |
| **Procedimento**|1.O operador entra na seção de login; 2. O operador insere um login correto e uma senha correta; 3. O operador coloca um privilégio maior que o dele.|
| **Resultado Esperado**|O sistema deve solicitar uma entrada de um login condisente com o privilégio dele.|

## Teste dos Fluxos ## 

****Fluxo Principal****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/1ade72e8-4e7a-4c9a-942c-ad2e7d091b5e)



****Fluxo Alternativo A****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/ddfa63d2-bbee-4053-9b78-1c937e549762)


****Fluxo Alternativo B****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/dcbdfb9e-5996-4bcf-a9a3-0ef3bc6c54bb)


****Fluxo Alternativo C****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/3dbff9cc-4cbf-44fc-9a19-a99170a1fa14)
