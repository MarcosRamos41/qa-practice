
# CT-LOGIN-002 — Login com senha inválida

## Informações gerais

- **Módulo:** Autenticação
- **Prioridade:** Alta
- **Tipo:** Teste funcional negativo

## Pré-condições

- Sistema disponível.
- Usuário com conta ativa.
- Usuário não autenticado.

## Dados de teste

- Usuário: standard_user
- Senha: 123456

## Passos para execução

1. Acessar o SauceDemo.
2. Informar o usuário.
3. Informar a senha.
4. Clicar no botão Login.

## Resultado esperado

O sistema deve impedir a autenticação, manter o usuário na página de login e exibir uma mensagem genérica de credenciais inválidas, sem especificar se o usuário ou a senha está incorreto.

## Registro da execução

- **Data:** 02/12/2026
- **Ambiente:** Chrome / Windows 11
- **Resultado obtido:** O sistema impediu a
  autenticação, manteve o usuário na página de
  login e exibiu a seguinte mensagem:
  "Username and password do not match any user
  in this service".
- **Status:** Aprovado

