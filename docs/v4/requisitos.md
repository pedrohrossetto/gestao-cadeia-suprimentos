---
titulo: Documento de Especificação de Requisitos
sistema: Gestão de Cadeia de Suprimentos
versao: '4.1'
data: 2026-12-01
responsavel: Pedro Henrique Carteli Rossetto
prioridades:
- Must
- Should
- Could
- Won't
fonte_estruturada: requisitos.yaml
---

# Documento de Especificação de Requisitos

_Análise e Projeto de Sistemas_

| Campo | Valor |
|---|---|
| Projeto / Sistema | Gestão de Cadeia de Suprimentos |
| Cliente / Solicitante | [a definir] |
| Responsável(is) | Pedro Henrique Carteli Rossetto |
| Data | 2026-12-01 |
| Versão | 4.0 |

## 1. Introdução

### 1.1 Sobre este documento

Este documento apresenta e organiza o conjunto de requisitos do MVP de demonstração do sistema de gestão da cadeia de suprimentos agrícola, servindo de referência para as etapas de projeto, desenvolvimento, testes e validação.

IDs com ponto (ex.: RF-02.1) são subitens de um requisito dividido para manter cada item atômico; uma referência a RF-02 vale para todos os RF-02.x.

A prioridade segue o método MoSCoW: Must (essencial), Should (importante), Could (desejável) e Won't (fora do escopo desta versão). Um requisito nunca depende de outro de prioridade inferior. Must depende só de Must. Should depende de Must ou Should.

A v4 reúne apenas os requisitos do estágio Demo da v3 que não tratam de conformidade socioambiental, acrescidos do CRUD de apoio (compradores, vendas, saldo e baixa de lotes, unidades de armazenagem). Os IDs foram renumerados; o Apêndice C relaciona os IDs da v3 aos da v4 e o Apêndice D lista o que ficou fora.

| Prioridade | Significado |
|---|---|
| Must | Essencial: sem ele o MVP de demonstração não funciona. |
| Should | Importante: deve estar na demonstração, mas o MVP ainda funciona sem ele. |
| Could | Desejável: entra se houver tempo, sem prejuízo ao restante. |
| Won't | Fora do escopo da v4 (Apêndice D); não aparece nas tabelas de requisitos. |

### 1.2 Descrição do Mini-Mundo

O sistema atua na cadeia de suprimentos agrícola de grãos: produtores rurais (fornecedores) entregam a produção de suas propriedades a armazéns, tradings e indústrias. Essas empresas registram a produção em lotes, armazenam os lotes e vendem os lotes a compradores.

Uma mesma instalação do sistema atende várias empresas clientes (armazéns, tradings e indústrias), com os dados de cada empresa isolados dos dados das demais.

Esta versão descreve o MVP de demonstração. O MVP oferece cadastro, consulta, edição e inativação (CRUD) das entidades da cadeia e o acompanhamento do saldo dos lotes. Conformidade socioambiental, passaporte digital, misturas e transformações e integração com ERP estão fora do escopo (Apêndice D).

Atores: perfil Administrador (todas as funcionalidades, inclusive a gestão de usuários da empresa), perfil Usuário (todas as funcionalidades, exceto a gestão de usuários) e equipe técnica (cadastra as empresas clientes, RF-06.1).

Entidades principais: empresa, usuário, fornecedor, propriedade, lote, unidade de armazenagem, comprador, venda e documento.

### 1.3 Propósito do Sistema

Permitir cadastrar e consultar fornecedores, propriedades, lotes, unidades de armazenagem, compradores e vendas de uma ou mais empresas clientes, acompanhar o saldo e a origem de cada lote e anexar documentos, em um MVP para demonstração. O sistema reúne o registro da cadeia em uma única base de dados consultável.

### 1.4 Glossário

- **Produtor / fornecedor** — Pessoa física ou jurídica (CPF/CNPJ) que fornece grãos. No sistema, "fornecedor" é o cadastro do produtor.
- **Propriedade** — Imóvel rural de um fornecedor, com localização geográfica (ponto ou polígono).
- **Cultura** — Tipo de grão (ex.: soja, milho) produzido na propriedade e contido em um lote.
- **Lote** — Quantidade de grãos de uma cultura, com massa em kg, vinda de uma ou mais propriedades de origem e registrada pela empresa.
- **Saldo disponível** — Massa do lote, em kg, que ainda pode sair por venda ou baixa: a massa registrada menos as saídas (RF-02.2).
- **Baixa** — Saída do saldo disponível de um lote quando o lote chega ao destino final (RF-02.3).
- **Unidade de armazenagem** — Local físico de uma empresa onde lotes ficam em estoque: um armazém e suas divisões (silos, células ou tanques), com capacidade em kg e culturas aceitas (RF-02.4).
- **Comprador** — Pessoa física ou jurídica (CPF/CNPJ) a quem a empresa vende lotes.
- **Venda** — Saída de massa de um lote para um comprador, com data, massa e documento fiscal (RF-03.2).
- **Empresa** — Cliente do sistema (armazém, trading ou indústria). Cada usuário pertence a uma única empresa, e os dados de uma empresa não são visíveis às demais.
- **Documento** — Arquivo (PDF ou imagem) anexado a um fornecedor, propriedade, lote ou venda (RF-04.1).
- **Usuário** — Pessoa que acessa o sistema, vinculada a uma única empresa e a um perfil. Com inicial minúscula ("usuário"), o termo designa qualquer pessoa que acessa o sistema; "Usuário" com inicial maiúscula é um dos dois perfis (RF-06.3).
- **Perfil** — Conjunto de permissões de um usuário. Há dois perfis: Administrador e Usuário (RF-06.3).
- **Inativação** — Marcação de um registro (fornecedor, propriedade, lote, unidade de armazenagem, comprador ou usuário) como inativo. O registro inativo deixa de aparecer em novos cadastros e permanece no histórico (RN-03).

## 2. Requisitos Funcionais

O que o sistema deve fazer — as funcionalidades que ele deve oferecer.

| ID | Descrição | Categoria | Prioridade | Depende de |
|---|---|---|---|---|
| RF-01.1 | O sistema deve permitir cadastrar, consultar, editar e inativar fornecedores. Cada fornecedor tem nome, CPF/CNPJ e contato. | Cadastro e território | Must | RF-06.4 |
| RF-01.2 | O sistema deve permitir cadastrar, consultar, editar e inativar as propriedades de cada fornecedor. Cada fornecedor tem uma ou mais propriedades. Cada propriedade tem nome, município/UF, área em hectares, cultura e localização geográfica (ponto ou polígono). | Cadastro e território | Must | RF-01.1 |
| RF-01.3 | O sistema deve exibir a localização cadastrada nas telas de detalhe de fornecedor e de propriedade. | Cadastro e território | Should | RF-01.2 |
| RF-02.1 | O sistema deve permitir cadastrar, consultar, editar e inativar lotes de entrada. Cada lote tem identificação, massa em kg, cultura, data de entrada, uma ou mais propriedades de origem e parâmetros de qualidade configuráveis pelo usuário. | Rastreabilidade | Must | RF-01.2 |
| RF-02.2 | O sistema deve manter o saldo disponível de cada lote, recalculado a cada alteração de massa, saída ou baixa, e exibir o saldo na consulta do lote. | Rastreabilidade | Must | RF-02.1 |
| RF-02.3 | O sistema deve permitir ao usuário dar baixa em um lote quando o lote chega ao destino final. | Rastreabilidade | Should | RF-02.2 |
| RF-02.4 | O sistema deve permitir cadastrar, consultar, editar e inativar as unidades de armazenagem da empresa (armazém e seus silos, células ou tanques). Cada unidade tem capacidade em kg e culturas aceitas. O sistema deve permitir associar lotes às unidades e exibir o saldo ocupado de cada unidade. | Rastreabilidade | Should | RF-02.1 |
| RF-03.1 | O sistema deve permitir cadastrar, consultar, editar e inativar compradores. Cada comprador tem nome, CPF/CNPJ e contato. | Compras e vendas | Should | RF-06.4 |
| RF-03.2 | O sistema deve permitir registrar a venda de um lote a um comprador, com data da venda, massa e documento fiscal, e consultar as vendas registradas. | Compras e vendas | Should | RF-02.3, RF-03.1, RF-04.1 |
| RF-03.3 | O sistema deve exibir, no detalhe de cada fornecedor, o histórico de compras da empresa: os lotes que a empresa recebeu do fornecedor, com data de entrada, cultura, massa e propriedade de origem. | Compras e vendas | Could | RF-02.1 |
| RF-04.1 | O sistema deve permitir ao usuário anexar documentos (PDF ou imagem) a fornecedores, propriedades, lotes e vendas, informando o tipo do documento. O sistema deve registrar a data e o usuário do envio. | Documentos | Should | RF-01.1, RF-01.2, RF-02.1 |
| RF-04.2 | O sistema deve permitir consultar, filtrar por tipo, entidade e período, e baixar os documentos anexados. | Documentos | Should | RF-04.1 |
| RF-05.1 | O sistema deve exibir fornecedores e propriedades em mapa interativo. | Visualização | Should | RF-01.2 |
| RF-06.1 | O sistema deve permitir à equipe técnica cadastrar empresas clientes e o primeiro Administrador de cada uma. | Administração e acesso | Must | — |
| RF-06.2 | O sistema deve permitir ao Administrador cadastrar, editar e inativar os usuários da empresa do Administrador. Cada usuário tem nome, e-mail e perfil. | Administração e acesso | Must | RF-06.1 |
| RF-06.3 | O sistema deve oferecer dois perfis. O perfil Administrador acessa todas as funcionalidades, inclusive a gestão de usuários. O perfil Usuário acessa todas as funcionalidades, exceto a gestão de usuários. | Administração e acesso | Must | RF-06.2 |
| RF-06.4 | O sistema deve exigir login com e-mail e senha para acesso a qualquer funcionalidade e deve permitir ao usuário encerrar a sessão. | Administração e acesso | Must | RF-06.2 |

## 3. Requisitos Não Funcionais

Restrições e condições de qualidade sobre os requisitos funcionais — segurança, interoperabilidade, integridade, usabilidade, entre outras.

| ID | Descrição | Categoria | Prioridade | Depende de |
|---|---|---|---|---|
| RNF-01 | O sistema deve armazenar senhas somente como hash com salt (bcrypt ou Argon2). | Segurança | Must | RF-06.4 |
| RNF-02 | O sistema deve isolar os dados de cada empresa. Um usuário acessa somente os dados da empresa a que pertence. O servidor determina a empresa a partir do usuário autenticado, inclusive em mapas e arquivos. | Segurança | Must | RF-06.1, RF-06.4 |
| RNF-03 | O sistema deve expor API REST documentada em OpenAPI, usada também pela interface web. | Interoperabilidade | Should | — |
| RNF-04 | O sistema deve armazenar massas em quilogramas inteiros, sem arredondar nos cálculos de saldo. A interface pode exibir as massas em toneladas. | Integridade | Must | RF-02.1 |
| RNF-05 | A interface deve estar em português do Brasil. | Usabilidade | Should | — |

## 4. Regras de Negócio

Políticas, normas e condições estabelecidas pela empresa que devem ser respeitadas na execução das funcionalidades.

| ID | Descrição | Prioridade | Depende de |
|---|---|---|---|
| RN-01 | Uma saída de lote (venda ou baixa) não pode ter massa maior que o saldo disponível do lote, para que a mesma massa não seja contabilizada duas vezes. | Must | RF-02.2 |
| RN-02 | Todo lote de entrada deve ter ao menos uma propriedade de origem. | Must | RF-02.1 |
| RN-03 | O sistema deve inativar, em vez de excluir, um fornecedor, propriedade, lote, unidade de armazenagem, comprador ou usuário vinculado a outro registro. O registro inativo permanece no histórico. | Must | RF-01.1 |
| RN-04 | O sistema só permite editar a massa registrada de um lote enquanto o lote não tiver saída (venda ou baixa). | Must | RF-02.1, RF-02.2 |
| RN-05 | A massa dos lotes associados a uma unidade de armazenagem não pode exceder a capacidade da unidade [a confirmar: a ocupação conta a massa registrada ou o saldo disponível dos lotes?]. O sistema só associa a uma unidade os lotes de cultura aceita por ela. | Should | RF-02.4 |
| RN-06 | O sistema só conclui a venda de um lote com o documento fiscal anexado à venda. | Should | RF-03.2, RF-04.1 |

## 5. Requisitos Suplementares

Exigências que não descrevem uma função nem a qualidade de uma função — legais, de documentação, de manutenção/suporte, de instalação ou de internacionalização.

Nenhum nesta versão. Os requisitos suplementares da v3 (RS-01 a RS-04, LGPD e residência de dados) estão fora do escopo (Apêndice D).

## Apêndice A — Grafos de dependências

A gerar em etapa posterior, junto com os demais diagramas (casos de uso e classes). A coluna "Depende de" das tabelas e o campo `depende_de` do YAML já trazem todas as dependências.

## Apêndice B — Como usar com agentes

- A fonte estruturada é `requisitos.yaml` (nesta pasta): cada requisito tem `id`, `tipo`, `prioridade` (MoSCoW), `depende_de` e `requerido_por` (relação inversa).
- Atores e entidades estão em `mini_mundo`; definições de termos em `glossario`; o que ficou fora, em `fora_do_escopo`; a correspondência com a v3, em `mapeamento_v3`.
- Para diagramas (casos de uso, classes, sequência), derive atores e entidades de `mini_mundo` e as funções de `requisitos` com `tipo: funcional`.
- Para planejar entregas, ordene por `prioridade` (Must, Should, Could); nenhum requisito depende de outro de prioridade inferior.
- Requisitos funcionais têm `categoria` (área funcional) e `resumo` (frase curta); `grupo` é o prefixo do ID.
- As decisões de arquitetura estão em `docs/adr/` (aplicabilidade à v4 indicada em cada ADR).

## Apêndice C — Alterações em relação à versão 3.0

- Escopo: a v4 contém os requisitos do estágio Demo da v3 que não tratam de conformidade socioambiental, mais o CRUD de apoio: compradores, vendas, saldo e baixa de lotes, unidades de armazenagem e consulta de documentos.
- Prioridade: o MoSCoW (Must, Should, Could, Won't) substitui os estágios Demo, Piloto e Pós-piloto.
- Renumeração: os grupos mudaram (RF-01 Cadastro e território, RF-02 Rastreabilidade, RF-03 Compras e vendas, RF-04 Documentos, RF-05 Visualização, RF-06 Administração e acesso). A tabela de correspondência está abaixo.
- CRUD: RF-01.1, RF-01.2, RF-02.1, RF-02.4 e RF-03.1 passam a prever consulta, edição e inativação.
- Saldo: RF-02.2 não depende mais de misturas e transformações. RF-02.4 inclui a associação de lotes às unidades de armazenagem. RF-03.2 inclui a consulta das vendas.
- Sem conformidade: RF-03.3 e RF-05.1 perdem o status de conformidade e os lotes em trânsito. RN-01 e RN-02 (antes RN-01 e RN-04 da v3) perdem as referências a misturas e ao bloqueio por conformidade.
- Prioridade alterada: RF-04.2 (consulta de documentos) passa de Piloto para Should.
- Novas regras: RN-03 (inativar em vez de excluir registros vinculados), RN-04 (massa do lote editável só sem saída), RN-05 (capacidade e cultura aceita na armazenagem) e RN-06 (venda exige documento fiscal).
- Removido o conceito de Produto e de tipo de processo (RF-05.11 da v3): a cultura é atributo do lote, da propriedade e da unidade de armazenagem.
- Glossário: reduzido aos termos da v4, com os novos termos Cultura, Lote, Saldo disponível, Baixa, Comprador, Venda, Documento, Usuário, Perfil e Inativação.
- Perfis: Administrador e Usuário (RF-06.3). Os perfis específicos da v3 saíram do escopo.
- Linguagem: revisão de ambiguidades (sujeito explícito, uma proposição por frase, termos únicos como "inativar" e "registro", datas em ISO 8601).
- Diagramas: o Apêndice A (grafos de dependências) e os demais diagramas serão gerados em etapa posterior.
- ADRs: os ADR-002, 003, 005, 006 e 008 não se aplicam à v4; os ADR-001, 004 e 007 seguem válidos (ver docs/adr/README.md).

### Correspondência de IDs (v3 → v4)

| ID na v3 | ID na v4 | Prioridade |
|---|---|---|
| RF-01.1 | RF-01.1 | Must |
| RF-01.2 | RF-01.2 | Must |
| RF-01.3 | RF-01.3 | Should |
| RF-05.1 | RF-02.1 | Must |
| RF-05.3 | RF-02.2 | Must |
| RF-05.4 | RF-02.3 | Should |
| RF-05.9 | RF-02.4 | Should |
| RF-13.1 | RF-03.1 | Should |
| RF-13.2 | RF-03.2 | Should |
| RF-13.3 | RF-03.3 | Could |
| RF-12.1 | RF-04.1 | Should |
| RF-12.2 | RF-04.2 | Should |
| RF-10.1 | RF-05.1 | Should |
| RF-14.8 | RF-06.1 | Must |
| RF-14.1 | RF-06.2 | Must |
| RF-14.3 | RF-06.3 | Must |
| RF-14.4 | RF-06.4 | Must |
| RNF-08 | RNF-01 | Must |
| RNF-18 | RNF-02 | Must |
| RNF-13 | RNF-03 | Should |
| RNF-19 | RNF-04 | Must |
| RNF-15.2 | RNF-05 | Should |
| RN-01 | RN-01 | Must |
| RN-04 | RN-02 | Must |

Sem correspondente na v3 (novos na v4): RN-03, RN-04, RN-05, RN-06.

## Apêndice D — Fora do escopo da v4 (Won't have)

Requisitos da v3 que não entram nesta versão. Nenhum deles é dependência de um requisito da v4.

| Tema | Requisitos da v3 | Motivo |
|---|---|---|
| Conformidade socioambiental | RF-01.4, RF-03.1, RF-03.2, RF-04.1, RF-04.2, RF-06.1, RF-06.2, RF-07.1, RF-07.2, RF-07.3, RF-07.4, RF-07.5, RF-08.1, RF-08.2, RF-08.3, RN-05, RN-06, RN-07, RN-08, RN-10, RN-14, RN-16, RN-17, RN-18, RN-19, RN-22, RNF-03, RNF-12, RNF-17, RNF-20, RNF-21, RNF-22 | Critérios, status por critério, CAR, perfil de validação, grupo econômico e dados de referência: tema retirado do produto. |
| Satélite, painéis e filtros por conformidade | RF-09.1, RF-09.2, RF-10.2, RF-10.3, RF-11.1, RF-11.2, RF-11.3, RNF-01, RNF-02, RNF-07.1, RNF-07.2 | Dependem de status de conformidade ou de fontes externas; filtros e busca do mapa ficam para depois do MVP. |
| Rastreabilidade avançada e passaporte digital | RF-05.2, RF-05.5, RF-05.6, RF-05.7, RF-05.8, RF-05.10, RF-05.11, RN-02, RN-03, RN-12, RN-13, RN-20, RN-21, RN-23, RNF-11 | Misturas, transformações, participação de origem, transferências, recebimento, passaporte encadeado por hash e regras associadas. |
| Integração com ERP | RF-15.1, RF-15.2, RF-15.3, RN-24, RN-25, RNF-23 | Sistema opera de forma independente na demonstração. |
| Cadastros e documentos avançados | RF-01.5, RF-02.1, RF-02.2, RF-12.3, RF-13.4, RF-13.5, RN-09, RN-11 | Áreas, importação de geometrias, versões de documentos, históricos de vendas e exportação, alertas de sobreposição e de produtividade. |
| Acesso, auditoria e segurança avançados | RF-14.2, RF-14.5, RF-14.6, RF-14.7, RNF-09, RNF-10.1, RNF-10.2 | Perfis específicos, redefinição de senha, 2FA e trilha de auditoria; o MVP usa dois perfis e login simples. |
| Legal e requisitos de operação | RS-01, RS-02, RS-03, RS-04, RNF-04, RNF-05, RNF-06, RNF-14, RNF-15.1, RNF-15.3, RNF-16.1, RNF-16.2 | LGPD, residência de dados, escala, disponibilidade, backup, responsividade, compatibilidade de navegadores, logs e métricas: tratados na evolução para produto. |
