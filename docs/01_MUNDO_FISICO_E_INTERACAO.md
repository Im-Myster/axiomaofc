# 01 — Mundo físico, objetos e interação universal

## 1. Requisitos confirmados

### Mecânica 02

- Mundo 2D com câmera inclinada, tendo Pokémon como referência de leitura visual.
- Malha física de construção de **10 × 10 cm**.
- Objetos e móveis podem girar livremente em **360 graus**.
- Mudança e movimentação de objetos devem ser atividades físicas, com cooperação quando aplicável.
- Computadores são modulares: componentes podem ser instalados, removidos e atualizados, respeitando compatibilidade.
- O patamar tecnológico inicial é limitado; o topo de desempenho do período equivale aproximadamente a uma **GTX 1050 Ti**.
- Internet é contratável.
- Cabos possuem comprimento real e precisam alcançar os equipamentos pelo trajeto físico.
- A manipulação de equipamentos possui riscos físicos e possibilidade de dano.
- Marcas comerciais do mundo são fictícias, inspiradas em marcas reais.

### Mecânica 28 — interação física universal

- Manipulação livre de objetos.
- Altura, apoio e empilhamento importam.
- Ferramentas específicas são exigidas quando a ação requer uma ferramenta.
- Ações podem ser interrompidas e retomadas.
- Mais de um jogador pode cooperar na mesma atividade.
- A física deve ser consistente entre os sistemas.
- Componentes desmontáveis mantêm seu estado e suas partes.

## 2. Modelo de objeto

Todo objeto interativo deve possuir, conforme sua natureza:

| Propriedade | Uso na simulação |
|---|---|
| Posição e orientação | Localização no mundo e rotação |
| Dimensões e volume | Ocupação de espaço e transporte |
| Peso | Levantamento, carregamento e estabilidade |
| Estado | Aberto, fechado, ligado, desligado, montado, desmontado etc. |
| Integridade | Desgaste, quebra e dano |
| Compatibilidade | Conexões e encaixes permitidos |
| Propriedades físicas | Resistência, atrito, temperatura, umidade e condutividade, quando pertinentes |
| Propriedade/localização | Quem possui o objeto e onde ele está |

A lista de propriedades deve ser aplicada conforme o tipo de objeto; não é necessário simular uma propriedade irrelevante para todos os itens.

## 3. Fluxo universal de interação

~~~mermaid
flowchart TD
    A["Jogador se aproxima do objeto"] --> B["Sistema verifica alcance e contexto"]
    B --> C["Identifica ação possível"]
    C --> D["Verifica ferramenta, espaço e compatibilidade"]
    D --> E["Executa ação física"]
    E --> F{"Ação terminou?"}
    F -- "Não" --> G["Estado parcial persiste"]
    G --> H["Retomar, cooperar ou interromper"]
    H --> E
    F -- "Sim" --> I["Atualiza objeto e mundo"]
~~~

## 4. Exemplos de interação

Os exemplos abaixo ilustram a abrangência do sistema:

- Garrafa: abrir, fechar e beber.
- Caixa: abrir, guardar itens e transportar.
- Computador: ligar, desligar, abrir e desmontar.
- Vela: acender.
- Baralho: embaralhar e manipular.
- Torneira: abrir e regular.
- Cabo: conectar e desconectar.
- Panela: cozinhar e lavar.

Não são minijogos independentes. São ações do mesmo sistema físico, com controles adequados ao objeto.

## 5. Mockup de interação

~~~text
┌────────────────────── INTERAÇÃO ───────────────────────────┐
│ Objeto: Gabinete de computador                              │
│ Estado: montado • desligado                                 │
│ Posição: bancada / espaço 04                                │
│                                                            │
│ Ações possíveis:                                            │
│ [Mover] [Girar] [Abrir] [Examinar] [Transportar]             │
│                                                            │
│ Requisitos da ação:                                          │
│ Ferramenta: depende da ação                                 │
│ Espaço livre: verificado                                    │
│ Estado parcial: preservado se a ação for interrompida        │
└────────────────────────────────────────────────────────────┘
~~~

## 6. Cooperação física

Quando uma tarefa exige mais força, alcance ou coordenação, o sistema permite participação simultânea. A cooperação deve alterar a execução real: posição dos participantes, objeto, sincronização e estado da tarefa. Não conceder conclusão automática apenas porque dois jogadores selecionaram a mesma opção.

## 7. Critérios de aceite

- Uma grade de 10 cm pode posicionar objetos com precisão.
- A rotação de móveis cobre 360 graus.
- Cabos não funcionam quando o comprimento físico é insuficiente.
- Objetos podem ser carregados, apoiados, empilhados e transportados.
- Ferramentas incompatíveis não executam a ação.
- Uma ação interrompida preserva o estágio alcançado.
- Dois jogadores conseguem cooperar na mesma tarefa.
- O mesmo objeto mantém identidade e estado ao ser movido entre sistemas.
