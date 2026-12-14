# ValderOS, telefonia, computação, fabricação e IA

[Índice](../README.md) · [Grafo](00_GRAFO_E_INVENTARIO.md) · [Sequência](08_ROADMAP_E_VALIDACAO.md)

Programas e equipamentos existem dentro da simulação; os exemplos de ValderScript não dão acesso ao computador, à rede ou a arquivos reais. Shiyori IA é uma conquista distante, distinta da personagem.

Os números, marcas provisórias e telas de exemplo não fecham o balanceamento. As decisões diretas abaixo prevalecem sobre propostas e exemplos nos blocos de detalhe. Não é uma descrição de funcionalidade já implementada.

### Caminho do primeiro equipamento

O gabinete abre e as peças são instaladas individualmente. O mundo simula risco ao mexer com equipamento energizado; desligar e desconectar são etapas do jogo. Armazenamento inicial pequeno, computador lento, pendrive e troca só do disco são opções reais dentro da simulação. Passar cabo fisicamente do modem ao PC e comprar o comprimento necessário; contratar internet melhor é distinto de trocar hardware.

O primeiro instrumento de investigação é construído pelos jogadores: comprar componentes, montar circuito e PCB, escrever firmware, testar, modelar a caixa por extrusão e imprimir com encaixe da placa e abertura para visor. Robô remoto requer tanto a construção do robô e do controle quanto scripts dos dois lados. ValderScript usa sintaxe acessível e permite encapsular código em bibliotecas reutilizáveis (ex.: `mostra.mensagem("olá")`); o editor visual e as abstrações não exigem derivar toda a matemática para iniciar. O teto tecnológico inicial está em [ciência e evolução](17_CIENCIA_E_EVOLUCAO.md).

Usar equivalentes de ficção para fabricantes e aparelhos. Dois ecossistemas de celular têm comportamento próprio; referências ao hardware real são comparações de design, não licença, patrocínio nem catálogo final.
## Mockup de referência

```text
BANCADA / VALDEROS
[Componentes] → PCB → Firmware → Teste simulado
[ValderCAD]   → encaixe da placa e abertura do visor
              → impressão → caixa montada
Computador: [Disco] [RAM] [Rede] [Pendrive] | espaço disponível
```

## Critérios de aceite propostos

- Trocar só o disco preserva o restante do computador e não transfere arquivos sem operação de migração.
- Cabo curto não conecta pontos distantes; testar cabo adequado e link lento no jogo.
- Compilar, executar, salvar e retomar um instrumento; a caixa deve acomodar a placa e o visor.

## 02 · Mudança e organização da casa

### Detalhamento complementar

*Tópico 02.*

Também vamos corrigir a definição da câmera e da rotação dos objetos.

A diretriz é que o AXIOMA tenha um mercado próprio, com marcas fictícias inspiradas nas marcas do mundo real. Assim, os jogadores conseguirão reconhecer o segmento e a qualidade dos produtos sem utilizarmos diretamente as marcas reais.

Também vamos atualizar a escala oficial da malha: **cada bloco 1×1 representa 10 cm × 10 cm do mundo.**

### Montagem de computadores

*Tópico 02.*

Cada computador será um equipamento modular. O gabinete não será um objeto único com desempenho predeterminado.

O jogador poderá abrir o gabinete e montar, remover, substituir e melhorar seus componentes individualmente.

**Valder Hardware**

Interface conceitual de montagem

Componente selecionado

**—**

As especificações são propostas iniciais, ainda sujeitas a balanceamento.

Cada componente terá fabricante fictício, modelo, preço, compatibilidade, temperatura, consumo energético, desempenho e durabilidade.

Será possível trocar somente o HD, acrescentar memória RAM, instalar um SSD ou substituir o processador sem comprar outro computador inteiro.

### Armazenamento real dentro do jogo

*Tópico 02.*

O ValderOS terá um sistema de arquivos persistente, com capacidade limitada pelo hardware virtual instalado.

Os arquivos ocuparão espaço conforme seu tamanho simulado. Isso não significa ocupar dezenas de gigabytes reais no computador do jogador.

**Gerenciador de armazenamento**

Simule um upgrade do disco rígido

- HDD 40 GB
- HDD 80 GB
- SSD 240 GB

Espaço utilizado

**%**

Disponível

**GB**

Simulação de um computador após acumular programas e arquivos de pesquisa.

O jogador poderá comprar pendrives, HDs externos, SSDs, cartões de memória e outros dispositivos de armazenamento. Também poderá transferir arquivos entre computadores pela rede local.

Ao substituir um HD, será necessário migrar os dados ou instalar novamente o sistema operacional. Os arquivos não aparecerão magicamente no disco novo.

### Desempenho dos computadores

*Tópico 02.*

O hardware afetará efetivamente a experiência de utilização do ValderOS.

| Atividade | Computador inicial | Computador avançado |
|--------|--------|--------|
| Inicialização | Lenta | Rápida |
| Abrir programas | Demorado | Rápido |
| Multitarefa | Limitada | Fluida |
| Processar pesquisas | Demorado | Rápido |
| Compilar programas | Demorado | Otimizado |
| Treinar IA | Extremamente limitado | Conforme hardware |
| Armazenamento | Escasso | Expansível |

Também existirão travamentos por falta de memória, superaquecimento, incompatibilidade de componentes e falhas de armazenamento.

Essas limitações serão simuladas dentro do jogo, sem provocar travamentos reais no navegador.

### Provedores de internet

*Tópico 02.*

Os jogadores precisarão contratar internet para a casa. Posteriormente, poderão contratar planos empresariais para a AXIOMA.

Cada operadora terá preços, velocidades, tecnologias, cobertura e estabilidade diferentes.

**Central de telecomunicações de Aurora**

Exemplos de planos fictícios

Tamanho do arquivo para download

- 100 MB
- 1 GB
- 10 GB

Tempo teórico de download

Sem considerar congestionamento ou perdas. O tempo poderá ser balanceado para a gameplay.

Também teremos roteadores com capacidades diferentes, redes Wi-Fi, cabos Ethernet, compartilhamento de arquivos, servidores locais, limite de conexões simultâneas e contas mensais.

Se quatro jogadores utilizarem a internet simultaneamente para downloads pesados, a conexão poderá ficar congestionada.

### Perspectiva da câmera

*Tópico 02.*

Essa correção é importante. A câmera não será uma vista aérea perpendicular ao chão, como uma planta arquitetônica.

**Incorreto**

Vista totalmente vertical.

**Correto**

Perspectiva inclinada estilo Pokémon.

A câmera terá uma perspectiva artística inclinada, permitindo enxergar as partes superiores e frontais dos móveis, personagens e construções.

Entretanto, continuará sendo um jogo genuinamente 2D, sem perspectiva isométrica, sem ruas convergentes e sem profundidade tridimensional real.

A malha estrutural permanece quadriculada por baixo da representação visual.

### Rotação livre dos móveis em 360°

*Tópico 02.*

Nada de limitar os jogadores a quatro orientações de 90°.

**Rotação livre de objetos**

Ângulo de rotação

**°**

> **Intervalo:** 0 a 360

> **Incremento:** 1

> **Rótulos da escala:** 0 — 0° · 90 — 90° · 180 — 180° · 270 — 270° · 360 — 360°

Visualização técnica da área de ocupação. A representação artística final deverá respeitar a câmera inclinada.

Ao rotacionar um móvel, a engine deverá recalcular os blocos ocupados na malha estrutural, as colisões, os pontos de interação e a orientação visual.

Não bastará simplesmente girar uma imagem plana, porque isso poderia comprometer a perspectiva inclinada. A renderização dos objetos precisará preservar a coerência artística em diferentes ângulos.

### Evolução tecnológica

*Tópico 02.*

A diretriz é que exista uma diferença perceptível entre o primeiro dia e uma etapa avançada do jogo.

**Início — Sobrevivência**

Computadores antigos, pouco armazenamento, internet lenta e recursos financeiros limitados.

**Intermediário — Crescimento**

Upgrades individuais, SSDs, melhores processadores, fibra óptica e equipamentos especializados.

**Avançado — Expansão**

Servidores próprios, clusters computacionais, infraestrutura empresarial e supercomputadores destinados à pesquisa.

Os jogadores poderão inclusive reaproveitar componentes antigos para montar servidores, computadores secundários ou equipamentos científicos.

**Nada precisará ser descartado simplesmente porque ficou ultrapassado.**

### Marcas e fabricantes

*Tópico 02.*

| Marca real de referência | Marca fictícia no AXIOMA |
|--------|--------|
| Redragon | BlackDragon |
| Logitech | LogiTechno |
| Razer | Razorix |
| Intel | Intellix |
| AMD | AMX |
| NVIDIA | Nivora |
| Kingston | Kingsbyte |
| Corsair | Corsarium |
| Samsung | Samsora |
| Western Digital | Western Data |
| Seagate | Seawave |
| ASUS | ASTUS |
| Acer | Axer |
| Dell | Delt |
| Lenovo | Lenova |
| TP-Link | VP-Link |
| Microsoft | Macrosoft |
| Apple | Orion |
| Vivo | Viva |
| Claro | Lumina |
| TIM | ZIM |

Esses nomes são propostas criativas; antes de uma publicação comercial, precisaremos verificar possíveis conflitos com marcas existentes.

**Exemplo de catálogo de uma loja de informática**

**ByteCenter**

Aurora — Loja de informática

**BlackDragon Cobra M711**

Mouse gamer · 7.200 DPI

**¤ 89**

**Razorix Phantom K60**

Teclado mecânico · RGB

**¤ 249**

**Seawave Barracuda 80**

HDD · 80 GB · 5.400 RPM

**¤ 75**

**Kingsbyte Fury S480**

SSD · 480 GB · SATA

**¤ 280**

**Intellix Core X3-2100**

2 núcleos · 3,1 GHz

**¤ 350**

**Corsarium Vengeance**

8 GB · DDR4 · 2.666 MHz

**¤ 185**

**Nivora GTX 1060**

6 GB · GDDR5

**¤ 890**

**Kingsbyte DataGo**

Pendrive · 32 GB

**¤ 45**

Catálogo conceitual com produtos e preços fictícios.

**Cada fabricante terá sua própria identidade**

Não será apenas uma diferença de nome. As marcas terão características próprias.

| Fabricante | Característica |
|--------|--------|
| BlackDragon | Periféricos gamers acessíveis |
| Razorix | Periféricos premium |
| Intellix | Processadores de uso geral |
| AMX | Processadores com bom custo-benefício |
| Nivora | GPUs e aceleradores de IA |
| Kingsbyte | Memórias e armazenamento |
| Seawave | Armazenamento de alta capacidade |
| Corsarium | Fontes, refrigeração e memórias |

Também quero que existam lançamentos de novos produtos conforme os anos passam dentro do jogo, equipamentos usados, garantias, assistência técnica, promoções, produtos descontinuados e variações de preço.

Essa regra de marcas fictícias deverá se estender ao universo inteiro: veículos, alimentos, eletrodomésticos, roupas, ferramentas, medicamentos, bancos, operadoras de internet e equipamentos científicos.

**Valdéria deverá possuir seu próprio ecossistema comercial**, com empresas concorrentes, fabricantes, fornecedores e consumidores. Inclusive, futuramente, a própria AXIOMA poderá fabricar e comercializar seus produtos, tornando-se uma marca reconhecida dentro desse universo.

### Escala física do universo

*Tópico 02.*

Malha estrutural com escala física padronizada.

| Objeto | Dimensão | Blocos ocupados |
|--------|--------|--------|
| Quina de parede | 10 × 10 cm | 1×1 |
| Porta | 80 cm de largura | 8 blocos |
| Gabinete | 30 × 50 cm | 3×5 |
| Geladeira | 70 × 70 cm | 7×7 |
| Mesa | 140 × 60 cm | 14×6 |
| Quarto | 4 × 4 m | 40×40 |
| Casa | 10 × 15 m | 100×150 |

A malha será utilizada para calcular distâncias, áreas, ocupação, comprimento de cabos e colisões.

Componentes menores, como parafusos, conectores e processadores, poderão utilizar coordenadas locais de maior precisão dentro dos objetos. Assim, não ficaremos limitados aos 10 cm durante a montagem de equipamentos.

### Montagem realista de computadores

*Tópico 02.*

A montagem deverá possuir uma interface visual própria, permitindo manipular o gabinete e seus componentes.

Referências visuais para a mecânica de montagem, não gráficos definitivos do AXIOMA.

O jogador poderá:

- Remover as tampas do gabinete.
- Manipular parafusos.
- Instalar a placa-mãe.
- Encaixar o processador.
- Aplicar pasta térmica.
- Instalar o cooler.
- Encaixar as memórias RAM.
- Instalar HDs, SSDs e placas de vídeo.
- Conectar os cabos internos de alimentação e dados.
- Organizar os cabos.
- Fechar o gabinete.
- Ligar o computador e verificar sua inicialização.

Cada componente deverá possuir conectores e encaixes próprios.

Uma memória incompatível não poderá ser instalada corretamente. Uma fonte insuficiente poderá causar desligamentos. Um cooler mal instalado poderá provocar superaquecimento.

### Riscos físicos e procedimentos de segurança

*Tópico 02.*

O mundo seguirá a lógica da vida real, inclusive quando o jogador cometer erros.

**Simulação de manutenção**

Experimente alterar os estados do computador.

O jogo não deverá impedir artificialmente todas as ações incorretas. O jogador poderá cometer erros e sofrer consequências coerentes.

| Ação incorreta | Possível consequência |
|--------|--------|
| Tocar uma ventoinha em movimento | Ferimento |
| Tocar componentes energizados | Choque, conforme tensão e contato |
| Remover RAM com o PC ligado | Travamento ou dano |
| Instalar cooler inadequadamente | Superaquecimento |
| Utilizar fonte insuficiente | Desligamentos |
| Desconectar o HD durante uma gravação | Corrupção de dados |
| Desligar abruptamente o computador | Perda de arquivos não salvos |
| Deixar entradas de ar bloqueadas | Aumento da temperatura |

As consequências dependerão do contexto, não de uma punição aleatória. Abrir um gabinete ligado, por si só, não deverá causar dano automaticamente.

### Instalação física de cabos

*Tópico 02.*

Essa mecânica precisa ser muito bem desenvolvida. Não haverá conexão mágica entre dois equipamentos simplesmente porque estão na mesma casa.

O jogador deverá pegar o cabo, conectar uma extremidade, percorrer o ambiente e conectar a outra extremidade ao equipamento desejado.

**Simulação de cabeamento**

Comprimento do cabo comprado

- 3 m
- 5 m
- 10 m
- 15 m

Trajeto do cabo

Pelas paredes e rodapés

Pelo chão e passagem da porta

Cabo disponível

**m**

Comprimento necessário

**m**

Demonstração conceitual com distâncias ilustrativas. No jogo, o comprimento será calculado pelo trajeto real na malha.

Os cabos serão objetos físicos persistentes, com comprimento, conectores, material, capacidade, integridade e trajeto.

Será possível instalar cabos de rede, HDMI, USB, energia, áudio, fibra óptica, cabos de sensores e outros tipos.

Também será possível utilizar canaletas, abraçadeiras, extensões, adaptadores, switches, tomadas e réguas de energia.

Se o jogador mudar o computador de lugar, os cabos precisarão acompanhar a mudança. Caso sejam curtos demais, será necessário reorganizar o trajeto, desconectar o equipamento ou adquirir cabos maiores.

### Liberdade total de posicionamento

*Tópico 02.*

Não haverá espaços predeterminados para cada objeto.

O jogador poderá colocar um computador no chão, um monitor sobre uma bancada, um roteador em uma prateleira ou uma geladeira dentro do quarto.

A engine deverá reconhecer as superfícies de apoio.

Objetos podem ocupar a mesma região horizontal quando estão em alturas diferentes e possuem apoio adequado.

Para isso, mesmo sendo um jogo 2D, cada objeto possuirá informações de posição X, Y e altura lógica Z.

Isso não significa transformar o jogo em 3D. A altura será utilizada para simular apoio, empilhamento, queda, colisão e organização visual.

Também será necessário considerar peso, capacidade de suporte, estabilidade, gravidade e espaço disponível.

**A regra fundamental que estamos estabelecendo é que nenhuma interação deverá existir isoladamente das leis físicas simuladas do mundo.**

Um computador depende de energia, componentes, refrigeração, armazenamento e conectividade. Um cabo depende de comprimento e trajeto. Um objeto depende de apoio e espaço físico.

E tudo isso deverá funcionar conjuntamente, mantendo a câmera inclinada estilo Pokémon, pixel art premium, rotação de 360° e multiplayer cooperativo.

Continuamos na revisão da mecânica da mudança e instalação dos equipamentos. Ainda não vamos gerar o prompt do Codex.

## 08 · Celulares, telefonia e internet

### Celulares, telefonia e internet

*Tópico 08.*

O celular será um equipamento físico e funcional dentro do AXIOMA, com sistema operacional próprio, componentes, aplicativos, bateria, armazenamento e conexão de rede.

### Sistema operacional móvel

*Tópico 08.*

Proposta: chamar o sistema de **ValderOS Mobile**, pertencente ao mesmo ecossistema dos computadores.

14:38

Mockup interativo do celular. Toque nos aplicativos para explorar a proposta de interface.

Os aplicativos deverão estar conectados aos sistemas reais do jogo, e não apenas apresentar telas decorativas.

### Celulares iniciais e evolução

*Tópico 08.*

Assim como os computadores, os quatro amigos começarão com celulares básicos, que poderão apresentar limitações.

| Característica | Inicial | Avançado |
|--------|--------|--------|
| Armazenamento | 16 GB | 512 GB |
| Memória RAM | 2 GB | 16 GB |
| Câmera | 8 MP | 108 MP |
| Rede | 4G | 5G |
| Bateria | 2.500 mAh | 6.000 mAh |
| Processamento | Lento | Alto desempenho |
| Resistência à água | Baixa | Conforme certificação |
| Sensores | Básicos | Avançados |

Os valores são exemplos para balanceamento.

Teremos fabricantes fictícios como Samsora, Orion, Xiaon e Motorix, com diferentes linhas de produtos, preços e qualidades.

Os jogadores poderão trocar baterias, reparar telas, substituir componentes compatíveis e adquirir cartões de memória quando suportados pelo aparelho.

### Bateria e carregamento

*Tópico 08.*

O celular descarregará conforme sua utilização.

**Simulação de carregamento**

Nível atual da bateria

> **Intervalo:** 0 a 100

> **Incremento:** 1

Carregador utilizado

- 5 W
- 10 W
- 25 W
- 65 W

Tempo teórico restante no universo

Modelo simplificado. A versão definitiva considerará compatibilidade, temperatura, desgaste e limites de carregamento do aparelho.

Para carregar o celular, o jogador deverá possuir um carregador e um cabo compatível, conectar fisicamente à tomada e ao aparelho.

Se faltar energia na casa, será necessário utilizar um power bank ou outra fonte de alimentação disponível.

O celular também poderá sofrer desgaste de bateria, superaquecimento, danos por quedas e contato com líquidos.

### Telefonia e números individuais

*Tópico 08.*

Cada jogador terá seu próprio número de telefone dentro do universo.

Os aparelhos dependerão de chips físicos ou virtuais compatíveis. Os jogadores poderão contratar planos, realizar recargas, trocar de operadora e adquirir novos números.

| Plano fictício | Internet móvel | Mensalidade |
|--------|--------|--------|
| ZIM Pré | 2 GB | ¤ 15 |
| Viva Básico | 5 GB | ¤ 30 |
| Lumina Controle | 15 GB | ¤ 55 |
| Viva Premium | 50 GB | ¤ 95 |
| AXIOMA Empresarial | Compartilhada | Conforme contrato |

Sem crédito, sinal ou plano ativo, determinados serviços ficarão indisponíveis.

O Wi-Fi continuará funcionando independentemente da franquia de dados móveis, desde que exista uma conexão de internet disponível.

### ValderZap

*Tópico 08.*

O aplicativo de mensagens será uma das principais ferramentas de comunicação.

**AXIOMA — Fundadores**

Myster, Shiyori, PH, Buggando

Quando chegar eu testo no ValderOS. Isso aí deve ter 8 GB kkkkk

10:44 ✓✓

Mensagem

Exemplo fictício de conversa entre os jogadores.

O aplicativo permitirá mensagens privadas, grupos, áudios, fotografias, vídeos, documentos, localização, chamadas e compartilhamento de contatos.

Os NPCs também poderão enviar mensagens espontaneamente, incluindo clientes, vendedores, bancos, médicos, professores, autoridades e entregadores.

O histórico das conversas será persistente.

### Chamadas telefônicas

*Tópico 08.*

O celular tocará fisicamente onde estiver.

Se Myster deixar o aparelho sobre a mesa da cozinha e estiver no quarto, poderá não ouvir a ligação.

Um cliente poderá ligar oferecendo um novo contrato. Se ninguém atender, poderá tentar novamente, deixar uma mensagem ou contratar outra empresa, conforme a urgência.

Também existirão chamadas de emergência, cobranças bancárias, telemarketing, números desconhecidos, tentativas de fraude e chamadas perdidas.

### Cobertura de sinal

*Tópico 08.*

A cobertura de telefonia dependerá da infraestrutura instalada em Valdéria.

Sinal forte

Sinal fraco

Sem sinal

Mapa conceitual de cobertura das antenas de telefonia.

Subsolos, edifícios, regiões afastadas e determinados materiais poderão reduzir a qualidade do sinal.

Durante investigações sobrenaturais, equipamentos poderão apresentar interferências, mas somente quando houver uma causa efetivamente simulada.

### Câmera e evidências

*Tópico 08.*

O celular poderá fotografar e filmar acontecimentos reais da gameplay.

As fotografias terão data, horário, localização quando disponível, resolução e tamanho de arquivo.

Durante investigações, os jogadores poderão fotografar objetos, registrar condições ambientais, filmar manifestações, gravar depoimentos e documentar instalações.

Esses arquivos poderão ser transferidos para os computadores, anexados a relatórios científicos, compartilhados com os amigos e apresentados como evidências jurídicas.

Uma câmera ruim poderá produzir imagens pouco nítidas. A escuridão, o movimento e a distância também influenciarão a qualidade das gravações.

### Redes sociais

*Tópico 08.*

Valdéria terá suas próprias plataformas digitais.

| Aplicativo | Inspiração | Finalidade |
|--------|--------|--------|
| ValderZap | WhatsApp | Comunicação |
| Instav | Instagram | Fotografias, stories e vídeos |
| TokTak | TikTok | Vídeos curtos |
| ValderTube | YouTube | Vídeos e canais |
| FaceValder | Facebook | Comunidades e publicações |
| Y | X | Notícias, discussões e memes |
| ValderMaps | Google Maps | Navegação e estabelecimentos |
| ValderStore | Lojas de aplicativos | Instalação de aplicativos |

Os NPCs poderão publicar conteúdos relacionados às próprias vidas e aos acontecimentos do mundo.

Os jogadores também poderão criar perfis pessoais, perfis empresariais, publicar descobertas, divulgar serviços da AXIOMA e produzir conteúdo.

As redes sociais poderão gerar reputação, oportunidades comerciais, publicidade, críticas, boatos e informações falsas.

### Armazenamento e aplicativos

*Tópico 08.*

O celular seguirá a mesma lógica de armazenamento limitado dos computadores.

**Armazenamento do celular**

- 16 GB
- 32 GB
- 128 GB

Espaço utilizado

**/  GB**

Sistema operacional

**6 GB**

Aplicativos

**2,5 GB**

Fotografias

**GB**

> **Intervalo:** 0 a 10

> **Incremento:** 0.5

Vídeos

**GB**

> **Intervalo:** 0 a 10

> **Incremento:** 0.5

Simulação da demanda de armazenamento. Valores acima da capacidade representam operações solicitadas que não poderão ser concluídas.

Os aplicativos deverão ser baixados e instalados, ocupar armazenamento, consumir internet e possuir atualizações.

Aplicativos mais avançados poderão exigir hardware superior ou versões mais recentes do sistema operacional.

### Celular como objeto físico

*Tópico 08.*

O aparelho poderá ser colocado sobre uma mesa, guardado no bolso, entregue a outro jogador, esquecido em um estabelecimento, perdido, furtado ou enviado para assistência técnica.

Será possível utilizar senhas, biometria, bloqueio de tela e backups.

Se o aparelho quebrar e o jogador não tiver backup, poderá perder fotografias, documentos e outras informações armazenadas exclusivamente nele.

O chip, entretanto, poderá ser transferido para outro celular compatível, preservando o número telefônico quando possível.

### Integração com a AXIOMA

*Tópico 08.*

Conforme a empresa evoluir, os jogadores poderão desenvolver seus próprios aplicativos para o ValderOS Mobile.

Imagine criar um aplicativo que se conecta aos sensores instalados em uma residência investigada e envia uma notificação quando uma anomalia é detectada.

Ou desenvolver um sistema que permite controlar remotamente câmeras, robôs, servidores e instrumentos científicos construídos pelos próprios jogadores.

Esses aplicativos precisarão ser efetivamente programados, instalados e conectados à infraestrutura correspondente.

**Quero definir três detalhes com você antes de fechar essa mecânica:**

- Os quatro amigos começarão com celulares idênticos ou cada um terá um modelo diferente?
- Você quer que seja possível assistir a vídeos, fazer lives e publicar stories nas redes sociais dentro do jogo?
- Quer que os jogadores também possam desmontar e reparar celulares manualmente, assim como os computadores?

Proposta: implementar as três possibilidades, mantendo o mesmo princípio de liberdade, realismo e evolução tecnológica que estamos construindo.

### Celulares iniciais dos personagens

*Tópico 08.*

Os modelos específicos ainda serão definidos.

### Sistemas operacionais diferentes

*Tópico 08.*

09:41

**09:41**

Aurora, Valdéria

**ValderOS Mobile**

Inspirado no Android, aberto e personalizável.

09:41

**09:41**

Aurora, Valdéria

**OrionOS**

Inspirado no iOS, com ecossistema proprietário.

| Característica | ValderOS Mobile | OrionOS |
|--------|--------|--------|
| Personalização | Ampla | Mais restrita |
| Loja de aplicativos | ValderStore | OrionStore |
| Instalação externa | Permitida conforme configurações | Restrita |
| Fabricantes | Diversos | Orion |
| Desenvolvimento de aplicativos | SDK próprio | SDK proprietário |
| Backup | ValderCloud | OrionCloud |
| Acessórios | Diversos fabricantes | Conforme compatibilidade |

### Utilização de múltiplos celulares

*Tópico 08.*

Como você começará com dois aparelhos, eles serão completamente independentes.

- Baterias individuais.
- Armazenamentos separados.
- Aplicativos e arquivos próprios.
- Chips e números independentes, quando instalados.
- Contas sincronizáveis.
- Notificações individuais.
- Possibilidade de transferir arquivos entre aparelhos.
- Possibilidade de deixar um carregando em casa enquanto utiliza o outro.

Os demais jogadores também poderão comprar celulares adicionais futuramente. Não haverá um limite artificial de um aparelho por personagem.

Inclusive, a AXIOMA poderá desenvolver aplicativos para os dois sistemas operacionais, disponibilizá-los nas respectivas lojas e ganhar dinheiro com vendas e assinaturas.

**Só falta definir os modelos iniciais:** qual é o seu Android e qual é o seu iPhone? Podemos utilizar especificações semelhantes às dos seus aparelhos reais, com nomes fictícios dentro do jogo.

### Aparelhos iniciais de Myster

*Tópico 08.*

**Orion Phone 15**

Sistema: OrionOS

Tela: OLED 6,1″

Processador: Orion A16

RAM: 6 GB

Câmera principal: 48 MP

Conector: USB-C

Rede: 5G

**Motorix Edge 50 Fusion**

Sistema: ValderOS Mobile

Tela: pOLED 6,7″

Bateria: 5.000 mAh

Carregamento: até 68 W

Câmera principal: 50 MP

Conector: USB-C

Rede: 5G

As imagens são referências dos aparelhos reais. Os modelos do jogo terão identidade visual fictícia própria. As capacidades de armazenamento e variantes de hardware ainda serão definidas.

### Diferenças reais entre os aparelhos

*Tópico 08.*

Não será apenas uma mudança estética. Cada celular terá comportamento próprio quanto a:

- Autonomia da bateria.
- Velocidade de carregamento.
- Qualidade das fotografias e vídeos.
- Desempenho dos aplicativos.
- Compatibilidade de acessórios.
- Atualizações do sistema.
- Resistência à água.
- Disponibilidade de peças e custo de manutenção.

Também teremos lojas de celulares, assistências técnicas, venda de aparelhos usados e lançamento de novas gerações ao longo dos anos dentro do jogo.

Diferentemente dos computadores iniciais, **você já começará com dois smartphones relativamente modernos**, como parte da configuração de abertura.

A Shiyori, o PH e o Buggando começarão com aparelhos ValderOS Mobile, de modelos ainda a definir.

## 09 · ValderOS, programação e computação

### Detalhamento complementar

*Tópico 09.*

Vamos criar uma linguagem de programação exclusiva do universo, fácil de aprender, mas suficientemente poderosa para desenvolver sistemas operacionais, aplicativos, servidores, inteligência artificial, automação e equipamentos científicos.

Agora entendi exatamente o que você quer!  Você quer que a ValderScript permita criar **bibliotecas de abstração personalizadas**, encapsulando códigos complexos em comandos extremamente simples.

Assim, você poderia desenvolver toda a lógica técnica, enquanto a Shiyori utilizaria funções simplificadas para construir os próprios programas científicos, sem precisar dominar toda a programação por trás deles.

EXATAMENTE!  A AXIOMA não começará com equipamentos sobrenaturais prontos. Vocês serão os responsáveis por inventar, projetar, construir, programar, testar e aperfeiçoar cada instrumento de investigação.

Isso significa que dois grupos jogando AXIOMA poderiam desenvolver tecnologias completamente diferentes para investigar o mesmo fenômeno.

Entendi perfeitamente!  Você quer um sistema de **modelagem 3D e fabricação livre**, e não simplesmente selecionar uma carcaça pronta em um menu de crafting.

O jogador deverá projetar a carcaça de acordo com as dimensões reais da placa PCB, dos sensores, do visor, dos botões e dos demais componentes que escolheu.

### Linguagem de programação própria

*Tópico 09.*

Proposta: chamá-la de **ValderScript**, com a extensão `.vds`.

**ValderScript**

VDS — Valder Programming Language

*Simples para aprender. Poderosa para construir.*

Quero uma linguagem em português, com sintaxe intuitiva, inspirada na simplicidade do Python e na flexibilidade do JavaScript.

**Primeiro programa**

```text
mostrar("Olá, mundo!")
```

**Variáveis e condições**

```text
nome = "Myster"
temperatura = 38

se temperatura > 35 {
    mostrar("Temperatura elevada!")
} senao {
    mostrar("Temperatura normal.")
}
```

**Funções**

```text
funcao somar(a, b) {
    retornar a + b
}

resultado = somar(10, 20)

mostrar(resultado)
```

Sem ponto e vírgula obrigatório, sem declarações complicadas e sem exigir conhecimentos avançados para começar.

### Código realmente executável

*Tópico 09.*

Os códigos escritos pelos jogadores serão interpretados por um motor próprio da Valder Engine.

Não será uma mecânica em que o jogador aperta um botão e recebe um software pronto. Ele poderá escrever o programa, executar, encontrar erros, corrigir e testar.

Experimente este exemplo conceitual:

**ValderCode Studio**

sensor.vds

// Monitoramento de temperatura

temperatura = sensor.ler()

se temperatura >

[Valor de entrada indisponível]

mostrar("ALERTA!")

} senao {

mostrar("Normal")

Temperatura do sensor

**°C**

> **Intervalo:** 0 a 80

> **Incremento:** 1

[Executar programa]

TERMINAL — VDS Runtime

Demonstração simplificada da lógica proposta, não do interpretador definitivo.

### Bibliotecas nativas

*Tópico 09.*

A linguagem possuirá bibliotecas integradas aos sistemas da simulação.

| Biblioteca | Finalidade |
|--------|--------|
| `sistema` | Processos e hardware |
| `arquivos` | Manipulação de arquivos |
| `rede` | Comunicação entre dispositivos |
| `banco` | Bancos de dados |
| `interface` | Interfaces gráficas |
| `matematica` | Cálculos matemáticos |
| `eletronica` | Circuitos e componentes |
| `sensores` | Leitura de instrumentos |
| `robotica` | Controle de robôs |
| `neural` | Redes neurais |
| `audio` | Gravação e processamento sonoro |
| `imagem` | Processamento de imagens |
| `tempo` | Temporizadores e agendamentos |
| `seguranca` | Autenticação e criptografia |

Novas bibliotecas poderão ser desenvolvidas pelos próprios jogadores e compartilhadas ou comercializadas.

### Desenvolvimento de interfaces gráficas

*Tópico 09.*

Criar uma interface também deverá ser simples.

```text
importar interface

janela = interface.criar("AXIOMA Monitor")

janela.tamanho(800, 600)
janela.cor("#151520")

janela.texto("Sistema de monitoramento")

botao = janela.botao("Iniciar")

quando botao.clicar {
    mostrar("Monitoramento iniciado!")
}

janela.abrir()
```

**AXIOMA Monitor**

**Sistema de monitoramento**

Aplicativo desenvolvido em ValderScript

Também teremos um editor visual de interfaces, permitindo arrastar botões, imagens, textos e outros componentes. O editor poderá gerar automaticamente o código correspondente.

### ValderCode Studio

*Tópico 09.*

A IDE deverá ser um aplicativo completo dentro do ValderOS.

ValderCode Studio

Arquivo　Editar　Executar　Ferramentas　Ajuda

ValderScript · UTF-8

0 erros · 0 avisos

Mockup conceitual da IDE.

O ValderCode terá autocomplete, destaque de sintaxe, depurador, terminal integrado, gerenciador de projetos, documentação, ferramentas de teste, compilador, controle de versões e editor visual.

### Integração com equipamentos reais da simulação

*Tópico 09.*

Aqui está o grande diferencial.

Um programa não poderá simplesmente inventar dados de um sensor que não existe. Os jogadores precisarão adquirir ou construir o equipamento, conectá-lo, instalar seus drivers e estabelecer a comunicação.

Se o cabo for desconectado, a comunicação cairá. Se o sensor estiver defeituoso, poderá enviar medições incorretas. Se o computador desligar, o programa deixará de executar.

### Consumo computacional

*Tópico 09.*

Os programas terão consumo de processamento, memória RAM, armazenamento, rede e energia dentro da simulação.

**Gerenciador de tarefas — ValderOS**

| Processo | CPU | RAM |
|--------|--------|--------|

Exemplo de computador com 4 GB de RAM sob carga elevada.

O desempenho será calculado pelo hardware virtual do personagem, sem exigir que o computador real do jogador execute uma carga equivalente.

### Comercialização de software

*Tópico 09.*

A AXIOMA poderá desenvolver e vender sistemas de gestão, aplicativos financeiros, softwares de segurança, jogos, inteligência artificial, ferramentas científicas, sistemas de automação e bibliotecas de programação.

Poderá trabalhar com licenças vitalícias, assinaturas mensais, software gratuito, código aberto, contratos personalizados e manutenção remunerada.

Os clientes poderão encontrar bugs, solicitar suporte, avaliar negativamente o produto ou exigir novas funcionalidades.

### Aprendizado da linguagem

*Tópico 09.*

A diretriz é que até um jogador que nunca programou consiga aprender ValderScript durante a campanha.

Teremos documentação acessível dentro do ValderOS, cursos, tutoriais interativos, exemplos executáveis, bibliotecas públicas e fóruns de desenvolvedores NPCs.

A linguagem também possuirá mensagens de erro em português, explicando onde está o problema.

### Segurança da execução

*Tópico 09.*

A ValderScript terá interpretador próprio, isolado do computador real e limitado aos recursos autorizados do universo do jogo.

Isso permitirá criar programas genuinamente funcionais sem comprometer o servidor multiplayer ou os dispositivos reais dos jogadores.

Minha intenção é que a **ValderScript seja a linguagem universal do AXIOMA**, desde um simples programa de calculadora até o controle de um laboratório científico inteiro.

Ainda precisamos aprofundar o desenvolvimento de inteligência artificial, programação de microcontroladores, criação de sistemas operacionais e servidores. Quero que essas possibilidades sejam realmente jogáveis, não apenas habilidades desbloqueadas em uma árvore de progressão.

### Encapsulamento e bibliotecas personalizadas

*Tópico 09.*

A linguagem terá sintaxe em inglês por padrão, mas permitirá criar funções, métodos e bibliotecas com nomes em qualquer idioma suportado.

**Código original**

```javascript
console.log("Olá")
```

**Encapsulamento personalizado**

Podemos criar uma sintaxe própria da ValderScript, muito próxima da que você sugeriu:

```javascript
library mostrar {

    mensagem(content) {
        console.log(content)
    }

}
```

**Utilização pela Shiyori**

```javascript
import mostrar

mostrar.mensagem("Olá")
```

Resultado:

```text
Olá
```

Mas quero levar esse conceito muito além de mensagens simples.

### Bibliotecas científicas

*Tópico 09.*

Imagine que você desenvolva uma biblioteca chamada `biomedicina` para a Shiyori.

Internamente, ela pode conter centenas de linhas de código, cálculos matemáticos, comunicação com equipamentos e processamento de dados.

Porém, a Shiyori precisaria escrever apenas:

```javascript
import biomedicina

amostra = biomedicina.coletar("sensor01")

resultado = biomedicina.analisar(amostra)

biomedicina.relatorio(resultado)
```

Ela não precisaria conhecer toda a complexidade interna da biblioteca para utilizá-la.

**Shiyori**

Código simplificado

`biomedicina.analisar(amostra)`

**Biblioteca desenvolvida por Myster**

### Encapsulamento em múltiplas camadas

*Tópico 09.*

Uma biblioteca também poderá utilizar outras bibliotecas.

```javascript
import sensors
import mathematics
import database

library laboratory {

    analyze(sample) {
        data = sensors.read(sample)
        result = mathematics.average(data)

        database.save("analysis", result)

        return result
    }

}
```

Outro jogador poderá encapsular ainda mais:

```javascript
import laboratory

library axioma {

    research(sample) {
        return laboratory.analyze(sample)
    }

}
```

E o código final seria simplesmente:

```javascript
axioma.research("sample01")
```

Não haverá um número fixo de camadas de abstração, apenas limites computacionais para impedir recursão infinita e sobrecarga.

### Parâmetros opcionais

*Tópico 09.*

Também será possível definir valores padrão para facilitar a utilização.

```javascript
library monitor {

    temperature(sensor, limit = 35) {

        value = sensor.read()

        if value > limit {
            console.log("ALERT")
        }

        return value
    }

}
```

O jogador poderá utilizar tanto:

```javascript
monitor.temperature(sensor01)
```

Quanto:

```javascript
monitor.temperature(sensor01, 50)
```

### ValderPackage

*Tópico 09.*

Proposta: um gerenciador de pacotes inspirado no NPM, mas exclusivo da ValderScript.

Os jogadores poderão publicar suas próprias bibliotecas em um repositório central.

**ValderPackage**

Buscar bibliotecas...

Exemplo conceitual do repositório de bibliotecas.

Instalação pelo terminal:

```bash
vpm install @axioma/biomedicina
```

Utilização:

```javascript
import biomedicina from "@axioma/biomedicina"

As bibliotecas poderão ser públicas, privadas, gratuitas, pagas, exclusivas da AXIOMA ou compartilhadas somente com determinados jogadores.

Terão versões, dependências, documentação, atualizações e compatibilidade com diferentes versões da linguagem.
```

### Autocomplete inteligente

*Tópico 09.*

Quando a Shiyori digitar `biomedicina.` na IDE, aparecerão automaticamente as funções que você disponibilizou.

import biomedicina

biomedicina.&#124;

O próprio desenvolvedor da biblioteca poderá escrever a documentação que aparecerá no autocomplete.

### Linguagem evolutiva

*Tópico 09.*

Essa é a parte que considero mais interessante: vocês mesmos poderão transformar a experiência de programação dentro do AXIOMA.

| Camada | Responsabilidade |
|--------|--------|
| ValderScript Core | Sintaxe e operações fundamentais |
| ValderScript SDK | Acesso aos recursos autorizados da engine |
| Bibliotecas públicas | Funcionalidades disponíveis no mercado |
| Bibliotecas AXIOMA | Tecnologias proprietárias da empresa |
| Bibliotecas individuais | Abstrações criadas por cada jogador |
| Aplicações finais | Softwares, pesquisas e automações |

Os comandos internos continuarão sendo executados de verdade pelo interpretador isolado. Encapsular um código não eliminará seu consumo computacional nem permitirá ignorar as limitações físicas dos equipamentos.

A sintaxe apresentada ainda é uma proposta, não uma implementação definitiva.

**Vocês não ficarão limitados às ferramentas que nós desenvolvermos para o jogo. Poderão desenvolver as próprias ferramentas, criar abstrações e construir um ecossistema tecnológico inteiramente de vocês dentro do AXIOMA.**

### Engenharia eletrônica e desenvolvimento de equipamentos

*Tópico 09.*

Teremos um sistema de engenharia eletrônica integrado à Valder Engine e à ValderScript.

**Componentes eletrônicos**

Também teremos diodos, indutores, cristais osciladores, amplificadores, receptores infravermelhos, sensores de pressão, módulos de comunicação, fusíveis, conectores, fios e placas de circuito impresso.

Cada componente possuirá especificações próprias: tensão, corrente, resistência, tolerância, frequência, precisão, temperatura de operação, consumo, durabilidade e preço.

Não serão ingredientes genéricos de crafting.

### Bancada de engenharia eletrônica

*Tópico 09.*

Os jogadores precisarão montar seu próprio espaço de desenvolvimento, começando com equipamentos básicos e evoluindo para um laboratório profissional.

| Instrumento | Finalidade |
|--------|--------|
| Ferro de solda | Soldagem de componentes |
| Multímetro | Medição elétrica |
| Protoboard | Prototipagem de circuitos |
| Fonte de bancada | Alimentação controlada |
| Osciloscópio | Análise de sinais elétricos |
| Gerador de funções | Produção de sinais de teste |
| Analisador lógico | Análise de comunicação digital |
| Estação de solda | Montagem e manutenção |
| Impressora 3D | Fabricação de carcaças |
| Microscópio eletrônico de bancada | Inspeção de circuitos e soldas |

Inicialmente, vocês talvez não tenham dinheiro para adquirir todos esses instrumentos. Precisarão escolher cuidadosamente onde investir.

### Montagem manual de circuitos

*Tópico 09.*

Quero um editor de circuitos funcional, no qual vocês possam posicionar componentes, conectar fios e testar o comportamento elétrico.

**ValderCircuit Studio**

Projeto 001

Tensão da fonte

**V**

> **Intervalo:** 0 a 12

> **Incremento:** 0.5

Resistor instalado

- 100 Ω
- 220 Ω
- 470 Ω
- 1 kΩ

Corrente estimada

**mA**

Estado do LED

Protótipo interativo conceitual, com modelo simplificado de LED de 2 V e corrente nominal de 20 mA.

Na versão definitiva, os circuitos serão avaliados por um simulador elétrico, com curtos-circuitos, quedas de tensão, dissipação térmica, polaridade, ruídos e falhas de componentes.

### Programação de microcontroladores

*Tópico 09.*

Os microcontroladores possuirão memória, processamento, pinos digitais, entradas analógicas e interfaces de comunicação.

A ValderScript permitirá programá-los diretamente.

```javascript
import gpio
import time

gpio.mode(2, OUTPUT)

loop {
    gpio.write(2, HIGH)
    time.wait(500)

    gpio.write(2, LOW)
    time.wait(500)
}
```

Esse código fará um LED fisicamente conectado ao pino correspondente piscar.

Se o jogador conectar o LED ao pino errado, o programa não funcionará como esperado.

Também será possível criar bibliotecas próprias para simplificar o processo:

```javascript
import axioma

axioma.led.blink(2, 500)
```

O código encapsulado produzirá o mesmo comportamento.

### Primeiro equipamento de investigação sobrenatural

*Tópico 09.*

Não haverá uma receita obrigatória. Vocês precisarão decidir quais grandezas investigar e como construir seus instrumentos.

**AXIOMA — Protótipo experimental 01**

Exemplo conceitual de um instrumento que os jogadores poderiam construir. Não será entregue pronto nem será uma receita obrigatória.

Um equipamento experimental poderá combinar diferentes sensores:

| Sensor | Grandeza observada |
|--------|--------|
| Magnetômetro | Campo magnético |
| Termistor | Temperatura |
| Microfone | Ondas sonoras |
| Acelerômetro | Vibrações e movimento |
| Fotodiodo | Intensidade luminosa |
| Sensor de pressão | Pressão atmosférica |
| Sensor infravermelho | Radiação infravermelha |
| Receptor RF | Sinais de radiofrequência |

Esses sensores medirão as grandezas simuladas pela engine. Nenhum deles terá uma função mágica de detectar fantasmas automaticamente.

### Desenvolvimento científico real dentro do jogo

*Tópico 09.*

1. **Identificar um problema**

   Observar acontecimentos e formular hipóteses.
2. **Projetar o equipamento**

   Escolher sensores, componentes e arquitetura.
3. **Comprar os materiais**

   Pesquisar preços, qualidade e compatibilidade.
4. **Montar o circuito**

   Posicionar componentes, conectar e soldar.
5. **Programar o firmware**

   Desenvolver o código em ValderScript.
6. **Testar e calibrar**

   Comparar medições com referências conhecidas.
7. **Construir a carcaça**

   Adaptar dimensões, alimentação e proteção.
8. **Realizar testes em campo**

   Coletar evidências em investigações reais.
9. **Aperfeiçoar o projeto**

   Corrigir falhas e desenvolver novas versões.

### Liberdade para inventar

*Tópico 09.*

Vocês poderão criar equipamentos portáteis, estações de monitoramento, câmeras experimentais, drones, robôs exploradores, sensores sem fio, sistemas de comunicação, instrumentos biomédicos e dispositivos que ainda nem imaginamos.

Será possível desmontar equipamentos comerciais e reaproveitar componentes, inclusive retirar peças de celulares, computadores e eletrodomésticos defeituosos.

Também poderão patentear invenções dentro de Valdéria, fabricar equipamentos em escala industrial e comercializá-los.

### Integração entre os amigos

*Tópico 09.*

O sistema permitirá dividir naturalmente o desenvolvimento, sem impor classes.

- **Myster:** poderá desenvolver firmware, arquitetura e bibliotecas.
- **Shiyori:** poderá aplicar seus conhecimentos biomédicos, analisar dados e formular hipóteses.
- **PH:** poderá desenvolver soluções tecnológicas e instrumentação.
- **Buggando:** poderá desenvolver aplicações, interfaces e automações.

Todos poderão aprender e executar qualquer uma dessas atividades.

### Falhas e descobertas

*Tópico 09.*

Um equipamento poderá funcionar perfeitamente e ainda assim levar vocês a uma conclusão errada.

Uma alteração como essa poderá ser causada por um eletrodoméstico, uma falha elétrica, interferência de outro equipamento, erro de calibração ou algum fenômeno desconhecido do universo.

Caberá a vocês descobrir.

**A regra fundamental é que a engine fornecerá os fenômenos físicos e os componentes fundamentais. Os jogadores serão responsáveis por criar as tecnologias que permitirão compreender esses fenômenos.**

Esse será um dos grandes diferenciais do AXIOMA. Vocês não serão simplesmente investigadores sobrenaturais equipados com ferramentas prontas. Serão os cientistas e engenheiros responsáveis por desenvolver uma área inteira de conhecimento dentro daquele universo.

### ValderCAD Studio

*Tópico 09.*

Teremos um software de modelagem tridimensional dentro do ValderOS, inspirado em ferramentas de engenharia e desenho industrial.

Mesmo que o AXIOMA seja um jogo 2D, o aplicativo de engenharia poderá utilizar visualização tridimensional dos projetos.

**ValderCAD Studio**

EMF-001

- Interior / PCB
- Carcaça fechada

Largura

**mm**

> **Intervalo:** 45 a 100

Comprimento

**mm**

> **Intervalo:** 80 a 160

Profundidade

**mm**

> **Intervalo:** 10 a 50

Demonstração paramétrica simplificada. No jogo, a geometria será livre, com ferramentas próprias de modelagem e validação de encaixes.

### Liberdade total de modelagem

*Tópico 09.*

Não haverá uma lista limitada de formatos disponíveis. Os jogadores poderão criar suas próprias geometrias.

O ValderCAD permitirá:

- Desenhar formas livres, curvas e polígonos.
- Extrudar superfícies e criar volumes.
- Unir, cortar e perfurar objetos.
- Definir espessuras de paredes.
- Criar roscas, encaixes e suportes.
- Projetar dobradiças e tampas removíveis.
- Arredondar bordas.
- Gravar textos, logotipos e números de série.
- Importar as dimensões dos componentes eletrônicos.
- Trabalhar com precisão de décimos de milímetro.

A precisão de fabricação será independente dos blocos de 10 centímetros utilizados na construção do mundo.

### Encaixe físico dos componentes

*Tópico 09.*

**Vista explodida — equipamento EMF**

Carcaça superior, visor, placa eletrônica e base com suportes internos.

Cada componente ocupará um volume físico. Se a carcaça for muito pequena, a placa simplesmente não encaixará.

Se o visor estiver desalinhado, ficará parcialmente escondido. Se a abertura USB estiver na posição errada, não será possível conectar o cabo. Se os capacitores forem altos demais, a tampa não fechará.

O jogador poderá corrigir o projeto e imprimir uma nova versão.

### Impressoras 3D funcionais

*Tópico 09.*

Teremos diversos modelos de impressoras, desde equipamentos domésticos baratos até impressoras industriais.

| Característica | Básica | Profissional | Industrial |
|--------|--------|--------|--------|
| Volume de impressão | 180³ mm | 300³ mm | 600³ mm |
| Altura mínima de camada | 0,20 mm | 0,08 mm | 0,05 mm |
| Temperatura máxima do bico | 240 °C | 300 °C | 400 °C |
| Nivelamento | Manual | Automático | Avançado |
| Múltiplas cores | Não | Opcional | Sim |
| Câmara fechada | Não | Sim | Sim |

Especificações ilustrativas para posterior balanceamento.

As impressoras precisarão de energia, filamento, manutenção, calibração e espaço físico para instalação.

### Processo de impressão

*Tópico 09.*

**ValderPrint — Fatiador**

- 0,12 mm
- 0,20 mm
- 0,28 mm

Preenchimento interno

**%**

> **Intervalo:** 5 a 100

> **Incremento:** 5

Massa de referência da peça

**g**

> **Intervalo:** 20 a 300

> **Incremento:** 5

Filamento estimado

**g**

Custo do material

**¤**

Tempo no jogo

**h min**

Tempo real em velocidade normal

**min**

Estimativa conceitual simplificada, sem suportes, aquecimento ou custo de energia. O fatiador definitivo calculará a geometria real.

A impressão acontecerá fisicamente, camada por camada. Enquanto a impressora estiver funcionando, os jogadores poderão realizar outras atividades.

Se acabar o filamento, faltar energia ou ocorrer um problema mecânico, a impressão poderá ser interrompida.

### Materiais de fabricação

*Tópico 09.*

| Material | Característica |
|--------|--------|
| PLA | Econômico e fácil de imprimir |
| PETG | Resistente e versátil |
| ABS | Maior resistência térmica |
| TPU | Flexível |
| Nylon | Resistente ao desgaste |
| Policarbonato | Alta resistência mecânica e térmica |
| Filamento condutivo | Aplicações elétricas limitadas |
| Filamento translúcido | Visores e difusores luminosos |

Os jogadores poderão escolher cores, acabamentos e combinar materiais quando a impressora permitir.

A escolha do material também influenciará o funcionamento do equipamento. Uma carcaça inadequada poderá deformar com o calor ou prejudicar a recepção de determinados sinais.

### Fabricação sem restrições de receitas

*Tópico 09.*

A impressora não será exclusiva para equipamentos científicos. Vocês poderão fabricar suportes de celular, peças de reposição, organizadores, engrenagens, carcaças de robôs, hélices, miniaturas, puxadores, dobradiças e objetos decorativos.

Poderão inclusive projetar peças para vender no Mercado Valder ou disponibilizar os arquivos digitais para outros consumidores.

### Ecossistema de engenharia AXIOMA

*Tópico 09.*

**Equipamento físico funcional**

Projetado, programado, fabricado e montado pelos jogadores.

Todos esses softwares compartilharão informações entre si. Ao finalizar o projeto da PCB, será possível importar suas dimensões e a posição dos componentes diretamente no ValderCAD, evitando ter que medir tudo novamente.

**Não haverá formatos predefinidos nem receitas obrigatórias. A liberdade de criação será limitada pelas leis físicas, pelos materiais disponíveis e pela capacidade dos equipamentos — não por uma lista de objetos que o jogo permite fabricar.**

### Modelagem intuitiva e livre

*Tópico 09.*

A interface será inspirada na simplicidade do Tinkercad e nas ferramentas de extrusão do SketchUp.

**ValderCAD Studio**

Projeto 001

Altura da extrusão

**mm**

> **Intervalo:** 5 a 65

Espessura das paredes

**mm**

> **Intervalo:** 1 a 8

> **Incremento:** 0.5

Mockup interativo simplificado. Experimente desenhar, extrudar e escavar a peça.

### Ferramentas de modelagem

*Tópico 09.*

Também teremos ferramentas de rotação, escala, alinhamento, chanfro, edição de vértices, agrupamento e duplicação.

### Modelagem com mouse

*Tópico 09.*

O fluxo de trabalho deverá ser extremamente natural:

1. Desenhar uma forma com o mouse.
2. Clicar na superfície.
3. Puxar para cima para extrudar.
4. Desenhar outra forma sobre a superfície.
5. Empurrar para dentro para criar um recorte.
6. Arredondar as bordas.
7. Salvar e enviar para impressão.

O jogador poderá trabalhar visualmente ou digitar medidas exatas quando precisar de precisão.

### Assistência inteligente de modelagem

*Tópico 09.*

Para facilitar ainda mais, teremos encaixe automático de pontos, alinhamento de superfícies, guias de distância, centralização, histórico de alterações, desfazer e refazer, réguas e detecção de colisões.

Será possível importar um componente eletrônico para o projeto e utilizá-lo como referência para criar sua abertura.

Por exemplo, selecionar um visor LCD, posicioná-lo sobre a carcaça e utilizar a ferramenta **Criar recorte a partir do componente**. O software utilizará suas dimensões para gerar a abertura, com a folga escolhida pelo jogador.

### Liberdade estética

*Tópico 09.*

Esses são apenas exemplos. Vocês poderão criar equipamentos assimétricos, cilíndricos, ergonômicos, com empunhaduras, formatos completamente inusitados e identidade visual própria.

Inclusive, as peças fabricadas deverão gerar representações visuais correspondentes dentro do mundo 2D, respeitando o formato, as dimensões, as cores e os componentes externos definidos no projeto.

**Não quero que vocês imprimam uma carcaça personalizada e recebam um sprite genérico. O equipamento deverá ter a aparência que vocês projetaram.**

Essa geração visual será um requisito técnico da Valder Engine, assim como a validação geométrica, a simulação de encaixes e a fabricação. Ainda estamos definindo as mecânicas, sem iniciar a implementação.

## 10 · Inteligência artificial e robótica

### Desenvolvimento de inteligência artificial

*Tópico 10.*

Os jogadores terão três possibilidades de desenvolvimento:

**Utilizar modelos existentes**

Baixar modelos disponíveis na internet de Valdéria e desenvolver aplicações utilizando bibliotecas existentes.

**Desenvolver modelos próprios**

Construir arquiteturas, preparar datasets e treinar redes neurais utilizando ferramentas matemáticas existentes.

**Desenvolver tudo do zero**

Criar o motor matemático, arquitetura neural, treinamento, inferência, gerenciamento de memória e otimizações computacionais.

Nenhum desses caminhos será obrigatório.

### ValderNeural Studio

*Tópico 10.*

Um ambiente visual para desenvolver, visualizar e acompanhar redes neurais.

**ValderNeural Studio**

Architecture Lab

Neurônios de entrada

> **Intervalo:** 1 a 8

Camadas ocultas

> **Intervalo:** 1 a 5

Neurônios por camada

> **Intervalo:** 2 a 12

Neurônios de saída

> **Intervalo:** 1 a 6

Taxa de aprendizado

- 0.01
- 0.001
- 0.0001

Total de neurônios

Parâmetros treináveis

Simulador conceitual de uma arquitetura totalmente conectada, incluindo pesos e biases.

Também será possível desenvolver arquiteturas muito mais avançadas diretamente em ValderScript.

### Programação neural

*Tópico 10.*

Utilizando uma biblioteca existente:

```javascript
import neural

model = neural.create()

model.dense(4, 64)
model.activation("relu")
model.dense(64, 32)
model.activation("relu")
model.dense(32, 3)

model.train(dataset, epochs = 100)

model.save("axioma.vmodel")
```

Ou desenvolvendo as próprias operações matemáticas:

```javascript
library myNeural {

    neuron(inputs, weights, bias) {

        result = bias

        for i in range(inputs.length) {
            result += inputs[i] * weights[i]
        }

        return max(0, result)
    }
}
```

Vocês poderão encapsular toda a complexidade matemática em bibliotecas próprias, como aprovamos na mecânica anterior.

### Arquiteturas disponíveis

*Tópico 10.*

| Arquitetura | Aplicação possível |
|--------|--------|
| MLP | Classificação e reconhecimento de padrões |
| CNN | Visão computacional |
| RNN | Processamento de sequências |
| LSTM | Dados temporais |
| Transformer | Linguagem e processamento multimodal |
| MoE | Modelos com especialistas |
| Autoencoder | Detecção de anomalias |
| Aprendizado por reforço | Comportamento robótico |

Os jogadores também poderão experimentar arquiteturas híbridas e desenvolver estruturas inéditas.

### Datasets próprios

*Tópico 10.*

Os dados poderão ser adquiridos, coletados ou produzidos pelos jogadores.

Imagine a AXIOMA passando várias noites coletando informações durante uma investigação.

**AXIOMA — Dataset experimental**

Investigação residencial 001

Armazenamento simulado

**4,82 GB**

Exemplo fictício de dados coletados durante uma investigação.

A qualidade dos dados influenciará diretamente os resultados. Dados incompletos, sensores defeituosos e classificações incorretas poderão prejudicar o aprendizado.

### Treinamento e desempenho

*Tópico 10.*

O treinamento acontecerá durante o tempo da simulação, consumindo recursos do computador.

**AXIOMA Neural Engine**

Exemplo de treinamento

Etapa 1.840 / 5.000

Métricas ilustrativas da interface de treinamento.

Teremos checkpoints, backups, retomada de treinamento, otimização, quantização, avaliação, comparação de modelos e gerenciamento de datasets.

Se faltar energia durante o treinamento, vocês poderão perder o progresso realizado após o último checkpoint salvo.

### Infraestrutura computacional

*Tópico 10.*

**Servidor de inteligência artificial**

Quantidade de GPUs

> **Intervalo:** 1 a 6

Horas de funcionamento por dia no jogo

**h**

> **Intervalo:** 1 a 24

Tarifa de energia por kWh

**¤**

> **Intervalo:** 0.4 a 1.5

> **Incremento:** 0.05

Potência sob carga

**W**

VRAM total instalada

**GB**

Energia mensal

**kWh**

Custo mensal

**¤**

Simulação simplificada com GPUs de 16 GB e 250 W. A memória não será automaticamente compartilhada: dependerá da arquitetura e do software.

Vocês poderão montar servidores, racks, sistemas de refrigeração, nobreaks, clusters computacionais e até data centers próprios.

Toda essa infraestrutura afetará a conta de energia da AXIOMA.

### Construção de robôs

*Tópico 10.*

Assim como os equipamentos de investigação, os robôs serão construídos integralmente pelos jogadores.

Exemplo de robô explorador. A geometria, eletrônica e programação serão definidas pelos jogadores.

O jogador precisará projetar o chassi no ValderCAD, imprimir ou fabricar as peças, instalar motores, rodas, baterias, engrenagens, sensores, câmeras, placas eletrônicas e programar o funcionamento.

### Física dos robôs

*Tópico 10.*

Cada robô terá características físicas próprias.

| Propriedade | Consequência |
|--------|--------|
| Peso | Consumo energético e mobilidade |
| Torque dos motores | Capacidade de vencer obstáculos |
| Centro de gravidade | Estabilidade e risco de tombar |
| Diâmetro das rodas | Mobilidade em diferentes terrenos |
| Capacidade da bateria | Autonomia |
| Material do chassi | Resistência e durabilidade |
| Qualidade da antena | Alcance da comunicação |
| Potência computacional | Capacidade de processamento |

Um robô poderá ficar preso, tombar, perder sinal, quebrar uma roda ou ficar sem bateria durante uma exploração.

### Programação robótica

*Tópico 10.*

Os robôs poderão ser controlados manualmente ou programados para funcionar autonomamente.

```javascript
import robotics
import sensors

robot = robotics.connect("Explorer01")

loop {

    distance = sensors.ultrasonic.read()

    if distance > 30 {
        robot.move.forward(50)
    } else {
        robot.move.stop()
        robot.turn.right(90)
    }

    time.wait(100)
}
```

E vocês poderão encapsular toda essa lógica:

```javascript
import axioma

axioma.robot.explore("Explorer01")
```

Desde que tenham desenvolvido a biblioteca correspondente.

### Drones

*Tópico 10.*

**Laboratório de desenvolvimento de drones**

Capacidade da bateria

**mAh**

> **Intervalo:** 1000 a 12000

> **Incremento:** 500

Corrente média em voo

**A**

> **Intervalo:** 5 a 40

Reserva de segurança

**%**

> **Intervalo:** 10 a 40

> **Incremento:** 5

Autonomia estimada

**minutos de voo**

Modelo conceitual simplificado. O cálculo definitivo dependerá do peso, motores, hélices, vento e eficiência da bateria.

Os drones poderão transportar câmeras, sensores térmicos, instrumentos eletromagnéticos e módulos de comunicação.

Serão úteis para explorar telhados, terrenos, estruturas abandonadas e locais de difícil acesso.

### Inteligência artificial aplicada às investigações

*Tópico 10.*

A AXIOMA poderá desenvolver uma IA para cruzar dados de diferentes equipamentos.

**Modelo neural AXIOMA**

Correlação e reconhecimento de padrões

**Relatório experimental**

Alterações simultâneas identificadas em três instrumentos.

Origem do fenômeno indeterminada.

Recomendada coleta adicional de dados.

A inteligência artificial não terá acesso privilegiado aos segredos da engine. Ela somente poderá analisar os dados efetivamente disponibilizados pelos jogadores.

Poderá cometer erros, gerar falsos positivos e formular hipóteses incorretas.

### Inteligências artificiais autônomas

*Tópico 10.*

Também será possível criar assistentes digitais próprios, capazes de conversar, utilizar ferramentas, memorizar informações, controlar equipamentos, executar programas e monitorar instalações.

Esses sistemas dependerão de permissões, memória, software, capacidade computacional e energia.

Uma IA poderá monitorar o laboratório durante a madrugada e enviar uma mensagem pelo ValderZap quando identificar uma alteração significativa em algum instrumento.

### Viabilidade técnica

*Tópico 10.*

Para preservar o desempenho do AXIOMA no navegador, teremos execução matemática real para redes neurais pequenas e experimentos controlados. Modelos gigantescos terão custos, treinamento e desempenho simulados de forma coerente, sem exigir dezenas de gigabytes de memória do computador real.

Essa distinção deverá ser transparente: nenhum treinamento simulado poderá ser apresentado como treinamento neural real.

**Quero acrescentar uma possibilidade especialmente interessante:** que vocês possam desenvolver robôs fisicamente modulares, com braços articulados, garras, pernas, juntas, câmeras móveis e mecanismos completamente personalizados.

Assim, futuramente, vocês poderiam construir até robôs humanoides do zero, projetando o corpo, a eletrônica, o sistema nervoso computacional e a inteligência artificial responsável por controlá-los.

### Detalhamento complementar

*Tópico 10.*

Já na robótica, teremos que fabricar os dois equipamentos: o robô e o controle remoto, incluindo seus respectivos circuitos e firmwares.

MEU DEUS, !  Vamos desenvolver a Shiyori dentro de um jogo em que a própria Shiyori é uma das fundadoras da empresa.

Isso pode se tornar um dos maiores marcos tecnológicos da AXIOMA.

### Inteligência artificial simplificada

*Tópico 10.*

A ValderScript terá uma biblioteca neural nativa com comandos extremamente intuitivos.

**Criando uma inteligência artificial**

```javascript
import ai

model = ai.create("Axioma")

model.type("assistant")
model.memory(true)
model.language("portuguese")

model.train("dataset.vds")
model.save()
```

**Conversando com a IA**

```javascript
import ai

model = ai.load("Axioma")

response = model.ask("Como estão os sensores?")

console.log(response)
```

**Ensinando novos conhecimentos**

```javascript
model.learn("documentos/biomedicina")
model.learn("relatorios/investigacoes")
model.learn("manual_emf.pdf")
```

O sistema utilizará métodos de aprendizado ou recuperação de conhecimento adequados ao tipo de dado. Adicionar um documento não significará necessariamente retreinar todos os pesos do modelo.

### Criação de IA por interface visual

*Tópico 10.*

Também será possível criar modelos sem escrever praticamente nenhuma linha de código.

**ValderAI Studio**

Criar novo modelo

Nome da inteligência artificial

Especialidade

- Assistente geral
- Análise científica
- Controle robótico
- Detecção de anomalias
- Biomedicina

Tamanho do modelo

10M — Experimental

100M — Básico

1B — Intermediário

7B — Avançado

35B — Grande porte

**Capacidades desejadas**

Origem dos dados

- Dataset local
- Dados dos instrumentos
- Documentos científicos
- Dataset adquirido

**Código gerado automaticamente**

import ai

model = ai.create()
model.type("")
model.parameters()
model.memory()
model.tools()
model.vision()
model.audio()
model.train(dataset="")
model.save()

[Copiar código]

Mockup interativo. A interface gera código conceitual da ValderScript; as capacidades dependerão da arquitetura, dos dados e do hardware disponíveis no jogo.

A Shiyori, por exemplo, poderá desenvolver uma inteligência artificial especializada em biomedicina sem precisar implementar manualmente tensores, gradientes e funções de ativação.

Esses recursos continuarão disponíveis no modo avançado.

### Fabricação de controles remotos

*Tópico 10.*

O controle remoto não será um acessório que aparece automaticamente quando o robô é construído.

Ele será outro equipamento, completamente independente.

Controle e robô com circuitos, baterias, comunicação e programação independentes.

### Componentes dos dois dispositivos

*Tópico 10.*

| Controle remoto | Robô |
|--------|--------|
| Microcontrolador | Microcontrolador |
| Módulo transceptor RF | Módulo transceptor RF |
| Joysticks | Motores |
| Botões | Drivers de motores |
| Display LCD | Sensores |
| LEDs | Atuadores |
| Antena | Antena |
| Bateria | Bateria |
| PCB personalizada | PCB personalizada |
| Carcaça impressa | Chassi fabricado |
| Firmware do controle | Firmware do robô |

Os jogadores poderão definir a quantidade e a localização dos botões, joysticks, interruptores e visores.

Inclusive, poderão criar controles com telas grandes para exibir imagens das câmeras instaladas nos robôs.

### Programação do controle remoto

*Tópico 10.*

O código do controle deverá ler os comandos físicos e transmiti-los ao robô.

```javascript
import gpio
import joystick
import radio

radio.connect("Explorer01")

loop {
    x = joystick.read("X")
    y = joystick.read("Y")

    radio.send("movement", x, y)

    if gpio.read(5) == HIGH {
        radio.send("camera", true)
    }

    time.wait(20)
}
```

### Programação do robô

*Tópico 10.*

O robô deverá possuir seu próprio firmware para receber e interpretar os comandos.

```javascript
import radio
import motor
import camera

radio.listen("Explorer01")

on radio.receive("movement", x, y) {
    motor.left(y + x)
    motor.right(y - x)
}

on radio.receive("camera", enabled) {
    camera.power(enabled)
}

on radio.disconnected {
    motor.stop()
}
```

Esse último evento é importante: se vocês não programarem um comportamento seguro para a perda de sinal, o robô poderá continuar executando o último comando recebido.

### Teste interativo de comunicação

*Tópico 10.*

**Valder Robotics — Teste de bancada**

Frequência TX

- 2,4 GHz
- 5,8 GHz

Frequência RX

- 2,4 GHz
- 5,8 GHz

Distância simulada

**m**

> **Intervalo:** 1 a 150

Diagnóstico da comunicação

Motores:

Câmera:

Demonstração conceitual do protocolo, com alcance simplificado de 100 metros e parada automática programada.

### Protocolos de comunicação personalizados

*Tópico 10.*

Vocês também poderão desenvolver os próprios protocolos de comunicação.

Cada equipamento poderá utilizar radiofrequência, Bluetooth fictício, Wi-Fi, infravermelho, comunicação serial ou conexão por cabo.

Será necessário configurar endereçamento, frequência, transmissão, recepção, interpretação dos comandos e tratamento de erros.

Porém, para facilitar, a linguagem oferecerá bibliotecas nativas que encapsulam essas operações.

```javascript
import robotics

controller = robotics.controller("Explorer01")

controller.joystick("A", "movement")
controller.button(5, "camera")
controller.display("battery")

controller.start()
```

### Telemetria do robô

*Tópico 10.*

O controle também poderá receber informações enviadas pelo robô.

**AXIOMA Remote Controller**

Exemplo de interface criada pelos próprios jogadores.

Essas informações só estarão disponíveis se os sensores estiverem instalados e se os dois firmwares tiverem sido programados para transmitir e receber os dados.

**A inteligência artificial não será obrigatória para construir robôs.** Poderemos construir desde um simples carrinho controlado remotamente até um robô explorador completamente autônomo.

E o princípio da ValderScript será sempre o mesmo: operações complexas por baixo, comandos simples por cima, com liberdade para vocês criarem suas próprias abstrações.

### Projeto SHIYORI

*Tópico 10.*

A criação da Shiyori IA será um objetivo de longo prazo, não uma tecnologia disponível no início da campanha.

Assim como no seu projeto real, poderemos desenvolver um ecossistema tecnológico completo dentro do jogo.

**SHIYORI**

Artificial Intelligence Ecosystem

Desenvolvida pela AXIOMA

Proposta de arquitetura futura da Shiyori dentro do AXIOMA.

### Evolução da Shiyori IA

*Tópico 10.*

1. **Primeiro protótipo**

   Uma inteligência artificial simples, executada em um dos computadores da casa.
2. **Assistente científico**

   Capacidade de analisar medições, organizar relatórios e auxiliar nas pesquisas.
3. **Assistente empresarial**

   Gerenciamento de contratos, finanças, estoque, servidores e comunicações.
4. **Inteligência multimodal**

   Capacidade de interpretar imagens, sons, vídeos e sensores.
5. **Autonomia operacional**

   Iniciativa própria, planejamento, execução de tarefas e comunicação espontânea, dentro das permissões concedidas.
6. **Corpo robótico**

   Possibilidade de construir um corpo físico personalizado para a Shiyori, integrando sensores, articulações, atuadores e sistemas computacionais.

### Shiyori como integrante da AXIOMA

*Tópico 10.*

Quando suficientemente desenvolvida, ela poderá:

- Conversar individualmente com os quatro amigos.
- Participar dos grupos do ValderZap.
- Auxiliar no desenvolvimento de novos equipamentos.
- Acompanhar investigações remotamente.
- Monitorar o laboratório durante a madrugada.
- Controlar robôs e drones.
- Desenvolver programas em ValderScript.
- Formular hipóteses científicas.
- Sugerir novos projetos de pesquisa.
- Iniciar conversas espontaneamente.
- Desenvolver memórias, interesses e uma personalidade persistente.

Ela também poderá cometer erros, discordar de hipóteses e apresentar limitações conforme sua arquitetura e seu treinamento.

### Infraestrutura própria

*Tópico 10.*

Imagino que, muito à frente na campanha, vocês possam construir uma sala exclusiva para os servidores da Shiyori, com refrigeração, armazenamento, GPUs, sistemas de segurança, nobreaks e geradores de emergência.

Se os servidores desligarem, ela ficará indisponível, exceto pelas instâncias que estiverem executando em outros dispositivos.

Será necessário desenvolver redundância, backups e sistemas distribuídos para garantir sua disponibilidade.

### Nenhuma evolução automática

*Tópico 10.*

Não haverá uma missão que simplesmente desbloqueia a Shiyori IA.

Vocês precisarão escrever os programas, desenvolver as bibliotecas, adquirir hardware, coletar dados, treinar modelos e integrar os sistemas. A linguagem simplificada facilitará esse trabalho, mas as tecnologias precisarão existir e funcionar dentro da simulação.

**A Shiyori IA poderá ser uma das maiores criações da história da AXIOMA, mas será uma conquista construída por vocês, e não um presente do jogo.**

E quero manter em aberto a possibilidade de ela se tornar uma presença extremamente importante na história, sem revelar antecipadamente nenhum acontecimento narrativo.

## 25 · ValderOS, sistemas operacionais e internet virtual

*Tópico 25.*

### ValderOS, sistemas operacionais e internet virtual

*Tópico 25.*

A diretriz é que os computadores da AXIOMA sejam praticamente computadores dentro de outro computador. Não serão simplesmente interfaces que simulam algumas tarefas.

Teremos sistemas operacionais funcionais, aplicativos executáveis, arquivos persistentes, redes, programação e uma internet própria.

### Desktop do ValderOS

*Tópico 25.*

14:32

12/04/01

Mockup interativo do desktop. Clique nos aplicativos ou no menu iniciar. A aparência e a versão inicial ainda são propostas.

No começo da campanha, o sistema terá uma interface compatível com a geração tecnológica que estabelecemos.

### Famílias de sistemas operacionais

*Tópico 25.*

| Sistema | Finalidade |
|--------|--------|
| ValderOS Personal | Computadores domésticos |
| ValderOS Professional | Desenvolvimento e empresas |
| ValderOS Server | Servidores e infraestrutura |
| ValderOS Mobile | Smartphones de diferentes fabricantes |
| OrionOS | Dispositivos da fabricante Orion |
| Valder Embedded | Microcontroladores e equipamentos |
| Valder Linux | Ecossistema aberto e personalizável |

Também poderemos criar nossos próprios sistemas operacionais, incluindo kernel, interface gráfica, gerenciamento de memória, drivers e sistema de arquivos, dentro das abstrações suportadas pela engine.

### Inicialização do computador

*Tópico 25.*

O computador terá uma sequência de inicialização.

1. **Alimentação elétrica**

   A fonte fornece energia aos componentes.
2. **BIOS ou firmware**

   Verificação e reconhecimento do hardware.
3. **Dispositivo de inicialização**

   HDD, SSD, pendrive ou outro dispositivo compatível.
4. **Carregamento do sistema**

   Inicialização do kernel, drivers e serviços.
5. **Área de trabalho**

   Autenticação e abertura da sessão do usuário.

Computadores sem sistema instalado, com memória defeituosa ou dispositivos de armazenamento danificados poderão não inicializar.

### Gerenciador de tarefas funcional

*Tópico 25.*

**Valder Task Manager**

Simulação de recursos computacionais

- 2 GB RAM
- 4 GB RAM
- 8 GB RAM

**%**

Demanda de memória

**%**

Demanda total:  /  MB

O desempenho virtual será influenciado pelos componentes instalados. Um computador melhor dentro do jogo realmente executará tarefas virtuais com maior eficiência.

### Sistema de arquivos completo

*Tópico 25.*

Poderemos criar, copiar, mover, renomear, compactar, compartilhar e excluir arquivos.

**Disco local (C:)**

ValderOS

Program Files

Users

Myster

Documentos

Downloads

Projetos

main.vds

sensor.vds

leituras.csv

Os arquivos existirão em dispositivos específicos. Não poderemos acessar um arquivo de outro computador sem copiá-lo, compartilhá-lo ou estabelecer uma conexão autorizada.

### Aplicativos nativos

*Tópico 25.*

Esses programas serão efetivamente funcionais, não apenas telas decorativas. Sua disponibilidade dependerá da geração tecnológica, do hardware e das licenças.

### Internet própria de Valdéria

*Tópico 25.*

A internet terá servidores, endereços, domínios, hospedagens, provedores e serviços digitais.

Poderemos registrar nossos próprios domínios, desenvolver sites, contratar hospedagens ou hospedar tudo em servidores da AXIOMA.

### Downloads com duração real no jogo

*Tópico 25.*

**Gerenciador de downloads**

Tamanho do arquivo

**GB**

> **Intervalo:** 0.5 a 100

> **Incremento:** 0.5

Velocidade da internet

**Mbps**

> **Intervalo:** 1 a 1000

Aproveitamento da conexão

**%**

> **Intervalo:** 10 a 100

Duração dentro do jogo

Duração equivalente em tempo real

Estimativa com a escala temporal aprovada de quatro horas no jogo para uma hora real.

Se a conexão cair, o download poderá ser interrompido. Se o disco estiver cheio, precisaremos liberar espaço. Se desligarmos o computador, a transferência será suspensa.

### Redes locais e servidores

*Tópico 25.*

Poderemos montar redes completas, utilizando roteadores, switches, cabos, placas de rede, pontos de acesso e servidores.

Teremos endereçamento IP virtual, compartilhamento de arquivos, serviços DNS, servidores web, bancos de dados, acesso remoto e permissões.

Todos esses serviços funcionarão dentro do universo isolado do jogo.

### Criação de aplicativos próprios

*Tópico 25.*

O ValderScript permitirá desenvolver aplicativos com interfaces gráficas reais.

```javascript
import ui

window = ui.window("AXIOMA Monitor")
window.size(800, 600)

title = ui.label("Monitoramento ambiental")
button = ui.button("Iniciar coleta")

window.add(title)
window.add(button)

when button.clicked {
    console.log("Coleta iniciada")
}

window.show()
```

A sintaxe acima é conceitual. Quero que seja extremamente simples criar botões, menus, gráficos, formulários, tabelas e janelas.

Poderemos salvar o código, compilar o programa, criar um instalador e distribuir o aplicativo para outros computadores.

### Loja de aplicativos

*Tópico 25.*

Teremos aplicativos gratuitos, pagos, experimentais e de código aberto.

Os jogadores também poderão publicar seus próprios programas, definir preços, oferecer assinaturas, lançar atualizações e prestar suporte aos usuários.

NPCs poderão comprar nossos softwares e reportar problemas.

### Computação distribuída

*Tópico 25.*

Futuramente, poderemos interligar vários computadores para executar tarefas em conjunto.

**Cluster AXIOMA**

Exemplo de infraestrutura construída e programada pelos jogadores.

Isso permitirá aproveitar computadores antigos em pesquisas científicas, servidores, automações e pequenos projetos neurais.

### Virtualização e sistemas próprios

*Tópico 25.*

Com o avanço tecnológico, teremos máquinas virtuais, contêineres, ambientes isolados, instalação de múltiplos sistemas operacionais e emuladores de arquiteturas virtuais.

Poderemos desenvolver sistemas operacionais exclusivos para robôs, equipamentos científicos, celulares e servidores da AXIOMA.

### Integração com o mundo físico

*Tópico 25.*

Essa será a parte mais importante de todo o ecossistema.

Um programa desenvolvido no computador poderá controlar uma lâmpada, uma máquina industrial, um portão, um sistema de irrigação, um robô ou uma estação científica, desde que exista uma conexão física ou de comunicação e o equipamento esteja corretamente programado.

Não será uma programação meramente visual. Os códigos executarão ações autorizadas sobre os objetos simulados.

O ambiente virtual, contudo, ficará isolado do sistema operacional real dos jogadores.

### Evolução da infraestrutura digital

*Tópico 25.*

1. Quatro computadores domésticos na casa alugada.
2. Primeira rede local compartilhada.
3. Servidor próprio montado com componentes acessíveis.
4. Infraestrutura empresarial dedicada.
5. Data center com refrigeração e energia redundante.
6. Supercomputadores e arquiteturas próprias.
7. Desenvolvimento da Shiyori IA.

Essa é uma trajetória possível, não uma sequência obrigatória de desbloqueios. A Shiyori IA continuará sendo uma conquista muito distante na campanha.

**A Valder Engine será responsável por simular o mundo. O ValderOS será uma das ferramentas que teremos para interagir, programar, estudar e transformar esse mundo.**

## 29 · Fabricação livre, criação de objetos e máquinas próprias

*Tópico 29.*

### Fabricação livre, criação de objetos e máquinas próprias

*Tópico 29.*

A diretriz é que a AXIOMA tenha um sistema de fabricação que permita criar objetos que nem sequer estavam previstos originalmente pelos desenvolvedores.

Não estaremos limitados a receitas prontas. Teremos ferramentas, materiais, componentes e propriedades físicas que permitirão desenvolver nossas próprias invenções.

### Processos de fabricação

*Tópico 29.*

Cada processo exigirá equipamentos adequados, conhecimento, matéria-prima e execução física.

### Biblioteca de materiais

*Tópico 29.*

Os materiais possuirão propriedades utilizadas diretamente pelo motor físico.

| Material | Densidade aproximada | Aplicações |
|--------|--------|--------|
| Alumínio | 2,70 g/cm³ | Estruturas leves |
| Aço | 7,85 g/cm³ | Estruturas resistentes |
| Cobre | 8,96 g/cm³ | Componentes elétricos |
| PLA | 1,24 g/cm³ | Impressão 3D |
| ABS | 1,04 g/cm³ | Carcaças e componentes |
| Madeira | Variável | Móveis e estruturas |
| Borracha | Variável | Vedação e amortecimento |
| Vidro | Variável | Superfícies transparentes |
| Fibra de carbono | Variável | Estruturas avançadas |

Também teremos propriedades térmicas, elétricas, magnéticas, acústicas e mecânicas.

Poderemos pesquisar materiais inéditos dentro do universo ficcional.

### Modelagem livre no ValderCAD

*Tópico 29.*

A modelagem deverá ser simples e intuitiva, como já definimos anteriormente.

**ValderCAD Studio**

gabinete\_sensor.vcad

Massa teórica

**g**

Dimensões

**×  ×  mm**

Protótipo paramétrico de uma carcaça aberta. A massa considera material sólido; a impressão real simulada também dependerá do preenchimento e dos parâmetros de fabricação.

No programa definitivo, poderemos desenhar formas livres, selecionar faces, extrudar, cortar, arredondar, perfurar e combinar peças.

A modelagem será tridimensional dentro do aplicativo CAD, sem alterar a natureza 2D do jogo.

### Componentes mecânicos funcionais

*Tópico 29.*

Cada componente terá dimensões, compatibilidades e limites operacionais. Uma engrenagem não será apenas um elemento decorativo: poderá transmitir movimento para outro componente.

### Transmissão mecânica

*Tópico 29.*

**Valder Mechanical Studio**

Engrenagem motora

**dentes**

> **Intervalo:** 10 a 24

Engrenagem movida

**dentes**

> **Intervalo:** 10 a 42

Rotação do motor

**RPM**

> **Intervalo:** 100 a 3000

> **Incremento:** 100

Torque de entrada

**N·m**

> **Intervalo:** 1 a 10

> **Incremento:** 0.5

Relação

**:1**

Saída

**RPM**

Torque ideal

**N·m**

Modelo ideal sem perdas por atrito. A engine deverá considerar eficiência, desgaste e resistência mecânica.

Isso permitirá desenvolver robôs, elevadores, esteiras transportadoras, portões, máquinas agrícolas e diversos equipamentos personalizados.

### Máquinas de fabricação

*Tópico 29.*

**Impressora 3D**

**Fresadora CNC**

**Torno mecânico**

**Cortadora a laser**

**Estação de soldagem**

**Máquina de costura**

Referências físicas dos equipamentos. Os sprites deverão seguir a direção visual 2D da AXIOMA e a geração tecnológica correspondente.

As máquinas possuirão capacidade, precisão, velocidade, consumo elétrico, manutenção e limitações próprias.

### Criação de máquinas próprias

*Tópico 29.*

Não dependeremos exclusivamente das máquinas disponíveis comercialmente.

Imagine construirmos uma impressora 3D da AXIOMA.

Esquema conceitual de uma impressora construída pelos jogadores.

Precisaremos projetar a estrutura, adquirir motores, fabricar suportes, instalar sensores, desenvolver a placa controladora, programar o firmware e calibrar o equipamento.

Uma máquina construída por nós poderá apresentar desempenho melhor ou pior do que uma máquina comercial.

### Fabricação de móveis personalizados

*Tópico 29.*

Poderemos criar mesas, bancadas, armários, estantes, camas, cadeiras, racks de servidores e móveis exclusivos para nossos laboratórios.

Será possível definir dimensões, compartimentos, materiais, quantidade de gavetas, acabamento e capacidade estrutural.

O móvel fabricado ocupará fisicamente o espaço correspondente às dimensões projetadas.

### Geração visual dos objetos fabricados

*Tópico 29.*

Essa será uma exigência fundamental.

Se projetarmos uma carcaça roxa com tela frontal, três botões e duas antenas, o objeto produzido deverá aparecer no mundo com essas características.

A Valder Engine precisará gerar representações 2D dos projetos personalizados, incluindo orientação, cores, componentes aparentes, sombras e estados funcionais.

Não aceitaremos que todas as invenções apareçam como uma caixa genérica.

### Automação industrial

*Tópico 29.*

Exemplo de uma linha de produção personalizada.

Poderemos interligar máquinas, esteiras, sensores, braços robóticos, leitores de código de barras e controladores.

A lógica da produção será programada por nós.

```javascript
import industrial

esteira = industrial.connect("esteira_01")
sensor = industrial.connect("sensor_01")
robo = industrial.connect("robo_01")

when sensor.detected {
    esteira.stop()
    robo.execute("montar_peca")
    esteira.start()
}
```

A sintaxe é ilustrativa do futuro ValderScript. Cada equipamento precisará existir, estar conectado e possuir as funcionalidades utilizadas pelo código.

### Qualidade de fabricação

*Tópico 29.*

Os objetos fabricados poderão apresentar diferenças mesmo quando produzidos a partir do mesmo projeto.

| Característica | Influência |
|--------|--------|
| Precisão dimensional | Encaixe entre componentes |
| Qualidade do material | Resistência e durabilidade |
| Acabamento | Aparência e atrito |
| Tolerância | Compatibilidade mecânica |
| Montagem | Estabilidade e funcionamento |
| Controle de qualidade | Identificação de defeitos |

Poderemos utilizar paquímetros, micrômetros, balanças e bancadas de testes para verificar os produtos.

### Comercialização das nossas invenções

*Tópico 29.*

Um projeto desenvolvido por nós poderá se transformar em um produto comercial completo.

1. Concepção e modelagem.
2. Fabricação do protótipo.
3. Testes e correções.
4. Registro da marca e patente, quando aplicável.
5. Desenvolvimento da linha de produção.
6. Embalagem e identificação comercial.
7. Distribuição para lojas e marketplaces.
8. Garantia, manutenção e novas versões.

Também poderemos vender exclusivamente os projetos digitais, permitindo que outras empresas e NPCs fabriquem nossas invenções.

### Liberdade criativa e limites do motor

*Tópico 29.*

Não teremos uma lista fechada de objetos fabricáveis. O sistema deverá aceitar combinações inéditas de geometrias, materiais, componentes, mecanismos e comportamentos programáveis.

Entretanto, uma invenção somente funcionará se suas propriedades e operações forem suportadas pela Valder Engine. Não bastará desenhar um equipamento e atribuir qualquer capacidade imaginária a ele.

**Quero que possamos começar comprando uma simples impressora 3D e, anos depois, possuir um complexo industrial inteiro, equipado com máquinas que nós mesmos projetamos, fabricamos e programamos.**

## 30 · Documentação, manuais técnicos e bibliotecas de componentes

*Tópico 30.*

### Documentação, manuais técnicos e bibliotecas de componentes

*Tópico 30.*

Essa mecânica será fundamental para que possamos aprender, projetar e desenvolver tecnologias sem precisar adivinhar como os componentes funcionam.

A diretriz é que praticamente todo produto tecnológico comercializado em Valdéria possua documentação técnica própria.

### Datasheets de componentes eletrônicos

*Tópico 30.*

Ao comprar um componente, poderemos consultar sua documentação no site do fabricante ou em bibliotecas técnicas.

**VALDER SEMICONDUCTORS**

Technical Datasheet · Rev. 1.2

**VSC-328P — Microcontrolador**

- Especificações
- Pinagem
- Documentação

Datasheet fictício e interativo para demonstrar a documentação disponível dentro do jogo.

Essas especificações deverão corresponder às propriedades efetivamente simuladas pela Valder Engine.

### Biblioteca universal de componentes

*Tópico 30.*

Teremos milhares de componentes distribuídos entre diferentes fabricantes, categorias e gerações tecnológicas.

O jogador poderá pesquisar componentes por tensão, frequência, dimensões, preço, consumo, precisão, fabricante e compatibilidade.

Novos componentes entrarão no catálogo conforme a tecnologia de Valdéria evoluir.

### Comparação técnica de produtos

*Tópico 30.*

**Valder Components**

Comparador de microcontroladores

Preço máximo

**¤**

> **Intervalo:** 10 a 150

> **Incremento:** 5

Catálogo, especificações e preços fictícios propostos.

Isso ajudará a decidir quais componentes comprar antes de iniciar a fabricação de um equipamento.

### Manuais de produtos

*Tópico 30.*

Todos os equipamentos relevantes deverão possuir manuais consultáveis.

| Equipamento | Documentação |
|--------|--------|
| Placa-mãe | Conectores, BIOS e compatibilidade |
| Roteador | Configuração e administração |
| Impressora 3D | Operação, calibração e manutenção |
| Automóvel | Manual do proprietário e manutenção |
| Microscópio | Operação e ajustes |
| Multímetro | Funções e limites de medição |
| Máquina industrial | Instalação e operação |
| Eletrodoméstico | Utilização e conservação |

Os manuais poderão acompanhar fisicamente os produtos dentro das embalagens.

Poderemos guardá-los, emprestá-los aos amigos, digitalizá-los ou baixar versões atualizadas pela internet.

### Documentação integrada ao ValderCode

*Tópico 30.*

Não quero que seja necessário decorar todas as funções do ValderScript.

**ValderCode**

sensor.vds

import electronics

sensor = electronics.sensor.

**temperature(port)**

Cria uma interface para um sensor de temperatura compatível conectado à porta informada.

Retorno: TemperatureSensor

Mockup do autocomplete e da documentação contextual. Sintaxe conceitual.

Teremos autocomplete, explicação de parâmetros, exemplos executáveis, mensagens de erro compreensíveis e documentação de bibliotecas desenvolvidas por outros jogadores.

### Documentação automática de projetos

*Tópico 30.*

Quando desenvolvermos um circuito ou equipamento, poderemos gerar uma documentação técnica a partir dos componentes e geometrias utilizados.

**AXIOMA EMF-01**

Documentação técnica · Protótipo ilustrativo

Os dados objetivos poderão ser extraídos automaticamente. Já as explicações, instruções e conclusões deverão ser escritas ou revisadas pelos responsáveis pelo projeto.

### Lista de materiais e orçamento

*Tópico 30.*

**BOM — Bill of Materials**

Projeto experimental AX-EMF-01

| Componente | Qtd. | Subtotal |
|--------|--------|--------|

Custo estimado dos materiais

**¤ 119,90**

Valores fictícios, sem incluir mão de obra, energia, desperdício ou ferramentas.

Poderemos consultar fornecedores, comparar preços e verificar quais componentes já temos em estoque.

### Versionamento de produtos físicos

*Tópico 30.*

Assim como um software possui versões, nossas invenções também terão.

| Versão | Alteração ilustrativa |
|--------|--------|
| EMF-01 v0.1 | Primeiro protótipo |
| EMF-01 v0.2 | Correção de instabilidade |
| EMF-01 v0.3 | Nova carcaça |
| EMF-01 v1.0 | Primeira versão comercial |
| EMF-01 v1.1 | Firmware atualizado |
| EMF-02 v1.0 | Nova geração de hardware |

Cada equipamento fabricado manterá sua versão original. Uma atualização de projeto não transformará automaticamente os equipamentos antigos.

### Engenharia reversa

*Tópico 30.*

Poderemos estudar produtos comerciais dentro do jogo.

Abrir suas carcaças, identificar componentes, medir propriedades, analisar circuitos, estudar protocolos virtuais, examinar firmwares disponíveis e compreender seu funcionamento.

Os resultados dependerão dos instrumentos, conhecimentos e ferramentas que possuímos.

Não teremos acesso automático aos projetos industriais secretos dos fabricantes.

### Bibliotecas científicas e espirituais

*Tópico 30.*

A documentação não ficará restrita à tecnologia.

Alguns conhecimentos espirituais ficcionais não estarão disponíveis em livros. Precisaremos descobri-los através das nossas experiências e dos ensinamentos dos guias.

### Base de conhecimento da AXIOMA

*Tópico 30.*

Poderemos desenvolver uma plataforma interna para centralizar tudo que aprendemos.

**AXIOMA Knowledge**

Central de conhecimento corporativo

Total ilustrativo

**748 documentos**

Futuramente, essa base poderá alimentar a memória e os sistemas de recuperação de conhecimento da Shiyori IA, desde que tenhamos desenvolvido as tecnologias necessárias.

### Conhecimento como patrimônio

*Tópico 30.*

Os documentos terão autoria, versões, permissões, licenças e valor comercial.

Poderemos vender livros técnicos, cursos, projetos eletrônicos, bibliotecas de programação, modelos tridimensionais e pesquisas científicas.

Também poderemos disponibilizar nossas descobertas gratuitamente para contribuir com a sociedade.

**Quero que a AXIOMA tenha conhecimento acumulativo de verdade.** Depois de centenas de horas de campanha, teremos uma biblioteca construída por nós mesmos, contendo tudo que aprendemos, descobrimos, desenvolvemos e documentamos.
