# 🐳 Guia de Execução e Configuração com Docker e Docker Compose

Este documento descreve o processo completo para configurar e executar o ambiente do projeto utilizando **Docker** e **Docker Compose**. Ele inclui a construção de containers para o frontend (Next.js)e o backend (.NET).


## 📦 Pré-requisitos

Antes de iniciar, verifique se os seguintes requisitos estão instalados em sua máquina:

- [Docker](https://www.docker.com/products/docker-desktop)
- [Docker Compose](https://docs.docker.com/compose/)

Além disso é necessário ter uma conta ativa no github e estar na organização do [IFPE - Campus Belo Jardim - TI](https://github.com/ifpebj-ti).


## 📁 Estrutura de Pastas Esperada

```
/
├── backend/
│   ├── Dockerfile
│   └── (projetos .NET e arquivos relacionados)
│
├── frontend/
│   ├── Dockerfile
│   └── (projeto Next.js e arquivos relacionados)
│
└── docker-compose.yml
```
## 🌐 Dockerfile Frontend

Configuração do dockerfile para imagem do frontend

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm install

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "run", "start"]
```

## 🌐 Dockerfile Backend

Configuração do dockerfile para imagem do backend

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /app

COPY ./polifarm.sln ./
COPY ./polifarm/WebApi.csproj ./polifarm/
COPY ./Application/Application.csproj ./Application/
COPY ./Domain/Domain.csproj ./Domain/
COPY ./Infra/Infra.csproj ./Infra/

RUN dotnet restore

COPY . .

RUN dotnet publish ./polifarm/WebApi.csproj -c Release -o /app/out

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

COPY --from=build /app/out .

ENTRYPOINT ["dotnet", "WebApi.dll"]
```

## 🔑 Variáveis de Ambiente

Antes de configurar o docker compose, você precisa das seguintes variáveis de ambiente:

## ✅ Variáveis de Ambiente Necessárias

Antes de rodar o Docker Compose, defina as seguintes variáveis de ambiente:

| Variável                  | Descrição                                                                 |
|---------------------------|---------------------------------------------------------------------------|
| `POSTGRES_USER`           | Nome de usuário do banco de dados PostgreSQL                              |
| `POSTGRES_PASSWORD`       | Senha do usuário do banco de dados                                        |
| `POSTGRES_DB`             | Nome do banco de dados PostgreSQL                                         |

## ⚙️ Configuração do Docker Compose

No arquivo `docker-compose.yml`, os 3 serviços principais são definidos:

```yaml
services:
  backend:
    image: ghcr.io/ifpebj-ti/polifarm-backend:latest
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - CONNECTION_STRING=Host=database;Port=5432;Database=${POSTGRES_DB};Username=${POSTGRES_USER};Password=${POSTGRES_PASSWORD}
    ports:
      - "8080:8080"
    networks:
      - app-network

  frontend:
    image: ghcr.io/ifpebj-ti/polifarm-frontend:latest
    ports:
      - "3000:3000"
    networks:
      - app-network

  database:
    image: postgres:latest
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - app-network

volumes:
  db_data:
    driver: local

networks:
  app-network:
    driver: bridge
```

## 🚀 Executando o Projeto

Com todos os arquivos configurados corretamente, vamos ver o passo a passo para rodar o projeto na sua maquina:

### Passo 1:

Primeiro você vai precisar criar um PAT, Personal Access Token, no seu Github:

**Acessar as configurações da sua conta:**

- Vá para: [https://github.com/settings/tokens](https://github.com/settings/tokens)
- Clique em **"Generate new token"** > **"Generate new token (classic)"**

**Configure seu token:**

- **Note (opcional):** Dê um nome descritivo ao token (ex: `CI/CD pipeline`, `Token pessoal`)
- **Expiration:** Escolha a validade do token (ex: 7 dias, 30 dias, 90 dias ou customizado)
- **Scopes:** Selecione o escopo (permissão) que o token precisa. O escopo necessário para rodar o nosso projeto será o:
  - `read:packages`: para usar com GitHub Packages

**Guarde seu token:**

- Clique em **"Generate token"**
- Copie o token gerado

> ⚠️ **Importante:** Esse token será exibido **apenas uma vez**. Copie e guarde com segurança (em um cofre de senhas, por exemplo).


### Passo 2:
Execute o docker login, substituindo o `<PAT>` pelo token que você acabou de criar e `<UserGithub>` pelo seu usuário do GitHub, com seguinte comando:

```bash
echo '<PAT>' | docker login ghcr.io -u <UserGithub> --password-stdin
```

### Passo 3:
No diretório do projeto vamos executar as migrations e rodar o docker-compose:
- Primeiro entre no diretório do backend com o comando ``cd backend``
- Agora vamos executar as migrations com o comando ``dotnet tool run dotnet-ef migrations add "AdicionadoEntidadeUsuario" --project Infra``
- Agora que as migrations foram executadas podemos voltar para o diretório raiz e rodar o docker-compose com os seguintes comandos:

```bash
cd ..
```
> ⚠️ **Importante:** Caso você esteja no Windows execute ``wsl`` no seu PowerShell antes do codigo a seguir.
```bash
POSTGRES_USER=polifarm \
POSTGRES_PASSWORD=polifarm \
POSTGRES_DB=polifarm_db \
docker compose up --build
```
Para parar o projeto com docker:

```bash
POSTGRES_USER=polifarm \
POSTGRES_PASSWORD=polifarm \
POSTGRES_DB=polifarm_db \
docker compose down
```
Após a conclusão, os serviços estarão disponíveis em:

- 🌐 Frontend: `http://localhost:3000`
- 🧠 API: `http://localhost:8080/api/(endpoints)`
- 📄 Swagger/OpenAPI (se estiver em ambiente de desenvolvimento): `http://localhost:8080/swagger/index.html`