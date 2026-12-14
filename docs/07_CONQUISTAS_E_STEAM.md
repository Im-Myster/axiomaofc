# Conquistas e Steam

[Índice](../README.md) · [Narrativa](12_NARRATIVA_E_PROGRESSAO.md) · [Roadmap](08_ROADMAP_E_VALIDACAO.md)

Myster definiu conquistas e intenção de publicar na Steam. O sistema interno é a fonte do desbloqueio; o adaptador para Steam comunica as conquistas selecionadas quando o aplicativo e seu catálogo estiverem configurados. A quantidade do brainstorm (300 internas e um recorte inicial menor na plataforma) é proposta, não limite verificado da Steam nem compromisso de publicação.

## Contrato de desbloqueio

```mermaid
flowchart LR
  A["Evento confirmado no jogo"] --> B["Condições e participantes"]
  B --> C["Gravar conquista ou progresso"]
  C --> D["Notificar se habilitado"]
  C --> E["Fila de sincronização Steam"]
  E --> F["Confirmar ou reprocessar sem duplicar"]
```

Conquistas têm ID interno estável, condição, versão, visibilidade e regra de participação. Uma conquista secreta não revela seu requisito na interface de jogo antes do desbloqueio. Ações válidas podem compor progresso por nível; duração de sessão sozinha não é objetivo. São exemplos do desenho: **Gambiarra que funciona** (primeiro dispositivo funcional), **Cada um faz sua parte** (caso com participação efetiva dos quatro), **Ninguém fica para trás** (ajuda em emergência), **Nossa primeira sede** (construção e inauguração), **Do outro lado do país** (expedição distante em grupo) e **Construímos o futuro** (tecnologia desenvolvida em cooperação). Exemplos de cada domínio ficam em sua especificação.

```text
CONQUISTAS | [Pessoais] [Cooperativas] [Progressivas] [Secretas]
Gambiarra que funciona     desbloqueada     dispositivo funcional
Nossa primeira sede        em andamento    construir → inaugurar
???                        secreta         condição oculta
Steam: sincronização pendente              [Tentar quando online]
```

## Testes propostos

- Receber evento repetido não concede a mesma conquista duas vezes.
- Participação efetiva é avaliada por pessoa, não só por estar conectada.
- Falha ou ausência da Steam não perde o progresso interno nem bloqueia gameplay.
- Catálogo e IDs são conferidos antes da publicação; tradução ou nome de exibição não alteram o identificador.
