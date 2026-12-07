# Bíblia de arte — AXIOMA 2D

**Status:** Fase 00 — somente planejamento. Aprovado para planejamento em 07/12/2026. Esta edição não autoriza implementação, instalações ou produção de sprites em escala.
**Responsável:** VISION (frente ARTE). **Arquivo:** `docs/ART_BIBLE.md`. **Data:** 07/12/2026.
**Fonte:** AXIOMA_PROMPT_MESTRE.md (03/12/2026), consolidada para a edição navegador em 07/12/2026; `docs/PLANO-FASE-00.md`; conversa com a CEO no Dot (07/12/2026). Requisitos não equivalem a implementação. Em conflitos, DECISIONS.md e as decisões mais recentes do proprietário prevalecem.

## 1. Inventário de referências

A referência principal (R-01) é a única que define a direção visual. As externas (R-02–R-05) são complementares e não substituem a principal. As históricas (R-06) só valem quando compatíveis com a direção ortogonal aprovada em 07/12/2026.

### R-01 — Imagem original (referência principal, aprovada)

- **O que mostra:** rua de Aurora (Centro Velho), sede térreo e andar superior (Fase 1: Fundação), variações dia/entardecer/noite/chuva e contexto narrativo inicial.
- **Origem:** arquivo "Imagem original", enviado pelo proprietário (Myster) no chat "Saudação inicial", logo após a correção de perspectiva ("não é 2.5d, é 2d, a rua sobe reta, não tem profundidade"). Aprovada por ele em 07/12/2026. Localizada pelo Muse em 07/12/2026.
- **Status:** LOCALIZADA. **Permissão de publicação: PENDENTE do proprietário.**
- **Direitos:** a imagem é do proprietário/projeto. NÃO foi publicada e fica FORA do Git público até o Elias liberar. Não publicar, não incorporar ao repositório público e não distribuir sem a permissão dele.
- **Uso:** referência de arte principal — define atmosfera, escala visual, riqueza de detalhe, personagens e acabamento. Não precisa ser reproduzida pixel por pixel e não contém assets prontos para uso como sprites. A imagem da sede é referência de arte, não planta da casa inicial. Números do conceito (por exemplo, "Recursos Iniciais: 2.000") são texto de conceito e não definem a economia do jogo.

### R-02 — Pokémon Fire Red (imagem externa, web)

- **Origem:** imagem da web, localizada no chat de direção visual.
- **Status:** COMPLEMENTAR. **Não é asset.** Sem licença para incorporação.
- **Uso:** estudo de estilo apenas (leitura de mapa top-down, clareza de tiles). Não copiar sprites e não incorporar ao jogo.

### R-03 — Eastward (imagem externa, web)

- **Origem:** imagem da web, localizada no chat de direção visual.
- **Status:** COMPLEMENTAR. **Não é asset.** Sem licença para incorporação.
- **Uso:** estudo de estilo apenas (acabamento de pixel art premium, iluminação). Não copiar sprites e não incorporar ao jogo.

### R-04 — Sprite sheet de personagens (imagem externa, web)

- **Origem:** imagem da web, localizada no chat de direção visual.
- **Status:** COMPLEMENTAR. **Não é asset.** Sem licença para incorporação.
- **Uso:** estudo de proporções e animação de sprites apenas. Não copiar, não recortar e não incorporar ao jogo.

### R-05 — Sprite sheets de objetos (imagem externa, web)

- **Origem:** imagem da web, localizada no chat de direção visual.
- **Status:** COMPLEMENTAR. **Não é asset.** Sem licença para incorporação.
- **Uso:** estudo de objetos e densidade de detalhe apenas. Não copiar, não recortar e não incorporar ao jogo.

### R-06 — Referências históricas (03/12/2026, AXIOMA_PROMPT_MESTRE.md)

- **O que são:** gameplay principal, Cidade de Aurora, sede de investigação, inventário e equipamentos, laboratório de pesquisa, bancada eletrônica, computador ValderOS, modo de construção, visualização de conhecimentos, análise de evidências, mundo espiritual.
- **Origem:** prompt mestre de 03/12/2026.
- **Status:** HISTÓRICO — imagens ainda não anexadas nesta edição. Só podem ser utilizadas quando compatíveis com a direção ortogonal aprovada em 07/12/2026. Não misturar estilos incompatíveis.
- **Uso:** contexto histórico; não são a referência principal.

### Regras do inventário

- Nenhuma imagem externa será incorporada como asset sem licença. Produzir assets originais ou licenciados e registrar origem e licença de cada asset.
- Não publicar localizações secretas (o mistério da Casa Hollow não será publicado). Segredos da campanha e credenciais ficam fora do repo público e do cliente.
- Não inventar arquivo de referência: a referência final ainda precisa ser anexada e registrada; o arquivo da R-01 está localizado no chat, não no repositório, e não foi anexado aqui por falta da permissão de publicação.

## 2. Ficha de critérios

A ficha é o critério de aceitação visual. Cada item traz o requisito e como verificar. Sem captura real do executável não há aprovação.

### 2.1 Rua (exterior, Aurora)

- Ruas retas no grid ortogonal; sem ponto de fuga, sem perspectiva 2.5D, sem isometria.
- Fachadas detalhadas, calçadas, postes, vitrines, árvores, tráfego e NPCs; leitura clara dos personagens sobre o cenário.
- Reflexos de chuva e iluminação de janelas coexistem com leitura clara; não gerar cenários vazios ou repetitivos sem propósito.
- Verificação: captura real do executável (dia e noite); comparar com R-01; conferir escala e densidade de detalhe.

### 2.2 Interior

- Mobiliário, quadros, computadores, cabos, equipamentos e circulação coerente; portas e janelas com proporções consistentes com os personagens.
- Ordenação por Y apenas para oclusão; camadas de telhados e interiores reveladas por contexto; interiores navegáveis com geometria consistente.
- Uma sala inteira como fundo estático NÃO substitui objetos reais. Cada objeto é um objeto real, com colisor e interação.
- A sede evolui visualmente conforme os jogadores constroem e compram objetos reais.
- Verificação: captura real do executável (interior e exterior); percorrer o interior e confirmar circulação, portas e colisores.

### 2.3 Sprites

- Quatro protagonistas reconhecíveis, com silhuetas legíveis, rostos, cabelos, roupas, mochilas, lanternas e equipamentos visíveis.
- Animações direcionais para andar, correr, agachar, carregar, interagir e usar ferramentas; expandir conforme o design.
- Não usar retângulos e círculos como personagens, objetos ou construções finais. Sprites provisórios de depuração são aceitáveis se identificados, mas não como entrega artística final.
- Proporções consistentes entre personagens, portas, casas, veículos e mobiliário.
- **Hipóteses (não aprovadas):** grid lógico de 32 px; sprites humanos de aproximadamente 32×48 a 48×64 px. A escala final segue a referência principal aprovada (R-01), não essas medidas se houver conflito.
- Verificação: sprite animado em captura real; comparar proporções com portas e mobiliário; confirmar legibilidade à distância de jogo.

### 2.4 Escala

- Proporções consistentes em todo o mundo; a escala final segue R-01.
- Grid e sprites são hipóteses (ver §2.3); a régua de produção da Fase 01 só fecha com a referência principal confirmada.
- Verificação: cenas comparativas com os quatro personagens, um veículo e uma porta na mesma captura; medir em pixels.

### 2.5 Leitura de dia e à noite

- Áreas diurnas legíveis e acolhedoras; à noite podem tornar-se ameaçadoras, sem aplicar a mesma paleta escura a todo o jogo.
- Personagens e objetos interativos permanecem legíveis à noite; sombras frias, pontos de luz quentes; luz de celular/lanterna realmente revela áreas.
- Iluminação dinâmica: lanternas direcionais, luz ambiente, sombras de obstáculos, luzes de veículos, lâmpadas e manifestações; efeitos sobrenaturais em tons violeta, azul e ciano quando coerentes.
- Clima e horário influenciam o ambiente (chuva, neblina, vento, partículas); reflexos e distorções respondem ao estado da simulação, não são enfeites sem causa.
- Acessibilidade: brilho, contraste, redução de flashes, tremor, partículas, daltonismo e escalonamento de UI.
- Verificação: capturas comparativas dia/noite do mesmo local; confirmar legibilidade de personagens, portas e objetos interativos em ambas.

### 2.6 Técnica (renderização)

- Pixel art moderno e detalhado, com contornos seletivos, texturas artesanais, paleta controlada e animações suaves.
- Preservar nitidez dos pixels (nearest-neighbor, pixel snapping quando apropriado); não usar blur generalizado ou escalonamento inconsistente.
- Câmera top-down, movimento suave, zoom configurável, ordenação por Y.
- Verificação: captura em resolução real; ampliar e confirmar nitidez dos pixels; sem blur.

## 3. Direção artística oficial — requisito de aceitação

**A referência ortogonal aprovada em 07/12/2026 é prioritária.** As referências de 03/12 são históricas e só podem ser utilizadas quando compatíveis. Não misture estilos incompatíveis. Não transforme o jogo em 3D, isométrico, RPG Maker genérico, pixel art de 8 bits simplória, desenho vetorial, dashboard comercial ou interface de site. Use projeção top-down ortogonal 2D com ruas retas, sem ponto de fuga, perspectiva 2.5D ou projeção isométrica; ordenação por Y apenas para oclusão. A imagem conceitual define atmosfera, escala visual, riqueza de detalhe, personagens e acabamento; não precisa ser reproduzida pixel por pixel e não contém assets prontos para uso como sprites.

A tela deve parecer um jogo completo: cenário rico, quatro personagens reconhecíveis com equipamentos, vegetação, arquitetura, objetos e fontes de luz coerentes. Referência de clima: residência antiga à noite, van de investigação, lanternas iluminando entrada, sombras frias e luz quente.

## 4. HUD e interfaces (regras derivadas da folha oficial)

Não existe imagem aprovada específica para cada tela abaixo; projetar estas interfaces derivando a identidade visual da folha oficial. Não tratar como autorização para mudar o estilo.

- **HUD:** retratos pequenos e estados dos quatro amigos no canto superior esquerdo; minimapa opcional no superior direito; contrato ativo discreto; barra rápida numerada na parte inferior; data, hora, temperatura e localização no canto inferior; atalhos para inventário, equipe, registros e configurações. Mostrar apenas informação que o personagem conhece. Permitir esconder ou reduzir HUD e remapear teclas. Não expor automaticamente atributos ocultos de entidades, soluções ou ameaças. Usar instrumentos, celular, relógio e computadores como interfaces diegéticas sempre que fizer sentido.
- **Estética de menus:** grafite/azul-carvão, superfícies discretas, divisórias finas, tipografia legível, ícones pixel art coerentes, acentos âmbar para seleção e ciano/violeta para contexto científico/espiritual. Evitar cards gigantes, gradientes genéricos e excesso de barras. Texto e números legíveis em PT-BR; usar tipografia licenciada. As interfaces devem responder a teclado, mouse, foco e navegação por controle quando implementada; respeitar resolução e escala.
- **Menu principal:** não está desenhado na imagem aprovada. Criar sua composição usando exatamente a mesma direção gráfica, sem introduzir outro estilo. Proposta: cena animada de uma rua de Valdéria à noite ou sede vista de cima; título AXIOMA com o símbolo de mira sutil da imagem; menu vertical discreto e integrado à composição. Não mostrar elementos narrativos secretos.
- **Lobby:** quatro posições de jogadores, retratos, personalização de personagem, nome, estado pronto, ping e conexão. Permitir continuar com menos de quatro conforme regras do anfitrião, sem NPCs fingindo ser humanos. Host pode iniciar e gerenciar permissões. Reconexão ao universo existente.
- **Demais interfaces** (celular, contratos, mapa, central de monitoramento, empresa, medicina, espiritualidade, comércio, diálogo, morte e recuperação, retorno ao universo, editor e depuração): seguem a mesma identidade visual; cada uma mostra apenas o que o jogador conhece ou o que o sistema real registrou. Não mostrar conceitos secretos que ainda não foram descobertos. Detalhes de comportamento estão em GAME_DESIGN.md e no prompt mestre; não são autorização para mudar o estilo.

## 5. Pipeline de arte e verificação

- Criar guia de paleta, proporções, sprites, tilesets, animações, materiais e iluminação a partir da folha aprovada. Produzir assets originais ou licenciados; registrar origem e licença. Não copiar sprites proprietários de outros jogos. Não embutir a imagem conceitual como cenário estático ou usar recortes de HUD como interface jogável. Gerar atlas, metadados, animações, colisores e camadas.
- Cada ativo precisa de ID, versão, arquivo de origem, licença, dimensões, pivô, hitbox, estados, direções, quadros, timing, atlas e origem verificáveis quando aplicável.
- Para cada marco visual, produzir capturas reais do executável, inclusive dia/noite, interior/exterior, inventário, quatro clientes, menus e iluminação. Comparar com a folha aprovada. Verificar consistência de escala, densidade de detalhes, nitidez, legibilidade, contraste e desempenho. Nenhuma tela conceitual é evidência de implementação. Sem prova de pixels reais não há aprovação.
- Revisão de analista, SENTINEL no ativo, integração, SENTINEL no navegador. Uma sala inteira como fundo estático não substitui objetos reais. Produzir cenas comparativas dia/noite, interior/exterior, movimento e interação.
- Se não houver ferramenta de geração visual, criar assets próprios possíveis e indicar limitações reais, sem alegar equivalência à referência.
- Produção visual: ART DIRECTION define escala, paleta, proporções, iluminação e guia de estilo; ENVIRONMENT ART produz tilesets, fachadas, interiores, natureza e objetos separados; CHARACTER ART produz quatro protagonistas, NPCs, entidades e vestuário; ANIMATION & VFX produz atlas animados, efeitos e luzes; INTERFACE e AUDIO complementam a experiência.

## 6. Hipóteses registradas (não aprovadas)

- Grid lógico de 32 px.
- Sprites humanos de aproximadamente 32×48 a 48×64 px.
- A escala final segue a referência principal aprovada (R-01); em conflito, R-01 prevalece sobre as hipóteses.
- Nada nesta seção é regra aprovada. A régua de produção da Fase 01 só fecha com a referência principal confirmada.

## 7. Pendências

- **P-ART-01:** permissão de publicação da R-01 (proprietário). Sem ela, a imagem fica fora do Git público. Não trava o planejamento; trava a régua de produção da Fase 01.
- **P-ART-02:** planta exata da casa alugada em Aurora (não decidida). A imagem da sede (R-01) é referência de arte, não planta.
- **P-ART-03:** escala do mapa (não decidida).
- **P-ART-04:** imagens históricas R-06 ainda não anexadas nesta edição; confirmar quais serão anexadas e se são compatíveis com a direção ortogonal.
- **P-ART-05:** licenças das imagens externas R-02–R-05 — não são assets; se algum dia forem usadas, registrar a licença antes.
- **P-ART-06:** capital inicial e kit (não decididos) — números do conceito não definem a economia do jogo.
