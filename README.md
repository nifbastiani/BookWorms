# BookWorms

Aplicação web de leitura social e gamificada, desenvolvida como projeto acadêmico. O BookWorms busca incentivar o hábito da leitura por meio de registros de leitura, metas, clubes e interação entre leitores.

## Estrutura do projeto

```text
bw-mvp/
├── backend/       # API desenvolvida com NestJS
├── frontend/      # Interface web desenvolvida com Vite
├── database/      # Estrutura e scripts do PostgreSQL
├── docs/          # Documentação, regras de negócio e diagramas
├── docker-compose.yml
└── README.md
```

## Tecnologias

- **Frontend:** JavaScript, React e Vite.
- **Backend:** Node.js, TypeScript e NestJS.
- **Banco de dados:** PostgreSQL 14.
- **Infraestrutura:** Docker e Docker Compose.

## Pré-requisitos

Antes de executar o projeto, instale:

- Git
- Docker e Docker Compose
- Um navegador web

Não é necessário instalar o PostgreSQL diretamente na máquina para executar a aplicação pelo Docker.

## Configuração

1. Clone o repositório:

   ```bash
   git clone URL_DO_REPOSITORIO
   cd bw-mvp
   ```

2. Crie o arquivo de ambiente do backend a partir do modelo:

   ```bash
   cp backend/.env.example backend/.env
   ```

3. Abra `backend/.env` e preencha as configurações locais necessárias.

   **Importante:** nunca envie o arquivo `.env` ao GitHub. Ele contém configurações locais e credenciais.

4. Confira se as configurações do banco correspondem às variáveis utilizadas no `docker-compose.yml`.

## Executando a aplicação

Na raiz do projeto, execute:

```bash
docker compose --env-file backend/.env up --build -d
```

O Docker Compose irá construir e iniciar os containers do banco de dados, backend e frontend.

## Acessos locais

| Serviço | Endereço |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:3000 |
| PostgreSQL | localhost:5433 |

### Acesso ao banco pelo pgAdmin

Para conectar ao banco pelo pgAdmin, utilize:

- **Host:** `localhost`
- **Port:** `5433`
- **Maintenance database:** valor de `DB_DATABASE` no `.env`
- **Username:** valor de `DB_USERNAME` no `.env`
- **Password:** valor de `DB_PASSWORD` no `.env`

Cada integrante terá seu próprio banco de dados local, mantido pelo volume Docker em sua máquina.

## Comandos úteis

Iniciar os containers:

```bash
docker compose --env-file backend/.env up -d
```

Visualizar os containers:

```bash
docker compose ps
```

Acompanhar os logs:

```bash
docker compose logs -f
```

Parar os containers:

```bash
docker compose down
```

Para parar os containers sem apagar os dados do banco, utilize `docker compose down`. **Não utilize `-v`**, pois essa opção remove os volumes associados.

## Banco de dados

O arquivo `database/bookworms_estrutura.sql` contém a estrutura inicial do banco de dados.

A inicialização automática desse arquivo ocorre somente quando o PostgreSQL cria um diretório de dados vazio. Se o volume já existir, alterações posteriores no SQL não serão executadas automaticamente.

## Documentação

Os documentos acadêmicos, regras de negócio e diagramas estão disponíveis na pasta `docs/`.

## Observação

Este projeto está em desenvolvimento acadêmico e pode receber atualizações em sua estrutura e funcionalidades.
