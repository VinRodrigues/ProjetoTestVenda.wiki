### _UC005 – *Autenticação*_

| Identificador|UCU005 |
| --- | --- |
| **Nome**|Autenticação |
| **Atores**|Operador |
| **Sumario**| Este caso de uso permite que os operadores se autentiquem no sistema utilizando login e senha, garantindo a segurança do sistema e o acesso autorizado apenas a usuários legítimos.|
| **Complexidade**|Baixa |
| **Regras Negocio**|N/D |
| **Pré-Condições**|O operador deve ter um cadastro no sistema, com login e senha válidos.|
| **Pós-Condição**|O operador é autenticado no sistema e tem acesso às funcionalidades do sistema. |
| **Pontos de Inclusão**|N/D|
| **Pontos de Extensão**|N/D |
***
**Fluxo Principal**
```
1. O operador acessa a tela de login do sistema.
2. O operador informa seu login, senha e privilegio.
3. O sistema verifica se o login e a senha informados estão corretos.
4. Se o login e a senha estiverem corretos, o sistema autentica o operador e concede acesso ao sistema.
5. O sistema exibe a tela inicial do sistema.
```
**Fluxo Alternativo**
```


```
**Fluxo de Exceção**
```
4b. Usuario não encontrado
4b1. O sistema não encontra o usuario.
4b2. O sistema pede para entrar com um usuario valido.

4c. Senha incorreta
4c1. O sistema mostra que a senha esta incorreta.
4c2. O sistema pede para entrar com a senha novamente.
4c3. O funcionario insere a senha novamente.
4c4. Volta para o fluxo principal.

4d. Privilégio Incorreto
4d1. O sistema mostra que a o usuario não tem esse privilégio.
4d2. O sistema pede para mudar o privilégio.
4d3. O funcionario troca o privilégio e tenta novamente.
```