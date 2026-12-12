# Narrativa, conquistas, mockups e sequência de desenvolvimento

## 1. Narrativa dinâmica

A Mecânica 27 inclui histórias em camadas, acontecimentos dinâmicos, decisões com consequências persistentes, missões emergentes, memória narrativa, histórias individuais e campanha contínua.

Os acontecimentos devem decorrer do estado do mundo e das ações dos jogadores. Os quatro podem viver histórias diferentes e ainda assim produzir consequências compartilhadas. Segredos e revelações não devem ser publicados antecipadamente.

## 2. Conquistas e Steam

O usuário quer sistema de conquistas e pretende publicar o AXIOMA na Steam. As conquistas devem reconhecer ações e progressos reais, incluindo aprendizagem, empresa, construção, exploração, ciência, espiritualidade, agricultura, relações, cooperação e descobertas. Conquistas secretas podem existir.

A quantidade final, nomes, ícones e condições individuais ainda precisam de definição. A integração Steam deve ser considerada no desenho do sistema de progresso; funcionalidades adicionais da plataforma não devem ser presumidas como aprovadas.

## 3. Mockup da HUD

~~~text
┌────────────────────────────────────────────────────────────────┐
│ AXIOMA       DIA 03 • 14:20       CLIMA       MODO DE MUNDO      │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│                       ÁREA DE JOGO                             │
│      personagens • móveis • objetos • equipamentos             │
│                                                                │
├────────────────────────────────────────────────────────────────┤
│ [Celular] [Inventário] [Mapa] [Empresa] [Estudos] [Pausa]       │
│ Myster • Shiyori • PH • Buggando                                │
└────────────────────────────────────────────────────────────────┘
~~~

## 4. Mockup de computador

~~~text
┌────────────────────── BANCADA ELETRÔNICA ─────────────────────┐
│ PC: desligado • fora da tomada                                │
│ [CPU] [GPU] [RAM] [SSD] [Fonte] [Refrigeração]                │
│ Rede: modem/roteador ───── cabo físico ───── PC               │
│ Projeto: equipamento próprio                                 │
│ [Montar] [Medir] [Programar] [Testar] [Documentar]             │
└───────────────────────────────────────────────────────────────┘
~~~

## 5. Mockup de conquista

~~~text
┌──────────────────────── CONQUISTAS ───────────────────────────┐
│ [✓] Primeiro contrato concluído                               │
│ [ ] Primeira invenção funcional                               │
│ [ ] Primeira viagem longa                                     │
│ [ ] Primeira grande descoberta                                │
│ [ ? ] Conquista secreta                                       │
│ Integração: progresso local / Steam                           │
└───────────────────────────────────────────────────────────────┘
~~~

## 6. Ordem de desenvolvimento

A sequência abaixo é uma proposta de produção derivada das dependências entre as mecânicas aprovadas. Não representa prazos nem autoriza ignorar os detalhes pendentes.

| Fase | Entrega |
|---|---|
| 00 | Fechar lacunas do brainstorm, direção visual, escala e critérios |
| 01 | Núcleo físico: personagens, câmera, movimentação, colisões, objetos, malha de 10 cm |
| 02 | Abertura, casa alugada e mudança jogável |
| 03 | Relógio de seis horas por dia, clima, modos temporais e quatro jogadores |
| 04 | Inventário, carteira, dinheiro físico, DGI e bancos |
| 05 | Celulares, chips, operadoras, Wi-Fi, chamadas e internet |
| 06 | Trabalhos informais e primeiros contratos |
| 07 | Formalização e gestão da AXIOMA |
| 08 | Computadores, upgrades, cabeamento, eletrônica e ValderScript |
| 09 | Educação, cursos, referências e documentação técnica |
| 10 | Construção física, energia, água, saneamento e telecom |
| 11 | Mundo aberto, veículos, viagens e logística |
| 12 | Fazendas, cultivos, ervas, pecuária e cadeia alimentar |
| 13 | NPCs, empresas, relações, política e justiça |
| 14 | Saúde e pesquisa científica, consolidadas |
| 15 | Investigação e espiritualidade com entrada gradual |
| 16 | Oráculos, rituais, incorporação e desobsessão |
| 17 | Cultura, entretenimento, mídia e vida social |
| 18 | Fabricação avançada, CAD, impressão 3D e máquinas próprias |
| 19 | IA, robótica e automação |
| 20 | Narrativa contínua, conquistas e publicação Steam |
| 21 | Shiyori IA como objetivo tecnológico de longo prazo |

## 7. Dependências

~~~mermaid
flowchart TD
  CORE[Núcleo físico] --> CASA[Casa e mudança]
  CORE --> TEMPO[Tempo e multiplayer]
  CASA --> CONSTR[Construção]
  ECON[Economia] --> EMP[Empresa]
  COM[Celular e internet] --> PC[Computação]
  EDU[Educação] --> PC
  PC --> LAB[Eletrônica e laboratório]
  CONSTR --> INFRA[Infraestrutura]
  INFRA --> LAB
  MUNDO[Mundo aberto] --> MOB[Mobilidade]
  MOB --> AGR[Agricultura e logística]
  NPC[NPCs] --> SOC[Sociedade e instituições]
  SCI[Ciência] --> ESP[Espiritualidade]
  LAB --> ROB[Robótica]
  ROB --> SHY[Shiyori IA]
  NARR[Narrativa] --> STEAM[Conquistas Steam]
~~~

## 8. Critério de conclusão

Uma fase só termina quando o fluxo pode ser jogado, os estados persistem, os sistemas conectados recebem os eventos corretos, as ações podem ser interrompidas e retomadas e os testes comprovam o comportamento. Mockup não é evidência de implementação.
