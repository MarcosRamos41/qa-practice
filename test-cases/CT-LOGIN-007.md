# CT-LOGIN-007 - Login com usuário bloqueado

## informações gerais

- **módulo:** Autenticação
- **Prioridade:** Alta
- **Tipo:** Teste funcional negativo

## Pré-condições

- Sistema disponível.
- Usuário não autenticado
- Usuário bloqueado
 
## Dados de Teste

- Usuário: locked_out_user
- Senha: secret_sauce
   
## Passos para execução

1. Acessar o SauceDemo.
2. Informar usuário.
3. Informar senha
4. Clicar no botão Login.

## Resultado esperado

O sistema deve impedir a autenticação, manter o usuário na página de login e exibir uma mensagem especificando que o Usuário está bloqueado.

## Registro da execução

- **Data:** 03/12/2026
- **Ambiente:** Chrome / Windows 11
- **Resultado obtido:** O sistema impediu a
  autenticação, manteve o usuário na página de
  login e exibiu a seguinte mensagem:
  " Sorry, this user has been locked out.".
- **Status:** Aprovado
