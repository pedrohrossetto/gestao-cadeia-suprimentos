# UC03 — Cadastrar Usuário da Empresa

![Diagrama de casos de uso da v4](plantuml/casos-de-uso.png)

| Campo | Valor |
|---|---|
| **Nome** | Cadastrar usuário da empresa |
| **Ator principal** | Administrador |
| **Atores secundários** | — |
| **Prioridade** | Must |
| **Requisitos** | RF-06.2, RF-06.3, RF-06.4 |
| **Regras de negócio** | RN-03 |
| **Não funcionais** | RNF-01, RNF-02 |
| **Relacionamentos** | — (o Administrador herda do Usuário os casos de uso UC01 e UC02) |
| **Diagrama** | [`plantuml/casos-de-uso.puml`](plantuml/casos-de-uso.puml) |

## Objetivo

Dar acesso ao sistema a uma nova pessoa da empresa do Administrador, com o perfil adequado: Administrador, com gestão de usuários, ou Usuário, sem gestão de usuários.

## Pré-condições

1. O Administrador está autenticado (RF-06.4).
2. O Administrador tem o perfil Administrador (RF-06.3). O primeiro Administrador de cada empresa é cadastrado pela equipe técnica (RF-06.1).

## Fluxo principal

1. O Administrador escolhe **Usuários** e depois **Novo usuário**.
2. O sistema exibe o formulário de usuário.
3. O Administrador informa o nome e o e-mail da pessoa.
4. O Administrador escolhe o perfil **Usuário**.
5. O Administrador define a senha inicial.
6. O Administrador confirma.
7. O sistema verifica que o nome, o e-mail, o perfil e a senha foram informados.
8. O sistema verifica que nenhum outro usuário usa o mesmo e-mail.
9. O sistema grava o usuário vinculado à empresa do Administrador, que o servidor determina a partir da sessão do Administrador (RNF-02). A senha é gravada somente como hash com salt (RNF-01).
10. O sistema exibe o novo usuário na lista de usuários da empresa, como ativo. O caso de uso termina.

## Fluxos alternativos

**A1 — Cadastrar outro Administrador** (passo 4)
1. O Administrador escolhe o perfil **Administrador**.
2. Segue para o passo 5. O novo usuário passa a acessar também a gestão de usuários (RF-06.3).

**A2 — E-mail de usuário inativo da mesma empresa** (passo 8)
1. O e-mail pertence a um usuário inativo da empresa do Administrador (RN-03).
2. O sistema oferece reativar esse usuário em vez de criar outro.
3. O Administrador aceita: o sistema reativa o usuário com o perfil e a senha informados. Segue para o passo 10.

## Fluxos de exceção

**E1 — Acesso sem perfil Administrador** (passo 1)
- Um usuário com perfil Usuário não vê a opção **Usuários**. Uma chamada direta à API é recusada pelo servidor (RF-06.3).

**E2 — E-mail já usado por usuário ativo** (passo 8)
- O sistema recusa o cadastro, informa que o e-mail já está em uso e volta ao passo 3.

**E3 — Dados obrigatórios ausentes** (passo 7)
- O sistema indica os campos que faltam e volta ao passo 3.

## Pós-condições

**Sucesso**
1. O usuário está gravado e ativo, com nome, e-mail e perfil, vinculado somente à empresa do Administrador (RF-06.2, RNF-02).
2. A senha está gravada somente como hash com salt (RNF-01).
3. O novo usuário consegue entrar no sistema com o e-mail e a senha inicial (RF-06.4).

**Falha**
- Nenhum usuário é criado ou alterado.

## Observações

- **Ponto em aberto:** a v4 não prevê troca de senha no primeiro acesso nem envio da senha por e-mail; a redefinição de senha da v3 (RF-14.5) ficou fora do escopo. Até essa decisão, o Administrador entrega a senha inicial à pessoa por um canal externo ao sistema.
- **A confirmar:** a unicidade do e-mail vale para todo o sistema, e não só para a empresa, porque o login usa apenas e-mail e senha (RF-06.4).
