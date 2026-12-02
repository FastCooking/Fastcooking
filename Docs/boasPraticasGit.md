# Guia de Boas Práticas - Git e GitHub

Este documento define o padrão de versionamento, fluxo de trabalho e convenções de desenvolvimento adotadas pelo projeto.

---

# Estratégia de Branches

Utilizamos uma estratégia baseada em **Git Flow simplificado**, mantendo duas branches principais e branches temporárias para desenvolvimento.

## Branches Principais

### `main`

- Contém apenas versões estáveis e prontas para produção.
- Recebe alterações **exclusivamente através de Pull Requests**.
- Não é permitido realizar commits ou pushes diretos.

### `develop`

- Branch de integração do desenvolvimento.
- Todas as novas funcionalidades são integradas aqui antes da publicação.
- Deve permanecer sempre funcional.

---

# Branches de Trabalho

Cada atividade deve possuir sua própria branch.

| Branch | Utilização |
|----------|------------|
| `feature/*` | Desenvolvimento de novas funcionalidades |
| `fix/*` | Correção de bugs |
| `refactor/*` | Melhorias internas sem alterar comportamento |
| `test/*` | Implementação ou ajustes de testes |
| `docs/*` | Documentação |
| `devops/*` | Infraestrutura, CI/CD e configurações |

## Exemplos

```text
feature/login
feature/cardapio

fix/calculo-total

refactor/pedido-service

test/pedido

docs/readme

devops/docker
```

---

# Fluxo de Desenvolvimento

```text
develop
    │
    ├── feature/*
    ├── fix/*
    ├── refactor/*
    ├── test/*
    ├── docs/*
    └── devops/*
            │
            ▼
      Desenvolvimento
            │
            ▼
      Commits locais
            │
            ▼
           Push
            │
            ▼
      Pull Request
            │
            ▼
         develop
            │
     Testes e Revisão
            │
            ▼
      Pull Request
            │
            ▼
           main
```

---

# Convenção de Commits

Todos os commits seguem o padrão **Conventional Commits**, facilitando a leitura do histórico, geração de changelog e automações futuras.

## Estrutura

```text
tipo: descrição
```

Exemplo:

```text
feat: adiciona tela de cardápio
```

---

## Tipos de Commit

| Tipo | Descrição |
|-------|-----------|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bugs |
| `refactor` | Refatoração sem alteração funcional |
| `test` | Adição ou alteração de testes |
| `docs` | Documentação |
| `style` | Ajustes de formatação (sem alteração lógica) |
| `chore` | Tarefas de manutenção |
| `build` | Dependências e build |
| `ci` | Integração Contínua e pipelines |
| `perf` | Melhorias de desempenho |
| `revert` | Reversão de commits |

---

## Exemplos

```text
feat: adiciona autenticação por QR Code

feat: implementa abertura automática de comandas

fix: corrige cálculo do valor total do pedido

fix: impede abertura duplicada de mesas

refactor: reorganiza camada de serviços

test: adiciona testes da API de pedidos

docs: atualiza documentação da arquitetura MVC

build: atualiza dependências do projeto

ci: adiciona pipeline de deploy automático
```

---

# Pull Requests

Todo código deve passar por revisão antes de ser integrado.

## Fluxo

1. Criar uma branch a partir da `develop`.
2. Desenvolver a funcionalidade.
3. Realizar commits seguindo o padrão.
4. Fazer push da branch.
5. Abrir um Pull Request para `develop`.
6. Solicitar revisão.
7. Corrigir os apontamentos da revisão.
8. Após aprovação, realizar o merge.

Quando a versão estiver pronta para produção:

```text
develop
      │
      ▼
Pull Request
      │
      ▼
main
```

---

# Regras para Pull Requests

Todo Pull Request deve:

- possuir um título claro;
- conter uma descrição objetiva;
- informar o card/tarefa do Trello relacionado;
- descrever as alterações realizadas;
- informar como testar a funcionalidade (quando necessário);
- estar atualizado com a branch `develop`;
- possuir todos os testes passando.

---

# Checklist antes do Merge

Antes de solicitar aprovação, verifique:

- [ ] O código compila corretamente.
- [ ] Não existem conflitos de merge.
- [ ] Os testes foram executados.
- [ ] Não existem arquivos temporários.
- [ ] Não há código comentado desnecessário.
- [ ] A documentação foi atualizada, quando aplicável.
- [ ] Os commits seguem o padrão Conventional Commits.
- [ ] O PR está vinculado ao card do Trello.

---

# Boas Práticas

- Nunca realizar push diretamente na `main`.
- Evite commits muito grandes.
- Faça commits pequenos e com propósito único.
- Utilize nomes de branches descritivos.
- Revise seu próprio código antes de abrir o PR.
- Sempre sincronize sua branch com a `develop` antes do merge.
- Escreva código limpo e legível.
- Remova código morto e arquivos não utilizados.
- Documente funcionalidades complexas.

---

# Exemplo Completo de Fluxo

```bash
# Atualiza a develop
git checkout develop
git pull origin develop

# Cria a branch
git checkout -b feature/comandas-qrcode

# Desenvolve...

git add .
git commit -m "feat: implementa abertura automática de comandas"

git push origin feature/comandas-qrcode

# Abrir Pull Request para develop
```

Após aprovação:

```text
feature/comandas-qrcode
            │
            ▼
        develop
            │
        Homologação
            │
            ▼
          main
```