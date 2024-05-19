### 1. Diagrama de Caso de Uso

![image](https://github.com/VinRodrigues/ProjetoTestVenda/assets/99925877/90731af5-9be0-4c7f-ae02-3c9f36876589)
***
### 2. Especificação de Caso de Uso
#### _UCU001 – *Cadastrar Cliente*_

| Identificador|UCU001 |
| --- | --- |
| **Nome**|Cadastrar Cliente |
| **Atores**|Operador |
| **Sumario**| Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.|
| **Complexidade**|Médio |
| **Regras Negocio**|N/D |
| **Pré-Condições**|O funcionário deve estar autenticado no sistema; O cliente a ser cadastrado ainda não deve estar cadastrado no sistema. |
| **Pós-Condição**|O cliente é cadastrado no sistema e suas informações estão disponíveis para consulta e edição. |
| **Pontos de Inclusão**|N/D|
| **Pontos de Extensão**|N/D |
***
**Fluxo Principal**
```
1. O funcionário acessa o módulo de cadastro de clientes na interface gráfica.
2. O funcionário informa os dados do cliente: nome, endereço, telefone, e-mail, CPF, RG, data de nascimento, sexo, etc.
3. O sistema valida os dados informados, verificando se todos os campos obrigatórios estão preenchidos e se os dados estão corretos.
4. Se os dados forem válidos, o sistema armazena as informações do cliente no banco de dados.
5. O sistema exibe uma mensagem de sucesso informando que o cliente foi cadastrado com sucesso.
```
**Fluxo Alternativo**
```

```
**Fluxo de Exceção**
```

```