Guia completo para implantar a aplicação SQLutions API 4º Semestre usando Docker Compose no Windows e Linux.

## 📋 Índice

- [Visão Geral da Arquitetura](#visão-geral-da-arquitetura)
- [Pré-requisitos](#pré-requisitos)
- [Início Rápido](#início-rápido)
- [Configuração de Ambiente](#configuração-de-ambiente)
- [Descrição dos Serviços](#descrição-dos-serviços)
- [Instruções de Uso](#instruções-de-uso)
- [Modo de Importação de Dados](#modo-de-importação-de-dados)
- [Solução de Problemas](#solução-de-problemas)
- [Configuração Avançada](#configuração-avançada)

---

## 🏗️ Visão Geral da Arquitetura

Esta configuração do Docker Compose implanta uma aplicação full-stack completa com os seguintes serviços:

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Frontend   │────▶│   Backend    │────▶│  PostgreSQL  │◀────│  Importador  │
│  (Vue.js)   │     │ (Spring Boot)│     │  (PostGIS)   │     │  (Python)    │
│  Porta: 80  │     │  Porta: 8080 │     │  Porta: 5432 │     │              │
└─────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

**Dependências entre Serviços:**
1. **PostgreSQL** inicia primeiro e inicializa o esquema do banco de dados
2. **Importador** aguarda o PostgreSQL estar saudável, então importa dados CSV (se necessário)
3. **Backend** aguarda o importador completar com sucesso
4. **Frontend** aguarda o backend estar pronto

---

## 🔧 Pré-requisitos

### Para Windows

1. **Docker Desktop para Windows**
   - Download em: https://www.docker.com/products/docker-desktop/
   - Certifique-se de que o backend WSL 2 está habilitado (recomendado)
   - Mínimo 8GB RAM, 4GB alocados para o Docker
   - Pelo menos 10GB de espaço livre em disco

2. **Git para Windows** (opcional, para clonar repositórios)
   - Download em: https://git-scm.com/download/win

### Para Linux

1. **Docker Engine e Docker Compose**
   
   **Ubuntu/Debian:**
   ```bash
   # Instalar Docker
   sudo apt-get update
   sudo apt-get install -y docker.io docker-compose-plugin
   
   # Adicionar seu usuário ao grupo docker (necessário logout/login)
   sudo usermod -aG docker $USER
   ```

   **Fedora/RHEL:**
   ```bash
   sudo dnf install -y docker docker-compose
   sudo systemctl start docker
   sudo systemctl enable docker
   sudo usermod -aG docker $USER
   ```

2. **Git** (geralmente pré-instalado)
   ```bash
   sudo apt-get install git  # Ubuntu/Debian
   sudo dnf install git      # Fedora/RHEL
   ```

### Requisitos do Sistema

- **CPU:** 2+ núcleos recomendados
- **RAM:** 8GB mínimo (12GB recomendado para importação de dados)
- **Disco:** 10GB de espaço livre (mais se importar grandes conjuntos de dados)
- **Rede:** Conexão com a Internet para construir imagens

---

## 🚀 Início Rápido

### 1. Navegue até o Diretório Deploy

**Windows (PowerShell ou Prompt de Comando):**
```powershell
cd caminho\para\API-4-Semestre\Backend\deploy
```

**Linux (Terminal):**
```bash
cd /caminho/para/API-4-Semestre/Backend/deploy
```

### 2. Configure as Variáveis de Ambiente

Copie o arquivo de exemplo de ambiente:

**Windows:**
```powershell
copy .env.example .env
```

**Linux:**
```bash
cp .env.example .env
```

Edite o arquivo `.env` com seu editor de texto preferido e configure as variáveis (veja a seção [Configuração de Ambiente](#configuração-de-ambiente)).

### 3. Construa e Inicie os Serviços

**Todas as Plataformas:**
```bash
docker compose up -d
```

Este comando irá:
- Construir todas as imagens Docker (apenas na primeira vez, leva 5-15 minutos)
- Iniciar todos os serviços em segundo plano
- Configurar a rede entre os containers

### 4. Monitore o Progresso de Inicialização

**Visualizar logs de todos os serviços:**
```bash
docker compose logs -f
```

**Visualizar logs de um serviço específico:**
```bash
docker compose logs -f backend
docker compose logs -f importer
docker compose logs -f custom-postgres
```

Pressione `Ctrl+C` para parar de seguir os logs (os serviços continuam em execução).

### 5. Acesse a Aplicação

- **Frontend:** http://localhost (porta 80)
- **Backend API:** http://localhost:8080
- **PostgreSQL:** localhost:5432

### 6. Pare a Aplicação

**Parar todos os serviços (containers permanecem):**
```bash
docker compose stop
```

**Parar e remover todos os containers:**
```bash
docker compose down
```

**Parar e remover containers + volumes (⚠️ deleta todos os dados):**
```bash
docker compose down -v
```

---

## ⚙️ Configuração de Ambiente

O arquivo `.env` controla todos os aspectos da implantação. Aqui estão as variáveis disponíveis:

### Configuração do Banco de Dados

```bash
# Credenciais do PostgreSQL
POSTGRES_USER=sqlutions        # Nome de usuário do banco de dados
POSTGRES_PASSWORD=api          # Senha do banco de dados (MUDE EM PRODUÇÃO!)
POSTGRES_DB=api               # Nome do banco de dados

# URL de Conexão do Banco de Dados (usada pelo Spring Boot)
DB_URL=jdbc:postgresql://custom-postgres:5432/
SPRING_DATASOURCE_URL=${DB_URL}${POSTGRES_DB}
```

### Configuração de Branch do Git

```bash
# Branch padrão para ambos os repositórios
GIT_BRANCH=develop-1

# Sobrescrever branches específicos se necessário
BACKEND_BRANCH=${GIT_BRANCH}   # Branch do repositório backend
FRONTEND_BRANCH=${GIT_BRANCH}  # Branch do repositório frontend
```

### Configuração do Modo de Importação

```bash
# Defina como 'true' para importação inicial de dados, 'false' para produção
POSTGRES_IMPORT_MODE=false
```

**Importante:** Veja a seção [Modo de Importação de Dados](#modo-de-importação-de-dados) para detalhes sobre quando usar cada modo.

---

## 🐳 Descrição dos Serviços

### 1. Banco de Dados PostgreSQL (`custom-postgres`)

**Imagem Base:** `postgis/postgis:16-3.4`  
**Nome do Container:** `psql`  
**Porta:** `5432`

**Funcionalidades:**
- Extensão PostGIS para dados geográficos
- Inicialização automática do esquema via `init.sql`
- Seed de usuários iniciais via `seed_usuarios_iniciais.sql`
- Dois modos de operação: Importação (rápido) e Produção (seguro)
- Health check para garantir que o banco está pronto antes dos serviços dependentes iniciarem

**Configuração:**
- **Modo Importação:** Otimizado para carregamento em massa de dados (desabilita fsync, aumenta buffers, consumo mais alto de RAM e processador)
- **Modo Produção:** Configurações seguras com total conformidade ACID

### 2. Importador de Dados (`importer`)

**Imagem Base:** `python:3.11-slim`  
**Propósito:** Importar dados CSV do diretório `/app/data`

**Funcionalidades:**
- Processamento paralelo para múltiplos arquivos CSV
- Idempotente (verifica se os dados já existem antes de importar)
- Reconfigura automaticamente o PostgreSQL para configurações de produção após a importação
- Usa comando `COPY` para carregamento em massa eficiente

**Localização dos Arquivos CSV:**
Coloque seus arquivos CSV em: `deploy/data/` (crie este diretório se não existir)

**Formato CSV Esperado:**
```
camera_latitude,camera_longitude,camera_numero,DataHoraTz,endereco,tipoVeiculo,velocidade,velocidadeRegulamentada
-23.550520,-46.633308,RAD001,2024-01-01 12:00:00,Av. Paulista,Carro,60,50
```

### 3. Backend Spring Boot (`backend`)

**Imagem Base:** `eclipse-temurin:17-jre-jammy`  
**Nome do Container:** `spring-boot-app`  
**Porta:** `8080`

**Funcionalidades:**
- Build multi-estágio (compila código Java, executa apenas o JAR)
- Clona repositório backend no momento do build
- Conecta ao banco de dados PostgreSQL
- Endpoints REST API para gerenciamento de leituras de radar

**Argumentos de Build:**
- `BACKEND_BRANCH`: Branch do Git para clonar
- `REPO_URL`: URL do repositório backend

### 4. Frontend Vue.js (`frontend`)

**Imagem Base:** `nginx:stable-alpine`  
**Nome do Container:** `vue-app`  
**Porta:** `80`

**Funcionalidades:**
- Build multi-estágio (constrói app Vue.js, serve com Nginx)
- Clona repositório frontend no momento do build
- Limite de memória Node.js aumentado para build (4GB)
- Servir arquivos estáticos via Nginx

**Argumentos de Build:**
- `FRONTEND_BRANCH`: Branch do Git para clonar
- `REPO_URL`: URL do repositório frontend

---

## 📖 Instruções de Uso

### Iniciando a Aplicação

#### Início Padrão (Modo Produção)
```bash
# Certifique-se de que POSTGRES_IMPORT_MODE=false no .env
docker compose up -d
```

#### Configuração Inicial com Importação de Dados
```bash
# 1. Defina o modo de importação no .env
# POSTGRES_IMPORT_MODE=true

# 2. Coloque arquivos CSV no diretório deploy/data/

# 3. Inicie os serviços
docker compose up -d

# 4. Monitore o progresso da importação
docker compose logs -f importer

# 5. Após a importação completar, atualize o .env
# POSTGRES_IMPORT_MODE=false

# 6. Reinicie o PostgreSQL para aplicar configurações de produção
docker compose restart custom-postgres
```

### Visualizando Logs

**Todos os serviços:**
```bash
docker compose logs
```

**Serviço específico com atualizações ao vivo:**
```bash
docker compose logs -f backend
```

**Últimas 100 linhas:**
```bash
docker compose logs --tail=100
```

### Verificando Status dos Serviços

```bash
docker compose ps
```

A saída mostra:
- Nome do serviço
- Status (Up/Down)
- Mapeamento de portas
- Status de saúde

### Acessando Shells dos Serviços

**PostgreSQL:**
```bash
docker compose exec custom-postgres psql -U sqlutions -d api
```

**Backend:**
```bash
docker compose exec backend bash
```

**Verificar dados no banco:**
```bash
docker compose exec custom-postgres psql -U sqlutions -d api -c "SELECT COUNT(*) FROM leitura;"
```

### Reconstruindo Serviços

**Reconstruir serviço específico após mudanças no código:**
```bash
docker compose build backend
docker compose up -d backend
```

**Reconstruir todos os serviços:**
```bash
docker compose build
docker compose up -d
```

**Forçar reconstrução (sem cache):**
```bash
docker compose build --no-cache
docker compose up -d
```

### Atualizando para o Código Mais Recente

Como os Dockerfiles clonam repositórios, para atualizar para o código mais recente:

```bash
# 1. Parar serviços
docker compose down

# 2. Remover imagens antigas
docker compose build --no-cache

# 3. Iniciar com imagens novas
docker compose up -d
```

---

## 📊 Modo de Importação de Dados

O serviço PostgreSQL suporta dois modos de operação controlados pela variável de ambiente `POSTGRES_IMPORT_MODE`. Essas configurações podem ser modificadas pelo arquivo `deploy/postgres/entrypoint.sh`.

### Modo Importação (`POSTGRES_IMPORT_MODE=true`)

**Use quando:** Importar grandes conjuntos de dados CSV pela primeira vez

**Otimizações:**
- `fsync=off` – Escritas mais rápidas, mas inseguro em caso de crash
- `maintenance_work_mem=1GB` – Mais memória para indexação
- `max_wal_size=6GB` – Log write-ahead maior
- `checkpoint_timeout=3600s` – Checkpoints menos frequentes
- `shared_buffers=2GB` – Mais memória cache

**⚠️ Aviso:** Risco de corrupção de dados se o sistema crashar durante a importação. Use apenas para carregamento inicial de dados.

### Modo Produção (`POSTGRES_IMPORT_MODE=false`)

**Use quando:** Executar normalmente após os dados serem importados

**Configurações Seguras:**
- `fsync=on` – Durabilidade completa dos dados
- `maintenance_work_mem=256MB` – Memória padrão
- `max_wal_size=2GB` – Tamanho conservador do WAL
- `checkpoint_timeout=900s` – Checkpoints frequentes
- `shared_buffers=512MB` – Cache padrão

**Fluxo de Trabalho Recomendado:**

1. Configuração inicial: Defina `POSTGRES_IMPORT_MODE=true`
2. Inicie os serviços e aguarde a importação completar
3. Mude para `POSTGRES_IMPORT_MODE=false` no `.env`
4. Reinicie o PostgreSQL: `docker compose restart custom-postgres`

---

## 🐛 Solução de Problemas

### Problemas Comuns e Soluções

#### Problema: "Porta já em uso"
Caso apenas o contêiner do PostgreSQL não esteja funcionando, esse é provavelmente o motivo.
**Erro:**
```
Error: bind: address already in use
```

**Solução:**

**Windows:**
```powershell
# Verificar o que está usando as portas 80, 8080 ou 5432
netstat -ano | findstr "80"
netstat -ano | findstr "8080"
netstat -ano | findstr "5432"

# Matar o processo usando a porta (substitua PID pelo ID do processo real)
taskkill /PID <PID> /F
```

**Linux:**
```bash
# Verificar o que está usando a porta
sudo lsof -i :80
sudo lsof -i :8080
sudo lsof -i :5432

# Matar o processo
sudo kill -9 <PID>
```

Ou altere a porta no `docker-compose.yaml`:
```yaml
ports:
  - "8081:8080"  # Usar 8081 no host ao invés de 8080
```

#### Problema: Backend falha ao conectar ao banco de dados

**Sintomas:**
```
org.postgresql.util.PSQLException: Connection refused
```

**Soluções:**

1. **Verificar saúde do PostgreSQL:**
   ```bash
   docker compose ps custom-postgres
   ```
   Deve mostrar status "healthy".

2. **Verificar logs do PostgreSQL:**
   ```bash
   docker compose logs custom-postgres
   ```

3. **Verificar variáveis de ambiente:**
   ```bash
   docker compose exec backend env | grep POSTGRES
   ```

4. **Reiniciar serviços em ordem:**
   ```bash
   docker compose restart custom-postgres
   sleep 10
   docker compose restart backend
   ```

#### Problema: Importador falha ou trava

**Soluções:**

1. **Verificar se o diretório de dados existe e tem arquivos CSV:**
   ```bash
   ls -la deploy/data/
   ```

2. **Verificar logs do importador:**
   ```bash
   docker compose logs importer
   ```

3. **Verificar manualmente se os dados já existem:**
   ```bash
   docker compose exec custom-postgres psql -U sqlutions -d api -c "SELECT COUNT(*) FROM leitura;"
   ```

4. **Resetar e reimportar:**
   ```bash
   # Parar todos os serviços
   docker compose down -v
   
   # Remover dados do banco (mantém arquivos CSV)
   # Então iniciar novamente
   docker compose up -d
   ```

#### Problema: Sem memória durante o build

**Erro:**
```
FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
```

**Solução:**

Isso normalmente acontece durante o build do frontend. O Dockerfile do frontend já define:
```dockerfile
ENV NODE_OPTIONS="--max-old-space-size=4096"
```

Se ainda falhar:

1. **Aumentar alocação de memória do Docker:**
   - **Windows/Mac:** Docker Desktop → Configurações → Recursos → Memória → Definir para 8GB+
   - **Linux:** Ajustar recursos do sistema

2. **Construir frontend separadamente:**
   ```bash
   docker compose build --no-cache frontend
   ```

#### Problema: Serviços iniciam mas frontend mostra erro de conexão

**Soluções:**

1. **Verificar se o backend está respondendo:**
   ```bash
   curl http://localhost:8080
   ```

2. **Verificar configuração do frontend:**
   O frontend pode precisar ser configurado com a URL da API do backend. Verifique o repositório do frontend para configuração de ambiente.

3. **Verificar console do navegador para erros CORS:**
   O backend pode precisar de configuração CORS. Verifique configurações CORS do Spring Boot.

#### Problema: Permissão negada no Linux

**Erro:**
```
permission denied while trying to connect to the Docker daemon socket
```

**Solução:**
```bash
# Adicionar usuário ao grupo docker
sudo usermod -aG docker $USER

# Fazer logout e login, ou executar:
newgrp docker

# Testar
docker compose ps
```

---

## 🔧 Configuração Avançada

### Persistindo Dados

Os dados do banco de dados são automaticamente persistidos em um volume Docker chamado `pgdata`. 

**Visualizar volumes:**
```bash
docker volume ls
```

**Backup do banco de dados:**
```bash
docker compose exec custom-postgres pg_dump -U sqlutions api > backup.sql
```

**Restaurar banco de dados:**
```bash
cat backup.sql | docker compose exec -T custom-postgres psql -U sqlutions -d api
```

### Configuração Personalizada do PostgreSQL

Edite `deploy/postgres/entrypoint.sh` para modificar parâmetros do PostgreSQL para os modos de importação ou produção.

### Escalando Serviços

Para executar múltiplas instâncias do backend:

```bash
docker compose up -d --scale backend=3
```

**Nota:** Você precisará adicionar um balanceador de carga (como Nginx) na frente das instâncias do backend.

### Usando Branches Diferentes

Para testar uma branch git diferente sem modificar o `.env`:

```bash
# Definir variáveis de ambiente no comando (Linux/Mac)
BACKEND_BRANCH=feature-branch docker compose up -d backend

# Windows PowerShell
$env:BACKEND_BRANCH="feature-branch"; docker compose up -d backend
```

### Conectando da Máquina Host

Para conectar ao PostgreSQL da sua máquina host (ex: usando pgAdmin, DBeaver):

```
Host: localhost
Porta: 5432
Banco de Dados: api
Usuário: sqlutions
Senha: senha (ou sua senha configurada)
```

### Health Checks

O serviço PostgreSQL inclui um health check:

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U sqlutions -d api"]
  interval: 10s
  timeout: 5s
  retries: 5
```

Visualizar status de saúde:
```bash
docker compose ps
```

### Configuração de Rede

Todos os serviços estão na mesma rede Docker e podem se comunicar usando nomes de serviços:

- Backend conecta ao banco de dados: `custom-postgres:5432`
- Frontend conecta ao backend: `backend:8080`
- Importador conecta ao banco de dados: `custom-postgres:5432`

---

## 📚 Recursos Adicionais

### Links dos Repositórios
- **Backend:** https://github.com/SQLutions-FATEC/API-4-Semestre-Backend
- **Frontend:** https://github.com/SQLutions-FATEC/API-4-Semestre-Frontend

### Documentação das Tecnologias
- [Docker Compose](https://docs.docker.com/compose/)
- [Spring Boot](https://spring.io/projects/spring-boot)
- [Vue.js](https://vuejs.org/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [PostGIS](https://postgis.net/documentation/)

### Guia Rápido de Comandos Úteis

```bash
# Iniciar serviços
docker compose up -d

# Parar serviços
docker compose down

# Visualizar logs
docker compose logs -f [nome-servico]

# Verificar status
docker compose ps

# Reconstruir
docker compose build [nome-servico]

# Executar comando em container
docker compose exec [nome-servico] [comando]

# Remover tudo incluindo volumes
docker compose down -v

# Atualizar imagens
docker compose pull
docker compose up -d

# Visualizar uso de recursos
docker stats
```

---

## 🆘 Obtendo Ajuda

Se você encontrar problemas não cobertos neste guia:

1. Verifique os logs: `docker compose logs -f`
2. Revise a seção [Solução de Problemas](#solução-de-problemas)
3. Abra uma issue no respectivo repositório GitHub
4. Consulte a documentação do Docker e dos serviços específicos

---

**Última Atualização:** Outubro 2025  
**Mantido por:** Equipe SQLutions-FATEC
