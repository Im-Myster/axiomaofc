# 12 — Motor narrativo e progressão

## 1. Mecânica 27 — motor narrativo

O escopo aprovado inclui:

- história principal;
- histórias secundárias;
- acontecimentos e histórias emergentes;
- missões que surgem naturalmente;
- causalidade entre ações e eventos;
- consequências persistentes;
- memória narrativa;
- histórias individuais dos personagens;
- terror e comédia;
- campanha contínua;
- segredos protegidos.

## 2. Princípio narrativo

O mundo não deve depender apenas de uma lista de missões estáticas. A narrativa precisa considerar acontecimentos e ações do jogo, preservando a relação de causa e consequência.

As histórias individuais podem evoluir em paralelo à campanha. Uma missão emergente não deve apagar nem substituir a história principal.

O equilíbrio entre terror e comédia deve ser intencional. A presença de humor não elimina a possibilidade de tensão ou perigo.

## 3. Fluxo narrativo

~~~mermaid
flowchart TD
    A["Estado atual do mundo e dos personagens"] --> B["Evento ou decisão"]
    B --> C["Registro de memória narrativa"]
    C --> D["Avaliar consequências"]
    D --> E["Atualizar histórias e relações"]
    E --> F["Gerar oportunidade, missão ou consequência"]
    F --> G["Ação dos jogadores"]
    G --> B
~~~

## 4. Proteção de segredos

A documentação pública de mecânicas deve especificar o funcionamento sem revelar segredos narrativos, soluções de mistérios ou reviravoltas. O conteúdo secreto deve permanecer separado do material de produção que não precisa conhecê-lo.

## 5. Mockup de registro narrativo

~~~text
┌────────────────────── MEMÓRIA NARRATIVA ────────────────────┐
│ Evento: __________________________________                  │
│ Personagens envolvidos: __________________                  │
│ Causa: ____________________________________                  │
│ Consequência imediata: ____________________                  │
│ Consequência futura: ______________________                  │
│                                                            │
│ Histórias relacionadas:                                     │
│ [Principal] [Secundária] [Individual] [Emergente]            │
│                                                            │
│ Segredos: conteúdo protegido                                │
└────────────────────────────────────────────────────────────┘
~~~

## 6. Integração com conquistas

A narrativa pode emitir eventos que sejam reconhecidos pelo sistema de conquistas, mas não deve revelar automaticamente conquistas secretas nem expor o conteúdo de mistérios.

## 7. Critérios de aceite

- Há histórias principais, secundárias e emergentes.
- Missões podem surgir naturalmente dos acontecimentos.
- Ações produzem consequências persistentes.
- O sistema mantém memória narrativa.
- Histórias individuais coexistem com a campanha.
- Terror e comédia podem coexistir sem tornar todas as situações previsíveis.
- Segredos narrativos não são revelados pela documentação pública.
