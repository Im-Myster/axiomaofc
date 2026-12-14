# Sequência de desenvolvimento e validação

[Índice](../README.md) · [Grafo](00_GRAFO_E_INVENTARIO.md)

A ordem é proposta de produção por dependência, não a ordem em que as ideias foram discutidas. Cada fatia tem uma experiência observável. Não é autorização para começar implementação nem reaproveitar código legado. Cenas, contratantes, valores e condições não aprovadas não viram cânone por aparecer aqui.

| Fase | Escopo e dependência | Demonstração para avançar |
| --- | --- | --- |
| 00 — Mundo mínimo | Estado do universo, objetos, câmera 2D inclinada, malha e persistência. Núcleo cooperativo, relógio e entrada/reentrada. | Quatro clientes no mesmo universo, reentrada com mesma casa e sem duplicação. Contrastar câmera jogável e vista de editor; testar os modos de presença. |
| 01 — Chegada | Prólogo não jogável, transição à mudança, casa vazia, caminhão, mãos/bolsos, roupa/recipientes, transporte solo e cooperativo, montagem e posicionamento. Depende da 00. | Deixar o sofá com dois jogadores, montar peça desmontada, girar móvel fora dos eixos, fechar/reabrir e conferir o mesmo estado. |
| 02 — Casa habitável | Alimentação, água, luz, higiene e sono; quadro no cômodo dedicado; instalações existentes e primeira reforma desenhada e executada. Depende de 01. | Registrar plano sem abrir parede; completar trecho trabalhando fisicamente. Fazer rotina doméstica; confirmar sono 4/4 e retomada normal ao primeiro despertar. |
| 03 — Banco e primeiras compras | Dinheiro físico, documento e carteira, agência, cartão postal, compra, estoque, boleto, entrega Full, atendimento e estorno. Depende de 01, 02 e calendário. | Rodar compra atendida e compra com três tentativas falhas; provar encomenda física e estorno único. |
| 04 — Bancada e primeiro caso | Computador por peças, disco e pendrive, contratação de internet e cabeamento, ValderOS, ValderScript, instrumentação, CAD e impressão 3D. Depois, primeiro contrato técnico com possível desdobramento sobrenatural. | Montar, programar e testar instrumento próprio. Coletar um caso sem transformar sinal em diagnóstico automático. |
| 05 — Cidade e território | NPCs, comércio autônomo, saúde/consulta, veículos, trânsito, viagem/hospedagem, trabalho, educação inicial e contratos. Depende das bases de objetos, economia e tempo. | Viagem com carga e hospedagem preserva posição, recursos e agenda; consulta revela um diagnóstico que antes não estava na UI; NPC presta serviço sem roteiro fixo. |
| 06 — Produção e instituições | Construção de sede e obras, agronegócio/indústria, logística, bancos e investimento avançados, empresas hierárquicas, governo/justiça, mídia e cultura. | Rastrear um lote completo e uma obra contratada; eleição e jornal refletem acontecimentos persistentes. |
| 07 — Profundidade de campanha | Pesquisa científica, indústria avançada, espiritualidade e conhecimento de maior profundidade, autonomia institucional e exploração a longo prazo. | Provar requisito por domínio; fenômenos e rituais ficam ficcionais; resultados de pesquisa e tecnologia entram no mundo com histórico. |
| 08 — Marcos distantes | Astronomia avançada, exploração espacial, IA avançada e eventual Shiyori IA in-game. | Sem liberar no início. Demonstrar dependências tecnológicas, infraestrutura e artefatos persistentes. |
| Transversal — Conquistas | Eventos internos estáveis desde as primeiras fatias; integração Steam só com a plataforma configurada. | Desbloqueio individual e cooperativo sem duplicação, sincronização tardia e segredo preservado. |

## Como validar uma fatia

1. **Verificar entrada normal:** fluxo real de jogo, não só chamada de função. Descrever cena, participantes, estado inicial e resultado.
2. **Validar o oposto:** mão ocupada, falta de ferramenta, objeto colidindo, campainha não atendida, personagem acordado ou fornecimento interrompido. Bloqueios precisam ser visíveis e não corromper estado.
3. **Verificar concorrência e retomada:** dois participantes tentando o mesmo objeto, salvamento/reentrada durante a cena e entregas sem duplicação.
4. **Separar proposta de evidência:** mockup não é implementação, teste local não é aceite, e funcionalidade de um domínio não aprova outros.
5. **Aceitar por etapa:** não iniciar a expansão dependente antes de ter uma fatia verificável, sem impor que toda Valdéria esteja pronta para testar a mudança.
