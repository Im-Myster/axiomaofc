# Roadmap cumulativo

**AXIOMA 2D • Fundação documental • 07/12/2026**

Fases propostas, não prazos nem entregas implementadas. Fase 00: fundação documental, recuperação de referência e cânone, capacidade de execução de agentes, decisão de stack. Fases 01/02: fundação visual e tecnológica em paralelo quando contratos permitem. Fase 03: vertical slice real com rua de Aurora, interior, movimento em oito direções, animações, colisões e objetos. Fase 04: quatro clientes e persistência. Fase 05: fundação da empresa, introdução jogável, comércio, instrumentos, computador e bancada reais. Fase 06: sistemas profundos. Fase 07: investigação causal completa. Fase 08: expansão regional e narrativa.

## 24. Roadmap cumulativo — implementação real

O escopo final é muito grande; as fases abaixo não são estimativas de prazo. Não reduzir o escopo completo a um MVP, mas usar entregas verticais verificáveis. A cada etapa, preservar a executabilidade, integração e evolução futura. Priorize jogabilidade antes de construir toda a infraestrutura de uma só vez.

| Versão | Entrega verificável |
|---|---|
| 0.0.1 — Fundação | Repositório, build, Valder Core, ECS, eventos, recursos, configuração, logs, testes e build web inicial. |
| 0.0.2 — Gráficos | Canvas do navegador, sprites, atlas, tilemap, câmera, zoom, mapas, iluminação inicial e ambiente com arte coerente. |
| 0.0.3 — Interação | Personagens animados, movimentação, colisões, portas, objetos, inventário, interiores e HUD inicial. |
| 0.0.4 — Cooperação | Servidor autoritativo, universo privado, quatro clientes, lobby, sincronização, reconexão e testes de rede. |
| 0.0.5 — Estado persistente | Saves, recuperação, objetos e interações persistentes, física básica, redes elétricas iniciais e tempo. |
| 0.0.6 — Inteligência | NPCs, memória, percepção, planejamento, primeira entidade, manifestações causais e percepção individual. |
| 0.0.7 — Primeira investigação | Empresa inicial, chamado, deslocamento, entrevista, instrumentos funcionais, pistas, fenômeno, resolução, pagamento e consequência. |
| 0.0.8 — Economia | Lojas, compras, contratos, despesas, funcionários iniciais, propriedade, reputação e finanças. |
| 0.0.9 — Ciência e espírito | Propriedades energéticas, experimento reproduzível, circuito funcional, primeira habilidade espiritual e integração entre motores. |
| 0.1.0 — Primeira versão integrada | Quatro amigos em Aurora, empresa, investigações completas, entidade inteligente, ciência/espiritualidade inicial, menu, HUD, áudio, saves e estabilidade verificável. |

### Expansão depois da primeira versão integrada

Manter backlog completo com dependências e critérios de aceite para mundo espiritual e morte cooperativa; ValderOS e programação; engenharia reversa, robótica, infraestrutura e automação; biologia e medicina; conhecimento e pesquisa avançada; sociedade autônoma; indústria e economia avançada; vida cotidiana; narrativa procedural e evolução regional; tempo anômalo; oceanos, espaço e dimensões; novos clientes e plataformas (navegador já é a plataforma inicial); ferramentas de edição e SDK de mods. Reordenar por dependências e valor de jogo, sem remover requisitos silenciosamente.

## 25. Critérios de aceite da primeira experiência completa

A primeira investigação cooperativa não será considerada pronta até que:

- Um servidor e quatro clientes se conectem e sincronizem personagens, objetos e estado do caso.
- Seja possível aceitar um contrato, deslocar-se, equipar instrumentos e investigar em conjunto ou separadamente.
- Uma entidade possua posição/estado e capacidade real de executar ao menos uma manifestação causal, observável por instrumentos quando cabível.
- Os investigadores obtenham evidências a partir dos estados simulados e possam decidir a resolução sem a resposta ser revelada automaticamente.
- A conclusão altere o estado persistente, incluindo pagamento, reputação e/ou consequência narrativa.
- Salvar, encerrar, reiniciar e reconectar preservem o estado; não dupliquem objetos ou pagamentos.
- Menus, controles, inventário e HUD sejam funcionais, claros e coerentes com a imagem aprovada.
- O jogo no navegador apresente personagens e ambientes com sprites reais, não apenas formas geométricas de depuração.
- Existam testes reproduzíveis, relatório de desempenho medido e lista explícita de limitações. A meta de 60 FPS não deve ser declarada atingida sem medições e hardware especificado.

## 26. Testes e qualidade

Criar testes de núcleo/ECS, eventos, serialização, concorrência, física, colisões, inventário, redes elétricas, eletrônica, IA, memória, comportamento, multiplayer, economia, geração, segurança, sandbox, integração de motores e migração de saves. Criar clientes automatizados para quatro participantes. Testar latência, perda e duplicação de pacotes, desconexão, reconexão, concorrência de inventário, reinicialização do servidor, falhas e recuperação de backups. Testar permissões e limites de scripts/IA. Medir CPU, RAM, GPU, rede, latência, frame time e tempo de tick por módulo, em cenários explicitados. Não inventar resultados ou percentuais de conclusão.

As versões originais indicam dependências e visão de longo prazo, não herança da versão cancelada. Muse deve reconciliar números de versão e sequência com fases executivas. Não cortar escopo silenciosamente.