# Task List

![Issues](https://img.shields.io/github/issues/felipesouza91/task-list?style=for-the-badge)
![License](https://img.shields.io/github/license/felipesouza91/task-list?style=for-the-badge)
![Top language](https://img.shields.io/github/languages/top/felipesouza91/task-list?style=for-the-badge)

Aplicação full stack para gerenciar listas de tarefas e os itens associados a cada lista. O repositório é um monorepo dividido em dois projetos independentes:

- **`task-list-api`** — API REST em Java 17 + Spring Boot 3.3.3, persistida em PostgreSQL.
- **`task-list-web`** — Interface web em React 18 + TypeScript + Vite.

## Funcionalidades

- Criar, listar (com filtro por título e paginação), editar e remover listas de tarefas.
- Adicionar, visualizar, editar, remover e marcar o estado de itens dentro de uma lista.
- Destacar itens como prioridade — itens prioritários aparecem primeiro na listagem.
- Validação de campos (título obrigatório, limites de tamanho) e unicidade de título de listas e itens.
- Erros padronizados no formato `ProblemDetail` (RFC 7807) com detalhes de campos inválidos.
- Documentação interativa da API com Swagger/OpenAPI.

## Tecnologias

**API**

- Java 17, Spring Boot 3.3.3 (Web, Data JPA, Validation)
- PostgreSQL
- Springdoc OpenAPI 2.2.0
- Lombok
- JUnit 5, Rest Assured

**Web**

- React 18, TypeScript, Vite
- React Router, React Hook Form + Yup
- PrimeReact + PrimeFlex, Axios

## Estrutura do projeto

```text
task-list/
├── task-list-api/        # API REST (Spring Boot)
│   ├── src/main/java/    # domínio, repositórios, serviços e controllers
│   ├── src/test/java/    # testes unitários e de integração (e2e)
│   ├── docker-compose.yaml
│   └── Dockerfile
└── task-list-web/        # Frontend (React + Vite)
    ├── src/
    │   ├── components/   # formulários de criação de lista/item
    │   ├── pages/        # Home (listas) e TaskList (itens da lista)
    │   ├── router/       # rotas da aplicação
    │   └── service/      # clientes HTTP da API
    └── docker-compose.yaml
```

## Pré-requisitos

- Docker e Docker Compose
- Java 17+
- Node.js 18+ e npm

## Como executar

### 1. API

Suba o banco PostgreSQL e inicie a aplicação:

```bash
cd task-list-api
docker compose -f docker-compose.yaml up -d
./mvnw spring-boot:run
```

No Windows use `./mvnw.cmd` no lugar de `./mvnw`.

A API ficará disponível em `http://localhost:8080`. A documentação Swagger pode ser acessada em `http://localhost:8080/swagger-ui/index.html`.

As configurações padrão (``application.properties``) conectam em `localhost:5432`, banco `task-list`, usuário/senha `test` — mesmos valores do `docker-compose.yaml`.

### 2. Web

```bash
cd task-list-web
npm install
npm run dev
```

A interface roda em `http://localhost:5173` e consome a API em `http://localhost:8080` (configurado em `src/utils/api.tsx`).

### Subindo API + banco juntos

O `docker-compose.yaml` em `task-list-web` orquestra a API e o banco. Gere o jar antes de subir:

```bash
cd task-list-api
./mvnw clean package
cd ../task-list-web
docker compose up -d
```

## Endpoints da API

### Listas de tarefas

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| `GET` | `/task-lists?title=&page=&size=` | Lista listas, com filtro por título e paginação |
| `GET` | `/task-lists/{id}` | Busca uma lista pelo id |
| `POST` | `/task-lists` | Cria uma lista (`{ "title": "..." }`) |
| `PUT` | `/task-lists/{id}` | Atualiza o título de uma lista |
| `DELETE` | `/task-lists/{id}` | Remove uma lista |

### Itens da lista

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| `GET` | `/task-lists/{taskListId}/items` | Lista os itens (prioritários primeiro, paginado) |
| `GET` | `/task-lists/{taskListId}/items/{id}` | Busca um item pelo id |
| `POST` | `/task-lists/{taskListId}/items` | Cria um item (`title`, `description`, `isActive`, `isPriority`) |
| `PUT` | `/task-lists/{taskListId}/items/{id}` | Atualiza um item |
| `DELETE` | `/task-lists/{taskListId}/items/{id}` | Remove um item |

### Exemplo de requisição

```bash
# Criar uma lista
curl -X POST http://localhost:8080/task-lists \
  -H "Content-Type: application/json" \
  -d '{"title": "Minha lista"}'

# Criar um item na lista 1
curl -X POST http://localhost:8080/task-lists/1/items \
  -H "Content-Type: application/json" \
  -d '{"title": "Estudar Spring", "description": "Foco em JPA", "isActive": true, "isPriority": true}'
```

## Testes

```bash
cd task-list-api
./mvnw test
```

Os testes em `src/test/java/.../e2e` são de integração e precisam do PostgreSQL rodando em `localhost:5432` (suba com `docker compose -f docker-compose.yaml up -d` antes). Os testes unitários em `src/test/java/.../api/resource` usam MockMvc e não dependem do banco.

## Contribuindo

1. Faça um fork do repositório.
2. Crie um branch: `git checkout -b minha-feature`.
3. Faça suas alterações e commit: `git commit -m 'feat: minha feature'`.
4. Envie o branch: `git push origin minha-feature`.
5. Abra um pull request.

## Licença

Este projeto ainda não possui um arquivo de licença definido. Adicione um `LICENSE` ao repositório para formalizar a licença.
