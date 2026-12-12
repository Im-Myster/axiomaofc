# 07 — Conquistas e publicação na Steam

## 1. Requisito confirmado

O usuário quer um sistema de conquistas porque pretende publicar o AXIOMA na Steam.

As conquistas devem fazer parte do design desde o desenvolvimento das mecânicas, não ser adicionadas apenas no final. A proposta aprovada prevê **300 conquistas internas** e **100 conquistas oficiais na Steam inicialmente**, com categorias cooperativas, progressivas e secretas.

## 2. Princípio de funcionamento

Uma conquista deve ser desbloqueada por um acontecimento real do jogo. O sistema deve receber eventos produzidos pelas mecânicas e verificar critérios definidos.

~~~mermaid
flowchart TD
    A["Ação real do jogador"] --> B["Mecânica atualiza o estado"]
    B --> C["Evento de gameplay"]
    C --> D["Verificador de conquistas"]
    D --> E{"Critério atendido?"}
    E -- "Não" --> F["Guardar progresso, se aplicável"]
    E -- "Sim" --> G["Desbloquear conquista"]
    G --> H["Sincronizar com a Steam"]
~~~

## 3. Categorias candidatas derivadas das mecânicas confirmadas

Estas categorias organizam conquistas possíveis; não são uma lista final de nomes ou condições já aprovados.

- interação e domínio do mundo físico;
- fabricação e criação de máquinas;
- tecnologia e evolução de computadores;
- aprendizagem e aplicação de conhecimento;
- desenvolvimento mediúnico e exploração espiritual;
- trabalhos espirituais e uso de plantas místicas;
- cartomancia e práticas oraculares;
- contratação de NPCs;
- criação e expansão de negócios;
- finanças, investimentos e patrimônio;
- investigação e justiça.

## 4. Requisitos técnicos

- Cada conquista possui identificador estável.
- O critério é verificável a partir de eventos do jogo.
- Desbloqueios não dependem apenas de abrir uma tela ou apertar um botão sem realizar a atividade.
- O progresso deve ser persistente e não duplicar em reconexões ou carregamentos.
- A integração com a Steam deve refletir os desbloqueios válidos do jogo.
- Conquistas secretas fazem parte do escopo aprovado.
- A meta inicial registrada é de 300 conquistas internas e 100 conquistas oficiais na Steam.
- A proposta também inclui Steam Cloud, convites, Overlay, suporte a controles e idiomas português/inglês; a integração deve ser validada em build real.

## 5. Recursos Steam previstos

| Recurso | Requisito |
|---|---|
| Steam Achievements | Sincronizar as 100 conquistas oficiais iniciais |
| Steam Cloud | Sincronização de saves conforme configuração do jogo |
| Convites | Permitir convites para sessões cooperativas |
| Overlay | Compatibilidade com o Overlay da Steam |
| Controles | Suporte aos controles previstos para a versão Steam |
| Idiomas | Português e inglês |

## 6. Mockup

~~~text
┌──────────────────────── CONQUISTAS ─────────────────────────┐
│ Categoria: todas                                            │
│                                                            │
│ [Bloqueada] Título da conquista                             │
│ Condição: descrição objetiva do feito                       │
│ Progresso: evento registrado / requisito total              │
│                                                            │
│ [Desbloqueada] Título da conquista                           │
│ Data de obtenção: registrada                                │
│                                                            │
│ Sincronização Steam: estado confirmado                      │
└────────────────────────────────────────────────────────────┘
~~~

## 7. Critérios de aceite

- Uma ação válida gera o evento correto.
- Um evento que não satisfaz o critério não desbloqueia a conquista.
- O mesmo evento não concede a mesma conquista duas vezes.
- O desbloqueio persiste após salvar, fechar e reabrir o jogo.
- A sincronização Steam é testada em ambiente apropriado.
- O estado local e o estado da plataforma são reconciliados sem inventar desbloqueios.
