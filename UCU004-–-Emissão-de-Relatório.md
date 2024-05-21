### _UCU004 – *Emissão de Relatório*_

| Identificador|UCU004 |
| --- | --- |
| **Nome**|Emissão de Relatório |
| **Atores**|Operador |
| **Sumario**|  Este caso de uso permite que os operadores gerem relatórios sobre vendas, clientes, produtos e outros dados relevantes para a loja.|
| **Complexidade**|Alta |
| **Regras Negocio**|N/D |
| **Pré-Condições**| O operador deve estar autenticado no sistema.|
| **Pós-Condição**|O relatório é gerado de acordo com os filtros selecionados pelo funcionário. |
| **Pontos de Inclusão**|UC005|
| **Pontos de Extensão**|N/D |
***
**Fluxo Principal**
```
1. O operador acessa a seção de emissão de relatórios.
2. O sistema verifica se ele tem o privilegio de acessar.
3. O operador seleciona o tipo de relatório que deseja gerar.
4. O operador define os filtros do relatório, selecionando o período, os produtos, os clientes ou outros critérios desejados.
5. O sistema gera o relatório de acordo com os filtros selecionados.
6. O operador pode visualizar o relatório na tela.
```
**Fluxo Alternativo**
```
-
```
**Fluxo de Exceção**
```
2c. Funcionario não tem privilégio.
2c1. O sistema não autoriza o funcionário, por falta de privilegio.
2c2. O sistema mostra uma mensagem de erro.

```