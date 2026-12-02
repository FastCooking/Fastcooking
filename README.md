# FastCooking — Sistema Inteligente de Gestão de Restaurantes e Autoatendimento

O **FastCooking** é uma plataforma full-stack para gestão operacional completa de restaurantes, integrando módulo administrativo, controle gerencial de filiais, exibição e preparo de pedidos em tempo real na cozinha (KDS), gestão de salão/entregas para garçons e autoatendimento digital de clientes via mesa com QR Code.

---

## 1. Estrutura do Repositório

```text
FastCooking/
├── Back-End/                # API RESTful em FastAPI (Python), SQLAlchemy, Alembic, WebSockets
├── Front-End/               # SPA em React 19, Vite, TailwindCSS, React Router
├── Docs/                    # Diretrizes de desenvolvimento, branches e commits
├── ROTEIRO_ROLLBACK_VERCEL.md # Procedimento operacional padrão de rollback na Vercel
└── README.md                # Manual do usuário, papéis de acesso (RBAC) e execução
```

---

## 2. Perfis de Usuário (Roles) e Funcionalidades

O sistema adota **Controle de Acesso Baseado em Funções (RBAC)** rigorosamente validado tanto na API (Backend) quanto nas rotas e interfaces (Frontend).

| Perfil | Escopo de Acesso | Criação e Gerenciamento de Usuários | Operações de Cozinha | Operações de Garçom | Gestão de Restaurante |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Adm** | Global / Multi-restaurante | Cria e edita todos (Adm, Gerente, Cozinheiro, Garçom) | Visualização/Suporte | Visualização/Suporte | Total (Criar, Editar, Status, Excluir) |
| **Gerente** | Filial (Restaurante local) | Apenas subordinados (Cozinheiro e Garçom) | Visualização/Cancelamento | Fechamento/Cancelamento | Apenas visualização da filial |
| **Cozinheiro** | Cozinha / KDS | Nenhum | Gestão de preparo (Pendente $\to$ Em preparo $\to$ Pronto) | Bloqueado | Bloqueado |
| **Garçom** | Salão / Atendimento | Nenhum | Bloqueado | Entregas, Sobremesas, Pagamento e Liberação de Mesa | Bloqueado |
| **Cliente (Autoatendimento)**| Mesa específica via QR Code | Não autenticado (Sessão de Mesa) | Bloqueado | Chamar Garçom, Ver Tracking | Bloqueado |

---

### 2.1. Adm (Administrador do Sistema)
Nível mais alto de acesso à plataforma.
- **Gestão de Restaurantes**:
  - Criar novos restaurantes/filiais, consultar lista, editar dados cadastrais, alterar status (ativo/inativo) e excluir restaurantes.
- **Gestão Global de Usuários**:
  - Pode criar, consultar, editar e ativar/desativar usuários de qualquer função, inclusive outros Administradores e Gerentes.
- **Acesso**:
  - Exclusivo ao painel administrativo global (`/administrativo`).

---

### 2.2. Gerente
Responsável pela administração operacional da filial à qual está vinculado.
- **Gestão de Equipe Local**:
  - Gerencia os funcionários estritamente abaixo de si na hierarquia (Cozinheiro e Garçom).
  - Pode criar, consultar, editar, ativar/desativar e excluir Cozinheiros e Garçons.
  - **Restrição**: NÃO pode criar, editar ou alterar status de Administradores nem de outros Gerentes (`403 Forbidden`).
- **Gestão da Filial**:
  - Gerencia cardápio (itens, preços, descrições, fotos).
  - Gerencia controle de estoque (insumos, movimentações, ponto de pedido).
  - Gerencia mesas físicas e seus QR Codes associados.
  - Pode visualizar e remover itens de pedidos abertos das mesas.
  - **Restrição**: NÃO pode criar, editar, alterar status ou excluir restaurantes (`403 Forbidden`).
- **Restrição Operacional**:
  - NÃO executa operações exclusivas de Garçom (assumir entrega) nem de Cozinheiro (alterar andamento de preparo).

---

### 2.3. Cozinheiro
Operador focado no fluxo de preparação dos pratos através da interface KDS (*Kitchen Display System*).
- **Módulo KDS (`/cozinha`)**:
  - Visualiza a fila de pedidos em ordem cronológica e por prioridade.
  - Aceita pedidos para preparo (transição de status: `Pendente` $\to$ `Em preparo`).
  - Confirma a finalização dos pratos (`Em preparo` $\to$ `Pronto`), disparando automaticamente o chamado na fila dos garçons.
  - Cancela itens quando a regra de negócio/insumo permitir.
- **Restrições**:
  - NÃO acessa o módulo administrativo, mesas, estoque, cadastro de usuários ou restaurantes (`403 Forbidden`).
  - NÃO executa recebimento de valores nem liberação de comandas.

---

### 2.4. Garçom
Operador do salão e atendimento às mesas.
- **Módulo de Atendimento (`/garcom`)**:
  - Acompanha em tempo real os pedidos em andamento e os pratos com status `Pronto`.
  - Reivindica entregas (*Claim* de pratos prontos) com controle de concorrência e trava para evitar que dois garçons peguem a mesma bandeja.
  - Confirma entrega realizada na mesa (`Entregue`).
  - Libera itens de sobremesa para preparo quando o cliente solicitar (`/liberar-sobremesa`).
  - Atende chamados de auxílio feitos pelos clientes através do autoatendimento.
  - Realiza o registro de pagamento (PIX, Cartão, Dinheiro) e encerramento do pedido, liberando a mesa para novos clientes.
- **Restrições**:
  - NÃO acessa o módulo administrativo, cadastro de usuários ou gestão de restaurantes (`403 Forbidden`).
  - NÃO altera o status de preparo dos alimentos dentro da cozinha.

---

### 2.5. Cliente (Autoatendimento)
Experiência interativa de autoatendimento na mesa.
- **Acesso via QR Code (`/autoatendimento/mesa/:idMesa`)**:
  - Visualiza o cardápio interativo com fotos, valores e categorias do restaurante.
  - Realiza pedidos diretamente pelo celular, sem necessidade de login prévio.
  - Conta com timer de inatividade de 10 minutos para abertura da primeira comanda; se inativo, permite ao cliente reabrir a mesa com um toque.
  - Acompanha o status de preparo em tempo real via tela de acompanhamento (`/tracking/:orderId`).
  - Botão de suporte para solicitar a presença do garçom diretamente na mesa.

---

## 3. Como Executar o Projeto Localmente

### Pré-requisitos
- **Python 3.12+** instalado.
- **Node.js 20+** e **npm** instalados.
- **PostgreSQL 15+** ou SQLite (para execução local/testes).
- **Git**.

---

### 3.1. Configuração e Execução do Backend

1. **Acesse o diretório do backend**:
   ```bash
   cd Back-End
   ```

2. **Crie e ative o ambiente virtual**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate    # Linux / macOS
   # No Windows: venv\Scripts\activate
   ```

3. **Instale as dependências**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure as variáveis de ambiente**:
   Copie o arquivo de exemplo e ajuste os valores necessários:
   ```bash
   cp .env.example .env
   ```
   *Exemplo de variáveis (`.env`):*
   ```env
   DATABASE_URL=postgresql+psycopg://usuario:senha@localhost:5432/fastcooking_db
   BCRYPT_ROUNDS=9
   BACKEND_PORT=8000
   JWT_SECRET=sua_chave_secreta_super_segura
   DEFAULT_ADMIN_EMAIL=fastcooking@fastcooking.com.br
   DEFAULT_ADMIN_PASSWORD=sua_senha_segura_aqui
   ```
   > **Dica**: Para testes rápidos locais, pode-se usar SQLite configurando `DATABASE_URL=sqlite:///./fastcooking.db`.

5. **Execute as migrações do banco de dados**:
   ```bash
   alembic upgrade head
   ```

6. **(Opcional) Popular dados de teste (KFC Osasco)**:
   ```bash
   python populate_kfc.py
   ```

7. **Inicie o servidor de desenvolvimento**:
   ```bash
   uvicorn src.app:app --host 0.0.0.0 --port 8000 --reload
   ```
   - Swagger / Documentação interativa: [http://localhost:8000/docs](http://localhost:8000/docs)
   - Redoc: [http://localhost:8000/redoc](http://localhost:8000/redoc)

---

### 3.2. Configuração e Execução do Frontend

1. **Acesse o diretório do frontend**:
   ```bash
   cd Front-End
   ```

2. **Instale as dependências**:
   ```bash
   npm install
   ```

3. **Configure as variáveis de ambiente**:
   ```bash
   cp .env.example .env
   ```
   *Conteúdo do `.env`:*
   ```env
   VITE_API_URL=http://localhost:8000
   ```

4. **Inicie o servidor de desenvolvimento**:
   ```bash
   npm run dev
   ```
   A aplicação estará acessível em: [http://localhost:5173](http://localhost:5173).

---

## 4. Execução dos Testes Automatizados

O backend conta com uma suíte de testes unitários e de integração utilizando **Pytest**:

1. **Execute toda a suíte de testes**:
   ```bash
   cd Back-End
   ./venv/bin/pytest tests/ -v
   ```

2. **Execute apenas a suíte de autorização RBAC**:
   ```bash
   ./venv/bin/pytest tests/test_autorizacao_rbac.py -v
   ```

---

## 5. Procedimentos de Deploy e Rollback

Para instruções detalhadas de como reverter uma versão em produção na Vercel (Frontend ou Backend) em caso de emergência ou quebra de versão, consulte o documento:
👉 **[ROTEIRO_ROLLBACK_VERCEL.md](ROTEIRO_ROLLBACK_VERCEL.md)**.
