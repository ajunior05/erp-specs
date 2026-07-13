# Setup 01 — Estrutura do Projeto

Descreve como criar do zero a estrutura de diretórios do projeto ERP Locação, incluindo o
projeto Spring Boot (backend) e o projeto React/Vite (frontend), com os arquivos base de
configuração e `.gitignore`.

---

## Estrutura completa de diretórios

```
erp-locacao/
├── backend/
│   ├── pom.xml
│   └── src/
│       └── main/
│           ├── java/
│           │   └── br/com/erplocacao/
│           │       ├── ErpLocacaoApplication.java
│           │       ├── config/
│           │       │   ├── SecurityConfig.java
│           │       │   ├── SwaggerConfig.java
│           │       │   └── StartupSecurityCheck.java
│           │       ├── controller/
│           │       ├── domain/
│           │       │   ├── entity/
│           │       │   │   └── BaseEntity.java
│           │       │   ├── enums/
│           │       │   │   └── Role.java
│           │       │   └── repository/
│           │       ├── dto/
│           │       │   ├── request/
│           │       │   └── response/
│           │       ├── exception/
│           │       │   ├── BusinessException.java
│           │       │   ├── ResourceNotFoundException.java
│           │       │   └── GlobalExceptionHandler.java
│           │       ├── security/
│           │       │   ├── JwtAuthFilter.java
│           │       │   ├── JwtService.java
│           │       │   ├── LoginRateLimiterFilter.java
│           │       │   ├── PermissaoModuloFilter.java
│           │       │   └── UserDetailsServiceImpl.java
│           │       └── service/
│           └── resources/
│               ├── application.yml
│               ├── application-dev.yml
│               ├── application-hml.yml
│               └── db/
│                   ├── migration/
│                   │   └── V1__create_cargo.sql
│                   └── seed/
│                       ├── common/
│                       │   ├── V50__seed_admin_usuario.sql
│                       │   ├── V51__seed_permissoes.sql
│                       │   └── V52__seed_configuracao_empresa.sql
│                       ├── dev/
│                       │   └── V100__seed_cargos.sql
│                       └── hml/
│                           └── V100__seed_cargos.sql
└── frontend/
    ├── package.json
    ├── vite.config.ts
    ├── tsconfig.json
    ├── tsconfig.app.json
    ├── tsconfig.node.json
    ├── tailwind.config.js
    ├── postcss.config.js
    ├── index.html
    └── src/
        ├── main.tsx
        ├── App.tsx
        ├── index.css
        ├── vite-env.d.ts
        ├── components/
        │   ├── layout/
        │   │   ├── Layout.tsx
        │   │   ├── Sidebar.tsx
        │   │   └── AlterarSenhaModal.tsx
        │   └── ui/
        │       ├── Modal.tsx
        │       └── FormField.tsx
        ├── contexts/
        │   └── AuthContext.tsx
        ├── pages/
        │   ├── Login.tsx
        │   ├── dashboard/DashboardPage.tsx
        │   ├── cargos/CargosPage.tsx
        │   ├── funcionarios/FuncionariosPage.tsx
        │   ├── equipamentos/EquipamentosPage.tsx
        │   ├── obras/ObrasPage.tsx
        │   ├── locacoes/LocacoesPage.tsx
        │   ├── operacional/OperacionalPage.tsx
        │   ├── ponto/PontoPage.tsx
        │   ├── medicao/MedicaoPage.tsx
        │   ├── fretes/FretesPage.tsx
        │   ├── estoque/EstoquePage.tsx
        │   ├── financeiro/FinanceiroPage.tsx
        │   ├── relatorios/RelatoriosPage.tsx
        │   ├── manutencao/ManutencaoPage.tsx
        │   ├── usuarios/UsuariosPage.tsx
        │   ├── permissoes/PermissoesPage.tsx
        │   └── empresa/EmpresaPage.tsx
        ├── services/
        │   └── api.ts
        ├── types/
        │   └── index.ts
        └── utils/
            └── cpfCnpj.ts
```

---

## Criar o projeto Spring Boot

### Opção 1: Spring Initializr (https://start.spring.io)

Configurações:
- Project: Maven
- Language: Java
- Spring Boot: 3.3.5
- Group: `br.com.erplocacao`
- Artifact: `erp-locacao-backend`
- Packaging: Jar
- Java: 21
- Dependencies: Spring Web, Spring Data JPA, Spring Security, Validation, Actuator, DevTools

Depois de gerar, substituir o `pom.xml` pelo arquivo completo documentado em
`skills/stack.md`.

### Opção 2: Estrutura manual

```bash
mkdir -p backend/src/main/java/br/com/erplocacao
mkdir -p backend/src/main/resources/db/migration
mkdir -p backend/src/main/resources/db/seed/common
mkdir -p backend/src/main/resources/db/seed/dev
mkdir -p backend/src/main/resources/db/seed/hml
mkdir -p backend/src/test/java/br/com/erplocacao
```

Criar subpacotes:
```bash
for pkg in config controller domain/entity domain/enums domain/repository dto/request dto/response exception security service; do
  mkdir -p "backend/src/main/java/br/com/erplocacao/$pkg"
done
```

---

## Criar o projeto React/Vite

```bash
cd erp-locacao
npm create vite@latest frontend -- --template react-ts
cd frontend
npm install
```

Instalar dependências de produção:
```bash
npm install \
  @tanstack/react-query@^5.100.14 \
  @tanstack/react-query-devtools@^5.100.14 \
  axios@^1.16.1 \
  react-router-dom@^7.15.1 \
  react-hook-form@^7.76.1 \
  @hookform/resolvers@^5.4.0 \
  zod@^4.4.3 \
  lucide-react@^1.16.0 \
  recharts@^3.8.1 \
  @radix-ui/react-dialog@^1.1.15 \
  @radix-ui/react-select@^2.2.6 \
  @radix-ui/react-tabs@^1.1.13
```

Instalar devDependências:
```bash
npm install -D \
  tailwindcss@^3.4.19 \
  autoprefixer@^10.5.0 \
  postcss@^8.5.15
```

Inicializar Tailwind:
```bash
npx tailwindcss init -p
```

Substituir `tailwind.config.js` gerado pelo padrão do projeto (ver `skills/stack.md`).

Adicionar ao `src/index.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## Criar estrutura de pastas do frontend

```bash
mkdir -p frontend/src/components/layout
mkdir -p frontend/src/components/ui
mkdir -p frontend/src/contexts
mkdir -p frontend/src/services
mkdir -p frontend/src/types
mkdir -p frontend/src/utils
# páginas
for page in dashboard cargos funcionarios equipamentos obras locacoes operacional ponto medicao fretes estoque financeiro relatorios manutencao usuarios permissoes empresa; do
  mkdir -p "frontend/src/pages/$page"
done
```

---

## .gitignore raiz

```gitignore
# Maven
backend/target/
backend/*.jar
backend/*.war

# Node
frontend/node_modules/
frontend/dist/
frontend/.env
frontend/.env.local

# IDE
.idea/
*.iml
.vscode/
*.class

# OS
.DS_Store
Thumbs.db

# Env sensível
.env
*.env.local
```

---

## Arquivo `.env` local (sem valores reais de produção)

```dotenv
# Backend
DATABASE_URL=jdbc:postgresql://localhost:5432/erp_locacao?gssEncMode=disable&sslmode=disable
DATABASE_USERNAME=erp_db
DATABASE_PASSWORD=erp_pass
JWT_SECRET=mude-este-segredo-para-producao-minimo-32-chars
APP_CORS_ALLOWED_ORIGINS=http://localhost:5173
APP_COOKIE_SECURE=false
PORT=8080

# Frontend
VITE_API_URL=http://localhost:8080
```

---

## Arquivos a criar

```
.gitignore
backend/pom.xml
backend/src/main/java/br/com/erplocacao/ErpLocacaoApplication.java
backend/src/main/resources/application.yml
backend/src/main/resources/application-dev.yml
frontend/package.json
frontend/vite.config.ts
frontend/tailwind.config.js
frontend/postcss.config.js
frontend/tsconfig.json
frontend/tsconfig.app.json
frontend/index.html
frontend/src/main.tsx
frontend/src/App.tsx
frontend/src/index.css
```
