# UC01 — Registrar Lote de Entrada

![Diagrama de casos de uso da v4](plantuml/casos-de-uso.png)

| Campo | Valor |
|---|---|
| **Nome** | Registrar lote de entrada |
| **Ator principal** | Usuário (perfil Usuário ou Administrador) |
| **Atores secundários** | — (o fornecedor não interage com o sistema) |
| **Prioridade** | Must (a extensão "Armazenar lote em unidade" é Should) |
| **Requisitos** | RF-02.1, RF-02.2, RF-01.2, RF-02.4 |
| **Regras de negócio** | RN-02, RN-03, RN-05 |
| **Não funcionais** | RNF-02, RNF-04 |
| **Relacionamentos** | «include» Selecionar propriedades de origem; «extend» Armazenar lote em unidade [unidade informada] |
| **Diagrama** | [`plantuml/casos-de-uso.puml`](plantuml/casos-de-uso.puml) |

## Objetivo

Registrar a entrada de um lote de grãos recebido de uma ou mais propriedades, para que a empresa saiba a origem e o saldo disponível do lote desde a entrada.

## Pré-condições

1. O Usuário está autenticado (RF-06.4).
2. Existe ao menos uma propriedade ativa cadastrada na empresa do Usuário (RF-01.2).

## Fluxo principal

1. O Usuário escolhe **Registrar lote de entrada**.
2. O sistema exibe o formulário do lote.
3. O Usuário informa a identificação, a cultura, a massa em kg, a data de entrada e os parâmetros de qualidade do lote.
4. O Usuário seleciona as propriedades de origem (include **Selecionar propriedades de origem**): o sistema lista apenas as propriedades ativas da empresa (RN-03, RNF-02), e o Usuário marca uma ou mais.
5. O Usuário confirma.
6. O sistema verifica que a massa é um número inteiro positivo de quilogramas (RNF-04).
7. O sistema verifica que o lote tem ao menos uma propriedade de origem (RN-02).
8. O sistema cria o lote pela `LoteFactory`, aplica o evento `LOTE_REGISTRADO` e grava o lote e o evento na mesma transação. O saldo disponível do lote passa a ser igual à massa registrada (RF-02.2).
9. O sistema exibe o lote registrado, com situação **Ativo**, sem saída e sem unidade. O caso de uso termina.

## Fluxos alternativos

**A1 — Armazenar o lote em uma unidade** (passo 3, extend **Armazenar lote em unidade**, Should)
1. O Usuário informa a unidade de armazenagem do lote.
2. Depois do passo 8, o sistema verifica que a unidade aceita a cultura do lote e que a massa do lote cabe na capacidade livre da unidade (RN-05).
3. O sistema aplica o evento `LOTE_ARMAZENADO`. O lote passa a ocupar a unidade e o sistema recalcula a ocupação da unidade (RF-02.4).
4. Segue para o passo 9, com o lote **em unidade**.

**A2 — Propriedade de origem não cadastrada** (passo 4)
1. O Usuário não encontra a propriedade na lista.
2. O Usuário cancela o registro. A v4 não prevê rascunho de lote.
3. O Usuário cadastra a propriedade (RF-01.2) e reinicia o caso de uso.

**A3 — Corrigir a massa logo após o registro** (após o passo 9)
1. O Usuário percebe um erro na massa e edita o lote.
2. Como o lote ainda não tem saída, o sistema aceita a nova massa (RN-04), aplica o evento `MASSA_CORRIGIDA` e recalcula o saldo disponível.

## Fluxos de exceção

**E1 — Nenhuma propriedade de origem** (passo 7)
- O sistema recusa o registro, informa que o lote precisa de ao menos uma propriedade de origem (RN-02) e volta ao passo 4.

**E2 — Massa inválida** (passo 6)
- O sistema recusa massa zero, negativa ou fracionária em kg e volta ao passo 3.

**E3 — Unidade sem capacidade ou de outra cultura** (A1, passo 2)
- O sistema informa a capacidade livre e as culturas aceitas da unidade. O lote é registrado **sem unidade**; o Usuário pode armazená-lo depois em outra unidade.

**E4 — Falha na gravação** (passo 8)
- O sistema desfaz a transação, não grava o lote nem o evento e mantém os dados no formulário para nova tentativa.

## Pós-condições

**Sucesso**
1. O lote está gravado na empresa do Usuário, com identificação, cultura, massa em kg inteiros, data de entrada, parâmetros de qualidade e uma ou mais propriedades de origem.
2. O saldo disponível do lote é igual à massa registrada.
3. O evento `LOTE_REGISTRADO` está gravado com o usuário e a data e hora; com A1, também o evento `LOTE_ARMAZENADO`.
4. O lote está no estado **Ativo / Sem saída** ([máquina de estados](../diagrams/plantuml/maquina-estados-lote.puml)); com A1, o lote também está associado à unidade de armazenagem.

**Falha**
- Nada é gravado.

## Observações

- **Ponto em aberto:** a v4 não diz se a identificação do lote é única na empresa. A especificação supõe que sim, mas a regra precisa ser confirmada.
