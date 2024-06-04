## Tabela de Cenário ##
| Cenário|1 | 2 |
| --- | --- |---|
| 1|Fluxo Principal | | 
| 2|Fluxo Principal| Fluxo de Exceção | 


## Tabela de Decisão ##
|   Id Cenario             | 1                              | 2                                 |
| ---            | ---                            | ---                               |
| Login          | Valido                         | Valido                            |
| Privilégio     | Valido                         | Inválido                          |
| Pós-Condição   |               Pagina de Relatorios                | error:"Acesso não autorizado"     |

## Teste dos Fluxos ## 
****Fluxo Principal****

| Tipo|Informação |
| --- | --- |
| **Numero**|001 |
| **Criticalidade**|Alta|
| **Objetos de Teste**| Operações referentes a geração de relatórios de dados relevantes |
| **Caso de Teste**|Teste de geração de relatório|
| **Pre-Condição**|Operador autenticado no sistema |
| **Procedimento**|1.O operador entra na seção de geração de relatórios; 2. O operador define os filtros e parâmetros; 3. Operador visualiza o relatório na tela|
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

## Teste das Telas## 

****Fluxo Principal****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/d11e178b-5e88-4bd4-bc29-f1ad0f96d690)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/71f10f86-a3da-487d-9c92-0ae29924a1f8)



****Fluxo de Exceção****

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/d31e67fc-0123-4e8f-92a6-8caa1a650194)


![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/d11e178b-5e88-4bd4-bc29-f1ad0f96d690)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/71f10f86-a3da-487d-9c92-0ae29924a1f8)


***


![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/6eb1f34e-b212-4072-b5b3-d6aa3949630d)


![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/d11e178b-5e88-4bd4-bc29-f1ad0f96d690)

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/71f10f86-a3da-487d-9c92-0ae29924a1f8)