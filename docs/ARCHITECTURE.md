# Arquitetura — AXIOMA 2D (Fase 00: planejamento)

**AXIOMA 2D • Frente CORE (ATLAS) • 07/12/2026**

**Status:** recomendação da frente CORE para a Fase 00 — somente planejamento. Não é stack aprovada. A decisão vai para `docs/DECISIONS.md` após revisão do SENTINEL e aceite executivo da Érica, com palavra final do proprietário. Requisitos não equivalem a implementação. Em conflitos, `DECISIONS.md` e as decisões mais recentes do proprietário prevalecem. O projeto Godot foi cancelado (AX2D-001); nenhuma aprovação dele é herdada.

## 1. O que este documento decide (e o que não decide)

**Decide (recomenda):** linguagem, renderização, runtime do servidor, camadas e interfaces, e protocolo de medição.

**Não decide:**

- Transporte, protocolo de rede detalhado, saves e hospedagem — frente NETWORK, em `docs/STACK-NETWORK.md`. O fechamento da interface cliente-servidor é conjunto: CORE propõe a interface, NETWORK a fecha.
- Régua visual, inventário de referências e ficha de critérios — frente ARTE, em `docs/ART_BIBLE.md`.
- Escala do mapa, planta da casa alugada, capital inicial e kit — pendentes do proprietário; não travam o planejamento, mas travam a implementação do que depende deles.

**Dependência declarada:** NETWORK só fecha a interface cliente-servidor depois da recomendação do CORE; as duas frentes podem trabalhar em paralelo no restante.

## 2. Requisitos que puxam a arquitetura

Extraídos de `docs/PROJECT_CONTEXT.md`, `docs/GAME_DESIGN.md` e `docs/ROADMAP.md`:

- Cliente navegador desde a primeira versão; servidor autoritativo; exatamente quatro jogadores humanos (Myster, Shiyori, PH, Buggando), 1–4 conectados.
- Pixel art premium genuinamente 2D ortogonal (AX2D-002): ruas retas em grid, sem perspectiva de profundidade, 2.5D, 3D ou isometria.
- Movimento em oito direções, colisões, portas, objetos físicos com estado, inventário com instâncias reais, celular-lanterna cuja luz realmente revela áreas, iluminação legível de dia e escuridão coerente à noite.
- Meta de 60 FPS medida em hardware/navegador/resolução/cenário registrados (AX2D-013); não afirmar antes de medir.
- Nenhum sistema relevante desconectado do estado autoritativo; nenhum caso resolvido por sorteio desconectado.
- Sem plataforma paga e sem serviços pagos para o jogo básico; bibliotecas com licença registrada.
- Extensibilidade de longo prazo (ECS, módulos de simulação) sem criar módulos vazios para aparentar progresso.
- Segurança: não confiar no cliente; validar mensagens, tamanho, frequência, autenticação e autorização; sem execução arbitrária no host; sem credenciais no repositório; logs sem segredos.
- Narrativa secreta fora do Git público e do cliente (AX2D-012).

## 3. Comparativo de linguagem

| Linguagem | Uso proposto | Tipagem | Ecossistema e tooling | Desempenho | Custo | Licença |
|---|---|---|---|---|---|---|
| **TypeScript (strict)** | Cliente e servidor | Estática, com inferência | Maior ecossistema (npm), editores, depuração e testes maduros | Suficiente para simulação 2D e rede de 4 jogadores | Gratuito | Apache-2.0 |
| JavaScript puro | Cliente e servidor | Dinâmica | Mesmo ecossistema do TypeScript, sem checagem de tipos | Igual ao TypeScript em execução | Gratuito | MIT (Node) |
| Rust (via WASM) | Cliente (módulos críticos) | Estática, ownership | Tooling bom, ecossistema menor para jogos 2D web | Superior em CPU, irrelevante nesta escala | Gratuito | MIT/Apache-2.0 |
| C++ (via WASM) | Cliente (módulos críticos) | Estática, manual | Tooling pesado, depuração difícil no navegador | Superior em CPU, irrelevante nesta escala | Gratuito | Varia por toolchain |
| Go | Servidor apenas | Estática | Bom para rede, mas divide a linguagem do projeto | Superior em rede, irrelevante para 4 jogadores | Gratuito | BSD |

**Recomendação: TypeScript (strict) para cliente e servidor.**

Justificativa:

1. **Uma só linguagem, contratos compartilhados.** Cliente e servidor usam os mesmos tipos para protocolo, serialização versionada e ECS. Isso elimina uma classe inteira de divergências entre cliente e servidor — o ponto que mais custa retrabalho em jogos com servidor autoritativo.
2. **Tipagem como contrato.** O ECS é tipado por definição (componentes tipados, IDs persistentes); TypeScript impõe isso em compilação, em vez de depender de disciplina manual.
3. **Ecossistema e custo zero.** npm, testes, depuração e editores são gratuitos e maduros. Não há plataforma paga nem serviço pago no caminho crítico.
4. **Curva para a equipe de agentes.** A equipe trabalha por frentes com analistas e especialistas; TypeScript tem a maior base de exemplos e documentação pública para os padrões usados aqui (ECS, WebSocket, Canvas).

**Rejeitados, com motivo:**

- **JavaScript puro:** sem checagem de tipos, o custo aparece depois — em contratos quebrados entre cliente e servidor e em refatorações do ECS. Rejeitado para este projeto.
- **Rust/C++ via WASM:** desempenho superior que o projeto não precisa nesta escala (4 jogadores, simulação 2D em grid, tick fixo). O custo é real: build WASM, depuração no navegador, e duas linguagens para manter. Mantidos como opção futura documentada, só se uma medição provar gargalo de CPU — e o protocolo da §8 é o que provaria isso.
- **Go (servidor):** bom para rede, mas dividiria a linguagem e impediria os contratos compartilhados com o cliente. Rejeitado pelo mesmo motivo do item 1.

## 4. Comparativo de renderização

| Opção | Desempenho | Complexidade | Iluminação e shaders | Pixel art | Custo | Licença |
|---|---|---|---|---|---|---|
| **Canvas 2D** | CPU; suficiente para centenas de sprites e tilemaps em desktop | Baixa; API direta, sem build de shader | Limitada: máscaras de luz por composição, sem shaders | Nativa e precisa (`imageSmoothingEnabled = false`, escala inteira) | Gratuito | Padrão web, sem licença |
| **WebGL (cru)** | GPU; milhares de sprites e muitas luzes | Alta; shaders, contexto, perda de contexto | Total: luz dinâmica, dia/noite, chuva, grading por shader | Precisa, com cuidado de amostragem | Gratuito | Padrão web |
| **WebGL via PixiJS** | GPU; mesma classe do WebGL cru | Média; renderer pronto, sem escrever shader para o básico | Boa: filtros e shaders prontos, com escape para shader próprio | Precisa; suporte a escala inteira e atlas | Gratuito | MIT |
| **WebGPU** | GPU; superior no futuro | Alta; API nova | Total | Precisa | Gratuito | Padrão web |
| **Phaser 3** | GPU (WebGL) ou Canvas 2D | Média; engine completa, não só renderer | Boa, dentro da engine | Boa | Gratuito | MIT |

**Recomendação: Canvas 2D como primeira implementação, atrás de uma interface de renderização, com gatilho medido para WebGL.**

Justificativa:

1. **A primeira fatia jogável é pequena (Fase 03).** Uma rua de Aurora, um interior, um personagem, poucos objetos. Canvas 2D cobre isso com folga e sem dependências — o caminho mais curto até um G3 verificável (jogo funcionando no navegador).
2. **Zero dependência no caminho crítico.** Nada para instalar, versionar ou licenciar além do padrão web. Isso reduz o risco da Fase 03 e deixa a decisão de WebGL para quando houver evidência.
3. **A interface isola o risco.** A simulação nunca desenha direto no canvas: ela produz um estado, e um renderer o apresenta. Trocar o renderer não toca na simulação, nos contratos nem no servidor. É isso que torna a recomendação reversível.
4. **A iluminação cabe em Canvas 2D no escopo inicial.** Dia/entardecer/noite com uma máscara de luz e a lanterna do celular são viáveis por composição. Se a contagem de luzes dinâmicas ou o custo medido estourarem o orçamento de frame, o gatilho da §7 dispara a migração — com evidência, não por palpite.

**Rejeitados ou adiados, com motivo:**

- **WebGL cru desde o início:** paga-se complexidade (shaders, contexto, depuração) antes de medir necessidade. Adiado para o gatilho da §7.
- **WebGPU:** suporte de navegador incompleto no momento (Safari). Rejeitado para a primeira versão; revisitar quando o suporte for amplo.
- **Phaser 3 como engine:** é uma engine completa, não só um renderer — sua arquitetura (cenas, física própria, loop próprio) brigaria com o ECS próprio e com o servidor autoritativo. Rejeitado como engine; seus padrões de tilemap e câmera são referência, não dependência.
- **PixiJS:** é o caminho preferido de WebGL se a migração for acionada (renderer apenas, MIT, sem impor arquitetura de jogo). Não adotado agora para não pagar o custo antes da evidência.

## 5. Comparativo de runtime do servidor (resumo; detalhe em NETWORK)

O comparativo detalhado de servidor autoritativo, transporte, saves e hospedagem é da frente NETWORK (`docs/STACK-NETWORK.md`). Esta seção registra apenas a recomendação de runtime do CORE, para que a interface cliente-servidor seja fechada sobre ela.

| Runtime | Linguagem | Ecossistema de rede | Desempenho | Custo | Licença |
|---|---|---|---|---|---|
| **Node.js + TypeScript** | TypeScript | WebSocket maduro, maior ecossistema | Suficiente para 4 jogadores e tick fixo | Gratuito | MIT |
| Deno | TypeScript | Bom, menor ecossistema para este uso | Suficiente | Gratuito | MIT |
| Bun | TypeScript/JavaScript | Bom, mais novo, menor maturidade | Suficiente, mais rápido em I/O | Gratuito | MIT |
| Go | Go | Excelente para rede | Superior, irrelevante nesta escala | Gratuito | BSD |
| Rust | Rust | Bom, mais trabalhoso | Superior, irrelevante nesta escala | Gratuito | MIT/Apache-2.0 |

**Recomendação: Node.js + TypeScript, servidor autoritativo.**

Justificativa: mesma linguagem do cliente (contratos compartilhados, §3), ecossistema WebSocket maduro, gratuito, e roda no PC do proprietário e em qualquer hospedagem barata. Deno e Bun são alternativas válidas na mesma linguagem, com ecossistema menor para este uso — NETWORK pode recomendá-las no comparativo detalhado, com evidência. Go e Rust são rejeitados pelo mesmo motivo da §3: desempenho que o projeto não precisa, ao custo de dividir a linguagem.

## 6. Proposta de arquitetura

### 6.1 Camadas

| Camada | Responsabilidade | Não faz |
|---|---|---|
| **Cliente (navegador)** | Entrada, apresentação da simulação, renderização, HUD, rede com o servidor | Não decide estado; não persiste verdade |
| **Contratos compartilhados (`engine/`)** | Tipos, protocolo cliente-servidor, serialização versionada, ECS | Não contém lógica de jogo específica |
| **Servidor autoritativo (Node.js)** | Simulação, estado oficial, persistência, rede, validação de comandos | Não confia em nada vindo do cliente |

### 6.2 Simulação

- **ECS próprio**, IDs persistentes, componentes tipados, sem dependência de engine externa.
- **Tick fixo — hipótese: 20 Hz.** A taxa exata é hipótese a validar na Fase 03 (um tick por comando de movimento em grid é coerente com a escala 2D; a validação é o teste de jogabilidade, não este documento).
- **Snapshots para renderização:** o cliente interpola entre snapshots do servidor; o servidor é a única autoridade.
- **Fila de comandos validados:** todo comando do cliente é validado (alcance, estado, frequência) antes de aplicar. Comando inválido é descartado e registrado, sem derrubar a sessão.
- **Log de eventos causais** e **sementes reproduzíveis** onde aplicável. Não exigir determinismo binário entre plataformas para toda a física; o servidor é a autoridade.
- **Carregamento por chunks, interesse espacial e níveis de detalhe de simulação** quando o mapa crescer. Medir antes de otimizar.

### 6.3 Módulos (conceito Valder Engine)

Módulos com responsabilidade, contrato, dados, testes e orçamento de processamento: Valder Core, Graphics, Physics, Chemistry, Biology, Spiritual, Intelligence, Electronics, Computing, Robotics, Economy, Society, Narrative, World, Procedural, Time, Audio, Network, Storage, Construction e Knowledge. **Não criar módulos vazios apenas para aparentar progresso.** A Fase 03 usa só o necessário (Core, Graphics, Physics/colisão, Network, Storage mínimo); os demais entram quando houver conteúdo real que os exija. Uma interferência de um módulo deve poder afetar outro por regras compartilhadas (por exemplo, um fenômeno desligar refrigeração e causar falha), sem sequência narrativa obrigatória.

### 6.4 Renderização (interface)

A simulação nunca desenha direto no canvas. O renderer recebe o estado e o apresenta:

- **Primeira implementação:** `Canvas2DRenderer` — Canvas 2D, escala inteira, `imageSmoothingEnabled = false`.
- **Futura, por gatilho:** `WebGLRenderer` — PixiJS preferido (§4), ou WebGL cru.
- A troca de renderer não toca em simulação, contratos ou servidor.

### 6.5 Layout de pastas (quando existir implementação)

- `engine/` — núcleo, simulação, renderização e contratos compartilhados
- `game/client/` — entrada, UI, apresentação e rede web
- `game/server/` — autoridade, persistência e rede
- `game/content/` — conteúdo público sem segredos
- `assets/` — sprites, tilesets, atlas, áudio, fontes e referências licenciadas
- `docs/` — decisões e evidências; dados privados fora do repositório
- `tests/`, `tools/`, `benchmarks/`, `scripts/`, `configs/` — somente quando houver conteúdo real

Um comando documentado deverá iniciar ambiente de teste; build e servidor independentes. Não usar diretórios vazios como progresso.

### 6.6 Segurança

Validar mensagens, tamanho, frequência, autenticação, autorização, concorrência, ações, scripts, mods e resultados de IA. Sandboxes com limites e isolamento; proteção de credenciais, logs sem segredos, backups testados, integridade de saves, migrações e rollback. Não expor execução arbitrária no host, não confiar em clientes, não commitar credenciais. Não copiar conteúdo protegido. Dependências e assets com licenças registradas. Não exigir serviços pagos para executar o jogo básico.

## 7. Gatilho de migração Canvas 2D → WebGL (critérios medidos)

A migração para WebGL (PixiJS preferido) é acionada se **qualquer** critério abaixo for verdadeiro em um cenário declarado e medido com o protocolo da §8:

1. **Orçamento de frame estourado:** mediana de frame time acima de 16,6 ms, ou p95 acima de 20 ms, no cenário declarado, no hardware de referência.
2. **Iluminação além do Canvas 2D:** a contagem de luzes dinâmicas (lanterna, postes, interiores, chuva) não cabe no orçamento de frame por composição.
3. **Volume de desenho além do envelope medido:** contagem de sprites ou de draw calls acima do envelope que a medição estabelecer para Canvas 2D.

Enquanto nenhum critério for verdadeiro, Canvas 2D permanece. A migração é uma troca de renderer (§6.4), não uma reescrita do jogo.

## 8. Protocolo de medição

**Nenhum teste de desempenho foi executado nesta fase. Este protocolo precisa de aprovação antes de qualquer execução, conforme o PLANO-FASE-00.**

### 8.1 Hardware de referência (a reconfirmar)

- CPU: i5-10400F — **a reconfirmar com o proprietário antes de medir.**
- RAM: 32 GB — **a reconfirmar.**
- GPU: RTX 3050 de 6 GB — **a reconfirmar.**
- Status: **não reconfirmado.** Nenhuma medição é válida sem a reconfirmação registrada.

### 8.2 Declaração obrigatória por medição

Toda medição registra: cenário, resolução (janela e canvas), navegador (nome e versão), hardware, commit (SHA), servidor (local ou remoto, taxa de tick), duração e dados brutos. Sem a declaração completa, o número não conta.

### 8.3 Métricas

- FPS: mediana e p1 (o 1% mais lento).
- Frame time: mediana e p95, em milissegundos.
- Tick do servidor: tempo por tick, mediana e p95, em milissegundos.
- Contagem de sprites visíveis e de draw calls.
- Memória do cliente, em MB.
- Rede (latência, mensagens por segundo, perda): detalhada por NETWORK em `docs/STACK-NETWORK.md`; o CORE registra apenas o impacto observável no cliente (atraso percebido, correções de estado).

### 8.4 Cenários

| ID | Cenário | Resolução | Navegador |
|---|---|---|---|
| S1 | Fase 03: rua de Aurora + interior, 1 jogador, dia | 1280×720 e 1920×1080 | Chrome (versão a registrar) |
| S2 | S1 ao entardecer e à noite, com lanterna | 1280×720 e 1920×1080 | Chrome |
| S3 | S1 com 4 jogadores conectados + 20 NPCs/entidades | 1920×1080 | Chrome |
| S4 | S3 com chuva, noite e múltiplas luzes dinâmicas | 1920×1080 | Chrome |

Outros navegadores (Firefox, Edge) entram como variação registrada, não como cenário separado, até a Fase 04.

### 8.5 Procedimento

1. Aquecimento de 10 s, sem registrar.
2. Medição de 60 s por repetição, 3 repetições por cenário.
3. Registrar os dados brutos de todas as repetições; não escolher o melhor resultado.
4. Reportar mediana e p95 de cada métrica, com a declaração completa da §8.2.

### 8.6 Critério de aceite de 60 FPS

A meta de 60 FPS é considerada atingida em um cenário **somente se** mediana de frame time ≤ 16,6 ms **e** p95 ≤ 20 ms, nas 3 repetições, no cenário declarado. Só afirmar 60 FPS após medir e registrar. Nenhum número deste documento afirma 60 FPS.

### 8.7 Ferramentas

DevTools do navegador (painel Performance), Performance API e `requestAnimationFrame`. Sem ferramentas pagas.

## 9. Custo e licenças

| Item | Custo | Licença |
|---|---|---|
| TypeScript | Gratuito | Apache-2.0 |
| Node.js | Gratuito | MIT |
| Canvas 2D | Gratuito | Padrão web, sem licença |
| PixiJS (futuro, por gatilho) | Gratuito | MIT |
| npm | Gratuito | — |
| Git e GitHub (repositório público) | Gratuito | — |
| VS Code (editor sugerido) | Gratuito | MIT |

**Custo total da stack recomendada: R$ 0.** Sem plataforma paga e sem serviço pago para o jogo básico. Hardware e eletricidade são os do proprietário, já existentes.

## 10. Desempenho conhecido e hipóteses

**Nenhum número de desempenho deste jogo foi medido.** As afirmações abaixo são hipóteses, não fatos. Os números da edição Godot cancelada não são herdados (AX2D-001).

| ID | Hipótese | Status |
|---|---|---|
| H-PERF-01 | O slice da Fase 03 (uma rua, um interior, menos de 50 entidades visíveis) cabe no orçamento de 16,6 ms por frame em Canvas 2D no hardware de referência. | Hipótese — a medir (S1) |
| H-PERF-02 | Iluminação noturna com lanterna e até 8 luzes dinâmicas cabe em Canvas 2D dentro do orçamento. | Hipótese — a medir (S2/S4) |
| H-PERF-03 | Quatro clientes com servidor autoritativo a 20 Hz mantêm o estado sincronizado sem correções visíveis em rede local. | Hipótese — a medir (S3, com NETWORK) |
| H-PERF-04 | Mapas de Aurora na escala a definir cabem em memória com carregamento por chunks. | Hipótese — depende da escala, ainda sem decisão |

## 11. Perguntas em aberto

| # | Pergunta | Dono | Bloqueia |
|---|---|---|---|
| Q1 | Hardware de referência (i5-10400F, 32 GB, RTX 3050 6 GB) está correto? | Proprietário | Medição (§8) |
| Q2 | A stack recomendada aqui é aceita? (CORE + NETWORK recomendam, SENTINEL revisa, Érica registra em `DECISIONS.md`, Myster tem a palavra final) | Érica / SENTINEL / Myster | Aceite executivo da Fase 00 |
| Q3 | Tile de 32 px e sprites de 32×48 a 48×64 px são confirmados? (Hipóteses, não regras) | ARTE / WORLD DESIGN | Produção de sprites e mapas |
| Q4 | Escala do mapa, planta da casa alugada, capital inicial e kit? | Proprietário | Implementação do que depende deles |
| Q5 | Fechamento da interface cliente-servidor (contratos, serialização, validação)? | CORE + NETWORK | Fase 01 |
| Q6 | Publicação da imagem de referência aprovada? | Proprietário | Régua de produção da Fase 01 |
| Q7 | Taxa de tick (hipótese 20 Hz) é confirmada no teste de jogabilidade? | CORE (Fase 03) | Fase 03 |

## 12. Recomendação resumida (para decisão)

- **Linguagem:** TypeScript (strict), cliente e servidor.
- **Renderização:** Canvas 2D primeiro, atrás de interface, com gatilho medido para WebGL (PixiJS preferido).
- **Servidor:** Node.js + TypeScript, autoritativo, tick fixo (hipótese 20 Hz).
- **Arquitetura:** ECS próprio, contratos compartilhados, simulação separada da renderização, segurança por validação no servidor.
- **Medição:** só afirmar 60 FPS após medir com o protocolo da §8 — protocolo que precisa de aprovação antes de executar. Nenhum teste foi executado nesta fase.

---

*Frente CORE — ATLAS — Fase 00, somente planejamento. Sem implementação, sem instalações, sem testes executados.*
