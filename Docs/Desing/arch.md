# Arquitetura MVC

```text
                             USUÁRIOS
     ┌─────────────┬─────────────┬──────────────┬──────────────┐
     │   Garçom    │  Cozinheiro │   Gerente    │     Mesa     │
     │ (Tablet)    │ (Monitor)   │ (Painel Web) │ (QR Code)    │
     └──────┬──────┴──────┬──────┴──────┬───────┴──────┬───────┘
            │             │             │              │
            ▼             ▼             ▼              ▼
                 ================================
                         VIEW (React)
                 ================================
            │             │             │
            └─────────────┼─────────────┘
                          │ HTTP/WebSocket
                          ▼
                =========================
                     CONTROLLERS
                =========================

 PedidoController
 MesaController
 CardapioController
 CozinhaController
 EstoqueController
 PagamentoController
 FuncionarioController

                          │
                          ▼

                =========================
                         MODELS
                =========================

 Pedido
 Mesa
 ItemPedido
 ItemCardapio
 Funcionario
 Insumo
 FichaTecnica
 Pagamento

                          │
                          ▼

                =========================
                      BANCO DE DADOS
                =========================

 PostgreSQL / MySQL
```

---

# Fluxo de um pedido

```text
GARÇOM

Seleciona mesa
      │
      ▼
View (Tela do Garçom)
      │
      ▼
PedidoController
      │
      ▼
Pedido Model
      │
      ▼
Banco de Dados

Pedido criado
Status = ABERTO
```

Depois:

```text
Garçom adiciona Pizza

View
 │
 ▼
PedidoController
 │
 ▼
ItemPedido Model
 │
 ▼
Banco

Status = PENDENTE
```

---

# Fluxo da cozinha

Quando existir um ItemPedido pendente:

```text
Monitor da Cozinha

Lista pedidos pendentes
        │
        ▼
CozinhaController
        │
        ▼
ItemPedido Model
        │
        ▼
Banco
```

Quando o cozinheiro clicar em **Iniciar preparo**:

```text
View

    │
    ▼

CozinhaController

    │
    ├────────► muda status do ItemPedido
    │          para EM_PREPARO
    │
    └────────► EstoqueModel
                    │
                    ▼
          consulta Ficha Técnica
                    │
                    ▼
         desconta ingredientes
```

Esse fluxo implementa exatamente a regra definida no projeto: **a baixa do estoque ocorre quando o item entra em preparo**. 

---

# Quando o prato fica pronto

```text
Cozinheiro

Clique em "Pronto"

        │
        ▼

CozinhaController

        │
        ▼

ItemPedido.status = PRONTO

        │
        ▼

WebSocket

        │
        ▼

Tablet do Garçom recebe atualização
```

Assim o garçom não precisa ficar atualizando a tela.

---

# Entrega

```text
Garçom

Entregar pedido

      │
      ▼

PedidoController

      │
      ▼

ItemPedido.status = ENTREGUE
```

Se todos os itens estiverem entregues:

```text
Pedido.status = ENTREGUE
```

---

# Pagamento

```text
Garçom

Fechar conta

      │
      ▼

PagamentoController

      │
      ▼

Pagamento Model

      │
      ▼

Banco
```

Após confirmar o pagamento:

```text
Pedido.status = FECHADO

Mesa.status = LIVRE
```

---

# Onde fica cada responsabilidade

| Camada         | Responsabilidade                            | Exemplos                                             |
| -------------- | ------------------------------------------- | ---------------------------------------------------- |
| **View**       | Interface do usuário                        | Tela do garçom, cozinha, gerente e mesa              |
| **Controller** | Recebe ações do usuário e coordena a lógica | Criar pedido, iniciar preparo, registrar pagamento   |
| **Model**      | Regras de negócio e acesso aos dados        | Pedido, Estoque, Pagamento, ItemPedido, FichaTécnica |
| **Banco**      | Persistência                                | PostgreSQL/MySQL                                     |

---

# Organização de pastas (React + Python)

```text
projeto-restaurante/

frontend/
│
├── src/
│   ├── views/
│   │     Pedido/
│   │     Cozinha/
│   │     Gerente/
│   │     Mesa/
│   │
│   ├── components/
│   ├── services/
│   └── routes/

backend/
│
├── controllers/
│      PedidoController.py
│      MesaController.py
│      CozinhaController.py
│      EstoqueController.py
│      PagamentoController.py
│      FuncionarioController.py
│
├── models/
│      Pedido.py
│      Mesa.py
│      ItemPedido.py
│      ItemCardapio.py
│      Insumo.py
│      FichaTecnica.py
│      Pagamento.py
│      Funcionario.py
│
├── services/
│      PedidoService.py
│      EstoqueService.py
│      PagamentoService.py
│
├── database/
│
└── app.py
```

## Visão geral da comunicação

```text
        React (View)
              │
              ▼
      Controllers (API)
              │
              ▼
   Services (Regras de Negócio)
              │
              ▼
        Models (ORM)
              │
              ▼
        Banco de Dados
              ▲
              │
      WebSocket (tempo real)
              │
              ▼
 Garçom  ◄──►  Cozinha
```

Essa separação deixa o sistema organizado e escalável: a **View** cuida apenas da interface, os **Controllers** tratam as requisições, os **Services** concentram as regras de negócio (como validar pedidos e descontar estoque) e os **Models** representam as entidades do domínio e fazem a persistência. Isso é especialmente adequado para um sistema de restaurante com atualizações em tempo real entre garçom e cozinha.
