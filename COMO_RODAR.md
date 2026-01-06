# 🚀 Como Rodar o Projeto DockQueue

## 📋 Pré-requisitos

- **.NET SDK 8.0** (ou superior)
- **PostgreSQL** (banco de dados)
- **Docker** (opcional, para rodar via containers)

---

## ⚙️ Configuração

### ❌ Precisa de .env?

**NÃO!** Este projeto usa `appsettings.json` ao invés de arquivos `.env`.

### 📝 Configurações Necessárias

1. **Backend** (`DockQueue.API/appsettings.json`):
   - Configure a `ConnectionStrings:DefaultConnection` com seus dados do PostgreSQL
   - Ajuste as configurações de JWT se necessário

2. **Frontend** (`DockQueue.Client/appsettings.json`):
   - Configure `ApiSettings:BaseUrl` para apontar para a URL da API

---

## 🏃 Como Executar

### Opção 1: Executar Diretamente (Desenvolvimento)

#### 1. Inicie o PostgreSQL

**Opção A: Usando Docker (Recomendado - Mais Fácil)**

O projeto já inclui um `docker-compose.yml` configurado. Execute:

```bash
docker-compose up -d
```

Isso iniciará o PostgreSQL na porta **15432** (conforme configurado no `appsettings.json`).

**Opção B: PostgreSQL Local**

Se você tem PostgreSQL instalado localmente, edite `DockQueue.API/appsettings.json` e ajuste a connection string:

```json
"ConnectionStrings": {
  "DefaultConnection": "Host=localhost;Port=5432;Database=DockQueueDb;Username=postgres;Password=sua_senha"
}
```

⚠️ **Nota**: A connection string padrão está configurada para `127.0.0.1:15432` (porta do Docker). Se usar PostgreSQL local, altere para `localhost:5432`.

#### 2. Instale a ferramenta dotnet-ef (se ainda não tiver)

```bash
dotnet tool install --global dotnet-ef --version 8.0.0
```

#### 3. Execute as Migrations

```bash
cd DockQueue.API
dotnet ef database update
```

#### 4. Execute o Backend (API)

```bash
cd DockQueue.API
dotnet run
```

A API estará disponível em:
- **HTTPS**: https://localhost:5001
- **HTTP**: http://localhost:5000
- **Swagger**: https://localhost:5001/swagger

#### 5. Execute o Frontend (Blazor)

Em outro terminal:

```bash
cd DockQueue.Client
dotnet run
```

O frontend estará disponível em: `https://localhost:5002` (ou porta configurada)

---

### Opção 2: Executar via Docker (Recomendado)

⚠️ **Importante**: Execute os comandos Docker a partir da **raiz do projeto**.

#### Usando Docker Compose (Mais Fácil)

O projeto inclui um `docker-compose.yml` que configura tudo automaticamente:

```bash
# Inicia PostgreSQL e API juntos
docker-compose up -d

# Ver logs
docker-compose logs -f api

# Parar tudo
docker-compose down
```

**Acesse:**
- **API**: http://localhost:8080
- **Swagger**: http://localhost:8080/swagger
- **PostgreSQL**: localhost:15432

#### Build Manual (Alternativa)

Se preferir construir manualmente:

```bash
# Backend
docker build -f Dockerfile.backend -t dockqueue-api .
docker run -p 8080:8080 --network dockqueue-main_dockqueue-network -e ConnectionStrings__DefaultConnection="Host=postgres;Port=5432;Database=DockQueueDb;Username=postgres;Password=password" dockqueue-api

# Frontend
docker build -f Dockerfile.frontend -t dockqueue-client .
docker run -p 8082:8082 dockqueue-client
```

**Nota**: Se você estiver dentro de um subdiretório, use `cd ..` para voltar à raiz antes de executar os comandos Docker.

---

## 🛣️ Onde Ficam as Rotas?

As rotas da API estão nos **Controllers** localizados em:

```
DockQueue.API/Controllers/
```

### Controllers Disponíveis:

- **LoginController** → `/api/Login`
- **BoxController** → `/api/Box`
- **QueueController** → `/api/Queue`
- **UsersControllers** → `/api/Users`
- **StatusesController** → `/api/Statuses`
- **SettingsController** → `/api/Settings`
- **RefreshController** → `/api/Refresh`
- **OperatorPermissionsController** → `/api/OperatorPermissions`

### Padrão de Rotas

As rotas seguem o padrão: `/api/[NomeDoController]`

Exemplo:
- `LoginController` → `/api/Login`
- `BoxController` → `/api/Box`

### Documentação das Rotas

Quando a API estiver rodando, acesse o **Swagger** para ver todas as rotas:
- **URL**: https://localhost:5001/swagger

---

## 🔧 Configurações Importantes

### JWT (Autenticação)

Configurado em `DockQueue.API/appsettings.json`:

```json
"Jwt": {
  "Key": "sua_chave_secreta",
  "Issuer": "DockQueueAPI",
  "Audience": "DockQueueAPIUsers",
  "AccessTokenMinutes": 30,
  "RefreshTokenDays": 7
}
```

### CORS

Configurado no `Program.cs` do backend. Por padrão permite qualquer origem em desenvolvimento.

---

## 📦 Estrutura do Projeto

```
dockQueue-main/
├── DockQueue.API/          # Backend (API REST)
│   └── Controllers/         # 🛣️ ROTAS AQUI!
├── DockQueue.Client/        # Frontend (Blazor Server)
├── DockQueue.Application/    # Lógica de negócio
├── DockQueue.Domain/        # Entidades e domínio
├── DockQueue.Infra.Data/    # Repositórios e EF Core
└── DockQueue.Infra.Ioc/     # Injeção de dependência
```

---

## 🐛 Troubleshooting

### Erro de Conexão com Banco

**Erro**: `Failed to connect to 127.0.0.1:15432` ou `No connection could be made`

**Soluções**:

1. **Se estiver usando Docker**:
   ```bash
   # Verifique se o container está rodando
   docker ps
   
   # Se não estiver, inicie o PostgreSQL
   docker-compose up -d
   
   # Verifique os logs
   docker-compose logs postgres
   ```

2. **Se estiver usando PostgreSQL local**:
   - Verifique se o serviço PostgreSQL está rodando
   - Confirme que está na porta 5432 (não 15432)
   - Atualize a connection string em `appsettings.json` para usar `localhost:5432`

3. **Verifique a connection string**:
   - Confirme usuário, senha e nome do banco
   - Teste a conexão manualmente com `psql` ou uma ferramenta como pgAdmin

4. **Execute as migrations novamente**:
   ```bash
   cd DockQueue.API
   dotnet ef database update
   ```

### Erro em Migrations

**Erro**: `column "RefreshTokenExpiryTime" does not exist` ou similar

**Solução**: 
- Se encontrar erros de colunas que não existem, recrie o banco do zero:
  ```bash
  docker-compose down -v  # Remove volumes (dados do banco)
  docker-compose up -d    # Recria o banco
  cd DockQueue.API
  dotnet ef database update
  ```

### Erro de CORS

- Verifique a configuração de CORS no `Program.cs`
- Confirme que a URL do frontend está nas origens permitidas

### Porta já em uso

- Altere as portas em `launchSettings.json` ou `appsettings.json`

---

## 📚 Comandos Úteis

```bash
# Restaurar dependências
dotnet restore

# Build do projeto
dotnet build

# Executar testes (se houver)
dotnet test

# Ver migrations pendentes
dotnet ef migrations list

# Criar nova migration
dotnet ef migrations add NomeDaMigration

# Aplicar migrations
dotnet ef database update
```
