# Stack Técnica — ERP Locação de Máquinas Pesadas

Stack completa com versões exatas de todas as dependências do backend (Java/Spring Boot) e do
frontend (React/Vite/TypeScript). Use este arquivo como referência canônica ao criar qualquer
novo módulo do projeto.

---

## Backend

### Identificação do projeto

```xml
<groupId>br.com.erplocacao</groupId>
<artifactId>erp-locacao-backend</artifactId>
<version>0.0.1-SNAPSHOT</version>
```

Parent: `spring-boot-starter-parent:3.3.5`

### Propriedades

| Propriedade | Valor |
|---|---|
| `java.version` | 21 |
| `mapstruct.version` | 1.6.2 |
| `lombok.version` | 1.18.34 |
| `jjwt.version` | 0.12.6 |
| `postgresql.version` | 42.7.5 |

### Dependências do pom.xml (todas)

```xml
<!-- Web -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-devtools</artifactId>
  <scope>runtime</scope>
  <optional>true</optional>
</dependency>

<!-- JPA -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- Security -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- Validation -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-validation</artifactId>
</dependency>

<!-- Actuator -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<!-- PostgreSQL -->
<dependency>
  <groupId>org.postgresql</groupId>
  <artifactId>postgresql</artifactId>
  <scope>runtime</scope>
</dependency>

<!-- Flyway -->
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-core</artifactId>
</dependency>
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-database-postgresql</artifactId>
</dependency>

<!-- JWT (jjwt 0.12.6) -->
<dependency>
  <groupId>io.jsonwebtoken</groupId>
  <artifactId>jjwt-api</artifactId>
  <version>${jjwt.version}</version>
</dependency>
<dependency>
  <groupId>io.jsonwebtoken</groupId>
  <artifactId>jjwt-impl</artifactId>
  <version>${jjwt.version}</version>
  <scope>runtime</scope>
</dependency>
<dependency>
  <groupId>io.jsonwebtoken</groupId>
  <artifactId>jjwt-jackson</artifactId>
  <version>${jjwt.version}</version>
  <scope>runtime</scope>
</dependency>

<!-- Lombok -->
<dependency>
  <groupId>org.projectlombok</groupId>
  <artifactId>lombok</artifactId>
  <version>${lombok.version}</version>
  <optional>true</optional>
</dependency>

<!-- MapStruct -->
<dependency>
  <groupId>org.mapstruct</groupId>
  <artifactId>mapstruct</artifactId>
  <version>${mapstruct.version}</version>
</dependency>

<!-- Swagger / OpenAPI -->
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <version>2.6.0</version>
</dependency>

<!-- Excel (Apache POI) -->
<dependency>
  <groupId>org.apache.poi</groupId>
  <artifactId>poi-ooxml</artifactId>
  <version>5.3.0</version>
</dependency>

<!-- PDF (OpenPDF) -->
<dependency>
  <groupId>com.github.librepdf</groupId>
  <artifactId>openpdf</artifactId>
  <version>1.3.43</version>
</dependency>

<!-- Rate Limiting -->
<dependency>
  <groupId>com.bucket4j</groupId>
  <artifactId>bucket4j-core</artifactId>
  <version>8.10.1</version>
</dependency>

<!-- Test -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-test</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.springframework.security</groupId>
  <artifactId>spring-security-test</artifactId>
  <scope>test</scope>
</dependency>
```

### Build — maven-compiler-plugin (annotation processors)

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <configuration>
    <source>21</source>
    <target>21</target>
    <annotationProcessorPaths>
      <path>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>${lombok.version}</version>
      </path>
      <path>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct-processor</artifactId>
        <version>${mapstruct.version}</version>
      </path>
    </annotationProcessorPaths>
  </configuration>
</plugin>
```

### Estrutura de diretórios do backend

```
backend/
  src/
    main/
      java/br/com/erplocacao/
        config/
          SecurityConfig.java
          SwaggerConfig.java
          StartupSecurityCheck.java
        controller/
          AuthController.java
          CargoController.java
          ConfiguracaoController.java
          ContratoLocacaoController.java
          ControleObraController.java
          DashboardController.java
          EquipamentoController.java
          EstoqueController.java
          FuncionarioController.java
          LancamentoFinanceiroController.java
          LogDiarioController.java
          ObraClienteController.java
          OrdemServicoController.java
          PermissaoModuloController.java
          PontoFuncionarioController.java
          RelatorioController.java
          SolicitacaoFreteController.java
          UsuarioController.java
        domain/
          entity/
            BaseEntity.java
            Cargo.java
            ConfiguracaoEmpresa.java
            ContratoLocacao.java
            CustoIndireto.java
            Equipamento.java
            Funcionario.java
            HabilitacaoEquipamento.java
            ItemOrdemServico.java
            LancamentoFinanceiro.java
            LogDiarioEquipamento.java
            MovimentacaoEstoque.java
            ObraCliente.java
            OrdemServico.java
            PermissaoModulo.java
            PontoFuncionario.java
            ProdutoEstoque.java
            SolicitacaoFrete.java
            Usuario.java
          enums/
            CategoriaEquipamento.java
            CategoriaLancamento.java
            ModalidadeLocacao.java
            Regime.java
            Role.java
            StatusContrato.java
            StatusEquipamento.java
            StatusFrete.java
            StatusFuncionario.java
            StatusLancamento.java
            StatusObra.java
            StatusOrdem.java
            TipoEquipamento.java
            TipoFrete.java
            TipoHH.java
            TipoLancamento.java
            TipoLocacao.java
            TipoManutencao.java
            TipoMovimentacao.java
            UnidadeEstoque.java
          repository/
            CargoRepository.java
            EquipamentoRepository.java
            FuncionarioRepository.java
            ... (um por entidade)
        dto/
          request/
            CargoRequest.java
            FuncionarioRequest.java
            LoginRequest.java
            ... (um por recurso)
          response/
            CargoResponse.java
            FuncionarioResponse.java
            AuthResponse.java
            ... (um por recurso)
            relatorio/
              DieselEquipamentoItem.java
              FinanceiroObraItem.java
              ...
        exception/
          BusinessException.java
          ResourceNotFoundException.java
          GlobalExceptionHandler.java
        security/
          JwtAuthFilter.java
          JwtService.java
          LoginRateLimiterFilter.java
          PermissaoModuloFilter.java
          UserDetailsServiceImpl.java
        service/
          CargoService.java
          FuncionarioService.java
          FuncionarioPdfService.java
          ... (um service + PdfService por recurso)
        ErpLocacaoApplication.java
      resources/
        application.yml
        application-dev.yml
        application-hml.yml
        db/
          migration/
            V1__create_cargo.sql
            V2__create_usuario.sql
            ...  (V1–V17)
          seed/
            common/
              V50__seed_admin_usuario.sql
              V51__seed_permissoes.sql
              V52__seed_configuracao_empresa.sql
            dev/
              V100__seed_cargos.sql
              ...
            hml/
              V100__seed_cargos.sql
              ...
```

---

## Frontend

### package.json — dependências de produção

| Pacote | Versão |
|---|---|
| react | ^18.3.1 |
| react-dom | ^18.3.1 |
| react-router-dom | ^7.15.1 |
| @tanstack/react-query | ^5.100.14 |
| @tanstack/react-query-devtools | ^5.100.14 |
| axios | ^1.16.1 |
| react-hook-form | ^7.76.1 |
| @hookform/resolvers | ^5.4.0 |
| zod | ^4.4.3 |
| lucide-react | ^1.16.0 |
| recharts | ^3.8.1 |
| @radix-ui/react-dialog | ^1.1.15 |
| @radix-ui/react-select | ^2.2.6 |
| @radix-ui/react-tabs | ^1.1.13 |

### package.json — devDependências

| Pacote | Versão |
|---|---|
| vite | ^5.4.10 |
| @vitejs/plugin-react | ^4.3.3 |
| typescript | ~5.6.2 |
| tailwindcss | ^3.4.19 |
| autoprefixer | ^10.5.0 |
| postcss | ^8.5.15 |
| eslint | ^9.13.0 |
| eslint-plugin-react-hooks | ^5.0.0 |
| eslint-plugin-react-refresh | ^0.4.14 |
| @types/react | ^18.3.12 |
| @types/react-dom | ^18.3.1 |

### vite.config.ts

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

A variável de ambiente `VITE_API_URL` é lida em `src/services/api.ts` com fallback para
`http://localhost:8080`.

### tsconfig.app.json (configuração relevante)

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  },
  "include": ["src"]
}
```

### tailwind.config.js

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Classes utilitárias mais usadas no projeto: `bg-slate-100`, `bg-[#1e3a5f]` (sidebar azul-
escuro), `rounded-xl`, `border-slate-200`, `shadow-sm`, `text-sm`, `text-xs uppercase
tracking-wider`, `space-y-6`, `grid grid-cols-1 sm:grid-cols-2`.

### Estrutura de diretórios do frontend

```
frontend/
  src/
    components/
      layout/
        Layout.tsx           ← wrapper autenticado com Sidebar + header
        Sidebar.tsx          ← nav colapsável com flyout de configurações
        AlterarSenhaModal.tsx
      ui/
        Modal.tsx            ← modal acessível com focus trap e Escape
        FormField.tsx        ← Field, Input, Select, Textarea, FormGrid, SubmitRow
    contexts/
      AuthContext.tsx        ← login, logout, hasRole, hasModuleAccess
    pages/
      Login.tsx
      cargos/CargosPage.tsx
      dashboard/DashboardPage.tsx
      empresa/EmpresaPage.tsx
      equipamentos/EquipamentosPage.tsx
      estoque/EstoquePage.tsx
      financeiro/FinanceiroPage.tsx
      fretes/FretesPage.tsx
      funcionarios/FuncionariosPage.tsx
      locacoes/LocacoesPage.tsx
      manutencao/ManutencaoPage.tsx
      medicao/MedicaoPage.tsx
      obras/ObrasPage.tsx
      operacional/OperacionalPage.tsx
      permissoes/PermissoesPage.tsx
      ponto/PontoPage.tsx
      relatorios/RelatoriosPage.tsx
      usuarios/UsuariosPage.tsx
    services/
      api.ts                 ← instância axios com withCredentials e interceptors
    types/
      index.ts               ← todas as interfaces e type aliases TypeScript
    utils/
      cpfCnpj.ts             ← mask/strip/validate CPF e CNPJ
    App.tsx
    main.tsx
    index.css
```

---

## Arquivos a criar

- `backend/pom.xml`
- `frontend/package.json`
- `frontend/vite.config.ts`
- `frontend/tailwind.config.js`
- `frontend/tsconfig.json` + `frontend/tsconfig.app.json`
