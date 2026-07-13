# Deploy Local — Desenvolvimento e Debug

Guia para subir o stack completo em ambiente local (WSL2 / Linux). Inclui scripts de start/stop, configuração de variáveis de ambiente e setup de debug full-stack no VS Code.

---

## AVISO CRITICO: Nunca use `source .env` no WSL2

`source .env` não funciona corretamente no WSL2 para passar variáveis para subprocessos Java — as variáveis são exportadas para o shell atual mas frequentemente não chegam ao processo `mvnw spring-boot:run`. A abordagem correta é passar todas as variáveis **inline** antes do comando:

```bash
# CORRETO — vars inline antes do mvnw
JWT_SECRET="..." SPRING_DATASOURCE_URL="..." ./mvnw spring-boot:run

# ERRADO — vars podem não chegar ao processo filho no WSL2
source .env
./mvnw spring-boot:run
```

---

## start.sh

```bash
#!/bin/bash
cd ~/erp-locacao

echo "Subindo PostgreSQL..."
docker compose up -d postgres

echo "Aguardando PostgreSQL ficar saudável..."
until docker exec erp_postgres pg_isready -U erp_db -d erp_locacao -q; do
  sleep 2
done
echo "PostgreSQL pronto."

echo "Iniciando backend em modo DEBUG (porta 5005)..."
cd ~/erp-locacao/backend
JWT_SECRET="<seu-jwt-secret-aqui>" \
SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/erp_locacao?gssEncMode=disable&sslmode=disable" \
SPRING_DATASOURCE_USERNAME="erp_db" \
SPRING_DATASOURCE_PASSWORD="erp_pass" \
APP_CORS_ALLOWED_ORIGINS="http://localhost:5173" \
APP_COOKIE_SECURE="false" \
SPRING_PROFILES_ACTIVE="dev" \
./mvnw spring-boot:run \
  -Dspring-boot.run.jvmArguments="-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005" &

echo "Iniciando frontend..."
cd ~/erp-locacao/frontend
npm run dev &

echo ""
echo "Sistema rodando!"
echo "  Backend:  http://localhost:8080"
echo "  Frontend: http://localhost:5173"
echo "  Swagger:  http://localhost:8080/swagger-ui/index.html"
echo "  Debug:    porta 5005 (F5 no VS Code)"
echo ""
echo "No VS Code pressione F5 e selecione 'Debug Backend (attach)'"
wait
```

**Permissão de execução:**
```bash
chmod +x ~/erp-locacao/start.sh
```

---

## stop.sh

```bash
#!/bin/bash
cd ~/erp-locacao

echo "Parando backend (Spring Boot)..."
pkill -f "spring-boot:run" 2>/dev/null && echo "  Backend parado." || echo "  Backend não estava rodando."

echo "Parando frontend (Vite)..."
pkill -f "vite" 2>/dev/null && echo "  Frontend parado." || echo "  Frontend não estava rodando."

echo "Parando PostgreSQL..."
docker compose stop postgres && echo "  PostgreSQL parado." || echo "  PostgreSQL não estava rodando."

echo ""
echo "Tudo parado."
```

---

## docker-compose.yml (desenvolvimento)

```yaml
services:
  postgres:
    image: postgres:16
    container_name: erp_postgres
    environment:
      POSTGRES_DB: erp_locacao
      POSTGRES_USER: erp_db
      POSTGRES_PASSWORD: erp_pass
    ports:
      - "5432:5432"
    volumes:
      - postgres_dev_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U erp_db -d erp_locacao"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  postgres_dev_data:
```

---

## Subida manual passo a passo

### 1. PostgreSQL

```bash
cd ~/erp-locacao
docker compose up -d postgres

# Aguardar o healthcheck ficar healthy
docker ps   # Status deve ser "healthy"

# Verificar conexão
docker exec erp_postgres pg_isready -U erp_db -d erp_locacao
```

### 2. Backend (Spring Boot + Flyway)

```bash
cd ~/erp-locacao/backend

# IMPORTANTE: passar todas as vars inline — NÃO usar source .env no WSL2
JWT_SECRET="<minimo-32-chars-aleatorio>" \
SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/erp_locacao?gssEncMode=disable&sslmode=disable" \
SPRING_DATASOURCE_USERNAME="erp_db" \
SPRING_DATASOURCE_PASSWORD="erp_pass" \
APP_CORS_ALLOWED_ORIGINS="http://localhost:5173" \
APP_COOKIE_SECURE="false" \
SPRING_PROFILES_ACTIVE="dev" \
./mvnw spring-boot:run
```

O Flyway roda automaticamente na inicialização. Aguardar a linha:
```
Started ErpLocacaoApplication in X.XXX seconds
```

### 3. Frontend (Vite)

```bash
cd ~/erp-locacao/frontend
npm install   # apenas na primeira vez
npm run dev
```

Acesse: http://localhost:5173

---

## Variáveis de ambiente necessárias

| Variável | Descrição | Exemplo dev |
|---|---|---|
| `JWT_SECRET` | Secret HMAC-SHA256 para tokens JWT. Mínimo 32 chars. | Gere com `openssl rand -base64 48` |
| `SPRING_DATASOURCE_URL` | JDBC URL do PostgreSQL | `jdbc:postgresql://localhost:5432/erp_locacao?gssEncMode=disable&sslmode=disable` |
| `SPRING_DATASOURCE_USERNAME` | Usuário do banco | `erp_db` |
| `SPRING_DATASOURCE_PASSWORD` | Senha do banco | `erp_pass` |
| `APP_CORS_ALLOWED_ORIGINS` | Origins permitidas para CORS | `http://localhost:5173` |
| `APP_COOKIE_SECURE` | Flag Secure nos cookies. `false` em dev (HTTP) | `false` |
| `SPRING_PROFILES_ACTIVE` | Perfil Spring ativo | `dev` |

**Nota sobre `gssEncMode=disable&sslmode=disable`:** Necessário no WSL2 para evitar erros de negociação GSSAPI/SSL com o PostgreSQL local em container.

### backend/.env.example

```bash
# Copie este arquivo para .env e preencha os valores antes de iniciar a aplicação.
# NUNCA faça commit do arquivo .env com valores reais.

# Secret HMAC-SHA256 para assinar os tokens JWT.
# OBRIGATÓRIO — mínimo 32 caracteres. Gere com: openssl rand -base64 48
JWT_SECRET=substitua-por-um-secret-forte-minimo-32-caracteres

# Conexão com o banco de dados PostgreSQL
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/erp_locacao
SPRING_DATASOURCE_USERNAME=seu_usuario
SPRING_DATASOURCE_PASSWORD=sua_senha

# Origins permitidas para CORS (separadas por vírgula).
# Em produção: URL real do frontend (ex: https://meu-app.vercel.app)
APP_CORS_ALLOWED_ORIGINS=http://localhost:5173

# Define o flag Secure nos cookies de autenticação.
# Em produção (HTTPS): true. Em desenvolvimento (HTTP): false
APP_COOKIE_SECURE=false
```

---

## .vscode/launch.json — Debug Full-Stack

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Debug Backend (attach)",
      "request": "attach",
      "hostName": "localhost",
      "port": 5005
    },
    {
      "type": "chrome",
      "request": "launch",
      "name": "Debug Frontend (Chrome)",
      "url": "http://localhost:5173",
      "webRoot": "${workspaceFolder}/frontend/src",
      "sourceMapPathOverrides": {
        "/@fs/*": "${workspaceFolder}/frontend/src/*"
      }
    }
  ],
  "compounds": [
    {
      "name": "Debug Full Stack",
      "configurations": ["Debug Backend (attach)", "Debug Frontend (Chrome)"],
      "stopAll": true
    }
  ]
}
```

**Extensões VS Code necessárias:**
- `vscjava.vscode-java-debug` (Debug Java)
- `ms-vscode.js-debug` (Debug Chrome — incluso no VS Code)

**Fluxo de debug:**
1. Execute `./start.sh` — o backend inicia com JDWP na porta 5005 (`suspend=n`)
2. Pressione F5 no VS Code e selecione "Debug Full Stack" (ou "Debug Backend (attach)")
3. O debugger anexa ao processo Java já em execução
4. Adicione breakpoints normalmente nos arquivos `.java`

---

## Troubleshooting comum

### Backend não inicia — "JWT_SECRET não configurado"
As variáveis não chegaram ao processo. Use a sintaxe inline:
```bash
JWT_SECRET="..." SPRING_DATASOURCE_URL="..." ./mvnw spring-boot:run
```

### Erro de CORS no browser
Verifique se `APP_CORS_ALLOWED_ORIGINS` corresponde exatamente à origem do frontend (sem barra final).

### Flyway falha — "Table already exists"
O banco tem estado anterior incompatível. Resetar:
```bash
docker compose down -v   # remove volume postgres
docker compose up -d postgres
```

### PostgreSQL não conecta — GSSAPI error no WSL2
Adicione `?gssEncMode=disable&sslmode=disable` na URL JDBC.

---

## Arquivos a criar

- `start.sh` (na raiz do projeto)
- `stop.sh` (na raiz do projeto)
- `docker-compose.yml` (na raiz do projeto — apenas postgres para dev)
- `backend/.env.example`
- `.vscode/launch.json`
