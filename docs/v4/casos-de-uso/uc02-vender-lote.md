# UC02 — Vender Lote

![Diagrama de casos de uso da v4](plantuml/casos-de-uso.png)

| Campo | Valor |
|---|---|
| **Nome** | Vender lote |
| **Ator principal** | Usuário (perfil Usuário ou Administrador) |
| **Atores secundários** | — (o comprador não interage com o sistema) |
| **Prioridade** | Should |
| **Requisitos** | RF-03.1, RF-03.2, RF-02.2, RF-02.3, RF-04.1 |
| **Regras de negócio** | RN-01, RN-04, RN-06 |
| **Não funcionais** | RNF-02, RNF-04 |
| **Relacionamentos** | «include» Verificar saldo disponível; «include» Anexar documento fiscal; «extend» Cadastrar comprador [comprador não cadastrado] |
| **Diagrama** | [`plantuml/casos-de-uso.puml`](plantuml/casos-de-uso.puml) |

## Objetivo

Registrar a venda de toda a massa de um lote, ou de parte dela, a um comprador, com o documento fiscal anexado, e reduzir o saldo disponível do lote na mesma operação.

## Pré-condições

1. O Usuário está autenticado (RF-06.4).
2. O lote está no estado **Ativo** e tem saldo disponível maior que zero.

## Fluxo principal

1. O Usuário abre um lote ativo e escolhe **Vender**.
2. O sistema exibe a identificação, a cultura, as propriedades de origem e o saldo disponível do lote em kg.
3. O Usuário seleciona o comprador entre os compradores ativos da empresa (RF-03.1).
4. O Usuário informa a data da venda e a massa vendida em kg.
5. O Usuário anexa o documento fiscal da venda em PDF ou imagem (include **Anexar documento fiscal**). O sistema registra o tipo do documento, a data e o usuário do envio (RF-04.1).
6. O Usuário confirma.
7. O sistema verifica que a massa vendida é um número inteiro positivo de quilogramas e não ultrapassa o saldo disponível do lote (include **Verificar saldo disponível**, RN-01, RNF-04).
8. O sistema verifica que o documento fiscal está anexado (RN-06).
9. O sistema grava, em uma única transação, a venda, o documento fiscal e o evento `VENDA_REGISTRADA`. Ao aplicar o evento, o lote reduz o saldo disponível pela massa vendida (RF-02.2).
10. A massa vendida é igual ao saldo anterior: o saldo chega a zero, o lote passa ao estado **Baixado** (RF-02.3) e a unidade de armazenagem, se houver, é liberada.
11. O sistema exibe a venda registrada e o novo saldo do lote. O caso de uso termina.

## Fluxos alternativos

**A1 — Comprador não cadastrado** (passo 3, extend **Cadastrar comprador**)
1. O Usuário escolhe **Novo comprador**.
2. O sistema abre o cadastro de comprador com nome, CPF/CNPJ e contato (RF-03.1).
3. Ao salvar, o comprador fica selecionado. Volta ao passo 4.

**A2 — Venda parcial** (passo 10)
1. A massa vendida é menor que o saldo anterior.
2. O lote continua **Ativo**, no subestado **Com saída parcial**, com o saldo reduzido e na mesma unidade de armazenagem.
3. A massa registrada do lote deixa de ser editável (RN-04). Segue para o passo 11.

**A3 — Consultar vendas depois do registro** (após o passo 11)
1. O Usuário abre a lista de vendas e filtra por comprador, lote ou período (RF-03.2).
2. O sistema exibe as vendas e permite baixar o documento fiscal de cada uma (RF-04.2).

## Fluxos de exceção

**E1 — Massa maior que o saldo** (passo 7)
- O sistema recusa a venda, informa o saldo disponível em kg e volta ao passo 4 (RN-01).

**E2 — Documento fiscal ausente** (passo 8)
- O sistema não conclui a venda, informa que falta o documento fiscal e volta ao passo 5 (RN-06).

**E3 — Lote baixado, consumido ou inativo** (passo 1)
- O sistema não oferece a opção **Vender** e informa a situação do lote.

**E4 — Falha na gravação** (passo 9)
- O sistema desfaz a transação. Nada é gravado e o lote mantém o saldo anterior.

## Pós-condições

**Sucesso**
1. A venda está gravada com comprador, data, massa em kg inteiros e documento fiscal anexado (RF-03.2, RN-06).
2. O saldo disponível do lote foi reduzido pela massa vendida e não é negativo (RN-01).
3. O evento `VENDA_REGISTRADA` está gravado com o usuário e a data e hora.
4. Se o saldo chegou a zero, o lote está **Baixado** e a ocupação da unidade de armazenagem foi recalculada; senão, o lote está **Ativo / Com saída parcial** ([máquina de estados](../diagrams/plantuml/maquina-estados-lote.puml)).

**Falha**
- Nada é gravado; o lote mantém o estado e o saldo anteriores.
