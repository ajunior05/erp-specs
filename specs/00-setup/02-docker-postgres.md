# Setup 02 — Docker + PostgreSQL

Configura o banco de dados PostgreSQL via Docker Compose para desenvolvimento local. O backend
usa Flyway para criar e popular o banco automaticamente na primeira inicialização.

---

## docker-compose.yml completo

```yaml
version: '3.8'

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
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U erp_db -d erp_locacao"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

**Detalhes:**
- Imagem: `postgres:16` (LTS).
- Container name: `erp_postgres` (fixo para facilitar conexão por nome).
- Banco: `erp_locacao`, usuário: `erp_db`, senha: `erp_pass`.
- Port: `5432:5432` (host:container).
- Volume nomeado `postgres_data` para persistência entre restarts.
- Healthcheck com `pg_isready` para saber quando o banco está pronto.

---

## Variáveis de ambiente necessárias

| Variável | Valor dev | Descrição |
|---|---|---|
| `DATABASE_URL` | `jdbc:postgresql://localhost:5432/erp_locacao?gssEncMode=disable&sslmode=disable` | URL de conexão JDBC |
| `DATABASE_USERNAME` | `erp_db` | Usuário do banco |
| `DATABASE_PASSWORD` | `erp_pass` | Senha do banco |
| `JWT_SECRET` | Qualquer string >= 32 chars | Segredo para assinar JWT |
| `APP_CORS_ALLOWED_ORIGINS` | `http://localhost:5173` | Origins permitidos pelo CORS |
| `APP_COOKIE_SECURE` | `false` | Cookies seguros (false em HTTP local) |
| `PORT` | `8080` | Porta do backend |
| `VITE_API_URL` | `http://localhost:8080` | URL do backend para o frontend |

---

## Padrão de .env local

Criar na raiz do projeto (nunca comitar):

```dotenv
# ─── Banco de dados ─────────────────────────────────────────────
DATABASE_URL=jdbc:postgresql://localhost:5432/erp_locacao?gssEncMode=disable&sslmode=disable
DATABASE_USERNAME=erp_db
DATABASE_PASSWORD=erp_pass

# ─── JWT ────────────────────────────────────────────────────────
# Mínimo 32 caracteres. Trocar OBRIGATORIAMENTE em produção.
JWT_SECRET=dev-secret-troque-em-producao-minimo-32-chars

# ─── Backend ────────────────────────────────────────────────────
APP_CORS_ALLOWED_ORIGINS=http://localhost:5173
APP_COOKIE_SECURE=false
PORT=8080
SPRING_PROFILES_ACTIVE=dev

# ─── Frontend ───────────────────────────────────────────────────
VITE_API_URL=http://localhost:8080
```

---

## Comandos para gerenciar o banco

```bash
# Subir o banco (em background)
docker compose up -d postgres

# Verificar status
docker compose ps

# Ver logs do postgres
docker compose logs postgres

# Parar (sem destruir dados)
docker compose stop postgres

# Parar e remover container (dados persistem no volume)
docker compose down

# Parar e DESTRUIR dados (⚠ apaga o banco)
docker compose down -v

# Conectar ao banco via psql
docker exec -it erp_postgres psql -U erp_db -d erp_locacao

# Fazer backup do banco
docker exec erp_postgres pg_dump -U erp_db erp_locacao > backup.sql

# Restaurar backup
docker exec -i erp_postgres psql -U erp_db erp_locacao < backup.sql
```

---

## Como o Flyway funciona

O Spring Boot com Flyway roda as migrations automaticamente na startup do backend.

### Localização das migrations por profile

| Profile | `spring.flyway.locations` |
|---|---|
| `default` (prod/hml sem dev) | `classpath:db/migration,classpath:db/seed/common` |
| `dev` | `classpath:db/migration,classpath:db/seed/common,classpath:db/seed/dev` |
| `hml` | `classpath:db/migration,classpath:db/seed/common,classpath:db/seed/hml` |

### application.yml (base)

```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration,classpath:db/seed/common
```

### application-dev.yml

```yaml
spring:
  flyway:
    locations: classpath:db/migration,classpath:db/seed/common,classpath:db/seed/dev
```

### Convenção de numeração de migrations

| Range | Uso |
|---|---|
| V1–V49 | Migrations de schema (tabelas, índices, alterações) |
| V50–V59 | Seeds comuns (admin, permissões, config empresa) |
| V100+ | Seeds específicos por profile (dev ou hml) |

### Seed do usuário admin inicial

```sql
-- V50__seed_admin_usuario.sql
-- Senha padrão: Admin@123 (bcrypt cost 10)
-- Trocar via tela de Usuários antes de qualquer uso em produção
INSERT INTO usuario (username, password_hash, ativo)
VALUES ('admin', '$2b$10$Gs3JGqIpK2b3p.w5FQ0HuuV2io74zWPOOz4YjJqpA2LG2IxA.h9Wi', true);

INSERT INTO usuario_roles (usuario_id, role)
SELECT id, 'ADMIN' FROM usuario WHERE username = 'admin';
```

---

## Sequência de inicialização

1. `docker compose up -d postgres` — sobe o banco
2. Aguardar healthcheck ficar `healthy` (`docker compose ps`)
3. Definir variáveis de ambiente (arquivo `.env` ou export)
4. Ativar profile: `export SPRING_PROFILES_ACTIVE=dev`
5. Iniciar backend: `cd backend && ./mvnw spring-boot:run`
6. Flyway executa as migrations automaticamente
7. Iniciar frontend: `cd frontend && npm run dev`
8. Acessar: `http://localhost:5173`
9. Login: `admin` / `Admin@123`

---

## Arquivos a criar

```
docker-compose.yml
.env                    (não comitar — adicionar ao .gitignore)
.env.example            (versão sem valores reais, comitar)
```
