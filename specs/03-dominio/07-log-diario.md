# 07 — Log Diário de Equipamento

Módulo de registro diário de equipamentos em campo. Cada log registra a atividade de um equipamento em uma obra num dia, calcula automaticamente o balanço do dia e gera lançamentos no módulo financeiro.

---

## Entidade — `LogDiarioEquipamento`

Pacote: `br.com.erplocacao.domain.entity`

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.TipoCustoLog;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
@Table(name = "log_diario_equipamento")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class LogDiarioEquipamento extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "equipamento_id", nullable = false)
    private Equipamento equipamento;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "funcionario_id", nullable = false)
    private Funcionario funcionario;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "obra_cliente_id", nullable = false)
    private ObraCliente obraCliente;

    @Column(nullable = false)
    private LocalDate data;

    @Column(precision = 10, scale = 2)
    private BigDecimal horimetroInicio;

    @Column(precision = 10, scale = 2)
    private BigDecimal horimetroFim;

    @Column(precision = 8, scale = 2)
    private BigDecimal horasTrabalhadas;

    @Column(precision = 8, scale = 2)
    private BigDecimal horasExtras;

    @Column(precision = 8, scale = 2)
    private BigDecimal litrosDiesel;

    @Column(precision = 10, scale = 2)
    private BigDecimal valorDiesel;

    @Column(precision = 12, scale = 2)
    private BigDecimal receitaGanhos;

    @Column(precision = 12, scale = 2)
    private BigDecimal valorDeixadoGastar;

    @Column(precision = 12, scale = 2)
    private BigDecimal despesas;

    private String descricaoDespesa;

    @Enumerated(EnumType.STRING)
    private TipoCustoLog tipoCusto;

    @Column(precision = 12, scale = 2)
    private BigDecimal balancoDia;
}
```

---

## Migration SQL

```sql
CREATE TABLE log_diario_equipamento (
    id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipamento_id        UUID NOT NULL REFERENCES equipamento(id),
    funcionario_id        UUID NOT NULL REFERENCES funcionario(id),
    obra_cliente_id       UUID NOT NULL REFERENCES obra_cliente(id),
    data                  DATE NOT NULL,
    horimetro_inicio      NUMERIC(10,2),
    horimetro_fim         NUMERIC(10,2),
    horas_trabalhadas     NUMERIC(8,2),
    horas_extras          NUMERIC(8,2),
    litros_diesel         NUMERIC(8,2),
    valor_diesel          NUMERIC(10,2),
    receita_ganhos        NUMERIC(12,2),
    valor_deixado_gastar  NUMERIC(12,2),
    despesas              NUMERIC(12,2),
    descricao_despesa     TEXT,
    tipo_custo            VARCHAR(15),
    balanco_dia           NUMERIC(12,2),
    created_at            TIMESTAMP NOT NULL DEFAULT now(),
    updated_at            TIMESTAMP NOT NULL DEFAULT now()
);
```

---

## Enums

### `TipoCustoLog`
```java
package br.com.erplocacao.domain.enums;

public enum TipoCustoLog {
    ADM, MANUTENCAO, OPERACIONAL
}
```

### `TipoHH`
```java
package br.com.erplocacao.domain.enums;

public enum TipoHH {
    NORMAL, EXTRA50, EXTRA70, EXTRA100
}
```

---

## Repository — `LogDiarioEquipamentoRepository`

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.LogDiarioEquipamento;
import br.com.erplocacao.dto.response.relatorio.DieselEquipamentoItem;
import br.com.erplocacao.dto.response.relatorio.FinanceiroObraItem;
import br.com.erplocacao.dto.response.relatorio.GastoEquipamentoItem;
import br.com.erplocacao.dto.response.relatorio.LucroEquipamentoItem;
import br.com.erplocacao.dto.response.relatorio.UtilizacaoEquipamentoItem;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.time.LocalDate;
import java.util.List;
import java.util.UUID;

public interface LogDiarioEquipamentoRepository extends JpaRepository<LogDiarioEquipamento, UUID> {

    Page<LogDiarioEquipamento> findByEquipamentoId(UUID equipamentoId, Pageable pageable);
    Page<LogDiarioEquipamento> findByObraClienteId(UUID obraClienteId, Pageable pageable);
    Page<LogDiarioEquipamento> findByDataBetween(LocalDate inicio, LocalDate fim, Pageable pageable);

    @Query("""
        SELECT new br.com.erplocacao.dto.response.relatorio.DieselEquipamentoItem(
            e.codigo, e.fabricante, e.modelo,
            SUM(l.litrosDiesel),
            SUM(l.valorDiesel),
            COUNT(l)
        )
        FROM LogDiarioEquipamento l JOIN l.equipamento e
        WHERE l.data BETWEEN :inicio AND :fim
        GROUP BY e.id, e.codigo, e.fabricante, e.modelo
        ORDER BY e.codigo
        """)
    List<DieselEquipamentoItem> relatorioDiesel(
            @Param("inicio") LocalDate inicio, @Param("fim") LocalDate fim);

    @Query("""
        SELECT new br.com.erplocacao.dto.response.relatorio.GastoEquipamentoItem(
            e.codigo, e.fabricante, e.modelo,
            SUM(l.despesas),
            SUM(l.valorDiesel),
            SUM(COALESCE(l.despesas, 0) + COALESCE(l.valorDiesel, 0))
        )
        FROM LogDiarioEquipamento l JOIN l.equipamento e
        WHERE l.data BETWEEN :inicio AND :fim
        GROUP BY e.id, e.codigo, e.fabricante, e.modelo
        ORDER BY e.codigo
        """)
    List<GastoEquipamentoItem> relatorioGastos(
            @Param("inicio") LocalDate inicio, @Param("fim") LocalDate fim);

    @Query("""
        SELECT new br.com.erplocacao.dto.response.relatorio.LucroEquipamentoItem(
            e.codigo, e.fabricante, e.modelo,
            SUM(l.receitaGanhos),
            SUM(COALESCE(l.despesas, 0) + COALESCE(l.valorDiesel, 0)),
            SUM(l.balancoDia)
        )
        FROM LogDiarioEquipamento l JOIN l.equipamento e
        WHERE l.data BETWEEN :inicio AND :fim
        GROUP BY e.id, e.codigo, e.fabricante, e.modelo
        ORDER BY SUM(l.balancoDia) DESC
        """)
    List<LucroEquipamentoItem> relatorioLucro(
            @Param("inicio") LocalDate inicio, @Param("fim") LocalDate fim);

    @Query("""
        SELECT new br.com.erplocacao.dto.response.relatorio.UtilizacaoEquipamentoItem(
            e.codigo, e.fabricante, e.modelo,
            COUNT(l),
            SUM(l.horasTrabalhadas),
            SUM(l.horasExtras)
        )
        FROM LogDiarioEquipamento l JOIN l.equipamento e
        WHERE l.data BETWEEN :inicio AND :fim
        GROUP BY e.id, e.codigo, e.fabricante, e.modelo
        ORDER BY COUNT(l) DESC
        """)
    List<UtilizacaoEquipamentoItem> relatorioUtilizacao(
            @Param("inicio") LocalDate inicio, @Param("fim") LocalDate fim);

    @Query("""
        SELECT l FROM LogDiarioEquipamento l
        JOIN FETCH l.obraCliente
        JOIN FETCH l.funcionario f
        JOIN FETCH f.cargo
        JOIN FETCH l.equipamento
        WHERE l.data BETWEEN :inicio AND :fim
        ORDER BY l.data
        """)
    List<LogDiarioEquipamento> findForControleObra(
            @Param("inicio") LocalDate inicio, @Param("fim") LocalDate fim);

    @Query("""
        SELECT new br.com.erplocacao.dto.response.relatorio.FinanceiroObraItem(
            o.nome,
            SUM(l.receitaGanhos),
            SUM(COALESCE(l.despesas, 0) + COALESCE(l.valorDiesel, 0)),
            SUM(l.balancoDia)
        )
        FROM LogDiarioEquipamento l JOIN l.obraCliente o
        WHERE l.data BETWEEN :inicio AND :fim
        GROUP BY o.id, o.nome
        ORDER BY o.nome
        """)
    List<FinanceiroObraItem> relatorioFinanceiroObra(
            @Param("inicio") LocalDate inicio, @Param("fim") LocalDate fim);
}
```

---

## DTOs

### `LogDiarioRequest`
```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.TipoCustoLog;
import jakarta.validation.constraints.NotNull;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record LogDiarioRequest(
        @NotNull UUID equipamentoId,
        @NotNull UUID funcionarioId,
        @NotNull UUID obraClienteId,
        @NotNull LocalDate data,
        BigDecimal horimetroInicio,
        BigDecimal horimetroFim,
        BigDecimal horasTrabalhadas,
        BigDecimal horasExtras,
        BigDecimal litrosDiesel,
        BigDecimal valorDiesel,
        BigDecimal receitaGanhos,
        BigDecimal valorDeixadoGastar,
        BigDecimal despesas,
        String descricaoDespesa,
        TipoCustoLog tipoCusto
) {}
```

### `LogDiarioResponse`
```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.LogDiarioEquipamento;
import br.com.erplocacao.domain.enums.TipoCustoLog;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record LogDiarioResponse(
        UUID id,
        UUID equipamentoId,
        String equipamentoCodigo,
        String equipamentoModelo,
        UUID funcionarioId,
        String funcionarioNome,
        UUID obraClienteId,
        String obraClienteNome,
        LocalDate data,
        BigDecimal horimetroInicio,
        BigDecimal horimetroFim,
        BigDecimal horasTrabalhadas,
        BigDecimal horasExtras,
        BigDecimal litrosDiesel,
        BigDecimal valorDiesel,
        BigDecimal receitaGanhos,
        BigDecimal valorDeixadoGastar,
        BigDecimal despesas,
        String descricaoDespesa,
        TipoCustoLog tipoCusto,
        BigDecimal balancoDia
) {
    public static LogDiarioResponse from(LogDiarioEquipamento l) {
        return new LogDiarioResponse(
                l.getId(),
                l.getEquipamento().getId(),
                l.getEquipamento().getCodigo(),
                l.getEquipamento().getModelo(),
                l.getFuncionario().getId(),
                l.getFuncionario().getNomeCompleto(),
                l.getObraCliente().getId(),
                l.getObraCliente().getNome(),
                l.getData(),
                l.getHorimetroInicio(),
                l.getHorimetroFim(),
                l.getHorasTrabalhadas(),
                l.getHorasExtras(),
                l.getLitrosDiesel(),
                l.getValorDiesel(),
                l.getReceitaGanhos(),
                l.getValorDeixadoGastar(),
                l.getDespesas(),
                l.getDescricaoDespesa(),
                l.getTipoCusto(),
                l.getBalancoDia());
    }
}
```

---

## Service — `LogDiarioService`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.*;
import br.com.erplocacao.domain.enums.*;
import br.com.erplocacao.domain.repository.*;
import br.com.erplocacao.dto.request.LogDiarioRequest;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.text.Normalizer;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class LogDiarioService {

    private final LogDiarioEquipamentoRepository logRepository;
    private final EquipamentoRepository equipamentoRepository;
    private final FuncionarioRepository funcionarioRepository;
    private final ObraClienteRepository obraClienteRepository;
    private final LancamentoFinanceiroRepository lancamentoRepository;

    public Page<LogDiarioEquipamento> listar(Pageable pageable) {
        return logRepository.findAll(pageable);
    }

    public Page<LogDiarioEquipamento> listarPorEquipamento(UUID equipamentoId, Pageable pageable) {
        return logRepository.findByEquipamentoId(equipamentoId, pageable);
    }

    public List<LogDiarioEquipamento> listarTodos() {
        return logRepository.findAll();
    }

    public List<LogDiarioEquipamento> listarFiltrados(String equipamento, String obra, LocalDate inicio, LocalDate fim) {
        String equipN = normalizar(equipamento);
        String obraN  = normalizar(obra);
        return listarTodos().stream()
                .filter(l -> equipN.isEmpty() || normalizar(l.getEquipamento().getCodigo()).contains(equipN))
                .filter(l -> obraN.isEmpty()  || normalizar(l.getObraCliente().getNome()).contains(obraN))
                .filter(l -> inicio == null   || !l.getData().isBefore(inicio))
                .filter(l -> fim == null      || !l.getData().isAfter(fim))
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

    public LogDiarioEquipamento buscarPorId(UUID id) {
        return logRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Log diário não encontrado: " + id));
    }

    @Transactional
    public LogDiarioEquipamento criar(LogDiarioRequest req) {
        Equipamento equipamento = equipamentoRepository.findById(req.equipamentoId())
                .orElseThrow(() -> new ResourceNotFoundException("Equipamento não encontrado: " + req.equipamentoId()));
        Funcionario funcionario = funcionarioRepository.findById(req.funcionarioId())
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + req.funcionarioId()));
        ObraCliente obra = obraClienteRepository.findById(req.obraClienteId())
                .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + req.obraClienteId()));

        LogDiarioEquipamento log = LogDiarioEquipamento.builder()
                .equipamento(equipamento)
                .funcionario(funcionario)
                .obraCliente(obra)
                .data(req.data())
                .horimetroInicio(req.horimetroInicio())
                .horimetroFim(req.horimetroFim())
                .horasTrabalhadas(req.horasTrabalhadas())
                .horasExtras(req.horasExtras())
                .litrosDiesel(req.litrosDiesel())
                .valorDiesel(req.valorDiesel())
                .receitaGanhos(req.receitaGanhos())
                .valorDeixadoGastar(req.valorDeixadoGastar())
                .despesas(req.despesas())
                .descricaoDespesa(req.descricaoDespesa())
                .tipoCusto(req.tipoCusto())
                .balancoDia(calcularBalanco(req))
                .build();

        LogDiarioEquipamento saved = logRepository.save(log);
        gerarLancamentos(saved, req);
        return saved;
    }

    @Transactional
    public LogDiarioEquipamento atualizar(UUID id, LogDiarioRequest req) {
        LogDiarioEquipamento log = buscarPorId(id);

        Equipamento equipamento = equipamentoRepository.findById(req.equipamentoId())
                .orElseThrow(() -> new ResourceNotFoundException("Equipamento não encontrado: " + req.equipamentoId()));
        Funcionario funcionario = funcionarioRepository.findById(req.funcionarioId())
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + req.funcionarioId()));
        ObraCliente obra = obraClienteRepository.findById(req.obraClienteId())
                .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + req.obraClienteId()));

        log.setEquipamento(equipamento);
        log.setFuncionario(funcionario);
        log.setObraCliente(obra);
        log.setData(req.data());
        log.setHorimetroInicio(req.horimetroInicio());
        log.setHorimetroFim(req.horimetroFim());
        log.setHorasTrabalhadas(req.horasTrabalhadas());
        log.setHorasExtras(req.horasExtras());
        log.setLitrosDiesel(req.litrosDiesel());
        log.setValorDiesel(req.valorDiesel());
        log.setReceitaGanhos(req.receitaGanhos());
        log.setValorDeixadoGastar(req.valorDeixadoGastar());
        log.setDespesas(req.despesas());
        log.setDescricaoDespesa(req.descricaoDespesa());
        log.setTipoCusto(req.tipoCusto());
        log.setBalancoDia(calcularBalanco(req));

        LogDiarioEquipamento saved = logRepository.save(log);

        // Substitui lançamentos automáticos existentes pelos novos valores
        lancamentoRepository.deleteByLogDiarioId(saved.getId());
        gerarLancamentos(saved, req);

        return saved;
    }

    @Transactional
    public void deletar(UUID id) {
        LogDiarioEquipamento log = buscarPorId(id);
        lancamentoRepository.deleteByLogDiarioId(log.getId());
        logRepository.delete(log);
    }

    private void gerarLancamentos(LogDiarioEquipamento log, LogDiarioRequest req) {
        List<LancamentoFinanceiro> lancamentos = new ArrayList<>();
        String prefixo = log.getEquipamento().getCodigo() + " · " + log.getObraCliente().getNome() + " · " + log.getData();

        if (isPositivo(req.receitaGanhos())) {
            lancamentos.add(buildLancamento(log, TipoLancamento.RECEITA, CategoriaLancamento.LOCACAO,
                    req.receitaGanhos(), "Receita – " + prefixo));
        }

        if (isPositivo(req.valorDiesel())) {
            lancamentos.add(buildLancamento(log, TipoLancamento.DESPESA, CategoriaLancamento.DIESEL,
                    req.valorDiesel(), "Diesel – " + prefixo));
        }

        if (isPositivo(req.despesas())) {
            CategoriaLancamento cat = resolverCategoriaDespesa(req.tipoCusto());
            String descDespesa = req.descricaoDespesa() != null ? " (" + req.descricaoDespesa() + ")" : "";
            lancamentos.add(buildLancamento(log, TipoLancamento.DESPESA, cat,
                    req.despesas(), "Despesa" + descDespesa + " – " + prefixo));
        }

        lancamentoRepository.saveAll(lancamentos);
    }

    private LancamentoFinanceiro buildLancamento(LogDiarioEquipamento log,
                                                  TipoLancamento tipo,
                                                  CategoriaLancamento categoria,
                                                  BigDecimal valor,
                                                  String descricao) {
        return LancamentoFinanceiro.builder()
                .logDiario(log)
                .obraCliente(log.getObraCliente())
                .equipamento(log.getEquipamento())
                .tipo(tipo)
                .categoria(categoria)
                .valor(valor)
                .dataCompetencia(log.getData())
                .dataVencimento(log.getData())
                .status(StatusLancamento.PENDENTE)
                .descricao(descricao)
                .build();
    }

    private CategoriaLancamento resolverCategoriaDespesa(TipoCustoLog tipoCusto) {
        if (tipoCusto == null) return CategoriaLancamento.ADMINISTRATIVO;
        return switch (tipoCusto) {
            case MANUTENCAO -> CategoriaLancamento.MANUTENCAO;
            case ADM -> CategoriaLancamento.ADMINISTRATIVO;
            case OPERACIONAL -> CategoriaLancamento.LOCACAO;
        };
    }

    private boolean isPositivo(BigDecimal v) {
        return v != null && v.compareTo(BigDecimal.ZERO) > 0;
    }

    private BigDecimal calcularBalanco(LogDiarioRequest req) {
        BigDecimal receita = orZero(req.receitaGanhos());
        BigDecimal diesel = orZero(req.valorDiesel());
        BigDecimal despesas = orZero(req.despesas());
        return receita.subtract(diesel).subtract(despesas);
    }

    private BigDecimal orZero(BigDecimal v) {
        return v != null ? v : BigDecimal.ZERO;
    }
}
```

---

## Controller — `LogDiarioController`

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.LogDiarioRequest;
import br.com.erplocacao.dto.response.LogDiarioResponse;
import br.com.erplocacao.service.LogDiarioPdfService;
import br.com.erplocacao.service.LogDiarioService;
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
@RequestMapping("/api/v1/logs-diarios")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
public class LogDiarioController {

    private final LogDiarioService logDiarioService;
    private final LogDiarioPdfService logDiarioPdfService;

    @GetMapping
    public Page<LogDiarioResponse> listar(Pageable pageable) {
        return logDiarioService.listar(pageable).map(LogDiarioResponse::from);
    }

    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String equipamento,
            @RequestParam(defaultValue = "") String obra,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) throws IOException {
        var lista = logDiarioService.listarFiltrados(equipamento, obra, inicio, fim);
        byte[] pdf = logDiarioPdfService.gerar(lista);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"log-operacional.pdf\"")
                .body(pdf);
    }

    @GetMapping("/equipamento/{equipamentoId}")
    public Page<LogDiarioResponse> listarPorEquipamento(@PathVariable UUID equipamentoId, Pageable pageable) {
        return logDiarioService.listarPorEquipamento(equipamentoId, pageable).map(LogDiarioResponse::from);
    }

    @GetMapping("/{id}")
    public LogDiarioResponse buscar(@PathVariable UUID id) {
        return LogDiarioResponse.from(logDiarioService.buscarPorId(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public LogDiarioResponse criar(@Valid @RequestBody LogDiarioRequest req) {
        return LogDiarioResponse.from(logDiarioService.criar(req));
    }

    @PutMapping("/{id}")
    public LogDiarioResponse atualizar(@PathVariable UUID id, @Valid @RequestBody LogDiarioRequest req) {
        return LogDiarioResponse.from(logDiarioService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        logDiarioService.deletar(id);
    }
}
```

---

## PDF Service — `LogDiarioPdfService`

A4 landscape, 9 colunas: Data | Equip. | Operador | Obra | H.Trab | Diesel(L) | Receita | Despesas | Balanço

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.LogDiarioEquipamento;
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
public class LogDiarioPdfService {

    private static final Color HEADER_BG = new Color(30, 58, 138);
    private static final Color ROW_ALT   = new Color(241, 245, 249);
    private static final DateTimeFormatter BR = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    public byte[] gerar(List<LogDiarioEquipamento> logs) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 25, 25, 40, 25);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, HEADER_BG);
            com.lowagie.text.Font subFont =
                    FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph("Relatório de Log Operacional", titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            Paragraph sub = new Paragraph(
                    "Gerado em: " + LocalDate.now().format(BR) +
                    "   |   Total: " + logs.size() + " registro(s)", subFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            PdfPTable t = new PdfPTable(9);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{9, 10, 18, 18, 7, 8, 12, 12, 12});

            addHeader(t, "Data", "Equip.", "Operador", "Obra", "H.Trab", "Diesel(L)", "Receita", "Despesas", "Balanço");

            for (int i = 0; i < logs.size(); i++) {
                LogDiarioEquipamento l = logs.get(i);
                boolean alt = i % 2 == 1;
                addCell(t, l.getData() != null ? l.getData().format(BR) : "—",             Element.ALIGN_CENTER, alt, false);
                addCell(t, l.getEquipamento().getCodigo(),                                   Element.ALIGN_LEFT,   alt, false);
                addCell(t, l.getFuncionario().getNomeCompleto(),                              Element.ALIGN_LEFT,   alt, false);
                addCell(t, l.getObraCliente().getNome(),                                      Element.ALIGN_LEFT,   alt, false);
                addCell(t, dec(l.getHorasTrabalhadas()),                                      Element.ALIGN_RIGHT,  alt, false);
                addCell(t, dec(l.getLitrosDiesel()),                                          Element.ALIGN_RIGHT,  alt, false);
                addCell(t, brl(l.getReceitaGanhos()),                                         Element.ALIGN_RIGHT,  alt, false);
                addCell(t, brl(l.getDespesas()),                                              Element.ALIGN_RIGHT,  alt, false);
                addCell(t, brl(l.getBalancoDia()),                                            Element.ALIGN_RIGHT,  alt, false);
            }

            doc.add(t);
            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF do log operacional", e);
        }
        return out.toByteArray();
    }

    private String brl(BigDecimal v) {
        if (v == null) return "—";
        return String.format(Locale.of("pt", "BR"), "R$ %,.0f", v);
    }

    private String dec(BigDecimal v) {
        if (v == null) return "—";
        return String.format(Locale.of("pt", "BR"), "%,.1f", v);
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

## Frontend — `OperacionalPage.tsx`

Rota: `/operacional`

Funcionalidades:
- Carrega logs com `GET /api/v1/logs-diarios?size=200&sort=data,desc`
- Filtros client-side: equipamento (NFD), obra (NFD), período início/fim
- Sort client-side por qualquer coluna
- Export PDF via `GET /api/v1/logs-diarios/exportar/pdf?equipamento=&obra=&inicio=&fim=`
- Modal CRUD (criar/editar)
- `BalanceCell` renderiza ícone colorido para balanço positivo/negativo/zero

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { LogDiario, Equipamento, Funcionario, ObraCliente, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { TrendingUp, TrendingDown, Minus, Plus, Pencil, Trash2, ChevronUp, ChevronDown, ChevronsUpDown, FileText } from 'lucide-react';

function formatBRL(v?: number) {
  if (v == null) return '—';
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);
}
function formatDate(d: string) {
  return new Date(d + 'T00:00:00').toLocaleDateString('pt-BR');
}
function BalanceCell({ value }: { value?: number }) {
  if (value == null) return <span className="text-slate-500">—</span>;
  if (value > 0) return <span className="text-emerald-600 flex items-center gap-1"><TrendingUp size={13} />{formatBRL(value)}</span>;
  if (value < 0) return <span className="text-red-600 flex items-center gap-1"><TrendingDown size={13} />{formatBRL(value)}</span>;
  return <span className="text-slate-500 flex items-center gap-1"><Minus size={13} />{formatBRL(value)}</span>;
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
  equipamentoId: '', funcionarioId: '', obraClienteId: '',
  data: new Date().toISOString().slice(0, 10),
  horimetroInicio: '', horimetroFim: '', horasTrabalhadas: '', horasExtras: '',
  litrosDiesel: '', valorDiesel: '', receitaGanhos: '',
  valorDeixadoGastar: '', despesas: '', descricaoDespesa: '', tipoCusto: 'OPERACIONAL',
};

export default function OperacionalPage() {
  const qc = useQueryClient();
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<LogDiario | null>(null);
  const [form, setForm] = useState<typeof empty>({ ...empty });
  const [err, setErr] = useState('');
  const [sortKey, setSortKey] = useState('data');
  const [sortDir, setSortDir] = useState<SortDir>('desc');
  const [filtroEquip, setFiltroEquip] = useState('');
  const [filtroObra, setFiltroObra] = useState('');
  const [filtroInicio, setFiltroInicio] = useState('');
  const [filtroFim, setFiltroFim] = useState('');
  const [exporting, setExporting] = useState(false);

  const { data, isLoading } = useQuery<Page<LogDiario>>({
    queryKey: ['logs-diarios'],
    queryFn: () => api.get('/api/v1/logs-diarios?size=200&sort=data,desc').then(r => r.data),
  });

  const { data: equipamentos } = useQuery<Page<Equipamento>>({
    queryKey: ['equipamentos-select'],
    queryFn: () => api.get('/api/v1/equipamentos?size=100&sort=codigo').then(r => r.data),
  });

  const { data: funcionarios } = useQuery<Page<Funcionario>>({
    queryKey: ['funcionarios-select'],
    queryFn: () => api.get('/api/v1/funcionarios?size=100&sort=nomeCompleto').then(r => r.data),
  });

  const { data: obras } = useQuery<Page<ObraCliente>>({
    queryKey: ['obras-select'],
    queryFn: () => api.get('/api/v1/obras?size=100&sort=nome').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) =>
      editing
        ? api.put(`/api/v1/logs-diarios/${editing.id}`, payload)
        : api.post('/api/v1/logs-diarios', payload),
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: ['logs-diarios'] });
      qc.invalidateQueries({ queryKey: ['controle-obra'] });
      closeModal();
    },
    onError: (e: any) => setErr(e.response?.data?.message ?? 'Erro ao salvar'),
  });

  const deleteMutation = useMutation({
    mutationFn: (id: string) => api.delete(`/api/v1/logs-diarios/${id}`),
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: ['logs-diarios'] });
      qc.invalidateQueries({ queryKey: ['controle-obra'] });
    },
  });

  function openNew() { setEditing(null); setForm({ ...empty }); setErr(''); setModal(true); }
  function openEdit(l: LogDiario) {
    setEditing(l);
    setForm({
      equipamentoId: l.equipamentoId, funcionarioId: l.funcionarioId, obraClienteId: l.obraClienteId,
      data: l.data, horimetroInicio: l.horimetroInicio?.toString() ?? '',
      horimetroFim: l.horimetroFim?.toString() ?? '',
      horasTrabalhadas: l.horasTrabalhadas?.toString() ?? '',
      horasExtras: l.horasExtras?.toString() ?? '',
      litrosDiesel: l.litrosDiesel?.toString() ?? '',
      valorDiesel: l.valorDiesel?.toString() ?? '',
      receitaGanhos: l.receitaGanhos?.toString() ?? '',
      valorDeixadoGastar: l.valorDeixadoGastar?.toString() ?? '',
      despesas: l.despesas?.toString() ?? '',
      descricaoDespesa: l.descricaoDespesa ?? '',
      tipoCusto: l.tipoCusto ?? 'OPERACIONAL',
    });
    setErr('');
    setModal(true);
  }
  function closeModal() { setModal(false); setEditing(null); }
  function set(k: keyof typeof empty, v: string) { setForm(f => ({ ...f, [k]: v })); }
  function num(s: string) { return s ? Number(s) : null; }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    mutation.mutate({
      equipamentoId: form.equipamentoId, funcionarioId: form.funcionarioId,
      obraClienteId: form.obraClienteId, data: form.data,
      horimetroInicio: num(form.horimetroInicio), horimetroFim: num(form.horimetroFim),
      horasTrabalhadas: num(form.horasTrabalhadas), horasExtras: num(form.horasExtras),
      litrosDiesel: num(form.litrosDiesel), valorDiesel: num(form.valorDiesel),
      receitaGanhos: num(form.receitaGanhos), valorDeixadoGastar: num(form.valorDeixadoGastar),
      despesas: num(form.despesas), descricaoDespesa: form.descricaoDespesa || null,
      tipoCusto: form.tipoCusto || null,
    });
  }

  async function exportarPdf() {
    setExporting(true);
    try {
      const params = new URLSearchParams({ equipamento: filtroEquip, obra: filtroObra });
      if (filtroInicio) params.set('inicio', filtroInicio);
      if (filtroFim)    params.set('fim', filtroFim);
      const res = await api.get(`/api/v1/logs-diarios/exportar/pdf?${params}`, { responseType: 'blob' });
      const url = URL.createObjectURL(res.data);
      const a = document.createElement('a');
      a.href = url; a.download = 'log-operacional.pdf'; a.click();
      URL.revokeObjectURL(url);
    } finally { setExporting(false); }
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  const logs = data?.content ?? [];

  const filtrados = useMemo(() => logs
    .filter(l => filtroEquip === '' || normalize(l.equipamentoCodigo).includes(normalize(filtroEquip)))
    .filter(l => filtroObra === ''  || normalize(l.obraClienteNome).includes(normalize(filtroObra)))
    .filter(l => filtroInicio === '' || l.data >= filtroInicio)
    .filter(l => filtroFim === ''    || l.data <= filtroFim),
    [logs, filtroEquip, filtroObra, filtroInicio, filtroFim]);

  const sorted = useMemo(() => {
    return [...filtrados].sort((a, b) => {
      const k = sortKey as keyof LogDiario;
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
          <h1 className="text-2xl font-bold text-gray-900">Log Operacional</h1>
          <p className="text-slate-500 text-sm mt-1">Registro diário de equipamentos em campo</p>
        </div>
        <button onClick={openNew}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={16} /> Novo Registro
        </button>
      </div>

      {/* Filtros */}
      <div className="bg-white rounded-xl p-4 border border-slate-200 shadow-sm">
        <div className="flex flex-wrap gap-4 items-end">
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Equipamento</label>
            <input value={filtroEquip} onChange={e => setFiltroEquip(e.target.value)}
              placeholder="Código do equipamento..."
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-44" />
          </div>
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Obra</label>
            <input value={filtroObra} onChange={e => setFiltroObra(e.target.value)}
              placeholder="Nome da obra..."
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-48" />
          </div>
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Período — Início</label>
            <input type="date" value={filtroInicio} onChange={e => setFiltroInicio(e.target.value)}
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-40" />
          </div>
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Período — Fim</label>
            <input type="date" value={filtroFim} onChange={e => setFiltroFim(e.target.value)}
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-40" />
          </div>
          <div className="ml-auto flex items-center">
            <button onClick={exportarPdf} disabled={exporting || sorted.length === 0}
              className="flex items-center gap-2 bg-red-600 hover:bg-red-500 disabled:opacity-60 text-white text-sm font-medium px-4 py-1.5 rounded-lg transition-colors">
              <FileText size={15} />
              {exporting ? 'Gerando...' : 'Exportar PDF'}
            </button>
          </div>
        </div>
        {filtrados.length !== logs.length && (
          <p className="text-xs text-slate-400 mt-2">Exibindo {filtrados.length} de {logs.length} registro(s)</p>
        )}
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
                  {thL('data', 'Data')}
                  {thL('equipamentoCodigo', 'Equipamento')}
                  {thL('funcionarioNome', 'Operador')}
                  {thL('obraClienteNome', 'Obra')}
                  {thR('horasTrabalhadas', 'H. Trab.')}
                  {thR('litrosDiesel', 'Diesel (L)')}
                  {thR('receitaGanhos', 'Receita')}
                  {thR('despesas', 'Despesas')}
                  {thR('balancoDia', 'Balanço')}
                  <th className="px-4 py-3" />
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {sorted.map(l => (
                  <tr key={l.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-4 py-3 text-gray-600">{formatDate(l.data)}</td>
                    <td className="px-4 py-3">
                      <div className="font-medium text-gray-900">{l.equipamentoCodigo}</div>
                      <div className="text-slate-500 text-xs">{l.equipamentoModelo}</div>
                    </td>
                    <td className="px-4 py-3 text-gray-600">{l.funcionarioNome}</td>
                    <td className="px-4 py-3 text-slate-500">{l.obraClienteNome}</td>
                    <td className="px-4 py-3 text-right text-gray-600">{l.horasTrabalhadas ?? '—'}h</td>
                    <td className="px-4 py-3 text-right text-slate-500">{l.litrosDiesel ?? '—'}</td>
                    <td className="px-4 py-3 text-right text-emerald-600">{formatBRL(l.receitaGanhos)}</td>
                    <td className="px-4 py-3 text-right text-red-600">{formatBRL(l.despesas)}</td>
                    <td className="px-4 py-3 text-right"><BalanceCell value={l.balancoDia} /></td>
                    <td className="px-4 py-3 text-right">
                      <div className="flex items-center justify-end gap-1">
                        <button onClick={() => openEdit(l)} className="text-slate-500 hover:text-blue-600 transition-colors p-1">
                          <Pencil size={14} />
                        </button>
                        <button onClick={() => deleteMutation.mutate(l.id)} className="text-slate-500 hover:text-red-600 transition-colors p-1">
                          <Trash2 size={14} />
                        </button>
                      </div>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
            {sorted.length === 0 && (
              <div className="text-center py-12 text-slate-500">Nenhum registro operacional</div>
            )}
          </div>
          <div className="px-4 py-3 border-t border-slate-200 text-slate-500 text-xs">
            {filtrados.length} registro(s){filtrados.length !== logs.length ? ` (de ${logs.length} total)` : ''}
          </div>
        </div>
      )}

      <Modal open={modal} onClose={closeModal} title={editing ? 'Editar Registro' : 'Novo Registro Diário'} size="xl">
        <form onSubmit={handleSubmit} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={3}>
            <Field label="Data" required>
              <Input type="date" value={form.data} onChange={e => set('data', e.target.value)} required />
            </Field>
            <Field label="Equipamento" required>
              <Select value={form.equipamentoId} onChange={e => set('equipamentoId', e.target.value)} required>
                <option value="">Selecione…</option>
                {equipamentos?.content.map(e => (
                  <option key={e.id} value={e.id}>{e.codigo} — {e.modelo}</option>
                ))}
              </Select>
            </Field>
            <Field label="Operador" required>
              <Select value={form.funcionarioId} onChange={e => set('funcionarioId', e.target.value)} required>
                <option value="">Selecione…</option>
                {funcionarios?.content.filter(f => f.status === 'ATIVO').map(f => (
                  <option key={f.id} value={f.id}>{f.nomeCompleto}</option>
                ))}
              </Select>
            </Field>
            <Field label="Obra" required>
              <Select value={form.obraClienteId} onChange={e => set('obraClienteId', e.target.value)} required>
                <option value="">Selecione…</option>
                {obras?.content.map(o => (
                  <option key={o.id} value={o.id}>{o.nome}</option>
                ))}
              </Select>
            </Field>
            <Field label="Tipo de Custo">
              <Select value={form.tipoCusto} onChange={e => set('tipoCusto', e.target.value)}>
                <option value="OPERACIONAL">Operacional</option>
                <option value="ADM">Administrativo</option>
                <option value="MANUTENCAO">Manutenção</option>
              </Select>
            </Field>
          </FormGrid>

          <div className="border-t border-slate-200 pt-4">
            <p className="text-xs text-slate-500 uppercase tracking-wider mb-3">Horímetro & Horas</p>
            <FormGrid cols={2}>
              <Field label="Horímetro Início">
                <Input type="number" value={form.horimetroInicio} onChange={e => set('horimetroInicio', e.target.value)} placeholder="1250.5" step="0.1" />
              </Field>
              <Field label="Horímetro Fim">
                <Input type="number" value={form.horimetroFim} onChange={e => set('horimetroFim', e.target.value)} placeholder="1258.5" step="0.1" />
              </Field>
              <Field label="Horas Trabalhadas">
                <Input type="number" value={form.horasTrabalhadas} onChange={e => set('horasTrabalhadas', e.target.value)} placeholder="8" step="0.5" />
              </Field>
              <Field label="Horas Extras">
                <Input type="number" value={form.horasExtras} onChange={e => set('horasExtras', e.target.value)} placeholder="0" step="0.5" />
              </Field>
            </FormGrid>
          </div>

          <div className="border-t border-slate-200 pt-4">
            <p className="text-xs text-slate-500 uppercase tracking-wider mb-3">Diesel & Financeiro</p>
            <FormGrid cols={2}>
              <Field label="Litros de Diesel">
                <Input type="number" value={form.litrosDiesel} onChange={e => set('litrosDiesel', e.target.value)} placeholder="80" step="0.1" />
              </Field>
              <Field label="Valor Diesel (R$)">
                <Input type="number" value={form.valorDiesel} onChange={e => set('valorDiesel', e.target.value)} placeholder="560" step="0.01" />
              </Field>
              <Field label="Receita / Ganhos (R$)">
                <Input type="number" value={form.receitaGanhos} onChange={e => set('receitaGanhos', e.target.value)} placeholder="1200" step="0.01" />
              </Field>
              <Field label="Valor Deixado Gastar (R$)">
                <Input type="number" value={form.valorDeixadoGastar} onChange={e => set('valorDeixadoGastar', e.target.value)} placeholder="1000" step="0.01" />
              </Field>
              <Field label="Despesas (R$)">
                <Input type="number" value={form.despesas} onChange={e => set('despesas', e.target.value)} placeholder="0" step="0.01" />
              </Field>
              <Field label="Descrição da Despesa">
                <Input value={form.descricaoDespesa} onChange={e => set('descricaoDespesa', e.target.value)} placeholder="Troca de óleo, pneu…" />
              </Field>
            </FormGrid>
          </div>
          <SubmitRow onCancel={closeModal} loading={mutation.isPending} />
        </form>
      </Modal>
    </div>
  );
}
```

---

## Regras de Negócio

### Cálculo do `balancoDia`
```
balancoDia = receitaGanhos - valorDiesel - despesas
```
Campos nulos são tratados como zero. O cálculo é feito pelo método `calcularBalanco()` no service, nunca no frontend.

### Lançamentos Automáticos no Financeiro
Ao criar ou atualizar um log, são gerados automaticamente `LancamentoFinanceiro` para cada componente financeiro positivo:

| Campo                | Tipo      | Categoria      |
|----------------------|-----------|----------------|
| `receitaGanhos > 0`  | RECEITA   | LOCACAO        |
| `valorDiesel > 0`    | DESPESA   | DIESEL         |
| `despesas > 0`       | DESPESA   | depende tipoCusto |

Mapeamento `tipoCusto` → `CategoriaLancamento`:
- `MANUTENCAO` → `MANUTENCAO`
- `ADM` → `ADMINISTRATIVO`
- `OPERACIONAL` (ou null) → `LOCACAO`

Todos os lançamentos são criados com `status = PENDENTE`.

Ao **atualizar** um log: os lançamentos automáticos do log são **deletados** (`deleteByLogDiarioId`) e recriados.  
Ao **deletar** um log: os lançamentos automáticos são deletados primeiro.

### Filtro NFD
O método `normalizar()` remove acentos (NFD), caracteres especiais, converte para minúsculas. Permite buscar "sao paulo" e encontrar "São Paulo".

---

## Testes — `LogDiarioServiceTest`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.*;
import br.com.erplocacao.domain.enums.*;
import br.com.erplocacao.domain.repository.*;
import br.com.erplocacao.dto.request.LogDiarioRequest;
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
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class LogDiarioServiceTest {

    @Mock private LogDiarioEquipamentoRepository logRepository;
    @Mock private EquipamentoRepository equipamentoRepository;
    @Mock private FuncionarioRepository funcionarioRepository;
    @Mock private ObraClienteRepository obraClienteRepository;
    @Mock private LancamentoFinanceiroRepository lancamentoRepository;

    @InjectMocks
    private LogDiarioService service;

    // Casos de teste:
    // 1. criar_deveCalcularBalancoDia_corretamente → receita(500) - diesel(50) - despesas(30) = 420
    // 2. criar_comReceita_deveGerarLancamentoDeReceita → tipo=RECEITA, categoria=LOCACAO
    // 3. criar_comDiesel_deveGerarLancamentoDeDespesaDiesel → categoria=DIESEL
    // 4. criar_comReceita_diesel_eDespesas_deveGerarTresLancamentos → hasSize(3)
    // 5. criar_semValoresPositivos_naoDeveGerarLancamentos → saveAll com lista vazia
    // 6. criar_despesaTipoCustoManutencao_deveGerarCategoriaManutencao
    // 7. criar_despesaTipoCustoAdm_deveGerarCategoriaAdministrativo
    // 8. criar_statusLancamentoDeveSerPendente
}
```

---

## Arquivos a criar

```
backend/src/main/java/br/com/erplocacao/domain/entity/LogDiarioEquipamento.java
backend/src/main/java/br/com/erplocacao/domain/enums/TipoCustoLog.java
backend/src/main/java/br/com/erplocacao/domain/enums/TipoHH.java
backend/src/main/java/br/com/erplocacao/domain/repository/LogDiarioEquipamentoRepository.java
backend/src/main/java/br/com/erplocacao/dto/request/LogDiarioRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/LogDiarioResponse.java
backend/src/main/java/br/com/erplocacao/service/LogDiarioService.java
backend/src/main/java/br/com/erplocacao/service/LogDiarioPdfService.java
backend/src/main/java/br/com/erplocacao/controller/LogDiarioController.java
backend/src/test/java/br/com/erplocacao/service/LogDiarioServiceTest.java
backend/src/main/resources/db/migration/V8__create_log_diario_equipamento.sql
frontend/src/pages/operacional/OperacionalPage.tsx
```
