# Padrões Backend — ERP Locação

Descreve a estrutura de camadas, convenções de código e padrões que todos os módulos backend
devem seguir. O package base é `br.com.erplocacao`. Cada módulo segue o fluxo:
entity → repository → service → controller → dto.

---

## Package base

```
br.com.erplocacao
├── config/
├── controller/
├── domain/
│   ├── entity/
│   ├── enums/
│   └── repository/
├── dto/
│   ├── request/
│   └── response/
├── exception/
├── security/
└── service/
```

---

## BaseEntity

Toda entidade de domínio estende `BaseEntity`. Usa `@MappedSuperclass` + JPA Auditing para
`createdAt` e `updatedAt` automáticos. O ID é UUID gerado pelo banco (estratégia `UUID`).

```java
package br.com.erplocacao.domain.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.LocalDateTime;
import java.util.UUID;

@Getter
@Setter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

**Obrigatório na `ErpLocacaoApplication`:** `@EnableJpaAuditing` para que o listener funcione.

---

## Exemplo de entidade simples (Cargo)

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.Regime;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;

@Entity
@Table(name = "cargo")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Cargo extends BaseEntity {

    @Column(nullable = false, unique = true)
    private String nome;

    private String nivel;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal salarioBase;

    @Column(precision = 8, scale = 2)
    private BigDecimal valeTransporteDia;

    @Column(precision = 8, scale = 2)
    private BigDecimal valeRefeicaoDia;

    @Column(precision = 10, scale = 2)
    private BigDecimal planoDeSaude;

    @Column(precision = 10, scale = 2)
    private BigDecimal planoOdonto;

    @Column(precision = 10, scale = 2)
    private BigDecimal seguroVida;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Regime regime;

    @Column(precision = 5, scale = 4)
    @Builder.Default
    private BigDecimal percInssPatronal = new BigDecimal("0.20");

    @Column(precision = 5, scale = 4)
    @Builder.Default
    private BigDecimal percRatFap = new BigDecimal("0.03");

    @Column(precision = 5, scale = 4)
    @Builder.Default
    private BigDecimal percTerceiros = new BigDecimal("0.058");
}
```

**Regras de entidade:**
- Sempre estende `BaseEntity` (exceto `Usuario` que tem seu próprio `@Id` por implementar `UserDetails`).
- `@Enumerated(EnumType.STRING)` — nunca `ORDINAL`.
- `BigDecimal` para valores monetários com `precision` e `scale` explícitos.
- `@Builder.Default` para campos com valor padrão no builder Lombok.
- `@Column(nullable = false)` para campos obrigatórios.
- `@Table(name = "snake_case")` — nome da tabela em snake_case.
- Colunas Java em camelCase, banco em snake_case (mapeamento automático do Hibernate).

---

## Repository

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.enums.Regime;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;
import java.util.UUID;

public interface CargoRepository extends JpaRepository<Cargo, UUID> {
    Optional<Cargo> findByNome(String nome);
    List<Cargo> findByRegime(Regime regime);
}
```

**Regras de repository:**
- Estende `JpaRepository<Entidade, UUID>`.
- Usar query methods derivados do nome (`findBy...`, `existsBy...`) quando possível.
- `@Query` JPQL apenas quando query methods não são suficientes.
- Nunca SQL nativo sem justificativa; preferir JPQL.

---

## DTOs — Request (Java records com Bean Validation)

```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.Regime;
import jakarta.validation.constraints.*;

import java.math.BigDecimal;

public record CargoRequest(
        @NotBlank String nome,
        String nivel,
        @NotNull @Positive BigDecimal salarioBase,
        BigDecimal valeTransporteDia,
        BigDecimal valeRefeicaoDia,
        BigDecimal planoDeSaude,
        BigDecimal planoOdonto,
        BigDecimal seguroVida,
        @NotNull Regime regime
) {}
```

**Regras de request:**
- Usar `record` (imutável, sem boilerplate).
- Sufixo `Request` no nome.
- Anotar campos obrigatórios com `@NotBlank`, `@NotNull`, `@Positive`, etc.
- Campos opcionais sem anotação de validação.

---

## DTOs — Response (record com factory method `from()`)

```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.enums.Regime;

import java.math.BigDecimal;
import java.util.UUID;

public record CargoResponse(
        UUID id,
        String nome,
        String nivel,
        BigDecimal salarioBase,
        BigDecimal valeTransporteDia,
        BigDecimal valeRefeicaoDia,
        BigDecimal planoDeSaude,
        BigDecimal planoOdonto,
        BigDecimal seguroVida,
        Regime regime,
        BigDecimal percInssPatronal,
        BigDecimal percRatFap,
        BigDecimal percTerceiros
) {
    public static CargoResponse from(Cargo c) {
        return new CargoResponse(c.getId(), c.getNome(), c.getNivel(), c.getSalarioBase(),
                c.getValeTransporteDia(), c.getValeRefeicaoDia(), c.getPlanoDeSaude(),
                c.getPlanoOdonto(), c.getSeguroVida(), c.getRegime(),
                c.getPercInssPatronal(), c.getPercRatFap(), c.getPercTerceiros());
    }
}
```

**Regras de response:**
- Usar `record`.
- Sufixo `Response` no nome.
- Sempre incluir `id` como primeiro campo.
- Factory method estático `from(Entidade e)` para mapeamento inline (evita MapStruct para casos
  simples).
- Para entidades com relações complexas, usar MapStruct com `@Mapper(componentModel = "spring")`.

---

## Service

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.repository.CargoRepository;
import br.com.erplocacao.dto.request.CargoRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

@Service
@RequiredArgsConstructor
public class CargoService {

    private final CargoRepository cargoRepository;

    public Page<Cargo> listar(Pageable pageable) {
        return cargoRepository.findAll(pageable);
    }

    public Cargo buscarPorId(UUID id) {
        return cargoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Cargo não encontrado"));
    }

    @Transactional
    public Cargo criar(CargoRequest req) {
        cargoRepository.findByNome(req.nome()).ifPresent(c -> {
            throw new BusinessException("Já existe um cargo com este nome");
        });
        Cargo cargo = Cargo.builder()
                .nome(req.nome()).nivel(req.nivel())
                .salarioBase(req.salarioBase())
                .valeTransporteDia(req.valeTransporteDia())
                .valeRefeicaoDia(req.valeRefeicaoDia())
                .planoDeSaude(req.planoDeSaude())
                .planoOdonto(req.planoOdonto())
                .seguroVida(req.seguroVida())
                .regime(req.regime())
                .build();
        return cargoRepository.save(cargo);
    }

    @Transactional
    public Cargo atualizar(UUID id, CargoRequest req) {
        Cargo cargo = buscarPorId(id);
        cargo.setNome(req.nome());
        cargo.setNivel(req.nivel());
        cargo.setSalarioBase(req.salarioBase());
        cargo.setValeTransporteDia(req.valeTransporteDia());
        cargo.setValeRefeicaoDia(req.valeRefeicaoDia());
        cargo.setPlanoDeSaude(req.planoDeSaude());
        cargo.setPlanoOdonto(req.planoOdonto());
        cargo.setSeguroVida(req.seguroVida());
        cargo.setRegime(req.regime());
        return cargoRepository.save(cargo);
    }

    @Transactional
    public void deletar(UUID id) {
        Cargo cargo = buscarPorId(id);
        cargoRepository.delete(cargo);
    }
}
```

**Regras de service:**
- `@Service` + `@RequiredArgsConstructor` (injeção por construtor via Lombok).
- Nunca `@Autowired` em campo.
- Operações de escrita: `@Transactional`.
- Operações de leitura: sem `@Transactional` (default read-only no Spring).
- Regras de negócio que impedem ação lançam `BusinessException` (HTTP 422).
- Recurso não encontrado lança `ResourceNotFoundException` (HTTP 404).
- O service retorna a entidade; a conversão para DTO acontece no controller.

---

## Controller

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.CargoRequest;
import br.com.erplocacao.dto.response.CargoResponse;
import br.com.erplocacao.service.CargoService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.UUID;

@RestController
@RequestMapping("/api/v1/cargos")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMIN')")
public class CargoController {

    private final CargoService cargoService;

    @GetMapping
    public Page<CargoResponse> listar(Pageable pageable) {
        return cargoService.listar(pageable).map(CargoResponse::from);
    }

    @GetMapping("/{id}")
    public CargoResponse buscar(@PathVariable UUID id) {
        return CargoResponse.from(cargoService.buscarPorId(id));
    }

    // IMPORTANTE: endpoint de exportação DEVE vir ANTES do @GetMapping("/{id}")
    // para não conflitar com o path variable
    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(...) { ... }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public CargoResponse criar(@Valid @RequestBody CargoRequest req) {
        return CargoResponse.from(cargoService.criar(req));
    }

    @PutMapping("/{id}")
    public CargoResponse atualizar(@PathVariable UUID id, @Valid @RequestBody CargoRequest req) {
        return CargoResponse.from(cargoService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        cargoService.deletar(id);
    }
}
```

**Regras de controller:**
- `@RestController` + `@RequestMapping("/api/v1/<recurso>")`.
- `@RequiredArgsConstructor` — injeção por construtor.
- `@PreAuthorize("hasRole('ADMIN')")` na classe para restringir o controller inteiro; pode ser
  sobrescrito por método com `@PreAuthorize` mais específico.
- `@Valid` em todos os `@RequestBody`.
- `@ResponseStatus(HttpStatus.CREATED)` em `@PostMapping`.
- `@ResponseStatus(HttpStatus.NO_CONTENT)` em `@DeleteMapping`.
- O `Page<Response>` é retornado diretamente (sem `ResponseEntity`) para GET de coleção.
- Para downloads de arquivo: `ResponseEntity<byte[]>` com `Content-Type` e
  `Content-Disposition`.
- Prefixo de URL: `/api/v1/<recurso-em-kebab-case>`.
- Rotas de exportação (`/exportar/pdf`) devem ser declaradas ANTES das rotas com path variable
  (`/{id}`) no código-fonte do controller.

---

## Exceções e GlobalExceptionHandler

```java
// exception/BusinessException.java
package br.com.erplocacao.exception;

public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}

// exception/ResourceNotFoundException.java
package br.com.erplocacao.exception;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

```java
// exception/GlobalExceptionHandler.java
package br.com.erplocacao.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.util.HashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(AccessDeniedException.class)
    public ProblemDetail handleAccessDenied(AccessDeniedException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.FORBIDDEN,
            "Acesso negado: você não tem permissão para esta operação");
    }

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(BusinessException.class)
    public ProblemDetail handleBusiness(BusinessException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getAllErrors().forEach(error -> {
            String field = ((FieldError) error).getField();
            errors.put(field, error.getDefaultMessage());
        });
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST, "Validation failed");
        pd.setProperty("errors", errors);
        return pd;
    }
}
```

**Mapeamento de exceções para HTTP:**
| Exceção | HTTP |
|---|---|
| `ResourceNotFoundException` | 404 Not Found |
| `BusinessException` | 422 Unprocessable Entity |
| `MethodArgumentNotValidException` | 400 Bad Request + mapa de erros por campo |
| `AccessDeniedException` | 403 Forbidden |

---

## Mapeamento com MapStruct (quando necessário)

Para entidades com muitas relações, usar MapStruct em vez do factory method inline:

```java
package br.com.erplocacao.mapper;

import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.dto.response.FuncionarioResponse;
import org.mapstruct.Mapper;
import org.mapstruct.Mapping;

@Mapper(componentModel = "spring")
public interface FuncionarioMapper {

    @Mapping(source = "cargo.id",   target = "cargoId")
    @Mapping(source = "cargo.nome", target = "cargoNome")
    FuncionarioResponse toResponse(Funcionario funcionario);
}
```

---

## Convenções de naming

| Camada | Convenção |
|---|---|
| Classes Java | PascalCase |
| Métodos e campos Java | camelCase |
| Tabelas e colunas do banco | snake_case |
| Enums Java | UPPER_SNAKE_CASE |
| URLs | kebab-case (`/api/v1/obras-clientes`) |
| Migrations Flyway | `V<número>__<descricao_snake>.sql` |
| Seeds comuns | V50–V59 |
| Seeds dev | V100+ |
| Seeds hml | V100+ (mesmos números, pasta diferente) |

---

## Arquivos a criar por módulo

Para um módulo `<Recurso>` (ex: `Equipamento`):

```
domain/entity/Equipamento.java
domain/enums/<EnumsDoRecurso>.java
domain/repository/EquipamentoRepository.java
dto/request/EquipamentoRequest.java
dto/response/EquipamentoResponse.java
service/EquipamentoService.java
service/EquipamentoPdfService.java   (se tiver exportação)
controller/EquipamentoController.java
db/migration/V<N>__create_equipamento.sql
```
