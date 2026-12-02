# Como subir o ambiente Docker do FastCooking localmente

Este guia assume que você já tem os dois repositórios clonados **lado a lado** na mesma pasta pai:

```
fastcooking/
├── fastcooking-backend/    (Python + FastAPI)
└── fastcooking-frontend/   (React)
```

E que já tem instalado na máquina:
- **Docker Desktop** (ligado e rodando)
- **Git**

---

## Passo 1 — Clonar os repositórios (pule se já tiver feito)

```bash
mkdir fastcooking && cd fastcooking
git clone https://github.com/SEU-USUARIO/fastcooking-backend.git
git clone https://github.com/SEU-USUARIO/fastcooking-frontend.git
```

---

## Passo 2 — Configurar as variáveis de ambiente do backend

Entre na pasta do backend:
```bash
cd fastcooking-backend
```

Copie o arquivo de exemplo:
```bash
cp .env.example .env
```
*(no Windows/PowerShell: `Copy-Item .env.example .env`)*

Abra o `.env` no seu editor e preencha com os valores reais:
```env
DATABASE_URL=postgresql+psycopg://usuario:senha@host.postgres.vercel-storage.com/verceldb?sslmode=require
BACKEND_PORT=8000
JWT_SECRET=troque_este_segredo_por_algo_aleatorio
```

> ⚠️ A `DATABASE_URL` é a string de conexão do banco Vercel Postgres. Peça ao responsável pelo projeto se você não tiver. Lembre-se: o prefixo deve ser `postgresql+psycopg://`, não `postgres://` (a Vercel entrega no segundo formato — ajuste manualmente).

---

## Passo 3 — Configurar as variáveis de ambiente do frontend

Vá para a pasta do frontend:
```bash
cd ../fastcooking-frontend
```

Copie o arquivo de exemplo:
```bash
cp .env.example .env
```

Confirme que o conteúdo aponta para o backend local:
```env
VITE_API_URL=http://localhost:8000
```

---

## Passo 4 — Subir os containers

Volte para a pasta do backend (é onde fica o `docker-compose.yml`):
```bash
cd ../fastcooking-backend
```

Suba tudo com:
```bash
docker compose up --build
```

**O que esse comando faz:**
- `--build` força o Docker a (re)construir as imagens do backend e do frontend a partir dos respectivos `Dockerfile`, aplicando qualquer mudança de código ou de dependências.
- Sem `--build`, o Docker reaproveitaria imagens já existentes, o que é mais rápido, mas pode deixar passar mudanças novas.

Aguarde os logs no terminal — quando aparecerem mensagens como `Uvicorn running on http://0.0.0.0:8000` (backend) e `Local: http://localhost:5173` (frontend), o ambiente está de pé.

> 💡 Para rodar em segundo plano, sem travar o terminal:
> ```bash
> docker compose up --build -d
> ```
> (`-d` = "detached", roda em background)

---

## Passo 5 — Confirmar que está tudo funcionando

Abra o navegador e teste:

| URL | O que deve aparecer |
|---|---|
| `http://localhost:8000` | `{"status": "FastCooking API rodando"}` |
| `http://localhost:8000/health/db` | `{"database": "conectado com sucesso"}` |
| `http://localhost:5173` | Tela inicial do React |

Se `/health/db` der erro, revise a `DATABASE_URL` no `.env` do backend.

---

## Comandos úteis do dia a dia

| Comando | O que faz |
|---|---|
| `docker compose up --build` | Sobe os containers, reconstruindo as imagens |
| `docker compose up` | Sobe os containers sem reconstruir (mais rápido, se nada mudou) |
| `docker compose down` | Derruba e remove os containers |
| `docker compose ps` | Lista os containers rodando e seu status |
| `docker compose logs -f backend` | Mostra os logs do backend em tempo real |
| `docker compose logs -f frontend` | Mostra os logs do frontend em tempo real |
| `docker compose exec backend pytest` | Roda os testes automatizados dentro do container do backend |
| `docker compose exec backend alembic upgrade head` | Aplica as migrations pendentes no banco |
| `Ctrl + C` | Para os containers rodando em primeiro plano |

---

## Parando o ambiente

Com os containers rodando em primeiro plano, aperte:
```
Ctrl + C
```

Para garantir que os containers sejam removidos (e liberar as portas 8000/5173):
```bash
docker compose down
```

---

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `port is already allocated` | Outro programa (ou outra instância do projeto) já está usando a porta 8000 ou 5173 | Feche o outro programa, ou mude a porta no `.env` (`BACKEND_PORT`) e no `docker-compose.yml` |
| `/health/db` retorna erro | `DATABASE_URL` errada, incompleta, ou com prefixo `postgres://` em vez de `postgresql+psycopg://` | Revisar o `.env` do backend |
| Frontend não encontra o backend | `VITE_API_URL` errada no `.env` do frontend, ou o container do backend não subiu | Conferir `docker compose ps` e o `.env` do frontend |
| Mudança no código não aparece | Container precisa ser reconstruído | Rode `docker compose up --build` novamente |
| `Cannot connect to the Docker daemon` | Docker Desktop não está aberto/rodando | Abrir o Docker Desktop e aguardar ele inicializar antes de rodar o comando |
