# Produção rural, indústria, cadeias e comércio

[Índice](../README.md) · [Grafo](00_GRAFO_E_INVENTARIO.md) · [Sequência](08_ROADMAP_E_VALIDACAO.md)

Cultivo, indústria e comércio compartilham lotes, estoque e transporte. Vendedores e preços não dependem exclusivamente dos quatro protagonistas.

Os números, marcas provisórias e telas de exemplo não fecham o balanceamento. As decisões diretas abaixo prevalecem sobre propostas e exemplos nos blocos de detalhe. Não é uma descrição de funcionalidade já implementada.

### Pedido físico e pós-venda

`pedido criado → pagamento em processamento → aprovado → despachado → em rota → em atendimento → entregue`. Boleto compensa em dois dias úteis; entrega Full chega no dia seguinte à aprovação com horário variável. Entregador toca campainha, aguarda e volta à base sem recebedor. Na terceira falha, devolução e estorno. Tempo de espera e calendário de reentrega ainda precisam de balanceamento. Adicionar vendedor fraudulento sem rotular toda oferta pela verdade interna: reputação visível, reclamação e pós-venda. Nenhum item aparece no inventário antes do recebimento físico.
## Mockup de referência

```text
COMPRA FULL | Caixa física | Endereço cadastrado
Aguardando boleto → aprovado → em rota
                              ↓
Campainha (1/3) ── atendido → produto recebido
      └ sem recebedor → base → nova tentativa
                  terceira falha → devolução + estorno
```

## Critérios de aceite propostos

- Boleto libera pedido após dois dias úteis; feriados/fins de semana não compensam.
- Entrega Full no dia seguinte à aprovação, horário variável, campainha e espera; até três tentativas, depois devolução com estorno único.
- Rastrear lote entre produção, estoque, transporte, loja e descarte sem duplicar estoque.

## Integrações, exemplos e progressão

### Marketplace

*Tópico 06.*

Seguindo nossa regra de marcas fictícias inspiradas na realidade, minha sugestão é utilizar o nome **Mercado Valder**, inspirado no Mercado Livre, mantendo uma modalidade de entrega Full.

**Mercado Valder**

Buscar produtos e marcas

**Kingsbyte SSD 480 GB**

Novo · Garantia de 12 meses

**¤ 279,90**

Forma de entrega

Full — próximo dia após aprovação

Normal — 3 a 5 dias após aprovação

Econômica — 7 a 10 dias após aprovação

Forma de pagamento

Transferência instantânea

Cartão bancário

Boleto bancário

Prazo de aprovação

Previsão de entrega

Mockup conceitual da loja virtual.

O marketplace terá vendedores independentes, avaliações, reputação, estoque, anúncios, garantias, devoluções e histórico de compras.

### Fraudes comerciais

*Tópico 06.*

Nem todos os vendedores serão honestos. Cada vendedor terá uma reputação pública e um histórico comportamental interno, que o jogador não conseguirá visualizar completamente.

**Exemplo de compra no Mercado Valder**

**Mercado Valder**

**Kingsbyte SSD 480 GB**

Comparação entre vendedores

Nenhum vendedor será identificado automaticamente como fraudulento.

O jogador poderá encontrar situações como:

- Produtos falsificados.
- Produtos usados anunciados como novos.
- Componentes com especificações inferiores às anunciadas.
- Pendrives com capacidade real inferior à informada.
- Caixas vazias ou com produtos diferentes.
- Vendedores que não despacham a mercadoria.
- Avaliações falsas.
- Produtos defeituosos.
- Lojas virtuais fraudulentas.

Um preço muito baixo não significará necessariamente fraude. Poderá ser uma promoção legítima, uma liquidação ou uma oportunidade de compra.

### Descoberta de fraudes

*Tópico 06.*

Imagine que Myster compre um pendrive de 128 GB por um preço muito abaixo do mercado.

**Kingsbyte DataGo**

Capacidade anunciada: 128 GB

Capacidade anunciada

**128 GB**

Capacidade identificada após diagnóstico

**8 GB**

Produto incompatível com o anúncio

O problema somente foi identificado após a realização de testes pelo jogador.

Isso se conecta diretamente às habilidades tecnológicas dos personagens. Eles poderão desenvolver programas de diagnóstico no ValderOS, testar componentes e produzir relatórios técnicos.

### Detalhamento complementar

*Tópicos 17, 42, 43, 44.*

Eu mencionei as ervas espirituais, mas não aprofundei o sistema. E quero que ele seja muito mais complexo do que a agricultura convencional, porque estará diretamente ligado aos trabalhos espirituais e ao desenvolvimento mediúnico.

Agora vamos para uma das atividades mais importantes da economia de Valdéria. E quero dar uma atenção especial às fazendas, à agricultura e às plantas utilizadas nas nossas atividades espirituais.

Agora chegamos a uma das mecânicas que mais vão permitir nossa independência tecnológica e econômica.

A diretriz é que possamos começar comprando componentes e matérias-primas, mas que, conforme evoluirmos, consigamos fabricar praticamente tudo dentro das nossas próprias indústrias.

Agora vamos trabalhar em algo que dará vida econômica às cidades. Quero que Valdéria tenha comércio de verdade, com lojas, consumidores, fornecedores, concorrência e negócios de todos os tamanhos.

### Automação industrial programável

*Tópico 17.*

Utilizando ValderScript, poderemos programar a lógica de funcionamento de uma fábrica inteira.

```javascript
import industrial
import sensors

conveyor = industrial.connect("STEIRA-01")
robot = industrial.connect("ROBO-01")
sensor = sensors.connect("PRESENCA-01")

when sensor.detected {
    conveyor.stop()
    robot.pick()
    robot.place("ESTACAO-02")
    conveyor.start()
}
```

A sintaxe é uma proposta ilustrativa para a linguagem do jogo.

Cada comando dependerá de equipamentos realmente existentes, conectados e compatíveis.

Uma falha no sensor ou no código poderá interromper a produção, causar desperdício ou danificar mercadorias.

### Desenvolvimento de produtos próprios

*Tópico 17.*

Poderemos fabricar e comercializar produtos inteiramente criados por nós.

Definiremos marca, modelo, especificações, embalagem, preço, garantia e estratégia comercial.

Inclusive, um equipamento científico desenvolvido inicialmente na casa alugada poderá, anos depois, ser fabricado em milhares de unidades e comercializado internacionalmente.

### Automação agrícola pela AXIOMA

*Tópico 17.*

Imagine comprarmos uma fazenda e desenvolvermos toda a sua infraestrutura tecnológica.

Poderemos construir sensores de umidade do solo, estações meteorológicas, sistemas de irrigação inteligentes, drones de monitoramento, tratores autônomos e robôs de colheita.

E, futuramente, a própria Shiyori IA poderá auxiliar na administração e otimização dessa infraestrutura, desde que tenhamos desenvolvido todas as tecnologias necessárias.

### Impacto ambiental

*Tópico 17.*

A produção também terá consequências ambientais: consumo de água, poluição, geração de resíduos, desmatamento, contaminação do solo, emissão de gases e alterações nos ecossistemas.

Poderemos investir em reciclagem, tratamento de resíduos, energia renovável e tecnologias de produção sustentável.

**O princípio é que tudo tenha origem, transformação e destino.** A economia, a agricultura, a indústria, os transportes, a tecnologia e a sociedade funcionarão como partes de uma mesma simulação.

### Herbário pessoal

*Tópico 17.*

Teremos um livro físico ou aplicativo no ValderOS para registrar descobertas botânicas.

**Herbário de Myster**

Exemplo de progresso individual

**18 / 100+**

Espécies identificadas

Poderemos compartilhar conhecimentos entre nós, mas não desbloquearemos automaticamente todas as propriedades de uma planta simplesmente por encontrá-la.

### Integração com os trabalhos espirituais

*Tópico 17.*

Os trabalhos poderão utilizar combinações livres de ervas, velas, objetos, materiais e outros elementos.

Não existirão receitas únicas para cada objetivo. Diferentes combinações poderão produzir resultados semelhantes, enquanto algumas poderão ser incompatíveis ou apresentar efeitos inesperados.

A qualidade dos materiais, sua conservação, o ambiente e o conhecimento do personagem terão influência nos resultados.

**Quero que seja possível um dos quatro jogadores se dedicar quase inteiramente à botânica espiritual**, possuindo uma fazenda especializada, uma estufa, um laboratório, uma loja de artigos religiosos e um conhecimento profundo sobre plantas que os demais jogadores sequer conhecem.

E ainda teremos espécies, comportamentos e descobertas secretas que vocês só conhecerão jogando.

### Instalações rurais

*Tópico 42.*

Uma fazenda precisará de infraestrutura.

Poderemos construir:

- Galpões.
- Celeiros.
- Silos.
- Estufas.
- Currais.
- Estábulos.
- Aviários.
- Ordenhadeiras.
- Depósitos.
- Oficinas.
- Laboratórios agrícolas.
- Reservatórios.
- Sistemas de irrigação.

Tudo utilizando a Valder Construction Engine.

### Mercado de alimentos

*Tópico 42.*

A economia alimentar será dinâmica.

Os preços dependerão de:

- Oferta.
- Demanda.
- Safras.
- Clima.
- Custos de produção.
- Transporte.
- Armazenamento.
- Importações e exportações.

Uma região poderá enfrentar escassez de determinado produto enquanto outra terá excedente.

Poderemos aproveitar oportunidades comerciais.

### Pesquisa e desenvolvimento agrícola

*Tópico 42.*

Teremos instituições de ensino, pesquisadores, publicações, experimentos e centros de pesquisa.

Poderemos estudar agronomia, botânica, engenharia agrícola, veterinária e agroecologia.

Também quero referências brasileiras importantes dessas áreas representadas no universo, com personagens inspirados em profissionais e pesquisadores reconhecidos, publicações, blogs, livros e materiais de ensino.

Assim como faremos com programação, não será uma profissão ensinada apenas por uma árvore de habilidades.

### Nossa própria empresa agroindustrial

*Tópico 42.*

Imagine a evolução:

**AXIOMA Agroindustrial**

1. Começar com uma pequena propriedade.
2. Desenvolver os primeiros cultivos.
3. Adquirir máquinas e contratar funcionários.
4. Comprar propriedades rurais maiores.
5. Construir armazéns e silos.
6. Instalar uma indústria de processamento.
7. Estabelecer contratos comerciais.
8. Expandir a distribuição para outras cidades.

Poderemos criar um grupo empresarial que controle fazendas, indústrias, transportadoras e distribuidores.

### Integração com a vida cotidiana

*Tópico 42.*

Os alimentos produzidos no mundo serão utilizados pelos moradores.

Isso significa que nossa produção poderá abastecer:

- Mercados.
- Restaurantes.
- Hospitais.
- Escolas.
- Hotéis.
- Residências.
- Indústrias alimentícias.

A produção de uma fazenda poderá influenciar os preços e a disponibilidade de alimentos em uma cidade inteira.

E os nossos próprios personagens poderão consumir os alimentos que produzirem.

### Conquistas

*Tópicos 42, 43, 44.*

**Primeira colheita**
Realize sua primeira colheita.

**Jardineiro**
Cultive dez espécies diferentes.

**Conhecedor das ervas**
Descubra diversas espécies botânicas.

**Vida no campo**
Adquira sua primeira propriedade rural.

**Criador**
Inicie sua primeira criação de animais.

**Grande produtor**
Administre uma fazenda comercial.

**Do campo à indústria**
Construa uma indústria alimentícia.

**Agroindustrial**
Controle uma cadeia produtiva completa.

**Guardião das sementes**
Descubra uma espécie vegetal rara.

**????????**
Conquista secreta.

**Primeira fabricação**
Produza seu primeiro componente.

**Metalúrgico**
Produza sua primeira liga metálica.

**Mãos de engenheiro**
Desenvolva um equipamento eletrônico.

**Inventor**
Crie um produto original.

**Primeira fábrica**
Construa sua primeira unidade industrial.

**Produção em escala**
Automatize uma linha de fabricação.

**Independência industrial**
Controle uma cadeia produtiva completa.

**Fabricante nacional**
Desenvolva uma marca industrial reconhecida.

**????????**
Conquista secreta.

**Primeira venda**
Realize sua primeira venda comercial.

**Comerciante**
Abra seu primeiro estabelecimento.

**Cliente fiel**
Conquiste uma base de consumidores recorrentes.

**Mestre da gastronomia**
Administre um restaurante de sucesso.

**Supermercadista**
Construa um supermercado completo.

**Comércio digital**
Realize sua primeira venda online.

**Expansão**
Abra lojas em três cidades.

**Rede nacional**
Administre uma grande rede comercial.

**????????**
Conquista secreta.

As conquistas terão progressão interna e serão preparadas para integração com as conquistas da Steam, já que a publicação do jogo nessa plataforma faz parte do objetivo do projeto.

### Nosso laboratório de desenvolvimento

*Tópico 43.*

Quero conectar diretamente essa mecânica aos equipamentos que construiremos durante o jogo.

Imagine nosso primeiro equipamento de investigação sobrenatural.

Não encontraremos um produto pronto para comprar.

Precisaremos:

1. Pesquisar o funcionamento desejado.
2. Desenvolver o esquema eletrônico.
3. Escolher os componentes.
4. Calcular as características do circuito.
5. Comprar os materiais.
6. Montar o protótipo.
7. Desenvolver o firmware.
8. Testar os sensores.
9. Corrigir problemas.
10. Projetar a carcaça.
11. Imprimir a estrutura em 3D.
12. Montar a versão final.

Teremos osciloscópios, multímetros, fontes de bancada, estações de solda, analisadores e equipamentos de teste.

**O jogador realmente participará do desenvolvimento.**

### Impressão 3D e fabricação de peças

*Tópico 43.*

Teremos diferentes tecnologias de fabricação:

- Impressão 3D FDM.
- Impressão em resina.
- CNC.
- Corte a laser.
- Injeção de plástico.
- Moldagem.
- Usinagem.

Poderemos desenvolver carcaças personalizadas para nossos equipamentos.

O editor de modelagem deverá facilitar extrusões, furos, encaixes, suportes, aberturas para displays e espaços para placas PCB.

Uma carcaça poderá possuir pontos de fixação, ventilação, passagens de cabos e compartimentos internos.

Também poderemos projetar peças para reposição e fabricar componentes sob medida.

### Automação industrial

*Tópico 43.*

As fábricas poderão possuir linhas automatizadas.

Poderemos programar:

- CLPs.
- Sensores industriais.
- Controladores.
- Esteiras.
- Robôs.
- Sistemas de inspeção.
- Painéis de controle.
- Sistemas supervisórios.

Poderemos configurar uma linha para que matérias-primas sejam processadas automaticamente.

Se um sensor apresentar defeito ou uma máquina parar, a produção poderá ser interrompida.

Teremos que investigar e resolver os problemas.

### Gestão de fábricas

*Tópico 43.*

Cada fábrica terá:

- Terreno e edifício.
- Máquinas.
- Linhas de produção.
- Funcionários.
- Estoque.
- Matérias-primas.
- Produtos em fabricação.
- Consumo de energia.
- Custos operacionais.
- Manutenção.
- Capacidade produtiva.

Poderemos configurar ordens de fabricação e definir prioridades.

NPCs especializados poderão executar a produção delegada enquanto estivermos em outras cidades.

### Projetos, protótipos e versões

*Tópico 43.*

A diretriz é que os produtos tenham histórico de desenvolvimento.

Por exemplo:

**Projeto EMF-01**

Equipamento de investigação fictício

1. Protótipo inicial — componentes básicos.
2. Versão 0.2 — novo sensor e circuito revisado.
3. Versão 0.5 — carcaça impressa e visor.
4. Versão 1.0 — produto funcional.
5. Versão 2.0 — melhorias de precisão e autonomia.

Exemplo conceitual de evolução de produto.

Poderemos manter desenhos técnicos, esquemas, código-fonte, manuais, listas de materiais e relatórios de testes.

Um produto poderá ser atualizado sem perder seu histórico.

### Qualidade industrial

*Tópico 43.*

Não quero que qualquer produto montado seja automaticamente considerado perfeito.

Teremos inspeção de matérias-primas, tolerâncias, defeitos de fabricação, testes funcionais e controle de qualidade.

Um componente de baixa qualidade poderá prejudicar o produto inteiro.

Também poderemos estabelecer padrões de produção, rastreabilidade por lote e certificações fictícias.

### Funcionários e especializações

*Tópico 43.*

| Profissão | Especialidade |
|--------|--------|
| Engenheiro de produção | Processos industriais |
| Engenheiro eletrônico | Circuitos e equipamentos |
| Engenheiro mecânico | Máquinas e estruturas |
| Metalúrgico | Processamento de metais |
| Técnico eletrônico | Montagem e reparos |
| Programador embarcado | Firmware |
| Operador CNC | Usinagem |
| Técnico de automação | Controle industrial |
| Inspetor de qualidade | Inspeção |
| Gerente industrial | Administração |

Poderemos contratar, capacitar e desenvolver equipes.

### Meio ambiente e sustentabilidade

*Tópico 43.*

A indústria terá consequências no mundo.

Precisaremos administrar:

- Consumo de água.
- Consumo de energia.
- Emissões.
- Resíduos.
- Reciclagem.
- Reaproveitamento de materiais.
- Recuperação de áreas mineradas.

Poderemos investir em tecnologias mais eficientes e desenvolver processos de reciclagem.

### Fabricantes e marcas presentes no universo

*Tópico 43.*

Preservaremos sua decisão de incluir grandes empresas tecnológicas e industriais.

Essas marcas terão presença no mercado do jogo, com produtos, fornecedores, concorrentes e evolução tecnológica.

### Progressão tecnológica industrial

*Tópico 43.*

Uma decisão que precisamos preservar é a época tecnológica inicial.

Não começaremos com fábricas futuristas.

Nossa referência inicial será um mercado em que uma GTX 1050 Ti represente tecnologia de ponta ou de alto desempenho.

Isso significa que inicialmente teremos limitações reais de equipamentos, capacidade produtiva, orçamento e conhecimento.

A evolução será gradual:

- **Fase inicial:** oficinas, eletrônica básica, impressão 3D e pequenas produções.
- **Fase intermediária:** CNC, automação, linhas de montagem e fabricação de componentes.
- **Fase avançada:** indústrias especializadas, robótica e desenvolvimento de máquinas complexas.
- **Fase de ponta:** pesquisa de semicondutores, novas tecnologias computacionais e sistemas avançados de inteligência artificial.

A Shiyori IA dentro do jogo continuará sendo um objetivo muito distante, que exigirá uma longa evolução tecnológica.

### Arquitetura da Valder Industrial Engine

*Tópico 43.*

**Valder Industrial Engine**

Motor de mineração, manufatura e produção industrial

Mineração

Metalurgia

Materiais

Eletrônica

Impressão 3D

Robótica

Automação

Controle de qualidade

**Ecossistema industrial persistente**

Recursos, matérias-primas, máquinas, fábricas, funcionários e produtos.

**Uma coisa que quero destacar**

A indústria precisa conversar com absolutamente todos os outros departamentos.

Imagine esta cadeia:

- Nossa fazenda precisa de um trator.
- Nossa indústria fabrica os componentes.
- Nossa metalúrgica fornece as estruturas.
- Nosso laboratório desenvolve os sensores.
- Nossa equipe programa o sistema embarcado.
- Nossa construtora prepara a fábrica.
- Nossa transportadora entrega o produto.
- Nossa equipe comercial vende o trator.

Tudo isso dentro do mesmo universo, com empresas, funcionários, contratos e movimentações econômicas reais da simulação.

**Mecânica 43 — proposta consolidada.**

A próxima será **44 — Comércio, varejo, supermercados, restaurantes, shopping centers, lojas especializadas e empreendedorismo**.

A diretriz é que possamos abrir praticamente qualquer tipo de negócio em Valdéria, desde uma pequena loja de eletrônicos até uma rede de supermercados. E que os NPCs sejam clientes de verdade, com preferências, dinheiro, necessidades e hábitos de consumo.

### Precificação e concorrência

*Tópico 44.*

Não quero preços fixos.

Poderemos definir preços individualmente e trabalhar com estratégias comerciais.

Teremos:

- Margem de lucro.
- Descontos.
- Promoções.
- Liquidações.
- Programas de fidelidade.
- Preços por quantidade.
- Campanhas sazonais.
- Estratégias de posicionamento.

Os concorrentes também poderão alterar preços e reagir às nossas decisões.

Uma loja muito cara poderá perder clientes, enquanto uma loja muito barata poderá ter dificuldades financeiras.

### Shopping centers

*Tópico 44.*

Poderemos comprar terrenos e construir shopping centers.

Eles terão:

- Lojas alugadas.
- Praças de alimentação.
- Cinemas.
- Estacionamentos.
- Elevadores.
- Escadas rolantes.
- Segurança.
- Administração.
- Manutenção.
- Eventos.

Poderemos administrar o shopping e receber aluguel dos lojistas.

A localização, as lojas presentes, a infraestrutura e a reputação influenciarão o movimento de consumidores.

Também poderemos construir shoppings com vários andares.

### Distribuidoras e atacadistas

*Tópico 44.*

Aqui entra a conexão com a indústria e a agricultura.

Poderemos abrir empresas especializadas em comprar grandes quantidades e abastecer outros estabelecimentos.

Uma distribuidora poderá:

1. Comprar produtos de fabricantes.
2. Receber mercadorias.
3. Armazenar em depósitos.
4. Organizar pedidos.
5. Separar produtos.
6. Carregar caminhões.
7. Distribuir para lojas de diferentes cidades.

Os preços de atacado e varejo serão diferentes.

### Funcionários e gestão de equipes

*Tópico 44.*

Cada estabelecimento poderá possuir funcionários.

| Profissão | Responsabilidade |
|--------|--------|
| Gerente | Administração |
| Caixa | Atendimento e pagamentos |
| Estoquista | Organização do estoque |
| Vendedor | Atendimento comercial |
| Cozinheiro | Preparação de alimentos |
| Entregador | Logística |
| Comprador | Negociação com fornecedores |
| Supervisor | Controle operacional |

Os funcionários terão experiência, salários, turnos, produtividade e necessidades próprias.

Poderemos promover funcionários, treiná-los e nomear gerentes para administrar filiais.

### Sistema de atendimento e pós-venda

*Tópico 44.*

As empresas precisarão cuidar dos consumidores mesmo depois da venda.

Teremos:

- Trocas.
- Devoluções.
- Garantias.
- Assistência técnica.
- Reclamações.
- Reembolsos.
- Atendimento especializado.

Uma loja de informática, por exemplo, poderá vender um computador e receber posteriormente um cliente com problemas no equipamento.

Isso conecta diretamente o comércio à nossa indústria eletrônica e às oficinas.

### Marcas e produtos de referência

*Tópico 44.*

Quero preservar a presença de empresas conhecidas no universo.

Uma loja de tecnologia poderá comercializar produtos de marcas como NVIDIA, Intel, Logitech, AMD e outras.

O catálogo respeitará a evolução tecnológica do mundo, começando no patamar de hardware que definimos anteriormente.

Poderemos encontrar produtos de diferentes gerações, montar computadores, comparar componentes e desenvolver nossa própria marca para competir nesse mercado.

Para a publicação comercial, a utilização de marcas e produtos reais dependerá dos direitos e das licenças necessários; quando não houver autorização, poderemos utilizar equivalentes fictícios.

### Integração com todo o universo

*Tópico 44.*

**Valder Commerce Engine**

Motor comercial e de empreendedorismo

Varejo

Alimentação

Supermercados

Shopping centers

E-commerce

Fornecedores

Funcionários

Consumidores

**Mercado persistente de Valdéria**

Estabelecimentos, produtos, clientes, fornecedores, preços, vendas e reputação.

**Uma situação que quero que seja possível**

Imagine que abrimos uma loja de informática.

Inicialmente compramos computadores e periféricos de distribuidores.

Com o crescimento, começamos a montar computadores personalizados.

Depois desenvolvemos nossa própria marca de periféricos.

Mais tarde, construímos uma fábrica de equipamentos eletrônicos.

Finalmente, nossa loja passa a vender os produtos fabricados pela nossa própria indústria.

Tudo isso acontece no mesmo universo, com os mesmos personagens, empresas, estoques, contratos e movimentações financeiras.

**Não teremos uma mecânica isolada para cada negócio. Teremos um ecossistema econômico integrado.**

A próxima será **45 — Educação, escolas, universidades, bibliotecas, cursos, conhecimento e desenvolvimento intelectual**.

A diretriz é que aprender seja uma das atividades mais importantes do jogo. Poderemos estudar praticamente qualquer área, encontrar professores, acompanhar aulas, consultar livros, desenvolver projetos, participar de pesquisas e transformar conhecimento em habilidades reais.

E quero preservar nossa ideia das referências brasileiras: personalidades reconhecidas de diferentes áreas terão suas versões dentro de Valdéria, com materiais, publicações, blogs, projetos e conteúdos que os jogadores poderão explorar.

## Varejo, entrega e serviço

### Sistema logístico e entregas físicas

*Tópico 06.*

Aqui quero aproveitar bastante a lógica das operações logísticas.

A encomenda realmente existirá dentro do mundo. Ela terá identificação, origem, destino, transportadora, dimensões, peso e histórico de movimentações.

**Rastreamento da encomenda**

MV-000028471

O horário de chegada será variável e dependerá da rota do entregador, trânsito, clima e quantidade de entregas programadas.

O jogador poderá acompanhar o rastreamento, mas não saberá antecipadamente o minuto exato em que o entregador chegará.

### Entregador na porta da casa

*Tópico 06.*

**Simulação de tentativa de entrega**

Tentativa de entrega

**/3**

[Reiniciar demonstração]

Simulação conceitual da interação logística.

**Regras da entrega**

- O entregador estacionará próximo ao endereço.
- Retirará o pacote do veículo e caminhará até a porta.
- Tocará a campainha e aguardará atendimento.
- Qualquer um dos quatro amigos poderá receber a encomenda, salvo entregas que exijam identificação específica.
- Se ninguém atender, registrará ausência do destinatário e retornará com o pacote.
- Após três tentativas sem sucesso, o produto será devolvido e o valor estornado.

Proposta: que a campainha seja ouvida conforme a distância, as paredes e o isolamento acústico da casa. Se o jogador estiver dormindo ou utilizando fones de ouvido, poderá não perceber a chegada.

### Lojas de artigos espirituais

*Tópico 17.*

Essas lojas terão estoques variados, incluindo sementes, mudas, ervas frescas, ervas secas, velas, contas, fios, cristais, oráculos, incensos e outros materiais.

Alguns comerciantes poderão importar produtos de cidades distantes. Também poderão vender materiais adulterados, antigos ou de qualidade inferior.

Poderemos abrir nossa própria loja e abastecê-la com plantas cultivadas em nossa fazenda.

### Comércio, varejo, supermercados, restaurantes e empreendedorismo

*Tópico 44.*

A ideia é simples: poderemos abrir praticamente qualquer tipo de negócio, começar pequenos, crescer, contratar funcionários e construir redes comerciais.

E os NPCs serão consumidores de verdade, não personagens que compram aleatoriamente para movimentar dinheiro.

### Uma cidade com comércio diversificado

*Tópico 44.*

Valdéria terá estabelecimentos de diferentes tamanhos e segmentos.

| Categoria | Exemplos |
|--------|--------|
| Alimentação | Mercados, padarias, açougues |
| Tecnologia | Informática, eletrônicos, assistência |
| Vestuário | Roupas, calçados e acessórios |
| Construção | Materiais, ferramentas e ferragens |
| Automotivo | Peças, concessionárias e oficinas |
| Casa | Móveis, eletrodomésticos e decoração |
| Saúde | Farmácias e produtos de saúde |
| Entretenimento | Games, brinquedos e livrarias |
| Serviços | Salões, lavanderias e assistência |
| Gastronomia | Restaurantes, cafeterias e lanchonetes |

Poderemos comprar estabelecimentos existentes ou começar um negócio do zero.

### Construção e personalização das lojas

*Tópico 44.*

Não quero lojas genéricas.

Poderemos comprar ou alugar imóveis, reformar, construir e personalizar completamente nossos estabelecimentos.

Teremos controle sobre:

- Fachadas.
- Vitrines.
- Prateleiras.
- Balcões.
- Caixas.
- Depósitos.
- Iluminação.
- Decoração.
- Espaço de circulação.
- Áreas de atendimento.
- Áreas restritas aos funcionários.

Os móveis e produtos ocuparão espaço físico. Não será possível colocar cinquenta prateleiras em uma loja pequena.

### Supermercados e grandes redes

*Tópico 44.*

Poderemos administrar supermercados completos.

Setores:

- Hortifrúti.
- Açougue.
- Padaria.
- Mercearia.
- Bebidas.
- Congelados.
- Higiene.
- Limpeza.
- Utilidades domésticas.
- Eletrônicos.

Teremos câmaras frias, depósitos, carrinhos, caixas, funcionários e fornecedores.

Poderemos começar com um pequeno mercado de bairro e transformá-lo em uma rede com filiais em várias cidades.

A qualidade dos produtos, os preços e a disponibilidade influenciarão a preferência dos consumidores.

### Restaurantes e gastronomia

*Tópico 44.*

Aqui quero uma mecânica muito interessante.

Poderemos abrir:

- Restaurantes.
- Pizzarias.
- Hamburguerias.
- Lanchonetes.
- Padarias.
- Cafeterias.
- Sorveterias.
- Docerias.
- Food trucks.
- Restaurantes especializados.

Mas não será apenas comprar mesas e contratar um cozinheiro.

**Cozinha interativa**

Poderemos desenvolver receitas, selecionar ingredientes, preparar alimentos, utilizar equipamentos e organizar a produção.

Cada receita terá ingredientes, quantidades, etapas, tempo de preparo e qualidade resultante.

O jogador poderá cozinhar pessoalmente ou contratar cozinheiros.

Também teremos desperdício, conservação dos ingredientes, higiene e controle de qualidade.

### Clientes NPCs com comportamento próprio

*Tópico 44.*

Essa é uma das partes mais importantes.

Os consumidores terão:

- Preferências pessoais.
- Orçamento disponível.
- Hábitos de consumo.
- Marcas preferidas.
- Sensibilidade a preços.
- Necessidades específicas.
- Rotinas de compras.
- Histórico de experiências.

Imagine um NPC que costuma comprar no nosso mercado toda sexta-feira.

Se aumentarmos muito os preços, ele poderá começar a comprar no concorrente.

Se mantivermos qualidade e bom atendimento, poderá se tornar cliente fiel.

Os NPCs também poderão recomendar estabelecimentos, reclamar e deixar avaliações.

### Comércio eletrônico

*Tópico 44.*

Não quero que o comércio fique limitado às lojas físicas.

Poderemos criar lojas virtuais, desenvolver sites, cadastrar produtos e receber pedidos pela internet.

Teremos:

- Catálogo digital.
- Carrinho de compras.
- Pagamentos.
- Estoque sincronizado.
- Separação de pedidos.
- Embalagem.
- Expedição.
- Entrega.
- Atendimento ao consumidor.

Poderemos desenvolver nossa própria plataforma de comércio eletrônico e competir com outras empresas do universo.

### Franquias e redes comerciais

*Tópico 44.*

Poderemos desenvolver uma marca própria e transformá-la em franquia.

Por exemplo:

Começamos com uma hamburgueria, desenvolvemos uma identidade visual, padronizamos as receitas e criamos um modelo operacional.

Depois poderemos abrir filiais ou permitir que NPCs adquiram franquias.

Teremos taxas, contratos, royalties, padrões de qualidade e fiscalização.

### Franquias, falências e aquisição de negócios

*Tópico 44.*

Não quero que os negócios sejam permanentes.

Uma loja poderá prosperar, mudar de proprietário, ser adquirida por outra empresa ou falir.

Poderemos:

- Comprar empresas existentes.
- Adquirir participação societária.
- Comprar concorrentes.
- Fundir negócios.
- Abrir filiais.
- Vender estabelecimentos.
- Recuperar empresas em dificuldades.

Tudo integrado ao sistema bancário, jurídico e empresarial.

### Sistema de entregas

*Tópico 44.*

As entregas terão localização física.

Poderemos contratar entregadores, comprar motocicletas, vans e caminhões.

Os pedidos serão separados, embalados e transportados.

O cliente receberá o produto quando a entrega for concluída.

Atrasos, danos e erros poderão afetar a reputação da empresa.

## Campo, insumos e colheita

### Agricultura, pecuária, produção industrial e cadeias de fornecimento

*Tópico 17.*

A diretriz é que a economia de Valdéria tenha uma origem física. Os produtos vendidos nas lojas precisarão ser produzidos, processados, armazenados e transportados.

Isso também abrirá inúmeras possibilidades de negócios para os quatro jogadores.

### Agricultura de grande escala

*Tópico 17.*

Poderemos comprar sítios e fazendas, tanto para uso pessoal quanto para exploração comercial.

Esquema conceitual de uma propriedade agrícola. As fazendas reais do jogo poderão ocupar centenas de hectares.

As propriedades serão totalmente editáveis. Poderemos construir galpões, casas, celeiros, silos, sistemas de irrigação, currais, estufas e estradas internas.

### Sistema completo de cultivo

*Tópicos 17, 42.*

Cada espécie vegetal possuirá características próprias.

| Cultivo | Possíveis aplicações |
|--------|--------|
| Milho | Alimentação, ração e indústria |
| Soja | Óleos e processamento industrial |
| Trigo | Farinha e panificação |
| Arroz | Alimentação |
| Café | Produção e comercialização |
| Cana-de-açúcar | Açúcar e combustíveis |
| Algodão | Indústria têxtil |
| Hortaliças | Comércio e consumo |
| Árvores frutíferas | Frutas e processamento |
| Ervas medicinais | Pesquisa e produtos |
| Ervas espirituais | Práticas ficcionais |
| Madeira | Construção e fabricação |

Teremos dezenas de espécies e variedades, incluindo plantas encontradas exclusivamente em determinadas regiões.

A diretriz é que cada espécie vegetal tenha características próprias.

O cultivo não será simplesmente colocar uma semente no chão e esperar.

O processo envolverá:

1. Preparação do terreno.
2. Análise do solo.
3. Escolha das sementes.
4. Preparação das mudas.
5. Plantio.
6. Irrigação.
7. Adubação.
8. Controle de pragas.
9. Acompanhamento do crescimento.
10. Colheita.
11. Armazenamento.
12. Processamento e comercialização.

Cada atividade terá interações próprias.

### Solo e crescimento vegetal

*Tópico 17.*

**Valder Agriculture — Monitoramento**

Simulação simplificada de cultivo

Umidade do solo

**%**

> **Intervalo:** 0 a 100

Disponibilidade de nutrientes

**%**

> **Intervalo:** 0 a 100

Temperatura

**°C**

> **Intervalo:** 0 a 45

Exposição solar diária

**horas**

> **Intervalo:** 0 a 12

Condição estimada do cultivo

**%**

Modelo ilustrativo. Cada espécie terá necessidades diferentes, e as condições reais precisarão ser avaliadas através de observação ou instrumentos.

Também serão simulados pH do solo, fertilidade, drenagem, pragas, doenças, estações do ano, crescimento das raízes e competição entre plantas.

### Pecuária e criação de animais

*Tópicos 17, 42.*

Os animais serão seres individuais, com idade, peso, saúde, alimentação, comportamento, reprodução e necessidades próprias.

Teremos criação de bovinos, suínos, aves, ovinos, caprinos, equinos e peixes, além de animais domésticos.

Poderemos produzir leite, ovos, lã e outros produtos, contratar veterinários e desenvolver equipamentos automatizados para alimentação e monitoramento.

Poderemos criar:

- Bovinos.
- Suínos.
- Galinhas.
- Patos.
- Cabras.
- Ovelhas.
- Cavalos.
- Peixes.
- Abelhas.

Cada espécie terá necessidades diferentes.

Teremos alimentação, água, instalações, reprodução, vacinação simulada, acompanhamento veterinário, higiene e bem-estar animal.

Os animais possuirão características individuais e poderão adoecer, envelhecer e reproduzir-se.

### Cultivo auxiliado pelos guias espirituais

*Tópico 17.*

Os guias poderão auxiliar no desenvolvimento das plantas dentro das regras ficcionais do jogo.

Poderão orientar sobre condições de cultivo, ajudar na recuperação de exemplares, solicitar o plantio de determinadas espécies ou ensinar formas especiais de preparação.

Um guia poderá pedir que o jogador cultive uma planta específica durante meses, sem explicar imediatamente sua finalidade.

### Laboratório de botânica da AXIOMA

*Tópico 17.*

Imagine integrar a formação biomédica da Shiyori com nossos conhecimentos tecnológicos.

Poderemos desenvolver estufas automatizadas, microscópios, equipamentos de análise, sensores ambientais e câmaras de cultivo controladas.

Também poderemos comparar exemplares cultivados convencionalmente com exemplares que receberam influências espirituais dentro da ficção, registrando diferenças e desenvolvendo hipóteses científicas.

### Agricultura avançada, pecuária, agronegócio e indústria alimentícia

*Tópico 42.*

Proposta: transformar a agricultura em um sistema completo de simulação, desde plantar uma pequena muda até administrar uma propriedade rural com centenas de hectares.

Não quero fazendas pequenas e genéricas. Quero propriedades enormes, com diferentes terrenos, culturas, instalações, animais, máquinas e funcionários.

### Mundo rural e propriedades

*Tópico 42.*

Teremos diferentes tipos de propriedades:

- Pequenas chácaras.
- Sítios.
- Fazendas familiares.
- Fazendas comerciais.
- Grandes complexos agroindustriais.
- Propriedades especializadas em pecuária.
- Fazendas de produção orgânica.
- Viveiros e propriedades de cultivo especializado.

Cada propriedade terá uma extensão real dentro do mapa.

Poderemos comprar terras, arrendar propriedades, herdar terrenos por acontecimentos narrativos ou adquirir fazendas em outras cidades.

### Dezenas de espécies vegetais

*Tópico 42.*

Não quero apenas milho, soja e trigo.

Teremos uma biblioteca botânica extensa, com dezenas e futuramente centenas de espécies.

**Grãos**

Milho, soja, trigo, arroz, feijão, sorgo e outros.

**Hortaliças**

Tomate, alface, cenoura, cebola, pimentão e outros.

**Fruticultura**

Manga, laranja, banana, limão, goiaba, abacate e outros.

**Culturas comerciais**

Café, cana-de-açúcar, algodão, cacau e outras.

Cada planta terá:

- Tempo de germinação.
- Tempo de desenvolvimento.
- Necessidade de água.
- Necessidade de iluminação.
- Preferência de solo.
- Temperatura adequada.
- Resistência a pragas.
- Época de plantio.
- Produtividade.
- Qualidade da colheita.

### Plantas medicinais, aromáticas e ervas espirituais

*Tópico 42.*

(Mecânica especial)

Essa parte terá uma profundidade especial.

Teremos uma enorme variedade de plantas utilizadas na botânica tradicional, na produção de óleos, na culinária e nas práticas espirituais representadas no jogo.

Exemplos:

- Arruda.
- Alecrim.
- Guiné.
- Manjericão.
- Hortelã.
- Lavanda.
- Alfazema.
- Camomila.
- Boldo.
- Erva-cidreira.
- Capim-limão.
- E muitas outras.

Cada espécie terá características botânicas próprias e propriedades ficcionais dentro do sistema espiritual.

**Não serão todas cultivadas da mesma maneira.**

Algumas exigirão sombra, outras sol intenso, determinadas condições de umidade ou solos específicos.

**Integração com a espiritualidade**

Os guias poderão solicitar plantas específicas, sementes ou combinações de espécies para atividades ficcionais.

Poderemos:

- Cultivar ervas raras.
- Descobrir espécies durante explorações.
- Receber sementes em missões.
- Trocar plantas com outros agricultores.
- Criar viveiros especializados.
- Secar e armazenar ervas.
- Preparar materiais para trabalhos espirituais.
- Desenvolver jardins destinados a determinadas atividades.

Algumas plantas serão difíceis de encontrar e poderão existir somente em regiões distantes.

Os guias também poderão auxiliar no desenvolvimento dos cultivos, conforme suas personalidades e capacidades narrativas.

Isso conecta agricultura, espiritualidade, exploração e economia.

### Solo, clima e condições ambientais

*Tópico 42.*

A diretriz é que o solo seja realmente importante.

Teremos diferentes composições:

- Solo argiloso.
- Solo arenoso.
- Solo orgânico.
- Solo rico em nutrientes.
- Solo degradado.
- Solo com baixa fertilidade.

Poderemos realizar análises, corrigir deficiências e desenvolver técnicas de recuperação.

O clima também influenciará a produção.

Teremos períodos de chuva, estiagem, temperaturas elevadas, geadas em determinadas regiões e eventos climáticos extremos.

Uma seca prolongada poderá comprometer a produção de uma fazenda inteira.

### Agricultura manual e mecanizada

*Tópico 42.*

Poderemos escolher como trabalhar.

**Agricultura manual**

Enxadas, pás, regadores, ferramentas e trabalho físico.

**Agricultura mecanizada**

Tratores, plantadeiras, pulverizadores e colheitadeiras.

As máquinas terão capacidade, consumo, desgaste e requisitos de manutenção.

Poderemos adquirir equipamentos usados, restaurá-los, personalizá-los e futuramente fabricar nossos próprios implementos agrícolas.

### Reprodução e genética animal

*Tópico 42.*

Poderemos trabalhar com melhoramento genético dentro da simulação.

Teremos características hereditárias, linhagens, produtividade, resistência e particularidades de cada animal.

Poderemos adquirir animais de outras propriedades, participar de feiras agropecuárias e desenvolver nossas próprias linhagens.

### Colheita e armazenamento

*Tópico 42.*

A colheita será uma atividade física e interativa.

Os produtos poderão ser transportados em caixas, sacos, carrinhos, tratores e caminhões.

Teremos armazenamento em:

- Silos.
- Câmaras refrigeradas.
- Depósitos.
- Galpões.
- Armazéns agrícolas.

Os produtos terão qualidade, validade e condições adequadas de conservação.

Uma armazenagem inadequada poderá gerar perdas financeiras.

### Funcionários e administração rural

*Tópico 42.*

Poderemos contratar NPCs para administrar as propriedades.

| Profissão | Responsabilidade |
|--------|--------|
| Agrônomo | Planejamento agrícola |
| Técnico agrícola | Acompanhamento dos cultivos |
| Veterinário | Saúde animal |
| Operador de máquinas | Operação de equipamentos |
| Trabalhador rural | Atividades agrícolas |
| Gerente rural | Administração |
| Zootecnista | Produção e manejo animal |
| Engenheiro agrícola | Infraestrutura e equipamentos |

Os funcionários terão experiência, especializações, salários e rotinas.

Poderemos delegar atividades, mas também executar tudo pessoalmente.

### Agricultura de precisão

*Tópico 42.*

Quero integrar tecnologia à agricultura.

Poderemos desenvolver:

- Drones agrícolas.
- Sensores de umidade.
- Estações meteorológicas.
- Sistemas de irrigação inteligentes.
- Monitoramento por GPS.
- Máquinas automatizadas.
- Softwares de gestão agrícola.
- Sistemas de análise de produtividade.

E poderemos fabricar nossos próprios sensores e equipamentos eletrônicos, conectando tudo ao laboratório tecnológico.

### Arquitetura da Valder Agriculture Engine

*Tópico 42.*

**Valder Agriculture Engine**

Motor agrícola, pecuário e agroindustrial

Botânica

Cultivo

Pecuária

Maquinário

Processamento

Logística

Agricultura de precisão

Mercado agrícola

**Ecossistema rural persistente**

Terras, plantas, animais, trabalhadores, máquinas, produção e comércio.

**Mecânica 42 — proposta consolidada.**

Uma coisa que considero essencial: as fazendas precisam continuar produzindo e evoluindo mesmo quando os quatro jogadores estiverem em outra cidade. Os funcionários e os sistemas de administração cuidarão das atividades delegadas, enquanto nós poderemos acompanhar tudo remotamente.

A próxima será **43 — Indústria, manufatura, mineração, metalurgia, fabricação de componentes e cadeia produtiva**.

A diretriz é que possamos extrair matérias-primas, fundir metais, fabricar peças, desenvolver máquinas, montar produtos e construir nossas próprias indústrias. Afinal, não quero que dependamos eternamente de comprar tudo pronto.

## Indústria, transformação e logística

### Máquinas agrícolas

*Tópico 17.*

Poderemos operar essas máquinas pessoalmente, contratar funcionários ou desenvolver sistemas autônomos utilizando as tecnologias da AXIOMA.

### Produção industrial

*Tópico 17.*

As fábricas não possuirão receitas limitadas a menus. Teremos máquinas industriais fisicamente instaladas, conectadas e configuráveis.

**Linha de produção — Exemplo**

Exemplo de linha industrial. Os jogadores poderão definir o posicionamento das máquinas, esteiras e estações de trabalho.

Poderemos desenvolver nossas próprias máquinas industriais, controladores, braços robóticos, esteiras transportadoras e sistemas de controle de qualidade.

Cada equipamento terá consumo energético, capacidade produtiva, manutenção, desgaste e requisitos operacionais.

### Gestão da produção

*Tópico 17.*

**Valder Industrial Manager**

Simulador de produção diária

Máquinas em operação

> **Intervalo:** 1 a 20

Horas de produção

**h**

> **Intervalo:** 1 a 24

Eficiência operacional

**%**

> **Intervalo:** 20 a 100

Preço unitário de venda

**¤**

> **Intervalo:** 10 a 60

Produção diária

Unidades

Consumo energético

**kWh**

Receita potencial

**¤**

Custo operacional

**¤**

Resultado estimado caso toda a produção seja vendida

**¤**

Parâmetros econômicos ilustrativos, sem impostos, depreciação ou custos financeiros.

### Cadeia de fornecimento real

*Tópico 17.*

Se uma grande região produtora sofrer uma seca, a produção poderá diminuir, afetando fornecedores, preços, disponibilidade de mercadorias e até o custo da nossa alimentação.

### Estoque e rastreabilidade

*Tópico 17.*

Os produtos possuirão lotes, origem, data de fabricação, validade, quantidade, qualidade e localização física.

Teremos pallets, empilhadeiras, carrinhos hidráulicos, armazéns, câmaras frigoríficas, contêineres e centros de distribuição.

Poderemos desenvolver sistemas próprios de gestão de estoque, leitores de código de barras e rastreamento de mercadorias.

### Fabricantes e indústria agrícola

*Tópico 42.*

Teremos fabricantes reconhecidos no mercado tecnológico e agrícola do universo.

Teremos concessionárias, oficinas autorizadas, peças, catálogos e gerações de equipamentos.

### Indústria de processamento de alimentos

*Tópico 42.*

Aqui poderemos expandir nossos negócios.

Uma fazenda não precisará vender somente matéria-prima.

Poderemos criar indústrias para produzir:

- Farinhas.
- Óleos.
- Produtos lácteos.
- Conservas.
- Sucos.
- Café processado.
- Produtos congelados.
- Alimentos embalados.
- Produtos desidratados.
- Produtos derivados de ervas.

Cada indústria terá equipamentos, funcionários, consumo de energia, matérias-primas e capacidade de produção.

### Transporte e logística agrícola

*Tópico 42.*

Poderemos possuir caminhões, contratar transportadoras e criar nossa própria empresa logística.

Os produtos precisarão chegar aos compradores.

Teremos rotas, combustível, pedágios, manutenção, distância, tempo de viagem e condições das estradas.

Produtos perecíveis exigirão cuidados especiais.

### Indústria, mineração, metalurgia, manufatura e cadeia produtiva

*Tópico 43.*

A ideia central é: **não depender eternamente de comprar produtos prontos. Poderemos desenvolver nossa própria capacidade industrial, desde a extração da matéria-prima até o produto final.**

### Mineração e extração de recursos naturais

*Tópico 43.*

O mapa terá regiões com recursos minerais distribuídos geograficamente.

Poderemos descobrir jazidas, comprar direitos de exploração, adquirir minas e desenvolver operações próprias.

**Minério de ferro**

Produção de aço e ligas metálicas.

**Cobre**

Fiação, motores e eletrônica.

**Bauxita**

Produção de alumínio.

**Lítio**

Baterias e armazenamento energético.

**Sílica**

Vidros e aplicações industriais.

**Níquel**

Ligas e materiais industriais.

Também teremos zinco, estanho, chumbo, manganês, grafite, terras raras e outros recursos.

Cada jazida terá:

- Quantidade disponível.
- Concentração mineral.
- Profundidade.
- Qualidade.
- Custos de extração.
- Localização.
- Impactos ambientais.

Os depósitos serão finitos ou terão taxas limitadas de reposição, conforme sua natureza.

### Operações de mineração

*Tópico 43.*

Não quero que mineração seja apenas comprar uma mina e receber dinheiro.

Teremos que desenvolver a operação.

Poderemos adquirir:

- Escavadeiras.
- Perfuratrizes.
- Caminhões fora de estrada.
- Britadores.
- Correias transportadoras.
- Equipamentos de separação.
- Sistemas de ventilação.
- Equipamentos de segurança.

Também poderemos contratar geólogos, engenheiros de minas, operadores e técnicos.

A mineração terá atividades de pesquisa, extração, beneficiamento, transporte e recuperação ambiental.

### Metalurgia e fundição

*Tópico 43.*

Aqui começa a transformação dos recursos em materiais utilizáveis.

Poderemos construir fundições e instalações metalúrgicas.

Teremos processos de:

- Beneficiamento de minérios.
- Fundição.
- Refino.
- Produção de ligas.
- Moldagem.
- Laminação.
- Forjamento.
- Tratamento térmico.
- Usinagem.
- Acabamento.

Poderemos produzir chapas, barras, perfis, fios, tubos e peças metálicas.

A qualidade do material dependerá das matérias-primas, do processo e do controle industrial.

### Produção de materiais industriais

*Tópico 43.*

Uma indústria poderá fornecer materiais para outras empresas do nosso próprio grupo.

| Material | Aplicações |
|--------|--------|
| Aço | Estruturas e máquinas |
| Alumínio | Carcaças e componentes |
| Cobre | Circuitos e motores |
| Plásticos | Gabinetes e peças |
| Vidro | Visores e telas |
| Borracha | Vedações e componentes |
| Cerâmica | Isoladores e componentes técnicos |
| Silício processado | Indústria de semicondutores |

Poderemos desenvolver fornecedores internos e negociar preços entre nossas empresas.

### Indústria de componentes eletrônicos

*Tópico 43.*

(Área especialmente importante)

Quero uma indústria eletrônica muito profunda.

Poderemos trabalhar com:

- Resistores.
- Capacitores.
- LEDs.
- Transistores.
- Diodos.
- Sensores.
- Microcontroladores.
- Receptores.
- Atuadores.
- Motores.
- Displays.
- Conectores.
- Circuitos integrados.
- Placas PCB.

Inicialmente compraremos os componentes de fabricantes e distribuidores.

Posteriormente poderemos desenvolver nossas próprias linhas de produção de placas, módulos e componentes mais simples.

A fabricação de semicondutores avançados será uma etapa tecnológica muito posterior, exigindo investimentos gigantescos e instalações altamente especializadas.

### Desenvolvimento de máquinas e robôs

*Tópico 43.*

Não ficaremos limitados a fabricar equipamentos estáticos.

Poderemos desenvolver:

- Robôs móveis.
- Braços robóticos.
- Carrinhos automatizados.
- Drones.
- Sistemas de controle remoto.
- Atuadores.
- Sensores de distância.
- Controladores de motores.
- Sistemas embarcados.

Inclusive, teremos uma linha de desenvolvimento na qual construiremos o robô e seu controle remoto do zero.

O controle terá sua própria placa, botões, comunicação e firmware.

O robô terá seus circuitos, sensores, motores e programa embarcado.

O jogador poderá programar ambos e realizar testes de comunicação e movimentação.

### Indústria automotiva e fabricação de veículos

*Tópico 43.*

Poderemos desenvolver uma indústria automotiva.

A cadeia produtiva poderá incluir:

- Estruturas.
- Motores.
- Transmissões.
- Suspensões.
- Sistemas elétricos.
- Painéis.
- Sensores.
- Sistemas embarcados.
- Acabamentos.

Poderemos começar fabricando peças e futuramente desenvolver veículos completos.

A produção exigirá fornecedores, engenharia, testes, homologações e controle de qualidade.

### Indústria de máquinas e ferramentas

*Tópico 43.*

Outra possibilidade será desenvolver nossas próprias máquinas industriais.

Poderemos fabricar:

- Furadeiras.
- Parafusadeiras.
- Serras.
- Prensas.
- Compressores.
- Bombas.
- Motores elétricos.
- Equipamentos de soldagem.
- Máquinas CNC.
- Equipamentos agrícolas.

Isso permitirá abastecer nossas próprias empresas e vender equipamentos para outras indústrias.

### Cadeia produtiva completa

*Tópico 43.*

Esta será a principal característica da mecânica.

**Exemplo: fabricação de um equipamento eletrônico**

1. **Extração**

   Mineração de cobre, alumínio e outros materiais.
2. **Beneficiamento e refino**

   Transformação dos minérios em matérias-primas industriais.
3. **Produção de componentes**

   Fabricação de placas, conectores, sensores e outros componentes.
4. **Engenharia**

   Desenvolvimento de circuitos, firmware e projetos mecânicos.
5. **Fabricação**

   Produção da PCB, carcaça e componentes físicos.
6. **Montagem**

   Instalação dos componentes e integração dos sistemas.
7. **Testes**

   Verificação de funcionamento, qualidade e segurança.
8. **Comercialização**

   Embalagem, estoque, transporte e venda.

Uma empresa poderá participar de apenas uma etapa ou controlar a cadeia inteira.

### Sistema de estoque e mercadorias

*Tópico 44.*

Essa será uma das mecânicas centrais.

Cada estabelecimento precisará controlar seu estoque.

Os produtos terão:

- Identificação.
- Fornecedor.
- Custo de aquisição.
- Preço de venda.
- Quantidade disponível.
- Lote.
- Validade, quando aplicável.
- Condições de armazenamento.
- Histórico de vendas.

Poderemos receber mercadorias, abrir caixas, organizar prateleiras, transportar produtos e realizar inventários.

Se um produto acabar, ele ficará indisponível até a reposição.

Não teremos estoque infinito.

### Sistema de fornecedores e negociações

*Tópico 44.*

Poderemos negociar diretamente com fabricantes e distribuidores.

Cada fornecedor terá condições comerciais próprias.

Podemos negociar:

- Preços.
- Quantidades.
- Prazos.
- Frete.
- Exclusividade.
- Condições de pagamento.
- Contratos de fornecimento.

Também poderemos produzir nossos próprios produtos e abastecer nossas lojas.
