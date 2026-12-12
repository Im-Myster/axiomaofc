# 11 — Mobilidade, mundo aberto e cultura

## 1. Mundo aberto e deslocamento

O mundo deve ser aberto, contínuo e grande. Cidades são conectadas, fazendas possuem grande extensão e deslocamentos podem demorar. A distância deve fazer parte da experiência, não ser anulada por teleporte ou viagens instantâneas.

Durante viagens, o jogador pode precisar se hospedar. Foram citados hotéis, pousadas e camping, além da possibilidade de dormir em sítios onde esteja investigando. Esses locais podem estar associados a presenças como eguns ou kiumbas.

## 2. Mecânica 39 — veículos, transporte e logística

### Escopo aprovado

Veículos são objetos físicos do mundo. O jogador pode:

- comprar veículos novos e usados;
- dirigir e utilizar transporte público;
- obter e manter a documentação do veículo e a habilitação necessária;
- transportar compras, malas, caixas e equipamentos;
- guardar objetos no porta-malas;
- lidar com desgaste e manutenção;
- restaurar veículos usados;
- utilizar oficinas;
- planejar viagens e hospedagens;
- operar uma transportadora;
- desenvolver veículos próprios.

### Veículos próprios

A criação de veículos pode envolver diferentes partes e sistemas:

- motor;
- estrutura;
- eletrônica;
- painel;
- software.

A fabricação e manutenção de veículos devem reutilizar a interação física e a fabricação livre, sem criar um sistema de objetos desconectado.

### Fluxo de viagem

~~~mermaid
flowchart TD
    A["Definir destino"] --> B["Escolher veículo ou transporte público"]
    B --> C["Preparar carga e bagagem"]
    C --> D["Verificar condição do veículo"]
    D --> E["Percorrer a rota"]
    E --> F{"Chegou ao destino?"}
    F -- "Não" --> G["Parada, manutenção ou hospedagem"]
    G --> E
    F -- "Sim" --> H["Descarregar e continuar a atividade"]
~~~

### Mockup de veículo

~~~text
┌──────────────────────── VEÍCULO ────────────────────────────┐
│ Modelo: ________________________                            │
│ Condição: ______________________                            │
│ Manutenção: ____________________                            │
│                                                            │
│ Porta-malas                                                 │
│ [Malas] [Caixas] [Compras] [Equipamentos]                   │
│                                                            │
│ Sistemas: motor • estrutura • eletrônica • painel • software│
│ [Inspecionar] [Carregar] [Dirigir] [Manutenção]              │
└────────────────────────────────────────────────────────────┘
~~~

## 3. Mecânica 57 — cultura e entretenimento

Escopo aprovado:

- cultura;
- entretenimento;
- mídia;
- eventos;
- música;
- cinema;
- esportes;
- e-sports;
- gastronomia;
- turismo;
- hobbies;
- relações sociais;
- empresas culturais.

Esses elementos devem existir como parte da vida do mundo e da economia. O sistema deve permitir atividades e participação do jogador, além da existência de empresas e eventos culturais.

## 4. Mockup de agenda cultural

~~~text
┌────────────────────── AGENDA DA CIDADE ─────────────────────┐
│ Eventos                                                    │
│ Música • Cinema • Esportes • E-sports                       │
│ Gastronomia • Turismo • Encontros • Hobbies                 │
│                                                            │
│ Mídia e empresas culturais                                 │
│ [Consultar programação] [Participar] [Organizar]            │
└────────────────────────────────────────────────────────────┘
~~~

## 5. Critérios de aceite

- Cidades são conectadas em um mundo aberto grande e contínuo.
- Fazendas e regiões possuem escala suficiente para deslocamentos demorados.
- Hospedagem e camping podem fazer parte de viagens.
- O jogador pode dormir em locais investigados, inclusive sítios associados a eguns ou kiumbas.
- Veículos são objetos físicos com carga, desgaste, manutenção, documentação e habilitação.
- Compras, malas, caixas e equipamentos podem ser transportados no porta-malas.
- Veículos usados podem ser restaurados.
- Oficinas e transportadoras possuem função no mundo.
- A criação de veículos próprios inclui motor, estrutura, eletrônica, painel e software.
- Cultura, mídia, eventos, música, cinema, esportes, e-sports, gastronomia, turismo, hobbies, relações e empresas culturais possuem representação jogável.
