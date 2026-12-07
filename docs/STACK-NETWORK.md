# STACK-NETWORK.md — Comparativo de rede: servidor, transporte, saves e hospedagem

**AXIOMA 2D • Fase 00 (somente planejamento) • 07/12/2026**

**Status:** proposta de NETWORK (NEXUS). Não é decisão. A decisão de stack é registrada pela Érica em `docs/DECISIONS.md` após o aceite executivo, com palavra final do Myster (PLANO-FASE-00). Este documento recomenda; o CORE recomenda a linguagem/renderização em `docs/ARCHITECTURE.md`; o SENTINEL revisa as evidências (G1/G2).

**Regras desta fase:** somente planejamento. Nenhum teste de desempenho foi executado; nenhum foi autorizado. Os protocolos de medição da §10 precisam de aprovação antes de qualquer execução. Nenhuma afirmação de 60 FPS neste documento — só metas e protocolos de medição.

## 1. Objetivo e escopo

Este documento compara as opções de:

- **(A)** servidor autoritativo — runtime e linguagem;
- **(B)** transporte — como cliente e servidor trocam mensagens no navegador;
- **(C)** saves e persistência — como o estado do universo é guardado, recuperado e migrado;
- **(D)** hospedagem — onde o servidor roda.

Não decide: a linguagem/renderização do cliente (CORE, `docs/ARCHITECTURE.md`); a interface cliente-servidor (envelope de mensagens, versão de protocolo, tipos de evento, handshake de autenticação) — fechamento pendente do CORE (§9); a escala do mapa e a planta da casa inicial (pendências do proprietário); capital e kit iniciais (AX2D-009).

## 2. Requisitos derivados do design (rastreabilidade)

| ID | Requisito | Fonte |
|---|---|---|
| R-NET-01 | Servidor autoritativo; universo privado; exatamente 4 vagas humanas; 1–4 conectados; atividades independentes e simultâneas. | PROJECT_CONTEXT §2; MULTIPLAYER §5 |
| R-NET-02 | Cliente no navegador desde a primeira versão; protocolos compatíveis com navegadores, sem presumir sockets nativos. | PROJECT_CONTEXT §2; MULTIPLAYER §5 |
| R-NET-03 | Percepção por destinatário: quatro jogadores no mesmo local podem receber experiências distintas sem divergência do estado autoritativo. O servidor projeta o estado por destinatário (filtro de visibilidade/percepção). | GAME_DESIGN §7 |
| R-NET-04 | Predição e interpolação quando adequadas; replicação seletiva; regiões de interesse. | MULTIPLAYER §5 |
| R-NET-05 | Reconexão e ressincronização; sem duplicação de objetos ou pagamentos após reinício/reconexão. | MULTIPLAYER §5; ROADMAP §25 |
| R-NET-06 | Ações concorrentes; concorrência de inventário; compras idempotentes. | MULTIPLAYER §5; ROADMAP §25 |
| R-NET-07 | Versionamento de protocolo. | MULTIPLAYER §5 |
| R-NET-08 | Persistência: saves, recuperação, exportação e migração versionadas; backups; mundo configurável (pausar / continuar / ativo 24h); catch-up offline sem simular cada segundo de ausência; sem duplicação. | MULTIPLAYER §5; ROADMAP 0.0.5 |
| R-NET-09 | O host pode operar servidor próprio; não exigir que o PC do proprietário permaneça ligado se houver servidor remoto. | MULTIPLAYER §5 |
| R-NET-10 | Segurança: validar mensagens (tamanho, frequência, autenticação, autorização, concorrência); não confiar em clientes; sem credenciais no repo ou no cliente; logs sem segredos; sandboxes. | ARCHITECTURE §6.6 |
| R-NET-11 | Meta de 60 FPS só conta quando medida, com hardware, navegador, resolução e cenário registrados. Medir CPU, RAM, GPU, rede, latência, frame time e tempo de tick por módulo. | DECISIONS AX2D-013; ROADMAP §26 |
| R-NET-12 | Não exigir serviços pagos para executar o jogo básico. | ARCHITECTURE §4, §2 |
| R-NET-13 | Voz por proximidade e rádio são sistemas futuros (não da primeira fatia jogável); o transporte deve poder acomodá-los depois. | GAME_DESIGN §20 |
| R-NET-14 | IA generativa sob demanda, no servidor, com quotas e timeouts; fora do caminho quente do tick. | GAME_DESIGN §8 |
| R-NET-15 | Nenhum sistema relevante desconectado do estado autoritativo; fenômenos com causa, não sorteios desconectados. | GAME_DESIGN (requisitos transversais) |

Consequência arquitetural de R-NET-03 (a mais exigente): o servidor não pode fazer broadcast cego do estado. Cada mensagem para cada cliente passa por um filtro de projeção (o que aquele jogador pode perceber). Isso é propriedade da camada de aplicação, não do transporte — qualquer transporte da §5 pode carregá-la — mas o transporte precisa ser de envio controlado pelo servidor (server-push), com entrega por cliente. E R-NET-15 implica que o servidor é a única fonte de verdade: o cliente não decide nada sozinho; ele envia intenções, o servidor valida e replica o resultado.

## 3. Critérios de avaliação (equivalentes para todas as opções)

Cada opção é avaliada nos mesmos critérios. Classificação: **Atende** / **Atende com ressalva** / **Não atende** / **Desconhecido** (sem evidência). Nenhum número de desempenho é afirmado sem medição; onde há dado conhecido, a fonte é citada; o resto é hipótese marcada como tal.

| Critério | O que mede |
|---|---|
| C1 Custo | Custo de software (licenças) e de operação (infra/mês), e custo de saída (trocar depois). |
| C2 Licenças | Licença da dependência, compatibilidade com distribuição, necessidade de registro. |
| C3 Desempenho conhecido | Latência, throughput, overhead — medido (com cenário declarado) ou documentado; o resto é hipótese. |
| C4 Compatibilidade com navegador | Funciona em navegador moderno sem plugin, sem socket nativo, sem violar mixed content. |
| C5 Autoridade e segurança | Facilita validação, autenticação, autorização, anti-abuso; não confia no cliente. |
| C6 Persistência e recuperação | Saves, backup, migração versionada, recuperação após falha/reinício. |
| C7 Operabilidade | Logs, deploy, rollback, observabilidade, comando único documentado para subir o ambiente. |
| C8 Escalabilidade | De 1 universo privado (4 jogadores) a N universos no mesmo host. O jogo é muitos universos pequenos, não um mundo gigante. |
| C9 Maturidade e ecossistema | Documentação, comunidade, estabilidade de API, bibliotecas prontas. |
| C10 Alinhamento com o CORE | Mesma linguagem do cliente (contratos compartilhados) e aderência à arquitetura proposta. |

## 4. Comparativo A — Servidor autoritativo

### A1. Node.js + TypeScript (hipótese inicial do plano)

- **C1** Atende: software $0; roda no PC do proprietário e em qualquer VPS.
- **C2** Atende: Node.js MIT; TypeScript Apache-2.0.
- **C3** Atende com ressalva: event loop single-thread; o tick precisa ser curto e o trabalho pesado (planejamento de IA, geração procedural) vai para worker threads ou para sistemas de frequência reduzida. Não há medição neste projeto ainda — hipótese.
- **C4** Atende: é o ambiente natural do cliente web.
- **C5** Atende: ecossistema maduro de validação, auth e rate limiting.
- **C6** Atende: acesso a SQLite, arquivos e PostgreSQL.
- **C7** Atende: deploy simples, um comando, logs estruturados.
- **C8** Atende com ressalva: escalar é adicionar processos (um por universo) — adequado ao modelo "muitos universos pequenos".
- **C9** Atende: ecossistema maior; bibliotecas WebSocket maduras (ws, uWebSockets.js).
- **C10** Atende: mesma linguagem do cliente; contratos e tipos compartilhados entre cliente e servidor.

### A2. Deno (runtime TypeScript)

- **C1** Atende ($0). **C2** Atende (MIT). **C3** Atende com ressalva (motor V8, bom desempenho; menos dados de produção para servidores de jogo). **C4** Atende. **C5** Atende com ressalva (permissões por padrão ajudam, mas o ecossistema de auth é menor). **C6** Atende. **C7** Atende com ressalva (deploy menos comum). **C8** Atende com ressalva. **C9** Atende com ressalva (ecossistema menor; menos bibliotecas WebSocket testadas em produção). **C10** Atende (TypeScript nativo).
- Veredito: alternativa válida, sem vantagem medida sobre Node.js para este projeto.

### A3. Bun (runtime JavaScript/TypeScript)

- **C1** Atende ($0). **C2** Atende (MIT). **C3** Atende com ressalva (rápido em benchmarks publicados; SQLite embutido; pouca história em produção). **C4** Atende. **C5** Atende com ressalva. **C6** Atende (SQLite embutido é um diferencial prático). **C7** Atende com ressalva. **C8** Atende com ressalva. **C9** Não atende plenamente (ecossistema jovem, risco de mudança de API). **C10** Atende.
- Veredito: promissor, mas imaturo para ser a base de um projeto de longa duração sem evidência própria.

### A4. Go

- **C1** Atende ($0). **C2** Atende (BSD-3-Clause). **C3** Atende (concorrência nativa excelente, baixa latência, binário único). **C4** Atende (o servidor não roda no navegador; o cliente continua web). **C5** Atende. **C6** Atende. **C7** Atende. **C8** Atende. **C9** Atende. **C10** Não atende (linguagem diferente do cliente: sem contratos compartilhados; mais código para a mesma lógica).
- Veredito: a melhor alternativa se o orçamento de tick não for atingido em Node.js. Custo: duas linguagens no projeto.

### A5. Rust

- **C1** Atende ($0). **C2** Atende (MIT/Apache-2.0). **C3** Atende (desempenho máximo, segurança de memória). **C4** Atende. **C5** Atende. **C6** Atende. **C7** Atende com ressalva (build mais lento, iteração mais lenta). **C8** Atende. **C9** Atende. **C10** Não atende (linguagem diferente; curva de aprendizado íngreme; iteração lenta para um projeto que vai mudar muito nas fases 01–07).
- Veredito: excesso para universos privados de 4 jogadores; só se justifica se o núcleo de simulação exigir determinismo/desempenho que nenhuma outra opção entregar — sem evidência disso hoje.

**Recomendação provisória (A): Node.js + TypeScript como hipótese primária.** Motivo: mesma linguagem do cliente (contratos compartilhados, C10), ecossistema maduro (C9), custo zero e operação simples (C1/C7), e conformidade com R-NET-12. Condição: a confirmação depende da comparação de linguagem do CORE e da medição do orçamento de tick (§10). Se o tick não couber no orçamento em Node.js, a alternativa a avaliar é Go (A4).

**Experiência prévia da equipe (não é herança de decisão):** na edição anterior cancelada, a equipe operou um servidor autoritativo Node.js + WebSocket para o mesmo tipo de jogo, incluindo projeção de estado por destinatário e validação de ações no servidor. Essa experiência é um dado a favor da hipótese A1 (capacidade comprovada da equipe), mas não é uma aprovação herdada (AX2D-001): a stack nova precisa ser justificada por mérito próprio e medida.

## 5. Comparativo B — Transporte

### B1. WebSocket (ws / uWebSockets.js)

- **C1** Atende ($0). **C2** Atende (ws MIT; uWebSockets.js Apache-2.0). **C3** Atende com ressalva: full-duplex, baixo overhead, maduro; TCP tem head-of-line blocking (um pacote perdido atrasa o que vem depois) — mitigado com números de sequência e reenvio no nível da aplicação para mensagens críticas. **C4** Atende: universal em navegadores modernos, atravessa proxies. **C5** Atende: o servidor controla o que cada cliente recebe (R-NET-03). **C9** Atende.
- Veredito: transporte primário recomendado.

### B2. WebTransport (HTTP/3 + QUIC)

- **C1** Atende ($0). **C2** Atende (implementações variam; verificar licença da biblioteca escolhida). **C3** Atende com ressalva: UDP, streams e datagramas, sem head-of-line blocking — tecnicamente superior em rede com perda. **C4** Atende com ressalva: suporte em evolução entre navegadores; confirmar na data da decisão. **C5** Atende. **C7** Atende com ressalva: exige HTTP/3 + TLS + UDP liberado; configuração de servidor mais complexa; menos bibliotecas maduras. **C9** Atende com ressalva.
- Veredito: candidato futuro. Reavaliar quando o suporte de navegadores e as bibliotecas de servidor amadurecerem. Não usar como base da primeira fatia jogável sem evidência.

### B3. WebRTC (canais de dados)

- **C1** Atende com ressalva ($0 para o software; TURN custa se for necessário). **C2** Atende. **C3** Atende (UDP, baixa latência). **C4** Atende. **C5** Atende com ressalva: o modelo P2P não se encaixa no servidor autoritativo (o servidor é a autoridade; P2P entre clientes não serve para o estado do jogo). **C7** Não atende plenamente: sinalização, NAT traversal (STUN/TURN), complexidade operacional alta para o ganho. **C9** Atende.
- Veredito: reservado para voz por proximidade (R-NET-13, GAME_DESIGN §20), não para o estado do jogo.

### B4. HTTP long-polling / SSE (Server-Sent Events)

- **C1** Atende ($0). **C2** Atende. **C3** Não atende para jogo em tempo real: latência e overhead por requisição; o cliente precisa pedir para receber. **C4** Atende. **C5** Atende com ressalva. **C9** Atende.
- Veredito: rejeitado para o loop do jogo. Aceitável apenas como fallback para status/health (não para o jogo).

**Recomendação provisória (B): WebSocket (wss) como transporte primário.** Motivos: universal (C4), maduro (C9), modelo server-push que encaixa na projeção por destinatário (R-NET-03) e na autoridade do servidor (R-NET-15). O protocolo deve ser desenhado independente do transporte (envelope de mensagens próprio), para que o transporte possa ser trocado depois sem reescrever a lógica do jogo. WebTransport (B2) é o candidato a reavaliar; WebRTC (B3) fica reservado para voz; SSE (B4) só para status.

**Detalhe que o projeto precisa respeitar (mixed content):** se o cliente for servido por HTTPS, o WebSocket precisa ser `wss://` — `ws://` a partir de uma página HTTPS é bloqueado. Em desenvolvimento local, `localhost` é contexto seguro, então `ws://localhost` funciona. No caso hospedado, um proxy reverso (Caddy ou Nginx) termina o TLS e encaminha para o servidor.

**Requisitos que o envelope de mensagens precisa satisfazer (o esquema em si é do CORE, §9):** números de sequência; versão de protocolo (R-NET-07); tipo de mensagem; payload; confirmação (ack) para mensagens confiáveis (ações, compras); reenvio redundante para estado de alta frequência (posições podem ser reenviadas a cada tick — perda de um tick de posição não precisa de retransmissão); validação de tamanho e frequência por mensagem (R-NET-10).

## 6. Comparativo C — Saves e persistência

Modelo de save (requisito, não opção): o estado autoritativo vive no servidor; o cliente não guarda estado autoritativo — só cache para renderização e predição. Ao reconectar, o cliente ressincroniza a partir do servidor (snapshot + log de eventos desde o snapshot). Cada save carrega uma versão de formato; migrações são explícitas e testadas; rollback via backup.

### C1. Arquivo JSON versionado (um arquivo por universo + snapshots)

- **C1** Atende ($0). **C2** Atende. **C3** Atende com ressalva (leitura/escrita integral do arquivo; cresce com o mundo). **C5** Atende com ressalva (escrita atômica via arquivo temporário + rename; concorrência precisa de cuidado). **C6** Atende com ressalva (legível e fácil de inspecionar/backup; sem consultas; migração manual). **C7** Atende.
- Veredito: simples e transparente, mas frágil para concorrência e para mundos grandes.

### C2. SQLite (embutido, um arquivo por universo)

- **C1** Atende ($0; domínio público). **C2** Atende (SQLite em domínio público; driver a escolher — better-sqlite3 MIT ou o `node:sqlite` embutido nas versões recentes do Node; confirmar na implementação). **C3** Atende (transações ACID; modo WAL permite leitores concorrentes). **C5** Atende (transações; um servidor por universo, então não há escrita concorrente entre processos). **C6** Atende (consultas, integridade, backup por cópia do arquivo; migração versionada com tabela de versão). **C7** Atende (zero-config; um arquivo). **C8** Atende com ressalva (um arquivo por universo; escalar é adicionar arquivos/processos).
- Veredito: hipótese primária para a persistência do servidor autoritativo.

### C3. PostgreSQL (hospedado)

- **C1** Atende com ressalva ($0 o software; exige um serviço rodando — custo de hospedagem e operação). **C2** Atende (PostgreSQL License, permissiva). **C3** Atende. **C5** Atende. **C6** Atende (o mais robusto para múltiplos universos). **C7** Atende com ressalva (exige operação: updates, backup, firewall). **C8** Atende.
- Veredito: adiado para a fase hospedada multi-universo. Excesso para um universo privado e contraria o espírito de R-NET-12 na primeira fatia.

### C4. Formato binário próprio

- **C1** Atende ($0). **C2** Atende. **C3** Atende com ressalva (compacto e rápido). **C5** Atende com ressalva. **C6** Não atende plenamente (opaco; difícil de depurar e migrar; mais código sem benefício nesta escala). **C7** Atende com ressalva.
- Veredito: rejeitado nesta escala.

**Recomendação provisória (C): SQLite (um arquivo por universo) + exportação JSON versionada como formato de intercâmbio e backup.** Motivos: ACID e consultas (C6), zero-config e um arquivo (C7), funciona no PC do proprietário e no VPS (C1). O JSON versionado serve para export/import (migração e backup do proprietário) e para inspeção humana. PostgreSQL fica adiado para a fase hospedada.

**Requisitos do esquema de save (para o CORE/implementação futura):** versão de formato em cada save; migrações explícitas e testadas; backup automático antes de cada migração; restauração testada; escrita atômica; registro de timestamps e log de eventos suficiente para o catch-up offline (MULTIPLAYER §5) sem simular cada segundo de ausência; proteção contra duplicação (ids persistentes e idempotência nas ações — R-NET-05/R-NET-06).

## 7. Comparativo D — Hospedagem

### D1. PC do proprietário (servidor local)

- **C1** Atende (custo marginal R$0). **C2** Atende. **C3** Atende com ressalva (o hardware de referência está lá — a reconfirmar). **C4** Atende (LAN; acesso remoto exige exposição — ver D2). **C5** Atende (acesso físico sob controle do proprietário). **C6** Atende com ressalva (backup sob responsabilidade do proprietário). **C7** Atende com ressalva (o PC precisa estar ligado; reinícios e updates interrompem o mundo — mitigado pelo modo pausado/offline). **C8** Não atende (um PC, um universo por vez, sem redundância). **C9** Atende.
- Veredito: base do desenvolvimento e do universo do proprietário. Não basta sozinho para R-NET-09 (o jogo não pode exigir o PC ligado quando houver servidor remoto).

### D2. VPS (Hetzner, DigitalOcean, Linode e similares)

- **C1** Atende com ressalva (ordem de grandeza de US$ 4–6/mês para um VPS pequeno; confirmar na data da decisão — preços mudam). **C2** Atende. **C3** Atende com ressalva (recursos dedicados; latência depende da região — escolher região próxima aos jogadores). **C4** Atende. **C5** Atende. **C6** Atende (backups e snapshots do provedor + backup da aplicação). **C7** Atende com ressalva (exige operação: updates, firewall, backup — trabalho da equipe, não do proprietário). **C8** Atende (vários universos por VPS; escalar é subir de plano). **C9** Atende.
- Veredito: opção remota primária. É o complemento de D1 para satisfazer R-NET-09.

### D3. PaaS (Fly.io, Railway, Render e similares)

- **C1** Atende com ressalva (free tier existe, com limites; custo cresce com uso). **C2** Atende. **C3** Atende com ressalva. **C4** Atende. **C5** Atende. **C6** Atende com ressalva (o free tier costuma dormir ou escalar para zero — ruim para um mundo persistente; persistência em SQLite exige volume persistente, geralmente pago). **C7** Atende (zero operação de servidor; deploy a partir do git). **C8** Atende com ressalva. **C9** Atende.
- Veredito: reavaliar se a operação do VPS virar um fardo. Não é a base da primeira fatia (o sleep do free tier conflita com o mundo persistente).

### D4. Oracle Cloud Free Tier (Always Free)

- **C1** Atende ($0, com limites). **C2** Atende. **C3** Atende com ressalva (recursos pequenos; latência depende da região). **C4** Atende. **C5** Atende. **C6** Atende com ressalva. **C7** Atende com ressalva (exige operação como um VPS; cadastro com fricção). **C8** Atende com ressalva. **C9** Atende com ressalva.
- Veredito: alternativa de custo zero válida, a avaliar se o VPS pago for descartado. Não é a base recomendada (fricção de cadastro e limites).

**Recomendação provisória (D): dois estágios.** Estágio 1 (desenvolvimento, primeira fatia jogável e universo do proprietário): servidor local no PC do proprietário (D1) + VPS pequeno (D2) como opção remota quando o PC estiver desligado. Estágio 2 (hospedado, quando houver vários universos/jogadores): VPS (D2) como base, com PaaS (D3) reavaliado se a operação virar fardo. O jogo básico nunca exige serviço pago (R-NET-12): o servidor local sempre funciona. A escolha de provedor e plano precisa ser confirmada com custo medido na data da decisão.

**Requisitos de deploy (para a implementação futura):** um comando documentado para build e servidor (o roteiro do SENTINEL para a Fase 03 exige checkout do SHA exato + comando documentado); o servidor precisa rodar no hardware de referência; TLS via proxy reverso no caso hospedado (Caddy ou Nginx); logs estruturados sem segredos; backup automático do save.

## 8. Recomendação consolidada (provisória)

| Camada | Recomendação provisória | Alternativa se a hipótese falhar |
|---|---|---|
| Servidor autoritativo | Node.js + TypeScript | Go (se o tick não couber no orçamento) |
| Transporte | WebSocket (wss) | WebTransport (quando amadurecer) |
| Saves | SQLite (um arquivo por universo) + export JSON versionado | PostgreSQL (fase hospedada multi-universo) |
| Hospedagem | Estágio 1: PC do proprietário + VPS pequeno; Estágio 2: VPS | PaaS (se a operação do VPS virar fardo) |
| Voz (futuro) | WebRTC (quando a voz entrar no escopo) | — |

Cada item é recomendação provisória, a confirmar por CORE (linguagem/arquitetura), SENTINEL (G1/G2) e aceite executivo da Érica, com palavra final do Myster. Nada aqui é decisão.

## 9. Interface cliente-servidor — fechamento PENDENTE do CORE

**Status: PENDENTE.** O fechamento da interface cliente-servidor (envelope de mensagens, versão de protocolo, tipos de evento, handshake de autenticação, protocolo de snapshot/ressincronização) depende do CORE e será definido em `docs/ARCHITECTURE.md` (PLANO-FASE-00). Este documento registra os requisitos que a interface precisa satisfazer — a NETWORK não define o esquema:

1. Projeção por destinatário (R-NET-03): o servidor decide, por cliente, o que enviar; o envelope precisa carregar o subconjunto visível/perceptível daquele jogador.
2. Reconexão e ressincronização (R-NET-05): handshake que devolve snapshot + eventos desde o snapshot; o cliente nunca assume estado.
3. Idempotência (R-NET-06): cada ação carrega um id único; o servidor rejeita replays; compras e transferências não duplicam.
4. Versionamento de protocolo (R-NET-07): cada mensagem carrega a versão; o servidor rejeita versões incompatíveis com mensagem clara.
5. Validação (R-NET-10): tamanho e frequência por mensagem; autenticação e autorização por ação; nada do cliente é confiável.
6. Separação transporte/protocolo: o envelope não depende do WebSocket; a troca de transporte não reescreve a lógica do jogo.
7. Observabilidade: cada mensagem carrega identificadores suficientes para log e diagnóstico sem expor segredos.

Quando o CORE publicar a proposta de interface, a NETWORK revisa este documento e registra a conformidade (ou a divergência) aqui, antes do aceite da Fase 00.

## 10. Protocolo de medição

**Nenhum teste foi executado nesta fase. Este protocolo precisa de aprovação antes de qualquer execução (PLANO-FASE-00).**

Nota: como nenhum teste foi executado nesta fase, as comparações das §4–§7 não declaram cenário, resolução, navegador e hardware — não há medição a declarar. Cada medição futura declara todos esses itens (P-MED-01/P-MED-02).

### 10.1 Regras de declaração (toda medição declara)

- **P-MED-01 — Cenário:** mapa, número de jogadores, número de NPCs/entidades, hora do dia, ações executadas.
- **P-MED-02 — Ambiente:** hardware (referência a reconfirmar: i5-10400F, 32 GB de RAM, RTX 3050 de 6 GB), navegador (nome e versão), resolução, rede (localhost / LAN / internet, com RTT medido) e localização do servidor.
- **P-MED-03 — Commit e comando:** SHA exato do checkout, comando documentado de build e de servidor, e os números brutos (sem percentuais inventados).
- **P-MED-04 — Métricas:** tempo de tick (ms, p50/p95/p99), frame time (ms, p50/p95/p99), FPS (só como medido), latência de entrada até resposta visível, RTT de rede (p50/p95), mensagens/s (entrada/saída), bytes/s (entrada/saída), CPU %, RAM, e tempo de tick por módulo (ROADMAP §26).
- **P-MED-05 — 60 FPS:** só declarar após medir frame time no cenário registrado, com hardware, navegador, resolução e cenário (DECISIONS AX2D-013).

### 10.2 Bateria de testes (a aprovar antes de executar)

| Teste | O que mede | Critério de aceite (a confirmar com o CORE) |
|---|---|---|
| T-NET-01 | 4 clientes conectados, parados no mesmo mapa | Baseline de tick, RTT e banda; sem divergência de estado |
| T-NET-02 | 4 clientes andando em 8 direções ao mesmo tempo | Tick dentro do orçamento; RTT estável; todos veem as mesmas posições autoritativas |
| T-NET-03 | 4 clientes em mapas/atividades diferentes | Replicação seletiva: banda por cliente cai em relação ao mesmo mapa |
| T-NET-04 | Reconexão (derrubar um cliente e reconectar) | Ressincronização completa; sem duplicação e sem perda de itens |
| T-NET-05 | Latência/perda simuladas (+100 ms, 2% de perda) | Sem dessincronização; jogo segue jogável |
| T-NET-06 | Reinício do servidor | Persistência após reinício; sem duplicação de objetos ou pagamentos |
| T-NET-07 | Orçamento de tick com a fatia da Fase 03 carregada | Tick dentro do orçamento definido pelo CORE |
| T-NET-08 | 60 FPS no cenário registrado | Frame time medido; hardware, navegador, resolução e cenário registrados |

### 10.3 O que este protocolo não cobre

- A taxa exata de tick e o orçamento de tick (decisão do CORE, a medir).
- Os cenários exatos da Fase 03 (rua + interior) — serão fixados quando a fatia for definida.
- A voz por proximidade (futura) e a IA generativa (futura) — precisam de protocolos próprios quando entrarem no escopo.

## 11. Custo e licenças

Software recomendado: custo $0 em todos os itens (licenças a confirmar na versão exata usada, e a registrar conforme ARCHITECTURE §2).

| Componente | Licença (a confirmar na versão exata) | Custo |
|---|---|---|
| Node.js | MIT | $0 |
| TypeScript | Apache-2.0 | $0 |
| ws (WebSocket) | MIT | $0 |
| uWebSockets.js (alternativa de transporte) | Apache-2.0 | $0 |
| SQLite | Domínio público | $0 |
| better-sqlite3 / node:sqlite (driver) | MIT | $0 |
| Caddy (proxy reverso / TLS) | Apache-2.0 | $0 |
| Nginx (proxy reverso / TLS, alternativa) | BSD-2-Clause | $0 |

Hospedagem (ordem de grandeza; confirmar na data da decisão): PC do proprietário R$0 marginal; VPS pequeno ~US$ 4–6/mês; PaaS com free tier limitado (sleep; volume persistente geralmente pago); Oracle Free Tier $0 com limites. Nenhum serviço pago é exigido para o jogo básico (R-NET-12).

## 12. Hipóteses e perguntas em aberto

**Hipóteses (a confirmar por medição ou decisão):**

- H-NET-01: Node.js + TypeScript é o melhor runtime de servidor para este projeto.
- H-NET-02: WebSocket basta para a primeira fatia jogável; WebTransport não é necessário agora.
- H-NET-03: SQLite basta para um universo privado (um arquivo por universo).
- H-NET-04: taxa de tick em torno de 20 Hz (hipótese comum para cooperativo 2D; a taxa exata é decisão do CORE com base no orçamento medido).
- H-NET-05: os 4 jogadores costumam estar na mesma região/rede (RTT baixo); o jogo é para amigos, não exige baixa latência global.

**Perguntas em aberto:**

- Q-NET-01 (proprietário): o primeiro servidor hospedado vive só no PC dele, ou já começa com um VPS? (Afeta o plano de hospedagem.)
- Q-NET-02 (Érica/proprietário): a voz por proximidade entra em alguma fase, e quando? (Afeta a introdução do WebRTC.)
- Q-NET-03 (Érica/proprietário): a IA generativa é só no servidor, e há orçamento para chamadas de API (ou só local)? (Afeta rede de saída e custo.)
- Q-NET-04 (CORE): um servidor por universo, ou vários universos privados no mesmo host desde o início? (Afeta o modelo de escala.)
- Q-NET-05 (CORE): qual a taxa exata de tick e o orçamento de tick? (A NETWORK mede; o CORE decide.)
- Q-NET-06 (CORE): fechamento da interface cliente-servidor — pendente (§9).
- Q-NET-07 (proprietário): planta da casa alugada e escala do mapa (pendências registradas no plano) — afetam os cenários de teste de rede da Fase 03.

## 13. Rastreabilidade e o que este documento não decide

- Requisitos → §2 (com fonte em cada linha).
- Recomendações → §8 (cada uma ligada aos critérios da §3).
- Medição → §10 (protocolo a aprovar; nenhum teste executado).
- Não decide: linguagem/renderização do cliente (CORE); interface cliente-servidor (§9, pendente do CORE); escala do mapa, planta da casa, capital e kit (pendências do proprietário); stack final (Érica registra em `docs/DECISIONS.md` após o aceite executivo, com palavra final do Myster).

---
*Dono: NEXUS (NETWORK). Fase 00 — somente planejamento. Nenhum teste de desempenho foi executado; os protocolos da §10 precisam de aprovação antes de qualquer execução. Nenhuma afirmação de 60 FPS neste documento.*
