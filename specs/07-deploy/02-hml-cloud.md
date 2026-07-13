# Deploy HML/Cloud — Render + Vercel + Neon

Configuração do ambiente de homologação (HML) e produção cloud. O frontend fica no Vercel, o backend no Render e o banco no Neon (PostgreSQL serverless). Três origens diferentes — exige `SameSite=None; Secure` nos cookies de autenticação.

---

## Por que SameSite=None em produção (cross-origin)

O ERP usa autenticação via cookies HttpOnly. Em desenvolvimento, frontend e backend estão na mesma origin (`localhost`), então `SameSite=Lax` funciona.

Em produção cloud:
- **Frontend:** `https://erp-xxx.vercel.app` (domínio Vercel)
- **Backend:** `https://erp-backend.onrender.com` (domínio Render)

São **origens diferentes** (cross-site). Cookies com `SameSite=Lax` (ou `Strict`) **não são enviados** em requisições cross-site — o usuário sempre aparece como não autenticado.

A solução: `SameSite=None; Secure` permite que o browser envie o cookie em requisições cross-origin, mas **exige HTTPS** (flag Secure). Por isso `APP_COOKIE_SECURE=true` é obrigatório em produção cloud.

No backend (AuthController):
```java
ResponseCookie cookie = ResponseCookie.from(name, value)
    .httpOnly(true)
    .secure(cookieSecure)          // true em prod
    .path("/")
    .maxAge(maxAgeSeconds)
    .sameSite(cookieSecure ? "None" : "Lax")  // None em prod, Lax em dev
    .build();
```

---

## Arquitetura cloud

```
Browser
  ├── GET /  →  Vercel (React SPA)
  └── /api/v1/*  →  Render (Spring Boot)
                       └── Neon (PostgreSQL serverless)
```

O frontend no Vercel chama o backend no Render diretamente — **não há proxy nginx** no ambiente cloud (ao contrário do offgrid onde o nginx faz proxy).

---

## Passo a passo: Neon → Render → Vercel

### 1. Criar banco no Neon

1. Acesse [neon.tech](https://neon.tech) e crie uma conta gratuita
2. Crie um projeto (ex: `erp-locacao`)
3. Anote a **Connection String** no formato:
   ```
   postgresql://usuario:senha@ep-xxx.us-east-2.aws.neon.tech/erp_locacao?sslmode=require
   ```
4. A connection string do Neon usa `sslmode=require` — o Flyway vai rodar automaticamente no primeiro deploy

### 2. Deploy backend no Render

1. Acesse [render.com](https://render.com) → **New → Web Service**
2. Conecte o repositório GitHub
3. Configure:
   - **Root Directory:** `backend`
   - **Runtime:** Docker (usa o `backend/Dockerfile`)
   - **Plan:** Free (ou Starter para não dormir)

4. Adicione as variáveis de ambiente:

| Variável | Valor |
|---|---|
| `DATABASE_URL` | Connection string do Neon (formato JDBC: `jdbc:postgresql://ep-xxx.aws.neon.tech/erp_locacao?sslmode=require`) |
| `DATABASE_USERNAME` | Usuário do Neon |
| `DATABASE_PASSWORD` | Senha do Neon |
| `JWT_SECRET` | String aleatória ≥ 32 chars (`openssl rand -base64 48`) |
| `APP_CORS_ALLOWED_ORIGINS` | URL do Vercel (preencher depois do step 3) |
| `APP_COOKIE_SECURE` | `true` |
| `SPRING_PROFILES_ACTIVE` | `prod` |

5. **Deploy** — aguardar `Started ErpLocacaoApplication` nos logs

**Nota sobre Neon e JDBC:** A connection string do Neon é formato PostgreSQL nativo. Para o Spring, converter para JDBC:
```
jdbc:postgresql://ep-xxx.us-east-2.aws.neon.tech/erp_locacao?sslmode=require
```

### 3. Deploy frontend no Vercel

1. Acesse [vercel.com](https://vercel.com) → **Add New → Project**
2. Importe o repositório
3. Configure:
   - **Root Directory:** `frontend`
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`

4. Adicione variável de ambiente:
   - `VITE_API_URL` = URL do backend no Render (ex: `https://erp-backend.onrender.com`)

5. **Deploy**

6. Copie a URL gerada pelo Vercel (ex: `https://erp-xxx.vercel.app`)

### 4. Atualizar CORS no Render

Volte ao Render e atualize a variável:
```
APP_CORS_ALLOWED_ORIGINS=https://erp-xxx.vercel.app
```

Render faz redeploy automático. Aguardar reinicialização.

---

## backend/Dockerfile

```dockerfile
FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -q
COPY src ./src
RUN mvn package -DskipTests -q

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-Xmx400m", "-Xms128m", "-jar", "app.jar"]
```

**Duas stages:**
1. `build`: Maven compila e gera o JAR (imagem maior, descartada)
2. Runtime: JRE Alpine mínimo, 400 MB heap max (adequado para Render Free/Starter)

---

## frontend/Dockerfile

```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_API_URL=""
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

**Nota:** `VITE_API_URL` é um build arg — precisa ser passado no `docker build` para o frontend saber onde está o backend. No ambiente cloud (Vercel), a variável é configurada diretamente no painel do Vercel e injetada em build time. **Este Dockerfile é usado apenas no deploy offgrid** — no Vercel o build é feito pela plataforma.

---

## frontend/nginx.conf

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/javascript;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

**Importante:** Este `nginx.conf` é para o ambiente **offgrid** (docker-compose.prod). No offgrid, o nginx faz proxy de `/api/` para o backend na rede interna Docker (`http://backend:8080`).

No ambiente **cloud** (Vercel), o nginx não é usado — o Vercel serve apenas os arquivos estáticos e o frontend chama o backend diretamente via `VITE_API_URL`.

---

## frontend/vercel.json

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

Necessário para que rotas do React Router (ex: `/locacoes`, `/equipamentos`) funcionem com refresh direto no browser — o Vercel serve sempre o `index.html` e o React Router resolve a rota client-side.

---

## Configuração do `api.ts` no frontend

```typescript
// src/services/api.ts
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL ?? '',
  withCredentials: true,  // envia cookies HttpOnly em requisições cross-origin
});

export default api;
```

`withCredentials: true` é obrigatório para que o browser envie cookies `SameSite=None` em requisições para o domínio do Render. Sem isso, o usuário nunca estaria autenticado no ambiente cloud.

---

## Variáveis de ambiente — resumo cloud

### Render (backend)

| Variável | Valor |
|---|---|
| `DATABASE_URL` | `jdbc:postgresql://<host-neon>/erp_locacao?sslmode=require` |
| `DATABASE_USERNAME` | usuário Neon |
| `DATABASE_PASSWORD` | senha Neon |
| `JWT_SECRET` | secret ≥ 32 chars |
| `APP_CORS_ALLOWED_ORIGINS` | URL do Vercel |
| `APP_COOKIE_SECURE` | `true` |
| `SPRING_PROFILES_ACTIVE` | `prod` |

### Vercel (frontend)

| Variável | Valor |
|---|---|
| `VITE_API_URL` | URL do Render (ex: `https://erp-backend.onrender.com`) |

---

## Arquivos a criar

- `backend/Dockerfile`
- `frontend/Dockerfile`
- `frontend/nginx.conf`
- `frontend/vercel.json`
- `frontend/src/services/api.ts`
