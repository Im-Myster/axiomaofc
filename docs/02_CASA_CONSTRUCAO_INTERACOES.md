# Casa, construção, física e interações

## 1. Câmera e malha

A referência de câmera é inclinada, no estilo de Pokémon. Móveis podem girar livremente em 360 graus. A malha de construção usa unidades de 10 × 10 cm. A projeção visual final, escala e renderer ainda não estão fechados; não assumir uma tecnologia visual que não foi definida.

A planta da casa deve seguir a distribuição aprovada pelo proprietário. Correção aprovada: retirar os dois recuos superiores e deixar a parede superior reta, mantendo cômodos, portas e janelas. Não inventar distribuição ou reposicionar elementos por conta própria.

## 2. Mudança física

Após a cutscene, os personagens estão diante da casa alugada e do caminhão. Os jogadores descarregam, carregam, transportam e posicionam os objetos. A organização é uma atividade jogável.

Cada objeto possui dimensões e posição. A rotação, o apoio e a colisão devem ser coerentes. O posicionamento deve respeitar a malha e o espaço disponível.

## 3. Edição versus execução

O modo de edição permite planejar reformas, como quebrar paredes e inserir portas ou janelas. Porém, a edição não executa a obra. O personagem deve:
1. obter ferramentas e materiais;
2. deslocar-se ao local;
3. realizar fisicamente a ação;
4. gerar entulho ou peças removidas quando aplicável;
5. transportar ou descartar resíduos;
6. concluir as etapas e persistir o novo estado.

Ações podem ser interrompidas e retomadas.

## 4. Construção civil

O sistema inclui terrenos e propriedades, editor arquitetônico, construção por etapas, engenharia estrutural, vários pavimentos, materiais, ferramentas, máquinas, instalações elétricas e hidráulicas, decoração, reformas, demolição, licenças, estoque, logística, valorização imobiliária, profissionais NPC e construtoras.

O jogador pode construir sozinho, contratar uma construtora ou combinar os dois métodos.

## 5. Física e infraestrutura

A Mecânica 11 inclui física compartilhada, eletricidade, hidráulica, temperatura, som, campos eletromagnéticos, incêndio e infraestrutura subterrânea. A Mecânica 41 detalha geração e distribuição elétrica, água, saneamento e telecomunicações; ambos os escopos precisam compartilhar os mesmos estados, não gerar sistemas separados.

## 6. Interação universal

A Mecânica 28 é o motor comum para manipular, mover, instalar, desmontar, carregar, reparar e utilizar objetos. A ação considera alcance, orientação, espaço, estado do objeto e ferramenta necessária. Objetos desmontáveis precisam preservar suas partes e estados.

## 7. Mockup de reforma

~~~mermaid
flowchart TD
  A[Planejar no editor] --> B[Validar espaço e estrutura]
  B --> C[Obter ferramentas e materiais]
  C --> D[Personagem executa a obra]
  D --> E[Gerar resíduos e peças]
  E --> F[Remover ou armazenar]
  F --> G[Atualizar imóvel persistente]
~~~

~~~text
┌────────────────────── ÁREA DE CONSTRUÇÃO ──────────────────┐
│ Grade: 10 cm × 10 cm                                       │
│ Móvel selecionado: __________________________              │
│ Rotação: 0° ──────────────────────────────── 360°          │
│ Ação planejada: mover / girar / instalar                   │
│ Ação real: personagem executa no local                     │
└────────────────────────────────────────────────────────────┘
~~~

## 8. Critérios de aceite

- Rotação livre de móveis.
- Malha de 10 cm respeitada.
- A planta aprovada não é reinterpretada.
- Reformas exigem trabalho físico, ferramentas e materiais.
- Resíduos e etapas intermediárias persistem.
- O motor de interação é compartilhado entre todos os sistemas.
