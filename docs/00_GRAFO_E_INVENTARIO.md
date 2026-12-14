# Grafo de mecânicas de Valdéria

[Índice](../README.md) · [Sequência](08_ROADMAP_E_VALIDACAO.md) · [Rastreabilidade](09_RASTREABILIDADE_E_PENDENCIAS.md)

## Grafo mestre

As setas mostram dependência ou fluxo de estado, não cronograma nem duplicação de motores.

```mermaid
flowchart TB
    U["Universo persistente: relógio e clima"]
    S["Servidor cooperativo e persistência"]
    M["Malha, geografia e objetos físicos"]
    I["Interação: mãos, bolsos, recipientes e ferramentas"]
    O["Abertura e mudança"]
    V["Viagens, veículos e logística"]
    C["Construção e infraestrutura"]
    A["Saúde e necessidades"]
    E["Economia e patrimônio"]
    B["Empresas, trabalho e sociedade"]
    P["Produção e comércio"]
    G["Governo, lei e justiça"]
    K["Educação e conhecimento"]
    T["Computação, fabricação e IA"]
    F["Ciência e evolução tecnológica"]
    X["Investigação, espiritualidade e narrativa"]
    Y["Cultura e mídia"]
    Z["Conquistas"]
    S --> U
    S --> M
    M --> I
    M --> V
    I --> O
    I --> C
    I --> T
    I --> A
    U --> A
    U --> B
    U --> Y
    E --> P
    E --> B
    V --> P
    G --> E
    G --> B
    K --> B
    K --> F
    F --> T
    C --> T
    T --> X
    V --> X
    A --> X
    B --> X
    G --> Y
    X --> Y
    O --> Z
    X --> Z
    B --> Z
```

## Fluxos que revelam as integrações

```mermaid
flowchart LR
    W["Carteira e documento"] --> BK["Agência bancária"]
    BK --> BO["Pagamento de pedido"]
    BO -->|Boleto: 2 dias úteis| AP["Pedido aprovado"]
    AP -->|Full: dia seguinte| R["Rota e campainha"]
    R -->|Atendido| OB["Objeto entregue no mundo"]
    R -->|Não atendido| D["Volta à base"]
    D -->|Menos de 3 tentativas| R
    D -->|Terceira falha| RF["Devolução e estorno"]
    OB --> PC["Peça instalada no PC ou usada na bancada"]
    PC --> EX["Experimento ou investigação"]
```

## Dono de cada estado e consumidor

| Estado | Dono | Consumidores e regra de integração |
| --- | --- | --- |
| Horário, clima e execução de eventos | [Tempo](10_PERSONAGENS_ABERTURA_E_TEMPO.md) e [sessão](19_PLATAFORMA_E_SIMULACAO.md) | A presença governa o relógio; clima, fábrica, jornal, doença e conta leem esse mesmo relógio. |
| Posse, localização, recipientes e ação física | [Mundo físico](01_MUNDO_FISICO_E_INTERACAO.md) | Caminhão, carteira, mochila, mudança e encomenda não duplicam o objeto. |
| Condição interna, sintomas e prontuário | [Saúde](13_SAUDE_E_CUIDADO.md) | Diagnóstico é fluxo médico; eventos de segurança e epidemias não criam outro paciente. |
| Propriedade, crédito, pagamentos e estornos | [Economia](06_FINANCAS_PATRIMONIO_E_JUSTICA.md) | Comércio, banco, empresa, obras e governo registram movimentações no mesmo modelo. |
| Pedido, lote e tentativa de entrega | [Produção e comércio](16_PRODUCAO_E_COMERCIO.md) | [Mobilidade](11_MOBILIDADE_MUNDO_E_CULTURA.md) executa rota; financeiro executa liquidação. |
| Estado planejado e estado construído | [Construção](15_CONSTRUCAO_E_INFRAESTRUTURA.md) | Editor não altera colisão imediatamente; instalações alimentam equipamentos. |
| Vínculo, tarefa, cargo, rotina e memória | [Sociedade](05_NPCS_E_NEGOCIOS.md) | Educação, comércio e governo integram-se aos mesmos NPCs, não criam agendas paralelas. |
| Lei, prova, processo e decisão pública | [Estado e justiça](14_ESTADO_E_JUSTICA.md) | Imprensa pode interpretar evento; sua versão não é estado canônico. |
| Livro, formação, competência e prática | [Conhecimento](03_APRENDIZADO_E_REFERENCIAS.md) | Tecnologia e ciência consultam aprendizado; graduação não dá experiência automática. |
| Programa, desenho, peça e equipamento | [Tecnologia](02_TECNOLOGIA_E_FABRICACAO.md) | ValderOS simula execução/rede; pesquisa e casos leem medidas de equipamento físico. |
| Descoberta e catálogo por período | [Ciência](17_CIENCIA_E_EVOLUCAO.md) | Indústria e mercado consomem tecnologias disponíveis no período. |
| Verdade do caso, evidência e interpretação | [Investigação](04_ESPIRITUALIDADE_E_MEDIUNIDADE.md) e [narrativa](12_NARRATIVA_E_PROGRESSAO.md) | Entidade ou fenômeno não é deduzido por um único sinal. |
| Cobertura, obras culturais e programação | [Cultura](18_CULTURA_E_VIDA_PESSOAL.md) | Evento real da simulação pode virar notícia, vídeo, rádio ou jornal físico. |
| Progresso e desbloqueio de conquista | [Conquistas](07_CONQUISTAS_E_STEAM.md) | Domínios emitem eventos; integração Steam não decide condição de gameplay. |
