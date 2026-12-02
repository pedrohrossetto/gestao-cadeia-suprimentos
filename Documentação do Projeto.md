# Documentação do Projeto — Gestão de Cadeia de Suprimentos

**Disciplina:** Análise e Projeto de Sistemas (APS) — Bacharelado em Ciência da Computação
**Aluno:** Pedro Henrique Carteli Rossetto
**Versão da especificação:** v4.1 — MVP de demonstração (2026-12-01)

[← Voltar ao README](README.md)

## Sumário

1. [Visão geral do sistema](#1-visão-geral-do-sistema)
2. [Requisitos](#2-requisitos)
3. [Casos de uso](#3-casos-de-uso)
4. [Diagramas](#4-diagramas)
5. [Decisões de arquitetura](#5-decisões-de-arquitetura)
6. [Protótipo](#6-protótipo)
7. [Considerações finais](#7-considerações-finais)
8. [Referências](#8-referências)

## 1. Visão geral do sistema

### 1.1 Mini-mundo

O sistema atua na cadeia de suprimentos agrícola de grãos. Produtores rurais (fornecedores) entregam a produção de suas propriedades a armazéns, tradings e indústrias. Essas empresas registram a produção em lotes, armazenam os lotes e vendem os lotes a compradores.

Uma mesma instalação do sistema atende várias empresas clientes. Os dados de cada empresa ficam isolados dos dados das demais.

A v4 descreve o MVP de demonstração. O MVP oferece cadastro, consulta, edição e inativação (CRUD) das entidades da cadeia e o acompanhamento do saldo dos lotes. Conformidade socioambiental, passaporte digital, misturas e transformações e integração com ERP ficaram fora do escopo da v4 (ver [Apêndice D dos requisitos](docs/v4/requisitos.md#apêndice-d--fora-do-escopo-da-v4-wont-have)).

### 1.2 Propósito

Permitir cadastrar e consultar fornecedores, propriedades, lotes, unidades de armazenagem, compradores e vendas de uma ou mais empresas clientes, acompanhar o saldo e a origem de cada lote e anexar documentos. O sistema reúne o registro da cadeia em uma única base de dados consultável.

### 1.3 Atores

| Ator | Responsabilidade |
|---|---|
| Usuário | Acessa todas as funcionalidades, exceto a gestão de usuários. |
| Administrador | Acessa todas as funcionalidades, inclusive a gestão de usuários da própria empresa. Herda os casos de uso do Usuário. |
| Equipe técnica | Cadastra as empresas clientes e o primeiro Administrador de cada empresa (RF-06.1). |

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
- **Usuário / Perfil** — Pessoa que acessa o sistema, vinculada a uma única empresa e a um de dois perfis: Administrador ou Usuário (RF-06.3).
- **Inativação** — Marcação de um registro como inativo. O registro inativo deixa de aparecer em novos cadastros e permanece no histórico (RN-03).

## 2. Requisitos

O documento completo está em [`docs/v4/requisitos.docx`](docs/v4/requisitos.docx), no modelo fornecido pelo professor, com as mesmas informações em Markdown ([`requisitos.md`](docs/v4/requisitos.md)) e em YAML estruturado ([`requisitos.yaml`](docs/v4/requisitos.yaml)). O YAML é a fonte; o Markdown e o DOCX são gerados a partir dele.

A prioridade segue o método **MoSCoW**: Must (essencial), Should (importante), Could (desejável) e Won't (fora do escopo). Um requisito nunca depende de outro de prioridade inferior.

| Tipo | Must | Should | Could | Total |
|---|---|---|---|---|
| Requisitos funcionais | 8 | 8 | 1 | 17 |
| Requisitos não funcionais | 3 | 2 | — | 5 |
| Regras de negócio | 4 | 2 | — | 6 |
| Requisitos suplementares | — | — | — | 0 |

### 2.1 Requisitos funcionais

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

### 2.2 Requisitos não funcionais

| ID | Descrição | Categoria | Prioridade | Depende de |
|---|---|---|---|---|
| RNF-01 | O sistema deve armazenar senhas somente como hash com salt (bcrypt ou Argon2). | Segurança | Must | RF-06.4 |
| RNF-02 | O sistema deve isolar os dados de cada empresa. Um usuário acessa somente os dados da empresa a que pertence. O servidor determina a empresa a partir do usuário autenticado, inclusive em mapas e arquivos. | Segurança | Must | RF-06.1, RF-06.4 |
| RNF-03 | O sistema deve expor API REST documentada em OpenAPI, usada também pela interface web. | Interoperabilidade | Should | — |
| RNF-04 | O sistema deve armazenar massas em quilogramas inteiros, sem arredondar nos cálculos de saldo. A interface pode exibir as massas em toneladas. | Integridade | Must | RF-02.1 |
| RNF-05 | A interface deve estar em português do Brasil. | Usabilidade | Should | — |

### 2.3 Regras de negócio

| ID | Descrição | Prioridade | Depende de |
|---|---|---|---|
| RN-01 | Uma saída de lote (venda ou baixa) não pode ter massa maior que o saldo disponível do lote, para que a mesma massa não seja contabilizada duas vezes. | Must | RF-02.2 |
| RN-02 | Todo lote de entrada deve ter ao menos uma propriedade de origem. | Must | RF-02.1 |
| RN-03 | O sistema deve inativar, em vez de excluir, um fornecedor, propriedade, lote, unidade de armazenagem, comprador ou usuário vinculado a outro registro. O registro inativo permanece no histórico. | Must | RF-01.1 |
| RN-04 | O sistema só permite editar a massa registrada de um lote enquanto o lote não tiver saída (venda ou baixa). | Must | RF-02.1, RF-02.2 |
| RN-05 | A massa dos lotes associados a uma unidade de armazenagem não pode exceder a capacidade da unidade. O sistema só associa a uma unidade os lotes de cultura aceita por ela. | Should | RF-02.4 |
| RN-06 | O sistema só conclui a venda de um lote com o documento fiscal anexado à venda. | Should | RF-03.2, RF-04.1 |

### 2.4 Requisitos suplementares

Nenhum na v4. Os requisitos suplementares da v3 (LGPD e residência de dados) ficaram fora do escopo do MVP.

### 2.5 Evolução dos requisitos

| Versão | Data | Conteúdo |
|---|---|---|
| [v1](docs/v1/) | 2026-11-06 | Primeira versão, com prioridade MoSCoW e casos de uso preliminares. |
| [v2](docs/v2/) | 2026-11-19 | Requisitos simplificados, divididos em estágios Demo, Piloto e Pós-piloto; diagramas de classes. |
| [v3](docs/v3/) | 2026-11-25 | Incorpora os ADRs; conformidade socioambiental por critério, passaporte digital, misturas e integração com ERP. |
| [v4](docs/v4/) | 2026-12-01 | **Vigente.** Reduz o escopo a um MVP de demonstração, sem conformidade socioambiental, e volta ao MoSCoW. |

A correspondência de IDs entre a v3 e a v4 está no [Apêndice C](docs/v4/requisitos.md#apêndice-c--alterações-em-relação-à-versão-30); o que ficou fora, no [Apêndice D](docs/v4/requisitos.md#apêndice-d--fora-do-escopo-da-v4-wont-have).

## 3. Casos de uso

### 3.1 Diagrama de casos de uso

![Diagrama de casos de uso da v4](docs/v4/casos-de-uso/plantuml/casos-de-uso.png)

Fonte: [`casos-de-uso.puml`](docs/v4/casos-de-uso/plantuml/casos-de-uso.puml). O Administrador herda os casos de uso do Usuário.

### 3.2 Especificações

| Caso de uso | Ator | Prioridade | Requisitos | Include / extend |
|---|---|---|---|---|
| [UC01 — Registrar lote de entrada](docs/v4/casos-de-uso/uc01-registrar-lote-de-entrada.md) | Usuário | Must | RF-02.1, RF-02.2, RF-01.2, RF-02.4 | «include» Selecionar propriedades de origem; «extend» Armazenar lote em unidade |
| [UC02 — Vender lote](docs/v4/casos-de-uso/uc02-vender-lote.md) | Usuário | Should | RF-03.1, RF-03.2, RF-02.2, RF-02.3, RF-04.1 | «include» Verificar saldo disponível e Anexar documento fiscal; «extend» Cadastrar comprador |
| [UC03 — Cadastrar usuário da empresa](docs/v4/casos-de-uso/uc03-cadastrar-usuario-da-empresa.md) | Administrador | Must | RF-06.2, RF-06.3, RF-06.4 | — |

Cada especificação traz objetivo, pré-condições, fluxo principal, fluxos alternativos, fluxos de exceção e pós-condições, com referência aos requisitos e às regras de negócio aplicadas em cada passo.

**UC01 — Registrar lote de entrada.** O Usuário informa identificação, cultura, massa em kg, data de entrada e parâmetros de qualidade, e seleciona uma ou mais propriedades de origem. O sistema valida a massa (RNF-04) e a origem (RN-02), cria o lote e o evento `LOTE_REGISTRADO` na mesma transação, e o saldo disponível passa a ser igual à massa registrada. Opcionalmente, o lote é armazenado em uma unidade que aceite a cultura e tenha capacidade livre (RN-05).

**UC02 — Vender lote.** O Usuário escolhe o comprador, informa a data e a massa vendida e anexa o documento fiscal. O sistema recusa massa maior que o saldo (RN-01) e venda sem documento fiscal (RN-06). A venda reduz o saldo do lote; se o saldo chega a zero, o lote passa a **Baixado** e libera a unidade de armazenagem.

**UC03 — Cadastrar usuário da empresa.** O Administrador informa nome, e-mail, perfil e senha inicial. O sistema recusa e-mail já usado por usuário ativo, grava a senha só como hash com salt (RNF-01) e vincula o usuário à empresa da sessão do Administrador (RNF-02).

## 4. Diagramas

Todos os diagramas foram feitos em PlantUML. Os arquivos `.puml` e os `.png` gerados estão em [`docs/v4/diagrams/plantuml/`](docs/v4/diagrams/plantuml/), e as convenções de leitura (cores por categoria, associações lidas da esquerda para a direita, camadas Must/Should/Could) estão em [`docs/v4/diagrams/README.md`](docs/v4/diagrams/README.md).

Cada diagrama de classes tem três versões que se revelam aos poucos, com as classes nas mesmas posições: a versão 1 tem só Must, a 2 acrescenta Should e a 3 acrescenta Could. As classes novas de cada versão têm borda grossa.

### 4.1 Diagrama de classes conceitual

Conceitos do mini-mundo, com atributos essenciais e sem decisões de software. Versão 2 (Must + Should), que corresponde ao escopo escrito da v4:

![Diagrama de classes conceitual — v4 — Must + Should](docs/v4/diagrams/plantuml/classes-conceitual-2-should.png)

Outras versões: [1 — Must](docs/v4/diagrams/plantuml/classes-conceitual-1-must.png) · [3 — Must + Should + Could](docs/v4/diagrams/plantuml/classes-conceitual-3-could.png)

### 4.2 Diagrama de classes de domínio

Projeto em MVC (ADR-001), com os pacotes Controller (rotas da API), View (esquemas JSON/OpenAPI) e Model (fábrica, entidades e eventos). Não há camada de serviços: cada controller coordena a operação e as regras de negócio ficam nas entidades, como `Lote.aplicar` (RN-01, RN-04) e `UnidadeArmazenagem.comporta` (RN-05). `LoteFactory` cria todo lote. O estado do lote só muda por `Lote.aplicar(EventoLote)`, e o `PublicadorEventos` avisa os assinantes, como `AtualizadorOcupacao`. O isolamento por empresa é feito por schema do banco (ADR-004), por isso não aparece como atributo das entidades.

![Diagrama de classes de domínio — v4 — Must + Should](docs/v4/diagrams/plantuml/classes-dominio-2-should.png)

Outras versões: [1 — Must](docs/v4/diagrams/plantuml/classes-dominio-1-must.png) · [3 — Must + Should + Could](docs/v4/diagrams/plantuml/classes-dominio-3-could.png)

### 4.3 Diagrama de máquina de estados do lote

O lote nasce **Ativo** ao ser registrado, com ao menos uma propriedade de origem (RN-02). Dentro de Ativo, ele começa **Sem saída**, com a massa editável, e passa a **Com saída parcial** na primeira venda ou baixa menor que o saldo; a partir daí a massa fica bloqueada (RN-04). O lote termina **Baixado** (venda ou baixa da massa total) ou **Consumido** (massa total usada em mistura ou transformação, camada Could). A inativação (RN-03) não aparece como estado. Cada transição corresponde a um tipo de `EventoLote` do diagrama de domínio. A unidade de armazenagem é tratada como atributo do lote, e não como estado.

![Diagrama de máquina de estados do lote](docs/v4/diagrams/plantuml/maquina-estados-lote.png)

### 4.4 Desvio em relação aos requisitos escritos

Misturas e transformações estão no Apêndice D da v4 (Won't). Nos diagramas, elas entram como camada **Could** (classes `Processo`, `Mistura`, `Transformacao`, `Consumo` e os eventos `LOTE_CONSUMIDO` e `LOTE_GERADO_POR_PROCESSO`), para que a máquina de estados mostre o estado **Consumido** e a versão 3 dos diagramas tenha conteúdo próprio. Os requisitos ainda precisam ser atualizados para refletir essa decisão.

## 5. Decisões de arquitetura

As decisões de arquitetura foram registradas como ADRs (Architecture Decision Records) em [`docs/adr/`](docs/adr/). Elas foram escritas para a v3; a tabela indica quais continuam válidas no MVP da v4.

| ADR | Decisão | Na v4 |
|---|---|---|
| [001](docs/adr/0001-estilo-arquitetural.md) | Monólito modular com MVC no backend (FastAPI, psycopg e SQL PostGIS, sem ORM) e SPA consumindo API OpenAPI | Aplica-se |
| [002](docs/adr/0002-eventos-outbox.md) | Arquitetura orientada a eventos com outbox transacional no PostgreSQL | Não se aplica |
| [003](docs/adr/0003-conformidade-por-participacao.md) | Conformidade do lote por participação de origem × status | Não se aplica |
| [004](docs/adr/0004-multiempresa.md) | Multiempresa com schema e papel de banco por empresa | Aplica-se |
| [005](docs/adr/0005-passaporte-cadeia-de-hash.md) | Passaporte digital por etapa, encadeado por hash (RFC 8785) | Não se aplica |
| [006](docs/adr/0006-dados-de-referencia.md) | Dados de referência públicos compartilhados e versionados por data | Não se aplica |
| [007](docs/adr/0007-implantacao-gcp.md) | Implantação no Google Cloud (Cloud Run, Cloud SQL com PostGIS, Cloud Storage) | Aplica-se |
| [008](docs/adr/0008-papel-em-relacao-ao-erp.md) | O sistema complementa o ERP da empresa | Não se aplica |

## 6. Protótipo

<!-- TODO: incluir o protótipo de interface (link para o Figma ou capturas de tela em docs/v4/prototipo/). Telas sugeridas, derivadas dos casos de uso: login; lista e detalhe de lote com saldo disponível; formulário "Registrar lote de entrada" (UC01) com seleção de propriedades de origem e unidade de armazenagem; tela "Vender lote" (UC02) com anexo do documento fiscal; gestão de usuários (UC03); mapa de fornecedores e propriedades (RF-05.1). -->

_Em elaboração._

## 7. Considerações finais

A especificação passou por quatro versões. A v1 levantou o domínio de forma ampla; a v2 simplificou os requisitos e os dividiu em estágios; a v3 incorporou as decisões de arquitetura e detalhou a conformidade socioambiental, o passaporte digital por cadeia de hash e a integração com ERP. A v4 reduziu o escopo a um MVP de demonstração: manteve o núcleo de rastreabilidade (fornecedores, propriedades, lotes, saldo, armazenagem, vendas e documentos) e o isolamento por empresa, e deixou a conformidade socioambiental e o passaporte digital para a evolução do produto.

Essa redução tornou a especificação consistente de ponta a ponta: cada requisito tem prioridade MoSCoW e dependências explícitas, nenhum requisito depende de outro de prioridade inferior, os casos de uso citam os requisitos e as regras de negócio em cada passo, e os diagramas de classes e de estados são derivados diretamente dos requisitos. A divisão dos diagramas em camadas Must, Should e Could permite ver o que entra em cada incremento de entrega.

Pontos em aberto para a próxima versão:

- RN-05: a ocupação da unidade de armazenagem conta a massa registrada ou o saldo disponível dos lotes? Os diagramas usam o saldo.
- Unicidade da identificação do lote dentro da empresa (UC01).
- Senha inicial e troca de senha no primeiro acesso; unicidade global do e-mail do usuário (UC03).
- Atualizar os requisitos para incluir misturas e transformações como Could, como já fazem os diagramas.

## 8. Referências

<!-- TODO: acrescentar a bibliografia da disciplina usada no trabalho. -->

- INVERNISI, Mateus de Freitas. **Modelo de Documento de Especificação de Requisitos**. Análise e Projeto de Sistemas, 2026. Disponível em: [`docs/modelo-requisitos.docx`](docs/modelo-requisitos.docx).
- OBJECT MANAGEMENT GROUP. **OMG Unified Modeling Language (OMG UML), Version 2.5.1**. 2017. Disponível em: <https://www.omg.org/spec/UML/2.5.1>.
- PLANTUML. **PlantUML — Language Reference Guide**. Disponível em: <https://plantuml.com>.
- CLEGG, Dai; BARKER, Richard. **Case Method Fast-Track: A RAD Approach**. Addison-Wesley, 1994. (origem do método de priorização MoSCoW)
- NYGARD, Michael. **Documenting Architecture Decisions**. 2011. Disponível em: <https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions>.
- ISO. **ISO 8601-1:2019 — Date and time — Representations for information interchange**. Genebra: ISO, 2019.
- FASTAPI. **FastAPI documentation**. Disponível em: <https://fastapi.tiangolo.com>.
- POSTGIS. **PostGIS documentation**. Disponível em: <https://postgis.net/documentation>.
