# Multiplayer, comunicação e imersão

[Índice](../README.md) · [Grafo](00_GRAFO_E_INVENTARIO.md) · [Sequência](08_ROADMAP_E_VALIDACAO.md)

O mundo compartilhado tem estado autoritativo; a trilha de áudio e a luz são efeitos do estado físico, não substituem a simulação.

Os números, marcas provisórias e telas de exemplo não fecham o balanceamento. As decisões diretas abaixo prevalecem sobre propostas e exemplos nos blocos de detalhe. Não é uma descrição de funcionalidade já implementada.

## Mockup de referência

```text
SESSÃO COOPERATIVA
[Jogador A] [Jogador B] [Jogador C] [Jogador D]
        ↓ comandos / comunicação observável
[Servidor: relógio + objetos + eventos]
        ↓ estado reconciliado
[tela inclinada] [voz espacial] [áudio/iluminação por contexto]
```

## Critérios de aceite propostos

- Dois clientes disputando a mesma caixa não recebem o mesmo objeto.
- Na reconexão, estado de objetos e posição convergem sem reaplicar ações.
- Voz, volume, luz e som reagem a distância, obstáculos e fonte ativa.

## 11 · Física, eletricidade e infraestrutura do mundo

### Propagação sonora

*Tópico 11.*

O som terá origem, intensidade, frequência, direção e distância.

**Simulação acústica entre ambientes**

Intensidade na origem

**dB**

> **Intervalo:** 30 a 100

Material da parede

- Drywall
- Alvenaria
- Concreto

Intensidade estimada no quarto

**dB**

Modelo acústico ilustrativo. O sistema definitivo considerará frequência, geometria e caminhos de propagação.

Isso será fundamental para as investigações sobrenaturais. Uma batida, um passo ou um ruído deverá possuir uma origem efetivamente simulada, mesmo quando os jogadores não conseguirem enxergá-la.

### Iluminação e visibilidade

*Tópico 11.*

A iluminação será dinâmica, incluindo sombras, reflexos aproximados, intensidade, cor e alcance das fontes luminosas.

Teremos luz solar, lanternas, LEDs, lâmpadas, iluminação pública, velas e iluminação infravermelha dentro do sistema de sensores.

Um ambiente sem iluminação ficará efetivamente escuro. Câmeras e sensores possuirão limitações próprias de visibilidade.

## 20 · Comunicação multiplayer, voz espacial e interação

*Tópico 20.*

### Comunicação multiplayer, voz espacial e interação

*Tópico 20.*

A diretriz é que a comunicação entre nós também respeite a realidade física do mundo. A distância entre os personagens, as paredes, os equipamentos e a infraestrutura de telecomunicações terão importância.

### Comunicação por proximidade

*Tópico 20.*

O jogo terá comunicação por microfone com áudio espacial.

**Simulação de comunicação espacial**

- Sussurrar
- Falar
- Gritar

Distância entre personagens

**m**

> **Intervalo:** 1 a 30

Intensidade da voz recebida

**%**

Modelo ilustrativo de propagação sonora. O sistema definitivo considerará materiais, obstáculos, portas e ruídos ambientais.

Se estivermos em cômodos diferentes, poderemos ouvir uns aos outros de maneira abafada. Se alguém estiver muito distante, precisaremos utilizar outro meio de comunicação.

### Comunicação através dos celulares

*Tópico 20.*

Poderemos realizar chamadas reais entre os quatro jogadores utilizando os celulares virtuais.

ValderZap · Chamada de voz

**Shiyori**

00:04:37

Mockup conceitual de chamada entre personagens.

A comunicação dependerá da bateria, cobertura da operadora, funcionamento do aparelho e disponibilidade da rede.

Também poderemos realizar chamadas em grupo, enviar mensagens, gravar áudios e compartilhar documentos.

### Rádios comunicadores

*Tópico 20.*

Durante investigações em fazendas e propriedades isoladas, poderemos utilizar rádios comunicadores.

Canal de comunicação

**CH**

> **Intervalo:** 1 a 16

Bateria

**%**

> **Intervalo:** 0 a 100

Os rádios terão frequência, canais, potência de transmissão, antenas, alcance, interferências, bateria e qualidade de áudio.

Poderemos construir nossos próprios rádios, repetidores e sistemas de comunicação utilizando eletrônica e ValderScript.

### Comunicação com NPCs pelo microfone

*Tópico 20.*

Além de escrever, poderemos conversar com NPCs utilizando nossa própria voz.

A proposta técnica será integrar reconhecimento de fala, interpretação contextual, geração de resposta e síntese de voz.

Cada NPC terá características vocais distintas, incluindo sotaque, ritmo, entonação, idade aparente e personalidade.

As vozes das personalidades inspiradas em pessoas reais serão originais, sem depender da clonagem de suas vozes.

### Comunicação espiritual

*Tópico 20.*

Essa mesma arquitetura será integrada ao motor espiritual.

Um guia poderá conversar com apenas um dos jogadores, enquanto os demais não escutam absolutamente nada.

Uma presença poderá manifestar uma voz audível para todos ou produzir sons captados exclusivamente por determinados equipamentos, conforme as regras ficcionais da manifestação.

Não vou revelar todas as possibilidades desse sistema.

### Sons produzidos pelos personagens

*Tópico 20.*

Além das nossas vozes, todas as ações relevantes produzirão sons espaciais.

| Ação | Som produzido |
|--------|--------|
| Caminhar | Conforme o material do piso |
| Correr | Passos mais intensos |
| Abrir uma porta | Maçaneta e dobradiças |
| Demolir parede | Impactos e vibrações |
| Digitar | Teclado |
| Tomar banho | Água e tubulações |
| Dirigir | Motor, pneus e suspensão |
| Arrastar móveis | Atrito com o piso |
| Utilizar ferramentas | Conforme ferramenta e material |
| Derrubar objetos | Impacto conforme peso e superfície |

Os NPCs e determinadas presenças ficcionais também poderão perceber esses sons e reagir a eles.

### Gravação de áudio

*Tópico 20.*

Poderemos gravar conversas e sons ambientais com celulares, gravadores e equipamentos científicos.

Os arquivos poderão ser reproduzidos posteriormente, editados, analisados e anexados aos relatórios.

A gravação da voz real dos jogadores deverá depender de consentimento e configurações de privacidade.

### Comunicação à distância desenvolvida pela AXIOMA

*Tópico 20.*

Com a evolução tecnológica, poderemos construir nossa própria infraestrutura de comunicação.

Poderemos inclusive equipar robôs com microfones, alto-falantes e câmeras para conversar remotamente com pessoas em outros locais.

### Comunicação fora do personagem

*Tópico 20.*

Também teremos um canal separado de comunicação administrativa entre os quatro jogadores, para resolver problemas técnicos, acessibilidade ou situações em que precisemos conversar fora da interpretação do jogo.

Esse canal não será ouvido pelos NPCs, equipamentos ou entidades.

A comunicação imersiva continuará sendo o meio principal durante a campanha.

### Exemplo de investigação cooperativa

*Tópico 20.*

Imagine uma fazenda durante a madrugada:

**Myster — Rádio:** PH, consegue conferir o sensor do galpão?

**PH — Rádio:** Pera aí, estou indo.

**Shiyori — Rádio:** Gente, ouvi alguma coisa aqui dentro.

**Buggando — Rádio:** Pelo amor de Deus, ninguém me deixa sozinho aqui não.

Cenário fictício de demonstração, sem spoilers da campanha.

. Quero muito essa dinâmica entre nós quatro.

**A comunicação será uma mecânica de gameplay, não apenas um recurso de multiplayer.**

A próxima será **21 — Sistema de segurança, criminalidade, defesa pessoal e emergências.**

## 24 · Áudio, iluminação, atmosfera, animações e imersão visual

*Tópico 24.*

### Áudio, iluminação, atmosfera, animações e imersão visual

*Tópico 24.*

Essa parte será responsabilidade direta da Valder Engine. Quero uma qualidade visual extremamente elevada, mas preservando nossa decisão original: **pixel art premium, 2D genuíno, com perspectiva top-down inclinada semelhante à de Pokémon FireRed.**

Nada de transformar o jogo em 3D ou 2.5D.

### Direção visual

*Tópico 24.*

**Interiores detalhados**

**Ambientes urbanos**

**Ambientes rurais**

**Laboratórios tecnológicos**

Referências de atmosfera e detalhamento, não assets definitivos da AXIOMA.

Todos os objetos deverão possuir proporções coerentes, iluminação consistente, escala física, colisão e animações adequadas.

A meta será manter 60 FPS durante o gameplay normal.

### Iluminação dinâmica

*Tópico 24.*

A iluminação será calculada a partir de fontes que realmente existem no ambiente.

**Valder Lighting Engine**

Horário do mundo

**:00**

> **Intervalo:** 0 a 23

Experimente mudar o horário e desligar as fontes de iluminação. Demonstração conceitual do sistema.

Lâmpadas, monitores, celulares, televisores, velas, lanternas, faróis, relâmpagos e luz solar iluminarão efetivamente o ambiente.

A iluminação deverá respeitar paredes, portas, janelas, obstáculos, transparência dos materiais e sombras.

### Clima visual e físico

*Tópico 24.*

**Chuva e superfícies molhadas**

**Neblina**

**Entardecer**

**Tempestades noturnas**

A chuva não será apenas um filtro visual. Telhados protegerão os interiores, terrenos poderão ficar enlameados, roupas ficarão molhadas e equipamentos desprotegidos poderão sofrer danos.

### Áudio ambiental com origem física

*Tópico 24.*

Todo som relevante terá uma origem identificável dentro da simulação.

| Som | Origem |
|--------|--------|
| Passos | Personagem, animal ou presença ficcional |
| Batidas na porta | Interação física com a porta |
| Zumbido | Equipamentos elétricos |
| Ventoinhas | Refrigeração dos computadores |
| Estalos | Materiais e alterações estruturais |
| Água | Chuva, torneiras e tubulações |
| Música | Rádio, televisão ou caixa de som |
| Motores | Veículos e máquinas |
| Vento | Condições meteorológicas |
| Vozes | Jogadores, NPCs ou manifestações ficcionais |

Um equipamento científico poderá captar esses sons conforme sua posição, sensibilidade e capacidade técnica.

### Animações completas dos personagens

*Tópico 24.*

Não quero personagens deslizando pelo cenário ou executando atividades sem animações.

**Biblioteca de animações**

Os objetos carregados também aparecerão nas mãos dos personagens. Mochilas, roupas, ferramentas e acessórios serão camadas visuais sincronizadas com os equipamentos efetivamente utilizados.

### Objetos com estados visuais próprios

*Tópico 24.*

Esquemas de estados funcionais. Os sprites finais deverão representar corretamente cada componente e suas interações.

Essa regra valerá para portas, janelas, armários, malas, gavetas, geladeiras, computadores, interruptores, tomadas, veículos e máquinas industriais.

### Expressões físicas e corporais

*Tópico 24.*

Os personagens demonstrarão visualmente suas condições.

- Cansaço altera postura e movimentação.
- Frio provoca tremores.
- Ferimentos podem alterar a caminhada.
- Chuva deixa roupas e cabelos molhados.
- Trabalho pesado produz suor e sujeira.
- Medo pode alterar respiração e expressão corporal.

Esses efeitos deverão ser perceptíveis sem poluir a tela com dezenas de indicadores.

### Atmosfera espiritual individual

*Tópico 24.*

O motor espiritual poderá modificar individualmente a percepção visual e sonora de cada jogador.

As manifestações não terão uma aparência universal. Quero preservar diferentes formas de percepção e acontecimentos que vocês descobrirão durante a campanha.

### Trilha sonora adaptativa

*Tópico 24.*

Teremos músicas originais ou licenciadas para diferentes momentos: cotidiano, exploração, viagens, descobertas científicas, humor, tensão, tristeza e acontecimentos especiais.

Entretanto, durante investigações, a trilha sonora não deverá denunciar automaticamente a existência de uma ameaça espiritual.

O silêncio também será utilizado como elemento de imersão.

### Interface minimalista

*Tópico 24.*

Mockup esquemático da interface durante exploração. A arte definitiva terá qualidade muito superior.

Nada de encher a tela com barras de experiência, minimapas gigantes, missões piscando e notificações constantes.

O celular, relógio, computadores e instrumentos serão os principais meios de consultar informações detalhadas.

### Produção visual obrigatória

*Tópico 24.*

Cada categoria de assets deverá possuir:

| Requisito | Obrigatório |
|--------|--------|
| Escala física coerente | Sim |
| Perspectiva 2D consistente | Sim |
| Sprites individuais utilizáveis | Sim |
| Estados funcionais | Sim |
| Animações necessárias | Sim |
| Colisão compatível | Sim |
| Integração com iluminação | Sim |
| Otimização de desempenho | Sim |
| Validação visual e funcional | Sim |

Não serão aceitas pranchas ilustrativas como substituição de sprites efetivamente utilizáveis.

### Otimização gráfica

*Tópico 24.*

A Valder Engine deverá trabalhar com atlas de texturas, renderização por lotes, carregamento regional, descarte de objetos fora da câmera, cache e diferentes níveis de atualização.

Os efeitos gráficos também terão configurações de qualidade, permitindo reduzir sombras, partículas e outros detalhes sem desativar as mecânicas físicas do jogo.

**A identidade visual da AXIOMA deverá ser reconhecível imediatamente.** Uma combinação de pixel art premium, realismo sistêmico, atmosfera brasileira, tecnologia e mistério espiritual.

## 26 · Multiplayer, persistência e arquitetura da Valder Engine

*Tópico 26.*

### Multiplayer, persistência e arquitetura da Valder Engine

*Tópico 26.*

Essa será a fundação técnica de absolutamente tudo que aprovamos até agora. Precisamos garantir que a complexidade da AXIOMA não comprometa o desempenho, a estabilidade ou a integridade da partida.

### Multiplayer cooperativo

*Tópico 26.*

A campanha será desenvolvida especificamente para os quatro jogadores:

Cada jogador terá liberdade completa de movimentação e atuação, sem depender da localização dos demais.

Poderemos estar simultaneamente em quatro cidades diferentes, realizando atividades completamente independentes.

### Servidor autoritativo

*Tópico 26.*

Nenhum navegador será responsável por determinar sozinho o estado oficial do mundo.

**VALDER ENGINE SERVER**

Estado oficial do universo

O servidor validará movimentações, transações financeiras, ações físicas, inventários, construções, resultados científicos e manifestações espirituais.

Isso evitará duplicação de objetos, divergências entre jogadores e alterações indevidas no mundo.

### Modos de funcionamento do mundo

*Tópico 26.*

Manteremos os três modos que já aprovamos anteriormente.

**Configuração da campanha**

**Mundo vivo 24 horas**

Continua funcionando mesmo sem jogadores conectados.

**Modo presença**

O tempo avança enquanto pelo menos um jogador estiver conectado.

**Modo cooperativo exclusivo**

A partida só funciona quando os quatro estiverem conectados.

Simular jogadores conectados

/4 jogadores conectados

No modo cooperativo exclusivo, se qualquer um dos quatro perder a conexão, a simulação será pausada e preservada. Ninguém perderá acontecimentos importantes por estar desconectado.

### Escala temporal

*Tópico 26.*

1 hora no jogo

**15 min**

Tempo real

1 dia no jogo

**6 horas**

Tempo real

1 mês de 30 dias

**7,5 dias**

Tempo real de simulação

1 ano de 365 dias

**91,25 dias**

Tempo real de simulação

O tempo poderá ser acelerado quando todos estiverem dormindo, respeitando os acontecimentos que possam interromper o sono.

### Mundo dividido em chunks

*Tópico 26.*

Como teremos um mapa gigantesco e uma malha física de 10 × 10 cm, será impossível manter todas as células carregadas simultaneamente.

A Valder Engine dividirá o mundo em regiões.

**Carregamento regional da Valder Engine**

Jogador

Simulação detalhada

Pré-carregamento

Região distante

Raio de simulação detalhada

**chunks**

> **Intervalo:** 1 a 3

Experimente movimentar o jogador. As regiões próximas são carregadas conforme sua posição.

Cada um dos quatro jogadores terá sua própria região ativa. Quando estiverem próximos, compartilharão os mesmos chunks, evitando processamento duplicado.

### Níveis de simulação

*Tópico 26.*

| Região | Processamento |
|--------|--------|
| Próxima ao jogador | Física detalhada, animações e interações |
| Imediações | NPCs, movimentações e eventos relevantes |
| Região distante | Simulação econômica e social simplificada |
| Região desocupada | Eventos agendados e estado persistente |
| Instalações monitoradas | Processamento necessário aos instrumentos ativos |

Isso permitirá que uma câmera instalada em uma fazenda continue registrando acontecimentos mesmo quando estivermos em Aurora.

A distância dos jogadores não poderá alterar arbitrariamente o resultado de uma investigação.

### Persistência absoluta dos objetos

*Tópico 26.*

Cada objeto terá um identificador único e um estado persistente.

**Registro interno de objeto**

Exemplo técnico de uma maleta científica

ID: AX-OBJ-008472
      Tipo: Maleta científica
      Proprietário: AXIOMA
      Local: Veículo 002
      Compartimento: Porta-malas
      Condição: 87%
      Estado: Fechada
      Peso total: 8,42 kg
      Conteúdo: 6 objetos
      Última alteração: Evento 184920

Exemplo de informações internas do motor, não necessariamente visíveis aos jogadores.

Se deixarmos uma chave de fenda em cima da mesa da casa inicial e voltarmos anos depois, ela continuará lá, desde que ninguém tenha movimentado, levado ou destruído o objeto.

### Salvamento automático

*Tópico 26.*

Não dependeremos de salvar manualmente a partida.

O servidor registrará continuamente alterações importantes, como movimentação de objetos, pagamentos, alterações estruturais, arquivos virtuais, contratos, pesquisas, relações sociais e acontecimentos espirituais.

Além dos registros incrementais, serão criados snapshots completos do universo periodicamente.

1. **Ação realizada**

   Myster coloca um multímetro dentro da maleta.
2. **Validação**

   O servidor confirma espaço, acesso e existência do objeto.
3. **Registro persistente**

   A transferência é gravada de maneira atômica.
4. **Sincronização**

   Os jogadores recebem o estado atualizado.
5. **Recuperação**

   Se o servidor reiniciar, o objeto permanece na maleta.

### Backups e recuperação

*Tópico 26.*

Teremos uma central administrativa para gerenciamento da campanha.

**Valder World Manager**

Campanha oficial AXIOMA

Mockup administrativo com registros fictícios.

Os backups deverão incluir o mundo físico, economia, personagens, empresas, inventários, arquivos virtuais, códigos desenvolvidos, NPCs e estado espiritual.

Uma atualização da engine não poderá simplesmente apagar nossa campanha.

### Arquitetura modular

*Tópico 26.*

**VALDER ENGINE**

Motor central de simulação

Nomenclatura e divisão modular propostas para a arquitetura técnica.

Cada módulo terá responsabilidades próprias, mas todos trabalharão sobre o mesmo estado oficial do universo.

### Desempenho

*Tópico 26.*

| Indicador | Meta inicial |
|--------|--------|
| Renderização | 60 FPS |
| Tempo por quadro | Até 16,67 ms |
| Jogadores simultâneos | 4 |
| Renderização | WebGL 2D |
| Malha física | 10 × 10 cm |
| Atualização da simulação | Frequência adaptada por sistema |
| Carregamento do mundo | Contínuo por chunks |
| Persistência | Automática |
| Reconexão | Com recuperação do estado |

Essas serão metas verificadas por testes reais, não simplesmente números declarados pela equipe de desenvolvimento.

A infraestrutura necessária para simular NPCs, diálogos por IA e um mundo desse tamanho ainda precisará ser dimensionada através de benchmarks.

### Hospedagem

*Tópico 26.*

Poderemos hospedar o servidor em um computador próprio ou em uma infraestrutura dedicada na nuvem.

Os quatro jogadores acessarão a campanha pelo navegador, utilizando suas respectivas contas.

Não será necessário instalar uma engine de jogos em cada computador.

### Proteção contra spoilers

*Tópico 26.*

Essa será uma exigência arquitetônica.

Os segredos narrativos, identidades das presenças, intenções ocultas, afinidades mediúnicas desconhecidas e soluções das investigações permanecerão no servidor.

O navegador receberá somente as informações que aquele personagem tem autorização para perceber.

Assim, nem mesmo inspecionar os arquivos JavaScript do navegador deverá revelar antecipadamente os mistérios da campanha.

### Atualizações sem perder progresso

*Tópico 26.*

O jogo terá versionamento da engine, dos módulos, dos dados e dos formatos de salvamento.

Poderemos adicionar cidades, espécies vegetais, tecnologias, conteúdos educacionais, novas mecânicas e objetos sem necessariamente iniciar outra campanha.

As atualizações deverão possuir migrações, testes de compatibilidade e mecanismos de recuperação.

### Ambiente de desenvolvimento separado

*Tópico 26.*

Teremos três ambientes independentes:

Nenhuma alteração experimental deverá ser realizada diretamente na nossa campanha oficial.

**A Valder Engine precisa ser desenvolvida como uma plataforma de simulação extensível, e não como uma coleção de minijogos desconectados.**

Tudo que definimos até aqui ainda constitui o projeto conceitual. A implementação e a comprovação de funcionamento serão responsabilidades da equipe de desenvolvimento, mediante testes e auditorias rigorosas.
