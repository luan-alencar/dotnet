# 📚 Livraria.Api — Guia de Execução (.NET 8 + EF Core + MySQL via Docker)

> Passo a passo único para **subir o banco com Docker Compose**, **configurar a conexão**, **aplicar migrations** e **testar no Swagger** em  
> **`http://localhost:5139/swagger/index.html`**

---

## 🧩 Sumário
- [Pré-requisitos](#-pré-requisitos)
- [Banco de Dados com Docker Compose](#-banco-de-dados-com-docker-compose)
- [Configuração da Connection String](#-configuração-da-connection-string)
- [Migrations (EF Core)](#-migrations-ef-core)
- [Executar a API](#-executar-a-api)
- [Testar no Swagger](#-testar-no-swagger)
- [Comandos Úteis do Docker](#-comandos-úteis-do-docker)
- [Troubleshooting](#-troubleshooting)

---

## ✅ Pré-requisitos

- **.NET SDK 8**  
  Verifique:
  ```bash
  dotnet --info
  ```
- **Docker** e **Docker Compose**
- **EF Core CLI** (se ainda não tiver):
  ```bash
  dotnet tool install --global dotnet-ef
  ```

> 💡 **Windows/PowerShell:** quando usar `docker run` em múltiplas linhas, o continuador é o *backtick* `` ` ``.  
> Aqui usaremos **Docker Compose** (recomendado) para evitar problemas de shell.

---

## 🐳 Banco de Dados com Docker Compose

Crie um arquivo **`docker-compose.yml`** na **raiz do projeto** com o conteúdo:

```yaml
services:
  mysql:
    image: mysql:8.4
    container_name: mysql8
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: senha
      MYSQL_DATABASE: livraria_db
      MYSQL_USER: appuser
      MYSQL_PASSWORD: appsenha
    command: ["--character-set-server=utf8mb4", "--collation-server=utf8mb4_unicode_ci"]
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -p$${MYSQL_ROOT_PASSWORD} --silent"]
      interval: 10s
      timeout: 5s
      retries: 10

volumes:
  mysql_data:
```

Subir o banco:
```bash
docker compose up -d
docker compose ps
docker compose logs -f mysql   # aguarde ficar healthy (CTRL+C para sair)
```

> 🔁 **Porta ocupada?** Troque `ports` para `"3307:3306"` e ajuste a connection string (Port=3307).

---

## 🔗 Configuração da Connection String

No arquivo **`appsettings.json`**, configure (ajuste a porta se trocou no compose):

```json
{
  "ConnectionStrings": {
    "MySql": "Server=localhost;Port=3306;Database=livraria_db;User Id=appuser;Password=appsenha;"
  }
}
```

O projeto deve ler essa string via:
```csharp
builder.Configuration.GetConnectionString("MySql")
```

> ✔️ Dica: mantenha **apenas um objeto raiz** no `appsettings.json`.

---

## 🗃️ Migrations (EF Core)

> Execute os comandos **na pasta do projeto** (onde está o `.csproj`).

```bash
dotnet restore
dotnet ef migrations add InitialCreate   # cria as tabelas do projeto
dotnet ef database update                # aplica no MySQL do Docker
```

> 💡 Você pode optar por aplicar migrations automaticamente no start usando `db.Database.Migrate()` no `Program.cs`.

---

## 🚀 Executar a API

```bash
dotnet run
```

O console exibirá algo como:
```
Now listening on: http://localhost:5139
```

Se HTTPS estiver configurado (dev-certs confiados), também verá:
```
Now listening on: https://localhost:7139
```

---

## 🔎 Testar no Swagger

Abra no navegador:

- **HTTP (garantido)**:  
  **`http://localhost:5139/swagger/index.html`**

- **HTTPS (se configurado)**:  
  `https://localhost:7139/swagger/index.html`

> Se o navegador forçar HTTPS e falhar, acesse explicitamente com `http://`.

---

## 🧰 Comandos Úteis do Docker

```bash
docker compose ps                # status dos serviços
docker compose logs -f mysql     # logs do MySQL
docker compose down              # parar/derrubar serviços
```

---

## 🩺 Troubleshooting

- **Erro 500: `Table ... doesn't exist`**  
  Faltou migration:
  ```bash
  dotnet ef migrations add InitialCreate
  dotnet ef database update
  ```

- **`ERR_SSL_PROTOCOL_ERROR` ao abrir o Swagger**  
  Você está em HTTP. Use `http://localhost:5139/swagger/index.html`  
  (ou configure certificados dev: `dotnet dev-certs https --clean && dotnet dev-certs https --trust` e ajuste `launchSettings.json`).

- **Porta 3306 ocupada**  
  Troque no compose para `"3307:3306"` e no `appsettings.json` use `Port=3307`.

- **Falha de conexão com o MySQL**  
  Confirme que o container está **healthy** (`docker compose ps`), e que **usuário/senha/porta** batem com o `appsettings.json`.

---

## 📌 Endereço do Swagger (referência)

- **`http://localhost:5139/swagger/index.html`**

---
# dotnet
