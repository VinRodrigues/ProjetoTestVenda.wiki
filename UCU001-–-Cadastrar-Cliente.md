### _UCU001 – *Cadastrar Cliente*_

| Identificador|UCU001 |
| --- | --- |
| **Nome**|Cadastrar Cliente |
| **Atores**|Operador |
| **Sumario**| Este caso de uso permite que os operadores cadastrem novos clientes no sistema, armazenando suas informações de contato e dados pessoais.|
| **Complexidade**|Médio |
| **Regras Negocio**|N/D |
| **Pré-Condições**|O operador deve estar autenticado no sistema; O cliente a ser cadastrado ainda não deve estar cadastrado no sistema. |
| **Pós-Condição**|O cliente é cadastrado no sistema e suas informações estão disponíveis para consulta e edição. |
| **Pontos de Inclusão**|UC005|
| **Pontos de Extensão**|UC003 |
***
**Fluxo Principal**
```
1. O operador acessa a seção de cadastro de clientes.
2. O operador informa os dados do cliente.
3. O sistema valida os dados informados, verificando se todos os campos obrigatórios estão preenchidos e se os dados estão corretos.
4. Se os dados forem válidos, o sistema armazena as informações do cliente no banco de dados.
5. O sistema exibe uma mensagem de sucesso informando que o cliente foi cadastrado com sucesso.
```
**Fluxo Alternativo**
```
3b. Cliente ja Cadastrado
3b1. O sistema exibe uma mensagem informando que o cliente já está cadastrado no sistema.
3b2. O operador cancela o cadastro do novo cliente.
3b3. Operador retorna à tela inicial.

```
**Fluxo de Exceção**
```
-
```