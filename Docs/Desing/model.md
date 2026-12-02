# Modelagem — Sistema de Pedidos de Restaurante

Baseado nas roles: **Mesa**, **Garçom**, **Cozinha**, **Gerente**.

Premissas assumidas (confirmadas ou inferidas na conversa):
- 1 pedido por mesa (comanda única, sem divisão por cliente).
- **Baixa de estoque ocorre quando a cozinha inicia o preparo do item** (status `em_preparo`).
- Pagamento detalha forma e valor, com suporte a múltiplos pagamentos por pedido.

## 1. MER (Modelo Conceitual)

Entidades, relacionamentos e cardinalidades, sem detalhar tipos de dados.

```mermaid
erDiagram
  MESA ||--o{ PEDIDO : "possui"
  GARCOM ||--o{ PEDIDO : "atende"
  PEDIDO ||--|{ ITEM_PEDIDO : "contém"
  ITEM_CARDAPIO ||--o{ ITEM_PEDIDO : "é pedido em"
  COZINHEIRO ||--o{ ITEM_PEDIDO : "prepara"
  PEDIDO ||--|{ PAGAMENTO : "é quitado por"
  ITEM_CARDAPIO }o--o{ INSUMO : "consome (ficha técnica)"
  GERENTE ||--o{ ITEM_CARDAPIO : "gerencia"
  GERENTE ||--o{ INSUMO : "gerencia"
  GERENTE ||--o{ FUNCIONARIO : "cadastra"
```

---

## 2. DER (Diagrama Lógico — atributos, PK/FK)

```mermaid
erDiagram
  FUNCIONARIO {
    int id_funcionario PK
    string nome
    string login
    string senha_hash
    string cargo "garcom | cozinheiro | gerente"
  }
  MESA {
    int id_mesa PK
    int numero
    int capacidade
    string status "livre | ocupada"
  }
  PEDIDO {
    int id_pedido PK
    int id_mesa FK
    int id_garcom FK
    string status "aberto | em_preparo | pronto | entregue | fechado"
    datetime data_abertura
    datetime data_fechamento
  }
  ITEM_CARDAPIO {
    int id_item_cardapio PK
    string nome
    string descricao
    decimal preco
    string categoria
    boolean ativo
  }
  ITEM_PEDIDO {
    int id_item_pedido PK
    int id_pedido FK
    int id_item_cardapio FK
    int id_cozinheiro FK
    int quantidade
    string status "pendente | em_preparo | pronto | entregue"
    string observacao
  }
  INSUMO {
    int id_insumo PK
    string nome
    decimal quantidade_estoque
    string unidade_medida
    decimal quantidade_minima
  }
  FICHA_TECNICA {
    int id_ficha_tecnica PK
    int id_item_cardapio FK
    int id_insumo FK
    decimal quantidade_necessaria
  }
  PAGAMENTO {
    int id_pagamento PK
    int id_pedido FK
    string forma_pagamento "dinheiro | credito | debito | pix"
    decimal valor
    datetime data_pagamento
  }

  MESA ||--o{ PEDIDO : ""
  FUNCIONARIO ||--o{ PEDIDO : "atende"
  PEDIDO ||--|{ ITEM_PEDIDO : ""
  ITEM_CARDAPIO ||--o{ ITEM_PEDIDO : ""
  FUNCIONARIO ||--o{ ITEM_PEDIDO : "prepara"
  ITEM_CARDAPIO ||--o{ FICHA_TECNICA : ""
  INSUMO ||--o{ FICHA_TECNICA : ""
  PEDIDO ||--|{ PAGAMENTO : ""
```

---

## 3. Diagrama de Classes

```mermaid
classDiagram
  class Funcionario {
    <<abstract>>
    +int id
    +String nome
    +String login
    -String senhaHash
    +autenticar(senha) bool
  }
  class Garcom {
    +criarPedido(mesa) Pedido
    +editarPedido(pedido)
    +finalizarAtendimento(pedido)
    +entregarPedido(itemPedido)
  }
  class Cozinheiro {
    +iniciarPreparo(itemPedido)
    +finalizarPreparo(itemPedido)
  }
  class Gerente {
    +cadastrarFuncionario(funcionario)
    +atualizarCardapio(item)
    +atualizarEstoque(insumo)
  }
  class Mesa {
    +int numero
    +int capacidade
    +String status
    +abrirPedido() Pedido
  }
  class Pedido {
    +String status
    +DateTime dataAbertura
    +DateTime dataFechamento
    +calcularTotal() decimal
    +fecharConta()
  }
  class ItemPedido {
    +int quantidade
    +String status
    +String observacao
  }
  class ItemCardapio {
    +String nome
    +decimal preco
    +String categoria
    +bool ativo
  }
  class Insumo {
    +String nome
    +decimal quantidadeEstoque
    +String unidadeMedida
    +debitar(quantidade)
  }
  class FichaTecnica {
    +decimal quantidadeNecessaria
  }
  class Pagamento {
    +String formaPagamento
    +decimal valor
    +DateTime dataPagamento
  }

  Funcionario <|-- Garcom
  Funcionario <|-- Cozinheiro
  Funcionario <|-- Gerente

  Mesa "1" --> "many" Pedido
  Garcom "1" --> "many" Pedido : atende
  Pedido "1" *-- "many" ItemPedido
  ItemCardapio "1" --> "many" ItemPedido
  Cozinheiro "1" --> "many" ItemPedido : prepara
  Pedido "1" *-- "many" Pagamento
  Gerente "1" --> "many" ItemCardapio : gerencia
  Gerente "1" --> "many" Insumo : gerencia
  Gerente "1" --> "many" Funcionario : cadastra
  ItemCardapio "many" -- "many" Insumo : FichaTecnica
  FichaTecnica --> ItemCardapio
  FichaTecnica --> Insumo
```
