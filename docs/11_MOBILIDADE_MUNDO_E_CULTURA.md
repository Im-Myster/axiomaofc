# Mundo aberto, veículos, logística e ecossistemas

[Índice](../README.md) · [Grafo](00_GRAFO_E_INVENTARIO.md) · [Sequência](08_ROADMAP_E_VALIDACAO.md)

Deslocamento físico é parte do jogo. Veículos ficam no mundo; carga existe em recipientes e usa o mesmo modelo de inventário, sem atalho de teleporte.

Os números, marcas provisórias e telas de exemplo não fecham o balanceamento. As decisões diretas abaixo prevalecem sobre propostas e exemplos nos blocos de detalhe. Não é uma descrição de funcionalidade já implementada.

### Fonte única para deslocamento e carga

Objetos guardados permanecem no recipiente, não surgem num menu do carro. Carteira/documento do veículo e habilitação do condutor têm funções diferentes. Inventário corporal começa com bolsos e mãos, e equipar mochila habilita acesso ao recipiente, sem anexar seus slots ao corpo. A [mudança inicial](01_MUNDO_FISICO_E_INTERACAO.md) usa o mesmo contrato de carga e posicionamento. Viagens longas podem exigir hotel/pousada ou dormir no local do caso; distância não é passagem instantânea de tela.
## Mockup de referência

```text
VIAGEM | Aurora → outro município
Veículo [habilitação] [documentos] [combustível] [pneus]
Porta-malas: caixa / mala / ferramentas (objetos físicos)
Rota [saída] ── [parada] ── [hospedagem opcional] ── [chegada]
Clima e ocorrências podem mudar a estimativa.
```

## Critérios de aceite propostos

- Conferir habilitação compatível e documentação sem tornar o veículo abstrato.
- Estacionar, sair e voltar mantém posição, combustível e carga.
- Modelar rotas intermunicipais longas, descanso e recorrências sem pular automaticamente para o destino.

## Integrações, exemplos e progressão

### Um país inteiro para explorar

*Tópico 13.*

Valdéria não será apenas a cidade de Aurora. Teremos grandes cidades, municípios pequenos, bairros rurais, rodovias, florestas, rios, montanhas, regiões industriais e propriedades isoladas.

Mapa regional conceitual de Valdéria. Os nomes, posições e dimensões das novas cidades são sugestões, ainda não definitivas.

O mundo será contínuo, com rodovias e estradas conectando as cidades. Não quero pequenos mapas isolados ligados por portais de teletransporte.

### Dormir na propriedade investigada

*Tópico 13.*

Aqui entra uma das mecânicas que mais podem tornar as investigações interessantes.

Imagine recebermos um contrato para investigar acontecimentos inexplicáveis em um sítio distante de Aurora.

O proprietário permite que os quatro durmam na casa do sítio para acompanhar os acontecimentos durante a madrugada.

Nós poderemos escolher entre dormir no local, reservar uma pousada na cidade mais próxima ou dividir a equipe.

Esquema ilustrativo de uma propriedade rural investigável, sem revelar acontecimentos ou entidades da história.

O sítio poderá conter casa principal, casa de caseiro, galpões, plantações, poços, currais, mata, lagos, trilhas e construções abandonadas.

Um fenômeno poderá ocorrer a centenas de metros da casa, exigindo que alguém saia para investigar enquanto os outros monitoram os equipamentos.

### Investigações com duração de vários dias

*Tópico 13.*

Os fenômenos não precisarão acontecer na primeira noite.

Poderemos ficar três, cinco ou dez dias em uma propriedade coletando dados, instalando câmeras, realizando medições, entrevistando moradores e estudando o histórico do local.

Se houver uma presença espiritual, como um egum ou kiumba dentro da narrativa ficcional, seu comportamento será efetivamente simulado. Nem todo egum será hostil, e nenhum equipamento revelará automaticamente a natureza da presença.

Poderemos estar dormindo enquanto os instrumentos registram alguma atividade. Ou um dos quatro poderá acordar durante a madrugada e decidir investigar sozinho.

Tudo dependerá dos acontecimentos reais daquela partida.

### Base de operações móvel

*Tópico 13.*

Com a evolução tecnológica, poderemos adquirir uma van, um motorhome ou até um caminhão e transformá-lo em um laboratório móvel.

Instalaremos fisicamente computadores, antenas, baterias, inversores, bancadas, armários, câmeras, camas, refrigeradores e instrumentos científicos.

Isso permitirá realizar investigações prolongadas sem depender totalmente de hotéis ou da infraestrutura dos clientes.

### Detalhamento complementar

*Tópicos 14, 39, 49, 58.*

Agora precisamos aprofundar o sistema de transporte, principalmente considerando as grandes distâncias do mundo de Valdéria.

Quero acrescentar um detalhe importante: os veículos serão objetos físicos do mundo, não apenas opções de transporte em um menu.

Isso significa que:

- Nosso carro ficará estacionado onde o deixarmos.
- Teremos que guardar as compras no porta-malas.
- Poderemos transportar malas, caixas e equipamentos.
- Os veículos terão desgaste e precisarão de manutenção.
- Poderemos comprar veículos usados e restaurá-los.
- Oficinas terão ferramentas, elevadores, peças e funcionários.
- Viagens entre cidades exigirão planejamento e poderão envolver hospedagens.
- Poderemos construir nossa própria transportadora.

E futuramente quero que possamos desenvolver um veículo inteiramente nosso, incluindo motor, estrutura, eletrônica embarcada, painel e software.

**Uma integração especialmente interessante:** poderemos desenvolver uma empresa de tecnologia automotiva dentro da AXIOMA, fabricar nossos próprios equipamentos e fornecer componentes para outras montadoras.

Agora vamos desenvolver uma das mecânicas mais importantes para dar escala e realismo ao mundo.

### Marcas e modelos

*Tópico 14.*

Assim como definimos para os computadores, teremos fabricantes fictícios inspirados no mercado real.

| Fabricante fictício | Inspiração |
|--------|--------|
| VolksMotor | Volkswagen |
| Fiori | Fiat |
| Toyama | Toyota |
| Forton | Ford |
| Hondrix | Honda |
| Chevral | Chevrolet |
| Mercedon | Mercedes-Benz |
| BMV | BMW |
| Valder Motors | Fabricante original de Valdéria |

Cada fabricante possuirá veículos de diferentes anos, categorias, motorizações, preços, qualidade e disponibilidade de peças.

Os nomes ainda são sugestões.

### Física automotiva

*Tópico 14.*

Cada veículo terá características próprias de funcionamento.

| Propriedade | Influência |
|--------|--------|
| Potência | Aceleração e desempenho |
| Torque | Capacidade de transporte e tração |
| Peso | Frenagem e consumo |
| Pneus | Aderência e estabilidade |
| Suspensão | Conforto e comportamento em terrenos |
| Aerodinâmica | Resistência ao deslocamento |
| Centro de gravidade | Estabilidade e risco de tombamento |
| Carga transportada | Desempenho e desgaste |
| Tipo de tração | Capacidade em terrenos difíceis |
| Temperatura do motor | Desempenho e confiabilidade |

Um carro popular poderá ter dificuldades para atravessar uma estrada rural enlameada, enquanto um veículo 4×4 poderá passar com maior facilidade.

### Construção de um laboratório móvel

*Tópico 14.*

Poderemos comprar uma van completamente vazia e utilizar o modo de edição para projetar seu interior.

**Valder Vehicle Studio**

Projeto experimental — Van científica AXIOMA

Peso adicional dos módulos selecionados

**kg**

Projeto conceitual personalizável, sujeito às dimensões e aos limites físicos do veículo.

Poderemos instalar câmeras externas, antenas, painéis solares, equipamentos de comunicação, sensores ambientais e computadores conectados ao laboratório principal.

Toda a instalação será realizada fisicamente pelos personagens, incluindo a fabricação de suportes, passagem de cabos e programação dos sistemas.

### Desenvolvimento automotivo próprio

*Tópico 14.*

Em uma fase muito avançada da empresa, poderemos desenvolver nossas próprias tecnologias automotivas:

- Veículos elétricos.
- Sistemas de direção autônoma.
- Robôs terrestres de exploração.
- Sistemas de telemetria.
- Veículos de investigação remota.
- Unidades científicas móveis.
- Controladores eletrônicos próprios.
- Fabricação e comercialização de veículos.

A AXIOMA poderá até constituir uma divisão automotiva, caso decidamos investir nesse segmento.

**O objetivo é que todos os sistemas se conectem.** Um veículo pode ser adquirido, desmontado, estudado, modificado, informatizado e transformado em uma ferramenta científica desenvolvida inteiramente por nós.

E quando chegarmos a uma fazenda distante, poderemos estacionar nossa van, instalar os sensores, conectar as câmeras e passar a madrugada monitorando a propriedade.

### Florestas realmente extensas

*Tópico 49.*

Quero florestas que possam levar horas para serem atravessadas.

Não quero enxergar uma extremidade da floresta quando estivermos na outra.

Teremos árvores de diferentes idades e tamanhos, vegetação rasteira, raízes, plantas trepadeiras, fungos, pedras, trilhas, nascentes, clareiras e terrenos de difícil acesso.

A vegetação poderá crescer, reproduzir-se, sofrer doenças, morrer e se decompor.

Uma região desmatada não voltará ao estado original simplesmente porque saímos do mapa e retornamos.

### Comportamento animal e rastreamento

*Tópico 49.*

Poderemos identificar a presença de animais sem necessariamente enxergá-los.

O ambiente poderá preservar pegadas, ninhos, tocas, fezes, marcas na vegetação, penas, sons e outros vestígios.

Um pesquisador poderá instalar câmeras de monitoramento durante vários dias para estudar determinada população.

E, como já estabelecemos para o restante do jogo, **cada som precisará possuir uma origem real na simulação.**

Um galho quebrando poderá ser consequência de um animal, de outro personagem, do vento ou de alguma presença ainda não identificada.

O motor não revelará automaticamente a causa.

### Acampamentos físicos

*Tópico 49.*

Não quero que montar uma barraca seja apenas clicar em um botão.

Poderemos escolher o terreno, limpar a área, organizar os equipamentos, montar a estrutura, instalar iluminação e preparar os locais de descanso.

**Acampamento científico**

Planta esquemática de um acampamento. A aparência final seguirá o pixel art 2D aprovado.

A localização influenciará a segurança, o conforto, a exposição à chuva, o vento, a temperatura e a proximidade de animais.

Poderemos deixar equipamentos coletando dados durante a noite enquanto dormimos.

### Meteorologia e previsão do tempo

*Tópico 49.*

Poderemos desenvolver nossas próprias estações meteorológicas.

**AXIOMA Weather**

Estação meteorológica 001 · Aurora

Temperatura

**31,0 °C**

Umidade

**58%**

Pressão atmosférica

**1008 hPa**

Vento

**18 km/h**

- Temperatura
- Umidade
- Chuva

Previsão de tempestade para o período noturno.

Mockup interativo com dados meteorológicos fictícios.

Poderemos fabricar sensores, construir estações remotas e transmitir informações para nossos servidores.

Também poderemos criar sistemas próprios de previsão meteorológica utilizando programação, matemática e inteligência artificial.

As previsões poderão errar. Sua qualidade dependerá dos instrumentos, dos dados disponíveis e dos modelos utilizados.

### Rios, lagos e oceanos

*Tópico 49.*

A água terá comportamento físico dentro das limitações da simulação.

Poderemos encontrar rios com correnteza, lagos, represas, cachoeiras, nascentes, praias, manguezais e regiões subterrâneas inundadas.

O nível dos rios poderá subir durante períodos de chuva e diminuir durante estiagens.

Também teremos atividades como pesca, navegação, mergulho, pesquisa aquática e monitoramento ambiental.

Poderemos construir barcos, instalar sensores flutuantes e desenvolver veículos aquáticos controlados remotamente.

### Fenômenos naturais e desastres

*Tópico 49.*

O ambiente poderá sofrer acontecimentos relevantes:

| Fenômeno | Possíveis consequências |
|--------|--------|
| Enchentes | Inundação de propriedades e estradas |
| Tempestades | Danos e interrupções de energia |
| Deslizamentos | Bloqueios e danos estruturais |
| Incêndios florestais | Perda de vegetação e fumaça |
| Secas prolongadas | Escassez de água e perdas agrícolas |
| Ventos intensos | Queda de árvores e danos físicos |
| Descargas atmosféricas | Falhas elétricas e incêndios |
| Erosão | Degradação de solos e terrenos |

Esses acontecimentos terão causas dentro do sistema ambiental.

Não serão eventos aleatórios utilizados exclusivamente para prejudicar o jogador.

Poderemos desenvolver tecnologias de prevenção, monitoramento e resposta a emergências.

### Ciclo natural das plantas

*Tópico 49.*

Cada espécie poderá passar por diferentes estágios de desenvolvimento.

Exemplo conceitual de desenvolvimento de uma planta com flores.

Teremos dispersão de sementes, polinização, germinação natural, competição por recursos, reprodução e decomposição.

Isso também permitirá recuperar áreas degradadas e desenvolver projetos de reflorestamento.

### Herbário e espécies raras

*Tópico 49.*

Quero aprofundar ainda mais nossa mecânica de ervas espirituais.

Poderemos encontrar espécies que não estão disponíveis comercialmente ou que só crescem em determinadas regiões de Valdéria.

**Valder Herbarium**

Catálogo botânico pessoal

Exemplo de catálogo. Espécies e propriedades secretas permanecerão ocultas.

Poderemos coletar amostras, fotografar plantas, estudar estruturas microscópicas, registrar habitats, coletar sementes e tentar reproduzir suas condições de crescimento.

As propriedades botânicas reais serão diferenciadas das propriedades espirituais ficcionais.

Não vou revelar quais serão as espécies especiais nem onde encontrá-las.

### Integração da natureza com a espiritualidade

*Tópico 49.*

Essa será uma dimensão extremamente importante.

Florestas, cachoeiras, rios, praias, montanhas e outros ambientes naturais poderão ter relevância espiritual dentro da narrativa.

Os guias poderão solicitar visitas a determinados lugares, ensinar conhecimentos, orientar atividades ficcionais ou auxiliar na identificação de materiais.

Entretanto, não quero que cada floresta tenha um espírito obrigatório esperando nossa chegada.

As presenças terão existência, comportamento, motivações e atividades próprias.

Também preservaremos a distinção entre os Orixás, os guias espirituais e as demais presenças, respeitando as tradições que inspiram o universo.

**Não vou apresentar exemplos dos acontecimentos secretos dessa mecânica. Quero preservar sua experiência como jogador.**

### Cavernas e exploração subterrânea

*Tópico 49.*

Poderemos explorar cavernas naturais, antigas minas, estruturas subterrâneas e formações geológicas.

Esses ambientes poderão apresentar ausência de iluminação, umidade elevada, temperaturas diferentes da superfície, espaços estreitos e dificuldades de comunicação.

Equipamentos que dependam de GPS, rede móvel ou determinadas frequências poderão não funcionar adequadamente.

Poderemos desenvolver sistemas de comunicação, iluminação, robôs exploradores e equipamentos próprios para essas regiões.

### Cartografia e descoberta do mundo

*Tópico 49.*

Não quero que o mapa revele automaticamente todos os detalhes de Valdéria.

Teremos mapas rodoviários, imagens aéreas, mapas topográficos, cartas geológicas, mapas ambientais e registros personalizados.

Regiões conhecidas poderão aparecer em mapas públicos, enquanto detalhes de áreas remotas exigirão exploração e levantamento.

Poderemos desenvolver drones para realizar mapeamento, utilizar sensores e construir nossos próprios softwares cartográficos.

Também poderemos vender informações geográficas e prestar serviços de levantamento territorial.

### Pesquisa ambiental

*Tópico 49.*

Poderemos trabalhar com diversas especializações científicas.

| Área | Atividades |
|--------|--------|
| Botânica | Estudo de plantas |
| Zoologia | Pesquisa de animais |
| Ecologia | Relações ambientais |
| Geologia | Rochas, minerais e terrenos |
| Meteorologia | Clima e atmosfera |
| Hidrologia | Rios e recursos hídricos |
| Oceanografia | Ambientes marinhos |
| Microbiologia | Amostras ambientais |
| Engenharia ambiental | Monitoramento e recuperação |

Poderemos criar laboratórios especializados, desenvolver equipamentos, solicitar financiamento e publicar pesquisas dentro do universo.

### Preservação e impacto ambiental

*Tópico 49.*

Os jogadores poderão comprar propriedades e transformá-las em reservas naturais particulares.

Também poderemos desenvolver projetos de recuperação de áreas degradadas, reflorestamento, proteção de nascentes, monitoramento de espécies ameaçadas e recuperação de rios.

Por outro lado, mineração, expansão urbana, agricultura e atividades industriais poderão causar impactos ambientais.

Essas consequências afetarão a sociedade, a economia, a saúde, a legislação e a reputação empresarial.

Não quero que a natureza seja um recurso infinito sem consequências.

### Empresas e instituições ambientais

*Tópico 49.*

Poderemos criar novas organizações especializadas em:

- Consultoria ambiental.
- Pesquisa científica.
- Monitoramento climático.
- Recuperação de ecossistemas.
- Turismo ecológico.
- Cartografia.
- Desenvolvimento de sensores.
- Gestão de resíduos.
- Conservação de espécies.
- Produção de mudas e sementes.

Essas empresas poderão atender propriedades rurais, indústrias, universidades, governos e outras instituições.

### Turismo e exploração recreativa

*Tópico 49.*

Nem toda viagem precisará estar relacionada a uma investigação ou empresa.

Poderemos viajar simplesmente para descansar.

Visitar cachoeiras, acampar, pescar, fotografar animais, conhecer praias, fazer trilhas e passar alguns dias em uma propriedade rural.

Também poderemos construir pousadas, hotéis, campings e estabelecimentos turísticos.

A diretriz é que existam motivos para desligarmos os computadores do laboratório e sairmos para conhecer Valdéria.

### Desempenho e simulação ambiental

*Tópico 49.*

Não seria viável processar individualmente cada folha, inseto e gota de água de um país inteiro a cada frame.

Por isso, teremos diferentes níveis de simulação ambiental.

| Nível | Processamento |
|--------|--------|
| Local | Física detalhada próxima aos jogadores |
| Regional | Populações, vegetação, clima e recursos |
| Nacional | Grandes ciclos ambientais e tendências |
| Monitoramento remoto | Instrumentos ativos e eventos registrados |

Um sensor instalado em uma floresta continuará coletando dados mesmo quando estivermos longe, desde que possua energia, armazenamento e condições de funcionamento.

A região não precisará estar sendo renderizada para continuar existindo.

Tudo respeitará o modo temporal escolhido pelos quatro jogadores.

### Valder Nature Engine

*Tópico 49.*

**Valder Nature Engine**

Motor ambiental e ecológico

**Ecossistema persistente de Valdéria**

Uma natureza que existe e evolui independentemente dos jogadores.

**A experiência que quero proporcionar**

Imagine nós quatro preparando uma expedição.

Levamos equipamentos desenvolvidos por nós mesmos, computadores portáteis, câmeras, rádios, baterias e instrumentos científicos.

Passamos vários dias em uma região distante. Durante o dia, pesquisamos plantas, animais e condições ambientais. À noite, ficamos ao redor da fogueira, conversando, preparando alimentos e analisando os dados coletados.

Talvez não aconteça absolutamente nada de extraordinário.

Ou talvez aquela viagem se torne uma das experiências mais memoráveis de toda a campanha.

Isso vocês descobrirão jogando.

As espécies, interfaces, conquistas e modelos de processamento apresentados são propostas de design. A escala e a fidelidade ambiental precisarão ser validadas tecnicamente durante o desenvolvimento.

**Mecânica 49 — proposta consolidada.**

A próxima será **50 — Química, física, matemática, ciência experimental, laboratórios e descoberta de novas tecnologias.**

Quero desenvolver um motor científico que permita aos jogadores formular hipóteses, manipular variáveis, desenvolver experimentos, descobrir propriedades e inventar tecnologias que ainda não existem em Valdéria.

Não quero uma árvore tecnológica convencional. **Quero que o próprio conhecimento seja responsável pela evolução tecnológica do mundo.**

### Administração pública e mobilidade

*Tópico 58.*

A mobilidade estará conectada à política e ao orçamento público.

Os governos poderão:

- Construir rodovias.
- Pavimentar ruas.
- Implantar transporte público.
- Criar ciclovias.
- Construir pontes.
- Ampliar aeroportos.
- Modernizar ferrovias.
- Criar terminais.
- Implantar sistemas inteligentes de trânsito.

Essas obras transformarão fisicamente o mapa.

Uma região isolada poderá se desenvolver depois da construção de uma nova estrada.

### Valder Mobility Engine

*Tópico 58.*

**Valder Mobility Engine**

Motor de transporte, mobilidade e logística

Veículos

Direção

Manutenção

Combustíveis

Trânsito

Rodovias

Transporte público

Ferrovias

Aviação

Portos

Logística

Mudanças

**Mobilidade mundial persistente**

Veículos, pessoas, mercadorias, infraestrutura, viagens e empresas de transporte.

Imagine que começamos sem veículo.

Precisamos trabalhar, então utilizamos ônibus diariamente.

Depois de economizar, compramos nosso primeiro carro usado.

Começamos a viajar para outras cidades, descobrimos lugares, conhecemos pessoas e adquirimos propriedades.

Mais tarde, abrimos uma transportadora, compramos caminhões, contratamos motoristas e começamos a atender empresas.

Nossa transportadora cresce e passa a operar em diferentes regiões.

Enquanto isso, nossos amigos desenvolvem seus próprios negócios e utilizam nossos serviços.

Uma viagem que começou como necessidade acaba se tornando parte da nossa história.

**Quero que o deslocamento tenha importância suficiente para que conheçamos Valdéria de verdade, e não apenas observemos seu mapa.**

**Próxima: 59 — Saúde, medicina, hospitais, doenças e qualidade de vida**

Quero um sistema de saúde completo, integrado à passagem do tempo e à vida dos personagens.

- Hospitais públicos e particulares.
- Clínicas e consultórios.
- Médicos e especialidades.
- Enfermeiros e profissionais de saúde.
- Farmácias.
- Exames e diagnósticos.
- Doenças e tratamentos.
- Acidentes e emergências.
- Saúde mental.
- Alimentação e nutrição.
- Sono e descanso.
- Atividade física.
- Planos de saúde e seguros.
- Medicamentos.
- Reabilitação.
- Envelhecimento.
- Saúde preventiva.

E quero que a saúde seja uma mecânica de verdade: não apenas uma barra de vida. Ela deverá influenciar nossa rotina, capacidade física, bem-estar e decisões, sem transformar o jogo em uma sequência cansativa de obrigações.

## Geografia e viagens

### Distâncias realmente grandes

*Tópico 13.*

Minha proposta inicial de escala:

| Tipo de região | Dimensão sugerida |
|--------|--------|
| Município pequeno | 2–5 km² |
| Cidade média | 10–30 km² |
| Metrópole | 50–100 km² |
| Sítio | 2–20 hectares |
| Fazenda | 50–500 hectares |
| Grandes propriedades rurais | Acima de 1.000 hectares |
| Distância entre cidades | 20–250 km |
| Mundo regional inicial | 10.000 km² |

As dimensões são propostas para balanceamento. A intenção é que uma fazenda seja realmente uma fazenda, e não uma casa com meia dúzia de árvores ao redor.

### Tempo de viagem

*Tópico 13.*

Considerando nosso calendário aprovado, no qual um dia dentro do jogo equivale a seis horas reais:

**Planejador de viagem**

Distância até o destino

**km**

> **Intervalo:** 20 a 400

> **Incremento:** 10

Velocidade média

**km/h**

> **Intervalo:** 20 a 120

> **Incremento:** 5

Consumo do veículo

**km/L**

> **Intervalo:** 5 a 20

Preço do combustível

**¤**

> **Intervalo:** 3 a 10

> **Incremento:** 0.1

Tempo no jogo

Tempo real de gameplay

Combustível necessário

**L**

Custo de ida e volta

**¤**

Estimativa sem paradas, congestionamentos, pedágios ou mudanças climáticas.

Uma investigação distante poderá exigir horas de gameplay distribuídas entre viagem, preparação e investigação.

### Hospedagem durante as missões

*Tópico 13.*

Existirão hotéis, pousadas, motéis, alojamentos rurais e casas disponíveis para aluguel temporário.

**ValderHosp — Hospedagens**

Exemplo de pesquisa para quatro hóspedes

Valores fictícios para exemplificar a economia das viagens.

Nos hotéis, precisaremos fazer check-in, apresentar documentos, pagar as diárias, receber as chaves e levar nossas coisas para os quartos.

Os quartos serão ambientes físicos exploráveis.

### Custos operacionais das expedições

*Tópico 13.*

**AXIOMA — Orçamento de expedição**

Equipe de quatro investigadores

Duração da investigação

**dias**

> **Intervalo:** 1 a 30

Hospedagem por diária

**¤**

> **Intervalo:** 0 a 500

> **Incremento:** 20

Equipamentos e materiais

**¤**

> **Intervalo:** 0 a 3000

> **Incremento:** 50

Valor do contrato

**¤**

> **Intervalo:** 500 a 15000

> **Incremento:** 500

Custo total

**¤**

Resultado financeiro estimado

**¤**

Uma investigação mal planejada poderá consumir todo o lucro do contrato.

### Viagens e acontecimentos nas estradas

*Tópico 13.*

Durante o deslocamento teremos postos de combustível, restaurantes, pedágios, acidentes, congestionamentos, fiscalizações, obras, animais atravessando a estrada e alterações climáticas.

O veículo poderá apresentar problemas mecânicos, furar um pneu ou ficar sem combustível.

Em regiões isoladas, poderemos perder o sinal de internet e telefonia, tornando necessário utilizar equipamentos de comunicação próprios.

### Otimização do mundo aberto

*Tópico 13.*

Uma região de 10.000 km², utilizando células de 10 × 10 cm, representaria teoricamente **um trilhão de células**.

Por isso, a Valder Engine precisará trabalhar com regiões carregadas sob demanda, armazenamento esparso, chunks, níveis de detalhe e simulação simplificada de áreas distantes.

Os quatro jogadores poderão estar em cidades diferentes simultaneamente, sem que o servidor precise manter toda a geometria do país carregada na memória.

O objetivo é que uma investigação distante tenha o peso de uma verdadeira expedição científica. Sair de Aurora, viajar pela rodovia, chegar a uma fazenda enorme, organizar os equipamentos e passar noites naquele lugar sem saber o que encontraremos.

E depois voltar para casa, analisar tudo no laboratório e preparar o relatório para o cliente.

**Quero que a viagem faça parte da aventura, e não seja apenas uma tela de carregamento.**

### Natureza, ecossistemas, biomas, fauna e exploração ambiental

*Tópico 49.*

Myster, quero que sair de uma cidade seja uma experiência completamente diferente de permanecer nela.

Não quero que as florestas sejam apenas conjuntos de árvores decorativas entre duas cidades. Quero ecossistemas vivos, regiões remotas, espécies próprias, fenômenos naturais e lugares onde possamos passar vários dias explorando.

E quero preservar o mistério. Algumas coisas existentes na natureza de Valdéria vocês só conhecerão quando estiverem jogando.

### Biomas e diversidade ambiental

*Tópico 49.*

**Florestas tropicais**

Vegetação densa, biodiversidade e elevada umidade.

**Cerrados**

Vegetação característica, campos e períodos de seca.

**Regiões montanhosas**

Altitude, temperaturas variadas e terrenos difíceis.

**Áreas alagadas**

Rios, pântanos e ecossistemas aquáticos.

**Regiões costeiras**

Praias, manguezais, ilhas e oceanos.

**Cavernas**

Ambientes subterrâneos com características próprias.

Cada região terá composição de solo, temperatura, umidade, altitude, vegetação, fauna, disponibilidade de recursos e condições climáticas próprias.

A inspiração ambiental será predominantemente brasileira.

### Ecossistemas vivos

*Tópico 49.*

**Ciclo ecológico de Valdéria**

Modelo conceitual simplificado das relações ecológicas simuladas.

As populações animais dependerão da disponibilidade de alimento, água, abrigo e condições ambientais.

A redução excessiva de uma espécie poderá afetar outras. A poluição de um rio poderá prejudicar peixes, animais terrestres, plantações e moradores de cidades próximas.

As consequências não serão exclusivamente visuais.

### Fauna selvagem

*Tópico 49.*

**Onças**

**Capivaras**

**Tucanos**

**Macacos**

**Lobos-guarás**

**Tamanduás**

Também teremos serpentes, insetos, aranhas, anfíbios, peixes, aves, pequenos mamíferos e outras espécies.

Os animais terão comportamentos próprios: procurar alimento, proteger território, descansar, reproduzir-se, fugir de ameaças e cuidar dos filhotes.

Não serão criaturas espalhadas aleatoriamente pelo mapa apenas para serem encontradas pelos jogadores.

### Exploração e expedições

*Tópico 49.*

A diretriz é que possamos organizar expedições científicas.

Uma expedição poderá exigir barracas, mochilas, lanternas, baterias, alimentos, água, roupas adequadas, rádios, ferramentas, mapas, instrumentos científicos e equipamentos de primeiros socorros.

Precisaremos considerar o peso e as dimensões de tudo.

Uma expedição de três dias será diferente de uma viagem de algumas horas.

Poderemos utilizar veículos preparados, montar acampamentos e construir bases de pesquisa temporárias.

### Clima avançado

*Tópico 49.*

**Céu limpo**

**Tempestades**

**Neblina**

**Estiagem**

O clima será regional e dinâmico.

Teremos temperatura, umidade, pressão atmosférica, direção e velocidade do vento, precipitação, nebulosidade e radiação solar.

As condições climáticas influenciarão a agricultura, a saúde, a geração de energia, o trânsito, a propagação de sinais, as construções e o funcionamento dos equipamentos.

Poderá estar chovendo intensamente em Aurora enquanto outra cidade permanece ensolarada.

### Mundo aberto e escala geográfica

*Tópico 58.*

O mapa será um mundo aberto de grandes dimensões.

Teremos:

- Grandes metrópoles.
- Cidades médias.
- Municípios pequenos.
- Vilarejos.
- Fazendas extensas.
- Distritos industriais.
- Rodovias.
- Estradas rurais.
- Regiões montanhosas.
- Litoral.
- Florestas.
- Áreas de preservação.
- Regiões comerciais e portuárias.

Cada cidade terá sua própria infraestrutura e economia.

Não quero cidades que sejam apenas cenários decorativos. Elas terão bairros, estabelecimentos, ruas, empresas, moradores e conexões rodoviárias.

### Viagens entre cidades

*Tópico 58.*

Esta será uma das mecânicas mais importantes.

Não quero cidades grudadas umas nas outras.

Teremos distâncias que realmente exigirão planejamento.

Uma viagem poderá envolver:

- Horas de estrada.
- Paradas para abastecimento.
- Alimentação.
- Hospedagem.
- Pedágios.
- Manutenção.
- Condições climáticas.
- Cansaço.
- Imprevistos.

Poderemos viajar sozinhos ou com os outros jogadores.

Também poderemos fazer viagens longas de ônibus, trem ou avião, dependendo das rotas disponíveis.

### Hospedagem durante viagens

*Tópico 58.*

A diretriz é que as viagens tenham uma dimensão de sobrevivência cotidiana.

Se sairmos de uma cidade e precisarmos passar a noite em outra região, poderemos procurar:

- Hotéis.
- Pousadas.
- Motéis.
- Hostels.
- Hospedagens rurais.
- Campings.
- Fazendas que recebem visitantes.

Também quero preservar os acontecimentos espirituais que já estamos desenvolvendo.

Uma pousada aparentemente comum poderá apresentar fenômenos causados por presenças efetivamente existentes na simulação.

Um egum, um kiumba ou outra presença poderá estar associado a determinado local, com personalidade, intenção, comportamento e histórico.

Não serão apenas sons aleatórios para assustar o jogador.

### Clima e condições de deslocamento

*Tópico 58.*

O clima influenciará os transportes.

Teremos:

- Chuvas fortes.
- Neblina.
- Enchentes.
- Lama.
- Ventos.
- Calor intenso.
- Baixa visibilidade.

As condições poderão reduzir a velocidade, aumentar o consumo, causar interdições e exigir rotas alternativas.

Também haverá diferenças entre veículos preparados para determinadas condições e veículos inadequados.

## Veículos, condução e guarda

### Veículos, transporte e mecânica automotiva

*Tópico 14.*

Os veículos serão objetos físicos completamente funcionais, personalizáveis e modificáveis. Não serão apenas ferramentas para aumentar a velocidade de deslocamento do personagem.

### Categorias de veículos

*Tópico 14.*

Futuramente, também poderemos utilizar embarcações, helicópteros e aeronaves.

### Compra de veículos novos e usados

*Tópico 14.*

Teremos concessionárias, lojas de seminovos, leilões, classificados e negociações diretamente com proprietários NPCs.

**ValderCar**

Classificados automotivos

Modelos e preços ilustrativos do mercado fictício.

Veículos usados poderão apresentar problemas que o vendedor não informou.

Poderemos realizar testes, levar o veículo a uma oficina, utilizar scanners de diagnóstico, negociar descontos e consultar seu histórico documental.

### Direção dos veículos

*Tópico 14.*

A condução acontecerá diretamente no mundo 2D, mantendo a perspectiva visual do jogo.

**Mockup — Painel veicular**

Velocidade simulada

**km/h**

> **Intervalo:** 0 a 180

Combustível

**%**

> **Intervalo:** 0 a 100

- P
- R
- N
- D

Demonstração conceitual do painel. A física veicular definitiva determinará a velocidade, rotação e consumo.

Teremos câmbio manual e automático, aceleração, frenagem, embreagem, freio de estacionamento, faróis, setas, buzina, limpadores de para-brisa e controle de tração, conforme o modelo.

### Mecânica automotiva completa

*Tópico 14.*

Assim como os computadores, os veículos terão componentes individuais.

Esquema conceitual de componentes mecânicos independentes.

Poderemos abrir o capô, substituir peças, trocar óleo, reparar pneus, trocar baterias, verificar fluidos e realizar diagnósticos eletrônicos.

Também será possível desenvolver nossos próprios scanners automotivos utilizando placas eletrônicas e ValderScript.

### Desgaste e manutenção

*Tópico 14.*

**Valder AutoDiag**

Inspeção técnica de veículo usado

**Manutenção recomendada**

Bateria e pneus dianteiros necessitam de avaliação.

As condições reais das peças só serão conhecidas após inspeções ou testes adequados.

O desgaste ocorrerá conforme quilometragem, idade, utilização, carga, qualidade das peças e maneira de dirigir.

Podemos inclusive acabar parados na estrada durante uma missão por falta de manutenção preventiva.

### Documentação e legislação

*Tópico 14.*

Os veículos possuirão placa, número de identificação, registro de propriedade, licenciamento, impostos, histórico de manutenção, multas e seguro.

Os personagens poderão frequentar autoescolas, realizar provas e obter habilitações para diferentes categorias.

Também existirão radares, semáforos, agentes de trânsito e fiscalizações rodoviárias.

### Os quatro jogadores dentro do veículo

*Tópico 14.*

Todos poderão viajar juntos no mesmo carro.

O motorista controlará o veículo, enquanto os passageiros poderão utilizar o celular, consultar mapas, conversar, comer, dormir, observar a paisagem ou operar equipamentos portáteis.

Será possível trocar de motorista durante viagens longas, dividir o grupo entre dois veículos ou enviar parte da equipe de volta para Aurora enquanto os demais continuam a investigação.

### Transporte, indústria automotiva, mecânica veicular e logística

*Tópico 39.*

A viagem exige escolher veículo, preparar bagagem, conferir combustível e pneus, organizar a rota, prever paradas e decidir onde passar a noite. O desenvolvimento automotivo pode abranger estrutura, eletrônica e software embarcado. As implementações usam o sistema compartilhado de veículos e carga.

### Transportes, veículos, trânsito, logística e mobilidade

*Tópico 58.*

A diretriz é que o deslocamento seja uma parte real da experiência.

Não quero um mapa enorme em que atravessamos uma cidade em dois minutos ou chegamos a outro município apertando um botão.

**Valdéria precisa ter distâncias, infraestrutura, trânsito, estradas, viagens e uma economia de transporte própria.**

### Sistema de veículos

*Tópico 58.*

Teremos diversas categorias de veículos.

| Categoria | Exemplos |
|--------|--------|
| Passeio | Hatch, sedã, SUV |
| Duas rodas | Bicicletas, motos |
| Utilitários | Picapes e vans |
| Carga | Caminhões e carretas |
| Passageiros | Ônibus e micro-ônibus |
| Especiais | Ambulâncias, bombeiros e viaturas |
| Agrícolas | Tratores e colheitadeiras |
| Industriais | Empilhadeiras e máquinas |

Cada veículo terá características individuais:

- Motor.
- Potência.
- Torque.
- Consumo.
- Peso.
- Dimensões.
- Capacidade de carga.
- Capacidade de passageiros.
- Velocidade máxima.
- Aceleração.
- Frenagem.
- Tração.
- Suspensão.
- Durabilidade.

Dois veículos da mesma categoria poderão apresentar comportamentos muito diferentes.

### Fabricantes e indústria automobilística

*Tópico 58.*

Quero fabricantes com identidade própria, fábricas, concessionárias, linhas de produtos e evolução tecnológica.

Poderemos encontrar marcas conhecidas e fabricantes fictícios do universo.

Cada fabricante terá:

- Catálogo de veículos.
- Histórico.
- Tecnologias.
- Posicionamento de mercado.
- Faixa de preços.
- Rede de concessionárias.
- Assistência técnica.
- Peças de reposição.

Também poderemos fundar uma fabricante de veículos e desenvolver nossos próprios modelos.

### Compra e venda de veículos

*Tópico 58.*

Poderemos comprar veículos em:

- Concessionárias.
- Lojas independentes.
- Feirões.
- Leilões.
- Classificados.
- Negociações particulares.

Os veículos usados terão histórico de utilização, quilometragem, manutenção, avarias e estado de conservação.

Também poderemos vender nossos veículos, negociar preços e financiar compras.

### Direção e condução física

*Tópico 58.*

Quero dirigir utilizando o personagem.

Não será apenas selecionar um destino e aparecer nele.

O jogador poderá:

1. Aproximar-se do veículo.
2. Abrir a porta.
3. Entrar.
4. Ajustar-se ao banco.
5. Ligar o veículo.
6. Engatar a marcha.
7. Dirigir.
8. Estacionar.
9. Desligar.
10. Sair do veículo.

A direção terá física própria, adaptada ao estilo top-down 2D.

Teremos aceleração, frenagem, colisões, curvas, aderência, inércia e comportamento diferente conforme o veículo.

Também poderemos utilizar controles compatíveis com teclado, controle e volante, quando suportados.

### Carteira de habilitação

*Tópico 58.*

Os personagens precisarão obter habilitações para conduzir determinadas categorias.

Teremos:

- Aulas teóricas.
- Aulas práticas.
- Exames.
- Categorias de habilitação.
- Renovação.
- Suspensão.
- Penalidades.

A habilitação poderá ser exigida por empresas para contratação de motoristas.

### Combustíveis e energia

*Tópico 58.*

Os veículos terão sistemas de abastecimento.

Teremos:

- Gasolina.
- Etanol.
- Diesel.
- GNV.
- Energia elétrica.
- Outros combustíveis conforme a evolução tecnológica.

O consumo dependerá do motor, peso, velocidade, carga, terreno e estilo de condução.

Os postos terão preços diferentes conforme localização, concorrência, fornecedores e mercado de combustíveis.

Poderemos fundar uma rede de postos e administrar o abastecimento de frotas.

### Manutenção e mecânica automotiva

*Tópico 58.*

A diretriz é que os veículos precisem de manutenção real.

Os componentes terão desgaste:

- Pneus.
- Freios.
- Suspensão.
- Motor.
- Transmissão.
- Bateria.
- Sistema elétrico.
- Arrefecimento.
- Lubrificação.
- Direção.

Poderemos realizar revisões, trocar peças, consertar avarias e personalizar os veículos.

Uma manutenção negligenciada poderá causar falhas e quebras durante viagens.

Também poderemos abrir oficinas e contratar mecânicos.

### Personalização de veículos

*Tópico 58.*

Poderemos personalizar:

- Pintura.
- Rodas.
- Pneus.
- Suspensão.
- Motor.
- Escapamento.
- Interior.
- Bancos.
- Iluminação.
- Adesivos.
- Acessórios.
- Sistemas de som.

As modificações poderão alterar aparência e desempenho.

Algumas alterações precisarão ser homologadas para circulação.

### Trânsito e comportamento dos motoristas

*Tópico 58.*

Não quero carros circulando aleatoriamente pelas ruas.

Os NPCs terão destinos e compromissos.

Um morador poderá sair de casa, dirigir até o trabalho, estacionar, realizar suas atividades e retornar.

O trânsito será influenciado por:

- Horários.
- Volume de veículos.
- Obras.
- Acidentes.
- Condições climáticas.
- Eventos.
- Sinalização.
- Capacidade das vias.

Teremos semáforos, cruzamentos, rotatórias, faixas, sinalização e regras de trânsito.

Uma avenida poderá ficar congestionada no horário de pico.

Uma obra poderá obrigar os motoristas a utilizar rotas alternativas.

### Acidentes e ocorrências rodoviárias

*Tópico 58.*

Poderão acontecer acidentes.

Teremos colisões, veículos quebrados, pneus furados, panes elétricas, problemas mecânicos e ocorrências causadas por condições climáticas.

As consequências dependerão da velocidade, do veículo, das condições da via e dos equipamentos de segurança.

Poderemos chamar guinchos, solicitar assistência, registrar ocorrências e acionar serviços de emergência.

Os acidentes também afetarão o trânsito.

### Estradas e rodovias

*Tópico 58.*

As rodovias serão estruturas físicas do mundo.

Teremos:

- Pistas simples e duplicadas.
- Rodovias expressas.
- Estradas estaduais.
- Estradas municipais.
- Estradas rurais.
- Trechos de terra.
- Túneis.
- Pontes.
- Viadutos.
- Pedágios.
- Postos de serviço.
- Áreas de descanso.

As condições das estradas poderão variar.

Uma estrada rural poderá ficar praticamente intransitável após chuvas intensas.

Uma rodovia moderna permitirá deslocamentos mais rápidos, mas poderá ter pedágios.

### Infraestrutura urbana e estacionamento

*Tópico 58.*

As cidades terão:

- Estacionamentos públicos.
- Garagens privadas.
- Edifícios-garagem.
- Vagas de rua.
- Ciclovias.
- Calçadas.
- Terminais.
- Pontos de ônibus.
- Áreas de carga e descarga.

Poderemos comprar ou administrar estacionamentos.

O preço e a disponibilidade das vagas dependerão da região e da demanda.

### Mercado de veículos usados e colecionismo automotivo

*Tópico 58.*

Poderemos adquirir veículos antigos, restaurá-los e colecioná-los.

Teremos modelos históricos, raros e especiais.

O estado de conservação, originalidade, procedência e raridade influenciarão os valores.

Poderemos participar de encontros automotivos, exposições e eventos de restauração.

Também poderemos montar uma garagem particular para nossa coleção.

## Rede de transporte e carga

### Transporte público

*Tópico 14.*

Como inicialmente teremos recursos limitados, não precisaremos comprar um carro imediatamente.

Existirão ônibus municipais, ônibus rodoviários, táxis, aplicativos de transporte, metrôs, trens e locadoras de veículos.

Os ônibus terão linhas, pontos, horários e trajetos reais dentro do mundo. Precisaremos aguardar a chegada, pagar a passagem e embarcar fisicamente.

Também poderemos viajar como passageiros enquanto um NPC dirige.

### Porta-malas e transporte físico

*Tópico 14.*

Os veículos terão compartimentos reais. Não será possível carregar equipamentos ilimitadamente.

**Preparação de carga — Expedição AXIOMA**

- Carro
- Picape
- Van

Volume ocupado

**/  L**

Limite disponível para carga

**/  kg**

No jogo, também serão consideradas as dimensões, a geometria e a disposição física dos objetos. Capacidades ilustrativas.

Precisaremos abrir o porta-malas, carregar cada equipamento com o personagem, posicioná-lo e fechar o compartimento.

### Transporte público urbano

*Tópico 58.*

As cidades terão sistemas de transporte público.

Poderemos utilizar:

- Ônibus.
- Micro-ônibus.
- Metrô.
- Trens urbanos.
- VLT.
- Bondes.
- Transporte complementar.

Cada linha terá itinerário, horários, veículos, tarifas e capacidade.

Poderemos consultar horários, comprar passagens, embarcar, desembarcar e realizar integrações.

Os moradores utilizarão transporte público para suas rotinas.

Também poderemos fundar empresas de transporte coletivo ou participar de concessões públicas.

### Ferrovias e trens intermunicipais

*Tópico 58.*

Quero ferrovias conectando regiões distantes.

Teremos:

- Trens de passageiros.
- Trens regionais.
- Trens de longa distância.
- Ferrovias de carga.
- Terminais ferroviários.
- Estações.
- Pátios de manutenção.

As viagens ferroviárias terão horários e duração próprios.

Poderemos comprar passagens, transportar mercadorias e administrar empresas ferroviárias.

### Aeroportos e aviação

*Tópico 58.*

Teremos aeroportos regionais, nacionais e internacionais.

Poderemos viajar de avião, comprar passagens, realizar check-in, embarcar e despachar bagagens.

Também poderemos adquirir aeronaves e fundar empresas aéreas.

As operações incluirão pilotos, comissários, mecânicos, controladores e funcionários aeroportuários.

Os voos terão rotas, horários, custos e condições operacionais.

### Portos e transporte marítimo

*Tópico 58.*

O litoral terá portos e terminais de carga.

Poderemos transportar:

- Contêineres.
- Máquinas.
- Veículos.
- Produtos agrícolas.
- Matérias-primas.
- Mercadorias industriais.

Existirão navios cargueiros, embarcações de passageiros, terminais e empresas de navegação.

Os portos serão fundamentais para o comércio internacional.

### Transporte de móveis, caixas e malas

*Tópico 58.*

Essa mecânica estará integrada ao sistema de inventário e armazenamento que já definimos.

Poderemos transportar nossos pertences utilizando:

- Malas.
- Mochilas.
- Caixas.
- Sacolas.
- Baús.
- Reboques.
- Porta-malas.
- Compartimentos de carga.

O personagem precisará carregar, organizar, colocar e retirar os objetos fisicamente.

Não quero que um inventário ilimitado faça todos os móveis desaparecerem dentro de um personagem.

A capacidade de transporte dependerá do veículo, espaço disponível, peso e volume.

### Sistema de mudança residencial

*Tópico 58.*

Poderemos mudar de casa utilizando veículos próprios ou empresas especializadas.

Teremos que:

1. Embalar os objetos.
2. Organizar as caixas.
3. Preparar os móveis.
4. Contratar transporte, se necessário.
5. Carregar os veículos.
6. Realizar a viagem.
7. Descarregar.
8. Organizar a nova residência.

Uma mudança poderá exigir mais de uma viagem.

Também poderemos contratar empresas de mudança e acompanhar a execução do serviço.

### Logística e transporte de cargas

*Tópico 58.*

Quero uma cadeia logística completa.

Teremos:

- Centros de distribuição.
- Galpões.
- Armazéns.
- Transportadoras.
- Operadores logísticos.
- Terminais de carga.
- Transportadores autônomos.
- Empresas de entregas.

As mercadorias precisarão sair de algum lugar, percorrer uma rota e chegar ao destino.

Poderemos transportar produtos entre cidades e países.

Os contratos terão volumes, prazos, preços, condições e responsabilidades.

### Transportadoras e empresas de entrega

*Tópico 58.*

Poderemos fundar nossa própria transportadora.

Administraremos:

- Frota.
- Motoristas.
- Rotas.
- Combustível.
- Manutenção.
- Contratos.
- Centros de distribuição.
- Entregas.
- Custos operacionais.
- Indicadores de desempenho.

Os clientes poderão acompanhar suas encomendas.

Uma entrega poderá atrasar devido a trânsito, acidentes, condições climáticas ou problemas operacionais.

Também poderemos desenvolver sistemas próprios de rastreamento e gestão de frotas.

### Transporte agrícola

*Tópico 58.*

As fazendas terão necessidades específicas de transporte.

Poderemos utilizar tratores, caminhões agrícolas, colheitadeiras, carretas e máquinas especializadas.

A produção precisará ser transportada até depósitos, cooperativas, indústrias e mercados.

As distâncias dentro de uma fazenda também serão relevantes.

Uma propriedade rural grande poderá exigir veículos próprios para deslocamento interno.

### Empresas de transporte e mercado de fretes

*Tópico 58.*

O mercado terá oferta e demanda por transporte.

Uma indústria poderá procurar uma transportadora para distribuir seus produtos.

Uma fazenda poderá contratar caminhões para transportar a safra.

Uma loja poderá contratar serviços de entrega.

Os preços variarão conforme distância, carga, urgência, combustível, capacidade e disponibilidade.

Poderemos negociar contratos de longo prazo e construir uma grande rede logística.

### Serviços de emergência e assistência

*Tópico 58.*

O mundo terá serviços de transporte emergencial.

- Ambulâncias.
- Bombeiros.
- Polícia.
- Guinchos.
- Resgate rodoviário.
- Assistência mecânica.
- Serviços de apoio.

Essas equipes terão veículos, funcionários, equipamentos e áreas de cobertura.

Poderemos trabalhar nessas organizações ou fundar empresas de assistência e reboque.

### Transporte cooperativo entre os quatro jogadores

*Tópico 58.*

Poderemos viajar juntos, dividir despesas, organizar caronas e transportar objetos coletivamente.

Podemos também manter veículos diferentes e formar uma pequena frota.

Um jogador poderá dirigir enquanto outro cuida da navegação.

Outro poderá administrar a logística de uma mudança ou entrega.

As viagens poderão gerar histórias cooperativas e acontecimentos inesperados.

### Conquistas de transporte

*Tópico 58.*

**Minha primeira chave**
Compre seu primeiro veículo.

**Motorista habilitado**
Obtenha sua primeira habilitação.

**Pé na estrada**
Realize sua primeira viagem intermunicipal.

**Viajante**
Visite dez cidades diferentes.

**Longa distância**
Conclua uma viagem de longa distância.

**Mecânico de garagem**
Realize sua primeira manutenção completa.

**Empresário dos transportes**
Fundar uma transportadora.

**Frota própria**
Administre dez veículos.

**Logística internacional**
Conclua uma operação de transporte entre países.

**Colecionador automotivo**
Reúna uma coleção de veículos raros.

**????????**
Conquista secreta.

**????????**
Conquista secreta.
