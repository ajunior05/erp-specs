# 08 — Ponto de Funcionário

Módulo de registro de ponto (horas trabalhadas) de funcionários. Suporta horas normais e três tipos de hora extra. A obra é opcional (nullable). Tem duas abas: Registros e Resumo por Funcionário.

---

## Entidade — `PontoFuncionario`

```java
package br.com.erplocacao.domain.entity;

import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalTime;

@Entity
@Table(name = "ponto_funcionario")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class PontoFuncionario extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "funcionario_id", nullable = false)
    private Funcionario funcionario;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "obra_cliente_id")
    private ObraCliente obraCliente;           // nullable — funcionário pode não estar em obra

    @Column(nullable = false)
    private LocalDate data;

    private LocalTime horaEntrada;
    private LocalTime horaSaida;

    @Column(precision = 5, scale = 2)
    private BigDecimal horasNormais;

    @Column(name = "horas_extras_50", precision = 5, scale = 2)
    private BigDecimal horasExtras50;

    @Column(name = "horas_extras_70", precision = 5, scale = 2)
    private BigDecimal horasExtras70;

    @Column(name = "horas_extras_100", precision = 5, scale = 2)
    private BigDecimal horasExtras100;

    private String justificativa;
}
```

---

## Migration SQL

```sql
CREATE TABLE ponto_funcionario (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    funcionario_id      UUID NOT NULL REFERENCES funcionario(id),
    obra_cliente_id     UUID REFERENCES obra_cliente(id),
    data                DATE NOT NULL,
    hora_entrada        TIME,
    hora_saida          TIME,
    horas_normais       NUMERIC(5,2),
    horas_extras_50     NUMERIC(5,2),
    horas_extras_70     NUMERIC(5,2),
    horas_extras_100    NUMERIC(5,2),
    justificativa       TEXT,
    created_at          TIMESTAMP NOT NULL DEFAULT now(),
    updated_at          TIMESTAMP NOT NULL DEFAULT now()
);

CREATE INDEX idx_ponto_funcionario ON ponto_funcionario(funcionario_id);
CREATE INDEX idx_ponto_data ON ponto_funcionario(data);
```

---

## Enum — `TipoHH`

```java
package br.com.erplocacao.domain.enums;

public enum TipoHH {
    NORMAL, EXTRA50, EXTRA70, EXTRA100
}
```

---

## Repository — `PontoFuncionarioRepository`

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.PontoFuncionario;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

import java.time.LocalDate;
import java.util.UUID;

public interface PontoFuncionarioRepository extends JpaRepository<PontoFuncionario, UUID> {
    Page<PontoFuncionario> findByFuncionarioId(UUID funcionarioId, Pageable pageable);
    Page<PontoFuncionario> findByDataBetween(LocalDate inicio, LocalDate fim, Pageable pageable);
    Page<PontoFuncionario> findByFuncionarioIdAndDataBetween(UUID funcionarioId, LocalDate inicio, LocalDate fim, Pageable pageable);
}
```

---

## DTOs

### `PontoFuncionarioRequest`
```java
package br.com.erplocacao.dto.request;

import jakarta.validation.constraints.NotNull;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.UUID;

public record PontoFuncionarioRequest(
        @NotNull UUID funcionarioId,
        UUID obraClienteId,           // nullable
        @NotNull LocalDate data,
        LocalTime horaEntrada,
        LocalTime horaSaida,
        BigDecimal horasNormais,
        BigDecimal horasExtras50,
        BigDecimal horasExtras70,
        BigDecimal horasExtras100,
        String justificativa
) {}
```

### `PontoFuncionarioResponse`
```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.PontoFuncionario;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalTime;
import java.util.UUID;

public record PontoFuncionarioResponse(
        UUID id,
        UUID funcionarioId,
        String funcionarioNome,
        UUID obraClienteId,
        String obraClienteNome,
        LocalDate data,
        LocalTime horaEntrada,
        LocalTime horaSaida,
        BigDecimal horasNormais,
        BigDecimal horasExtras50,
        BigDecimal horasExtras70,
        BigDecimal horasExtras100,
        String justificativa
) {
    public static PontoFuncionarioResponse from(PontoFuncionario p) {
        return new PontoFuncionarioResponse(
                p.getId(),
                p.getFuncionario().getId(),
                p.getFuncionario().getNomeCompleto(),
                p.getObraCliente() != null ? p.getObraCliente().getId() : null,
                p.getObraCliente() != null ? p.getObraCliente().getNome() : null,
                p.getData(),
                p.getHoraEntrada(),
                p.getHoraSaida(),
                p.getHorasNormais(),
                p.getHorasExtras50(),
                p.getHorasExtras70(),
                p.getHorasExtras100(),
                p.getJustificativa());
    }
}
```

---

## Service — `PontoFuncionarioService`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.entity.PontoFuncionario;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.domain.repository.PontoFuncionarioRepository;
import br.com.erplocacao.dto.request.PontoFuncionarioRequest;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.text.Normalizer;
import java.time.LocalDate;
import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class PontoFuncionarioService {

    private final PontoFuncionarioRepository pontoRepository;
    private final FuncionarioRepository funcionarioRepository;
    private final ObraClienteRepository obraClienteRepository;

    public Page<PontoFuncionario> listar(Pageable pageable) {
        return pontoRepository.findAll(pageable);
    }

    public Page<PontoFuncionario> listarFiltrado(UUID funcionarioId, LocalDate inicio, LocalDate fim, Pageable pageable) {
        if (funcionarioId != null && inicio != null && fim != null)
            return pontoRepository.findByFuncionarioIdAndDataBetween(funcionarioId, inicio, fim, pageable);
        if (funcionarioId != null)
            return pontoRepository.findByFuncionarioId(funcionarioId, pageable);
        if (inicio != null && fim != null)
            return pontoRepository.findByDataBetween(inicio, fim, pageable);
        return pontoRepository.findAll(pageable);
    }

    public List<PontoFuncionario> listarParaPdf(String funcionario, LocalDate inicio, LocalDate fim) {
        List<PontoFuncionario> base;
        if (inicio != null && fim != null)
            base = pontoRepository.findByDataBetween(inicio, fim, Pageable.unpaged()).getContent();
        else
            base = pontoRepository.findAll();

        String funcN = normalizar(funcionario);
        return funcN.isEmpty() ? base : base.stream()
                .filter(p -> normalizar(p.getFuncionario().getNomeCompleto()).contains(funcN))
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

    public Page<PontoFuncionario> listarPorFuncionario(UUID funcionarioId, Pageable pageable) {
        return pontoRepository.findByFuncionarioId(funcionarioId, pageable);
    }

    public PontoFuncionario buscarPorId(UUID id) {
        return pontoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Ponto não encontrado: " + id));
    }

    @Transactional
    public PontoFuncionario registrar(PontoFuncionarioRequest req) {
        Funcionario funcionario = funcionarioRepository.findById(req.funcionarioId())
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + req.funcionarioId()));

        ObraCliente obra = null;
        if (req.obraClienteId() != null) {
            obra = obraClienteRepository.findById(req.obraClienteId())
                    .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + req.obraClienteId()));
        }

        PontoFuncionario ponto = PontoFuncionario.builder()
                .funcionario(funcionario)
                .obraCliente(obra)
                .data(req.data())
                .horaEntrada(req.horaEntrada())
                .horaSaida(req.horaSaida())
                .horasNormais(req.horasNormais())
                .horasExtras50(req.horasExtras50())
                .horasExtras70(req.horasExtras70())
                .horasExtras100(req.horasExtras100())
                .justificativa(req.justificativa())
                .build();

        return pontoRepository.save(ponto);
    }

    @Transactional
    public PontoFuncionario atualizar(UUID id, PontoFuncionarioRequest req) {
        PontoFuncionario ponto = buscarPorId(id);

        Funcionario funcionario = funcionarioRepository.findById(req.funcionarioId())
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + req.funcionarioId()));

        ObraCliente obra = null;
        if (req.obraClienteId() != null) {
            obra = obraClienteRepository.findById(req.obraClienteId())
                    .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + req.obraClienteId()));
        }

        ponto.setFuncionario(funcionario);
        ponto.setObraCliente(obra);
        ponto.setData(req.data());
        ponto.setHoraEntrada(req.horaEntrada());
        ponto.setHoraSaida(req.horaSaida());
        ponto.setHorasNormais(req.horasNormais());
        ponto.setHorasExtras50(req.horasExtras50());
        ponto.setHorasExtras70(req.horasExtras70());
        ponto.setHorasExtras100(req.horasExtras100());
        ponto.setJustificativa(req.justificativa());

        return pontoRepository.save(ponto);
    }

    @Transactional
    public void deletar(UUID id) {
        pontoRepository.delete(buscarPorId(id));
    }
}
```

---

## Controller — `PontoFuncionarioController`

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.PontoFuncionarioRequest;
import br.com.erplocacao.dto.response.PontoFuncionarioResponse;
import br.com.erplocacao.service.PontoFuncionarioService;
import br.com.erplocacao.service.PontoPdfService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.io.IOException;
import java.time.LocalDate;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/pontos")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
public class PontoFuncionarioController {

    private final PontoFuncionarioService pontoService;
    private final PontoPdfService pontoPdfService;

    @GetMapping
    public Page<PontoFuncionarioResponse> listar(
            @RequestParam(required = false) UUID funcionarioId,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim,
            Pageable pageable) {
        return pontoService.listarFiltrado(funcionarioId, inicio, fim, pageable)
                .map(PontoFuncionarioResponse::from);
    }

    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String funcionario,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) throws IOException {
        var lista = pontoService.listarParaPdf(funcionario, inicio, fim);
        byte[] pdf = pontoPdfService.gerar(lista);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"ponto-funcionarios.pdf\"")
                .body(pdf);
    }

    @GetMapping("/funcionario/{funcionarioId}")
    public Page<PontoFuncionarioResponse> listarPorFuncionario(@PathVariable UUID funcionarioId, Pageable pageable) {
        return pontoService.listarPorFuncionario(funcionarioId, pageable).map(PontoFuncionarioResponse::from);
    }

    @GetMapping("/{id}")
    public PontoFuncionarioResponse buscar(@PathVariable UUID id) {
        return PontoFuncionarioResponse.from(pontoService.buscarPorId(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public PontoFuncionarioResponse registrar(@Valid @RequestBody PontoFuncionarioRequest req) {
        return PontoFuncionarioResponse.from(pontoService.registrar(req));
    }

    @PutMapping("/{id}")
    public PontoFuncionarioResponse atualizar(@PathVariable UUID id, @Valid @RequestBody PontoFuncionarioRequest req) {
        return PontoFuncionarioResponse.from(pontoService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        pontoService.deletar(id);
    }
}
```

---

## PDF Service — `PontoPdfService`

A4 landscape, 9 colunas: Data | Funcionário | Obra | Entrada | Saída | H.Normais | Ext 50% | Ext 70% | Ext 100%

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.PontoFuncionario;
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
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.format.DateTimeFormatter;
import java.util.List;
import java.util.Locale;

@Service
public class PontoPdfService {

    private static final Color HEADER_BG = new Color(30, 58, 138);
    private static final Color ROW_ALT   = new Color(241, 245, 249);
    private static final DateTimeFormatter BR   = DateTimeFormatter.ofPattern("dd/MM/yyyy");
    private static final DateTimeFormatter TIME = DateTimeFormatter.ofPattern("HH:mm");

    public byte[] gerar(List<PontoFuncionario> pontos) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 25, 25, 40, 25);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, HEADER_BG);
            com.lowagie.text.Font subFont =
                    FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph("Relatório de Ponto de Funcionários", titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            Paragraph sub = new Paragraph(
                    "Gerado em: " + LocalDate.now().format(BR) +
                    "   |   Total: " + pontos.size() + " registro(s)", subFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            PdfPTable t = new PdfPTable(9);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{9, 24, 18, 7, 7, 9, 9, 9, 9});

            addHeader(t, "Data", "Funcionário", "Obra", "Entrada", "Saída",
                    "H.Normais", "Ext 50%", "Ext 70%", "Ext 100%");

            for (int i = 0; i < pontos.size(); i++) {
                PontoFuncionario p = pontos.get(i);
                boolean alt = i % 2 == 1;
                addCell(t, p.getData() != null ? p.getData().format(BR) : "—",                        Element.ALIGN_CENTER, alt, false);
                addCell(t, p.getFuncionario().getNomeCompleto(),                                        Element.ALIGN_LEFT,   alt, false);
                addCell(t, p.getObraCliente() != null ? p.getObraCliente().getNome() : "—",            Element.ALIGN_LEFT,   alt, false);
                addCell(t, fmt(p.getHoraEntrada()),                                                     Element.ALIGN_CENTER, alt, false);
                addCell(t, fmt(p.getHoraSaida()),                                                       Element.ALIGN_CENTER, alt, false);
                addCell(t, fmtH(p.getHorasNormais()),                                                  Element.ALIGN_RIGHT,  alt, false);
                addCell(t, fmtH(p.getHorasExtras50()),                                                 Element.ALIGN_RIGHT,  alt, false);
                addCell(t, fmtH(p.getHorasExtras70()),                                                 Element.ALIGN_RIGHT,  alt, false);
                addCell(t, fmtH(p.getHorasExtras100()),                                                Element.ALIGN_RIGHT,  alt, false);
            }

            doc.add(t);
            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF de ponto", e);
        }
        return out.toByteArray();
    }

    private String fmt(LocalTime t) {
        return t != null ? t.format(TIME) : "—";
    }

    private String fmtH(BigDecimal v) {
        if (v == null || v.compareTo(BigDecimal.ZERO) == 0) return "—";
        return String.format(Locale.of("pt", "BR"), "%,.1fh", v);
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

---

## Frontend — `PontoPage.tsx`

Rota: `/ponto`

### Funcionalidades
- Carrega pontos com `GET /api/v1/pontos?inicio=&fim=&size=500&sort=data,desc` (recarrega ao mudar período)
- Filtro NFD por nome de funcionário (client-side)
- KPI cards: Registros, Funcionários distintos, Horas Normais totais, Horas Extras totais
- **2 tabs com sort state próprio** (`sortKeyReg`/`sortDirReg` e `sortKeyRes`/`sortDirRes`)
  - Tab "Registros": tabela com todos os campos, rodapé de totais
  - Tab "Resumo por Funcionário": agrupa client-side, coluna "Total Extras" = ext50 + ext70 + ext100
- Export PDF via `GET /api/v1/pontos/exportar/pdf?funcionario=&inicio=&fim=`
- Modal CRUD

### Estrutura de tipos

```ts
type Tab = 'registros' | 'resumo';
type ResumoRow = { nome: string; registros: number; normais: number; e50: number; e70: number; e100: number };
```

### Cálculo de KPIs (client-side)
```ts
const kpis = {
  total: filtrados.length,
  normais: sum(filtrados, 'horasNormais'),
  extras: sum(filtrados, 'horasExtras50') + sum(filtrados, 'horasExtras70') + sum(filtrados, 'horasExtras100'),
  funcionarios: new Set(filtrados.map(p => p.funcionarioId)).size,
};
```

### Construção do Resumo (client-side)
```ts
const resumoBase = useMemo(() => {
  const map = new Map<string, ResumoRow>();
  for (const p of filtrados) {
    const cur = map.get(p.funcionarioId) ?? { nome: p.funcionarioNome, registros: 0, normais: 0, e50: 0, e70: 0, e100: 0 };
    cur.registros++;
    cur.normais += p.horasNormais ?? 0;
    cur.e50 += p.horasExtras50 ?? 0;
    cur.e70 += p.horasExtras70 ?? 0;
    cur.e100 += p.horasExtras100 ?? 0;
    map.set(p.funcionarioId, cur);
  }
  return [...map.values()];
}, [pontos]);
```

### Sort de Resumo — coluna especial "totalExtras"
```ts
if (sortKeyRes === 'totalExtras') {
  av = String(a.e50 + a.e70 + a.e100);
  bv = String(b.e50 + b.e70 + b.e100);
}
```

Colunas da tab Resumo: Funcionário | Dias | H. Normais | Ext 50% | Ext 70% | Ext 100% | Total Extras

---

## Regras de Negócio

### Obra nullable
- `obraClienteId` no request pode ser null/omitido
- Service: se `req.obraClienteId() != null`, busca e valida; caso contrário `obra = null`
- `PontoFuncionario.obraCliente` pode ser null

### Filtro para PDF (NFD)
- `listarParaPdf(funcionario, inicio, fim)`:
  - Se período informado: usa `findByDataBetween(..., Pageable.unpaged())`
  - Senão: `findAll()`
  - Depois filtra pelo nome do funcionário via `normalizar()`

### Tipos de hora extra
- `horasExtras50` = 50% de adicional (mais comum)
- `horasExtras70` = 70% de adicional
- `horasExtras100` = 100% de adicional (domingos/feriados)
- Enum `TipoHH`: `NORMAL, EXTRA50, EXTRA70, EXTRA100` (usado em relatórios, não na entidade diretamente)

---

## Testes — `PontoFuncionarioServiceTest`

Casos cobertos:
1. `registrar_comObraValida_deveSalvarPontoComObra`
2. `registrar_semObraClienteId_deveSalvarSemObra` (nunca chama obraClienteRepository)
3. `registrar_quandoFuncionarioNaoEncontrado_deveLancarResourceNotFoundException`
4. `registrar_quandoObraNaoEncontrada_deveLancarResourceNotFoundException`
5. `buscarPorId_quandoNaoEncontrado_deveLancarResourceNotFoundException`
6. `atualizar_deveAtualizarCampos`
7. `deletar_deveRemoverPonto`
8. `listarParaPdf_comFiltroNFD_deveRetornarApenasMatches` (ex: "joao avila" encontra "João Ávila")
9. `listarParaPdf_comPeriodo_deveUsarFindByDataBetween`

---

## Arquivos a criar

```
backend/src/main/java/br/com/erplocacao/domain/entity/PontoFuncionario.java
backend/src/main/java/br/com/erplocacao/domain/enums/TipoHH.java
backend/src/main/java/br/com/erplocacao/domain/repository/PontoFuncionarioRepository.java
backend/src/main/java/br/com/erplocacao/dto/request/PontoFuncionarioRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/PontoFuncionarioResponse.java
backend/src/main/java/br/com/erplocacao/service/PontoFuncionarioService.java
backend/src/main/java/br/com/erplocacao/service/PontoPdfService.java
backend/src/main/java/br/com/erplocacao/controller/PontoFuncionarioController.java
backend/src/test/java/br/com/erplocacao/service/PontoFuncionarioServiceTest.java
backend/src/main/resources/db/migration/V9__create_ponto_funcionario.sql
frontend/src/pages/ponto/PontoPage.tsx
```
