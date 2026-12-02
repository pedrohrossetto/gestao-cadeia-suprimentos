# Diagramas da v4

Diagramas UML derivados de [`../requisitos.md`](../requisitos.md) (v4.1), em PlantUML. Cada `.puml` gera um `.png` na mesma pasta:

```
plantuml -tpng docs/v4/diagrams/plantuml/*.puml docs/v4/casos-de-uso/plantuml/*.puml
```

## Diagramas de classes

Cada diagrama tem três versões de prioridade crescente. A versão 1 tem só Must; a 2 acrescenta Should; a 3 acrescenta Could. Nas versões 2 e 3, as classes novas têm borda grossa.

As três versões de cada tipo funcionam como uma só imagem que se revela aos poucos: os PNGs têm a mesma resolução (conceitual 1938×1055; domínio 2768×2914), cada classe ocupa a mesma posição e tamanho em todas as versões, e a legenda e as notas ficam no mesmo lugar. Para isso, todas as versões usam o layout da versão 3:

- As classes Should e Could levam as tags `$should` e `$could`. A versão 1 oculta as duas tags e a versão 2 oculta só `$could`, com `hide $tag`. O `hide` reserva o espaço da classe e oculta também as ligações dela.
- Os métodos, valores de enum e linhas de nota de camada superior são escritos com `$m(camada, cor, "texto")`. Nas versões em que ainda não valem, o texto sai na cor do fundo, para a caixa manter o tamanho.
- Por isso os arquivos-base não usam `!if` para incluir ou excluir classes. Uma classe nova precisa ser declarada com a tag da sua camada.

| Versão | Conceitual | Domínio |
|---|---|---|
| 1 — Must | [png](plantuml/classes-conceitual-1-must.png) | [png](plantuml/classes-dominio-1-must.png) |
| 2 — Must + Should | [png](plantuml/classes-conceitual-2-should.png) | [png](plantuml/classes-dominio-2-should.png) |
| 3 — Must + Should + Could | [png](plantuml/classes-conceitual-3-could.png) | [png](plantuml/classes-dominio-3-could.png) |

- **Fonte única por diagrama:** o conteúdo fica em `classes-conceitual.iuml` e `classes-dominio.iuml`; os arquivos `-1-must`, `-2-should` e `-3-could` só definem `$NIVEL` e incluem a fonte. O estilo comum (cores, linhas, destaque) fica em `_estilo.iuml`.
- **Linhas:** ortogonais (`linetype ortho`).
- **Leitura:** toda associação é lida da esquerda para a direita. A classe à esquerda é o sujeito do verbo, e o rótulo termina em ▶.
- **Cores:** uma cor por categoria dos requisitos (Administração e acesso, Cadastro e território, Rastreabilidade, Compras e vendas, Documentos), mais Misturas e transformações e Eventos.
- **Conceitual:** só os conceitos do mini-mundo, com atributos essenciais e sem decisões de software.
- **Domínio:** MVC (ADR-001), com os pacotes Controller (rotas da API), View (esquemas JSON/OpenAPI, que aparecem como tipo de retorno dos controllers) e Model (fábrica, entidades, eventos). Não há camada de serviços: cada controller coordena a operação e as regras ficam nas entidades, como `Lote.aplicar` (RN-01, RN-04) e `UnidadeArmazenagem.comporta` (RN-05). `LoteFactory` cria todo lote. O estado do lote só muda por `Lote.aplicar(EventoLote)`, e o `PublicadorEventos` avisa os assinantes, como `AtualizadorOcupacao`. Repositórios SQL ficaram de fora, e o isolamento por empresa é feito por schema (ADR-004).

## Diagrama de casos de uso

[`../casos-de-uso/plantuml/casos-de-uso.png`](../casos-de-uso/plantuml/casos-de-uso.png): atores Usuário e Administrador. O Administrador herda os casos do Usuário.

| Caso de uso | Ator | Prioridade | Include / extend |
|---|---|---|---|
| [UC01 Registrar lote de entrada](../casos-de-uso/uc01-registrar-lote-de-entrada.md) | Usuário | Must | include Selecionar propriedades de origem; extend Armazenar lote em unidade |
| [UC02 Vender lote](../casos-de-uso/uc02-vender-lote.md) | Usuário | Should | include Verificar saldo disponível e Anexar documento fiscal; extend Cadastrar comprador |
| [UC03 Cadastrar usuário da empresa](../casos-de-uso/uc03-cadastrar-usuario-da-empresa.md) | Administrador | Must | — |

## Diagrama de máquina de estados

[`plantuml/maquina-estados-lote.png`](plantuml/maquina-estados-lote.png): ciclo de vida do lote, em versão simplificada. O lote nasce **Ativo** ao ser registrado, com ao menos uma propriedade de origem (RN-02). Dentro de Ativo, ele começa **Sem saída**, com a massa editável, e passa a **Com saída parcial** na primeira venda ou baixa menor que o saldo; a partir daí a massa fica bloqueada (RN-04). O lote termina **Baixado** (venda ou baixa da massa total) ou **Consumido** (massa total usada em mistura ou transformação, camada Could). A inativação (RN-03) não aparece como estado. Cada transição corresponde a um tipo de `EventoLote` do diagrama de domínio. A unidade de armazenagem é tratada como atributo do lote, e não como estado. Este diagrama usa linhas curvas, porque com linhas ortogonais os rótulos das transições ficavam ambíguos.

## Desvio em relação à v4 escrita

Misturas e transformações estão no Apêndice D da v4 (Won't). Nos diagramas, elas entram como camada **Could** (classes `Processo`, `Mistura`, `Transformacao`, `Consumo` e os eventos `LOTE_CONSUMIDO` e `LOTE_GERADO_POR_PROCESSO`). Assim a máquina de estados tem o estado Consumido, e a versão 3 dos diagramas de classes tem conteúdo próprio: na v4 escrita, o único Could é o RF-03.3, uma consulta que não cria classe. Os requisitos precisam ser atualizados para refletir essa decisão.

## Pontos em aberto encontrados

- RN-05: a ocupação da unidade conta a massa registrada ou o saldo dos lotes? (já marcado na v4). Os diagramas usam o saldo: o lote libera a unidade ao ser baixado ou consumido.
- Unicidade da identificação do lote na empresa (UC01).
- Senha inicial e unicidade global do e-mail do usuário (UC03).
