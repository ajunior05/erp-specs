# Módulo Funcionário — spec completa para recriação do zero

Cobre a entidade `Funcionario`, a entidade auxiliar `HabilitacaoEquipamento`, repositórios, serviço (com
validação de CPF/CNPJ por regime, soft delete, filtro NFD), serviço de custo de funcionário
(`CustoFuncionarioService`), serviço de PDF (OpenPDF, A4 paisagem, 7 colunas), controller com endpoint
`GET /exportar/pdf`, todos os DTOs e a página React `FuncionariosPage.tsx`.

---

## 1. Enums

### `Regime.java`
```java
package br.com.erplocacao.domain.enums;

public enum Regime {
    CLT, PJ
}
```

### `StatusFuncionario.java`
```java
package br.com.erplocacao.domain.enums;

public enum StatusFuncionario {
    ATIVO, FERIAS, AFASTADO, DEMITIDO
}
```

### `TipoHH.java`
```java
package br.com.erplocacao.domain.enums;

public enum TipoHH {
    NORMAL, EXTRA50, EXTRA70, EXTRA100
}
```

---

## 2. Entidades

### `Funcionario.java`
```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.enums.StatusFuncionario;
import jakarta.persistence.*;
import lombok.*;

import java.time.LocalDate;

@Entity
@Table(name = "funcionario")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Funcionario extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "cargo_id", nullable = false)
    private Cargo cargo;

    @Column(nullable = false)
    private String nomeCompleto;

    @Column(unique = true, length = 14)
    private String cpf;

    @Column(unique = true, length = 20)
    private String cnpj;

    @Column(nullable = false, unique = true)
    private String matricula;

    @Column(nullable = false)
    private LocalDate dataAdmissao;

    private LocalDate dataDemissao;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private StatusFuncionario status;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Regime tipoRegime;
}
```

**Observações importantes:**
- `cpf` é obrigatório para regime CLT, deve ser `null` para PJ.
- `cnpj` é obrigatório para regime PJ, deve ser `null` para CLT.
- Soft delete: ao "excluir" um funcionário, o `status` é setado para `DEMITIDO` (nunca se remove o registro do banco).
- Ambos `cpf` e `cnpj` têm `unique = true` a nível de banco.

### `HabilitacaoEquipamento.java`
```java
package br.com.erplocacao.domain.entity;

import jakarta.persistence.*;
import lombok.*;

import java.time.LocalDate;

@Entity
@Table(name = "habilitacao_equipamento")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class HabilitacaoEquipamento extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "funcionario_id", nullable = false)
    private Funcionario funcionario;

    @Column(nullable = false)
    private String tipoEquipamento;

    private String categoriaCnh;

    @Column(nullable = false)
    private LocalDate validade;
}
```

---

## 3. Repository

### `FuncionarioRepository.java`
```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.enums.StatusFuncionario;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;
import java.util.UUID;

public interface FuncionarioRepository extends JpaRepository<Funcionario, UUID> {
    Optional<Funcionario> findByCpf(String cpf);
    Optional<Funcionario> findByCnpj(String cnpj);
    Optional<Funcionario> findByMatricula(String matricula);
    Page<Funcionario> findByStatus(StatusFuncionario status, Pageable pageable);
    List<Funcionario> findByStatus(StatusFuncionario status);
    long countByStatus(StatusFuncionario status);
}
```

---

## 4. Services

### `FuncionarioService.java`
```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.repository.CargoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.dto.request.FuncionarioRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.text.Normalizer;
import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class FuncionarioService {

    private final FuncionarioRepository funcionarioRepository;
    private final CargoRepository cargoRepository;

    public Page<Funcionario> listar(Pageable pageable) {
        return funcionarioRepository.findAll(pageable);
    }

    public List<Funcionario> listarTodos() {
        return funcionarioRepository.findAll(Sort.by("nomeCompleto"));
    }

    public List<Funcionario> listarFiltrados(String nome, String matricula) {
        String nomeN = normalizar(nome);
        String matN  = normalizar(matricula);
        return listarTodos().stream()
            .filter(f -> (nomeN.isEmpty() || normalizar(f.getNomeCompleto()).contains(nomeN))
                      && (matN.isEmpty()  || normalizar(f.getMatricula()).contains(matN)))
            .toList();
    }

    private String normalizar(String s) {
        if (s == null || s.isBlank()) return "";
        return Normalizer.normalize(s, Normalizer.Form.NFD)
                .replaceAll("[\\p{InCombiningDiacriticalMarks}]", "")
                .replaceAll("[^a-zA-Z0-9\\s]", "")
                .toLowerCase()
                .trim();
    }

    public Funcionario buscarPorId(UUID id) {
        return funcionarioRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado"));
    }

    @Transactional
    public Funcionario criar(FuncionarioRequest req) {
        if (req.tipoRegime() == Regime.CLT) {
            funcionarioRepository.findByCpf(req.cpf()).ifPresent(f -> {
                throw new BusinessException("CPF já cadastrado");
            });
        } else {
            funcionarioRepository.findByCnpj(req.cnpj()).ifPresent(f -> {
                throw new BusinessException("CNPJ já cadastrado");
            });
        }
        funcionarioRepository.findByMatricula(req.matricula()).ifPresent(f -> {
            throw new BusinessException("Matrícula já cadastrada");
        });
        Cargo cargo = cargoRepository.findById(req.cargoId())
                .orElseThrow(() -> new ResourceNotFoundException("Cargo não encontrado"));

        Funcionario funcionario = Funcionario.builder()
                .cargo(cargo).nomeCompleto(req.nomeCompleto())
                .cpf(req.tipoRegime() == Regime.CLT ? req.cpf() : null)
                .cnpj(req.tipoRegime() == Regime.PJ ? req.cnpj() : null)
                .matricula(req.matricula())
                .dataAdmissao(req.dataAdmissao()).dataDemissao(req.dataDemissao())
                .status(req.status()).tipoRegime(req.tipoRegime())
                .build();
        return funcionarioRepository.save(funcionario);
    }

    @Transactional
    public Funcionario atualizar(UUID id, FuncionarioRequest req) {
        Funcionario f = buscarPorId(id);
        Cargo cargo = cargoRepository.findById(req.cargoId())
                .orElseThrow(() -> new ResourceNotFoundException("Cargo não encontrado"));
        f.setCargo(cargo);
        f.setNomeCompleto(req.nomeCompleto());
        f.setTipoRegime(req.tipoRegime());
        if (req.tipoRegime() == Regime.CLT) {
            f.setCpf(req.cpf());
            f.setCnpj(null);
        } else {
            f.setCpf(null);
            f.setCnpj(req.cnpj());
        }
        f.setMatricula(req.matricula());
        f.setDataAdmissao(req.dataAdmissao());
        f.setDataDemissao(req.dataDemissao());
        f.setStatus(req.status());
        return funcionarioRepository.save(f);
    }

    @Transactional
    public void deletar(UUID id) {
        Funcionario f = buscarPorId(id);
        f.setStatus(br.com.erplocacao.domain.enums.StatusFuncionario.DEMITIDO);
        funcionarioRepository.save(f);
    }
}
```

### `CustoFuncionarioService.java`

Calcula o custo total mensal de um funcionário e os valores de hora-homem (HH) para horas normais e horas extras (50%, 70%, 100%).

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.enums.TipoHH;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.math.RoundingMode;

@Service
public class CustoFuncionarioService {

    private static final BigDecimal DIAS_UTEIS = BigDecimal.valueOf(22);
    private static final BigDecimal HORAS_MES = BigDecimal.valueOf(220);
    private static final BigDecimal FGTS = new BigDecimal("0.08");
    private static final BigDecimal MULTA_FGTS = new BigDecimal("0.40");

    public BigDecimal calcularCustoTotal(Funcionario funcionario) {
        Cargo cargo = funcionario.getCargo();

        if (funcionario.getTipoRegime() == Regime.PJ) {
            BigDecimal vt = safe(cargo.getValeTransporteDia()).multiply(DIAS_UTEIS);
            return cargo.getSalarioBase().add(vt);
        }

        BigDecimal salario    = cargo.getSalarioBase();
        BigDecimal vt         = safe(cargo.getValeTransporteDia()).multiply(DIAS_UTEIS);
        BigDecimal vr         = safe(cargo.getValeRefeicaoDia()).multiply(DIAS_UTEIS);
        BigDecimal beneficios = safe(cargo.getPlanoDeSaude())
                                    .add(safe(cargo.getPlanoOdonto()))
                                    .add(safe(cargo.getSeguroVida()));

        BigDecimal percEncargos = safe(cargo.getPercInssPatronal())
                                    .add(safe(cargo.getPercRatFap()))
                                    .add(safe(cargo.getPercTerceiros()));
        BigDecimal encargos     = salario.multiply(percEncargos).setScale(2, RoundingMode.HALF_UP);

        BigDecimal ferias       = salario.divide(BigDecimal.valueOf(12), 2, RoundingMode.HALF_UP);
        BigDecimal decimoTerceiro = ferias;
        BigDecimal fgts         = salario.multiply(FGTS).setScale(2, RoundingMode.HALF_UP);
        BigDecimal multaFgts    = salario.multiply(MULTA_FGTS)
                                         .divide(BigDecimal.valueOf(12), 2, RoundingMode.HALF_UP);

        return salario
                .add(vt).add(vr).add(beneficios).add(encargos)
                .add(ferias).add(decimoTerceiro).add(fgts).add(multaFgts);
    }

    public BigDecimal calcularValorHH(Funcionario funcionario, TipoHH tipo) {
        BigDecimal custoTotal = calcularCustoTotal(funcionario);
        BigDecimal hhNormal = custoTotal.divide(HORAS_MES, 4, RoundingMode.HALF_UP);
        return switch (tipo) {
            case NORMAL   -> hhNormal;
            case EXTRA50  -> hhNormal.multiply(new BigDecimal("1.5")).setScale(4, RoundingMode.HALF_UP);
            case EXTRA70  -> hhNormal.multiply(new BigDecimal("1.7")).setScale(4, RoundingMode.HALF_UP);
            case EXTRA100 -> hhNormal.multiply(new BigDecimal("2.0")).setScale(4, RoundingMode.HALF_UP);
        };
    }

    private BigDecimal safe(BigDecimal value) {
        return value != null ? value : BigDecimal.ZERO;
    }
}
```

**Fórmula CLT:**
- `custoTotal = salario + VT(22d) + VR(22d) + benefícios + encargos + férias(÷12) + 13º(÷12) + FGTS(8%) + multaFGTS(40%÷12)`
- Encargos = salário × (percInssPatronal + percRatFap + percTerceiros)
- Padrão de cargo: INSS patronal = 20%, RAT/FAP = 3%, Terceiros = 5,8%

**Fórmula PJ:**
- `custoTotal = salarioBase + VT(22d)` (sem encargos, férias, 13º, FGTS)

**HH:**
- `hhNormal = custoTotal / 220`
- `hhExtra50 = hhNormal × 1.5`
- `hhExtra70 = hhNormal × 1.7`
- `hhExtra100 = hhNormal × 2.0`

### `FuncionarioPdfService.java`

Usa OpenPDF (`com.lowagie`). Gera relatório A4 landscape, 7 colunas.

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Funcionario;
import com.lowagie.text.Document;
import com.lowagie.text.DocumentException;
import com.lowagie.text.Element;
import com.lowagie.text.FontFactory;
import com.lowagie.text.PageSize;
import com.lowagie.text.Paragraph;
import com.lowagie.text.Phrase;
import com.lowagie.text.pdf.PdfPCell;
import com.lowagie.text.pdf.PdfPTable;
import com.lowagie.text.pdf.PdfWriter;
import org.springframework.stereotype.Service;

import java.awt.Color;
import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.List;

@Service
public class FuncionarioPdfService {

    private static final Color HEADER_BG = new Color(30, 58, 138);
    private static final Color ROW_ALT   = new Color(241, 245, 249);
    private static final DateTimeFormatter BR = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    public byte[] gerar(List<Funcionario> funcionarios) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 30, 30, 40, 30);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, HEADER_BG);
            com.lowagie.text.Font subFont =
                    FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph("Relatório de Funcionários", titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            Paragraph sub = new Paragraph(
                    "Gerado em: " + LocalDate.now().format(BR) +
                    "   |   Total: " + funcionarios.size() + " funcionário(s)", subFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            PdfPTable t = new PdfPTable(7);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{8, 28, 18, 8, 10, 10, 10});

            addHeader(t, "Matrícula", "Nome Completo", "Cargo", "Regime", "Status", "Admissão", "Demissão");

            for (int i = 0; i < funcionarios.size(); i++) {
                Funcionario f = funcionarios.get(i);
                boolean alt = i % 2 == 1;
                addCell(t, f.getMatricula(),                          Element.ALIGN_LEFT,  alt, false);
                addCell(t, f.getNomeCompleto(),                        Element.ALIGN_LEFT,  alt, false);
                addCell(t, f.getCargo() != null ? f.getCargo().getNome() : "", Element.ALIGN_LEFT, alt, false);
                addCell(t, f.getTipoRegime() != null ? f.getTipoRegime().name() : "", Element.ALIGN_CENTER, alt, false);
                addCell(t, f.getStatus() != null ? f.getStatus().name() : "",         Element.ALIGN_CENTER, alt, false);
                addCell(t, f.getDataAdmissao() != null ? f.getDataAdmissao().format(BR) : "", Element.ALIGN_CENTER, alt, false);
                addCell(t, f.getDataDemissao() != null ? f.getDataDemissao().format(BR) : "—", Element.ALIGN_CENTER, alt, false);
            }

            doc.add(t);
            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF de funcionários", e);
        }
        return out.toByteArray();
    }

    private void addHeader(PdfPTable t, String... cols) {
        com.lowagie.text.Font f = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 9, Color.WHITE);
        for (String col : cols) {
            PdfPCell c = new PdfPCell(new Phrase(col, f));
            c.setBackgroundColor(HEADER_BG);
            c.setPadding(5);
            c.setHorizontalAlignment(Element.ALIGN_CENTER);
            t.addCell(c);
        }
    }

    private void addCell(PdfPTable t, String text, int align, boolean alt, boolean bold) {
        com.lowagie.text.Font f = bold
                ? FontFactory.getFont(FontFactory.HELVETICA_BOLD, 8, Color.BLACK)
                : FontFactory.getFont(FontFactory.HELVETICA, 8, Color.BLACK);
        PdfPCell c = new PdfPCell(new Phrase(text != null ? text : "", f));
        c.setBackgroundColor(alt ? ROW_ALT : Color.WHITE);
        c.setPadding(4);
        c.setHorizontalAlignment(align);
        t.addCell(c);
    }
}
```

**Colunas do PDF (7 colunas, widths `{8, 28, 18, 8, 10, 10, 10}`):**
| Col | Header | Align |
|-----|--------|-------|
| 1 | Matrícula | LEFT |
| 2 | Nome Completo | LEFT |
| 3 | Cargo | LEFT |
| 4 | Regime | CENTER |
| 5 | Status | CENTER |
| 6 | Admissão (dd/MM/yyyy) | CENTER |
| 7 | Demissão (dd/MM/yyyy ou "—") | CENTER |

---

## 5. Controller

### `FuncionarioController.java`
```java
package br.com.erplocacao.controller;

import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.enums.TipoHH;
import br.com.erplocacao.dto.request.FuncionarioRequest;
import br.com.erplocacao.dto.response.CustoFuncionarioResponse;
import br.com.erplocacao.dto.response.FuncionarioResponse;
import br.com.erplocacao.service.CustoFuncionarioService;
import br.com.erplocacao.service.FuncionarioService;
import br.com.erplocacao.service.FuncionarioPdfService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;
import java.io.IOException;
import java.util.List;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/funcionarios")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMIN')")
public class FuncionarioController {

    private final FuncionarioService funcionarioService;
    private final CustoFuncionarioService custoService;
    private final FuncionarioPdfService funcionarioPdfService;

    @GetMapping
    public Page<FuncionarioResponse> listar(
            @PageableDefault(size = 10, sort = "nomeCompleto") Pageable pageable) {
        return funcionarioService.listar(pageable).map(FuncionarioResponse::from);
    }

    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String nome,
            @RequestParam(defaultValue = "") String matricula) throws IOException {
        List<Funcionario> lista = funcionarioService.listarFiltrados(nome, matricula);
        byte[] pdf = funcionarioPdfService.gerar(lista);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"funcionarios.pdf\"")
                .body(pdf);
    }

    @GetMapping("/{id}")
    public FuncionarioResponse buscar(@PathVariable UUID id) {
        return FuncionarioResponse.from(funcionarioService.buscarPorId(id));
    }

    @GetMapping("/{id}/custo")
    public CustoFuncionarioResponse calcularCusto(@PathVariable UUID id) {
        Funcionario f = funcionarioService.buscarPorId(id);
        return new CustoFuncionarioResponse(
                f.getId(), f.getNomeCompleto(),
                custoService.calcularCustoTotal(f),
                custoService.calcularValorHH(f, TipoHH.NORMAL),
                custoService.calcularValorHH(f, TipoHH.EXTRA50),
                custoService.calcularValorHH(f, TipoHH.EXTRA70),
                custoService.calcularValorHH(f, TipoHH.EXTRA100));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public FuncionarioResponse criar(@Valid @RequestBody FuncionarioRequest req) {
        return FuncionarioResponse.from(funcionarioService.criar(req));
    }

    @PutMapping("/{id}")
    public FuncionarioResponse atualizar(@PathVariable UUID id, @Valid @RequestBody FuncionarioRequest req) {
        return FuncionarioResponse.from(funcionarioService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        funcionarioService.deletar(id);
    }
}
```

**Endpoints:**
| Método | Path | Role | Descrição |
|--------|------|------|-----------|
| GET | /api/v1/funcionarios | ADMIN | Listagem paginada |
| GET | /api/v1/funcionarios/exportar/pdf | ADMIN | PDF filtrado |
| GET | /api/v1/funcionarios/{id} | ADMIN | Busca por ID |
| GET | /api/v1/funcionarios/{id}/custo | ADMIN | Custo + HH |
| POST | /api/v1/funcionarios | ADMIN | Criar |
| PUT | /api/v1/funcionarios/{id} | ADMIN | Atualizar |
| DELETE | /api/v1/funcionarios/{id} | ADMIN | Soft delete (→ DEMITIDO) |

---

## 6. DTOs

### `FuncionarioRequest.java`
```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.enums.StatusFuncionario;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

import java.time.LocalDate;
import java.util.UUID;

public record FuncionarioRequest(
        @NotNull UUID cargoId,
        @NotBlank String nomeCompleto,
        String cpf,
        String cnpj,
        @NotBlank String matricula,
        @NotNull LocalDate dataAdmissao,
        LocalDate dataDemissao,
        @NotNull StatusFuncionario status,
        @NotNull Regime tipoRegime
) {}
```

### `FuncionarioResponse.java`
```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.enums.StatusFuncionario;

import java.time.LocalDate;
import java.util.UUID;

public record FuncionarioResponse(
        UUID id,
        UUID cargoId,
        String cargoNome,
        String nomeCompleto,
        String cpf,
        String cnpj,
        String matricula,
        LocalDate dataAdmissao,
        LocalDate dataDemissao,
        StatusFuncionario status,
        Regime tipoRegime
) {
    public static FuncionarioResponse from(Funcionario f) {
        return new FuncionarioResponse(
                f.getId(), f.getCargo().getId(), f.getCargo().getNome(),
                f.getNomeCompleto(), f.getCpf(), f.getCnpj(), f.getMatricula(),
                f.getDataAdmissao(), f.getDataDemissao(),
                f.getStatus(), f.getTipoRegime());
    }
}
```

### `CustoFuncionarioResponse.java`
```java
package br.com.erplocacao.dto.response;

import java.math.BigDecimal;
import java.util.UUID;

public record CustoFuncionarioResponse(
        UUID funcionarioId,
        String nomeCompleto,
        BigDecimal custoTotal,
        BigDecimal hhNormal,
        BigDecimal hhExtra50,
        BigDecimal hhExtra70,
        BigDecimal hhExtra100
) {}
```

---

## 7. Frontend

### `frontend/src/pages/funcionarios/FuncionariosPage.tsx`

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { Funcionario, Cargo, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { Plus, Pencil, ChevronUp, ChevronDown, ChevronsUpDown, FileText, Search, X } from 'lucide-react';
import { maskCPF, maskCNPJ, stripCPF, stripCNPJ, validateCPF, validateCNPJ } from '../../utils/cpfCnpj';

const statusColors: Record<string, string> = {
  ATIVO: 'bg-emerald-50 text-emerald-700',
  FERIAS: 'bg-blue-50 text-blue-700',
  AFASTADO: 'bg-yellow-50 text-yellow-700',
  DEMITIDO: 'bg-slate-100 text-slate-500',
};

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

function normalize(s: string): string {
  return s
    .normalize('NFD')
    .replace(/[̀-ͯ]/g, '')
    .replace(/[^a-z0-9\s]/gi, '')
    .toLowerCase()
    .trim();
}

const PAGE_SIZE = 20;

const empty = {
  cargoId: '', nomeCompleto: '', cpf: '', cnpj: '', matricula: '',
  dataAdmissao: '', dataDemissao: '', status: 'ATIVO', tipoRegime: 'CLT',
};

export default function FuncionariosPage() {
  const qc = useQueryClient();
  const [pageLocal, setPageLocal] = useState(0);
  const [filtroNome, setFiltroNome] = useState('');
  const [filtroMatricula, setFiltroMatricula] = useState('');
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<Funcionario | null>(null);
  const [form, setForm] = useState<typeof empty>({ ...empty });
  const [err, setErr] = useState('');
  const [docErr, setDocErr] = useState('');
  const [sortKey, setSortKey] = useState('nomeCompleto');
  const [sortDir, setSortDir] = useState<SortDir>('asc');
  const [exporting, setExporting] = useState(false);

  const { data, isLoading } = useQuery<Page<Funcionario>>({
    queryKey: ['funcionarios'],
    queryFn: () => api.get('/api/v1/funcionarios?size=200&sort=nomeCompleto').then(r => r.data),
  });

  const { data: cargos } = useQuery<Page<Cargo>>({
    queryKey: ['cargos-all'],
    queryFn: () => api.get('/api/v1/cargos?size=100&sort=nome').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: typeof empty) =>
      editing
        ? api.put(`/api/v1/funcionarios/${editing.id}`, payload)
        : api.post('/api/v1/funcionarios', payload),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['funcionarios'] }); closeModal(); },
    onError: (e: unknown) => {
      const err = e as { response?: { data?: { message?: string } } };
      setErr(err?.response?.data?.message ?? 'Erro ao salvar');
    },
  });

  function openNew() { setEditing(null); setForm({ ...empty }); setErr(''); setDocErr(''); setModal(true); }

  function openEdit(f: Funcionario) {
    setEditing(f);
    setForm({
      cargoId: f.cargoId, nomeCompleto: f.nomeCompleto,
      cpf: f.tipoRegime === 'CLT' ? maskCPF(f.cpf ?? '') : '',
      cnpj: f.tipoRegime === 'PJ' ? maskCNPJ(f.cnpj ?? '') : '',
      matricula: f.matricula, dataAdmissao: f.dataAdmissao,
      dataDemissao: f.dataDemissao ?? '', status: f.status, tipoRegime: f.tipoRegime,
    });
    setErr('');
    setDocErr('');
    setModal(true);
  }

  function closeModal() { setModal(false); setEditing(null); }

  function set(key: keyof typeof empty, value: string) {
    setForm(f => ({ ...f, [key]: value }));
  }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    const base = { ...form, dataDemissao: form.dataDemissao || undefined };
    if (form.tipoRegime === 'CLT') {
      const rawCpf = stripCPF(form.cpf);
      if (!validateCPF(rawCpf)) { setDocErr('CPF inválido'); return; }
      // eslint-disable-next-line @typescript-eslint/no-explicit-any
      mutation.mutate({ ...base, cpf: rawCpf, cnpj: undefined } as any);
    } else {
      const rawCnpj = stripCNPJ(form.cnpj);
      if (!validateCNPJ(rawCnpj)) { setDocErr('CNPJ inválido'); return; }
      // eslint-disable-next-line @typescript-eslint/no-explicit-any
      mutation.mutate({ ...base, cpf: undefined, cnpj: rawCnpj } as any);
    }
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  function clearFiltros() {
    setFiltroNome('');
    setFiltroMatricula('');
    setPageLocal(0);
  }

  async function exportarPdf() {
    setExporting(true);
    try {
      const params = new URLSearchParams({ nome: filtroNome, matricula: filtroMatricula });
      const res = await api.get(`/api/v1/funcionarios/exportar/pdf?${params}`, { responseType: 'blob' });
      const url = URL.createObjectURL(res.data);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'funcionarios.pdf';
      a.click();
      URL.revokeObjectURL(url);
    } finally {
      setExporting(false);
    }
  }

  const todos = useMemo(() => data?.content ?? [], [data]);

  const filtrados = useMemo(() => {
    const nomeN = normalize(filtroNome);
    const matN  = normalize(filtroMatricula);
    return todos.filter(f =>
      (nomeN === '' || normalize(f.nomeCompleto).includes(nomeN)) &&
      (matN  === '' || normalize(f.matricula).includes(matN))
    );
  }, [todos, filtroNome, filtroMatricula]);

  const sorted = useMemo(() => {
    return [...filtrados].sort((a, b) => {
      const k = sortKey as keyof Funcionario;
      const av = String(a[k] ?? '');
      const bv = String(b[k] ?? '');
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [filtrados, sortKey, sortDir]);

  const totalPages = Math.max(1, Math.ceil(sorted.length / PAGE_SIZE));
  const pagina = sorted.slice(pageLocal * PAGE_SIZE, (pageLocal + 1) * PAGE_SIZE);

  function changePage(p: number) {
    setPageLocal(Math.max(0, Math.min(p, totalPages - 1)));
  }

  function onFiltroNomeChange(v: string) { setFiltroNome(v); setPageLocal(0); }
  function onFiltroMatriculaChange(v: string) { setFiltroMatricula(v); setPageLocal(0); }

  const temFiltro = filtroNome !== '' || filtroMatricula !== '';

  const thL = (key: string, label: string) => (
    <th className="px-4 py-3 text-left cursor-pointer select-none hover:bg-slate-50"
        onClick={() => toggleSort(key)}>
      <span className="flex items-center gap-1">{label}<SortIcon col={key} sortKey={sortKey} dir={sortDir} /></span>
    </th>
  );

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-gray-900">Funcionários</h1>
          <p className="text-slate-500 text-sm mt-1">
            {sorted.length} {sorted.length === todos.length ? 'colaboradores' : `de ${todos.length} colaboradores`}
          </p>
        </div>
        <button onClick={openNew}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={16} /> Novo Funcionário
        </button>
      </div>

      {/* Filtros */}
      <div className="flex flex-wrap items-end gap-3 bg-white rounded-xl p-4 border border-slate-200 shadow-sm">
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Nome</label>
          <div className="relative">
            <Search size={13} className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 pointer-events-none" />
            <input
              value={filtroNome}
              onChange={e => onFiltroNomeChange(e.target.value)}
              placeholder="Buscar por nome…"
              className="pl-8 pr-3 py-2 text-sm bg-white border border-gray-300 rounded-lg text-gray-900 focus:outline-none focus:border-blue-500 w-96"
            />
          </div>
        </div>
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Matrícula</label>
          <div className="relative">
            <Search size={13} className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 pointer-events-none" />
            <input
              value={filtroMatricula}
              onChange={e => onFiltroMatriculaChange(e.target.value)}
              placeholder="Buscar por matrícula…"
              className="pl-8 pr-3 py-2 text-sm bg-white border border-gray-300 rounded-lg text-gray-900 focus:outline-none focus:border-blue-500 w-48"
            />
          </div>
        </div>
        {temFiltro && (
          <button onClick={clearFiltros}
            className="flex items-center gap-1 pb-0.5 text-sm text-slate-500 hover:text-gray-900 transition-colors">
            <X size={14} /> Limpar
          </button>
        )}
        <div className="ml-auto flex items-center">
          <button
            onClick={exportarPdf}
            disabled={exporting || sorted.length === 0}
            className="flex items-center gap-2 bg-red-600 hover:bg-red-500 disabled:opacity-60 text-white text-sm font-medium px-4 py-1.5 rounded-lg transition-colors"
          >
            <FileText size={15} />
            {exporting ? 'Gerando…' : 'Exportar PDF'}
          </button>
        </div>
      </div>

      {isLoading ? (
        <div className="flex justify-center py-12">
          <div className="w-8 h-8 border-2 border-blue-500 border-t-transparent rounded-full animate-spin" />
        </div>
      ) : (
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div className="overflow-x-auto">
            <table className="w-full text-sm">
              <thead>
                <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wider">
                  {thL('matricula', 'Matrícula')}
                  {thL('nomeCompleto', 'Nome')}
                  {thL('cargoNome', 'Cargo')}
                  {thL('tipoRegime', 'Regime')}
                  {thL('status', 'Status')}
                  {thL('dataAdmissao', 'Admissão')}
                  <th className="px-4 py-3" />
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {pagina.length === 0 ? (
                  <tr>
                    <td colSpan={7} className="text-center py-10 text-slate-400 text-sm">
                      Nenhum funcionário encontrado
                    </td>
                  </tr>
                ) : pagina.map(f => (
                  <tr key={f.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-4 py-3 font-mono text-xs text-slate-500">{f.matricula}</td>
                    <td className="px-4 py-3 font-medium text-gray-900">{f.nomeCompleto}</td>
                    <td className="px-4 py-3 text-gray-600">{f.cargoNome}</td>
                    <td className="px-4 py-3">
                      <span className={`px-2 py-0.5 rounded text-xs font-medium ${f.tipoRegime === 'CLT' ? 'bg-blue-50 text-blue-700' : 'bg-purple-50 text-purple-700'}`}>
                        {f.tipoRegime}
                      </span>
                    </td>
                    <td className="px-4 py-3">
                      <span className={`px-2 py-0.5 rounded-full text-xs font-medium ${statusColors[f.status]}`}>
                        {f.status}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-slate-500 text-xs">{f.dataAdmissao}</td>
                    <td className="px-4 py-3 text-right">
                      <button onClick={() => openEdit(f)} className="text-slate-500 hover:text-blue-600 transition-colors p-1">
                        <Pencil size={14} />
                      </button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
          {totalPages > 1 && (
            <div className="flex items-center justify-between px-4 py-3 border-t border-slate-200 text-sm">
              <button onClick={() => changePage(pageLocal - 1)} disabled={pageLocal === 0}
                className="text-blue-600 disabled:opacity-40">← Anterior</button>
              <span className="text-slate-500">Página {pageLocal + 1} de {totalPages}</span>
              <button onClick={() => changePage(pageLocal + 1)} disabled={pageLocal >= totalPages - 1}
                className="text-blue-600 disabled:opacity-40">Próxima →</button>
            </div>
          )}
        </div>
      )}

      <Modal open={modal} onClose={closeModal} title={editing ? 'Editar Funcionário' : 'Novo Funcionário'} size="lg">
        <form onSubmit={handleSubmit} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={2}>
            <Field label="Nome Completo" required>
              <Input value={form.nomeCompleto} onChange={e => set('nomeCompleto', e.target.value)}
                placeholder="Nome completo" required />
            </Field>
            <Field label="Cargo" required>
              <Select value={form.cargoId} onChange={e => set('cargoId', e.target.value)} required>
                <option value="">Selecione…</option>
                {cargos?.content.map(c => (
                  <option key={c.id} value={c.id}>{c.nome}</option>
                ))}
              </Select>
            </Field>
            {form.tipoRegime === 'PJ' ? (
              <Field label="CNPJ" required error={docErr}>
                <Input value={form.cnpj}
                  onChange={e => { setDocErr(''); set('cnpj', maskCNPJ(e.target.value)); }}
                  onBlur={() => {
                    const raw = stripCNPJ(form.cnpj);
                    if (raw.length === 14 && !validateCNPJ(raw)) setDocErr('CNPJ inválido');
                  }}
                  placeholder="00.000.000/0001-00" required />
              </Field>
            ) : (
              <Field label="CPF" required error={docErr}>
                <Input value={form.cpf}
                  onChange={e => { setDocErr(''); set('cpf', maskCPF(e.target.value)); }}
                  onBlur={() => {
                    const raw = stripCPF(form.cpf);
                    if (raw.length === 11 && !validateCPF(raw)) setDocErr('CPF inválido');
                  }}
                  placeholder="000.000.000-00" required />
              </Field>
            )}
            <Field label="Matrícula" required>
              <Input value={form.matricula} onChange={e => set('matricula', e.target.value)}
                placeholder="F001" required />
            </Field>
            <Field label="Regime" required>
              <Select value={form.tipoRegime} onChange={e => { setDocErr(''); setForm(f => ({ ...f, tipoRegime: e.target.value, cpf: '', cnpj: '' })); }} required>
                <option value="CLT">CLT</option>
                <option value="PJ">PJ</option>
              </Select>
            </Field>
            <Field label="Status" required>
              <Select value={form.status} onChange={e => set('status', e.target.value)} required>
                <option value="ATIVO">Ativo</option>
                <option value="FERIAS">Férias</option>
                <option value="AFASTADO">Afastado</option>
                <option value="DEMITIDO">Demitido</option>
              </Select>
            </Field>
            <Field label="Data de Admissão" required>
              <Input type="date" value={form.dataAdmissao} onChange={e => set('dataAdmissao', e.target.value)} required />
            </Field>
            <Field label="Data de Demissão">
              <Input type="date" value={form.dataDemissao} onChange={e => set('dataDemissao', e.target.value)} />
            </Field>
          </FormGrid>
          <SubmitRow onCancel={closeModal} loading={mutation.isPending} />
        </form>
      </Modal>
    </div>
  );
}
```

---

## 8. Testes

### `FuncionarioServiceTest.java`
```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.enums.StatusFuncionario;
import br.com.erplocacao.domain.repository.CargoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.dto.request.FuncionarioRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.time.LocalDate;
import java.util.Optional;
import java.util.UUID;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class FuncionarioServiceTest {

    @Mock
    private FuncionarioRepository funcionarioRepository;

    @Mock
    private CargoRepository cargoRepository;

    @InjectMocks
    private FuncionarioService service;

    private FuncionarioRequest reqValido(UUID cargoId) {
        return new FuncionarioRequest(cargoId, "João Silva", "12345678901", null, "F001",
                LocalDate.of(2024, 1, 10), null, StatusFuncionario.ATIVO, Regime.CLT);
    }

    @Test
    void criar_comDadosValidos_deveSalvarFuncionario() {
        UUID cargoId = UUID.randomUUID();
        Cargo cargo = Cargo.builder().nome("Operador").regime(Regime.CLT).build();
        Funcionario salvo = Funcionario.builder().nomeCompleto("João Silva").cpf("12345678901").build();

        when(funcionarioRepository.findByCpf("12345678901")).thenReturn(Optional.empty());
        when(funcionarioRepository.findByMatricula("F001")).thenReturn(Optional.empty());
        when(cargoRepository.findById(cargoId)).thenReturn(Optional.of(cargo));
        when(funcionarioRepository.save(any())).thenReturn(salvo);

        Funcionario resultado = service.criar(reqValido(cargoId));

        assertThat(resultado.getNomeCompleto()).isEqualTo("João Silva");
        verify(funcionarioRepository).save(any(Funcionario.class));
    }

    @Test
    void criar_quandoCpfDuplicado_deveLancarBusinessException() {
        UUID cargoId = UUID.randomUUID();
        when(funcionarioRepository.findByCpf("12345678901"))
                .thenReturn(Optional.of(Funcionario.builder().build()));

        assertThatThrownBy(() -> service.criar(reqValido(cargoId)))
                .isInstanceOf(BusinessException.class)
                .hasMessageContaining("CPF");

        verify(funcionarioRepository, never()).save(any());
    }

    @Test
    void criar_quandoMatriculaDuplicada_deveLancarBusinessException() {
        UUID cargoId = UUID.randomUUID();
        when(funcionarioRepository.findByCpf("12345678901")).thenReturn(Optional.empty());
        when(funcionarioRepository.findByMatricula("F001"))
                .thenReturn(Optional.of(Funcionario.builder().build()));

        assertThatThrownBy(() -> service.criar(reqValido(cargoId)))
                .isInstanceOf(BusinessException.class)
                .hasMessageContaining("Matrícula");

        verify(funcionarioRepository, never()).save(any());
    }

    @Test
    void criar_quandoCargoNaoEncontrado_deveLancarResourceNotFoundException() {
        UUID cargoId = UUID.randomUUID();
        when(funcionarioRepository.findByCpf("12345678901")).thenReturn(Optional.empty());
        when(funcionarioRepository.findByMatricula("F001")).thenReturn(Optional.empty());
        when(cargoRepository.findById(cargoId)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.criar(reqValido(cargoId)))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessageContaining("Cargo");
    }

    @Test
    void deletar_deveMudarStatusParaDemitido() {
        UUID id = UUID.randomUUID();
        Funcionario f = Funcionario.builder().nomeCompleto("Maria").status(StatusFuncionario.ATIVO).build();
        when(funcionarioRepository.findById(id)).thenReturn(Optional.of(f));

        service.deletar(id);

        ArgumentCaptor<Funcionario> captor = ArgumentCaptor.forClass(Funcionario.class);
        verify(funcionarioRepository).save(captor.capture());
        assertThat(captor.getValue().getStatus()).isEqualTo(StatusFuncionario.DEMITIDO);
    }

    @Test
    void buscarPorId_quandoNaoEncontrado_deveLancarResourceNotFoundException() {
        UUID id = UUID.randomUUID();
        when(funcionarioRepository.findById(id)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.buscarPorId(id))
                .isInstanceOf(ResourceNotFoundException.class);
    }
}
```

---

## 9. Arquivos a criar

```
backend/src/main/java/br/com/erplocacao/domain/enums/Regime.java
backend/src/main/java/br/com/erplocacao/domain/enums/StatusFuncionario.java
backend/src/main/java/br/com/erplocacao/domain/enums/TipoHH.java
backend/src/main/java/br/com/erplocacao/domain/entity/Funcionario.java
backend/src/main/java/br/com/erplocacao/domain/entity/HabilitacaoEquipamento.java
backend/src/main/java/br/com/erplocacao/domain/repository/FuncionarioRepository.java
backend/src/main/java/br/com/erplocacao/service/FuncionarioService.java
backend/src/main/java/br/com/erplocacao/service/CustoFuncionarioService.java
backend/src/main/java/br/com/erplocacao/service/FuncionarioPdfService.java
backend/src/main/java/br/com/erplocacao/controller/FuncionarioController.java
backend/src/main/java/br/com/erplocacao/dto/request/FuncionarioRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/FuncionarioResponse.java
backend/src/main/java/br/com/erplocacao/dto/response/CustoFuncionarioResponse.java
frontend/src/pages/funcionarios/FuncionariosPage.tsx
backend/src/test/java/br/com/erplocacao/service/FuncionarioServiceTest.java
```
