# Guia de instalação e execução do BookWorms no Windows

Este documento explica como preparar o computador, instalar as ferramentas necessárias, obter o código-fonte do BookWorms e executar o projeto localmente utilizando Docker Desktop.

O objetivo é que todos os integrantes da equipe consigam executar o frontend, o backend e o banco de dados sem precisar instalar manualmente Node.js, PostgreSQL ou as dependências de cada aplicação.

## 1. Sobre o projeto

O BookWorms é uma aplicação web de leitura social e gamificada, composta por:

- **Frontend:** React e Vite.
- **Backend:** Node.js, TypeScript e NestJS.
- **Banco de dados:** PostgreSQL.
- **Docker:** responsável por executar os serviços em containers.
- **Docker Compose:** responsável por iniciar e integrar os containers.

O projeto está organizado em um único repositório (monorepo):

```text
BookWorms/
├── backend/
├── database/
├── docs/
├── frontend/
├── docker-compose.yml
├── .gitignore
└── README.md
```

Cada integrante terá sua própria cópia do projeto e seu próprio banco de dados local.

## 2. Requisitos para começar

Antes de executar o projeto, é necessário ter:

- Windows 10 ou Windows 11 compatível com Docker Desktop.
- Virtualização habilitada no computador.
- Git instalado.
- WSL 2 habilitado.
- Docker Desktop instalado.

**Não é necessário instalar separadamente:**

- Node.js;
- npm;
- PostgreSQL;
- Docker Engine;
- Docker Compose.

O Docker Desktop já inclui o Docker Engine, o Docker CLI e o Docker Compose.

## 3. Instalar o Git

O Git será utilizado para baixar o repositório do GitHub e obter as atualizações do projeto.

1. Acesse: https://git-scm.com/install/windows
2. Baixe o instalador correspondente ao seu computador.
3. Execute o instalador.
4. Durante a instalação, você pode manter as opções padrão.
5. Finalize a instalação.

Para verificar se funcionou:

1. Abra o PowerShell ou o Git Bash.
2. Execute:

```bash
git --version
```

Se aparecer a versão do Git, a instalação foi concluída.

## 4. Instalar e configurar o WSL 2

O WSL 2 (Windows Subsystem for Linux) permite executar um ambiente Linux integrado ao Windows. O Docker Desktop utiliza essa tecnologia para executar os containers Linux do projeto.

### 4.1. Instalar o WSL

1. Abra o menu Iniciar.
2. Procure por PowerShell.
3. Clique com o botão direito e selecione **Executar como administrador**.
4. Execute:

```powershell
wsl --install
```

5. Aguarde a instalação.
6. Reinicie o computador caso o Windows solicite.

Esse comando instala o WSL e, normalmente, uma distribuição Linux padrão, como o Ubuntu.

### 4.2. Atualizar o WSL

Após reiniciar o computador, abra o PowerShell e execute:

```powershell
wsl --update
```

Para conferir a instalação:

```powershell
wsl --version
```

O comando deve apresentar as informações da versão instalada.

Se o comando `wsl --install` informar que o WSL já está instalado, basta executar a atualização e conferir a versão.

## 5. Instalar o Docker Desktop

O Docker Desktop é o programa que permitirá executar os serviços do BookWorms em containers.

### 5.1. Baixar o Docker Desktop

1. Acesse a página oficial:

   https://www.docker.com/products/docker-desktop/

2. Baixe o Docker Desktop para Windows.
3. Execute o arquivo de instalação.
4. Durante a instalação, selecione a utilização do backend WSL 2, quando essa opção estiver disponível.
5. Siga as instruções do instalador.
6. Reinicie o computador, caso solicitado.

### 5.2. Iniciar o Docker Desktop

1. Abra o menu Iniciar.
2. Procure por Docker Desktop.
3. Abra o programa.
4. Aceite os termos de utilização.
5. Aguarde até que o Docker esteja inicializado.

O Docker Desktop precisa estar aberto e em execução para que os comandos seguintes funcionem.

### 5.3. Verificar a instalação

Abra o PowerShell e execute:

```powershell
docker --version
```

Depois:

```powershell
docker compose version
```

Por último, execute:

```powershell
docker run hello-world
```

Esse último comando baixa e executa um container de teste. Se aparecer uma mensagem informando que o Docker foi executado corretamente, a instalação está funcionando.

## 6. Baixar o projeto do GitHub

Com o Git instalado, será possível obter os arquivos do BookWorms.

1. Abra o PowerShell.
2. Navegue até a pasta em que deseja armazenar o projeto. Por exemplo:

```powershell
cd $HOME\Documents
```

3. Clone o repositório:

```powershell
git clone https://github.com/nifbastiani/BookWorms.git
```

4. Entre na pasta do projeto:

```powershell
cd BookWorms
```

**Observação:** se o repositório for privado, seu usuário do GitHub precisará ter acesso a ele. Também é possível utilizar SSH no lugar de HTTPS, desde que sua chave SSH esteja configurada no GitHub.

## 7. Configurar as variáveis de ambiente

O projeto utiliza variáveis de ambiente para configurar o acesso ao banco de dados e o funcionamento do backend.

Por segurança, o arquivo `.env` não é enviado ao GitHub. Cada integrante precisa criar seu próprio arquivo local a partir do modelo disponibilizado.

### 7.1. Criar o arquivo `.env`

Dentro da pasta principal do projeto, execute no PowerShell:

```powershell
Copy-Item backend\.env.example backend\.env
```

Esse comando copia o arquivo de exemplo e cria o arquivo `backend/.env`.

### 7.2. Configurar o arquivo

Abra o projeto no VS Code e localize:

```text
backend/.env
```

Confira as variáveis de ambiente e preencha os valores conforme o modelo abaixo, respeitando os nomes e as demais configurações existentes no arquivo `.env.example`:

```env
DB_HOST=database
DB_PORT=5432
DB_USERNAME=bookworms_user
DB_PASSWORD=sua_senha_local
DB_DATABASE=bookworms
PORT=3000
```

A senha acima é apenas um exemplo: cada integrante pode definir sua própria senha local.

**Importante:**
- Não compartilhe seu arquivo `.env` no GitHub.
- Não envie senhas ou credenciais no grupo da equipe.
- Não substitua o `.env.example` pelo `.env`.
- Mantenha os nomes das variáveis compatíveis com o projeto.

O Docker Compose utiliza essas variáveis para configurar o PostgreSQL e o backend.

## 8. Executar o projeto com Docker

Depois de instalar as ferramentas e configurar o arquivo `.env`, já será possível iniciar o BookWorms.

Certifique-se de que o Docker Desktop esteja aberto.

### 8.1. Abrir o terminal na pasta do projeto

No PowerShell, entre na pasta do projeto:

```powershell
cd $HOME\Documents\BookWorms
```

Se você clonou o projeto em outro diretório, navegue até ele.

### 8.2. Validar a configuração

Execute:

```powershell
docker compose --env-file backend/.env config --quiet
```

Esse comando verifica se a configuração do Docker Compose está válida.

Se não houver mensagens de erro, prossiga.

### 8.3. Construir e iniciar os containers

Execute:

```powershell
docker compose --env-file backend/.env up --build -d
```

Esse comando realiza as seguintes operações:

- Baixa as imagens necessárias, caso ainda não estejam disponíveis.
- Constrói as imagens do frontend e do backend.
- Cria os containers.
- Inicializa o PostgreSQL.
- Inicia o backend.
- Inicia o frontend.
- Executa os serviços em segundo plano.

Na primeira execução, o processo pode demorar um pouco, pois o Docker precisa baixar imagens e instalar as dependências utilizadas durante a construção das aplicações.

### 8.4. Verificar se os containers estão funcionando

Execute:

```powershell
docker compose --env-file backend/.env ps
```

Devem aparecer os três serviços:

| Serviço | Função |
|---|---|
| database | Banco de dados PostgreSQL |
| backend | API do BookWorms |
| frontend | Aplicação web |

Os serviços devem estar em execução. O banco de dados possui uma verificação de saúde (healthcheck), utilizada para garantir que esteja pronto antes de iniciar o backend.

## 9. Acessar o BookWorms

Com os containers funcionando, abra o navegador.

| Serviço | Endereço |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:3000 |
| PostgreSQL | localhost:5433 |

O frontend é a interface utilizada pelos usuários. O backend disponibiliza a API, que se comunica com o banco de dados PostgreSQL.

### 9.1. Acessar o banco pelo pgAdmin (opcional)

Quem desejar visualizar o banco de dados graficamente pode utilizar o pgAdmin.

O pgAdmin é uma ferramenta independente e pode ser instalado separadamente:

https://www.pgadmin.org/download/

Depois de instalado, crie uma nova conexão de servidor com os seguintes dados:

**General:**

- Name: BookWorms Docker

**Connection:**

- Host name/address: `localhost`
- Port: `5433`
- Maintenance database: `bookworms`
- Username: `bookworms_user`
- Password: a senha definida no arquivo `backend/.env`

Atenção: o pgAdmin é opcional. O PostgreSQL já está sendo executado pelo Docker, portanto não é necessário instalar outro servidor PostgreSQL no Windows.

## 10. Como parar e iniciar o projeto

### Parar os containers

Quando terminar de trabalhar, execute:

```powershell
docker compose --env-file backend/.env down
```

Esse comando encerra e remove os containers, mas preserva os dados do banco de dados armazenados no volume Docker.

### Iniciar novamente

Na próxima vez que quiser trabalhar no projeto, abra o Docker Desktop, entre na pasta do BookWorms e execute:

```powershell
docker compose --env-file backend/.env up -d
```

Não é necessário reconstruir as imagens toda vez. Utilize `--build` quando houver alterações que exijam uma nova construção das imagens.

### Consultar os logs

Se algum serviço apresentar erro, consulte os registros com:

```powershell
docker compose --env-file backend/.env logs
```

Para acompanhar os logs em tempo real:

```powershell
docker compose --env-file backend/.env logs -f
```

Para consultar apenas um serviço:

```powershell
docker compose --env-file backend/.env logs backend
```

Substitua `backend` por `frontend` ou `database` para consultar os outros serviços.

## 11. Atualizar o projeto

Quando algum integrante enviar novas alterações para o GitHub, os demais poderão atualizar suas cópias locais.

Antes de atualizar, é importante salvar ou enviar suas próprias alterações para evitar conflitos.

Na pasta do projeto, execute:

```powershell
git pull
```

Depois, caso as alterações envolvam dependências ou configurações de construção, reconstrua e inicie os containers:

```powershell
docker compose --env-file backend/.env up --build -d
```

Se o projeto já estiver funcionando, o Docker Compose atualizará os serviços conforme necessário.

## 12. Cuidados importantes com o banco de dados

O PostgreSQL utiliza um volume Docker chamado `bookworms_db_data` para preservar os dados.

Isso significa que os registros cadastrados não desaparecem simplesmente quando os containers são encerrados.

**Atenção ao comando abaixo:**

```powershell
docker compose --env-file backend/.env down -v
```

O parâmetro `-v` remove também os volumes associados ao projeto. Portanto, ele pode apagar os dados do banco de dados local.

Não execute esse comando sem ter certeza de que deseja apagar os dados e recriar o banco.

### Inicialização do banco

O arquivo SQL localizado em:

```text
database/bookworms_estrutura.sql
```

é utilizado para inicializar a estrutura do banco quando o PostgreSQL cria um diretório de dados vazio pela primeira vez.

Se o volume já existir, o Docker não executará automaticamente o arquivo SQL novamente.

Por isso, se o banco já tiver sido inicializado anteriormente, adicionar ou modificar esse arquivo SQL não significa que as alterações serão aplicadas automaticamente ao banco existente.

## 13. Problemas comuns

### Docker não está iniciado

Mensagem possível:

```text
Cannot connect to the Docker daemon
```

**Solução:** abra o Docker Desktop e aguarde até que ele esteja completamente inicializado.

### Comando docker não reconhecido

Mensagem possível:

```text
'docker' is not recognized
```

**Solução:** verifique se o Docker Desktop foi instalado corretamente. Feche e abra novamente o terminal.

### Arquivo `.env` não encontrado

Mensagem possível:

```text
env file ... backend/.env not found
```

**Solução:** verifique se executou o comando de cópia do `.env.example` e se está na pasta principal do projeto.

### Porta já está em uso

Se algum serviço não conseguir iniciar por causa de uma porta ocupada, verifique se outro programa está utilizando as portas:

- 3000;
- 5173;
- 5433.

Encerre o serviço que estiver utilizando a porta ou procure orientação antes de modificar o `docker-compose.yml`.

### Backend não consegue acessar o banco

Verifique:

1. Se o container `database` está em execução.
2. Se o PostgreSQL está saudável.
3. Se as variáveis do arquivo `.env` estão corretas.
4. Se o backend está utilizando `database` como endereço do banco dentro do Docker.

### Banco de dados sem tabelas

Se o banco estiver vazio, verifique se o volume já existia antes da montagem do arquivo SQL. Os scripts de inicialização são executados automaticamente apenas quando o diretório de dados do PostgreSQL está vazio.

Não remova o volume sem antes verificar se existem dados que precisam ser preservados.

## 14. Resumo dos comandos principais

Todos os comandos abaixo devem ser executados na pasta principal do projeto, onde está localizado o `docker-compose.yml`.

| Ação | Comando |
|---|---|
| Validar configuração | `docker compose --env-file backend/.env config --quiet` |
| Construir e iniciar | `docker compose --env-file backend/.env up --build -d` |
| Iniciar novamente | `docker compose --env-file backend/.env up -d` |
| Verificar containers | `docker compose --env-file backend/.env ps` |
| Consultar logs | `docker compose --env-file backend/.env logs` |
| Parar containers | `docker compose --env-file backend/.env down` |
| Atualizar código | `git pull` |

## 15. Considerações finais

Depois de concluir essas etapas, o ambiente local estará preparado para executar o BookWorms.

Cada integrante terá seus próprios containers e seu próprio banco de dados, sem interferir diretamente no ambiente dos demais integrantes.

As alterações realizadas no código poderão ser compartilhadas pelo GitHub, enquanto os dados cadastrados no PostgreSQL permanecerão no ambiente local de cada integrante.

**Repositório oficial:** https://github.com/nifbastiani/BookWorms

**Documentação oficial do Docker:** https://docs.docker.com/


