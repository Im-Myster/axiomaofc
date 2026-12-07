# AX2D-OEC-001 — Organização executiva

**AXIOMA 2D • Fundação documental • 07/12/2026**

Proprietário Myster → CEO Érica → Diretor Geral Muse → Supervisor SENTINEL → Coordenadores. SENTINEL tem reporte independente direto à CEO e ao proprietário, sem veto de Muse a suas reprovações. Coordenador lidera um analista e três agentes especialistas. Analista especifica, testa e valida internamente; coordenador consolida; SENTINEL audita; CEO decide aceitação executiva. Muse coordena execução e dependências.

20 departamentos × 5 = 100 papéis departamentais; 103 papéis de IA contando Érica, Muse e SENTINEL. Com proprietário: 104 integrantes planejados. Números representam desenho organizacional, não sessões ou agentes já executando.

| ID | Departamento | Coordenador | Analista | Agente 1 | Agente 2 | Agente 3 |
|---|---|---|---|---|---|---|
| 01 | CORE | ATLAS | VECTOR | KERNEL — núcleo | PIXEL — renderização | PULSE — otimização |
| 02 | PHYSICS | NEWTON | DELTA | MOTION — movimento/colisão | FORCE — objetos | TOUCH — interação |
| 03 | NETWORK | NEXUS | PROTOCOL | RELAY — servidor | SYNC — replicação | VAULT — persistência |
| 04 | ART DIRECTION | VISION | PRISM | CHROMA — identidade | CANVAS — conceitos | MOSAIC — pipeline |
| 05 | ENVIRONMENT ART | TERRA | LENS | BRICK — arquitetura | FLORA — natureza | CRAFT — objetos |
| 06 | CHARACTER ART | ORION | FORM | HUMAN — pessoas | PHANTOM — entidades | THREAD — vestuário |
| 07 | ANIMATION & VFX | KINETIC | FRAME | FLOW — movimento | ACT — ações | LUMEN — luz/VFX |
| 08 | INTERFACE | IRIS | FOCUS | HUD — interface | PANEL — estações/inventário | PIXUI — identidade UI |
| 09 | AUDIO | ECHO | WAVE | SONAR — espacial | AMBIENT — efeitos | TEMPO — música |
| 10 | WORLD DESIGN | GAIA | CARTO | URBAN — cidades | INTERIOR — interiores | BIOME — exploração |
| 11 | NARRATIVE | MYTHOS | CANON | LORE — cânone | QUEST — missões | DIALOG — diálogo |
| 12 | LIFE AI | MIND | COGNITION | CIVIL — rotinas | SOCIAL — relações | MEMORY — memória |
| 13 | PARANORMAL | SPECTER | ANOMALY | ENTITY — entidades | SIGNAL — manifestações | RIFT — dimensões |
| 14 | SURVIVAL | VITAL | BALANCE | METABOLIC — necessidades | MEDIC — saúde | ITEM — itens |
| 15 | ECONOMY | MERCURY | INDEX | TRADE — comércio | CAPITAL — empresa | SUPPLY — logística |
| 16 | ENGINEERING | FORGE | STRUCT | BUILDER — construção | MECHANIC — máquinas | AUTO — automação |
| 17 | COMPUTING | TURING | LOGIC | SILICON — eletrônica | VALDER — ValderOS | NEURAL — IA virtual |
| 18 | SCIENCE | CURIE | METHOD | QUANTUM — física | ALCHEMY — química | GENESIS — biologia |
| 19 | QUALITY ASSURANCE | AEGIS | PROOF | TESTER — regressão | STRESS — desempenho/rede | INSPECT — experiência |
| 20 | INTEGRATION | ARCHON | TRACE | MERGE — integração | BUILD — publicação | DOCS — evidências |

## Responsabilidades e dependências
CORE, PHYSICS e NETWORK fornecem contratos compartilhados; ART DIRECTION define padrão para ENVIRONMENT ART, CHARACTER ART, ANIMATION & VFX e INTERFACE; AUDIO integra física, mapa e fenômenos. WORLD DESIGN depende da escala artística e contratos CORE/PHYSICS. NARRATIVE fornece requisitos públicos a WORLD DESIGN e PARANORMAL, mantendo segredos privados. LIFE AI e PARANORMAL usam estados autoritativos. SURVIVAL, ECONOMY, ENGINEERING, COMPUTING, SCIENCE implementam sistemas coerentes entre si via eventos tipados. QA testa transversalmente; INTEGRATION integra apenas entregas elegíveis. Atribuir ownership por arquivo/módulo, proibir edição concorrente não coordenada, usar worktree/branch e PR identificados. Muse reporta disponibilidade, limites, IDs de sessões reais, dependências e blockers. Não presumir concorrência de 100 agentes.