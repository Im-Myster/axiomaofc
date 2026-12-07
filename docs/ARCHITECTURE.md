# Valder Engine — arquitetura para navegador

**AXIOMA 2D • Fundação documental • 07/12/2026**

Fonte: AXIOMA_PROMPT_MESTRE.md (03/12/2026), consolidada para a edição navegador em 07/12/2026. Requisitos não equivalem a implementação. Em conflitos, DECISIONS.md e as decisões mais recentes do proprietário prevalecem.

A Valder Engine é o conceito de motor modular do projeto, independente do conteúdo AXIOMA. A edição anterior de C++/SDL/Vulkan e Godot não é baseline. Muse/CORE devem apresentar decisão técnica comparativa para renderização 2D, linguagem, tooling, servidor e armazenamento. Proposta inicial a validar: cliente JS/TS com Canvas/WebGL e servidor autoritativo Node.js ou alternativa justificada; não é stack aprovada. Usar bibliotecas permitidas com licença registrada. Não iniciar engine 3D nem depender de plataforma paga para o jogo básico.

### 4.1 Núcleo

ECS próprio; IDs persistentes; componentes tipados; agendamento; relógio autoritativo; eventos; gerenciamento de memória e recursos; tarefas concorrentes com ownership claro; configuração; serialização versionada; logs estruturados; diagnóstico; profiler; regiões; APIs entre módulos; extensões; tratamento de erros. Evitar dependências circulares. Separar renderização do estado autoritativo.

Organizar módulos Valder Core, Graphics, Physics, Chemistry, Biology, Spiritual, Intelligence, Electronics, Computing, Robotics, Economy, Society, Narrative, World, Procedural, Time, Audio, Network, Storage, Construction e Knowledge. Cada módulo possui responsabilidade, contrato, dados, testes e orçamento de processamento. Não criar módulos vazios apenas para aparentar progresso.

### 4.2 Integração e escalabilidade

Usar ticks fixos para simulações essenciais, frequências reduzidas para sistemas lentos, snapshots para renderização, filas de comandos validados, registro de eventos causais e sementes reproduzíveis onde aplicável. Não exigir determinismo binário entre plataformas para toda física; o servidor é a autoridade. Implementar carregamento por chunks, interesse espacial e níveis de detalhe de simulação. Medir antes de otimizar. Evitar simulação molecular integral. Uma interferência espiritual deve poder alterar um circuito, desligar refrigeração e causar falha de contenção por regras compartilhadas, sem sequência narrativa obrigatória.

## 22. Ferramentas de criação e segurança

Editores próprios de mapas, tiles, personagens, entidades, comportamento, materiais, circuitos, construção, energia, narrativa com acesso restrito, partículas e áudio; inspetor ECS, debugger, profiler, monitor de memória, testes multiplayer. Compartilhar formatos reais do motor. Implementar gradualmente quando necessários para produção, não criar telas vazias.

Validar mensagens, tamanho, frequência, autenticação, autorização, concorrência, ações, scripts, mods e resultados de IA. Sandboxes com limites e isolamento; proteção de credenciais, logs sem segredos, backups testados, integridade de saves, migrações e rollback. Não expor execução arbitrária no host, não confiar em clientes, não commitar credenciais. Não copiar conteúdo protegido. Dependências e assets com licenças registradas. Não exigir serviços pagos para executar o jogo básico.

## Layout proposto quando existir implementação
- engine/ — núcleo, simulação, renderização e contratos compartilhados
- game/client/ — entrada, UI, apresentação e rede web
- game/server/ — autoridade, persistência e rede
- game/content/ — conteúdo público sem segredos
- assets/ — sprites, tilesets, atlas, áudio, fontes e referências licenciadas
- tools/, tests/, benchmarks/, scripts/, configs/ — somente quando houver conteúdo real
- docs/ — decisões e evidências; dados privados fora do repositório

Um comando documentado deverá iniciar ambiente de teste; build e servidor independentes. Browser smoke test, unidade, integração, rede e perfis de desempenho com ambiente identificado. Não usar diretórios vazios como progresso.