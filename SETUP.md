# 🚀 Guia Completo de Setup - Draw.pio

## Índice
1. [Pré-requisitos](#pré-requisitos)
2. [Setup Local](#setup-local)
3. [Setup com Docker](#setup-com-docker)
4. [Configuração do Banco de Dados](#configuração-do-banco-de-dados)
5. [Variáveis de Ambiente](#variáveis-de-ambiente)
6. [Primeira Execução](#primeira-execução)
7. [Troubleshooting](#troubleshooting)

## Pré-requisitos

### Instalação Global

```bash
# Node.js 18+ (verificar versão)
node --version  # v18.0.0 ou superior
npm --version   # 9.0.0 ou superior

# Java 17+
java -version   # openjdk 17 ou superior

# PostgreSQL 14+
psql --version  # PostgreSQL 14 ou superior

# Git
git --version   # 2.30.0 ou superior
```

### Instalação em Windows

```powershell
# Usando Chocolatey (recomendado)
choco install nodejs java postgresql git docker-desktop

# Ou baixar manualmente:
# - Node.js: https://nodejs.org/
# - Java: https://www.oracle.com/java/technologies/downloads/
# - PostgreSQL: https://www.postgresql.org/download/windows/
# - Docker: https://www.docker.com/products/docker-desktop
```

### Instalação em macOS

```bash
# Usando Homebrew
brew install node java postgresql git docker

# Verificar instalações
node --version
java -version
psql --version
```

### Instalação em Linux (Ubuntu/Debian)

```bash
# Update
sudo apt update && sudo apt upgrade -y

# Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs

# Java
sudo apt install openjdk-17-jdk

# PostgreSQL
sudo apt install postgresql postgresql-contrib

# Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

## Setup Local

### 1. Clonar Repositório

```bash
git clone https://github.com/gabheart/draw.pio.git
cd draw.pio
```

### 2. Setup Frontend

```bash
cd frontend

# Instalar dependências
npm install

# Criar arquivo .env
cat > .env << EOF
VITE_API_URL=http://localhost:8080/api
VITE_WS_URL=ws://localhost:8080/ws
EOF

# Executar em desenvolvimento
npm run dev

# Saída esperada:
# ➜  Local:   http://localhost:5173/
# ➜  Press q to quit
```

### 3. Setup Backend

```bash
cd ../backend

# Compilar projeto
mvn clean install

# Aguarde a conclusão (5-10 minutos na primeira vez)

# Executar aplicação
mvn spring-boot:run

# Saída esperada:
# Started DrawPioApplication in 5.234 seconds (JVM running for 5.678)
```

### 4. Verificar Status

```bash
# Frontend está ok se:
curl http://localhost:5173

# Backend está ok se:
curl http://localhost:8080/api/health

# Deve retornar:
# {"status":"UP"}
```

## Setup com Docker

### 1. Pré-requisito: Docker e Docker Compose

```bash
docker --version   # Docker 20.10+
docker-compose --version  # Docker Compose 2.0+
```

### 2. Iniciar com Docker Compose

```bash
# Na raiz do projeto
docker-compose up -d

# Aguarde 30-60 segundos para inicializar

# Verificar status
docker-compose ps

# Saída esperada:
# NAME              STATUS           PORTS
# draw-pio-db       Up 2 minutes     5432/tcp
# draw-pio-backend  Up 1 minute      8080/tcp
# draw-pio-frontend Up 1 minute      3000/tcp
```

### 3. Acessar Aplicação

- Frontend: http://localhost:5173
- Backend: http://localhost:8080/api
- Swagger UI: http://localhost:8080/api/swagger-ui.html
- PostgreSQL: localhost:5432

### 4. Parar Containers

```bash
docker-compose down

# Limpar volumes (deletar dados)
docker-compose down -v
```

## Configuração do Banco de Dados

### PostgreSQL Local

```bash
# Iniciar serviço PostgreSQL
sudo service postgresql start  # Linux
brew services start postgresql  # macOS
# Windows: usar PostgreSQL App ou Services

# Conectar ao PostgreSQL
psql -U postgres

# Criar banco de dados
CREATE DATABASE draw_pio;

# Criar usuário
CREATE USER drawpio_user WITH PASSWORD 'secure_password_123';

# Dar permissões
GRANT ALL PRIVILEGES ON DATABASE draw_pio TO drawpio_user;
\q  # Sair
```

### Verificar Conexão

```bash
psql -U drawpio_user -d draw_pio -h localhost

# Deve conectar sem erros
# draw_pio=>
```

### Migrations Automáticas

As migrations Flyway rodão automaticamente na primeira execução do backend.

```bash
# Verificar migrations
# Arquivo: backend/src/main/resources/db/migration/

ls backend/src/main/resources/db/migration/
# V1__init_schema.sql
# V2__add_comments_table.sql
# etc...
```

## Variáveis de Ambiente

### Frontend (.env)

```bash
cd frontend
cat > .env << 'EOF'
# API Configuration
VITE_API_URL=http://localhost:8080/api
VITE_WS_URL=ws://localhost:8080/ws

# Application
VITE_APP_NAME=Draw.pio
VITE_APP_VERSION=1.0.0

# Feature Flags
VITE_ENABLE_COLLABORATION=true
VITE_ENABLE_EXPORT=true
VITE_MAX_CANVAS_SIZE=4096

# Storage
VITE_LOCAL_STORAGE_KEY=drawpio_project
VITE_AUTO_SAVE_INTERVAL=30000

# Logging
VITE_LOG_LEVEL=info
EOF
```

### Backend (application.yml)

```yaml
# backend/src/main/resources/application.yml

spring:
  application:
    name: draw-pio
  jpa:
    hibernate:
      ddl-auto: validate
    properties:
      hibernate:
        format_sql: true
        jdbc:
          batch_size: 10
  datasource:
    url: jdbc:postgresql://localhost:5432/draw_pio
    username: drawpio_user
    password: secure_password_123
    hikari:
      maximum-pool-size: 10
  flyway:
    enabled: true
    locations: classpath:db/migration

jwt:
  secret: seu_secret_jwt_aqui_minimo_256_bits_recomendado
  expiration: 86400000  # 24 horas em ms
  refresh-expiration: 2592000000  # 30 dias em ms

aws:
  s3:
    bucket: seu-bucket-s3
    region: us-east-1
  credentials:
    access-key: sua_access_key
    secret-key: sua_secret_key

server:
  port: 8080
  servlet:
    context-path: /api
```

## Primeira Execução

### 1. Criar Conta

```bash
# Frontend está rodando em http://localhost:5173
# Clique em "Sign Up"
# Preencha:
# - Email: seu@email.com
# - Username: seu_username
# - Password: senha_segura

# Vai redirecionar para login
```

### 2. Fazer Login

```bash
# Email: seu@email.com
# Password: senha_segura

# Vai abrir o Editor
```

### 3. Criar Primeiro Projeto

```bash
# Clique em "New Project"
# Escolha:
# - Width: 1920px
# - Height: 1080px
# - Background: #FFFFFF

# Editor abre com canvas em branco
```

### 4. Testar Funcionalidades

```bash
# 1. Desenhar
#    - Selecionar ferramenta "Brush"
#    - Desenhar no canvas

# 2. Criar camada
#    - Painél direito > "Layers"
#    - Clique "+"

# 3. Exportar
#    - File > Export
#    - Escolher formato PNG
#    - Salvar

# 4. Salvar projeto
#    - File > Save (ou Ctrl+S)
#    - Backend auto-salva
```

## Troubleshooting

### Frontend não conecta no Backend

```bash
# 1. Verificar se backend está rodando
curl http://localhost:8080/api/health

# 2. Verificar CORS no backend
# Em backend/src/main/java/com/drawpio/config/CorsConfig.java
# Certificar que http://localhost:5173 está permitido

# 3. Limpar cache do navegador
# Ctrl+Shift+Delete (Chrome)
# Cmd+Shift+Delete (Firefox)
```

### Erro: "Connection refused" ao conectar PostgreSQL

```bash
# 1. Verificar se PostgreSQL está rodando
sudo service postgresql status  # Linux
brew services list  # macOS

# 2. Iniciar se não estiver
sudo service postgresql start  # Linux
brew services start postgresql  # macOS

# 3. Verificar credenciais em application.yml
# username: drawpio_user
# password: secure_password_123
# url: jdbc:postgresql://localhost:5432/draw_pio

# 4. Resetar banco de dados
psql -U postgres -c "DROP DATABASE IF EXISTS draw_pio;"
psql -U postgres -c "CREATE DATABASE draw_pio;"
```

### Erro: "Port 5173 already in use"

```bash
# Encontrar processo usando a porta
lsof -i :5173  # macOS/Linux
netstat -ano | findstr :5173  # Windows

# Matar processo
kill -9 <PID>  # macOS/Linux
taskkill /PID <PID> /F  # Windows

# Ou usar porta diferente
npm run dev -- --port 5174
```

### Erro: "Port 8080 already in use"

```bash
# Encontrar processo
lsof -i :8080  # macOS/Linux
netstat -ano | findstr :8080  # Windows

# Matar processo
kill -9 <PID>  # macOS/Linux

# Ou mudar porta em application.yml
server:
  port: 8081
```

### Docker: Container não inicia

```bash
# Ver logs
docker-compose logs draw-pio-backend
docker-compose logs draw-pio-frontend

# Rebuild e restart
docker-compose down
docker-compose build --no-cache
docker-compose up -d

# Verificar storage
docker system prune -a
```

### Erro: Maven download lento

```bash
# Usar mirror diferente em backend/pom.xml
<repositories>
  <repository>
    <id>aliyun</id>
    <url>https://maven.aliyun.com/repository/public</url>
  </repository>
</repositories>
```

### Erro: "Cannot find module" no Frontend

```bash
# Limpar node_modules
rm -rf frontend/node_modules
rm frontend/package-lock.json

# Reinstalar
cd frontend
npm install

# Limpar cache Vite
rm -rf frontend/.vite
npm run dev
```

## Verificação Final

```bash
# 1. Frontend
curl http://localhost:5173  # Deve retornar HTML

# 2. Backend Health
curl http://localhost:8080/api/health  # {"status":"UP"}

# 3. Swagger
curl http://localhost:8080/api/swagger-ui.html  # Deve abrir

# 4. Banco de dados
psql -U drawpio_user -d draw_pio -c "SELECT 1;"  # SELECT 1

# Se tudo ok, aplicação está pronta! 🎉
```

---

**Pronto para começar a desenvolver! 🚀**
