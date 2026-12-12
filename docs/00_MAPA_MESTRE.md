# Mapa mestre de mecânicas e sistemas

**Fonte exclusiva:** brainstorm novo de 12/12/2026.

## Princípio de arquitetura

Cada mecânica pertence a um sistema principal. Expansões devem atualizar o documento original, não criar motores duplicados. Os sistemas compartilham objetos, tempo, dinheiro, NPCs, infraestrutura, conhecimento, eventos e consequências.

## Numeração recuperada

| Nº | Mecânica registrada | Consolidação |
|---:|---|---|
| 01 | História inicial e evolução empresarial | História/progressão |
| 02 | Mudança e instalação inicial | Casa |
| 03 | Saúde/medicina | Consolidar com 21–22 e expansão 36 |
| 04 | Personalidade e formação dos quatro protagonistas | Personagens |
| 05 | Tempo e clima | Tempo/multiplayer |
| 06 | Economia, documentos, bancos e comércio | Economia |
| 07 | Política, instituições e comunicação pública | Sociedade |
| 08 | Celulares, telefonia e internet | Comunicação |
| 09 | Computação, programação, eletrônica e fabricação | Tecnologia |
| 10 | IA e robótica | IA/robótica |
| 11 | Física, eletricidade e infraestrutura | Construção/infra |
| 12 | Gestão empresarial e mercado imobiliário | Empresa |
| 13 | Mundo aberto, exploração e deslocamento | Mundo/mobilidade |
| 15 | Investigação científica, fenômenos paranormais e espiritualidade | Ciência/espiritualidade |
| 16 | NPCs, diálogos, relacionamentos e sociedade viva | Sociedade |
| 17 | Agricultura, pecuária e indústria alimentícia | Produção |
| 25 | ValderOS, sistemas operacionais e internet virtual | Tecnologia |
| 27 | Motor narrativo, acontecimentos dinâmicos, conquistas e Steam | Narrativa |
| 28 | Motor de interações físicas universais | Interações |
| 29 | Fabricação livre, objetos e máquinas próprias | Fabricação |
| 30 | Documentação técnica, manuais, datasheets, BOM, versionamento e engenharia reversa | Tecnologia/documentação |
| 31 | Projeção astral e camadas de percepção | Espiritualidade |
| 32 | Entidades autônomas | Espiritualidade |
| 33 | Trabalhos e rituais combinatórios | Espiritualidade |
| 34 | Cartomancia, tarô, búzios e inteligência oracular | Oráculos |
| 35 | Incorporação, manifestações mediúnicas e desobsessão | Espiritualidade |
| 36 | Saúde, medicina e hospitais | Expansão do sistema de saúde existente |
| 37 | Sistema jurídico, polícia, investigação criminal e justiça | Justiça |
| 39 | Transporte, indústria automotiva, mecânica veicular e logística | Mobilidade |
| 40 | Construção civil, arquitetura, engenharia estrutural e desenvolvimento urbano | Construção |
| 41 | Energia, redes públicas, água, saneamento e telecomunicações | Infraestrutura |
| 45 | Educação, escolas, universidades, bibliotecas e conhecimento | Educação |
| 46 | Cultura, entretenimento, música, cinema, televisão e mídia digital | Cultura |
| 54 | Macroeconomia, bancos e investimentos | Título recuperado; detalhe pendente |
| 55 | Trabalho e carreiras | Título recuperado; detalhe pendente |
| 57 | Expansão cultural, lazer, mídia e vida social | Consolidar em 46 |
| 58 | Expansão de transportes, veículos, trânsito e logística | Consolidar em 39 |

## Lacunas de numeração

Não foi recuperada especificação suficiente para 14, 18–24, 26, 38, 42–44, 47–53 e 56. Não inventar títulos nem conteúdo. Os títulos 54 e 55 foram recuperados, mas não suas regras completas.

## Consolidações obrigatórias

- Saúde/medicina/hospitais: um sistema só; referências 03, 21–22 e 36 não devem virar cópias.
- Cultura: 57 amplia 46.
- Mobilidade: 58 amplia 39.
- A Mecânica 59 foi rejeitada por repetição de saúde/medicina; não criar.
- A Mecânica 28 é o motor físico compartilhado; não implementar um sistema de interação diferente em cada área.

## Dependências entre sistemas

~~~mermaid
flowchart TD
  TEMPO[Tempo e mundo] --> FISICA[Física e interação]
  FISICA --> CASA[Casa e construção]
  CASA --> INFRA[Energia, água e telecom]
  ECON[Economia e identidade] --> EMP[Empresa e contratos]
  COM[Celulares e internet] --> TEC[Computação e eletrônica]
  EDU[Conhecimento] --> TEC
  TEC --> FAB[Fabricação e robótica]
  MUNDO[Mundo e mobilidade] --> AGR[Agricultura e logística]
  NPC[NPCs e instituições] --> JUST[Justiça e política]
  CIENCIA[Ciência] --> ESP[Espiritualidade e investigação]
  CULT[Cultura] --> NPC
  NARR[Narrativa] --> STEAM[Conquistas e Steam]
~~~

