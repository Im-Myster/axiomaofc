# 06 — Finanças, patrimônio, polícia e justiça

## 1. Mecânica 38 — sistema financeiro

Escopo recuperado: sistema bancário, investimentos, bolsa e patrimônio.

Esses elementos precisam funcionar como partes conectadas da economia do mundo. O jogador deve conseguir acompanhar sua situação financeira e patrimonial, além das participações em negócios.

### Áreas do sistema

- bancos e serviços bancários;
- movimentação financeira;
- investimentos;
- mercado de ações/bolsa;
- patrimônio individual;
- patrimônio empresarial;
- participação em empresas e holdings.

**Pendente:** instituições, produtos bancários, regras de risco, instrumentos de investimento, taxas, prazos, impostos, volatilidade e fórmulas. Não estabelecer valores ou retornos sem decisão documentada.

## 2. Mockup financeiro

~~~text
┌──────────────────────── FINANÇAS ───────────────────────────┐
│ Titular: __________________________                         │
│                                                            │
│ Contas e bancos                                             │
│ Investimentos                                              │
│ Bolsa / participações                                      │
│ Patrimônio pessoal                                         │
│ Patrimônio dos negócios                                    │
│                                                            │
│ Histórico: operações, entradas, saídas e resultados         │
└────────────────────────────────────────────────────────────┘
~~~

## 3. Mecânica 37 — sistema jurídico, polícia e justiça

Escopo recuperado:

- sistema jurídico;
- polícia;
- investigação criminal;
- justiça.

O sistema deve tratar ocorrências e conflitos como situações do mundo, com pessoas, fatos e registros. A justiça não deve ser apenas uma tela de escolha sem relação com os acontecimentos.

### Fluxo geral de ocorrência

~~~mermaid
flowchart TD
    A["Ocorrência no mundo"] --> B["Registro e investigação"]
    B --> C["Reunião de informações e evidências"]
    C --> D["Encaminhamento à autoridade competente"]
    D --> E["Processo e decisão"]
    E --> F["Consequências no mundo"]
~~~

O fluxo acima é uma estrutura de implementação, não uma definição de legislação, penas ou procedimentos reais.

**Pendente:** legislação do universo, tipos de ocorrência, procedimentos policiais, regras de prova, tribunais, advocacia, penas e recursos.

## 4. Integrações

- Negócios: contratos, propriedade e disputas.
- Finanças: patrimônio, investimentos e prejuízos.
- NPCs: envolvidos, testemunhas, profissionais e autoridades.
- Mundo físico: locais, objetos e registros associados às ocorrências.
- Conquistas: marcos jurídicos ou investigativos quando efetivamente definidos.

## 5. Critérios de aceite

- Patrimônio pessoal e empresarial pode ser consultado separadamente.
- Operações financeiras possuem histórico.
- Investimentos e bolsa são sistemas próprios, não apenas um saldo.
- Ocorrências policiais e jurídicas têm origem no mundo.
- Investigações e decisões produzem consequências rastreáveis.
- As regras detalhadas não são inventadas antes de serem definidas.
