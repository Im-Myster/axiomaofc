# Mudança, inventário e interação física

[Índice](../README.md) · [Grafo](00_GRAFO_E_INVENTARIO.md) · [Sequência](08_ROADMAP_E_VALIDACAO.md)

Um objeto tem uma identidade e um local físico. Bolsos e mãos são o inventário corporal; mochila, mala, caixa e carteira têm conteúdo próprio.

Os números, marcas provisórias e telas de exemplo não fecham o balanceamento. As decisões diretas abaixo prevalecem sobre propostas e exemplos nos blocos de detalhe. Não é uma descrição de funcionalidade já implementada.

### Contrato de estado da mudança

`caminhão → carregado individualmente/em cooperação → apoiado no mundo → montado, quando aplicável`. A casa começa vazia de pertences, mas com infraestrutura básica. Caixas e objetos menores podem ser levados por uma pessoa; objetos pesados, como geladeira e sofá, exigem duas. Mobília desmontada precisa ser organizada e montada fisicamente. Abrir caixa revela conteúdo físico.

A rotação de móveis é livre em 360°. Cancelar a prévia não muda posição; validar espaço, suporte e colisão antes de confirmar. A interação depende do objeto e da disponibilidade de mãos: pegar, apoiar, abrir, conectar, carregar junto e desmontar são ações diferentes. Identidade e conteúdo de recipientes persistem quando eles mudam de lugar. O [domínio de infraestrutura](15_CONSTRUCAO_E_INFRAESTRUTURA.md) governa a obra; o [domínio de mobilidade](11_MOBILIDADE_MUNDO_E_CULTURA.md) governa o transporte, sem recriar a mudança.
## Mockup de referência

```text
CAMINHÃO              PERSONAGEM             PRÉVIA NO MUNDO
Caixa grande  [pegar] Mão E: ocupada         Mesa · ângulo 37°
Geladeira    [ajuda] Mão D: ocupada         Apoio: chão
                      Bolsos: separados      Ocupação: livre
                      Mochila: [abrir]       [Apoiar] [Cancelar]
```

## Critérios de aceite propostos

- Uma pessoa não transporta sozinha um item que exige duas; se um portador soltar, o item não duplica.
- Retirar mochila move o recipiente, não copia seu conteúdo para bolsos.
- Prévia inválida ou cancelada não move o móvel; verificar colisão a ângulos não ortogonais.

## 02 · Mudança e organização da casa

### Mudança e organização da casa

*Tópico 02.*

A primeira experiência jogável começa imediatamente após a cutscene, com os quatro amigos em frente à casa alugada e o caminhão da mudança estacionado na rua.

A casa estará completamente vazia, mas possuirá infraestrutura básica de água, energia, portas, janelas e instalações sanitárias.

### Descarregamento da mudança

*Tópico 02.*

Todos os pertences estarão fisicamente dentro do caminhão. Nada aparecerá magicamente no inventário dos jogadores.

Proposta: dividir a mudança entre:

| Objeto | Forma de transporte |
|--------|--------|
| Caixas pequenas | Um jogador |
| Caixas grandes | Um jogador, com velocidade reduzida |
| Computadores | Um jogador |
| Monitores | Um jogador |
| Cadeiras | Um jogador |
| Mesas | Um ou dois jogadores |
| Geladeira | Dois jogadores |
| Sofá | Dois jogadores |
| Guarda-roupa desmontado | Transporte por peças |
| Camas desmontadas | Transporte por peças |

Objetos pesados exigirão cooperação. As animações deverão representar os personagens realmente carregando os objetos.

### Posicionamento dos móveis

*Tópico 02.*

Quero utilizar diretamente a malha estrutural que acabamos de definir.

**Simulação de posicionamento**

Experimente movimentar e girar o sofá dentro da sala.

Posição: X , Y

Posição horizontal

> **Intervalo:** 0 a 12

> **Incremento:** 1

Posição vertical

> **Intervalo:** 0 a 8

> **Incremento:** 1

[Rotacionar livremente]

Representação conceitual simplificada da malha e da validação de ocupação.

Os jogadores terão liberdade para decidir onde cada móvel ficará. A casa não terá uma decoração predeterminada.

### Montagem de móveis

*Tópico 02.*

Alguns móveis chegarão desmontados.

Por exemplo, para montar uma mesa, o jogador deverá retirar as peças da embalagem, posicionar o tampo, instalar os pés e apertar os parafusos utilizando uma ferramenta adequada.

Não quero que seja simplesmente apertar um botão e aparecer uma mesa montada. Entretanto, também não quero transformar a montagem em uma atividade excessivamente demorada.

### Instalação de equipamentos

*Tópico 02.*

Os equipamentos precisarão ser instalados corretamente para funcionar.

**Computador**

Posicionar gabinete, monitor, teclado e mouse. Conectar cabos de energia, vídeo, periféricos e rede.

**Geladeira**

Posicionar, conectar à tomada e aguardar o resfriamento dos compartimentos.

**Roteador**

Instalar, alimentar, conectar à infraestrutura de internet e configurar a rede.

**Fogão**

Posicionar e conectar à fonte de energia ou combustível correspondente ao modelo.

Cada equipamento terá estados funcionais reais, integrados à infraestrutura da casa.

### Pertences iniciais

*Tópico 02.*

Minha proposta para o conteúdo da mudança:

| Categoria | Quantidade |
|--------|--------|
| Computadores completos | 4 |
| Mesas de escritório | 4 |
| Cadeiras de escritório | 4 |
| Camas | 4 |
| Guarda-roupas | 4 |
| Geladeira | 1 |
| Fogão | 1 |
| Botijão de gás | 1 |
| Sofá | 1 |
| Televisão | 1 |
| Mesa de jantar | 1 |
| Cadeiras de jantar | 4 |
| Máquina de lavar | 1 |
| Roteador | 1 |
| Caixa de ferramentas | 1 |
| Caixas de roupas | 4 |
| Caixas de utensílios domésticos | 2 |
| Caixas de pertences pessoais | 4 |

Essas quantidades ainda são propostas para sua aprovação.

### Liberdade durante a mudança

*Tópico 02.*

Não haverá uma sequência obrigatória de tarefas.

Enquanto Myster monta os computadores, Shiyori poderá organizar a cozinha, PH poderá montar os móveis e Buggando poderá sair para comprar alimentos.

Os jogadores também poderão deixar parte da mudança para o dia seguinte.

O tempo continuará passando, os personagens sentirão fome e cansaço, e a cidade continuará funcionando normalmente.

Inclusive, se ninguém montar as camas antes de anoitecer, terão que improvisar onde dormir.

### Conclusão da mudança

*Tópico 02.*

Não haverá uma mensagem artificial dizendo que a missão foi concluída porque todos os móveis foram posicionados.

A mudança será considerada uma etapa natural da vida dos personagens. A história poderá começar a avançar enquanto eles ainda estão organizando a casa.

**A intenção é que os quatro sintam que realmente estão começando uma vida juntos, e não apenas completando um tutorial.**

## 14 · Veículos, transporte e mecânica automotiva

### Detalhamento complementar

*Tópico 14.*

Não vamos sair para uma investigação carregando vinte equipamentos em um inventário invisível. Teremos um sistema completo de **armazenamento, organização e transporte físico de objetos**.

O inventário da AXIOMA será extremamente limitado e **representará apenas aquilo que o personagem consegue carregar nos bolsos e nas mãos**. Mochilas, malas e caixas terão inventários completamente independentes.

### Malas, caixas e recipientes físicos

*Tópico 14.*

Cada recipiente será um objeto independente, com dimensões internas, peso próprio, capacidade, material, resistência e conteúdo persistente.

### Organização interna das malas

*Tópico 14.*

Não será suficiente ter capacidade em litros. Os objetos precisarão caber fisicamente dentro do recipiente.

Poderemos posicionar, rotacionar, empilhar e reorganizar os objetos manualmente.

Experimente colocar os equipamentos na maleta abaixo.

**Valder Inventory**

Maleta de equipamentos · Aberta

- Pequena
- Média
- Grande

[Guardar]

Área interna ocupada

**%**

Peso com a maleta

**kg**

[Esvaziar maleta]

Esse mockup utiliza encaixe automático em duas dimensões para demonstrar a capacidade física. No jogo, o posicionamento será manual, considerando também altura, profundidade e empilhamento.

### Interação utilizando o personagem

*Tópico 14.*

Assim como na construção civil, tudo será realizado fisicamente.

1. Colocar a mala sobre uma mesa ou no chão.
2. Abrir os fechos, zíperes ou a tampa.
3. Pegar os objetos individualmente.
4. Organizar os objetos dentro da mala.
5. Fechar e, se possível, trancar o recipiente.
6. Carregar até o veículo e guardar no porta-malas.

As malas e caixas terão sprites diferentes quando estiverem abertas, fechadas, danificadas ou sendo carregadas.

### Armazenamento dentro de armazenamento

*Tópico 14.*

Poderemos colocar recipientes menores dentro de recipientes maiores, sem perder seus conteúdos.

**Veículo da AXIOMA**

**Porta-malas**

**Maleta científica**

Sensor EMF

Câmera

Caixa de componentes

12 resistores

8 capacitores

4 LEDs

2 microcontroladores

**Mala pessoal de Myster**

Roupas

Produtos de higiene

Carregadores

Se alguém retirar a maleta científica do porta-malas, todos os objetos dentro dela serão transportados juntos. Nenhum item será duplicado ou perdido durante essa transferência.

### Proteção dos equipamentos

*Tópico 14.*

| Recipiente | Impactos | Água | Proteção térmica |
|--------|--------|--------|--------|
| Papelão | Baixa | Baixa | Baixa |
| Mochila comum | Baixa | Baixa | Baixa |
| Mala rígida | Média | Variável | Baixa |
| Maleta científica | Alta | Conforme vedação | Variável |
| Caixa térmica | Média | Conforme vedação | Alta |

Equipamentos sensíveis poderão sofrer danos durante o transporte caso estejam desprotegidos.

Também poderemos fabricar nossas próprias maletas utilizando o ValderCAD, impressoras 3D, espumas protetoras, dobradiças e fechaduras.

### Etiquetas e identificação

*Tópico 14.*

Poderemos identificar individualmente as caixas e malas, escrever etiquetas, utilizar códigos de barras e, posteriormente, desenvolver sistemas RFID integrados ao nosso software de estoque.

**AXIOMA — INV-0001**

Instrumentos de investigação

Responsável: Myster

Destino: Expedição de campo

FRÁGIL — MANTER SECO

Exemplo de etiqueta física personalizável e vinculada ao registro de estoque.

### Preparação para investigações

*Tópico 14.*

Imagine que teremos uma missão de cinco dias em uma fazenda distante.

Cada jogador precisará organizar sua própria mala de viagem, além dos equipamentos coletivos.

**Checklist de expedição**

[Reiniciar checklist]

Se esquecermos uma bateria, um cabo ou um equipamento em Aurora, ele realmente ficará em Aurora. Teremos que improvisar, comprar outro na cidade mais próxima ou retornar para buscar.

### Persistência e localização

*Tópico 14.*

As malas poderão ser deixadas no hotel, dentro do veículo, no laboratório ou na propriedade investigada. Também poderão ser emprestadas, esquecidas, furtadas ou extraviadas.

Poderemos desenvolver rastreadores próprios para localizar os equipamentos.

**Não existirá inventário global compartilhado que permita acessar objetos à distância.** Se PH estiver com a maleta de ferramentas em outra cidade, os demais jogadores não poderão utilizar aquelas ferramentas até recuperá-las.

Essa regra valerá para malas, caixas, mochilas, carteiras, armários, gavetas, geladeiras, cofres, veículos e qualquer outro recipiente do mundo.

### Inventário físico do personagem

*Tópico 14.*

**Inventário — Myster**

**Equipamentos vestidos**

Mockup do inventário corporal. Os compartimentos dependerão das roupas e dos equipamentos utilizados.

### Bolsos reais das roupas

*Tópico 14.*

A capacidade do inventário dependerá da roupa que o personagem estiver vestindo.

| Vestimenta | Armazenamento |
|--------|--------|
| Camiseta comum | Nenhum bolso |
| Camisa social | Pequeno bolso frontal, conforme modelo |
| Calça jeans | Bolsos pequenos |
| Calça cargo | Bolsos adicionais e maiores |
| Moletom | Bolsos conforme modelo |
| Jaqueta | Bolsos internos e externos |
| Colete de ferramentas | Compartimentos especializados |
| Pijama | Poucos ou nenhum bolso |

Não haverá quantidade fixa de slots para todos os personagens. Cada bolso possuirá dimensões próprias.

Uma carteira, um celular, algumas moedas ou pequenos componentes eletrônicos poderão caber no bolso. Um notebook, uma furadeira ou uma impressora 3D, obviamente, não.

### Mochila completamente separada

*Tópico 14.*

**Inventários independentes**

Valder Inventory

**Inventário pessoal**

Este inventário não muda ao retirar a mochila.

**Mochila de exploração**

Capacidade: 25 litros

Peso total: 4,8 kg

Se retirarmos a mochila e a deixarmos sobre uma mesa, todos os objetos guardados permanecerão dentro dela.

Outro jogador poderá pegar a mochila inteira e transportá-la.

### Utilização das mãos

*Tópico 14.*

As duas mãos terão estados independentes.

| Objeto | Ocupação |
|--------|--------|
| Celular | Uma mão |
| Lanterna | Uma mão |
| Chave de fenda | Uma mão |
| Sacola pequena | Uma mão |
| Caixa grande | Duas mãos |
| Computador desktop | Duas mãos |
| Geladeira | Transporte especial |
| Servidor pesado | Transporte cooperativo ou equipamento |

Se estivermos carregando uma caixa com as duas mãos, não poderemos utilizar simultaneamente o celular ou uma ferramenta sem liberar uma das mãos.

### Roupas e equipamentos especializados

*Tópico 14.*

Esses equipamentos não aumentarão magicamente o inventário pessoal. Cada um será um recipiente ou suporte físico independente.

### Peso e mobilidade

*Tópico 14.*

Quanto mais peso carregarmos, maior será o esforço físico, o consumo de energia e o cansaço. A velocidade de caminhada, corrida e capacidade de realizar outras atividades também serão afetadas.

### Regras fundamentais

*Tópico 14.*

- Nenhum inventário infinito.
- Nenhum armazenamento invisível.
- Nenhum objeto acessível remotamente.
- Nenhuma transferência instantânea entre jogadores distantes.
- Nenhum equipamento desaparece ao ser desequipado.
- Roupas, mochilas e recipientes preservam seus conteúdos.

**Até para sair de casa precisaremos nos preparar.** Pegar o celular, conferir a carteira, colocar as chaves no bolso, equipar a mochila e carregar as malas até o carro.

A diretriz é que essa mesma lógica física seja aplicada absolutamente a todos os objetos da AXIOMA.

## 28 · Motor de interações físicas universais

*Tópico 28.*

### Motor de interações físicas universais

*Tópico 28.*

Essa mecânica estabelecerá um padrão obrigatório para todas as atividades da AXIOMA: **o jogador deverá interagir fisicamente com o mundo utilizando seu personagem.**

### Interações com objetos

*Tópico 28.*

Cada objeto possuirá ações específicas conforme sua construção e finalidade.

| Objeto | Interações possíveis |
|--------|--------|
| Garrafa | Abrir, fechar, beber, encher e despejar |
| Caixa | Abrir, fechar, guardar, retirar e transportar |
| Computador | Ligar, desligar, abrir, conectar e desmontar |
| Vela | Posicionar, acender e apagar |
| Baralho | Embaralhar, cortar, distribuir e virar cartas |
| Torneira | Abrir, fechar e regular o fluxo |
| Janela | Abrir, fechar, trancar e quebrar |
| Parafuso | Inserir, apertar, afrouxar e remover |
| Cabo | Conectar, desconectar, enrolar e transportar |
| Panela | Colocar ingredientes, tampar, misturar e lavar |

Não haverá uma interação genérica que simplesmente execute toda a atividade.

### Manipulação livre de objetos

*Tópico 28.*

**Valder Physics — Posicionamento**

Posição horizontal

**cm**

> **Intervalo:** 2 a 13

Posição vertical

**cm**

> **Intervalo:** 1 a 10

Rotação

**°**

> **Intervalo:** 0 a 360

> **Incremento:** 1

[Restaurar posição]

Mockup interativo de posicionamento livre em uma bancada, com rotação de 360°. A validação física definitiva será feita pela engine.

Poderemos colocar objetos livremente sobre mesas, bancadas, prateleiras, pisos e outras superfícies, respeitando suas dimensões e sustentação.

### Altura e empilhamento

*Tópico 28.*

Alturas ilustrativas. O mundo continuará sendo visualmente 2D, mas possuirá altura física simulada.

Uma caixa poderá ficar debaixo da mesa, um equipamento em cima dela e outro objeto sobre o equipamento.

A estabilidade dependerá do peso, formato, resistência e centro de gravidade dos objetos.

### Componentes desmontáveis

*Tópico 28.*

Não quero que os equipamentos sejam tratados como peças indivisíveis.

Exemplo esquemático de desmontagem física de um gabinete.

Computadores, eletrodomésticos, veículos, instrumentos científicos e máquinas terão componentes substituíveis, dentro do nível de detalhamento definido para cada categoria.

### Ferramentas não serão universais

*Tópico 28.*

Cada ferramenta terá suas próprias características e aplicações. Uma chave Phillips não substituirá automaticamente uma chave Allen. Uma furadeira não funcionará sem energia ou bateria.

Teremos ferramentas de diferentes tamanhos, fabricantes, qualidades e compatibilidades.

Também poderemos fabricar ferramentas próprias.

### Motor de ações contínuas

*Tópico 28.*

As atividades poderão ser iniciadas, interrompidas e retomadas.

**Montagem de equipamento**

Demonstração de uma ação interrompível

Parafusos fixados

**/4**

[Fixar próximo parafuso][Finalizar montagem][Desmontar]

Se começarmos a montar um computador e precisarmos sair para atender um cliente, ele permanecerá exatamente no estágio em que deixamos.

### Cooperação física

*Tópico 28.*

Dois ou mais jogadores poderão colaborar diretamente na mesma atividade:

- Transportar móveis pesados juntos.
- Segurar uma peça enquanto outro jogador a fixa.
- Trabalhar em diferentes componentes do mesmo equipamento.
- Auxiliar na instalação de cabos.
- Montar máquinas industriais.
- Realizar procedimentos laboratoriais.
- Cooperar em trabalhos espirituais ficcionais.

### Interações contextuais

*Tópico 28.*

O personagem poderá interagir com os objetos através do mouse, atalhos de teclado e menus contextuais.

Ao selecionar um objeto, aparecerão apenas ações compatíveis com sua condição atual, com os equipamentos disponíveis e com a posição do personagem.

### Física consistente

*Tópico 28.*

A engine deverá considerar propriedades como peso, volume, temperatura, resistência, atrito, umidade, integridade, condutividade e sustentação.

Essas propriedades serão utilizadas por todos os sistemas, evitando que cada mecânica possua regras físicas contraditórias.

### Profundidade sem tornar o jogo tedioso

*Tópico 28.*

Precisaremos equilibrar realismo e jogabilidade.

Depois de adquirir experiência, o personagem poderá executar determinadas atividades repetitivas com maior destreza. Também poderemos desenvolver máquinas, robôs e automações para reduzir o trabalho manual.

Isso criará uma motivação natural para investir em tecnologia.

**A automação será uma conquista nossa, não uma facilidade artificial concedida pelo jogo.**

Todos os mockups desta etapa são conceituais. A implementação deverá demonstrar que as interações funcionam de verdade.
