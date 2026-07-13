# Deploy Produção Offgrid — Servidor Próprio com Cloudflare Tunnel

Deploy em servidor do cliente (Linux/Windows com Docker) sem IP fixo e sem portas abertas na internet. O acesso externo é feito via Cloudflare Tunnel — um agente (`cloudflared`) que mantém uma conexão de saída com o Cloudflare, que fornece HTTPS automático.

---

## Arquitetura

```
Internet
  └── Cloudflare (HTTPS automático, certificado gerenciado)
        └── Cloudflare Tunnel (conexão de saída — sem porta aberta)
              └── Servidor do cliente (Linux/Windows com Docker)
                    ├── erp_web       (Nginx: serve React + proxy /api → backend)
                    ├── erp_backend   (Spring Boot JAR — porta 8080 interna)
                    ├── erp_postgres  (PostgreSQL 16 — porta 5432 interna)
                    └── erp_cloudflared (agente do tunnel — conexão de saída)
                    
Rede local (LAN):
  └── http://<IP-do-servidor>:80  →  erp_web (acesso direto sem Cloudflare)
```

**Por que Cloudflare Tunnel:**
- O servidor pode estar atrás de NAT/firewall sem IP fixo (ex: link de fibra residencial)
- Nenhuma porta precisa ser aberta no roteador
- HTTPS automático — sem configurar certificado Let's Encrypt manualmente
- Acesso LAN simultâneo pela porta 80 local
- Gratuito no plano Zero Trust Free (até 50 usuários)

---

## docker-compose.prod.yml

```yaml
services:

  postgres:
    image: postgres:16
    container_name: erp_postgres
    environment:
      POSTGRES_DB: erp_locacao
      POSTGRES_USER: ${DATABASE_USERNAME}
      POSTGRES_PASSWORD: ${DATABASE_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DATABASE_USERNAME} -d erp_locacao"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - erp_net

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: erp_backend
    environment:
      DATABASE_URL: jdbc:postgresql://postgres:5432/erp_locacao?sslmode=disable
      DATABASE_USERNAME: ${DATABASE_USERNAME}
      DATABASE_PASSWORD: ${DATABASE_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      APP_CORS_ALLOWED_ORIGINS: ${APP_CORS_ALLOWED_ORIGINS}
      APP_COOKIE_SECURE: "true"
      SPRING_PROFILES_ACTIVE: prod
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - erp_net

  web:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        VITE_API_URL: ""   # vazio = URLs relativas; nginx faz proxy /api → backend
    container_name: erp_web
    ports:
      - "80:80"   # acesso direto na rede local (LAN); remover se quiser apenas Cloudflare
    depends_on:
      - backend
    restart: unless-stopped
    networks:
      - erp_net

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: erp_cloudflared
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${CLOUDFLARE_TUNNEL_TOKEN}
    depends_on:
      - web
    restart: unless-stopped
    networks:
      - erp_net

networks:
  erp_net:
    driver: bridge

volumes:
  postgres_data:
```

**Notas:**
- `DATABASE_URL` usa `postgres:5432` (hostname do container na rede interna) com `sslmode=disable` — dentro da rede Docker o SSL não é necessário
- `APP_COOKIE_SECURE: "true"` — porque o acesso via Cloudflare é sempre HTTPS
- `VITE_API_URL: ""` — vazio força URLs relativas no frontend; o nginx redireciona `/api/` para `http://backend:8080`
- A porta 80 exposta no `web` permite acesso LAN sem Cloudflare

---

## .env.prod.example

```bash
# Banco de dados
DATABASE_USERNAME=erp_db
DATABASE_PASSWORD=<senha-forte-aqui>

# JWT — gere com: openssl rand -base64 48
JWT_SECRET=<minimo-32-chars>

# CORS — URL pública do sistema (via Cloudflare Tunnel ou IP local)
APP_CORS_ALLOWED_ORIGINS=https://erp.suaempresa.com.br

# Cloudflare Tunnel — token gerado no dashboard (https://one.dash.cloudflare.com)
CLOUDFLARE_TUNNEL_TOKEN=<token-do-tunnel>
```

---

## Passo a passo — setup inicial em servidor novo

### Pré-requisitos

- Docker Engine + Docker Compose v2 instalados
- Git instalado
- Domínio registrado no Cloudflare (ex: `suaempresa.com.br`)
- Conta no [Cloudflare Zero Trust](https://one.dash.cloudflare.com)

### 1. Configurar Cloudflare Tunnel

1. Acesse [one.dash.cloudflare.com](https://one.dash.cloudflare.com) → **Networks → Tunnels → Create a tunnel**
2. Escolha **Cloudflared** como tipo
3. Dê um nome (ex: `erp-producao`)
4. Copie o **token** gerado — você usará no `.env.prod`
5. Em **Public Hostnames**, configure:
   - **Subdomain:** `erp` (ou o nome desejado)
   - **Domain:** seu domínio no Cloudflare
   - **Service:** `http://web:80`
6. Salve

O resultado: `https://erp.suaempresa.com.br` apontará para o servidor.

### 2. Clonar o repositório

```bash
git clone https://github.com/<usuario>/erp-locacao.git
cd erp-locacao
```

### 3. Configurar variáveis de ambiente

```bash
cp .env.prod.example .env.prod
nano .env.prod   # ou notepad no Windows
```

Preencha todos os valores — especialmente `CLOUDFLARE_TUNNEL_TOKEN` e `JWT_SECRET`.

### 4. Build e subida inicial

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```

A primeira execução:
- Constrói as imagens (5-10 minutos)
- Inicia o PostgreSQL
- O Spring Boot roda Flyway (migrations + seeds)
- O cloudflared estabelece o tunnel com a Cloudflare

Acompanhar logs:
```bash
docker logs -f erp_backend
```

Aguardar: `Started ErpLocacaoApplication in X seconds`

### 5. Primeiro acesso

Acesse `https://erp.suaempresa.com.br` (ou `http://<IP-do-servidor>` na LAN).

**Trocar as senhas padrão imediatamente:**

| Usuário | Senha padrão |
|---|---|
| `admin` | `Admin@123` |
| `operador` | `Admin@123` |
| `financeiro` | `Admin@123` |

Acesse `/usuarios → Redefinir Senha` para cada usuário.

---

## Atualização do sistema

```bash
cd erp-locacao
git pull
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```

O Flyway aplica automaticamente novas migrations. Downtime de ~30s durante o rebuild do backend.

---

## Comandos úteis

```bash
# Status dos containers
docker compose -f docker-compose.prod.yml ps

# Logs em tempo real
docker logs -f erp_backend
docker logs -f erp_cloudflared
docker logs -f erp_postgres

# Parar tudo (mantém volumes)
docker compose -f docker-compose.prod.yml down

# Parar e apagar banco (CUIDADO — irreversível)
docker compose -f docker-compose.prod.yml down -v

# Reiniciar apenas o backend (após mudança de .env.prod)
docker compose -f docker-compose.prod.yml restart backend

# Executar comando no postgres
docker exec -it erp_postgres psql -U erp_db erp_locacao
```

---

## Backup e restore do banco

```bash
# Gerar dump
docker exec erp_postgres pg_dump -U erp_db erp_locacao > backup_$(date +%Y%m%d_%H%M).sql

# Restaurar dump
docker exec -i erp_postgres psql -U erp_db erp_locacao < backup_20260101_1200.sql
```

Automatize via cron no servidor:
```bash
# Backup diário às 3h (crontab -e)
0 3 * * * docker exec erp_postgres pg_dump -U erp_db erp_locacao > /backups/erp_$(date +\%Y\%m\%d).sql
```

---

## Cenário sem Cloudflare Tunnel (apenas LAN)

Se o cliente não precisar de acesso externo, basta não configurar o tunnel (deixar `CLOUDFLARE_TUNNEL_TOKEN` vazio ou remover o serviço `cloudflared` do compose).

O sistema fica disponível apenas em `http://<IP-do-servidor>` na rede local.

Para remover o cloudflared, edite `docker-compose.prod.yml` e delete o serviço `cloudflared` e a dependência `depends_on: - web` do compose.

---

## Comparativo de cenários

| Aspecto | Offgrid | Cloud (Render/Vercel) |
|---|---|---|
| Banco | PostgreSQL container local | Neon (serverless) |
| Backend | JAR em container | Render (container) |
| Frontend | Nginx container | Vercel (CDN) |
| Acesso externo | Cloudflare Tunnel (opcional) | HTTPS nativo |
| SameSite cookie | `None` (APP_COOKIE_SECURE=true) | `None` (APP_COOKIE_SECURE=true) |
| Proxy /api | nginx → backend:8080 | Frontend chama Render diretamente |
| VITE_API_URL | `""` (relativo, nginx faz proxy) | URL completa do Render |
| Custo infra | Servidor do cliente (hardware existente) | Free tier (Neon + Render + Vercel) |

---

## Arquivos a criar

- `docker-compose.prod.yml` (raiz do projeto)
- `.env.prod.example` (raiz do projeto)
- `DEPLOY.md` (raiz do projeto — guia de deploy para o operador)
- `backend/Dockerfile` (build multi-stage Maven → JRE Alpine)
- `frontend/Dockerfile` (build multi-stage Node → Nginx Alpine)
- `frontend/nginx.conf` (SPA + proxy /api → backend)
