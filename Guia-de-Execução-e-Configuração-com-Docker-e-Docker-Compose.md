# 🐳 Guia de Execução e Configuração com Docker e Docker Compose

Este documento descreve o processo completo para configurar e executar o ambiente do projeto utilizando **Docker** e **Docker Compose**. Ele inclui a construção de containers para o frontend (Next.js) e o backend (.NET).


## 📦 Pré-requisitos

Antes de iniciar, verifique se os seguintes requisitos estão instalados em sua máquina:

- [Docker](https://www.docker.com/products/docker-desktop)
- [Docker Compose](https://docs.docker.com/compose/)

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
├── config/
│   ├── config.alloy
│   ├── grafana-datasources.yaml
│   ├── loki-config.yaml
│   ├── prometheus.yml
│   └── tempo.yaml   
│
├── docker-compose-dev.yml
├── docker-compose-management.yml
├── docker-compose-npm.yml
├── docker-compose-observability.yml
└── docker-compose-prod.yml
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
COPY ./Tests/Tests.csproj ./Tests/

RUN dotnet restore

COPY . .

RUN dotnet publish ./polifarm/WebApi.csproj -c Release -o /app/out

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

COPY --from=build /app/out .

ENTRYPOINT ["dotnet", "WebApi.dll"]
```

## 🔑 Variáveis de Ambiente

Antes de configurar o docker compose, você precisa criar um arquivo .env (utilize o .env.example como modelo) com as seguintes variáveis de ambiente:

## ✅ Variáveis de Ambiente Necessárias

Antes de rodar o Docker Compose, defina as seguintes variáveis de ambiente:

| Variável                  | Descrição                                                                 |
|---------------------------|---------------------------------------------------------------------------|
| `PORT_MACHINE_POSTGRES`   | Porta exposta na máquina para o PostgreSQL (ex: `5432`)                   |
| `POSTGRES_DB`             | Nome do banco de dados PostgreSQL                                         |
| `POSTGRES_USER`           | Nome de usuário do banco de dados PostgreSQL                              |
| `POSTGRES_PASSWORD`       | Senha do usuário do banco de dados                                        |
| `PORT_MACHINE_BACKEND`    | Porta exposta na máquina para o backend (ex: `8080`)                      |
| `JWT_SETTINGS__SECRET`    | Chave secreta usada para assinar o token JWT                              |
| `JWT_SETTINGS__ISS`       | Identificador do emissor do token JWT                                     |
| `JWT_SETTINGS__AUD`       | Identificador do público-alvo do token JWT                                |
| `PORT_MACHINE_FRONTEND`   | Porta exposta na máquina para o frontend (ex: `3000`)                     |
| `NEXT_PUBLIC_BASE_URL`    | URL do backend                                                            |
| `NEXTAUTH_URL`            | URL base da aplicação para callbacks e autenticação                       |
| `NEXTAUTH_SECRET`         | Chave secreta para criptografar sessões e tokens JWT                      |
| `HOME_PATH`               | Diretório da sua pasta config                                             |
| `PORT_MACHINE_ALLOY`      | Porta da interface web do alloy                                           |
| `PORT_MACHINE_PROMETHEUS` | Porta da interface web do prometheus                                      |
| `PORT_MACHINE_LOKI`       | Porta do loki                                                             |
| `PORT_MACHINE_TEMPO`      | Porta do tempo                                                            |
| `PORT_MACHINE_GRAFANA`    | Porta da interface web do grafana                                         |
| `PORT_MACHINE_NGINX`      | Porta da interface web do nginx                                           |

## ⚙️ Configuração do Docker Compose Para Ambiente de Testes

No arquivo `docker-compose-dev.yml`, os 3 serviços principais são definidos:

```yaml
services:
  backend:
    build: ./backend
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - CONNECTION_STRING=Host=database;Port=${PORT_MACHINE_POSTGRES};Database=${POSTGRES_DB};Username=${POSTGRES_USER};Password=${POSTGRES_PASSWORD}
      - JWT_SETTINGS__SECRET=${JWT_SETTINGS__SECRET}
      - JWT_SETTINGS__ISS=${JWT_SETTINGS__ISS}
      - JWT_SETTINGS__AUD=${JWT_SETTINGS__AUD}
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy:4317
    ports:
      - '${PORT_MACHINE_BACKEND}:8080'
    networks:
      - backend-network
      - frontend-network
      - observability-network
      - management-network
    depends_on:
      database:
        condition: service_healthy
    restart: unless-stopped

  frontend:
    build: ./frontend
    ports:
      - '${PORT_MACHINE_FRONTEND}:3000'
    environment:
      - NODE_ENV=development
      - NEXT_PUBLIC_BASE_URL=${NEXT_PUBLIC_BASE_URL}
      - NEXTAUTH_URL=${NEXTAUTH_URL}
      - NEXTAUTH_SECRET=${NEXTAUTH_SECRET}
    networks:
      - frontend-network
      - observability-network
      - management-network
    restart: unless-stopped

  database:
    image: postgres:17
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    ports:
      - '${PORT_MACHINE_POSTGRES}:5432'
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - backend-network
      - observability-network
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "${POSTGRES_USER}", "-d", "${POSTGRES_DB}"]
      interval: 30s
      timeout: 10s
      retries: 5
    restart: unless-stopped

volumes:
  db_data:
    driver: local

networks:
  backend-network:
  frontend-network:

  observability-network:
    external: true
  management-network:
    external: true
```

## ⚙️ Configuração do Docker Compose Para Ambiente de Produção

No arquivo `docker-compose-prod.yml`, os 3 serviços principais são definidos:

```yaml
services:
  backend:
    image: ghcr.io/ifpebj-ti/polifarm-backend:latest
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - CONNECTION_STRING=Host=database;Port=${PORT_MACHINE_POSTGRES};Database=${POSTGRES_DB};Username=${POSTGRES_USER};Password=${POSTGRES_PASSWORD}
      - JWT_SETTINGS__SECRET=${JWT_SETTINGS__SECRET}
      - JWT_SETTINGS__ISS=${JWT_SETTINGS__ISS}
      - JWT_SETTINGS__AUD=${JWT_SETTINGS__AUD}
      - OTEL_EXPORTER_OTLP_ENDPOINT=http://alloy:4317
    ports:
      - '${PORT_MACHINE_BACKEND}:8080'
    networks:
      - backend-network
      - frontend-network
      - observability-network
      - management-network
    depends_on:
      database:
        condition: service_healthy
    restart: unless-stopped

  frontend:
    image: ghcr.io/ifpebj-ti/polifarm-frontend:latest
    ports:
      - '${PORT_MACHINE_FRONTEND}:3000'
    environment:
      - NODE_ENV=production
      - NEXT_PUBLIC_BASE_URL=${NEXT_PUBLIC_BASE_URL}
      - NEXTAUTH_URL=${NEXTAUTH_URL}
      - NEXTAUTH_SECRET=${NEXTAUTH_SECRET}
    networks:
      - frontend-network
      - observability-network
      - management-network
    restart: unless-stopped

  database:
    image: postgres:17
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    ports:
      - '${PORT_MACHINE_POSTGRES}:5432'
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - backend-network
      - observability-network
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "${POSTGRES_USER}", "-d", "${POSTGRES_DB}"]
      interval: 30s
      timeout: 10s
      retries: 5
    restart: unless-stopped

volumes:
  db_data:
    driver: local

networks:
  backend-network:
  frontend-network:

  observability-network:
    external: true
  management-network:
    external: true
```

## ⚙️ Configuração do Docker Compose Para Stack de Observabilidade

No arquivo `docker-compose-observability.yml`, os 6 serviços principais são definidos:

```yaml
services:
  loki:
    image: grafana/loki:3.4.2
    container_name: loki
    ports:
      - '${PORT_MACHINE_LOKI}:3100'
    networks:
      - observability-network
    volumes:
      - ${HOME_PATH}/config/loki-config.yaml:/etc/loki/local-config.yaml
    command: -config.file=/etc/loki/local-config.yaml
    restart: unless-stopped

  alloy:
    image: grafana/alloy:v1.9.2
    ports:
      - '${PORT_MACHINE_ALLOY}:12345'
      - 4318:4318
      - 4317:4317
    networks:
      - observability-network
    volumes:
      - ${HOME_PATH}/config/config.alloy:/etc/alloy/config.alloy
    command: run --server.http.listen-addr=0.0.0.0:12345 --storage.path=/var/lib/alloy/data /etc/alloy/config.alloy
    depends_on:
      - loki

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - '${PORT_MACHINE_PROMETHEUS}:9090'
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--web.enable-remote-write-receiver'
      - '--enable-feature=otlp-write-receiver'
      - '--enable-feature=exemplar-storage'
      - '--enable-feature=native-histograms'
    volumes:
      - ${HOME_PATH}/config/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    networks:
      - observability-network
    restart: unless-stopped

  tempo:
    image: grafana/tempo:2.7.1
    container_name: tempo
    command: [ "-config.file=/etc/tempo.yaml" ]
    volumes:
      - ${HOME_PATH}/config/tempo.yaml:/etc/tempo.yaml
      - tempo_data:/var/tempo
    ports:
      - '${PORT_MACHINE_TEMPO}:3200'
    networks:
      - observability-network
    restart: unless-stopped

  grafana:
    image: grafana/grafana-oss:latest
    container_name: grafana
    ports:
      - '${PORT_MACHINE_GRAFANA}:3000'
    volumes:
      - grafana_data:/var/lib/grafana
      - ${HOME_PATH}/config/grafana-datasources.yaml:/etc/grafana/provisioning/datasources/datasources.yaml
    restart: unless-stopped
    networks:
      - observability-network
      - management-network

  node_exporter:
    image: quay.io/prometheus/node-exporter:v1.5.0
    container_name: node_exporter
    command: '--path.rootfs=/host'
    pid: host
    restart: unless-stopped
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    networks:
      - observability-network

volumes:
  prometheus_data:
    driver: local
  grafana_data:
    driver: local
  tempo_data:
    driver: local

networks:
  observability-network:
    external: true
  management-network:
    external: true
```

## ⚙️ Configuração do Docker Compose Para Stack de Gerenciamento

No arquivo `docker-compose-management.yml`, o serviço do Portainer é definido:

```yaml
services:
  portainer:
    image: portainer/portainer-ee:latest
    container_name: portainer
    security_opt:
      - no-new-privileges:true
    ports:
      - "9443:9443"
      - "8000:8000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data
    networks:
      - management-network
    restart: unless-stopped

networks:
  management-network:
    external: true
volumes:
  portainer_data:
```

## ⚙️ Configuração do Docker Compose Para Stack do NPM

No arquivo `docker-compose-npm.yml`, o serviço do Ngnix Proxy Manager é definidos:

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: npm
    restart: unless-stopped
    ports:
      - "80:80" # Tráfego HTTP público
      - "443:443" # Tráfego HTTPS público
      - "${PORT_MACHINE_NGINX}:81" # Interface de administração do NPM
    volumes:
      - npm_data:/data
      - npm_letsencrypt:/etc/letsencrypt
    networks:
      - management-network

networks:
  management-network:
    external: true

volumes:
  npm_data:
    driver: local
  npm_letsencrypt:
    driver: local
```

> ⚠️ **Obs.:** Antes de rodar o docker compose, precisamos criar duas redes que vão servir para a comunicação entre as stacks de observabilidade, gerenciamento e da aplicação
```bash

docker network create observability-network
docker network create management-network

```

## 🚀 Executando o Projeto

Com todos os arquivos configurados corretamente, vamos ver o passo a passo para rodar o projeto na sua maquina:

> ⚠️ **Obs.:** Caso deseje rodar o `docker-compose-dev.yml` — que, ao invés de buscar as imagens diretamente do GitHub Container Registry (GHCR), realiza o build da imagem Docker localmente via Dockerfile — pode pular para o passo 3.

### Passo 1:

A imagem da nossa aplicação pode estar privada então primeiro você vai precisar criar um PAT, Personal Access Token, no seu Github:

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

Se funcionar corretamente, você verá:
```
Login Succeeded
```

### Passo 3:
Agora você pode escolher executar a stack que você desejar utilizando os seguintes comando:

Para rodar o ambiente de teste da aplicação:
```bash
docker compose --env-file .env -f docker-compose-dev.yml up --build
```

Para parar o ambiente de teste da aplicação:
```bash
docker compose --env-file .env -f docker-compose-dev.yml down
```

Para rodar a stack de observabilidade:
```bash
docker compose --env-file .env -f docker-compose-observability.yml up
```

Para parar a stack de observabilidade:
```bash
docker compose --env-file .env -f docker-compose-observability.yml down
```

Para rodar o ambiente de produção da aplicação:
```bash
docker compose --env-file .env -f docker-compose-prod.yml up
```

Para parar o ambiente de produção da aplicação:
```bash
docker compose --env-file .env -f docker-compose-prod.yml down
```

Para rodar a stack de gerenciamento:
```bash
docker compose -f docker-compose-management.yml up
```

Para parar a stack de gerenciamento:
```bash
docker compose -f docker-compose-management.yml down
```

Para rodar a stack do NPM:
```bash
docker compose --env-file .env -f docker-compose-npm.yml up
```

Para parar a stack do NPM:
```bash
docker compose --env-file .env -f docker-compose-npm.yml down
```

## 🔔 Usuário de teste

Ao rodar o backend e o banco pela primeira vez, as seeds e as migrations vão executar. Nisso, criamos um usuário que podemos usar para fazer login na aplicação e testar suas funcionalidades, essas são as credenciais deste usuário:
E-mail: joao.silva@polifarm.com
Senha: Oi@12345

Usuário Admin:
E-mail: teste@gmail.com
Senha: teste@gmail.com_123.456.789-10

## 🔔 Links dashboards do grafana
[Métricas da Aplicação](https://grafana.com/orgs/dotnetteam)
[Métricas da Máquina](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)

Para visualização dos Traces e Logs da aplicação você pode usar a aba Drilldown do grafana.

## ✅ Conclusão
Após a conclusão, os serviços principais da aplicação estarão disponíveis em:

- 🌐 Frontend: `http://localhost:3000`
- 🧠 API: `http://localhost:8080/api/(endpoints)`
- 📄 Swagger/OpenAPI (se estiver no ambiente de teste): `http://localhost:8080/swagger/index.html`