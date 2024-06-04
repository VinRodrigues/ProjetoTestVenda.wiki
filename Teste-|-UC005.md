## Tabela de Cenário ##
| Cenário|1 | 2 | 
| --- | --- |---|
| 1|Fluxo Principal | | |
| 2|Fluxo Principal|Fluxo Alternativo A | 
| 3|Fluxo Principal|Fluxo Alternativo B | 
| 4|Fluxo Principal|Fluxo Alternativo C | 


## Tabela de Decisão ##
|   Id Cenario             | 1                          | 2                            | 3                           | 4                                  |
| ---            | ---                        | ---                          | ---                         | ---                                |
| Login          | Valido                     | Valido                       | Invalido                    | Valido                             |
| Senha          | Valido                     | Invalido                     | Valido                      | Valido                             |
| Privilégio     | Valido                     | Valido                       | Valido                      | Invalido                           |
| Pos-Condição   | Pagina inicial             | Error: tipo invalido"senha"  | Error: tipo invalido"login" | Error: tipo invalido"privilégio"   |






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

## Teste das Telas ## 

****Fluxo Principal****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/1ade72e8-4e7a-4c9a-942c-ad2e7d091b5e)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/9b96b2e9-a20e-4711-b2f1-a683ca1ca7e9)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/ce804510-bfa0-47bb-9c8f-c7272f8934fa)


***


****Fluxo Alternativo A****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/ddfa63d2-bbee-4053-9b78-1c937e549762)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/0ef195ac-2e29-4298-b1ef-1ed9427eb562)


***


****Fluxo Alternativo B****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/dcbdfb9e-5996-4bcf-a9a3-0ef3bc6c54bb)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/98648fff-badb-41fc-b15f-bbfd34d0a4ff)


***


****Fluxo Alternativo C****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/3dbff9cc-4cbf-44fc-9a19-a99170a1fa14)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/c922b034-53fe-47e2-af87-b2a8f0a40358)

* Mesmo tipo de erro para todos os casos
