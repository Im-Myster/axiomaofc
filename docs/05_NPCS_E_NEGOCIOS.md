# 05 — NPCs, contratação e negócios próprios

## 1. Requisitos confirmados

O usuário quer que seja possível contratar NPCs futuramente e que os jogadores possam possuir outros negócios na cidade, não apenas a empresa principal.

O escopo recuperado também inclui a possibilidade de indivíduos comprarem ou criarem empresas, holdings e propriedades, individualmente ou em sociedade. Negócios podem se conectar em cadeias entre si e crescer por filiais ou franquias.

A contratação de NPCs e a expansão para negócios próprios fazem parte da evolução do mundo, não precisam estar disponíveis logo no início.

## 2. NPCs contratáveis

Um NPC contratado deve existir no mundo e participar do funcionamento do negócio. A contratação não pode ser somente um número que aumenta a produtividade.

### Fluxo de contratação

~~~mermaid
flowchart TD
    A["Conhecer ou encontrar NPC"] --> B["Avaliar perfil e função"]
    B --> C["Negociar contratação"]
    C --> D["Registrar vínculo de trabalho"]
    D --> E["Integrar NPC ao negócio"]
    E --> F["Acompanhar atividade e resultado"]
    F --> G["Renovar, alterar ou encerrar vínculo"]
~~~

### Detalhamento de implementação

O sistema deve permitir que a equipe de desenvolvimento represente, no mínimo:

- identificação do NPC e função desempenhada;
- vínculo com o negócio;
- remuneração e custos associados;
- tarefas atribuídas;
- disponibilidade e resultado do trabalho;
- alterações no vínculo ao longo do tempo.

Competências, personalidade, salários, rotinas, hierarquia e regras de desempenho precisam de especificação própria antes de serem tratados como valores fechados. A administração pode ser delegada a gerentes ou diretores, com permissões e limites financeiros definidos pelo proprietário.

## 3. Negócios além da empresa principal

Os jogadores podem possuir outros negócios na cidade. Cada negócio deve operar fisicamente e possuir horários, patrimônio, contas, receitas, despesas, contratos e obrigações próprias. O sistema deve separar:

- patrimônio pessoal;
- patrimônio de cada negócio;
- patrimônio da empresa principal;
- propriedades e participações empresariais;
- holdings, quando o jogador decidir estruturar empresas dessa forma;
- filiais e franquias;
- cadeias de fornecimento entre negócios próprios e terceiros.

O jogador pode comprar ou criar negócios. A cidade deve permitir que essas atividades coexistam com as demais empresas e instituições do mundo.

## 4. Ciclo de negócio

~~~mermaid
flowchart TD
    A["Escolher oportunidade"] --> B["Comprar ou criar negócio"]
    B --> C["Preparar propriedade e operação"]
    C --> D["Contratar e organizar pessoas"]
    D --> E["Operar o negócio"]
    E --> F["Acompanhar receitas e custos"]
    F --> G["Expandir, manter ou encerrar"]
~~~

Este ciclo é a estrutura de implementação. O catálogo de tipos de negócio, requisitos, licenças, valores e regras de mercado ainda precisa ser detalhado.

## 5. Mockup de gestão

~~~text
┌────────────────────── MEUS NEGÓCIOS ────────────────────────┐
│ Negócio selecionado: __________________________             │
│ Proprietário: jogador / sociedade / holding                 │
│ Propriedade: _________________________________              │
│                                                            │
│ Equipe:                                                     │
│ NPCs contratados: lista e vínculos                          │
│                                                            │
│ Operação:                                                   │
│ [Visão geral] [Equipe] [Atividades] [Financeiro]             │
│ [Propriedade] [Expansão]                                    │
└────────────────────────────────────────────────────────────┘
~~~

## 6. Integrações

- Finanças: receitas, custos, patrimônio e investimentos.
- Justiça: vínculos, contratos e disputas.
- Aprendizagem: conhecimento necessário para operar e administrar.
- Mundo físico: propriedade, instalações e objetos pertencentes ao negócio.
- Conquistas: marcos reais de criação, operação e expansão.

## 7. Critérios de aceite

- É possível possuir negócios além da empresa principal.
- É possível comprar ou criar um negócio.
- É possível possuir negócios individualmente ou em sociedade.
- Gerentes/diretores podem receber delegação com permissões e limites financeiros.
- Negócios têm operação física, horários, contas, receitas, despesas, contratos e obrigações.
- Empresas podem integrar cadeias produtivas e expandir por filiais ou franquias.
- Patrimônio pessoal e empresarial não se confundem.
- NPCs podem ser contratados futuramente.
- A contratação cria um vínculo rastreável e afeta a operação.
- Negócios compartilham o mesmo sistema financeiro e o mesmo mundo.
