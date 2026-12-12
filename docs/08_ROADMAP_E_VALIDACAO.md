# 08 — Sequência de desenvolvimento e validação

## 1. Regra de sequenciamento

A sequência deve respeitar dependências técnicas e produzir etapas jogáveis. O roadmap abaixo organiza os sistemas confirmados; não cria mecânicas novas nem tenta preencher números ausentes.

## 2. Ordem proposta

| Etapa | Entrega | Dependência principal |
|---:|---|---|
| 1 | Mundo 2D em blocos 1×1, mundo aberto contínuo e estados persistentes | Fundação do mundo |
| 2 | Personagens, premissa inicial, casa alugada e mudança jogável | Mundo físico |
| 3 | Tempo de jogo, modos de continuidade e sono conjunto | Mundo e multiplayer |
| 4 | Interação física, malha de 10 cm, altura Z e reformas por execução física | Objetos e mundo |
| 5 | Computadores modulares, cabeamento e internet contratável | Interação física |
| 6 | Fabricação livre de objetos e máquinas | Interação, materiais e conhecimento |
| 7 | Marcas fictícias e mercado de tecnologia no patamar inicial | Catálogo de produtos e economia |
| 8 | Sistema de aprendizagem e referências de todas as áreas | Conteúdo de conhecimento |
| 9 | NPCs contratáveis e operação de negócios próprios | NPCs, propriedades e economia |
| 10 | Bancos, investimentos, bolsa e patrimônio | Contabilidade dos negócios e personagens |
| 11 | Polícia, investigação criminal e justiça | NPCs, ocorrências e registros |
| 12 | Veículos físicos, mobilidade, viagens e logística | Interação, mundo e economia |
| 13 | Cultura, entretenimento, mídia e empresas culturais | Mundo, NPCs e economia |
| 14 | Fundamentos de espiritualidade e habilidades mediúnicas | Aprendizagem e interação |
| 15 | Exploração astral e evolução mediúnica | Fundamentos espirituais |
| 16 | Entidades autônomas | Estado do mundo e sistema espiritual |
| 17 | Trabalhos, rituais, oferendas e plantas místicas | Materiais e práticas espirituais |
| 18 | Cartomancia, tarô, búzios e inteligência oracular | Aprendizagem e instrumentos |
| 19 | Incorporação, manifestações e desobsessão | Habilidades, entidades e trabalhos |
| 20 | Motor narrativo e campanha contínua | Estado persistente e sistemas do mundo |
| 21 | Conquistas e integração Steam | Eventos confiáveis de todas as mecânicas |

A ordem é uma proposta de produção baseada nas dependências. O proprietário pode alterar prioridades sem perder a rastreabilidade dos requisitos.

## 3. Entrega vertical obrigatória

Cada etapa deve entregar uma fatia realmente jogável:

1. interação visível e funcional;
2. estado persistente;
3. integração com os sistemas que dependem dela;
4. feedback claro ao jogador;
5. tratamento de erro e interrupção;
6. testes reproduzíveis;
7. documentação atualizada.

Mockup, tela estática ou botão sem comportamento não contam como mecânica concluída.

## 4. Plano de validação por sistema

| Sistema | Teste mínimo |
|---|---|
| Mundo físico | Colocar, girar e mover objetos na malha |
| Interação universal | Interromper e retomar uma ação sem perder o estado |
| Computadores | Montar e atualizar componentes compatíveis; rejeitar incompatíveis |
| Cabeamento | Validar comprimento e conexão física |
| Fabricação | Criar, montar e testar um objeto próprio |
| Aprendizagem | Estudar e aplicar conhecimento em uma atividade |
| Espiritualidade | Aprender e executar uma prática com estados observáveis |
| Plantas místicas | Identificar, obter, preparar e utilizar um material |
| NPCs | Criar e manter um vínculo de contratação |
| Negócios | Operar negócio separado da empresa principal |
| Finanças | Registrar operação e atualizar patrimônio corretamente |
| Justiça | Registrar ocorrência, evidências e consequência |
| Conquistas | Desbloquear apenas após evento válido e persistir o resultado |
| Steam | Sincronizar conquista válida e verificar o estado retornado |

## 5. Critério de conclusão

Uma mecânica só pode ser marcada como concluída quando seu comportamento estiver implementado e testado. A documentação deve separar:

- planejado;
- em implementação;
- implementado;
- testado;
- validado.

Não usar “concluído” para indicar apenas que o documento ou mockup foi escrito.
