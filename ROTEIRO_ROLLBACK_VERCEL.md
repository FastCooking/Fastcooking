# Roteiro de Rollback no Vercel — FastCooking

Este documento detalha o procedimento operacional padrão (SOP) para execução de **Rollback** das aplicações Frontend e Backend da plataforma FastCooking hospedadas na Vercel.

---

## 1. Visão Geral da Arquitetura na Vercel

A plataforma FastCooking está implantada na Vercel sob duas frentes de serviço:
- **Frontend (SPA React + Vite)**: Roteamento via `vercel.json` estático e bundle em `dist/`.
- **Backend (FastAPI / Python ASGI)**: Serveless Function ou container com integração com banco de dados PostgreSQL (Vercel Storage / Supabase / Neon).

Quando um deploy em produção apresenta anomalias (erros 5xx, falha de autenticação, regressão de layout ou comportamento inesperado de banco de dados), o **Rollback Instantâneo** da Vercel é o caminho mais rápido para reestabelecer o serviço sem necessidade de novo build.

---

## 2. Cenários que Exigem Rollback

1. **Falha Crítica Pós-Deploy**:
   - Respostas HTTP 500/502 recorrentes na API.
   - Tela branca no Frontend ou loop infinito de renderização.
2. **Incompatibilidade de Migração/Schema**:
   - Falta de colunas ou divergência entre migrations do Alembic e entidades do SQLAlchemy.
3. **Erros Graves de Autorização/Segurança**:
   - Vazamento de permissões ou bloqueio indevido de usuários legítimos (ex: 401/403 generalizado).
4. **Variáveis de Ambiente Corrompidas**:
   - Configurações errôneas inseridas no painel da Vercel para Produção.

---

## 3. Roteiro Passo a Passo de Rollback

### Método 1: Rollback Instantâneo pelo Painel Web da Vercel (Recomendado)

O Rollback Instantâneo da Vercel redireciona 100% do tráfego do domínio de produção para um deploy anterior que já foi compilado e validado. **Tempo estimado: < 15 segundos.**

1. Acesse o [Vercel Dashboard](https://vercel.com/dashboard).
2. Selecione o projeto correspondente:
   - **Frontend**: Projeto associado ao repositório `FastCooking/Front-End`.
   - **Backend**: Projeto associado ao repositório `FastCooking/Back-End`.
3. Navegue até a aba **Deployments**.
4. Localize o **último deployment estável** antes da versão com problemas:
   - Identifique pelo hash do commit, data/hora ou tag de versão.
   - Verifique se o status do deploy antigo possui o badge verde (*Ready*).
5. Clique no menu de três pontos (`...`) no canto direito do deployment escolhido.
6. Selecione a opção **"Promote to Production"** (ou **"Rollback to this Deployment"**).
7. Confirme a ação no modal apresentado.
8. **Validação**: Aguarde a confirmação de que os aliases dos domínios principais (ex: `fastcooking-back-end-dev.vercel.app` ou domínio do Frontend) apontam para a versão restaurada.

---

### Método 2: Rollback via Vercel CLI

Se preferir ou se o acesso ao painel web estiver restrito, o rollback pode ser feito via linha de comando com o `vercel-cli`:

1. **Instale ou autentique na CLI da Vercel** (se necessário):
   ```bash
   npm i -g vercel
   vercel login
   ```

2. **Acesse a pasta do projeto correspondente**:
   ```bash
   cd Front-End   # ou cd Back-End
   ```

3. **Listar os últimos deployments**:
   ```bash
   vercel ls
   ```
   Identifique a URL ou o ID do deployment estável desejado (ex: `https://front-end-xxxxxx.vercel.app`).

4. **Promover o deployment estável para produção (Rollback)**:
   ```bash
   vercel alias set <URL_DO_DEPLOYMENT_ESTAVEL> <DOMINIO_DE_PRODUCAO>
   ```
   *Exemplo:*
   ```bash
   vercel alias set front-end-a1b2c3d4.vercel.app fastcooking.vercel.app
   ```

5. **Ou utilize o comando dedicado de rollback**:
   ```bash
   vercel rollback
   ```
   O assistente interativo listará os deploys anteriores para seleção imediata.

---

## 4. Cuidados com o Banco de Dados (PostgreSQL / Alembic)

> [!CAUTION]
> O rollback do código na Vercel **NÃO** desfaz migrações aplicadas no banco de dados.

Se o novo deploy incluiu migrations de banco (`alembic upgrade head`) que alteraram tabelas:

1. **Avalie se o código antigo é compatível** com as colunas novas:
   - Se foram adicionadas colunas que aceitam `NULL` ou possuem `DEFAULT`, o código anterior funcionará normalmente.
   - Se foram removidas colunas, renomeadas ou alteradas constraints `NOT NULL`, é mandatório fazer o downgrade do banco.

2. **Downgrade de Migração (Alembic)**:
   No ambiente local ou pipeline com acesso ao banco de dados:
   ```bash
   cd Back-End
   # Ative o ambiente virtual
   source venv/bin/activate
   # Verifique o histórico de revisões
   alembic history
   # Retorne para a revisão imediatamente anterior
   alembic downgrade -1
   # Ou para uma revisão específica
   alembic downgrade <revision_id_anterior>
   ```

3. **Restauração via Snapshot/Backup (Plano de Contingência Extremo)**:
   - Se houver perda ou corrupção de dados, acerte a restauração de backup no painel da Vercel Storage / Postgres / Neon.

---

## 5. Cuidados com Variáveis de Ambiente (Environment Variables)

Se a causa do incidente foi uma variável de ambiente incorreta (`DATABASE_URL`, `JWT_SECRET`, etc.):

1. No projeto na Vercel, acerte: **Settings** → **Environment Variables**.
2. Edite ou reverta a variável com problema para o escopo **Production**.
3. **Atenção**: Mudar uma variável de ambiente **NÃO** surte efeito imediato em deploys já ativos. É necessário **Redeploy**:
   - Vá em **Deployments** → no último deploy estável → clique em `...` → **Redeploy** (marcando a opção para usar as variáveis de ambiente atuais).

---

## 6. Procedimento Pós-Rollback (Git & Prevenção)

Após restabelecer a estabilidade na Vercel:

1. **Alinhar o Repositório Git**:
   - Crie um branch de correção ou faça o revert do commit causador do problema:
     ```bash
     git checkout develop
     git pull origin develop
     git revert <HASH_DO_COMMIT_QUEBRADO>
     git push origin develop
     ```
2. **Post-Mortem**:
   - Documente a causa raiz do problema.
   - Adicione testes automatizados (`tests/test_*.py` no backend ou testes de componentes no frontend) para garantir que o erro seja barrado antes de futuras integrações.
