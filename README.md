# Gestão de Cadeia de Suprimentos

**Disciplina:** Análise e Projeto de Sistemas (APS) — Bacharelado em Ciência da Computação
**Professor:** Mateus de Freitas Invernisi
**Período:** 2026/2
**Aluno:** Pedro Henrique Carteli Rossetto
**Trabalho:** Trabalho Final (individual)

## Descrição do sistema

Sistema web para registrar e acompanhar a cadeia de suprimentos agrícola de grãos, do produtor rural até o comprador. Armazéns, tradings e indústrias cadastram os produtores (fornecedores) e suas propriedades, registram em lotes os grãos recebidos, guardam os lotes em unidades de armazenagem e vendem os lotes a compradores. O sistema mantém a origem e o saldo disponível de cada lote ao longo desse caminho.

A versão vigente da especificação é a **v4**, um MVP de demonstração. Nela, o sistema:

- cadastra, consulta, edita e inativa fornecedores, propriedades (com localização em mapa), lotes, unidades de armazenagem, compradores e usuários;
- registra lotes de entrada com uma ou mais propriedades de origem e parâmetros de qualidade;
- mantém o saldo disponível de cada lote em quilogramas inteiros e impede saídas (venda ou baixa) maiores que o saldo;
- controla a ocupação das unidades de armazenagem pela capacidade e pelas culturas aceitas;
- registra vendas com o documento fiscal anexado e permite anexar e consultar documentos de fornecedores, propriedades, lotes e vendas;
- atende várias empresas clientes na mesma instalação, com os dados de cada empresa isolados, e oferece os perfis Administrador e Usuário.

Conformidade socioambiental, passaporte digital, misturas e transformações e integração com ERP, especificados na v3, ficaram para a evolução do produto.

## Diagrama de classes

Diagrama de classes conceitual da v4 (Must + Should), feito em PlantUML ([fonte](docs/v4/diagrams/plantuml/classes-conceitual.iuml)):

![Diagrama de classes conceitual da v4](docs/v4/diagrams/plantuml/classes-conceitual-2-should.png)

Diagrama de classes de domínio da v4 (MVC, Must + Should), com controllers, views, serviços, entidades e eventos de lote ([fonte](docs/v4/diagrams/plantuml/classes-dominio.iuml)):

![Diagrama de classes de domínio da v4](docs/v4/diagrams/plantuml/classes-dominio-2-should.png)

As versões Must, Must + Should e Must + Should + Could de cada diagrama estão em [`docs/v4/diagrams/`](docs/v4/diagrams/README.md).

## Documentação do projeto

📄 **[Documentação do Projeto](Documenta%C3%A7%C3%A3o%20do%20Projeto.md)** — requisitos, casos de uso, diagramas, decisões de arquitetura, protótipo, considerações finais e referências.

Os arquivos-fonte estão em [`docs/`](docs/), organizados por versão (ver [`docs/README.md`](docs/README.md)). O documento de requisitos da v4 no modelo do professor é [`docs/v4/requisitos.docx`](docs/v4/requisitos.docx).

## Conclusão / Aprendizado

<!-- Rascunho a partir do histórico do repositório: revisar e ajustar com a experiência pessoal. -->

- **Dificuldades enfrentadas:**
  - **Escopo grande demais.** A v3 cresceu até 59 requisitos funcionais, com conformidade socioambiental por critério, passaporte digital por cadeia de hash, misturas e transformações e integração com ERP. Esse escopo não cabia em um trabalho individual nem em uma demonstração.
  - **Requisitos ambíguos.** As primeiras versões tinham requisitos com mais de uma ação por frase, sujeito implícito e termos usados com mais de um sentido, o que dificultava testar e rastrear cada um.
  - **Manter requisitos, casos de uso e diagramas consistentes entre si** a cada mudança de versão.
  - **Mostrar a prioridade nos diagramas de classes** sem criar três diagramas diferentes e difíceis de comparar.
- **Como foram resolvidas:**
  - A v4 reduziu o escopo a um MVP de demonstração, priorizado por MoSCoW, com a regra de que nenhum requisito depende de outro de prioridade inferior. O que saiu ficou registrado no Apêndice D, com o motivo.
  - Os requisitos foram revisados para serem atômicos, claros e testáveis: um requisito por linha, sujeito explícito, termos únicos definidos no glossário e IDs com subitens (RF-02.1, RF-02.2).
  - O `requisitos.yaml` passou a ser a fonte única de cada versão, com dependências e relação inversa; o Markdown e o DOCX são gerados a partir dele. Cada versão fica em sua própria pasta, e versões antigas não são editadas.
  - Os diagramas de classes usam uma fonte única por diagrama, com camadas Must, Should e Could que aparecem aos poucos nas mesmas posições.
  - As decisões de arquitetura foram registradas em ADRs, com contexto, alternativas e consequências, e cada ADR indica se ainda se aplica à v4.
- **Principais aprendizados:**
  - Definir e cortar escopo cedo é parte da análise: um requisito fora do escopo, registrado com o motivo, vale mais que um requisito mal especificado.
  - Requisitos bem escritos facilitam todo o resto: os casos de uso citam requisitos e regras em cada passo, e as classes e estados saem diretamente do glossário e das regras de negócio.
  - A diferença entre o modelo conceitual (o mini-mundo) e o modelo de domínio (as decisões de software, como MVC, fábrica e eventos).
  - A máquina de estados revelou regras que os requisitos não deixavam claras, como o momento em que a massa do lote deixa de ser editável e quando a unidade de armazenagem é liberada.

## Declaração de uso de IA

- **Ferramenta e modelo:** Claude Code (Claude Sonnet 5.5 e Claude Opus 5.5, Anthropic).
- **Partes do trabalho:** criação do `README.md`, do `Documentação do Projeto.md` e do `.gitignore`; revisão e reescrita dos requisitos (atomicidade, clareza, testabilidade e consistência); geração dos `requisitos.docx` a partir do modelo do professor; discussão das alternativas de arquitetura e redação dos ADRs a partir das decisões tomadas; geração dos requisitos v3 e v4; redação das especificações de casos de uso; geração dos diagramas PlantUML (casos de uso, classes conceitual e de domínio, máquina de estados); e reorganização das pastas por versão. As decisões de escopo, de arquitetura e de regras de negócio foram tomadas por mim, e todo o conteúdo gerado foi revisado por mim.
- **Aprendizado com o uso:**
  <!-- Rascunho: revisar e ajustar com a experiência pessoal. -->
  - A IA acelera a escrita e a revisão, mas não decide o escopo: as perguntas sobre o que entra no MVP e quais regras de negócio valem precisaram de decisão minha.
  - Pedir à IA para revisar requisitos quanto a ambiguidade mostrou padrões que eu não percebia, como sujeito implícito e várias ações na mesma frase.
  - É preciso conferir o que a IA produz contra os outros artefatos: inconsistências entre requisitos, casos de uso e diagramas só apareceram na revisão cruzada.
  - Manter uma fonte estruturada (YAML) facilitou gerar e atualizar os demais formatos, tanto para mim quanto para a ferramenta.
