# 00 — Grafo e inventário rastreável

## 1. Escopo

Este mapa representa apenas os sistemas que podem ser associados com segurança ao brainstorm novo de 12/12/2026. Não é uma tentativa de reconstruir projetos antigos nem de transformar cada tópico em um motor independente.

## 2. Inventário rastreável

| Referência recuperada | Sistema | Estado |
|---|---|---|
| Mecânica 02 | Mundo físico, malha, câmera, mudança, objetos e computadores modulares | Aprovada |
| Mecânica 28 | Interação física universal | Aprovada |
| Mecânica 29 | Fabricação livre, objetos e máquinas próprias | Aprovada |
| Mecânica 31 | Exploração astral, dimensões espirituais e evolução mediúnica avançada | Aprovada |
| Mecânica 32 | Inteligências espirituais e entidades autônomas | Aprovada |
| Mecânica 33 | Trabalhos espirituais, rituais, oferendas e combinações energéticas | Aprovada |
| Mecânica 34 | Cartomancia, tarô, búzios e inteligência oracular | Aprovada |
| Mecânica 35 | Incorporação, manifestações mediúnicas e desobsessão | Aprovada |
| Mecânica 37 | Sistema jurídico, polícia, investigação criminal e justiça | Aprovada |
| Mecânica 38 | Sistema bancário, investimentos, bolsa e patrimônio | Aprovada |
| Mecânica 39 | Veículos físicos, transporte, viagens, manutenção e logística | Aprovada |
| Mecânica 57 | Cultura, entretenimento, mídia, eventos e empresas culturais | Aprovada |
| Mecânica 27 | Motor narrativo, histórias, missões, causalidade e consequências | Aprovada |
| Sem numeração recuperada | Aprendizagem de conhecimentos reais e referências contemporâneas, preferencialmente brasileiras, em todas as áreas | Confirmada pelo usuário |
| Sem numeração recuperada | NPCs contratáveis e propriedade de negócios além da empresa principal | Confirmada pelo usuário |
| Sem numeração recuperada | Sistema de conquistas com publicação na Steam | Confirmada pelo usuário |
| Sem numeração recuperada | Quatro personagens, início da história, casa alugada e mudança jogável | Confirmada pelo usuário |
| Sem numeração recuperada | Mundo aberto contínuo, cidades conectadas e viagens demoradas | Confirmada pelo usuário |
| Sem numeração recuperada | Tempo de jogo, modos de continuidade e sono conjunto | Confirmada pelo usuário |
| Sem numeração recuperada | Ervas e plantas místicas usadas em trabalhos espirituais | Confirmada pelo usuário |
| Sem numeração recuperada | Marcas fictícias inspiradas em empresas de tecnologia reais | Confirmada no brainstorm |

A numeração acima é mantida somente nos itens cuja referência foi recuperada. Não atribuir números artificiais aos demais tópicos.

## 3. Grafo de dependências

~~~mermaid
flowchart TD
    WORLD["Mundo 2D aberto, contínuo e persistente"]
    OBJECTS["Blocos 1×1 de 10 cm, objetos e propriedades individuais"]
    INTERACTION["Interação física universal — 28"]
    FABRICATION["Fabricação livre — 29"]
    COMPUTING["Computadores e tecnologia inicial"]
    LEARNING["Aprendizagem e referências reais"]
    NPC["NPCs e contratação"]
    BUSINESS["Negócios próprios"]
    FINANCE["Bancos, investimentos e patrimônio — 38"]
    JUSTICE["Polícia, investigação e justiça — 37"]
    SPIRIT["Sistema espiritual"]
    MEDIUM["Habilidades mediúnicas e exploração astral — 31"]
    ENTITIES["Entidades autônomas — 32"]
    WORKS["Trabalhos, rituais, ervas e combinações — 33"]
    ORACLES["Oráculos — 34"]
    INCORP["Incorporação e desobsessão — 35"]
    ACHIEVEMENTS["Conquistas e Steam"]
    NARRATIVE["Narrativa e progressão — 27"]
    MOBILITY["Veículos, viagens e logística — 39"]
    CULTURE["Cultura, entretenimento e mídia — 57"]
    TIME["Tempo, modos de mundo e sono"]
    CHARACTERS["Personagens e início da campanha"]

    WORLD --> OBJECTS
    CHARACTERS --> NARRATIVE
    TIME --> WORLD
    OBJECTS --> INTERACTION
    INTERACTION --> FABRICATION
    FABRICATION --> COMPUTING
    LEARNING --> COMPUTING
    LEARNING --> MEDIUM
    NPC --> BUSINESS
    BUSINESS --> FINANCE
    BUSINESS --> JUSTICE
    INTERACTION --> WORKS
    OBJECTS --> WORKS
    MEDIUM --> ENTITIES
    MEDIUM --> ORACLES
    ENTITIES --> INCORP
    WORKS --> INCORP
    JUSTICE --> ACHIEVEMENTS
    FINANCE --> ACHIEVEMENTS
    COMPUTING --> ACHIEVEMENTS
    MEDIUM --> ACHIEVEMENTS
    BUSINESS --> ACHIEVEMENTS
    MOBILITY --> ACHIEVEMENTS
    CULTURE --> ACHIEVEMENTS
    NARRATIVE --> ACHIEVEMENTS
    WORLD --> MOBILITY
~~~ 

## 4. Regras de arquitetura

1. **Um mundo, estados compartilhados:** um objeto fabricado, comprado, transportado ou usado em um trabalho espiritual é o mesmo objeto persistente.
2. **Interação comum:** atividades físicas devem reutilizar o sistema de interação universal, sem criar controles incompatíveis por mecânica.
3. **Conhecimento transversal:** aprender programação, finanças, direito ou espiritualidade utiliza a mesma lógica geral de estudo e aplicação, mas conteúdos e práticas específicos de cada área permanecem próprios.
4. **NPCs são agentes do mundo:** contratar alguém para uma empresa não pode ser um menu isolado; a contratação precisa repercutir na rotina, no trabalho e na economia simulada.
5. **Conquistas observam eventos reais:** o sistema de conquistas consome eventos de gameplay confirmados; não deve conceder progresso por telas abertas ou ações fictícias.

## 5. Consolidação e não duplicação

- Saúde, medicina e hospitais já haviam sido discutidos. Não criar outro sistema de saúde nem reintroduzir a mesma mecânica sob outro nome.
- A referência à Mecânica 59 foi rejeitada por repetição. Não criar Mecânica 59.
- Não converter cada área de conhecimento em uma árvore de habilidades independente sem necessidade.
- Não criar um segundo sistema de interação física dentro de fabricação, trabalhos espirituais ou negócios.
