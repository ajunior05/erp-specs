# Módulo ContratoLocacao — spec completa para recriação do zero

Cobre a entidade `ContratoLocacao`, os enums `StatusContrato`, `TipoLocacao` e `ModalidadeLocacao`,
repositório (com JPQL para alertas de vencimento), serviço (validação de datas, sincronização de
status, encerramento), scheduler de vencimento (`ContratoVencimentoScheduler`), serviço de PDF
(OpenPDF, A4 paisagem, 8 colunas), controller com endpoints `GET /vencendo`, `POST /{id}/encerrar`
e `GET /exportar/pdf`, todos os DTOs e a página React `LocacoesPage.tsx`.

---

## 1. Enums

### `StatusContrato.java`
```java
package br.com.erplocacao.domain.enums;

public enum StatusContrato {
    ATIVO, ENCERRADO, SUSPENSO, VENCENDO
}
```

### `TipoLocacao.java`
```java
package br.com.erplocacao.domain.enums;

public enum TipoLocacao {
    E_O_D,  // Equipamento + Operador + Diesel
    E_D     // Equipamento + Diesel
}
```

### `ModalidadeLocacao.java`
```java
package br.com.erplocacao.domain.enums;

public enum ModalidadeLocacao {
    MENSAL, DIARIA, HORA
}
```

---

## 2. Entidade

### `ContratoLocacao.java`
```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.ModalidadeLocacao;
import br.com.erplocacao.domain.enums.StatusContrato;
import br.com.erplocacao.domain.enums.TipoLocacao;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
@Table(name = "contrato_locacao")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class ContratoLocacao extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "equipamento_id", nullable = false)
    private Equipamento equipamento;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "obra_cliente_id", nullable = false)
    private ObraCliente obraCliente;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "funcionario_id")
    private Funcionario operador;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TipoLocacao tipoLocacao;

    @Column(nullable = false)
    private LocalDate dataInicio;

    @Column(nullable = false)
    private LocalDate dataFim;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal valorMensal;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private ModalidadeLocacao modalidade;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private StatusContrato status;
}
```

**Observações:**
- `operador` é nullable — contratos do tipo `E_D` (Equipamento+Diesel) não têm operador.
- Ao criar um contrato com `status=ATIVO`, o equipamento deve ser marcado como `LOCADO`.
- Ao encerrar um contrato, o equipamento volta para `DISPONIVEL`.
- Não há soft delete: contratos são encerrados via `status=ENCERRADO` ou através do endpoint `POST /{id}/encerrar`.

---

## 3. Repository

### `ContratoLocacaoRepository.java`
```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.ContratoLocacao;
import br.com.erplocacao.domain.enums.StatusContrato;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import java.util.UUID;

public interface ContratoLocacaoRepository extends JpaRepository<ContratoLocacao, UUID> {
    List<ContratoLocacao> findByStatus(StatusContrato status);

    List<ContratoLocacao> findByStatusAndDataFimLessThanEqual(StatusContrato status, LocalDate dataFim);
    List<ContratoLocacao> findByStatusAndDataFimGreaterThan(StatusContrato status, LocalDate dataFim);

    // Contratos em alerta: já marcados como VENCENDO ou ATIVO prestes a vencer
    @Query("""
            SELECT c FROM ContratoLocacao c
            WHERE c.status = 'VENCENDO'
               OR (c.status = 'ATIVO' AND c.dataFim <= :limite)
            ORDER BY c.dataFim ASC
            """)
    List<ContratoLocacao> findContratosAlertaVencimento(@Param("limite") LocalDate limite);

    @Query("""
            SELECT COUNT(c) FROM ContratoLocacao c
            WHERE c.status = 'VENCENDO'
               OR (c.status = 'ATIVO' AND c.dataFim <= :limite)
            """)
    long countContratosAlertaVencimento(@Param("limite") LocalDate limite);

    @Query("SELECT c FROM ContratoLocacao c WHERE c.status = 'ATIVO' AND c.dataFim <= :limite")
    List<ContratoLocacao> findContratosVencendo(@Param("limite") LocalDate limite);

    @Query("SELECT SUM(c.valorMensal) FROM ContratoLocacao c WHERE c.status = 'ATIVO'")
    java.math.BigDecimal sumReceitaMensalAtiva();

    @Query("""
            SELECT c.obraCliente.id, COUNT(c), COALESCE(SUM(c.valorMensal), 0)
            FROM ContratoLocacao c
            WHERE c.status IN :statuses
            GROUP BY c.obraCliente.id
            """)
    List<Object[]> countAndSumByObra(@Param("statuses") List<StatusContrato> statuses);

    long countByStatus(StatusContrato status);
}
```

**Queries customizadas:**
- `findContratosAlertaVencimento(limite)`: retorna VENCENDO + ATIVO com `dataFim <= limite` (usado para o banner de alerta na UI).
- `countContratosAlertaVencimento(limite)`: contagem para o KPI do dashboard.
- `sumReceitaMensalAtiva()`: soma dos `valorMensal` de todos os contratos ATIVOS.
- `countAndSumByObra(statuses)`: agrupa por `obraCliente.id` para relatórios.

---

## 4. Services

### `ContratoLocacaoService.java`
```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ContratoLocacao;
import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.enums.StatusContrato;
import br.com.erplocacao.domain.enums.StatusEquipamento;
import br.com.erplocacao.domain.repository.ContratoLocacaoRepository;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.dto.request.ContratoLocacaoRequest;
import br.com.erplocacao.exception.BusinessException;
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
public class ContratoLocacaoService {

    private final ContratoLocacaoRepository contratoRepository;
    private final EquipamentoRepository equipamentoRepository;
    private final ObraClienteRepository obraClienteRepository;
    private final FuncionarioRepository funcionarioRepository;

    public Page<ContratoLocacao> listar(Pageable pageable) {
        return contratoRepository.findAll(pageable);
    }

    public List<ContratoLocacao> listarTodos() {
        return contratoRepository.findAll();
    }

    public List<ContratoLocacao> listarFiltrados(String equipamento, String obra, LocalDate inicio, LocalDate fim) {
        String equipN = normalizar(equipamento);
        String obraN  = normalizar(obra);
        return listarTodos().stream()
                .filter(c -> equipN.isEmpty() || normalizar(c.getEquipamento().getCodigo()).contains(equipN))
                .filter(c -> obraN.isEmpty()  || normalizar(c.getObraCliente().getNome()).contains(obraN))
                .filter(c -> inicio == null   || !c.getDataFim().isBefore(inicio))
                .filter(c -> fim == null      || !c.getDataInicio().isAfter(fim))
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

    public List<ContratoLocacao> vencendo() {
        return contratoRepository.findContratosAlertaVencimento(LocalDate.now().plusDays(15));
    }

    @Transactional
    public void sincronizarStatusVencimento() {
        LocalDate limite = LocalDate.now().plusDays(15);

        // ATIVO + dataFim <= hoje+15 → VENCENDO
        List<ContratoLocacao> paraVencer =
                contratoRepository.findByStatusAndDataFimLessThanEqual(StatusContrato.ATIVO, limite);
        paraVencer.forEach(c -> c.setStatus(StatusContrato.VENCENDO));
        if (!paraVencer.isEmpty()) contratoRepository.saveAll(paraVencer);

        // VENCENDO + dataFim > hoje+15 → ATIVO (contrato prorrogado)
        List<ContratoLocacao> paraReativar =
                contratoRepository.findByStatusAndDataFimGreaterThan(StatusContrato.VENCENDO, limite);
        paraReativar.forEach(c -> c.setStatus(StatusContrato.ATIVO));
        if (!paraReativar.isEmpty()) contratoRepository.saveAll(paraReativar);
    }

    public ContratoLocacao buscarPorId(UUID id) {
        return contratoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Contrato não encontrado: " + id));
    }

    @Transactional
    public ContratoLocacao criar(ContratoLocacaoRequest req) {
        if (req.dataFim().isBefore(req.dataInicio())) {
            throw new BusinessException("Data fim deve ser posterior à data início");
        }

        Equipamento equipamento = equipamentoRepository.findById(req.equipamentoId())
                .orElseThrow(() -> new ResourceNotFoundException("Equipamento não encontrado: " + req.equipamentoId()));

        ObraCliente obra = obraClienteRepository.findById(req.obraClienteId())
                .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + req.obraClienteId()));

        Funcionario operador = null;
        if (req.operadorId() != null) {
            operador = funcionarioRepository.findById(req.operadorId())
                    .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + req.operadorId()));
        }

        ContratoLocacao contrato = ContratoLocacao.builder()
                .equipamento(equipamento)
                .obraCliente(obra)
                .operador(operador)
                .tipoLocacao(req.tipoLocacao())
                .dataInicio(req.dataInicio())
                .dataFim(req.dataFim())
                .valorMensal(req.valorMensal())
                .modalidade(req.modalidade())
                .status(req.status())
                .build();

        if (req.status() == StatusContrato.ATIVO) {
            equipamento.setStatus(StatusEquipamento.LOCADO);
            equipamentoRepository.save(equipamento);
        }

        return contratoRepository.save(contrato);
    }

    @Transactional
    public ContratoLocacao atualizar(UUID id, ContratoLocacaoRequest req) {
        if (req.dataFim().isBefore(req.dataInicio())) {
            throw new BusinessException("Data fim deve ser posterior à data início");
        }

        ContratoLocacao contrato = buscarPorId(id);

        Equipamento equipamento = equipamentoRepository.findById(req.equipamentoId())
                .orElseThrow(() -> new ResourceNotFoundException("Equipamento não encontrado: " + req.equipamentoId()));

        ObraCliente obra = obraClienteRepository.findById(req.obraClienteId())
                .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + req.obraClienteId()));

        Funcionario operador = null;
        if (req.operadorId() != null) {
            operador = funcionarioRepository.findById(req.operadorId())
                    .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + req.operadorId()));
        }

        // Se encerrado, libera o equipamento
        if (req.status() == StatusContrato.ENCERRADO && contrato.getStatus() == StatusContrato.ATIVO) {
            contrato.getEquipamento().setStatus(StatusEquipamento.DISPONIVEL);
            equipamentoRepository.save(contrato.getEquipamento());
        }

        contrato.setEquipamento(equipamento);
        contrato.setObraCliente(obra);
        contrato.setOperador(operador);
        contrato.setTipoLocacao(req.tipoLocacao());
        contrato.setDataInicio(req.dataInicio());
        contrato.setDataFim(req.dataFim());
        contrato.setValorMensal(req.valorMensal());
        contrato.setModalidade(req.modalidade());
        contrato.setStatus(req.status());

        return contratoRepository.save(contrato);
    }

    @Transactional
    public void encerrar(UUID id) {
        ContratoLocacao contrato = buscarPorId(id);
        contrato.setStatus(StatusContrato.ENCERRADO);
        contrato.getEquipamento().setStatus(StatusEquipamento.DISPONIVEL);
        equipamentoRepository.save(contrato.getEquipamento());
        contratoRepository.save(contrato);
    }
}
```

### `ContratoVencimentoScheduler.java`

Executa `sincronizarStatusVencimento()` automaticamente todos os dias às 6h e também na inicialização da aplicação.

```java
package br.com.erplocacao.service;

import lombok.RequiredArgsConstructor;
import org.springframework.boot.context.event.ApplicationReadyEvent;
import org.springframework.context.event.EventListener;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
@RequiredArgsConstructor
public class ContratoVencimentoScheduler {

    private final ContratoLocacaoService contratoService;

    // Roda todo dia às 6h da manhã
    @Scheduled(cron = "0 0 6 * * *")
    public void executar() {
        contratoService.sincronizarStatusVencimento();
    }

    // Sincroniza imediatamente na inicialização da aplicação
    @EventListener(ApplicationReadyEvent.class)
    public void executarNaInicializacao() {
        contratoService.sincronizarStatusVencimento();
    }
}
```

**Importante:** Para o `@Scheduled` funcionar, a classe `@SpringBootApplication` deve estar anotada com `@EnableScheduling`.

### `ContratoLocacaoPdfService.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ContratoLocacao;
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
import java.time.format.DateTimeFormatter;
import java.util.List;
import java.util.Locale;

@Service
public class ContratoLocacaoPdfService {

    private static final Color HEADER_BG = new Color(30, 58, 138);
    private static final Color ROW_ALT   = new Color(241, 245, 249);
    private static final DateTimeFormatter BR = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    public byte[] gerar(List<ContratoLocacao> contratos) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 30, 30, 40, 30);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, HEADER_BG);
            com.lowagie.text.Font subFont =
                    FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph("Relatório de Locações / Contratos", titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            Paragraph sub = new Paragraph(
                    "Gerado em: " + LocalDate.now().format(BR) +
                    "   |   Total: " + contratos.size() + " contrato(s)", subFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            PdfPTable t = new PdfPTable(8);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{9, 22, 18, 8, 10, 10, 14, 10});

            addHeader(t, "Equip.", "Obra / Cliente", "Operador", "Tipo", "Início", "Fim", "Valor Mensal", "Status");

            for (int i = 0; i < contratos.size(); i++) {
                ContratoLocacao c = contratos.get(i);
                boolean alt = i % 2 == 1;
                addCell(t, c.getEquipamento().getCodigo(),                                    Element.ALIGN_LEFT,   alt, false);
                addCell(t, c.getObraCliente().getNome(),                                       Element.ALIGN_LEFT,   alt, false);
                addCell(t, c.getOperador() != null ? c.getOperador().getNomeCompleto() : "—", Element.ALIGN_LEFT,   alt, false);
                addCell(t, c.getTipoLocacao() != null ? c.getTipoLocacao().name().replace("_", "+") : "", Element.ALIGN_CENTER, alt, false);
                addCell(t, c.getDataInicio() != null ? c.getDataInicio().format(BR) : "—",   Element.ALIGN_CENTER, alt, false);
                addCell(t, c.getDataFim() != null ? c.getDataFim().format(BR) : "—",         Element.ALIGN_CENTER, alt, false);
                addCell(t, brl(c.getValorMensal()),                                            Element.ALIGN_RIGHT,  alt, false);
                addCell(t, c.getStatus() != null ? c.getStatus().name() : "",                 Element.ALIGN_CENTER, alt, false);
            }

            doc.add(t);
            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF de contratos", e);
        }
        return out.toByteArray();
    }

    private String brl(BigDecimal v) {
        if (v == null) return "—";
        return String.format(Locale.of("pt", "BR"), "R$ %,.0f", v);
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

**Colunas do PDF (8 colunas, widths `{9, 22, 18, 8, 10, 10, 14, 10}`):**
| Col | Header | Align | Detalhe |
|-----|--------|-------|---------|
| 1 | Equip. | LEFT | `equipamento.codigo` |
| 2 | Obra / Cliente | LEFT | `obraCliente.nome` |
| 3 | Operador | LEFT | `operador.nomeCompleto` ou "—" |
| 4 | Tipo | CENTER | `tipoLocacao.name().replace("_", "+")` → `E+O+D` ou `E+D` |
| 5 | Início | CENTER | `dd/MM/yyyy` |
| 6 | Fim | CENTER | `dd/MM/yyyy` |
| 7 | Valor Mensal | RIGHT | `R$ %,.0f` pt-BR |
| 8 | Status | CENTER | `.name()` |

---

## 5. Controller

### `ContratoLocacaoController.java`
```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.ContratoLocacaoRequest;
import br.com.erplocacao.dto.response.ContratoLocacaoResponse;
import br.com.erplocacao.service.ContratoLocacaoPdfService;
import br.com.erplocacao.service.ContratoLocacaoService;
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
import java.util.List;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/contratos")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR', 'FINANCEIRO')")
public class ContratoLocacaoController {

    private final ContratoLocacaoService contratoService;
    private final ContratoLocacaoPdfService contratoPdfService;

    @GetMapping
    public Page<ContratoLocacaoResponse> listar(Pageable pageable) {
        return contratoService.listar(pageable).map(ContratoLocacaoResponse::from);
    }

    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String equipamento,
            @RequestParam(defaultValue = "") String obra,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) throws IOException {
        var lista = contratoService.listarFiltrados(equipamento, obra, inicio, fim);
        byte[] pdf = contratoPdfService.gerar(lista);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"contratos.pdf\"")
                .body(pdf);
    }

    @GetMapping("/vencendo")
    public List<ContratoLocacaoResponse> vencendo() {
        return contratoService.vencendo().stream().map(ContratoLocacaoResponse::from).toList();
    }

    @GetMapping("/{id}")
    public ContratoLocacaoResponse buscar(@PathVariable UUID id) {
        return ContratoLocacaoResponse.from(contratoService.buscarPorId(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    @PreAuthorize("hasRole('ADMIN')")
    public ContratoLocacaoResponse criar(@Valid @RequestBody ContratoLocacaoRequest req) {
        return ContratoLocacaoResponse.from(contratoService.criar(req));
    }

    @PutMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ContratoLocacaoResponse atualizar(@PathVariable UUID id, @Valid @RequestBody ContratoLocacaoRequest req) {
        return ContratoLocacaoResponse.from(contratoService.atualizar(id, req));
    }

    @PostMapping("/{id}/encerrar")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @PreAuthorize("hasRole('ADMIN')")
    public void encerrar(@PathVariable UUID id) {
        contratoService.encerrar(id);
    }
}
```

**Endpoints:**
| Método | Path | Role | Descrição |
|--------|------|------|-----------|
| GET | /api/v1/contratos | ADMIN, OPERADOR, FINANCEIRO | Listagem paginada |
| GET | /api/v1/contratos/exportar/pdf | ADMIN, OPERADOR, FINANCEIRO | PDF filtrado (equipamento, obra, inicio, fim) |
| GET | /api/v1/contratos/vencendo | ADMIN, OPERADOR, FINANCEIRO | Alerta de vencimento (≤15 dias) |
| GET | /api/v1/contratos/{id} | ADMIN, OPERADOR, FINANCEIRO | Busca por ID |
| POST | /api/v1/contratos | ADMIN | Criar |
| PUT | /api/v1/contratos/{id} | ADMIN | Atualizar |
| POST | /api/v1/contratos/{id}/encerrar | ADMIN | Encerrar + liberar equipamento |

---

## 6. DTOs

### `ContratoLocacaoRequest.java`
```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.ModalidadeLocacao;
import br.com.erplocacao.domain.enums.StatusContrato;
import br.com.erplocacao.domain.enums.TipoLocacao;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record ContratoLocacaoRequest(
        @NotNull UUID equipamentoId,
        @NotNull UUID obraClienteId,
        UUID operadorId,
        @NotNull TipoLocacao tipoLocacao,
        @NotNull LocalDate dataInicio,
        @NotNull LocalDate dataFim,
        @NotNull @Positive BigDecimal valorMensal,
        @NotNull ModalidadeLocacao modalidade,
        @NotNull StatusContrato status
) {}
```

### `ContratoLocacaoResponse.java`
```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.ContratoLocacao;
import br.com.erplocacao.domain.enums.ModalidadeLocacao;
import br.com.erplocacao.domain.enums.StatusContrato;
import br.com.erplocacao.domain.enums.TipoLocacao;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record ContratoLocacaoResponse(
        UUID id,
        UUID equipamentoId,
        String equipamentoCodigo,
        String equipamentoModelo,
        UUID obraClienteId,
        String obraClienteNome,
        UUID operadorId,
        String operadorNome,
        TipoLocacao tipoLocacao,
        LocalDate dataInicio,
        LocalDate dataFim,
        BigDecimal valorMensal,
        ModalidadeLocacao modalidade,
        StatusContrato status
) {
    public static ContratoLocacaoResponse from(ContratoLocacao c) {
        return new ContratoLocacaoResponse(
                c.getId(),
                c.getEquipamento().getId(),
                c.getEquipamento().getCodigo(),
                c.getEquipamento().getModelo(),
                c.getObraCliente().getId(),
                c.getObraCliente().getNome(),
                c.getOperador() != null ? c.getOperador().getId() : null,
                c.getOperador() != null ? c.getOperador().getNomeCompleto() : null,
                c.getTipoLocacao(),
                c.getDataInicio(),
                c.getDataFim(),
                c.getValorMensal(),
                c.getModalidade(),
                c.getStatus());
    }
}
```

---

## 7. Frontend

### `frontend/src/pages/locacoes/LocacoesPage.tsx`

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { ContratoLocacao, Equipamento, ObraCliente, Funcionario, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { AlertTriangle, CheckCircle, Clock, XCircle, Plus, Pencil, ChevronUp, ChevronDown, ChevronsUpDown, FileText } from 'lucide-react';

const STATUS_LABELS: Record<string, string> = {
  ATIVO: 'Ativo', ENCERRADO: 'Encerrado', SUSPENSO: 'Suspenso', VENCENDO: 'Vencendo',
};

const TIPO_LABELS: Record<string, { curto: string; longo: string }> = {
  E_O_D: { curto: 'E+O+D', longo: 'Equipamento + Operador + Diesel' },
  E_D:   { curto: 'E+D',   longo: 'Equipamento + Diesel'            },
};

function isVencido(status: string, dataFim: string) {
  return status === 'VENCENDO' && daysUntil(dataFim) <= 0;
}

function statusBadgeClass(status: string, dataFim: string) {
  if (status === 'ATIVO')     return 'bg-emerald-50 text-emerald-700';
  if (status === 'ENCERRADO') return 'bg-slate-100 text-slate-500';
  if (status === 'SUSPENSO')  return 'bg-yellow-50 text-yellow-700';
  if (status === 'VENCENDO')  return isVencido(status, dataFim)
    ? 'bg-red-50 text-red-600'
    : 'bg-yellow-50 text-yellow-700';
  return 'bg-slate-100 text-slate-500';
}

function statusIcon(status: string, _dataFim: string): React.ReactNode {
  if (status === 'ATIVO')     return <CheckCircle size={13} />;
  if (status === 'ENCERRADO') return <XCircle size={13} />;
  if (status === 'SUSPENSO')  return <Clock size={13} />;
  if (status === 'VENCENDO')  return <AlertTriangle size={13} />;
  return null;
}

function contratoLabel(status: string, dataFim: string) {
  if (isVencido(status, dataFim)) return 'Vencido';
  return STATUS_LABELS[status] ?? status;
}
function venceTexto(dataFim: string) {
  const d = daysUntil(dataFim);
  if (d <= 0) return `Vencido há ${Math.abs(d)}d (${formatDate(dataFim)})`;
  return `Vence em ${d}d (${formatDate(dataFim)})`;
}

function formatBRL(v: number) {
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);
}
function formatDate(d: string) {
  return new Date(d + 'T00:00:00').toLocaleDateString('pt-BR');
}
function daysUntil(d: string) {
  return Math.ceil((new Date(d + 'T00:00:00').getTime() - Date.now()) / 86400000);
}

function normalize(s: string): string {
  return (s ?? '')
    .normalize('NFD')
    .replace(/[̀-ͯ]/g, '')
    .replace(/[^a-zA-Z0-9\s]/g, '')
    .toLowerCase()
    .trim();
}

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

const empty = {
  equipamentoId: '', obraClienteId: '', operadorId: '', tipoLocacao: 'E_O_D',
  dataInicio: '', dataFim: '', valorMensal: '', modalidade: 'MENSAL', status: 'ATIVO',
};

export default function LocacoesPage() {
  const qc = useQueryClient();
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<ContratoLocacao | null>(null);
  const [form, setForm] = useState<typeof empty>({ ...empty });
  const [err, setErr] = useState('');
  const [sortKey, setSortKey] = useState('dataFim');
  const [sortDir, setSortDir] = useState<SortDir>('asc');

  const [filtroEquip, setFiltroEquip] = useState('');
  const [filtroObra, setFiltroObra] = useState('');
  const [filtroInicio, setFiltroInicio] = useState('');
  const [filtroFim, setFiltroFim] = useState('');
  const [exporting, setExporting] = useState(false);

  const { data, isLoading } = useQuery<Page<ContratoLocacao>>({
    queryKey: ['contratos'],
    queryFn: () => api.get('/api/v1/contratos?size=200&sort=dataFim,asc').then(r => r.data),
  });

  const { data: vencendo } = useQuery<ContratoLocacao[]>({
    queryKey: ['contratos-vencendo'],
    queryFn: () => api.get('/api/v1/contratos/vencendo').then(r => r.data),
  });

  const { data: equipamentos } = useQuery<Page<Equipamento>>({
    queryKey: ['equipamentos-select'],
    queryFn: () => api.get('/api/v1/equipamentos?size=100&sort=codigo').then(r => r.data),
  });

  const { data: obras } = useQuery<Page<ObraCliente>>({
    queryKey: ['obras-select'],
    queryFn: () => api.get('/api/v1/obras?size=100&sort=nome').then(r => r.data),
  });

  const { data: funcionarios } = useQuery<Page<Funcionario>>({
    queryKey: ['funcionarios-select'],
    queryFn: () => api.get('/api/v1/funcionarios?size=100&sort=nomeCompleto').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) =>
      editing
        ? api.put(`/api/v1/contratos/${editing.id}`, payload)
        : api.post('/api/v1/contratos', payload),
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: ['contratos'] });
      qc.invalidateQueries({ queryKey: ['contratos-vencendo'] });
      qc.invalidateQueries({ queryKey: ['dashboard-kpis'] });
      closeModal();
    },
    onError: (e: any) => setErr(e.response?.data?.message ?? 'Erro ao salvar'),
  });

  function openNew() { setEditing(null); setForm({ ...empty }); setErr(''); setModal(true); }

  function openEdit(c: ContratoLocacao) {
    setEditing(c);
    setForm({
      equipamentoId: c.equipamentoId, obraClienteId: c.obraClienteId,
      operadorId: c.operadorId ?? '', tipoLocacao: c.tipoLocacao,
      dataInicio: c.dataInicio, dataFim: c.dataFim,
      valorMensal: c.valorMensal.toString(), modalidade: c.modalidade, status: c.status,
    });
    setErr('');
    setModal(true);
  }

  function closeModal() { setModal(false); setEditing(null); }
  function set(k: keyof typeof empty, v: string) { setForm(f => ({ ...f, [k]: v })); }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    mutation.mutate({
      ...form,
      operadorId: form.operadorId || null,
      valorMensal: Number(form.valorMensal),
    });
  }

  async function exportarPdf() {
    setExporting(true);
    try {
      const params = new URLSearchParams({ equipamento: filtroEquip, obra: filtroObra });
      if (filtroInicio) params.set('inicio', filtroInicio);
      if (filtroFim)    params.set('fim', filtroFim);
      const res = await api.get(`/api/v1/contratos/exportar/pdf?${params}`, { responseType: 'blob' });
      const url = URL.createObjectURL(res.data);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'contratos.pdf';
      a.click();
      URL.revokeObjectURL(url);
    } finally {
      setExporting(false);
    }
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  const contratos = data?.content ?? [];

  // Filtro de período: dataFim >= inicio AND dataInicio <= fim (overlap de intervalo)
  const filtrados = useMemo(() => contratos
    .filter(c => filtroEquip === '' || normalize(c.equipamentoCodigo).includes(normalize(filtroEquip)))
    .filter(c => filtroObra === '' || normalize(c.obraClienteNome).includes(normalize(filtroObra)))
    .filter(c => filtroInicio === '' || c.dataFim >= filtroInicio)
    .filter(c => filtroFim === ''    || c.dataInicio <= filtroFim),
    [contratos, filtroEquip, filtroObra, filtroInicio, filtroFim]);

  const sorted = useMemo(() => {
    return [...filtrados].sort((a, b) => {
      const k = sortKey as keyof ContratoLocacao;
      const av = String(a[k] ?? '');
      const bv = String(b[k] ?? '');
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [filtrados, sortKey, sortDir]);

  const thL = (key: string, label: string) => (
    <th className="px-4 py-3 text-left cursor-pointer select-none hover:bg-slate-50"
        onClick={() => toggleSort(key)}>
      <span className="flex items-center gap-1">{label}<SortIcon col={key} sortKey={sortKey} dir={sortDir} /></span>
    </th>
  );
  const thR = (key: string, label: string) => (
    <th className="px-4 py-3 text-right cursor-pointer select-none hover:bg-slate-50"
        onClick={() => toggleSort(key)}>
      <span className="flex items-center justify-end gap-1">{label}<SortIcon col={key} sortKey={sortKey} dir={sortDir} /></span>
    </th>
  );

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-gray-900">Locações</h1>
          <p className="text-slate-500 text-sm mt-1">Contratos de locação de equipamentos</p>
        </div>
        <button onClick={openNew}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={16} /> Novo Contrato
        </button>
      </div>

      {/* Legenda de tipos */}
      <div className="flex flex-wrap items-center gap-3 text-xs text-slate-500">
        <span className="font-medium text-gray-600 uppercase tracking-wider">Tipo:</span>
        {Object.entries(TIPO_LABELS).map(([key, { curto, longo }]) => (
          <span key={key} className="flex items-center gap-1.5">
            <span className={`px-1.5 py-0.5 rounded font-medium ${key === 'E_O_D' ? 'bg-blue-50 text-blue-700' : 'bg-purple-50 text-purple-700'}`}>{curto}</span>
            <span>{longo}</span>
          </span>
        ))}
      </div>

      {/* Filtros */}
      <div className="bg-white rounded-xl p-4 border border-slate-200 shadow-sm">
        <div className="flex flex-wrap gap-4 items-end">
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Equipamento</label>
            <input
              value={filtroEquip}
              onChange={e => setFiltroEquip(e.target.value)}
              placeholder="Código do equipamento..."
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-44"
            />
          </div>
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Obra</label>
            <input
              value={filtroObra}
              onChange={e => setFiltroObra(e.target.value)}
              placeholder="Nome da obra..."
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-48"
            />
          </div>
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Período — Início</label>
            <input
              type="date"
              value={filtroInicio}
              onChange={e => setFiltroInicio(e.target.value)}
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-40"
            />
          </div>
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Período — Fim</label>
            <input
              type="date"
              value={filtroFim}
              onChange={e => setFiltroFim(e.target.value)}
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-40"
            />
          </div>
          <div className="ml-auto flex items-center">
            <button
              onClick={exportarPdf}
              disabled={exporting || sorted.length === 0}
              className="flex items-center gap-2 bg-red-600 hover:bg-red-500 disabled:opacity-60 text-white text-sm font-medium px-4 py-1.5 rounded-lg transition-colors"
            >
              <FileText size={15} />
              {exporting ? 'Gerando...' : 'Exportar PDF'}
            </button>
          </div>
        </div>
        {filtrados.length !== contratos.length && (
          <p className="text-xs text-slate-400 mt-2">
            Exibindo {filtrados.length} de {contratos.length} contrato(s)
          </p>
        )}
      </div>

      {vencendo && vencendo.length > 0 && (() => {
        const vencidos = vencendo.filter(c => daysUntil(c.dataFim) <= 0);
        const aVencer = vencendo.filter(c => daysUntil(c.dataFim) > 0);
        const titulo = vencidos.length > 0 && aVencer.length > 0
          ? `${vencidos.length} vencido(s), ${aVencer.length} vencendo nos próximos 15 dias`
          : vencidos.length > 0
          ? `${vencidos.length} contrato(s) vencido(s)`
          : `${aVencer.length} contrato(s) vencendo nos próximos 15 dias`;
        return (
          <div className="bg-red-50 border border-red-200 rounded-xl p-4">
            <div className="flex items-center gap-2 text-red-700 font-semibold mb-3">
              <AlertTriangle size={18} />
              {titulo}
            </div>
            <div className="space-y-2">
              {vencendo.map(c => (
                <div key={c.id} className="flex items-center justify-between text-sm text-red-600">
                  <span>{c.equipamentoCodigo} — {c.obraClienteNome}</span>
                  <span className="font-medium">{venceTexto(c.dataFim)}</span>
                </div>
              ))}
            </div>
          </div>
        );
      })()}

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
                  {thL('equipamentoCodigo', 'Equipamento')}
                  {thL('obraClienteNome', 'Obra')}
                  {thL('operadorNome', 'Operador')}
                  {thL('tipoLocacao', 'Tipo')}
                  {thL('dataInicio', 'Início')}
                  {thL('dataFim', 'Fim')}
                  {thR('valorMensal', 'Valor Mensal')}
                  {thL('status', 'Status')}
                  <th className="px-4 py-3" />
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {sorted.map(c => (
                  <tr key={c.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-4 py-3">
                      <div className="font-medium text-gray-900">{c.equipamentoCodigo}</div>
                      <div className="text-slate-500 text-xs">{c.equipamentoModelo}</div>
                    </td>
                    <td className="px-4 py-3 text-gray-600">{c.obraClienteNome}</td>
                    <td className="px-4 py-3 text-slate-500">{c.operadorNome ?? '—'}</td>
                    <td className="px-4 py-3">
                      <span className={`px-2 py-0.5 rounded text-xs font-medium ${c.tipoLocacao === 'E_O_D' ? 'bg-blue-50 text-blue-700' : 'bg-purple-50 text-purple-700'}`}>
                        {TIPO_LABELS[c.tipoLocacao]?.curto ?? c.tipoLocacao}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-slate-500">{formatDate(c.dataInicio)}</td>
                    <td className="px-4 py-3 text-slate-500">
                      <span className={daysUntil(c.dataFim) <= 15 && c.status === 'ATIVO' ? 'text-red-600 font-medium' : ''}>
                        {formatDate(c.dataFim)}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-right font-medium text-emerald-600">{formatBRL(c.valorMensal)}</td>
                    <td className="px-4 py-3">
                      <span className={`inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-xs font-medium ${statusBadgeClass(c.status, c.dataFim)}`}>
                        {statusIcon(c.status, c.dataFim)}{contratoLabel(c.status, c.dataFim)}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-right">
                      <button onClick={() => openEdit(c)} className="text-slate-500 hover:text-blue-600 transition-colors p-1">
                        <Pencil size={14} />
                      </button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
            {sorted.length === 0 && (
              <div className="text-center py-12 text-slate-500">Nenhum contrato encontrado</div>
            )}
          </div>
          <div className="px-4 py-3 border-t border-slate-200 text-slate-500 text-xs">
            {filtrados.length} contrato(s){filtrados.length !== contratos.length ? ` (de ${contratos.length} total)` : ''}
          </div>
        </div>
      )}

      <Modal open={modal} onClose={closeModal} title={editing ? 'Editar Contrato' : 'Novo Contrato'} size="xl">
        <form onSubmit={handleSubmit} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={2}>
            <Field label="Equipamento" required>
              <Select value={form.equipamentoId} onChange={e => set('equipamentoId', e.target.value)} required>
                <option value="">Selecione…</option>
                {equipamentos?.content.map(e => (
                  <option key={e.id} value={e.id}>{e.codigo} — {e.modelo} ({e.status})</option>
                ))}
              </Select>
            </Field>
            <Field label="Obra / Cliente" required>
              <Select value={form.obraClienteId} onChange={e => set('obraClienteId', e.target.value)} required>
                <option value="">Selecione…</option>
                {obras?.content.map(o => (
                  <option key={o.id} value={o.id}>{o.nome}</option>
                ))}
              </Select>
            </Field>
            <Field label="Tipo de Locação" required>
              <Select value={form.tipoLocacao} onChange={e => set('tipoLocacao', e.target.value)} required>
                <option value="E_O_D">E+O+D (Equip. + Oper. + Diesel)</option>
                <option value="E_D">E+D (Equip. + Diesel)</option>
              </Select>
            </Field>
            <Field label="Operador">
              <Select value={form.operadorId} onChange={e => set('operadorId', e.target.value)}>
                <option value="">Sem operador</option>
                {funcionarios?.content.filter(f => f.status === 'ATIVO').map(f => (
                  <option key={f.id} value={f.id}>{f.nomeCompleto}</option>
                ))}
              </Select>
            </Field>
            <Field label="Data de Início" required>
              <Input type="date" value={form.dataInicio} onChange={e => set('dataInicio', e.target.value)} required />
            </Field>
            <Field label="Data de Fim" required>
              <Input type="date" value={form.dataFim} onChange={e => set('dataFim', e.target.value)} required />
            </Field>
            <Field label="Valor Mensal (R$)" required>
              <Input type="number" value={form.valorMensal} onChange={e => set('valorMensal', e.target.value)}
                placeholder="30000" step="0.01" required />
            </Field>
            <Field label="Modalidade" required>
              <Select value={form.modalidade} onChange={e => set('modalidade', e.target.value)} required>
                <option value="MENSAL">Mensal</option>
                <option value="DIARIA">Diária</option>
                <option value="HORA">Por Hora</option>
              </Select>
            </Field>
            <Field label="Status" required>
              <Select value={form.status} onChange={e => set('status', e.target.value)} required>
                <option value="ATIVO">Ativo</option>
                <option value="SUSPENSO">Suspenso</option>
                <option value="ENCERRADO">Encerrado</option>
              </Select>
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

### `ContratoLocacaoServiceTest.java`
```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ContratoLocacao;
import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.enums.*;
import br.com.erplocacao.domain.repository.ContratoLocacaoRepository;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.dto.request.ContratoLocacaoRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class ContratoLocacaoServiceTest {

    @Mock private ContratoLocacaoRepository contratoRepository;
    @Mock private EquipamentoRepository equipamentoRepository;
    @Mock private ObraClienteRepository obraClienteRepository;
    @Mock private FuncionarioRepository funcionarioRepository;

    @InjectMocks
    private ContratoLocacaoService service;

    private Equipamento equipamento() {
        return Equipamento.builder().codigo("EQ-01").status(StatusEquipamento.DISPONIVEL).build();
    }

    private ObraCliente obra() {
        return ObraCliente.builder().nome("Obra A").status(StatusObra.ATIVA).build();
    }

    private ContratoLocacaoRequest reqValido(LocalDate inicio, LocalDate fim, StatusContrato status) {
        return new ContratoLocacaoRequest(UUID.randomUUID(), UUID.randomUUID(), null,
                TipoLocacao.E_O_D, inicio, fim, new BigDecimal("5000"), ModalidadeLocacao.MENSAL, status);
    }

    @Test
    void criar_quandoDataFimAntesDeInicio_deveLancarBusinessException() {
        ContratoLocacaoRequest req = reqValido(
                LocalDate.of(2024, 5, 10), LocalDate.of(2024, 5, 1), StatusContrato.ATIVO);

        assertThatThrownBy(() -> service.criar(req))
                .isInstanceOf(BusinessException.class)
                .hasMessageContaining("Data fim");
    }

    @Test
    void criar_quandoStatusAtivo_deveMarcarEquipamentoComoLocado() {
        UUID eqId = UUID.randomUUID();
        UUID obraId = UUID.randomUUID();
        Equipamento eq = equipamento();
        ObraCliente obra = obra();
        ContratoLocacaoRequest req = new ContratoLocacaoRequest(eqId, obraId, null,
                TipoLocacao.E_O_D, LocalDate.now(), LocalDate.now().plusMonths(3),
                new BigDecimal("5000"), ModalidadeLocacao.MENSAL, StatusContrato.ATIVO);

        when(equipamentoRepository.findById(eqId)).thenReturn(Optional.of(eq));
        when(obraClienteRepository.findById(obraId)).thenReturn(Optional.of(obra));
        when(contratoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        service.criar(req);

        ArgumentCaptor<Equipamento> eqCaptor = ArgumentCaptor.forClass(Equipamento.class);
        verify(equipamentoRepository).save(eqCaptor.capture());
        assertThat(eqCaptor.getValue().getStatus()).isEqualTo(StatusEquipamento.LOCADO);
    }

    @Test
    void criar_quandoStatusEncerrado_naoDeveAlterarStatusDoEquipamento() {
        UUID eqId = UUID.randomUUID();
        UUID obraId = UUID.randomUUID();
        Equipamento eq = equipamento();
        ObraCliente obra = obra();
        ContratoLocacaoRequest req = new ContratoLocacaoRequest(eqId, obraId, null,
                TipoLocacao.E_D, LocalDate.now(), LocalDate.now().plusMonths(1),
                new BigDecimal("3000"), ModalidadeLocacao.MENSAL, StatusContrato.ENCERRADO);

        when(equipamentoRepository.findById(eqId)).thenReturn(Optional.of(eq));
        when(obraClienteRepository.findById(obraId)).thenReturn(Optional.of(obra));
        when(contratoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        service.criar(req);

        verify(equipamentoRepository, never()).save(any());
        assertThat(eq.getStatus()).isEqualTo(StatusEquipamento.DISPONIVEL);
    }

    @Test
    void encerrar_deveSetarStatusEncerradoELiberarEquipamento() {
        UUID id = UUID.randomUUID();
        Equipamento eq = Equipamento.builder().codigo("EQ-01").status(StatusEquipamento.LOCADO).build();
        ContratoLocacao contrato = ContratoLocacao.builder()
                .equipamento(eq).status(StatusContrato.ATIVO)
                .obraCliente(obra()).tipoLocacao(TipoLocacao.E_O_D)
                .dataInicio(LocalDate.now().minusMonths(1)).dataFim(LocalDate.now().plusMonths(2))
                .valorMensal(new BigDecimal("5000")).modalidade(ModalidadeLocacao.MENSAL).build();

        when(contratoRepository.findById(id)).thenReturn(Optional.of(contrato));

        service.encerrar(id);

        assertThat(contrato.getStatus()).isEqualTo(StatusContrato.ENCERRADO);
        ArgumentCaptor<Equipamento> eqCaptor = ArgumentCaptor.forClass(Equipamento.class);
        verify(equipamentoRepository).save(eqCaptor.capture());
        assertThat(eqCaptor.getValue().getStatus()).isEqualTo(StatusEquipamento.DISPONIVEL);
    }

    @Test
    void sincronizarStatusVencimento_deveMarcarContratosComoVencendo() {
        Equipamento eq = equipamento();
        ContratoLocacao contrato = ContratoLocacao.builder()
                .equipamento(eq).status(StatusContrato.ATIVO)
                .obraCliente(obra()).tipoLocacao(TipoLocacao.E_D)
                .dataInicio(LocalDate.now().minusMonths(2))
                .dataFim(LocalDate.now().plusDays(5))
                .valorMensal(new BigDecimal("4000")).modalidade(ModalidadeLocacao.MENSAL).build();

        when(contratoRepository.findByStatusAndDataFimLessThanEqual(eq(StatusContrato.ATIVO), any()))
                .thenReturn(List.of(contrato));
        when(contratoRepository.findByStatusAndDataFimGreaterThan(eq(StatusContrato.VENCENDO), any()))
                .thenReturn(List.of());

        service.sincronizarStatusVencimento();

        assertThat(contrato.getStatus()).isEqualTo(StatusContrato.VENCENDO);
        verify(contratoRepository).saveAll(List.of(contrato));
    }

    @Test
    void sincronizarStatusVencimento_deveReativarContratoProrrogado() {
        Equipamento eq = equipamento();
        ContratoLocacao contrato = ContratoLocacao.builder()
                .equipamento(eq).status(StatusContrato.VENCENDO)
                .obraCliente(obra()).tipoLocacao(TipoLocacao.E_D)
                .dataInicio(LocalDate.now().minusMonths(1))
                .dataFim(LocalDate.now().plusMonths(2))
                .valorMensal(new BigDecimal("4000")).modalidade(ModalidadeLocacao.MENSAL).build();

        when(contratoRepository.findByStatusAndDataFimLessThanEqual(any(), any())).thenReturn(List.of());
        when(contratoRepository.findByStatusAndDataFimGreaterThan(eq(StatusContrato.VENCENDO), any()))
                .thenReturn(List.of(contrato));

        service.sincronizarStatusVencimento();

        assertThat(contrato.getStatus()).isEqualTo(StatusContrato.ATIVO);
        verify(contratoRepository).saveAll(List.of(contrato));
    }

    @Test
    void buscarPorId_quandoNaoEncontrado_deveLancarResourceNotFoundException() {
        UUID id = UUID.randomUUID();
        when(contratoRepository.findById(id)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.buscarPorId(id))
                .isInstanceOf(ResourceNotFoundException.class);
    }
}
```

---

## 9. Arquivos a criar

```
backend/src/main/java/br/com/erplocacao/domain/enums/StatusContrato.java
backend/src/main/java/br/com/erplocacao/domain/enums/TipoLocacao.java
backend/src/main/java/br/com/erplocacao/domain/enums/ModalidadeLocacao.java
backend/src/main/java/br/com/erplocacao/domain/entity/ContratoLocacao.java
backend/src/main/java/br/com/erplocacao/domain/repository/ContratoLocacaoRepository.java
backend/src/main/java/br/com/erplocacao/service/ContratoLocacaoService.java
backend/src/main/java/br/com/erplocacao/service/ContratoVencimentoScheduler.java
backend/src/main/java/br/com/erplocacao/service/ContratoLocacaoPdfService.java
backend/src/main/java/br/com/erplocacao/controller/ContratoLocacaoController.java
backend/src/main/java/br/com/erplocacao/dto/request/ContratoLocacaoRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/ContratoLocacaoResponse.java
frontend/src/pages/locacoes/LocacoesPage.tsx
backend/src/test/java/br/com/erplocacao/service/ContratoLocacaoServiceTest.java
```
