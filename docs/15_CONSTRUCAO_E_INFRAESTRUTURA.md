# Construção civil, eletricidade, água e redes

[Índice](../README.md) · [Grafo](00_GRAFO_E_INVENTARIO.md) · [Sequência](08_ROADMAP_E_VALIDACAO.md)

Separe mapa planejado e mapa executado. A malha técnica é vista de cima; a câmera jogável é inclinada. A planta aprovada não pode ser reconstruída por adivinhação.

Os números, marcas provisórias e telas de exemplo não fecham o balanceamento. As decisões diretas abaixo prevalecem sobre propostas e exemplos nos blocos de detalhe. Não é uma descrição de funcionalidade já implementada.

### Planta e primeira reforma

- Malha editável, paredes são blocos endereçáveis 1×1. O desenho aceito tem parede superior reta, sem os dois recuos dos cantos superiores; não remover os demais recuos por inferência. Um quarto compartilhado pelos quatro, sala, cozinha, banheiro e laboratório tecnológico como cômodo comum. A grade de estudo 120×80 a 10 cm não fixa unidades globais da engine.
- **Quadro elétrico no cômodo próprio ao lado da Estação ValderOS**, no trecho entre Estação e Armazenamento, não na entrada. Poucas tomadas no começo. Iluminação, tomadas e chuveiro são camadas do plano elétrico; hidráulica permanece uma camada separada. Condutos e peças existem no estado mesmo quando escondidos. A geometria exata e os trajetos finais dependem do artefato editável; o desenho acima é relacional, não substitui a planta.
- Alterar planta não derruba, constrói nem troca nada instantaneamente. Jogador executa com ferramentas, materiais e tempo; empresa contratada ou execução mista é opção prevista para obras. Para sede própria: imóvel existente ou terreno, vários andares onde permitido; projeto → orçamento/recursos → execução → inspeção/entrega. Nenhum valor elétrico ou hidráulico é especificação residencial real.
## Mockup de referência

```text
EDITOR TÉCNICO | Paredes [x] Energia [x] Hidráulica [ ]
01 Planejar porta ──► 02 Conferir materiais ──► 03 Executar
 Lote: trecho marcado                Imóvel: parede ainda existe
Estação ValderOS ── sala elétrica dedicada ── armazenamento
Obra: [planejada] [em execução] [pausada] [concluída]
```

## Critérios de aceite propostos

- Planejar uma abertura não permite atravessar antes da execução física.
- O quadro fica em cômodo próprio ao lado da Estação ValderOS; planta técnica não altera a câmera do jogo.
- Verificar fornecimento interrompido, reparo e retorno dos equipamentos dependentes.

## 11 · Física, eletricidade e infraestrutura do mundo

### Física, eletricidade e infraestrutura do mundo

*Tópico 11.*

A proposta é que o mundo possua leis físicas compartilhadas. Uma lâmpada, um computador, um robô e um equipamento de investigação estarão sujeitos às mesmas regras ambientais e energéticas.

### Estrutura física da Valder Engine

*Tópico 11.*

Mantendo o que já aprovamos, cada bloco do mundo representará 10 × 10 centímetros. Entretanto, objetos menores, componentes eletrônicos e mecanismos utilizarão sistemas locais de maior precisão.

O mundo utiliza blocos físicos. Equipamentos possuem geometria interna de maior precisão.

Cada material poderá possuir propriedades como densidade, resistência, condutividade elétrica, condutividade térmica, inflamabilidade, permeabilidade, elasticidade e isolamento acústico.

Madeira, concreto, vidro, plástico, cobre e aço terão comportamentos diferentes.

### Peso, gravidade e resistência estrutural

*Tópico 11.*

Os objetos terão peso real dentro da simulação.

Uma mesa barata poderá não suportar um servidor pesado. Uma prateleira poderá quebrar. Um equipamento mal posicionado poderá cair e sofrer danos.

**Simulação de resistência estrutural**

Tipo de bancada

- Madeira básica
- Madeira reforçada
- Estrutura de aço

Peso dos equipamentos

**kg**

> **Intervalo:** 5 a 350

> **Incremento:** 5

Capacidade nominal ilustrativa

**kg**

Modelo conceitual simplificado. A resistência definitiva dependerá também da geometria, distribuição da carga e desgaste.

Os personagens também terão limites de força. Objetos muito pesados poderão exigir dois jogadores, carrinhos de transporte, guindastes ou equipamentos robóticos.

### Rede elétrica de Valdéria

*Tópico 11.*

A eletricidade não surgirá magicamente nas tomadas. Existirá uma infraestrutura elétrica distribuída pelo país.

Tempestades, acidentes, manutenção, sobrecarga e outros acontecimentos poderão provocar interrupções reais no fornecimento.

A companhia elétrica terá equipes de manutenção, veículos, contratos e tarifas próprias.

### Quadro de distribuição residencial

*Tópico 11.*

Cada imóvel possuirá um quadro elétrico funcional, com circuitos independentes.

**Quadro elétrico — Casa inicial**

Disjuntor geral

220 V · 40 A

Potência instantânea

**kW**

Corrente estimada

**A**

Interaja com os disjuntores. Configuração residencial ilustrativa, não um projeto elétrico real.

Os jogadores poderão desligar circuitos para realizar manutenções, instalar novos disjuntores, ampliar a capacidade elétrica do imóvel e construir instalações próprias.

Também teremos aterramento, dispositivos diferenciais, proteção contra surtos, fusíveis, bitolas de fios e diferentes tensões de alimentação.

### Instalação elétrica manual

*Tópico 11.*

Assim como os cabos de internet, a instalação elétrica poderá ser construída e modificada pelos jogadores.

Será possível passar fios por conduítes, instalar tomadas, interruptores, caixas de passagem e luminárias.

A engine deverá simular curtos-circuitos, sobrecargas, aquecimento dos condutores, fugas de corrente, quedas de tensão e falhas de isolamento.

Instalações incorretas poderão causar choques, incêndios ou danos aos equipamentos dentro do jogo.

### Consumo e conta de energia

*Tópico 11.*

**Simulador de consumo residencial**

Tarifa por kWh

**¤**

> **Intervalo:** 0.4 a 1.5

> **Incremento:** 0.05

Consumo mensal

**kWh**

Valor estimado

**¤**

Consumos médios ilustrativos, utilizando horas e meses do universo. Não inclui taxas adicionais.

O medidor registrará o consumo efetivo dos equipamentos. Não haverá uma conta de luz fixa e arbitrária.

### Geração independente de energia

*Tópico 11.*

Os jogadores poderão desenvolver seus próprios sistemas energéticos.

Vocês poderão inclusive programar controladores em ValderScript para gerenciar automaticamente a distribuição de energia.

### Sistema hidráulico

*Tópico 11.*

A água também será um recurso físico.

Rede de abastecimento, medidor, caixa-d'água e distribuição interna.

Teremos tubulações, registros, bombas, caixas-d'água, filtros, pressão, vazamentos, esgoto e sistemas de reaproveitamento.

Se um cano romper, a água poderá se espalhar pelo ambiente, danificar móveis, atingir equipamentos elétricos e gerar custos adicionais.

### Temperatura e climatização

*Tópico 11.*

Cada ambiente terá temperatura própria, determinada pelo clima externo, materiais de construção, ventilação, iluminação solar e equipamentos funcionando.

**Planejamento térmico do laboratório**

Computadores ligados

> **Intervalo:** 0 a 12

GPUs adicionais sob carga

> **Intervalo:** 0 a 16

Ar-condicionado

- Sem climatização
- 9.000 BTU/h
- 12.000 BTU/h
- 18.000 BTU/h
- 24.000 BTU/h

Calor gerado — estimativa

**kW**

Capacidade nominal de refrigeração

**kW**

Modelo simplificado de carga térmica, sem cálculo completo das trocas com o ambiente externo.

Uma sala cheia de servidores poderá esquentar consideravelmente. Os equipamentos poderão reduzir o desempenho, desligar por proteção térmica ou sofrer desgaste.

Portas e janelas abertas também influenciarão a temperatura e a circulação de ar.

### Campos eletromagnéticos

*Tópico 11.*

Equipamentos elétricos produzirão campos eletromagnéticos conforme seu funcionamento, geometria, corrente e características físicas.

Um sensor EMF poderá reagir a motores, transformadores, fontes de alimentação, cabos energizados, eletrodomésticos e outros equipamentos.

**Simulação de leitura EMF**

Distância do instrumento

**m**

> **Intervalo:** 0.2 a 5

> **Incremento:** 0.1

Leitura do instrumento

**µT**

Modelo fictício simplificado para demonstrar a mecânica, não uma equação universal de campos eletromagnéticos.

O instrumento não informará se a origem é sobrenatural. Os jogadores precisarão desligar equipamentos, comparar medições, investigar a infraestrutura e testar hipóteses.

### Incêndios e danos ambientais

*Tópico 11.*

Fogo, fumaça, água e calor poderão afetar o mundo.

Um incêndio poderá se propagar conforme os materiais presentes, oxigenação e condições ambientais. A fumaça poderá reduzir a visibilidade e prejudicar a saúde dos personagens.

Os jogadores poderão instalar detectores, alarmes, extintores, sistemas automáticos de combate a incêndios e desenvolver seus próprios equipamentos de segurança.

Os bombeiros serão uma instituição funcional da cidade.

### Infraestrutura subterrânea

*Tópico 11.*

A diretriz é que a cidade também possua infraestrutura abaixo das ruas.

| Infraestrutura | Função |
|--------|--------|
| Rede de água | Abastecimento dos imóveis |
| Rede de esgoto | Transporte de resíduos |
| Drenagem | Escoamento da chuva |
| Fibra óptica | Comunicação |
| Rede elétrica subterrânea | Distribuição energética |
| Rede de gás | Abastecimento de imóveis |
| Túneis técnicos | Acesso para manutenção |

Esses locais poderão ser exploráveis quando houver acesso físico e condições adequadas.

### Física integrada e otimização

*Tópico 11.*

Apesar da profundidade, não precisamos simular individualmente cada elétron ou molécula.

A Valder Engine utilizará modelos físicos aproximados, redes elétricas e hidráulicas, campos espaciais, simulação por regiões e níveis de precisão diferentes conforme a atividade.

O mundo continuará sendo genuinamente 2D, com pixel art premium. A complexidade estará na simulação interna, não na necessidade de renderizar o universo em 3D.

### Infraestrutura elétrica inicial da casa

*Tópico 11.*

A casa será antiga, com uma instalação elétrica funcional, porém limitada, projetada para uso residencial comum e não para quatro desenvolvedores montando uma empresa de tecnologia.

### Materiais disponíveis nas lojas

*Tópico 11.*

Teremos lojas de materiais elétricos onde será possível comprar individualmente:

| Material | Preço ilustrativo |
|--------|--------|
| Tomada simples | ¤ 12 |
| Tomada dupla | ¤ 19 |
| Caixa de sobrepor | ¤ 8 |
| Interruptor | ¤ 10 |
| Canaleta de 2 metros | ¤ 18 |
| Cabo elétrico 1,5 mm² | ¤ 1,80/m |
| Cabo elétrico 2,5 mm² | ¤ 2,90/m |
| Cabo elétrico 4 mm² | ¤ 4,50/m |
| Disjuntor | ¤ 35 |
| Quadro de distribuição | ¤ 120 |
| Multímetro básico | ¤ 85 |
| Alicate decapador | ¤ 32 |
| Furadeira | ¤ 240 |
| Filtro de linha | ¤ 45 |
| Extensão elétrica | ¤ 35 |

Os materiais serão objetos físicos, com estoque, marcas, qualidade e especificações diferentes.

### Ampliação manual da instalação

*Tópico 11.*

**Projeto de ampliação — Quarto de Myster**

Comprimento do percurso

**m**

> **Intervalo:** 2 a 20

Novas tomadas

> **Intervalo:** 1 a 6

Tomadas e caixas

**¤**

Canaletas

**¤**

Reserva estimada de cabos

**¤**

Proteção adicional

**¤ 35**

Orçamento preliminar de materiais

**¤**

Mockup de planejamento dentro do jogo. Não representa instruções de instalação elétrica real nem inclui todas as despesas.

No jogo, a instalação não acontecerá automaticamente. Será necessário adquirir os materiais, utilizar as ferramentas, posicionar as caixas, passar os cabos, realizar as conexões e testar o circuito.

Também será possível contratar um eletricista NPC caso vocês prefiram.

### Soluções improvisadas

*Tópico 11.*

No começo, provavelmente utilizaremos extensões, adaptadores e filtros de linha para conseguir ligar todos os equipamentos.

Mas esses acessórios também terão limites físicos. Adicionar mais tomadas não aumentará automaticamente a capacidade elétrica do circuito.

Poderemos enfrentar aquecimento de cabos, quedas de energia, desarme de disjuntores e interrupções de trabalhos que ainda não foram salvos.

### Restrições da casa alugada

*Tópico 11.*

Como o imóvel será alugado, também existirá um proprietário NPC.

Pequenas instalações removíveis poderão ser permitidas pelo contrato. Reformas estruturais, alterações permanentes e ampliações significativas poderão exigir autorização.

O proprietário poderá aceitar, recusar ou negociar melhorias no imóvel, inclusive oferecendo desconto no aluguel em troca de determinados serviços.

### Evolução da infraestrutura da AXIOMA

*Tópico 11.*

1. **Casa original**

   Poucas tomadas e instalação limitada.
2. **Primeiras adaptações**

   Extensões, canaletas e novas tomadas.
3. **Laboratório doméstico**

   Circuitos dedicados, bancadas e instrumentos científicos.
4. **Sede empresarial**

   Infraestrutura elétrica e hidráulica profissional.
5. **Complexo científico AXIOMA**

   Subestações próprias, geração independente, redundância energética, data centers e laboratórios especializados.

O que mais gosto dessa mecânica é que já teremos coisas importantes para fazer nas primeiras horas de gameplay. Não precisaremos esperar a história sobrenatural começar.

Só organizar a mudança, montar os computadores, contratar internet e preparar a instalação elétrica já será uma experiência cooperativa completa.

### Detalhamento complementar

*Tópico 11.*

Vamos ter um **Modo de Construção e Reforma** integrado diretamente à Valder Engine. Não será apenas um sistema de posicionamento de móveis como em The Sims. Poderemos modificar a própria estrutura física dos imóveis.

Essa é uma diferença fundamental: **o modo de edição será uma ferramenta de planejamento, e não um modo criativo que modifica o mundo instantaneamente.** Toda execução será realizada utilizando o personagem.

### Modo de edição da casa

*Tópico 11.*

O jogador poderá alternar entre o modo normal de gameplay e uma visão técnica superior, utilizando a malha de 10 × 10 cm.

O editor permitirá selecionar paredes, construir, demolir, instalar portas, janelas e modificar a infraestrutura.

**Mockup interativo do editor**

Experimente selecionar uma ferramenta e clicar nos blocos da planta abaixo.

**VALDER BUILD STUDIO**

Casa alugada · Edição estrutural

(Projeto)

- Estrutura
- Elétrica
- Hidráulica

**Editor de construção**

Código-fonte do aplicativo (HTML e JavaScript)

```html
<canvas id="houseCanvas" style="width:100%;height:auto;display:block;border-radius:7px;touch-action:manipulation;background:#f4f2eb" width="768" height="544"></canvas>
<script>
const canvas=document.getElementById('houseCanvas'), ctx=canvas.getContext('2d'), W=48,H=32,S=15,ox=24,oy=24;
function base(){
let a=[];
for(let y=0;y<H;y++)for(let x=0;x<W;x++)a.push(y<29||x<11||x>=20&&x<28&&y<30?(y===0||x===0||x===47||y===10||x===15&&y<11||x===29&&y<11||x===35&&y<11||x===10&&y>10||x===34&&y>10?'wall':'floor'):'outside');
return a;
}
function room(x,y){
if(y<10){if(x<15)return '#e0cbf2';if(x<29)return '#f9e9b5';if(x<35)return '#cbd0d8';return '#d8bdb2';}
if(x<11)return y<22?'#c5e0e4':'#d1e9cb';
if(x>34)return '#bfd4eb';return '#f9e9b5';
}
function draw(){
let b=globalThis.__bindings;
let cells=b?.cells||base(),grid=b?.grid??true,layer=b?.layer||'structure';
ctx.fillStyle='#f4f2eb';ctx.fillRect(0,0,768,544);
for(let y=0;y<H;y++)for(let x=0;x<W;x++){
let c=cells[y*W+x],px=ox+x*S,py=oy+y*S;
ctx.fillStyle=c==='wall'?'#36333e':c==='door'?'#bc935c':c==='window'?'#6fb5d7':c==='outside'?'#f4f2eb':room(x,y);
ctx.fillRect(px,py,S,S);
if(grid){ctx.strokeStyle='rgba(74,86,103,.19)';ctx.lineWidth=.5;ctx.strokeRect(px,py,S,S);}
}
ctx.fillStyle='#3d3945';ctx.textAlign='center';ctx.font='bold 13px sans-serif';
[['Dormitório',7.5,4],['Estação ValderOS',22,4],['QD',32,4],['Armazenamento',41.5,4],['Banheiro',5.5,14],['Copa',5.5,24],['Sala de Reuniões',22.5,15],['Laboratório',41,15],['Eletrônico',41,16.2],['Entrada',24,32.4]].forEach(([t,x,y])=>ctx.fillText(t,ox+x*S,oy+y*S));
if(layer!=='structure'){
let u=b?.utilities||[];
ctx.strokeStyle=layer==='electric'?'#178456':'#217bc4';ctx.lineWidth=3;
ctx.beginPath();
if(layer==='electric'){ctx.moveTo(ox+32*S,oy+2*S);ctx.lineTo(ox+32*S,oy+12*S);ctx.lineTo(ox+2*S,oy+12*S);ctx.lineTo(ox+2*S,oy+5*S);ctx.moveTo(ox+2*S,oy+12*S);ctx.lineTo(ox+2*S,oy+26*S);ctx.moveTo(ox+32*S,oy+12*S);ctx.lineTo(ox+32*S,oy+25*S);ctx.moveTo(ox+32*S,oy+12*S);ctx.lineTo(ox+45*S,oy+12*S);ctx.lineTo(ox+45*S,oy+23*S);}
else{ctx.moveTo(ox+3*S,oy+16*S);ctx.lineTo(ox+3*S,oy+25*S);ctx.lineTo(ox+3*S,oy+32*S);}
ctx.stroke();
for(let p of u){if(layer==='electric'&&p.t==='water'||layer==='water'&&p.t!=='water')continue;ctx.fillStyle='#fff';ctx.strokeStyle=layer==='electric'?'#178456':'#217bc4';ctx.fillRect(ox+p.x*S-5,oy+p.y*S-5,10,10);ctx.strokeRect(ox+p.x*S-5,oy+p.y*S-5,10,10);}
}
}
canvas.addEventListener('click',e=>{let r=canvas.getBoundingClientRect();let x=Math.floor(((e.clientX-r.left)*canvas.width/r.width-ox)/S),y=Math.floor(((e.clientY-r.top)*canvas.height/r.height-oy)/S);if(x>=0&&x<W&&y>=0&&y<H&&(globalThis.__bindings?.layer||'structure')==='structure')globalThis.__bindings?.apply?.(x,y);});
globalThis.__effect?.(draw);draw();
</script>

Desfazer

Largura da ferramenta de edição

- 1 célula
- 2 células
- 4 células

[Restaurar]

Células modificadas

[Confirmar projeto]

Este é um protótipo interativo com malha reduzida para facilitar a edição no celular. O editor definitivo utilizará a malha integral de 120 × 80 blocos da casa.
```

### Planejamento não é execução

*Tópico 11.*

Entrar no modo de edição não significa que poderemos construir gratuitamente ou demolir instantaneamente.

1. **Projetar**

   Desenhar as modificações diretamente na malha.
2. **Orçar**

   O editor calcula os materiais, quantidades e custos estimados.
3. **Adquirir**

   Comprar materiais nas lojas físicas ou pela internet.
4. **Executar**

   Realizar fisicamente a reforma utilizando ferramentas ou contratar profissionais.
5. **Finalizar**

   Testar as instalações e concluir os acabamentos.

Os quatro jogadores poderão trabalhar simultaneamente na mesma reforma.

### Demolição com consequências físicas

*Tópico 11.*

Uma parede não será apenas um obstáculo gráfico. Ela poderá conter infraestrutura e exercer funções estruturais.

Conduíte elétrico

Tubulação hidráulica

Área selecionada para demolição

Quebrar uma parede poderá danificar cabos, romper tubulações, comprometer a sustentação do telhado e gerar entulho. O jogador precisará investigar a estrutura antes de realizar uma intervenção.

As camadas técnicas exibirão apenas instalações conhecidas ou identificadas pelos jogadores, e não informações ocultas automaticamente.

### Materiais de construção

*Tópico 11.*

| Material | Características simuladas |
|--------|--------|
| Tijolo cerâmico | Resistência e isolamento |
| Bloco de concreto | Peso e resistência elevada |
| Drywall | Leveza e facilidade de instalação |
| Madeira | Inflamabilidade e sensibilidade à umidade |
| Aço | Resistência estrutural e condutividade |
| Vidro | Transparência e fragilidade |
| Concreto armado | Sustentação estrutural |
| Isolamento acústico | Redução da transmissão sonora |
| Isolamento térmico | Redução da transferência de calor |
| Blindagem metálica | Atenuação eletromagnética |

Isso também permitirá construir laboratórios científicos com propriedades físicas específicas no futuro.

### Camadas do editor

*Tópico 11.*

O mesmo imóvel possuirá diversas visualizações técnicas, todas sincronizadas com o estado físico do mundo.

### Imóveis completamente personalizáveis

*Tópico 11.*

O sistema não ficará restrito à casa inicial. Poderemos comprar terrenos vazios e construir residências, empresas, hospitais, galpões industriais, data centers e complexos científicos subterrâneos.

Na casa alugada, modificações permanentes poderão exigir autorização do proprietário, mas o editor permitirá planejar todas elas.

**A Valder Engine não terá imóveis estáticos. Toda construção será composta por elementos físicos modificáveis, persistentes e integrados aos demais sistemas do jogo.**

### Execução física das reformas

*Tópico 11.*

Por exemplo, para instalar uma nova porta, o jogador precisará:

1. Entrar no modo de edição e definir sua posição na malha.
2. Comprar a porta, o batente e os materiais necessários.
3. Transportar os materiais até o local.
4. Equipar as ferramentas.
5. Demolir fisicamente os blocos necessários.
6. Recolher o entulho.
7. Instalar o batente e a porta.
8. Realizar o acabamento.

Cada etapa terá animações, interações, duração e consumo de energia física do personagem.

### Ferramentas físicas

*Tópico 11.*

| Ferramenta | Utilização |
|--------|--------|
| Marreta | Demolir paredes |
| Martelo | Montagem e fixação |
| Furadeira | Perfuração |
| Parafusadeira | Fixação de componentes |
| Colher de pedreiro | Construção de paredes |
| Trena | Medição |
| Nível | Alinhamento |
| Espátula | Acabamento |
| Rolo de pintura | Pintura |
| Escada | Acesso a locais elevados |
| Carrinho de mão | Transporte de materiais |
| Alicate | Trabalhos elétricos |
| Chave de grifo | Trabalhos hidráulicos |

As ferramentas possuirão durabilidade, qualidade, peso e eficiência. Ferramentas elétricas também dependerão de alimentação ou bateria.

### Visualização durante a execução

*Tópico 11.*

Mockup conceitual da reforma sendo executada pelo personagem durante o gameplay normal.

### Construção cooperativa

*Tópico 11.*

Os quatro jogadores poderão trabalhar simultaneamente, cada um realizando uma atividade diferente.

### Obras persistentes

*Tópico 11.*

Uma reforma poderá levar vários dias dentro do jogo. Não será necessário terminar tudo de uma vez.

Paredes parcialmente demolidas, fios expostos, tubulações incompletas, materiais empilhados, ferramentas espalhadas, poeira e entulho permanecerão no ambiente.

Vocês poderão interromper uma obra para comer, dormir, trabalhar em um contrato e retornar posteriormente.

Também será possível contratar pedreiros, eletricistas, encanadores e outros profissionais NPCs, que comparecerão fisicamente ao imóvel para executar o serviço.

### Integração com as necessidades dos personagens

*Tópico 11.*

A construção também influenciará diretamente os sistemas de sobrevivência que já definimos.

- Cansaço muscular.
- Consumo de calorias e água.
- Suor e redução da higiene.
- Risco de ferimentos.
- Exposição à poeira.
- Ruídos que incomodam outros jogadores e vizinhos.
- Desenvolvimento de habilidades práticas através da experiência.

**Regra geral da AXIOMA:** o jogador planeja pela interface, mas constrói com o personagem. Isso valerá para reformas residenciais, instalações elétricas, hidráulicas, construção civil e até a futura construção do complexo científico da empresa.

## 40 · Construção civil, arquitetura, engenharia estrutural e desenvolvimento urbano

*Tópico 40.*

Bora! Agora vamos desenvolver uma das mecânicas que permitirá transformar completamente Valdéria.

### Construção civil, arquitetura, engenharia estrutural e desenvolvimento urbano

*Tópico 40.*

A diretriz é que construir seja uma profissão e uma atividade completa dentro da AXIOMA.

Não quero simplesmente selecionar um prédio no catálogo e pagar para ele aparecer. Quero que possamos projetar, comprar materiais, contratar profissionais, construir e acompanhar cada etapa da obra.

E quero que possamos fazer praticamente tudo por conta própria, caso tenhamos conhecimento, ferramentas e tempo.

### Sistema de terrenos e propriedades

*Tópico 40.*

Poderemos adquirir diferentes tipos de propriedades:

**Terrenos urbanos**

Construção de casas, lojas, escritórios e edifícios.

**Terrenos rurais**

Fazendas, sítios, indústrias e propriedades extensas.

**Imóveis existentes**

Comprar, reformar, ampliar ou demolir.

**Áreas comerciais**

Empreendimentos e grandes projetos.

Cada propriedade terá dimensões, localização, documentação, zoneamento, infraestrutura disponível e características do terreno.

Poderemos comprar um terreno pequeno para começar e futuramente adquirir áreas enormes.

### Editor arquitetônico completo

*Tópico 40.*

Esta será uma das ferramentas mais importantes.

Quero um editor de construção integrado ao mundo, com visualização em planta baixa e interação direta com o personagem.

O editor permitirá:

- Construir paredes.
- Demolir paredes.
- Criar divisórias.
- Posicionar portas.
- Instalar janelas.
- Criar corredores.
- Construir cômodos irregulares.
- Alterar dimensões.
- Criar nichos e recuos.
- Adicionar escadas.
- Construir varandas.
- Criar ambientes integrados.

**Não quero construções limitadas a quadrados e retângulos.**

O sistema terá encaixe na malha para facilitar o posicionamento, mas permitirá composições arquitetônicas variadas, com cômodos de diferentes formatos.

### Construção por etapas

*Tópico 40.*

Uma obra terá etapas reais dentro da simulação.

**Processo construtivo**

1. **Preparação do terreno**

   Limpeza, nivelamento, demarcação e preparação.
2. **Fundação**

   Escavação, preparação e execução das fundações.
3. **Estrutura**

   Pilares, vigas, lajes e elementos estruturais.
4. **Alvenaria**

   Levantamento de paredes e divisórias.
5. **Instalações**

   Instalações elétricas, hidráulicas e demais sistemas.
6. **Acabamento**

   Pisos, revestimentos, pintura, portas e janelas.
7. **Entrega**

   Inspeção, documentação e liberação para utilização.

Cada etapa poderá ser executada por nós, por funcionários contratados ou por uma construtora.

### Engenharia estrutural

*Tópico 40.*

A diretriz é que os prédios tenham estruturas simuladas de verdade.

O motor precisará considerar:

- Tipo de fundação.
- Materiais estruturais.
- Cargas permanentes.
- Cargas de utilização.
- Distribuição de peso.
- Número de pavimentos.
- Resistência dos materiais.
- Condições do terreno.
- Integridade estrutural.

Não poderemos construir dez andares sobre qualquer estrutura simplesmente porque temos dinheiro.

Erros de projeto poderão gerar interdições, danos e custos de recuperação.

A simulação terá verificações estruturais proporcionais à complexidade do empreendimento, sem exigir que o jogador faça cálculos profissionais para cada parede.

### Construção de vários andares

*Tópico 40.*

Poderemos construir edifícios de diversos pavimentos.

Cada andar terá sua própria planta, instalações e decoração.

Teremos:

- Escadas.
- Elevadores.
- Escadas de emergência.
- Corredores.
- Poços técnicos.
- Casas de máquinas.
- Terraços.
- Coberturas.
- Mezaninos.
- Subsolos.

Poderemos alternar entre pavimentos e visualizar a estrutura completa.

Os personagens poderão utilizar escadas e elevadores fisicamente, e os objetos precisarão ser transportados entre os andares.

### Materiais de construção

*Tópico 40.*

Teremos uma biblioteca extensa de materiais.

**Concreto**

**Tijolos**

**Madeira**

**Aço**

**Vidro**

**Cerâmica**

**PVC**

**Gesso**

Cada material terá preço, fornecedor, disponibilidade, qualidade, dimensões, resistência e características próprias.

Também poderemos pesquisar materiais novos e desenvolver produtos de construção através das nossas empresas.

### Ferramentas e máquinas

*Tópico 40.*

O jogador poderá adquirir ferramentas e equipamentos para executar serviços.

Exemplos:

- Furadeiras.
- Parafusadeiras.
- Serras.
- Marteletes.
- Esmerilhadeiras.
- Betoneiras.
- Andaimes.
- Compactadores.
- Escavadeiras.
- Retroescavadeiras.
- Guindastes.
- Plataformas elevatórias.

Equipamentos maiores poderão exigir operadores qualificados, manutenção, combustível e transporte.

### Instalações elétricas e hidráulicas

*Tópico 40.*

Aqui vamos conectar diretamente com as mecânicas que já desenvolvemos.

Cada construção poderá possuir projetos separados:

**Central de projetos técnicos**

**Planta elétrica**

Tomadas, iluminação, circuitos, quadros e disjuntores.

**Planta hidráulica**

Água fria, água quente, esgoto, reservatórios e tubulações.

**Climatização**

Ar-condicionado, ventilação e circulação de ar.

**Segurança contra incêndio**

Detectores, alarmes, iluminação de emergência e proteção.

As instalações poderão ser visualizadas em camadas independentes.

Poderemos identificar interferências entre tubulações, paredes, fiação e estrutura antes de fechar as paredes.

### Modo de construção física

*Tópico 40.*

Esta regra já está definida e será mantida:

**O personagem executará as atividades.**

Não quero que o jogador abra um menu, clique em construir e veja a casa pronta.

Por exemplo:

1. O jogador compra os materiais.
2. Organiza os materiais no terreno.
3. Busca as ferramentas.
4. Posiciona os elementos.
5. Executa a atividade.
6. O sistema atualiza a construção.

Algumas tarefas serão simplificadas quando realizadas por profissionais contratados, mas continuarão acontecendo fisicamente no mundo.

### Contratar construtoras ou construir sozinho

*Tópico 40.*

Teremos liberdade para escolher.

**Contratar uma construtora**

Negociar orçamento, prazo, materiais, equipe, qualidade e garantias.

**Construir por conta própria**

Comprar materiais, adquirir ferramentas, aprender técnicas e executar serviços.

**Modelo misto**

Contratar especialistas para determinadas etapas e executar outras pessoalmente.

As construtoras terão reputação, especialidades, funcionários, equipamentos e histórico de obras.

Poderemos inclusive contratar uma empresa e descobrir que ela está atrasada, com problemas financeiros ou utilizando materiais diferentes dos contratados.

### Nossa própria construtora

*Tópico 40.*

Evidentemente, também poderemos abrir nossa própria construtora.

Começaremos com poucos funcionários e equipamentos.

Depois poderemos expandir para:

- Construção residencial.
- Construção comercial.
- Construção industrial.
- Obras públicas.
- Infraestrutura.
- Reformas.
- Engenharia estrutural.
- Arquitetura.
- Incorporação imobiliária.

Poderemos participar de licitações e disputar grandes contratos.

### Arquitetura e decoração

*Tópico 40.*

Não quero limitar a arquitetura à construção estrutural.

O interior será igualmente importante.

Poderemos escolher:

- Pisos.
- Revestimentos.
- Pinturas.
- Texturas.
- Iluminação.
- Móveis.
- Portas.
- Janelas.
- Cortinas.
- Decoração.
- Acabamentos.

Os objetos terão dimensões e ocupação física.

Uma mesa precisará caber no ambiente. Uma porta precisará ter espaço para abrir. Um sofá não poderá bloquear uma passagem necessária.

A decoração também poderá afetar conforto, produtividade e valorização imobiliária.

### Construção de instalações especializadas

*Tópico 40.*

Poderemos desenvolver estruturas específicas para cada atividade.

**Empresas**

**Laboratórios**

**Fazendas**

**Centros comerciais**

**Hospitais**

**Universidades**

Cada tipo de instalação terá requisitos funcionais próprios.

Por exemplo, nosso laboratório tecnológico precisará de energia suficiente, climatização, segurança, armazenamento e infraestrutura de rede.

### Construção e infraestrutura urbana

*Tópico 40.*

Não quero que nossas construções existam isoladas.

Poderemos participar do desenvolvimento da cidade.

- Construir ruas.
- Pavimentar estradas.
- Criar estacionamentos.
- Construir pontes.
- Instalar iluminação pública.
- Desenvolver redes de abastecimento.
- Criar parques.
- Construir praças.
- Ampliar bairros.
- Desenvolver distritos industriais.

As obras poderão alterar o valor dos terrenos e atrair novos moradores e empresas.

### Licenças e fiscalização

*Tópico 40.*

Grandes construções exigirão documentação e autorizações.

Teremos:

- Aprovação arquitetônica.
- Licença de construção.
- Licenciamento ambiental quando aplicável.
- Autorizações de uso.
- Inspeções.
- Certificados de conclusão.
- Regularização imobiliária.

Construções irregulares poderão gerar multas, embargos e necessidade de adequação.

Isso estará conectado ao sistema jurídico da mecânica 37.

### Sistema de estoque e armazenamento

*Tópico 40.*

Uma obra precisará de organização.

Poderemos utilizar:

- Caixas.
- Paletes.
- Contêineres.
- Depósitos.
- Almoxarifados.
- Caminhões.
- Carrinhos de transporte.

Os materiais não aparecerão magicamente no local da obra.

Teremos que organizar entregas e armazenar corretamente os produtos.

Materiais sensíveis poderão sofrer deterioração se armazenados inadequadamente.

### Mercado imobiliário e valorização

*Tópico 40.*

A construção também será uma oportunidade de investimento.

Poderemos comprar imóveis antigos, reformar e vender.

Construir edifícios para locação.

Desenvolver condomínios.

Comprar terrenos em regiões em expansão.

Criar empreendimentos comerciais.

A valorização dependerá da localização, qualidade construtiva, infraestrutura, demanda e desenvolvimento da cidade.

### Sistema de demolição e reformas

*Tópico 40.*

Não quero que a construção seja uma atividade irreversível.

Poderemos modificar propriedades existentes.

- Derrubar paredes.
- Ampliar cômodos.
- Trocar instalações.
- Substituir pisos.
- Reformar fachadas.
- Criar novos pavimentos.
- Reforçar estruturas.
- Demolir construções inteiras.

A demolição também produzirá resíduos que precisarão ser removidos e destinados corretamente.

### Construção com NPCs

*Tópico 40.*

Os funcionários terão profissões e especialidades.

| Profissão | Especialidade |
|--------|--------|
| Arquiteto | Projetos arquitetônicos |
| Engenheiro civil | Projetos estruturais |
| Eletricista | Instalações elétricas |
| Encanador | Instalações hidráulicas |
| Pedreiro | Alvenaria |
| Carpinteiro | Madeira e estruturas |
| Pintor | Acabamentos |
| Soldador | Estruturas metálicas |
| Operador | Máquinas pesadas |
| Mestre de obras | Coordenação |

Poderemos contratar, treinar e promover funcionários.

Uma equipe experiente poderá executar determinadas etapas com mais eficiência e qualidade.

### Conquistas

*Tópico 40.*

**Meu primeiro terreno**
Adquira seu primeiro terreno.

**Mãos à obra**
Execute sua primeira atividade de construção.

**Engenheiro**
Conclua um projeto estrutural.

**Sob medida**
Construa uma propriedade com planta personalizada.

**Construtor**
Fundar uma construtora.

**Arranha-céu**
Conclua um edifício de múltiplos andares.

**Desenvolvedor urbano**
Participar de um projeto de expansão urbana.

**????????**
Conquista secreta.

### Arquitetura da Valder Construction Engine

*Tópico 40.*

**Valder Construction Engine**

Motor de construção e engenharia civil

Editor arquitetônico

Engenharia estrutural

Materiais

Construção física

Instalações

Construtoras

Mercado imobiliário

Infraestrutura

**Mundo físico persistente**

Edifícios, pavimentos, materiais, trabalhadores, máquinas e infraestrutura.

**Uma decisão importante de arquitetura do jogo**

A diretriz é que a Valder Construction Engine seja capaz de representar construções em diferentes níveis de detalhe:

1. **Planta técnica:** visão de cima, malha, medidas e instalações.
2. **Construção:** paredes, estruturas, materiais e etapas da obra.
3. **Exploração:** personagem caminhando pelos ambientes, interagindo com portas, móveis e equipamentos.
4. **Gestão:** custos, funcionários, fornecedores, contratos e produtividade.

Essas quatro representações precisam utilizar os mesmos dados da construção. Não podemos ter uma planta mostrando uma porta em um lugar e, no mundo jogável, ela aparecer em outro.

Isso será essencial para manter a consistência.

**Mecânica 40 — proposta consolidada.**

A próxima será **41 — Energia elétrica, geração de energia, redes públicas, saneamento, água, internet e telecomunicações**.

A diretriz é que possamos construir nossa própria infraestrutura, instalar painéis solares, geradores, servidores, redes de fibra óptica e até desenvolver uma empresa de energia e telecomunicações.

Tudo isso será necessário para sustentar as nossas construções e empresas em Valdéria.

## 41 · Energia elétrica, geração de energia, saneamento, água e telecomunicações

### Detalhamento complementar

*Tópico 41.*

Agora vamos entrar em uma área que conecta praticamente tudo o que construímos até aqui.

### Energia elétrica, geração de energia, saneamento, água e telecomunicações

*Tópico 41.*

A diretriz é que Valdéria tenha infraestrutura de verdade. Não quero que eletricidade, água e internet sejam serviços mágicos que simplesmente funcionam.

Quero redes físicas, equipamentos, empresas fornecedoras, técnicos, instalações, manutenção e problemas que precisaremos resolver.

### Sistema elétrico completo

*Tópico 41.*

Teremos uma rede elétrica que conecta usinas, subestações, transformadores, postes, instalações subterrâneas e edificações.

O sistema considerará:

- Geração de energia.
- Transmissão.
- Distribuição.
- Transformação de tensão.
- Demanda elétrica.
- Consumo.
- Sobrecarga.
- Interrupções.
- Perdas na rede.
- Manutenção.

Cada cidade terá sua própria infraestrutura e capacidade de fornecimento.

### Instalações elétricas nas propriedades

*Tópico 41.*

Poderemos projetar e executar instalações elétricas completas.

Dentro das propriedades teremos:

- Quadros de distribuição.
- Disjuntores.
- Circuitos independentes.
- Tomadas.
- Interruptores.
- Iluminação.
- Aterramento.
- Proteções.
- Medidores.
- Cabeamento.

Cada equipamento terá demanda elétrica.

Se instalarmos computadores potentes, impressoras 3D, máquinas industriais e equipamentos de laboratório, precisaremos dimensionar a infraestrutura adequadamente.

E isso terá consequências físicas: instalações inadequadas poderão provocar falhas, desligamentos e danos aos equipamentos.

**Nossa primeira casa será um ótimo exemplo:** começaremos com uma infraestrutura limitada de tomadas e precisaremos planejar sua expansão para sustentar nosso laboratório tecnológico.

### Geração de energia própria

*Tópico 41.*

Não dependeremos exclusivamente das concessionárias.

**Energia solar**

Painéis, inversores e baterias.

**Energia eólica**

Turbinas e parques eólicos.

**Hidrelétrica**

Geração baseada em recursos hídricos.

**Geradores**

Energia de emergência e autonomia.

Também teremos sistemas de armazenamento de energia.

Poderemos instalar baterias em nossas empresas, criar microrredes e desenvolver sistemas híbridos.

Futuramente, poderemos construir uma usina e vender energia para outras empresas e cidades, mediante autorização.

### Mercado de energia

*Tópico 41.*

A energia será comercializada.

Poderemos encontrar concessionárias, fornecedores independentes e empresas de geração.

Cada fornecedor terá:

- Tarifas.
- Contratos.
- Capacidade de fornecimento.
- Área de cobertura.
- Histórico de interrupções.
- Investimentos em infraestrutura.
- Reputação.

Também poderemos fundar nossa própria companhia de energia.

### Sistema hidráulico e abastecimento de água

*Tópico 41.*

A água terá uma infraestrutura própria.

Poderemos construir e administrar:

- Poços.
- Reservatórios.
- Caixas-d'água.
- Estações de bombeamento.
- Estações de tratamento.
- Redes de distribuição.
- Tubulações.
- Sistemas de filtragem.

Cada propriedade terá consumo de água relacionado aos equipamentos e atividades existentes.

Uma fazenda, hospital ou indústria terá necessidades muito diferentes de uma residência.

### Qualidade da água

*Tópico 41.*

Não bastará simplesmente encontrar água.

O sistema considerará:

- Disponibilidade.
- Qualidade.
- Tratamento.
- Armazenamento.
- Contaminação.
- Pressão.
- Distribuição.

Poderemos desenvolver laboratórios para analisar a qualidade da água e construir estações de tratamento.

Também teremos interrupções no abastecimento e problemas de infraestrutura que precisarão ser investigados.

### Saneamento básico

*Tópico 41.*

As cidades terão redes de esgoto, drenagem pluvial e tratamento de resíduos líquidos.

Poderemos construir:

- Redes coletoras.
- Sistemas de drenagem.
- Estações elevatórias.
- Fossas sépticas.
- Estações de tratamento.
- Redes de distribuição de água reutilizada.

A ausência de saneamento adequado poderá afetar a saúde pública, o meio ambiente e a valorização imobiliária.

### Internet e telecomunicações

*Tópico 41.*

Agora chegamos a uma parte especialmente interessante para nosso laboratório tecnológico.

Valdéria terá uma infraestrutura de comunicação completa.

Poderemos trabalhar com:

- Fibra óptica.
- Cabos de cobre.
- Redes coaxiais.
- Roteadores.
- Switches.
- Antenas.
- Torres de transmissão.
- Redes móveis.
- Satélites.
- Data centers.

A internet será fornecida por diferentes operadoras, com cobertura e qualidade variáveis.

### Nossa própria provedora de internet

*Tópico 41.*

Poderemos criar uma empresa de telecomunicações.

Começaremos atendendo uma pequena região e expandiremos nossa infraestrutura.

Precisaremos:

1. Adquirir equipamentos.
2. Contratar conexão de trânsito ou interconexão.
3. Construir pontos de presença.
4. Instalar cabos e equipamentos.
5. Configurar roteadores.
6. Organizar os clientes.
7. Administrar planos.
8. Realizar manutenção.

Poderemos vender diferentes planos de internet, com velocidades e condições próprias.

E os clientes NPCs terão reclamações, necessidades e expectativas.

### Redes domésticas e empresariais

*Tópico 41.*

Dentro das propriedades poderemos montar nossas próprias redes.

Poderemos configurar:

- Roteadores.
- Access points.
- Switches.
- Cabeamento estruturado.
- Racks.
- Servidores.
- VLANs.
- Firewalls.
- Redes Wi-Fi.
- Sistemas de monitoramento.

Uma empresa grande poderá possuir vários setores e redes segmentadas.

O jogador poderá efetivamente desenvolver a infraestrutura de TI, em vez de simplesmente comprar um pacote de internet.

### Construção de data centers

*Tópico 41.*

Poderemos construir nossos próprios centros de processamento de dados.

Isso exigirá:

- Terreno.
- Energia.
- Climatização.
- Servidores.
- Armazenamento.
- Rede.
- Segurança.
- Redundância.
- Sistemas de backup.

Os data centers poderão hospedar aplicações, serviços, sites, jogos e sistemas de inteligência artificial.

Inclusive, muito futuramente, poderemos desenvolver a infraestrutura necessária para hospedar a Shiyori IA dentro do universo da AXIOMA.

### Engenharia e fabricação de equipamentos

*Tópico 41.*

Quero conectar tudo ao sistema de desenvolvimento eletrônico.

Poderemos fabricar:

- Medidores inteligentes.
- Controladores de energia.
- Sensores de consumo.
- Roteadores.
- Switches.
- Equipamentos de monitoramento.
- Controladores de bombas.
- Sistemas de automação.
- Dispositivos IoT.

Poderemos comprar componentes, desenvolver placas PCB, programar microcontroladores, fabricar carcaças em impressoras 3D e testar os equipamentos.

Uma empresa nossa poderá desenvolver produtos para o mercado de infraestrutura.

### Automação predial e cidades inteligentes

*Tópico 41.*

Poderemos desenvolver sistemas que controlem automaticamente:

- Iluminação.
- Climatização.
- Elevadores.
- Bombas.
- Reservatórios.
- Consumo elétrico.
- Segurança.
- Acesso.
- Monitoramento.

Também poderemos criar uma central de gerenciamento para acompanhar diferentes propriedades.

Uma cidade poderá utilizar sensores para identificar vazamentos, falhas elétricas e problemas na infraestrutura.

### Falhas e manutenção

*Tópico 41.*

As redes não serão perfeitas.

Poderemos enfrentar:

- Rompimento de tubulações.
- Vazamentos.
- Falhas em transformadores.
- Quedas de energia.
- Cabos danificados.
- Falhas de equipamentos.
- Interrupções de internet.
- Sobrecarga.
- Problemas em estações de bombeamento.

NPCs técnicos poderão receber chamados, deslocar equipes, identificar defeitos e executar reparos.

Também poderemos trabalhar nessas atividades.

### Empresas de infraestrutura

*Tópico 41.*

Poderemos construir um verdadeiro grupo empresarial.

| Empresa | Atividade |
|--------|--------|
| Energia | Geração e distribuição |
| Telecomunicações | Internet e redes |
| Saneamento | Água e esgoto |
| Automação | Controle predial |
| Equipamentos | Fabricação eletrônica |
| Data centers | Hospedagem e processamento |
| Engenharia | Projetos e instalações |

Poderemos possuir várias empresas, contratar administradores e estabelecer contratos entre elas.

### Conquistas

*Tópico 41.*

**Energia própria**
Instale seu primeiro sistema de geração.

**Conectado**
Monte sua primeira rede estruturada.

**Água para todos**
Construa uma infraestrutura de abastecimento.

**Fibra óptica**
Instale uma rede de fibra.

**Minha operadora**
Fundar uma provedora de internet.

**Energia de Valdéria**
Administrar uma empresa de geração.

**Data center**
Construir seu primeiro centro de dados.

**????????**
Conquista secreta.

### Arquitetura da Valder Infrastructure Engine

*Tópico 41.*

**Valder Infrastructure Engine**

Motor de infraestrutura e serviços essenciais

Energia

Saneamento

Telecomunicações

Redes

Data centers

Automação

Manutenção

**Infraestrutura persistente de Valdéria**

Redes, instalações, fornecedores, consumo, falhas e expansão urbana.

**Mecânica 41 — proposta consolidada.**

A próxima será **42 — Agricultura avançada, pecuária, agronegócio, maquinário agrícola, produção de alimentos e cadeia de distribuição**.

E quero que essa mecânica seja enorme: fazendas realmente extensas, plantações com dezenas de espécies, animais, tratores, colheitadeiras, silos, processamento industrial, funcionários e comercialização entre cidades.

A diretriz é que possamos começar plantando algumas coisas e futuramente administrar um verdadeiro complexo agroindustrial.
