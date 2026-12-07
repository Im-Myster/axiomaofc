# Bíblia de arte — AXIOMA ART STUDIO

**AXIOMA 2D • Fundação documental • 07/12/2026**

Fonte: AXIOMA_PROMPT_MESTRE.md (03/12/2026), consolidada para a edição navegador em 07/12/2026. Requisitos não equivalem a implementação. Em conflitos, DECISIONS.md e as decisões mais recentes do proprietário prevalecem.

## 3. Direção artística oficial — requisito de aceitação

**A referência ortogonal aprovada em 07/12/2026 é prioritária.** As referências de 03/12 são históricas e só podem ser utilizadas quando compatíveis. Não misture estilos incompatíveis. Não transforme o jogo em 3D, isométrico, RPG Maker genérico, pixel art de 8 bits simplória, desenho vetorial, dashboard comercial ou interface de site. Use projeção top-down ortogonal 2D com ruas retas, sem ponto de fuga, perspectiva 2.5D ou projeção isométrica; ordenação por Y apenas para oclusão. A imagem conceitual define atmosfera, escala visual, riqueza de detalhe, personagens e acabamento; não precisa ser reproduzida pixel por pixel e não contém assets prontos para uso como sprites.

**Referência histórica: Gameplay principal aprovado — imagem ainda não anexada nesta edição.**
### 3.1 Gameplay e gráficos

A tela deve parecer um jogo completo: cenário rico, quatro personagens reconhecíveis com equipamentos, vegetação, arquitetura, objetos e fontes de luz coerentes. Referência: residência antiga à noite, van de investigação, lanternas iluminando entrada, sombras frias e luz quente. Não usar retângulos e círculos como personagens, objetos ou construções finais. Sprites provisórios de depuração são aceitáveis se identificados, mas não como entrega artística final.

- Pixel art moderno, detalhado, com contornos seletivos, texturas artesanais, paleta controlada e animações suaves. Preservar nitidez dos pixels (nearest-neighbor, pixel snapping quando apropriado); não usar blur generalizado ou escalonamento inconsistente.
- Câmera top-down, movimento suave, zoom configurável, ordenação por Y, camadas de telhados e interiores reveladas por contexto; vários andares e subterrâneos.
- Proporções consistentes de personagens, portas, casas, veículos e mobiliário. Personagens com silhuetas legíveis, rostos, cabelos, roupas, mochilas, lanternas e equipamentos visíveis. Animações direcionais para andar, correr, agachar, carregar, interagir, usar ferramentas e lutar; expandir com nadar, rastejar, dormir e atividades cotidianas.
- Iluminação dinâmica acelerada por GPU: lanternas direcionais, luz ambiente, sombras de obstáculos, luzes de veículos, lâmpadas e manifestações. Sombras frias, pontos de luz quentes, efeitos sobrenaturais em tons violeta, azul e ciano quando coerentes.
- Clima e horário influenciam o ambiente: chuva, neblina, vento, partículas, fumaça, fogo, água, reflexos e poças. Reflexos e distorções respondem ao estado da simulação e não são enfeites sem causa. Destruição deve ser visível e persistente.
- Áreas diurnas são legíveis e acolhedoras; à noite podem tornar-se ameaçadoras. Não aplicar a mesma paleta escura a todo o jogo. Acessibilidade: brilho, contraste, redução de flashes, tremor, partículas, daltonismo e escalonamento de UI.
- Diretrizes técnicas iniciais ajustáveis por testes: grid lógico de 32 px, sprites humanos de aproximadamente 32×48 a 48×64 px, atlas de sprites, paletas por ambiente e resolução virtual escalável. A escala final deve seguir a referência atual aprovada, não essas medidas se houver conflito.

**Referência histórica: Cidade de Aurora — imagem ainda não anexada nesta edição.**
A cidade deve possuir fachadas detalhadas, ruas, postes, vitrines, árvores, tráfego e NPCs. Reflexos de chuva e iluminação de janelas devem coexistir com leitura clara dos personagens. Não gerar cenários vazios ou repetitivos sem propósito.

**Referência histórica: Sede de investigação — imagem ainda não anexada nesta edição.**
Interiores devem mostrar mobiliário, quadros, computadores, cabos, equipamentos e circulação coerente. A sede evolui visualmente conforme os jogadores constroem e compram objetos reais.

### 3.2 HUD e regras de interface

Basear a HUD na referência 01: retratos pequenos e estados dos quatro amigos no canto superior esquerdo; minimapa opcional no superior direito; contrato ativo discreto; barra rápida numerada na parte inferior; data, hora, temperatura e localização no canto inferior; atalhos para inventário, equipe, registros e configurações. Mostrar apenas informação que o personagem conhece. Permitir esconder ou reduzir HUD e remapear teclas. Não expor automaticamente atributos ocultos de entidades, soluções ou ameaças. Usar instrumentos, celular, relógio e computadores como interfaces diegéticas sempre que fizer sentido.

Estética de menus: grafite/azul-carvão, superfícies discretas, divisórias finas, tipografia legível, ícones pixel art coerentes, acentos âmbar para seleção e ciano/violeta para contexto científico/espiritual. Evitar cards gigantes, gradientes genéricos e excesso de barras. Texto e números devem ser legíveis em PT-BR; usar tipografia licenciada. As interfaces devem responder a teclado, mouse, foco e navegação por controle quando implementada; respeitar resolução e escala.

### 3.3 Menu principal, lobby e configurações

**O menu principal não está desenhado na imagem aprovada.** Criar sua composição usando exatamente a mesma direção gráfica, sem introduzir outro estilo. Proposta: cena animada de uma rua de Valdéria à noite ou sede vista de cima; título AXIOMA com o símbolo de mira sutil da imagem; menu vertical discreto e integrado à composição. Não mostrar elementos narrativos secretos.

```text
AXIOMA
  CONTINUAR UNIVERSO
  CRIAR UNIVERSO
  ENTRAR POR CONVITE / ENDEREÇO
  CONFIGURAÇÕES
  CRÉDITOS
  SAIR
                         Versão • estado de conexão
```

- Criação de universo: nome, semente opcional, regras de persistência, dificuldade, privacidade, senha/convites, localização do servidor, opções de acessibilidade. Validar campos; salvar configurações reais.
- Lobby: quatro posições de jogadores, retratos, personalização de personagem, nome, estado pronto, ping e conexão. Permitir continuar com menos de quatro conforme regras do anfitrião, sem NPCs fingindo ser humanos. Host pode iniciar e gerenciar permissões. Reconexão ao universo existente.
- Seleção de personagem: cabelo, rosto, corpo, roupas e acessórios por camadas de sprites; prévia animada e identificação dos amigos.
- Pausa: continuar, equipe, configurações, solicitação de pausa coletiva, salvar quando autorizado, voltar ao menu. Pausa individual não congela servidor compartilhado.
- Configurações: vídeo (resolução, tela cheia, VSync, limite FPS, zoom, iluminação, sombras, partículas), áudio (voz, música, ambiente, efeitos, microfone, push-to-talk), controles remapeáveis, acessibilidade, idioma, rede e privacidade. Alterações realmente aplicadas e persistidas.
- Carregamento: mostrar fase real (conectando, sincronizando região, recursos, personagens), progresso somente quando mensurável, erros com diagnóstico e opção de tentar novamente.

### 3.4 Inventário, equipamentos e fabricação

**Referência histórica: Inventário e equipamentos — imagem ainda não anexada nesta edição.**
Retrato do personagem, slots de roupas/equipamentos, grade com ícones detalhados, peso e capacidade, abas de inventário, documentos e pesquisas. Arrastar e soltar, dividir pilhas, comparar, equipar, transferir, inspecionar e desmontar quando permitido. Cada item deve corresponder a uma instância real e persistente. Equipamentos têm bateria, condição, configuração, componentes e limitações. Operações simultâneas precisam de validação no servidor.

### 3.5 Laboratório e bancada eletrônica

**Referência histórica: Laboratório de pesquisa — imagem ainda não anexada nesta edição.**
**Referência histórica: Bancada eletrônica — imagem ainda não anexada nesta edição.**
A bancada é uma estação utilizável no mundo, com ferramentas visíveis, componentes e tela de trabalho. Ao interagir, abrir editor de circuitos com área de montagem, catálogo de componentes, propriedades, conexões, instrumentos e resultados calculados. Suportar zoom, seleção, fios, validação, simulação e salvamento de projeto. O visual de laboratório deve ser consistente com a referência, incluindo equipamentos, sinalizações, luzes e câmaras de contenção. Leituras não podem ser geradas independentemente dos componentes.

### 3.6 Computador interno — ValderOS

**Referência histórica: Computador ValderOS — imagem ainda não anexada nesta edição.**
Sistema operacional diegético com janelas, arquivos, terminal, código, rede, pesquisa e IA. Tela escura, texto de terminal legível e destaques discretos. Janelas minimizáveis e redimensionáveis, gerenciamento de arquivos, IDE, navegador interno, câmeras, dados, e-mail e aplicativos. Cada comando deve alterar ou consultar o computador virtual real. Não simular respostas estáticas fingindo executar programas. O isolamento do host é obrigatório.

### 3.7 Construção e infraestrutura

**Referência histórica: Modo de construção — imagem ainda não anexada nesta edição.**
Modo de construção com grade alinhada ao mundo, prévia de colocação, custo, validação e categorias de paredes, portas, janelas, pisos, elétrica, hidráulica, rede, ventilação e automação. Camadas de visualização de fios, tubos e infraestrutura. A grade só aparece quando necessária; não descaracterizar a arte durante gameplay normal. Confirmar operações com impacto financeiro; suportar desfazer quando seguro e respeitar permissões.

### 3.8 Conhecimento e pesquisa

**Referência histórica: Visualização de conhecimentos — imagem ainda não anexada nesta edição.**
A imagem mostra uma rede denominada árvore de conhecimento apenas como exemplo visual. **Não implementar uma árvore fixa de desbloqueios por XP.** A rede deve representar relações entre conceitos descobertos, hipóteses, evidências, especialidades, referências e pesquisas. Permitir abrir conceitos, consultar fontes, registrar anotações e compartilhar conhecimento. Não mostrar conceitos secretos que ainda não foram descobertos.

### 3.9 Evidências e investigação

**Referência histórica: Análise de evidências — imagem ainda não anexada nesta edição.**
Interface de análise de gravações com forma de onda, espectrograma calculado, reprodução, recortes, anotações e histórico. Outras evidências: fotografias, vídeo, leituras, mapas, documentos e amostras. Cada evidência deve possuir origem, data, instrumento e metadados. Hipóteses são dos jogadores; não marcar automaticamente a resposta correta. Quadro investigativo com ligações livres entre fatos, pessoas, locais e eventos conhecidos.

### 3.10 Mundo espiritual

**Referência histórica: Mundo espiritual — imagem ainda não anexada nesta edição.**
Preservar pixel art, escala, silhuetas e direção gráfica. Usar paletas frias, energia luminosa, estruturas impossíveis e partículas específicas, sem reduzir a dimensão a um filtro sobre o mapa físico. Criar topologia, objetos, interações e ameaças próprias. A percepção pode variar individualmente.

### 3.11 Outras interfaces que devem seguir a referência

Não existe imagem aprovada específica para cada tela abaixo; projetar estas interfaces derivando a identidade visual da folha oficial. Não tratar como autorização para mudar o estilo.

| Interface | Conteúdo e comportamento |
|---|---|
| Celular | Chamadas, mensagens, contratos, notícias, mapas, contatos, câmera; notificações baseadas em eventos reais. |
| Contratos | Cliente, descrição, endereço, prazo, pagamento, riscos conhecidos, aceitar/recusar, equipe responsável. |
| Mapa | Regiões descobertas, pontos de interesse, navegação, localização compartilhada conforme permissão; sem revelar locais secretos. |
| Central de monitoramento | Câmeras ao vivo, sensores, alertas, drones, rádio, biometria, controle de portas e automações. |
| Empresa | Saldo, despesas, contratos, estoque, funcionários, departamentos, fornecedores, filiais, produção e relatórios reais. |
| Medicina | Telemetria, diagnóstico, ferimentos, ferramentas e tratamentos ficcionais; dados provenientes do motor biológico. |
| Espiritualidade | Materiais, artefatos, geometria, preparação e percepção; não revelar automaticamente o resultado de experimentos. |
| Comércio | Catálogo real, disponibilidade, preços, quantidade, compra e venda, inventário e recibos. |
| Diálogo | Retrato, texto, entrada livre, voz opcional, histórico conhecido; sem respostas oniscientes. |
| Morte e recuperação | Transição audiovisual para o mundo espiritual, opções de comunicação e auxílio, sem expulsar o jogador da sessão. |
| Retorno ao universo | Resumo de eventos efetivamente ocorridos durante ausência, pesquisas, receitas, mensagens e alertas. |
| Editor e depuração | Inspetores técnicos separados da HUD normal, privilégios controlados, sem spoilers por padrão. |

### 3.12 Pipeline de arte e verificação

Criar guia de paleta, proporções, sprites, tilesets, animações, materiais e iluminação a partir da folha aprovada. Produzir assets originais ou licenciados; registrar origem e licença. Não copiar sprites proprietários de outros jogos. Não embutir a imagem conceitual como cenário estático ou usar recortes de HUD como interface jogável. Gerar atlas, metadados, animações, colisores e camadas. Se não houver ferramenta de geração visual, criar assets próprios possíveis e indicar limitações reais, sem alegar equivalência à referência.

Para cada marco visual, produzir capturas reais do executável, inclusive dia/noite, interior/exterior, inventário, quatro clientes, menus e iluminação. Comparar com a folha aprovada. Verificar consistência de escala, densidade de detalhes, nitidez, legibilidade, contraste e desempenho. Nenhuma tela conceitual é evidência de implementação.

## Produção visual obrigatória
ART DIRECTION define escala, paleta, proporções, iluminação e guia de estilo; ENVIRONMENT ART produz tilesets, fachadas, interiores, natureza e objetos separados; CHARACTER ART produz quatro protagonistas, NPCs, entidades e vestuário; ANIMATION & VFX produz atlas animados, efeitos e luzes; INTERFACE e AUDIO complementam a experiência. 30 papéis planejados, 20 dedicados diretamente a arte/sprites/animações. Cada ativo precisa de ID, versão, arquivo de origem, licença, dimensões, pivô, hitbox, estados, direções, quadros, timing, atlas e origem verificáveis quando aplicável. Revisão de analista, SENTINEL no ativo, integração, SENTINEL no navegador. Uma sala inteira como fundo estático não substitui objetos reais. Produzir cenas comparativas dia/noite, interior/exterior, movimento e interação. Sem prova de pixels reais não há aprovação. A referência final ainda precisa ser anexada e registrada; não inventar seu arquivo.