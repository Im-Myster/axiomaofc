# Saúde, necessidades, medicina e biomedicina

[Índice](../README.md) · [Grafo](00_GRAFO_E_INVENTARIO.md) · [Sequência](08_ROADMAP_E_VALIDACAO.md)

Um único estado fisiológico por personagem. Serviços médicos operam sobre esse estado; diagnóstico é informação adquirida, não dado grátis do HUD.

Os números, marcas provisórias e telas de exemplo não fecham o balanceamento. As decisões diretas abaixo prevalecem sobre propostas e exemplos nos blocos de detalhe. Não é uma descrição de funcionalidade já implementada.

### Limites e interfaces

- **Realismo moderado.** Fome, hidratação, higiene, sono, esforço e ambiente pertencem ao mesmo organismo; afetam atividades, não só barras. Doenças comuns têm sintomas e evolução. Os valores dos exemplos não são parâmetros finais nem conselhos de saúde.
- O estado interno conhece a condição; a UI do jogador mostra sintomas. Consulta/exames podem revelar o diagnóstico. Nenhum texto de “gripe” aparece só porque o sistema calculou a infecção.
- Atendimento de emergência (#21) usa o mesmo prontuário, sem criar uma simulação hospitalar paralela. O domínio jurídico governa ocorrências; o de educação concede formação, não estado clínico.
- Biomedicina, epidemiologia, implantes e genética são mecânicas abstratas e ficcionais, não protocolos do mundo real. O tópico 59 não é um novo sistema.
## Mockup de referência

```text
CUIDADO | Sintomas visíveis: tosse, cansaço
Condição interna: não revelada ao jogador
[Consultar clínica] → [Atendimento] → [Exames]
Prontuário: hipótese clínica → confirmação no atendimento
Retorno: plano de tratamento + evolução, não cura instantânea
```

## Critérios de aceite propostos

- Antes da consulta, a interface mostra sintomas e não o nome da doença.
- A evolução da mesma condição alimenta atendimento, prontuário e recuperação sem criar instâncias paralelas.
- Uma internação ou emergência preserva o histórico do personagem e o vínculo com exames e tratamento.

## Integrações, exemplos e progressão

### Necessidades humanas e sobrevivência

*Tópico 03.*

Proposta: que os quatro personagens tenham um organismo simulado, seguindo a lógica da vida real. As necessidades não serão apenas barras diminuindo com o passar do tempo: serão sistemas interligados que influenciam diretamente as atividades dos jogadores.

### Condição física do personagem

*Tópico 03.*

**Personagem (exemplo fictício)**

Segunda-feira · 14:35

Condição saudável

**72 kg**

Temperatura

**36,5 °C**

Batimentos

**78 bpm**

Exemplo conceitual do painel de saúde. Valores ilustrativos.

Essas informações não ficarão permanentemente ocupando a tela. O jogador poderá consultar sua condição quando desejar, e o personagem apresentará sinais físicos conforme suas necessidades.

### Detalhamento complementar

*Tópicos 03, 22, 36, 52.*

**O jogador não terá acesso direto ao diagnóstico da doença.** Apenas o sistema interno da Valder Engine saberá qual condição está afetando o personagem.

Agora vamos expandir outro departamento inteiro da AXIOMA. Quero que a medicina seja tão profunda quanto a engenharia, a programação e a espiritualidade.

Estamos construindo uma progressão tecnológica que começa com equipamentos relativamente simples e poderá chegar à exploração espacial.

Agora vamos entrar em uma área que terá impacto sobre absolutamente toda a sociedade de Valdéria: saúde, medicina e biotecnologia.

### NPCs autônomos

*Tópico 36.*

Os NPCs terão necessidades médicas próprias.

Um morador poderá adoecer, procurar atendimento, marcar uma consulta, comprar medicamentos, realizar exames e retornar para acompanhamento.

Os profissionais também terão rotinas, especializações, limitações e relações com os pacientes.

Isso fará com que o sistema de saúde continue funcionando mesmo quando os jogadores estiverem em outras cidades.

### Pesquisa científica

*Tópico 36.*

Poderemos criar centros de pesquisa para desenvolver:

- Novos materiais biomédicos.
- Tecnologias de diagnóstico.
- Equipamentos médicos.
- Sistemas de monitoramento.
- Próteses.
- Tecnologias assistivas.
- Sistemas de inteligência clínica.
- Novas soluções farmacêuticas fictícias.

A pesquisa exigirá financiamento, infraestrutura, profissionais e validação.

### Conquistas

*Tópico 36.*

| Conquista | Requisito |
|--------|--------|
| Primeiro atendimento | Realizar seu primeiro atendimento clínico |
| Jaleco branco | Concluir uma formação na área da saúde |
| Diagnóstico preciso | Resolver um caso clínico complexo |
| Ciência brasileira | Publicar uma pesquisa |
| Empreendedor da saúde | Fundar uma clínica |
| Hospital próprio | Construir um hospital |
| Tecnologia médica | Desenvolver um equipamento médico |
| Cuidando de Valdéria | Participar de um programa de saúde comunitária |

### Integração com os outros departamentos

*Tópico 36.*

O mais interessante será que nenhuma dessas mecânicas ficará isolada.

**Valder Health Engine**

Engenharia

Biotecnologia

Economia

Educação

Agricultura

Inteligência artificial

Vida cotidiana

Os departamentos compartilharão recursos, dados e acontecimentos do mesmo universo simulado.

**Uma descoberta científica poderá originar uma empresa. Uma empresa poderá desenvolver um equipamento médico. Uma universidade poderá estudar esse equipamento. Um hospital poderá comprá-lo. E os moradores de Valdéria poderão se beneficiar dele.**

Essa é a integração que quero para a AXIOMA.

**Mecânica 36 — proposta consolidada.**

A próxima será **37 — Sistema jurídico, polícia, investigação criminal, tribunais, advocacia, legislação, contratos e sistema prisional**.

A diretriz é que até mesmo as consequências legais das nossas decisões façam parte do mundo vivo.

### Sistema biológico dos personagens

*Tópico 52.*

Cada personagem terá um organismo simulado, com diferentes sistemas fisiológicos.

| Sistema | O que será representado |
|--------|--------|
| Cardiovascular | Coração e circulação |
| Respiratório | Pulmões e respiração |
| Nervoso | Coordenação e percepção |
| Digestivo | Digestão e absorção |
| Muscular | Força e resistência |
| Esquelético | Ossos e articulações |
| Imunológico | Defesa contra doenças |
| Endócrino | Regulação hormonal |
| Tegumentar | Pele e cicatrização |
| Renal | Filtragem e equilíbrio de líquidos |

Esses sistemas não serão apenas indicadores decorativos.

Uma lesão, doença ou condição fisiológica poderá afetar diferentes partes do organismo.

### Cooperação entre os quatro jogadores

*Tópico 52.*

Poderemos dividir responsabilidades.

- Um jogador administra o hospital.
- Outro desenvolve equipamentos médicos.
- Outro coordena a pesquisa farmacêutica.
- Outro investe na universidade e na formação profissional.

Ou todos poderão estudar medicina e trabalhar juntos.

Também poderemos construir uma instituição de saúde compartilhada.

Nenhum jogador será obrigado a seguir uma profissão específica.

### Valder Health Engine

*Tópico 52.*

**Valder Health Engine**

Motor de saúde, medicina e biotecnologia

Fisiologia

Doenças

Diagnóstico

Hospitais

Emergências

Cirurgia

Farmacologia

Biotecnologia

Próteses

Saúde mental

Saúde pública

Pesquisa médica

**Sistema de saúde persistente**

Organismos, profissionais, hospitais, pesquisas, tratamentos e instituições.

**A experiência que quero proporcionar**

Imagine começarmos sem qualquer estrutura médica própria.

Precisamos procurar atendimento em hospitais existentes.

Depois começamos a estudar, contratamos profissionais, abrimos uma pequena clínica e desenvolvemos equipamentos.

Nossa empresa cresce e construímos um hospital.

Décadas depois, temos uma rede de hospitais, uma universidade de medicina, laboratórios de biotecnologia e uma indústria farmacêutica.

Enquanto isso, os habitantes continuam vivendo suas vidas, nascendo, adoecendo, recuperando-se e envelhecendo.

A diretriz é que nossas instituições façam parte da história dessas pessoas.

**Uma observação importante:** as doenças, tratamentos e procedimentos terão fundamento científico, mas a simulação será uma representação de jogo, não um substituto de formação ou orientação médica real.

**Próxima: 53 — Política, governo, leis, eleições e administração pública**

A diretriz é que Valdéria tenha um sistema político completo.

- Prefeitos, governadores e presidentes.
- Câmaras legislativas e parlamentos.
- Partidos políticos.
- Eleições e campanhas.
- Leis e regulamentações.
- Tributos e arrecadação.
- Orçamentos públicos.
- Obras e infraestrutura.
- Segurança pública.
- Justiça e tribunais.
- Corrupção e investigações.
- Relações entre cidades e países.
- Diplomacia e conflitos políticos.

E principalmente: **quero que o governo continue funcionando mesmo quando não estivermos olhando.**

Poderemos ser empresários, cidadãos comuns, participar da política, fundar movimentos ou até disputar eleições.

Não quero que sejamos obrigatoriamente os donos do mundo. Quero que o mundo tenha suas próprias instituições, disputas e interesses.

## Organismo e vida cotidiana

### Alimentação e metabolismo

*Tópico 03.*

Cada alimento possuirá propriedades nutricionais individuais.

**Arroz, feijão e frango**

Refeição completa · 450 g

**620 kcal**

Proteínas: 45 g · Carboidratos: 83 g · Gorduras: 12 g, aproximadamente.

**Hambúrguer**

Lanche · 180 g

**480 kcal**

Prático, mas com composição nutricional diferente de uma refeição completa.

**Água**

250 ml

**0 kcal**

Contribui para a hidratação.

O personagem terá metabolismo, gasto energético, digestão e absorção nutricional simulados.

Trabalhar carregando móveis gastará mais energia do que programar sentado. Comer excessivamente ou manter uma alimentação insuficiente durante vários dias poderá alterar o peso e a condição física.

Também será possível desenvolver força e resistência física através de exercícios.

### Cozinha totalmente interativa

*Tópico 03.*

Assim como na montagem dos computadores, preparar alimentos será uma mecânica própria.

**Cozinha — Preparação de refeição**

**1. Separar ingredientes**

Retirar dos armários e da geladeira.

**2. Preparar**

Cortar, lavar ou temperar conforme o alimento.

**3. Cozinhar**

Controlar temperatura e tempo.

**4. Servir**

Distribuir as porções entre os amigos.

Os jogadores poderão criar suas próprias refeições combinando ingredientes, sem depender exclusivamente de receitas predeterminadas.

Os alimentos poderão queimar, ficar crus, estragar ou perder qualidade. A geladeira e o freezer dependerão da energia elétrica para conservar os produtos.

Panelas, pratos, copos e talheres existirão fisicamente no mundo e precisarão ser lavados após a utilização.

### Sono e cansaço

*Tópico 03.*

O sono influenciará diretamente o desempenho do personagem.

| Tempo acordado | Possíveis efeitos |
|--------|--------|
| 8 horas | Atividade normal |
| 16 horas | Cansaço leve |
| 24 horas | Dificuldade de concentração |
| 36 horas | Lentidão e erros frequentes |
| 48 horas ou mais | Exaustão e possíveis alterações perceptivas |

Esses tempos são referências para o balanceamento da simulação.

Um personagem cansado poderá cometer erros durante a programação, montagem de equipamentos e realização de experimentos.

Os quatro amigos poderão dormir em horários diferentes. Minha proposta é que o tempo só avance aceleradamente quando todos estiverem dormindo, para não prejudicar quem estiver realizando outras atividades.

### Higiene e necessidades fisiológicas

*Tópico 03.*

Proposta: funcionamento real dos banheiros e da infraestrutura doméstica.

O personagem poderá tomar banho, escovar os dentes, lavar as mãos, utilizar o vaso sanitário, trocar roupas e lavar suas roupas sujas.

A utilização desses equipamentos dependerá da disponibilidade de água e, quando necessário, de energia elétrica.

A falta de higiene poderá afetar o bem-estar, as relações sociais e aumentar determinados riscos de saúde.

### Temperatura corporal e ambiente

*Tópico 03.*

A temperatura será integrada à nossa malha estrutural.

Paredes, janelas, portas, isolamento térmico, exposição solar e equipamentos influenciarão a temperatura dos ambientes.

**Simulação térmica da casa**

Temperatura externa

**°C**

> **Intervalo:** 5 a 45

> **Incremento:** 1

Modelo térmico ilustrativo e simplificado. A simulação definitiva considerará materiais, potência, ventilação e passagem de tempo.

O ar-condicionado aumentará o consumo elétrico da casa. Uma janela aberta poderá reduzir sua eficiência. Roupas também influenciarão o conforto térmico dos personagens.

### Saúde mental e estresse

*Tópico 03.*

O estado psicológico poderá ser afetado por dificuldades financeiras, privação de sono, excesso de trabalho, isolamento, acontecimentos traumáticos e experiências sobrenaturais.

Atividades recreativas, descanso, convivência com os amigos e lazer poderão ajudar na recuperação.

Um detalhe narrativo interessante: um personagem extremamente cansado poderá perceber algo que os demais não perceberam. Os amigos terão que investigar se aquilo foi uma alteração de percepção ou um fenômeno sobrenatural efetivamente presente no mundo.

### Organismo humano simulado

*Tópico 22.*

Cada personagem possuirá sistemas biológicos interligados, que serão afetados pela alimentação, descanso, esforço físico, ambiente, doenças e hábitos.

Representação conceitual dos sistemas biológicos simulados pela Valder Engine.

O organismo não será simplesmente uma barra de vida de 0 a 100.

### Indicadores fisiológicos

*Tópico 22.*

| Indicador | Influências simuladas |
|--------|--------|
| Frequência cardíaca | Esforço, repouso e condições de saúde |
| Pressão arterial | Estado cardiovascular |
| Temperatura corporal | Ambiente e condições clínicas |
| Glicemia | Alimentação e metabolismo |
| Saturação de oxigênio | Funcionamento respiratório |
| Hidratação | Consumo e perda de líquidos |
| Massa muscular | Treinamento, alimentação e recuperação |
| Gordura corporal | Balanço energético |
| Imunidade | Condições gerais e exposição a doenças |
| Qualidade do sono | Recuperação física e mental |
| Fadiga muscular | Trabalho físico e exercícios |

Esses indicadores não ficarão permanentemente expostos no HUD. Precisaremos utilizar instrumentos adequados para conhecê-los.

### Academias e desenvolvimento físico

*Tópico 22.*

Também poderemos desenvolver fisicamente nossos personagens.

Teremos academias, exercícios funcionais, musculação, corrida, suplementos alimentares e acompanhamento nutricional.

As mudanças corporais também serão representadas visualmente nos personagens, conforme as possibilidades dos sprites.

### Sistema fisiológico dos personagens

*Tópico 36.*

Cada personagem terá um organismo simulado, com diferentes sistemas interligados.

**Valder Health — Painel fisiológico**

Personagem demonstrativo

**Sistema cardiovascular**

Batimentos e circulação

**Sistema respiratório**

Respiração e oxigenação

**Sistema nervoso**

Coordenação e percepção

**Sistema digestivo**

Digestão e nutrição

**Sistema muscular**

Força e movimentação

**Sistema imunológico**

Defesa do organismo

**Sistema ósseo**

Estrutura e fraturas

**Sistema tegumentar**

Pele e cicatrização

As condições de um sistema poderão afetar outros. Uma lesão, por exemplo, poderá comprometer a mobilidade e dificultar determinadas atividades.

### Alimentação, sono e qualidade de vida

*Tópico 36.*

A saúde estará conectada às atividades cotidianas.

**Sono**

Descanso, recuperação e fadiga.

**Alimentação**

Nutrição, hidratação e hábitos alimentares.

**Atividade física**

Condicionamento, força e resistência.

**Saúde mental**

Estresse, lazer, vínculos e equilíbrio emocional.

Personagens que trabalham excessivamente, dormem pouco e negligenciam a alimentação poderão apresentar consequências.

Também teremos hábitos saudáveis que proporcionarão benefícios duradouros.

### Necessidades fisiológicas

*Tópico 52.*

A saúde dependerá de diversos fatores cotidianos.

- Alimentação.
- Hidratação.
- Sono.
- Descanso.
- Atividade física.
- Temperatura.
- Higiene.
- Estresse.
- Exposição ambiental.
- Condições de trabalho.

Uma pessoa que trabalha excessivamente, dorme pouco e se alimenta mal poderá apresentar consequências progressivas.

Da mesma forma, uma rotina equilibrada poderá melhorar sua condição física e qualidade de vida.

### Saúde mental

*Tópico 52.*

Essa mecânica merece atenção especial.

Teremos saúde mental integrada à vida cotidiana.

Poderemos representar condições como ansiedade, depressão, estresse crônico, esgotamento, luto e dificuldades relacionadas a experiências traumáticas.

Os personagens poderão procurar psicólogos, psiquiatras e redes de apoio.

A saúde mental será influenciada por relacionamentos, trabalho, descanso, acontecimentos pessoais e condições sociais.

Não quero reduzir essas condições a uma simples barra de felicidade ou a uma cura instantânea.

Também quero respeitar a diversidade de crenças: acontecimentos espirituais da narrativa não serão automaticamente tratados como doenças, nem condições médicas serão automaticamente interpretadas como fenômenos espirituais.

## Condições, acidentes e evolução

### Doenças, acidentes e tratamentos

*Tópico 03.*

Aurora possuirá farmácias, clínicas, hospitais, médicos e serviços de emergência.

Dependendo da gravidade, o personagem poderá tratar um ferimento simples em casa ou precisar de atendimento médico.

Os tratamentos terão custos, tempo de recuperação e consequências para a rotina dos jogadores.

### Incapacitação e morte

*Tópico 03.*

Essa parte quero definir com você antes de aprovarmos a mecânica.

Existem três possibilidades:

| Modelo | Funcionamento |
|--------|--------|
| Casual | O personagem desmaia e reaparece no hospital. |
| Realista moderado | Hospitalização, custos médicos, sequelas temporárias e recuperação. |
| Realista extremo | Possibilidade de sequelas permanentes e morte definitiva. |

Eu prefiro o **realismo moderado**, porque mantém consequências importantes sem necessariamente destruir meses de progressão de um dos quatro amigos.

Mas quero saber até onde você pretende levar o realismo do AXIOMA, principalmente em relação à morte dos personagens. Ainda não considero essa mecânica aprovada.

### Sistema de doenças

*Tópico 03.*

As doenças terão causas, sintomas, período de incubação, evolução, tratamento e recuperação.

| Doença | Possíveis sintomas | Transmissível |
|--------|--------|--------|
| Resfriado | Coriza, espirros e indisposição | Sim |
| Gripe | Febre, dores musculares e cansaço | Sim |
| Pneumonia | Tosse, febre e dificuldade respiratória | Depende da causa |
| Gastroenterite | Náuseas, diarreia e desidratação | Depende da causa |
| Intoxicação alimentar | Vômitos e dores abdominais | Geralmente não |
| Rinite alérgica | Espirros e congestão | Não |
| Sinusite | Dor facial e congestão | Geralmente não |
| Enxaqueca | Dor de cabeça e sensibilidade à luz | Não |
| Dermatite | Irritação e coceira | Não |
| Anemia | Fraqueza e cansaço | Não |
| Insônia | Dificuldade para dormir | Não |
| Conjuntivite | Irritação ocular | Depende da causa |

Essa é uma lista inicial. Poderemos expandir o catálogo de doenças posteriormente.

### Contaminação entre personagens

*Tópico 03.*

Como os quatro amigos moram juntos, doenças contagiosas poderão se espalhar dentro da casa.

**Simulação de contaminação residencial**

**Myster**

Com gripe

Índice de exposição simulado

**/100**

Modelo conceitual de gameplay. Os valores não representam probabilidades médicas reais.

O contágio considerará proximidade, tempo de exposição, ventilação, higiene, características da doença e condição imunológica do personagem.

O frio, por exemplo, não criará uma gripe sozinho. Será necessário existir uma fonte de infecção no universo.

### Evolução das doenças

*Tópico 03.*

Uma doença não aparecerá instantaneamente como uma penalidade.

1. **Exposição**

   O personagem entra em contato com um agente infeccioso.
2. **Incubação**

   A doença começa a se desenvolver, possivelmente sem sintomas perceptíveis.
3. **Primeiros sintomas**

   O personagem começa a espirrar, tossir ou apresentar indisposição.
4. **Evolução**

   A condição poderá melhorar ou piorar conforme a doença e os cuidados recebidos.
5. **Recuperação**

   Os sintomas diminuem progressivamente até o restabelecimento da saúde.

### Incapacitação e recuperação

*Tópico 03.*

No modelo realista moderado, teremos:

| Acontecimento | Consequência |
|--------|--------|
| Ferimento leve | Dor e recuperação gradual |
| Fratura | Limitação temporária de movimento |
| Doença grave | Possível internação |
| Acidente elétrico grave | Atendimento emergencial |
| Perda de consciência | Incapacitação e necessidade de socorro |
| Condição crítica | Hospitalização e recuperação prolongada |
| Morte definitiva | Não haverá |

Os amigos poderão auxiliar uns aos outros, buscar medicamentos, preparar refeições, transportar um personagem incapacitado ou chamar uma ambulância.

### Sintomas visíveis na gameplay

*Tópico 03.*

Não quero que uma doença exista somente no painel de saúde. Ela deverá ser percebida durante o jogo.

O personagem poderá tossir, espirrar, caminhar mais devagar, apresentar animações de dor, sentir calafrios ou precisar interromper uma atividade para descansar.

Uma mão lesionada poderá dificultar a montagem de equipamentos. Uma enxaqueca poderá prejudicar a concentração. Uma gripe poderá reduzir a disposição para trabalhar.

**O organismo do personagem será mais um sistema vivo do AXIOMA**, integrado ao ambiente, à alimentação, ao trabalho e à convivência entre os quatro amigos.

Todos os tempos de recuperação serão balanceados para manter o realismo sem tornar a experiência frustrante.

### Doenças e diagnóstico

*Tópico 22.*

O jogo não informará automaticamente qual doença o personagem possui.

Poderemos apresentar sintomas como febre, tosse, náusea, dor, tontura, fraqueza e dificuldade respiratória. Para obter um diagnóstico, precisaremos de avaliação profissional e, quando necessário, exames.

Teremos doenças infecciosas, alergias, intoxicações, lesões, condições crônicas, deficiências nutricionais e outros problemas de saúde.

Cada condição terá seu próprio desenvolvimento, duração, fatores de risco e possibilidades de recuperação.

### Doenças e condições de saúde

*Tópico 36.*

Teremos diferentes categorias:

- Doenças infecciosas.
- Doenças respiratórias.
- Doenças cardiovasculares.
- Problemas digestivos.
- Condições dermatológicas.
- Lesões musculares.
- Fraturas e traumatismos.
- Condições neurológicas.
- Problemas relacionados ao sono.
- Condições psicológicas e emocionais.

Cada condição terá sintomas, evolução, fatores de risco, necessidade de acompanhamento e possibilidades de tratamento simuladas.

Não quero que todas as doenças sejam resolvidas com o mesmo medicamento.

### Sistema de doenças e condições de saúde

*Tópico 52.*

Os personagens poderão desenvolver diferentes condições.

Teremos doenças infecciosas, condições crônicas, alergias, problemas respiratórios, doenças cardiovasculares, problemas digestivos, condições musculoesqueléticas e outras enfermidades.

Também teremos acidentes, intoxicações fictícias, ferimentos e condições relacionadas ao envelhecimento.

Cada condição terá:

- Causas.
- Fatores de risco.
- Sintomas.
- Evolução.
- Possíveis complicações.
- Métodos de investigação.
- Tratamentos disponíveis.
- Prognóstico.

Os NPCs também estarão sujeitos a essas condições.

Uma cidade terá demandas de saúde diferentes dependendo da idade da população, condições ambientais, saneamento, alimentação e acesso aos serviços médicos.

### Lesões e traumatismos

*Tópico 52.*

A diretriz é que os ferimentos tenham consequências específicas.

Uma lesão na perna não deverá produzir os mesmos efeitos de uma lesão no braço.

Poderemos ter contusões, cortes, fraturas, queimaduras, entorses e outros traumatismos.

As lesões poderão exigir primeiros socorros, exames, imobilização, cirurgia, acompanhamento e reabilitação.

Um personagem com uma fratura poderá precisar de auxílio para caminhar e realizar atividades.

Não quero que todos os ferimentos desapareçam automaticamente após alguns minutos.

### Reabilitação e recuperação

*Tópico 52.*

Uma pessoa poderá precisar de acompanhamento depois de uma lesão, cirurgia ou doença.

Teremos fisioterapia, terapia ocupacional, reabilitação motora, recuperação funcional e acompanhamento.

A evolução dependerá da condição inicial, continuidade do tratamento e resposta individual.

Também poderemos construir clínicas especializadas em recuperação.

## Pesquisa, formação e rede de cuidados

### Farmácias e medicamentos

*Tópico 03.*

As farmácias terão medicamentos de fabricantes fictícios, preços, estoques e datas de validade.

Existirão termômetros, curativos, antissépticos, analgésicos, antitérmicos, antialérgicos e medicamentos sujeitos a prescrição médica.

O jogador poderá comprar medicamentos inadequados, apresentar efeitos adversos ou utilizar produtos vencidos. Essas consequências seguirão regras ficcionais balanceadas, sem transformar o jogo em um manual médico real.

### Saúde avançada, biomedicina e pesquisas biológicas

*Tópico 22.*

Já definimos as necessidades básicas dos personagens. Agora vamos aprofundar o funcionamento do organismo, da medicina e dos laboratórios biomédicos.

Essa área também será especialmente interessante para a Shiyori, considerando sua formação em Biomedicina.

### Microscopia interativa

*Tópico 22.*

**AXIOMA Microscope**

Visualização de uma amostra biológica simulada

- 100×
- 400×
- 1000×

**%**

> **Intervalo:** 0 a 100

Iluminação

**%**

> **Intervalo:** 0 a 100

Experimente alterar o foco, a iluminação e a ampliação. Mockup ilustrativo, sem finalidade diagnóstica.

A diretriz é que os instrumentos tenham interfaces e controles próprios. O jogador precisará aprender a operá-los, observar resultados e registrar suas conclusões.

### Medicamentos e farmácias

*Tópico 22.*

Os medicamentos terão princípios ativos, fabricantes, validade, condições de conservação, efeitos terapêuticos e possíveis efeitos adversos dentro da simulação.

Alguns dependerão de prescrição médica. Outros estarão disponíveis para compra direta.

Poderemos abrir farmácias, contratar farmacêuticos e, em uma fase avançada, estabelecer uma indústria farmacêutica dentro das regras ficcionais de Valdéria.

### Biomedicina e investigação paranormal

*Tópico 22.*

A AXIOMA poderá utilizar conhecimentos biomédicos para estudar possíveis efeitos fisiológicos associados aos fenômenos investigados.

Poderemos comparar registros cardíacos, temperatura corporal, atividade muscular, qualidade do sono e outras informações antes, durante e depois de determinados acontecimentos.

Entretanto, uma alteração fisiológica não será automaticamente considerada evidência espiritual.

A separação entre doenças convencionais e fenômenos sobrenaturais ficcionais continuará sendo fundamental.

### Profissões da saúde

*Tópico 36.*

**Medicina**

**Enfermagem**

**Odontologia**

**Farmácia**

**Fisioterapia**

**Psicologia**

**Nutrição**

**Biomedicina**

**Radiologia**

**Veterinária**

Os quatro jogadores poderão estudar qualquer uma dessas áreas. Não teremos classes profissionais obrigatórias.

Poderemos desenvolver uma carreira, trabalhar em instituições existentes ou abrir nosso próprio negócio.

### Formação acadêmica e especializações

*Tópico 36.*

Quero universidades, faculdades, cursos técnicos, laboratórios e centros de pesquisa.

O jogador poderá:

1. Ingressar em uma instituição.
2. Participar de aulas.
3. Estudar materiais didáticos.
4. Realizar avaliações.
5. Participar de atividades práticas supervisionadas.
6. Desenvolver competências.
7. Concluir sua formação.
8. Buscar especializações.

As habilidades serão demonstradas através de atividades e avaliações, não apenas por um certificado comprado.

### Farmácias e indústria farmacêutica

*Tópico 36.*

Poderemos:

- Abrir farmácias.
- Contratar farmacêuticos.
- Gerenciar estoque.
- Comprar medicamentos de fornecedores.
- Desenvolver pesquisas farmacêuticas.
- Construir laboratórios.
- Criar uma indústria farmacêutica fictícia.

Os medicamentos terão princípios ativos, indicações, contraindicações, conservação e efeitos adversos dentro do modelo simulado.

A produção e utilização serão representadas de forma abstrata e supervisionada, sem receitas farmacológicas reais.

### Economia da saúde

*Tópico 36.*

Os hospitais e clínicas serão empresas que precisarão ser administradas.

Teremos:

- Salários.
- Custos de energia.
- Manutenção dos equipamentos.
- Compra de materiais.
- Contratos com fornecedores.
- Convênios.
- Atendimento particular.
- Atendimento público.
- Seguros de saúde.
- Impostos.
- Investimentos e expansão.

A qualidade do atendimento influenciará a reputação e a sustentabilidade financeira.

### Farmacologia e indústria farmacêutica

*Tópico 52.*

A diretriz é que exista uma indústria farmacêutica completa.

Poderemos desenvolver empresas especializadas em:

- Pesquisa farmacêutica.
- Medicamentos genéricos.
- Medicamentos de referência.
- Vacinas.
- Produtos biológicos.
- Diagnósticos.
- Produtos hospitalares.
- Pesquisa de novas terapias.

Os medicamentos terão propriedades simuladas, indicações, limitações, efeitos adversos, contraindicações e condições de armazenamento.

A fabricação terá controle de qualidade, rastreabilidade e aprovação regulatória.

Não será possível comercializar qualquer produto experimental como se fosse um medicamento comprovadamente eficaz.

### Desenvolvimento de novos medicamentos

*Tópico 52.*

O processo de desenvolvimento farmacêutico será longo.

**Pesquisa farmacêutica**

1. **Pesquisa inicial**

   Identificação de uma necessidade médica e formulação de hipóteses.
2. **Investigação pré-clínica**

   Estudos experimentais e avaliação inicial de segurança.
3. **Ensaios clínicos**

   Investigação progressiva com participantes e supervisão ética.
4. **Avaliação regulatória**

   Análise dos resultados, segurança e eficácia.
5. **Produção e distribuição**

   Fabricação, controle de qualidade e comercialização autorizada.
6. **Farmacovigilância**

   Acompanhamento de resultados e possíveis efeitos adversos após a comercialização.

Poderemos fracassar em pesquisas, descobrir efeitos inesperados e precisar reformular um projeto.

Os detalhes farmacológicos serão simulados para o jogo, sem fornecer receitas ou instruções de fabricação de substâncias perigosas.

### Biotecnologia e engenharia genética

*Tópico 52.*

A biotecnologia terá uma ligação direta com a mecânica 50.

Poderemos pesquisar:

- Biologia molecular.
- Genética.
- Biologia celular.
- Bioinformática.
- Engenharia de tecidos.
- Diagnósticos moleculares.
- Biomateriais.
- Terapias biológicas.
- Medicina regenerativa.

Poderemos construir laboratórios, contratar pesquisadores e desenvolver tecnologias médicas.

As pesquisas envolvendo organismos e material genético terão regulamentação e limites éticos dentro do universo.

### Próteses, órteses e implantes

*Tópico 52.*

Quero uma integração muito forte com engenharia e eletrônica.

Poderemos desenvolver próteses mecânicas, dispositivos eletrônicos, órteses, implantes e equipamentos de assistência.

Uma prótese poderá possuir:

- Estrutura mecânica.
- Sensores.
- Atuadores.
- Sistemas de controle.
- Baterias.
- Software embarcado.
- Ajustes personalizados.

Poderemos fabricar próteses próprias e atender pacientes de diferentes cidades.

Também poderemos desenvolver equipamentos assistivos para melhorar mobilidade, comunicação e autonomia.

### Transplantes e medicina avançada

*Tópico 52.*

Em estágios tecnológicos mais avançados, teremos transplantes, bancos de tecidos, medicina regenerativa e terapias especializadas.

Esses sistemas exigirão infraestrutura, profissionais qualificados, compatibilidade, regulamentação e acompanhamento.

Não quero que sejam procedimentos instantâneos ou disponíveis em qualquer clínica.

A evolução tecnológica da medicina deverá acompanhar o restante da sociedade.

### Saúde pública e epidemiologia

*Tópico 52.*

Essa mecânica terá impacto em cidades inteiras.

Poderemos acompanhar indicadores de saúde da população:

- Mortalidade.
- Natalidade.
- Doenças transmissíveis.
- Cobertura vacinal.
- Saneamento.
- Acesso aos hospitais.
- Disponibilidade de profissionais.
- Qualidade da água.
- Segurança alimentar.

Poderão ocorrer surtos de doenças fictícias e situações de emergência sanitária.

As autoridades poderão implementar campanhas de prevenção, vacinação, monitoramento e assistência.

Nossas empresas poderão prestar serviços e desenvolver tecnologias para auxiliar essas iniciativas.

### Medicina veterinária

*Tópico 52.*

Não quero esquecer dos animais!

Teremos clínicas veterinárias, hospitais para animais, profissionais especializados e pesquisas em saúde animal.

Poderemos cuidar de animais domésticos, animais de fazenda e espécies silvestres.

Essa mecânica se conectará diretamente ao sistema de fauna, agricultura e ecossistemas.

Também poderemos fundar centros de reabilitação de animais selvagens.

## Atendimento, prontuário e diagnóstico

### Hospitais e atendimento médico

*Tópico 03.*

Os hospitais serão estabelecimentos físicos e funcionais dentro de Aurora.

O atendimento poderá envolver recepção, triagem, consulta, exames, diagnóstico, prescrição, internação e alta médica.

Também poderão existir planos de saúde contratáveis, individualmente ou futuramente pela AXIOMA para seus funcionários.

### Diagnóstico médico

*Tópico 03.*

O jogador perceberá somente os sintomas, sem receber uma notificação dizendo que está com gripe, pneumonia ou qualquer outra doença.

**Visão do jogador**

Temperatura: 38,5 °C

Dor de cabeça

Tosse frequente

Cansaço

Diagnóstico desconhecido

**Diagnóstico médico**

Consulta realizada

Sintomas avaliados

Exames realizados

Diagnóstico identificado

**Influenza**

**Funcionamento da consulta**

- O jogador deverá procurar uma clínica ou hospital.
- O médico perguntará sobre os sintomas.
- Poderá realizar avaliações físicas.
- Solicitará exames quando necessário.
- Alguns exames terão resultados imediatos, enquanto outros levarão horas ou dias.
- O médico poderá estabelecer uma suspeita inicial antes de confirmar o diagnóstico.
- Após o diagnóstico, poderá emitir uma receita médica.

**Equipamentos domésticos**

Os jogadores poderão adquirir equipamentos para monitorar a própria saúde, como termômetros, aparelhos de pressão, oxímetros, balanças e medidores de glicose.

Porém, esses equipamentos fornecerão **medições, não diagnósticos automáticos**.

Também será possível ficar doente e se recuperar naturalmente sem nunca descobrir qual era a doença.

**Prontuário médico**

Cada personagem possuirá um histórico médico persistente, contendo consultas, doenças diagnosticadas, exames, alergias conhecidas, prescrições, vacinação e internações.

Essas informações poderão ser consultadas posteriormente.

### Serviços de emergência

*Tópico 21.*

Os serviços terão bases físicas, veículos, funcionários e capacidade limitada de atendimento.

Uma ambulância precisará realmente sair de sua base e percorrer as estradas até chegar ao personagem.

Em uma fazenda isolada, o socorro poderá demorar consideravelmente mais.

### Equipamentos médicos funcionais

*Tópico 22.*

Esses equipamentos poderão ser adquiridos, utilizados, estudados, reparados e, futuramente, desenvolvidos pela AXIOMA.

### Hospitais e clínicas funcionais

*Tópico 22.*

Planta conceitual de uma clínica. Hospitais maiores poderão possuir vários pavimentos e setores especializados.

Precisaremos realizar cadastro, aguardar atendimento, passar pela triagem, conversar com profissionais e receber os resultados dos exames.

Também haverá hospitais públicos, clínicas particulares, planos de saúde, farmácias e laboratórios independentes.

### Exames laboratoriais

*Tópico 22.*

**Valder Diagnósticos**

Laudo laboratorial fictício

Paciente: Myster · Exemplo de exame

| Exame | Resultado |
|--------|--------|

A interpretação dependerá do profissional, dos sintomas, do contexto clínico e dos valores de referência aplicáveis. Dados inteiramente fictícios.

Os resultados poderão ser impressos, armazenados no prontuário, enviados digitalmente e utilizados em pesquisas autorizadas.

### Laboratório biomédico próprio

*Tópico 22.*

Poderemos construir um laboratório da AXIOMA para realizar análises biológicas e pesquisas.

As amostras terão identificação, origem, condições de armazenamento, validade e possibilidade de contaminação.

Os procedimentos serão simulados com abstrações adequadas à segurança, sem transformar o jogo em um manual de manipulação de agentes biológicos perigosos.

### Tecnologia médica desenvolvida pela AXIOMA

*Tópico 22.*

Futuramente, poderemos desenvolver relógios inteligentes, monitores cardíacos, equipamentos laboratoriais, próteses robóticas, sistemas de monitoramento remoto, softwares hospitalares e inteligência artificial especializada em análise biomédica.

Também poderemos fundar clínicas, hospitais, laboratórios e centros de pesquisa próprios, contratando profissionais NPCs habilitados.

**Quero que a Biomedicina seja uma área tão jogável quanto a programação.** Que a Shiyori possa realizar suas próprias pesquisas, montar seu laboratório, desenvolver projetos científicos e solicitar que nós fabriquemos instrumentos específicos para seus experimentos.

Tudo integrado, com possibilidade de aprender essas atividades dentro do próprio jogo.

### Sistema de saúde, medicina, hospitais e desenvolvimento científico

*Tópico 36.*

Proposta: que a saúde seja um sistema vivo, no qual jogadores e NPCs possam adoecer, sofrer acidentes, procurar atendimento, estudar medicina e até construir instituições de saúde.

Não será simplesmente uma barra de vida que diminui e recuperamos com um botão.

### Acidentes e emergências

*Tópico 36.*

O mundo poderá gerar situações inesperadas:

- Acidentes de trânsito.
- Acidentes de trabalho.
- Quedas.
- Queimaduras.
- Lesões durante atividades físicas.
- Acidentes domésticos.
- Emergências médicas.

Teremos serviços de emergência, ambulâncias, hospitais e profissionais preparados para atender os personagens.

O atendimento emergencial terá prioridade contextual, sem transformar situações graves em minijogos simplistas.

### Hospitais e clínicas

*Tópico 36.*

Teremos hospitais públicos, particulares, clínicas especializadas, laboratórios e unidades de pronto atendimento.

Cada estabelecimento terá:

- Funcionários.
- Equipamentos.
- Leitos.
- Estoques.
- Especialidades.
- Capacidade de atendimento.
- Custos operacionais.
- Horários.
- Reputação.
- Administração financeira.

NPCs poderão trabalhar nessas instituições e tomar decisões operacionais.

### Construção do nosso próprio hospital

*Tópico 36.*

Aqui entra a liberdade empresarial que definimos anteriormente.

Poderemos comprar um terreno, contratar arquitetos, construtoras e engenheiros ou realizar parte da construção por conta própria.

Um hospital poderá possuir diversos andares e setores especializados.

Exemplo de setores:

| Setor | Função |
|--------|--------|
| Recepção | Atendimento inicial |
| Triagem | Avaliação inicial |
| Consultórios | Consultas |
| Laboratório | Análises clínicas |
| Radiologia | Exames de imagem |
| Internação | Acompanhamento |
| Centro cirúrgico | Procedimentos especializados |
| UTI | Cuidados intensivos |
| Farmácia | Gestão de medicamentos |
| Administração | Gestão hospitalar |

A expansão será gradual e dependerá de licenças, recursos, profissionais e equipamentos.

### Equipamentos médicos

*Tópico 36.*

**Ultrassom**

**Eletrocardiógrafo**

**Microscópio**

**Ventilador mecânico**

**Tomógrafo**

**Ressonância magnética**

E aqui teremos uma integração interessante: poderemos desenvolver equipamentos médicos próprios, fabricar carcaças, placas eletrônicas, sensores e softwares de controle, seguindo os requisitos de segurança e certificação simulados pelo jogo.

### Exames e diagnósticos

*Tópico 36.*

Os exames serão atividades interativas.

Poderemos solicitar exames, coletar amostras, acompanhar resultados, comparar parâmetros e interpretar informações.

O diagnóstico será construído considerando sintomas, histórico, exames e avaliação profissional.

Não será possível descobrir qualquer doença simplesmente clicando em um paciente.

### Sistema de prontuários

*Tópico 36.*

Cada NPC e jogador terá um histórico médico persistente.

**Valder Medical Records**

Prontuário demonstrativo

Histórico clínico

Alergias registradas

Consultas realizadas

Exames anteriores

Medicamentos prescritos

Internações

Acompanhamento

O acesso será controlado por permissões e consentimento dos personagens, conforme as regras do jogo.

### Medicina, saúde, hospitais, biotecnologia e evolução médica

*Tópico 52.*

A diretriz é que a saúde seja um sistema realmente vivo.

Não quero simplesmente uma barra de vida que diminui quando recebemos dano e aumenta quando utilizamos um item.

A diretriz é que existam hospitais, médicos, enfermeiros, pesquisadores, laboratórios, tratamentos, cirurgias, especializações e instituições de saúde funcionando mesmo quando não estivermos presentes.

E quero que possamos aprender medicina dentro do jogo, desenvolver tecnologias e construir nossas próprias instituições.

### Sistema de diagnóstico médico

*Tópico 52.*

O diagnóstico será uma atividade profissional e interativa.

O médico precisará investigar o paciente, conversar sobre sintomas, avaliar sinais clínicos, solicitar exames e interpretar resultados.

Poderemos utilizar:

- Anamnese.
- Exame físico.
- Exames laboratoriais.
- Radiografias.
- Ultrassonografia.
- Tomografia.
- Ressonância magnética.
- Eletrocardiograma.
- Exames especializados.

Os resultados poderão apresentar incertezas e exigir investigação complementar.

Um diagnóstico incorreto poderá resultar em tratamento inadequado.

O sistema não revelará automaticamente a doença assim que um paciente apresentar determinado sintoma.

### Profissões e especializações médicas

*Tópico 52.*

Quero uma variedade enorme de profissões na área da saúde.

| Profissão | Atuação |
|--------|--------|
| Médico clínico | Atendimento geral |
| Cardiologista | Sistema cardiovascular |
| Neurologista | Sistema nervoso |
| Cirurgião | Procedimentos cirúrgicos |
| Pediatra | Saúde infantil |
| Psiquiatra | Saúde mental |
| Psicólogo | Atendimento psicológico |
| Enfermeiro | Assistência e cuidados |
| Fisioterapeuta | Reabilitação |
| Farmacêutico | Medicamentos |
| Biomédico | Diagnósticos laboratoriais |
| Radiologista | Diagnóstico por imagem |
| Nutricionista | Nutrição |
| Dentista | Saúde bucal |
| Veterinário | Saúde animal |
| Pesquisador biomédico | Pesquisa científica |

Cada profissional terá formação, experiência, especialidades, competências e histórico profissional.

Poderemos estudar essas profissões, frequentar universidades, realizar estágios e construir uma carreira.

### Universidades e formação médica

*Tópico 52.*

Poderemos ingressar em universidades e estudar diferentes áreas da medicina.

O sistema educacional terá:

- Aulas teóricas.
- Laboratórios.
- Estudos de anatomia.
- Simulações clínicas.
- Avaliações.
- Estágios supervisionados.
- Residências.
- Especializações.
- Pesquisa acadêmica.

Também poderemos fundar uma universidade e criar nossos próprios cursos.

A diretriz é que existam professores com personalidades, métodos de ensino e especialidades diferentes.

Poderemos aprender com referências brasileiras da medicina e da ciência, como Oswaldo Cruz, Carlos Chagas, Vital Brazil, Nise da Silveira e pesquisadores contemporâneos, por meio de conteúdos históricos, publicações e personagens educacionais devidamente contextualizados.

### Construção e administração de hospitais

*Tópico 52.*

Poderemos comprar terrenos, adquirir edifícios, contratar construtoras e desenvolver hospitais.

Não serão edifícios decorativos.

Cada hospital terá instalações funcionais:

- Recepção.
- Triagem.
- Consultórios.
- Emergência.
- Internação.
- Centro cirúrgico.
- UTI.
- Laboratórios.
- Diagnóstico por imagem.
- Farmácia.
- Maternidade.
- Pediatria.
- Reabilitação.
- Administração.
- Almoxarifado.

Poderemos construir hospitais de diferentes tamanhos e especialidades.

Também poderemos começar com uma pequena clínica e expandir gradualmente.

### Funcionamento autônomo dos hospitais

*Tópico 52.*

A diretriz é que os hospitais funcionem mesmo quando não estivermos presentes.

Um hospital precisará administrar:

- Escalas de funcionários.
- Leitos disponíveis.
- Equipamentos.
- Estoque de medicamentos.
- Materiais médicos.
- Manutenção.
- Atendimento.
- Orçamento.
- Contratos.
- Qualidade assistencial.

Os pacientes terão necessidades distintas e serão encaminhados de acordo com a estrutura disponível.

Um hospital sem profissionais suficientes poderá apresentar filas e atrasos.

Uma instituição bem administrada poderá ganhar reputação e atrair profissionais.

### Atendimento de emergência e ambulâncias

*Tópico 52.*

Teremos serviços de emergência com ambulâncias, equipes de atendimento e centrais de despacho.

Poderemos construir empresas de atendimento pré-hospitalar, contratar equipes e prestar serviços para hospitais e municípios.

As emergências serão influenciadas pela distância, trânsito, disponibilidade de equipes e condições das vias.

Os quatro jogadores também poderão precisar de atendimento emergencial.

A diretriz é que exista uma diferença entre uma emergência simples, uma situação que exige atendimento especializado e uma ocorrência que demanda transporte hospitalar.

### Cirurgias e procedimentos médicos

*Tópico 52.*

As cirurgias serão atividades complexas, com etapas próprias.

Teremos preparação do paciente, avaliação pré-operatória, equipe cirúrgica, anestesia, equipamentos, monitoramento, procedimento e recuperação.

O resultado dependerá das condições do paciente, da estrutura disponível, da equipe e das circunstâncias.

Não quero transformar tudo em um minigame de apertar botões.

O jogador poderá atuar em diferentes funções, conforme sua formação, com simulações apropriadas e sem transformar o jogo em um manual de procedimentos reais.

### Laboratórios clínicos

*Tópico 52.*

Poderemos construir laboratórios especializados em análises clínicas.

Os equipamentos permitirão analisar amostras, identificar alterações e produzir laudos.

Teremos diferentes especialidades laboratoriais, controle de qualidade, calibração, armazenamento de amostras e rastreabilidade.

Também poderemos desenvolver equipamentos próprios e comercializá-los para hospitais de outras cidades.

### Seguro de saúde e economia médica

*Tópico 52.*

Teremos diferentes modelos de financiamento da assistência.

| Modalidade | Funcionamento |
|--------|--------|
| Atendimento público | Financiamento governamental |
| Atendimento particular | Pagamento direto |
| Plano de saúde | Cobertura contratual |
| Seguro empresarial | Benefícios aos funcionários |
| Instituição filantrópica | Atendimento subsidiado |
| Pesquisa financiada | Recursos destinados a estudos |

Poderemos fundar operadoras de planos de saúde, hospitais particulares e instituições beneficentes.

Os contratos terão coberturas, limites, mensalidades, obrigações e regras de atendimento.

### Prontuário eletrônico e histórico médico

*Tópico 52.*

**Valder Health**

Sistema eletrônico de saúde · Mockup

**Paciente:** Rafael Monteiro

Tipo sanguíneo
**O+**

Cadastro
**Ativo**

**Histórico**

- Consultas anteriores.
- Exames realizados.
- Alergias registradas.
- Condições conhecidas.
- Tratamentos anteriores.
- Vacinação.
- Procedimentos.

  Acesso controlado por autorização.

  Paciente e informações fictícios.

O prontuário será persistente.

Profissionais autorizados poderão consultar informações relevantes, enquanto dados privados permanecerão protegidos.

Também poderemos desenvolver nosso próprio sistema hospitalar, integrando agendamento, exames, faturamento, estoque e atendimento.

### Funcionários e inteligência médica autônoma

*Tópico 52.*

Os profissionais de saúde serão NPCs com formação, especialização, experiência e personalidade.

Um médico poderá desenvolver uma carreira dentro de nosso hospital.

Um pesquisador poderá propor novos estudos.

Um enfermeiro poderá identificar problemas operacionais.

Um diretor hospitalar poderá solicitar investimentos.

Os pacientes também terão histórias e condições persistentes.

A simulação detalhada será aplicada aos personagens próximos e aos casos relevantes, enquanto a população distante utilizará processamento agregado e adaptativo.

### Conquistas médicas

*Tópico 52.*

**Primeiros cuidados**
Conclua sua primeira atividade de primeiros socorros.

**Doutor**
Conclua uma formação médica.

**Saúde para todos**
Construa uma clínica funcional.

**Hospital de referência**
Administre um hospital de alta complexidade.

**Pesquisador biomédico**
Conclua uma pesquisa médica validada.

**Indústria farmacêutica**
Desenvolva um medicamento aprovado no universo do jogo.

**Engenharia humana**
Desenvolva uma prótese funcional.

**Biotecnologia**
Estabeleça um laboratório biotecnológico.

**Salvando vidas**
Ajude a solucionar uma emergência sanitária.

**????????**
Conquista secreta.

**????????**
Conquista secreta.
