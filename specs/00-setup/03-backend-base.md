# Setup 03 — Backend Base

Configura os arquivos fundamentais do backend Spring Boot: pom.xml completo, classe principal
da aplicação, application.yml com todas as configurações e os profiles dev/hml com Flyway.

---

## pom.xml completo

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
             https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.5</version>
    <relativePath/>
  </parent>

  <groupId>br.com.erplocacao</groupId>
  <artifactId>erp-locacao-backend</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <name>erp-locacao-backend</name>
  <description>ERP para Locação de Máquinas Pesadas</description>

  <properties>
    <java.version>21</java.version>
    <mapstruct.version>1.6.2</mapstruct.version>
    <lombok.version>1.18.34</lombok.version>
    <jjwt.version>0.12.6</jjwt.version>
    <postgresql.version>42.7.5</postgresql.version>
  </properties>

  <dependencies>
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
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
        <configuration>
          <excludes>
            <exclude>
              <groupId>org.projectlombok</groupId>
              <artifactId>lombok</artifactId>
            </exclude>
          </excludes>
        </configuration>
      </plugin>

      <!-- Lombok + MapStruct annotation processing (ordem importa: Lombok antes do MapStruct) -->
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
    </plugins>
  </build>
</project>
```

---

## ErpLocacaoApplication.java

```java
package br.com.erplocacao;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;
import org.springframework.data.web.config.EnableSpringDataWebSupport;
import org.springframework.scheduling.annotation.EnableScheduling;

@SpringBootApplication
@EnableJpaAuditing
@EnableScheduling
@EnableSpringDataWebSupport(
    pageSerializationMode = EnableSpringDataWebSupport.PageSerializationMode.DIRECT
)
public class ErpLocacaoApplication {
    public static void main(String[] args) {
        SpringApplication.run(ErpLocacaoApplication.class, args);
    }
}
```

**Anotações obrigatórias:**
- `@EnableJpaAuditing` — habilita `@CreatedDate` e `@LastModifiedDate` no `BaseEntity`.
- `@EnableScheduling` — habilita `@Scheduled` (usado em `ContratoVencimentoScheduler`).
- `@EnableSpringDataWebSupport(pageSerializationMode = DIRECT)` — serializa `Page<T>` como
  JSON plano (sem wrapper `pageable`), compatível com o frontend.

---

## application.yml completo

```yaml
spring:
  datasource:
    url: ${DATABASE_URL:jdbc:postgresql://localhost:5432/erp_locacao?gssEncMode=disable&sslmode=disable}
    username: ${DATABASE_USERNAME:erp_db}
    password: ${DATABASE_PASSWORD:erp_pass}
    hikari:
      connection-test-query: SELECT 1
      keepalive-time: 60000
      max-lifetime: 1800000
  jpa:
    hibernate:
      ddl-auto: validate           # NUNCA create/update em produção
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true
  flyway:
    enabled: true
    locations: classpath:db/migration,classpath:db/seed/common
  data:
    jpa:
      repositories:
        bootstrap-mode: deferred

server:
  port: ${PORT:8080}

jwt:
  secret: ${JWT_SECRET}             # obrigatório — mínimo 32 chars
  expiration: 86400000              # 24 horas em ms
  refresh-expiration: 604800000     # 7 dias em ms

app:
  cors:
    allowed-origins: ${APP_CORS_ALLOWED_ORIGINS:http://localhost:5173}
  cookie:
    secure: ${APP_COOKIE_SECURE:false}

springdoc:
  api-docs:
    path: /api-docs
  swagger-ui:
    path: /swagger-ui.html

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
```

**Observações:**
- `ddl-auto: validate` — o Hibernate valida o schema contra as entidades, mas não altera nada.
  Flyway é responsável por todas as mudanças de schema.
- `${JWT_SECRET}` sem valor padrão — falha na startup se não configurado (intencional).
- `jwtService.validateSecret()` via `@PostConstruct` também garante isso.
- HikariCP com keepalive e max-lifetime para evitar conexões mortas em produção.

---

## application-dev.yml

```yaml
spring:
  flyway:
    locations: classpath:db/migration,classpath:db/seed/common,classpath:db/seed/dev
```

Adiciona as seeds de desenvolvimento (dados fictícios: cargos, funcionários, equipamentos,
obras, contratos e usuários extras).

---

## application-hml.yml

```yaml
spring:
  flyway:
    locations: classpath:db/migration,classpath:db/seed/common,classpath:db/seed/hml
```

Adiciona seeds de homologação (dados mínimos para demonstração ao cliente).

---

## Como ativar um profile

```bash
# Via variável de ambiente (recomendado)
export SPRING_PROFILES_ACTIVE=dev

# Via argumento Maven
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev

# Via argumento JVM
java -jar target/erp-locacao-backend-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
```

---

## Primeira migration: V1__create_cargo.sql

```sql
CREATE TABLE cargo (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nome                VARCHAR(100) NOT NULL UNIQUE,
    nivel               VARCHAR(10),
    salario_base        NUMERIC(10,2) NOT NULL,
    vale_transporte_dia NUMERIC(8,2) DEFAULT 0,
    vale_refeicao_dia   NUMERIC(8,2) DEFAULT 0,
    plano_de_saude      NUMERIC(10,2) DEFAULT 0,
    plano_odonto        NUMERIC(10,2) DEFAULT 0,
    seguro_vida         NUMERIC(10,2) DEFAULT 0,
    regime              VARCHAR(3) NOT NULL,
    perc_inss_patronal  NUMERIC(5,4) DEFAULT 0.2000,
    perc_rat_fap        NUMERIC(5,4) DEFAULT 0.0300,
    perc_terceiros      NUMERIC(5,4) DEFAULT 0.0580,
    created_at          TIMESTAMP NOT NULL DEFAULT now(),
    updated_at          TIMESTAMP NOT NULL DEFAULT now()
);
```

---

## Segunda migration: V2__create_usuario.sql

```sql
CREATE TABLE usuario (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username      VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(100) NOT NULL,
    ativo         BOOLEAN NOT NULL DEFAULT true,
    created_at    TIMESTAMP NOT NULL DEFAULT now(),
    updated_at    TIMESTAMP NOT NULL DEFAULT now()
);

CREATE TABLE usuario_roles (
    usuario_id UUID NOT NULL REFERENCES usuario(id) ON DELETE CASCADE,
    role       VARCHAR(20) NOT NULL,
    PRIMARY KEY (usuario_id, role)
);
```

---

## Seed do admin: V50__seed_admin_usuario.sql

```sql
-- Senha padrão: Admin@123 (bcrypt cost 10)
-- Trocar via tela de Usuários antes de qualquer uso em produção.
INSERT INTO usuario (username, password_hash, ativo)
VALUES ('admin', '$2b$10$Gs3JGqIpK2b3p.w5FQ0HuuV2io74zWPOOz4YjJqpA2LG2IxA.h9Wi', true);

INSERT INTO usuario_roles (usuario_id, role)
SELECT id, 'ADMIN' FROM usuario WHERE username = 'admin';
```

---

## Verificar startup correto

Ao iniciar com `SPRING_PROFILES_ACTIVE=dev`, o log deve mostrar:

```
Flyway Community Edition ... by Redgate
Found ... migration(s) ...
Migrating schema "public" to version 1 ...
Migrating schema "public" to version 2 ...
...
Successfully applied N migrations
Tomcat started on port 8080
Started ErpLocacaoApplication in X seconds
```

Se mostrar `JWT_SECRET deve ter pelo menos 32 caracteres`, definir a variável de ambiente
`JWT_SECRET` com um valor de no mínimo 32 caracteres.

---

## Arquivos a criar

```
backend/pom.xml
backend/src/main/java/br/com/erplocacao/ErpLocacaoApplication.java
backend/src/main/resources/application.yml
backend/src/main/resources/application-dev.yml
backend/src/main/resources/application-hml.yml
backend/src/main/resources/db/migration/V1__create_cargo.sql
backend/src/main/resources/db/migration/V2__create_usuario.sql
backend/src/main/resources/db/seed/common/V50__seed_admin_usuario.sql
```
