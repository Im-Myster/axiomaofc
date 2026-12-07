# Plano da Fase 00: AXIOMA 2D

**Status:** aprovado em 07/12/2026 apenas para planejamento. A Fase 00 não autoriza implementação, instalações ou produção de sprites em escala.

## Escopo e operação

- Consolidar a fundação documental, recuperar as referências visuais, confirmar a capacidade da equipe e preparar a decisão de stack.
- Muse coordena até três frentes em paralelo, além da auditoria independente do SENTINEL. Os 20 departamentos são um organograma, não sessões ativas. WORLD DESIGN entra quando a escala for aprovada.
- Manter o projeto e os entregáveis no SSD do proprietário, na pasta de trabalho `D:\Axioma`. Muse coordena as entregas; Érica integra as alterações aprovadas na `main` do repositório oficial e confirma a sincronização da cópia local. Não sobrescrever trabalho de outra frente.
- O grid de 32 px e os sprites de 32×48 a 48×64 px são hipóteses, não medidas aprovadas.
- Referência de desempenho a reconfirmar antes da medição: i5-10400F, 32 GB de RAM e RTX 3050 de 6 GB. Comparações devem declarar cenário, resolução, navegador e hardware. Só afirmar 60 FPS após medir. Se um teste for necessário nesta fase, submeter antes o protocolo para aprovação.
- A casa inicial é a casa alugada em Aurora. Casa Hollow é outro local, reservado à investigação. Planta, escala do mapa, capital e kit iniciais seguem sem decisão. Eles não travam o planejamento, mas devem ser definidos antes de implementar o que depende deles.

## Primeira onda

| Frente | Responsável | Arquivo | Entregável e evidência | Dependência |
|---|---|---|---|---|
| CORE | ATLAS | `docs/ARCHITECTURE.md` | Comparativo de linguagem e renderização, proposta de arquitetura e protocolo de medição. Registrar custo, licenças, desempenho conhecido e hipóteses. | Reconfirmar hardware antes de medir. |
| NETWORK | NEXUS | `docs/STACK-NETWORK.md` | Comparativo de servidor autoritativo, transporte, saves e hospedagem, com critérios equivalentes e protocolo de medição. | Pode começar em paralelo; só o fechamento da interface cliente-servidor depende do CORE. |
| ARTE | VISION | `docs/ART_BIBLE.md` | Inventário de referências com origem e direitos de publicação; ficha de critérios para rua, interior, sprites, escala e leitura de dia e à noite. | A referência original foi localizada segundo o Muse. Confirmar o arquivo e a permissão de publicação com o proprietário; sem essa permissão, manter a imagem fora do Git público. |
| Auditoria | SENTINEL | Parecer em `docs/` | Parecer independente de G1 e G2 com evidência. G3 não se aplica aos documentos e segue pendente para a build. | Receber artefatos das frentes e identificar o commit auditado. |
| Direção geral | Muse | `docs/PLANO-FASE-00.md` | Consolidar o plano, confirmar a capacidade real, distribuir responsabilidades e encaminhar bloqueios. | Reportar impedimentos e decisões necessárias, sem marcar trabalho não verificado como concluído. |

Cada arquivo tem um responsável. CORE redige a arquitetura; NETWORK mantém seu comparativo separado. CORE e NETWORK recomendam a stack, SENTINEL revisa as evidências e Érica registra a decisão em `docs/DECISIONS.md` após o aceite executivo, com palavra final do Myster.

## Referência visual e item pendente

A direção aprovada é pixel art premium em 2D ortogonal: ruas retas, sem ponto de fuga, isometria ou 2.5D. A imagem da sede é referência de arte, não planta da casa inicial. Números do conceito não definem a economia do jogo. As imagens externas são complementares e não serão incorporadas como assets sem licença. A ficha visual pode avançar em planejamento; a régua de produção da Fase 01 só fecha com a referência principal confirmada.

## Fechamento e próxima entrega

1. Receber os dois comparativos de stack e seus protocolos de medição.
2. Registrar a situação das referências e o parecer independente G1/G2.
3. Obter aceite executivo da Fase 00.
4. Só após autorização, iniciar as Fases 01 e 02 em paralelo. Na Fase 03, testar no navegador real a rua e o interior, o movimento em oito direções, as colisões, a porta com E, um objeto interativo, o sprite animado e a câmera. Registrar o commit, o ambiente e as evidências em captura ou vídeo.
