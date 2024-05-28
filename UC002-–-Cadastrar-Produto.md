### _UC002 – *Cadastrar Produto*_

| Identificador|UCU002 |
| --- | --- |
| **Nome**|Cadastrar Produto |
| **Atores**|Operador |
| **Sumario**| Este caso de uso permite que os operadores cadastrem novos produtos no sistema, armazenando suas informações e disponibilizando-os para venda.|
| **Complexidade**|Médio |
| **Regras Negocio**|N/D |
| **Pré-Condições**|O operador deve estar autenticado no sistema. |
| **Pós-Condição**|O produto é cadastrado no sistema e suas informações estão disponíveis para consulta, edição e venda. ; O produto recebe um código único para identificação. |
| **Pontos de Inclusão**|UC005|
| **Pontos de Extensão**|UC003 |
***
**Fluxo Principal**
```
1. O operador acessa o módulo de cadastro de produtos na interface gráfica.
2. O operador informa os dados do produto.
3. O sistema valida os dados informados, verificando se todos os campos obrigatórios estão preenchidos e se os dados estão corretos.
4. Se os dados forem válidos, o sistema armazena as informações do produto no banco de dados.
5.O sistema gera um código único para o produto.
6. O sistema exibe uma mensagem de sucesso informando que o produto foi cadastrado com sucesso.
```
**Fluxo Alternativo**
```
-

```
**Fluxo de Exceção**
```
3b. Produto ja Cadastrado
3b1. O sistema exibe uma mensagem informando que o produto já está cadastrado no sistema.
3b2. O operador cancela o cadastro do novo produto.
3b3. Operador retorna à tela inicial.

3c. Dados Invalidos ou Incompletos
3c1. O sistema informa que os dados são inválidos ou incompletos 3 exibe mensagens de erro ao lado de cada campo que contém informações incorretas ou ausentes.
3c2. O funcionário corrigi os dados informados.
3c3. Volta para o fluxo prinipal.

```