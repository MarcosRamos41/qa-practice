# CT-LOGIN-005 - Login com senha vazia

## informações gerais

- **módulo:** Autenticação
- **Prioridade:** Alta
- **Tipo:** Teste funcional negativo

## Pré-condições

- Sistema disponível.
- Usuário não autenticado
 
## Dados de Teste

- Usuário: standard_user
- Senha: 
   
## Passos para execução

1. Acessar o SauceDemo.
2. Informar o Usuário.
3. Deixar o campo senha vazio
4. Clicar no botão Login.

## Resultado esperado

O sistema deve impedir a autenticação, manter o usuário na página de login e exibir uma mensagem especificando que o campo de senha é obrigatório.

## Registro da execução

- **Data:** 03/12/2026
- **Ambiente:** Chrome / Windows 11
- **Resultado obtido:** O sistema impediu a
  autenticação, manteve o usuário na página de
  login e exibiu a seguinte mensagem:
  "Epic sadface: Password is required".
- **Status:** Aprovado
