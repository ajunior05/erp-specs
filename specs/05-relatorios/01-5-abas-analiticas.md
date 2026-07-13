# Relatórios — 5 Abas Analíticas com Exportação Excel/PDF

Módulo de relatórios analíticos baseados nos logs diários de equipamentos. Possui 5 abas, filtro de período e exportação para Excel (Apache POI) e PDF (OpenPDF/iText). Restrito a ADMIN e FINANCEIRO.

---

## As 5 abas

| Aba | ID frontend | Endpoint | Descrição |
|-----|-------------|----------|-----------|
| Diesel Mensal | `diesel` | `GET /api/v1/relatorios/diesel` | Consumo de diesel por equipamento no período |
| Gastos por Equip. | `gastos` | `GET /api/v1/relatorios/gastos` | Despesas + diesel por equipamento |
| Lucro por Equip. | `lucro` | `GET /api/v1/relatorios/lucro` | Receita × custo × lucro por equipamento |
| Utilização | `utilizacao` | `GET /api/v1/relatorios/utilizacao` | Dias ativos e horas trabalhadas por equipamento |
| Financeiro por Obra | `obra` | `GET /api/v1/relatorios/financeiro-obra` | Receita × custo × lucro por obra |

---

## Backend

### DTOs de resposta

```java
// br.com.erplocacao.dto.response.relatorio.DieselEquipamentoItem
package br.com.erplocacao.dto.response.relatorio;

import java.math.BigDecimal;

public record DieselEquipamentoItem(
    String codigo,
    String fabricante,
    String modelo,
    BigDecimal totalLitros,
    BigDecimal totalValor,
    Long diasComLancamento
) {}
```

```java
// br.com.erplocacao.dto.response.relatorio.GastoEquipamentoItem
package br.com.erplocacao.dto.response.relatorio;

import java.math.BigDecimal;

public record GastoEquipamentoItem(
    String codigo,
    String fabricante,
    String modelo,
    BigDecimal totalDespesas,
    BigDecimal totalDiesel,
    BigDecimal totalGeral
) {}
```

```java
// br.com.erplocacao.dto.response.relatorio.LucroEquipamentoItem
package br.com.erplocacao.dto.response.relatorio;

import java.math.BigDecimal;

public record LucroEquipamentoItem(
    String codigo,
    String fabricante,
    String modelo,
    BigDecimal receita,
    BigDecimal custoTotal,
    BigDecimal lucro
) {}
```

```java
// br.com.erplocacao.dto.response.relatorio.UtilizacaoEquipamentoItem
package br.com.erplocacao.dto.response.relatorio;

import java.math.BigDecimal;

public record UtilizacaoEquipamentoItem(
    String codigo,
    String fabricante,
    String modelo,
    Long diasAtivos,
    BigDecimal horasTrabalhadas,
    BigDecimal horasExtras
) {}
```

```java
// br.com.erplocacao.dto.response.relatorio.FinanceiroObraItem
package br.com.erplocacao.dto.response.relatorio;

import java.math.BigDecimal;

public record FinanceiroObraItem(
    String obraNome,
    BigDecimal receita,
    BigDecimal custoOperacional,
    BigDecimal lucro
) {}
```

### Queries JPQL no repositório

Todas as queries ficam em `LogDiarioEquipamentoRepository`:

```java
// br.com.erplocacao.domain.repository.LogDiarioEquipamentoRepository — trecho de queries de relatório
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
```

### RelatorioService

```java
// br.com.erplocacao.service.RelatorioService
package br.com.erplocacao.service;

import br.com.erplocacao.domain.repository.LogDiarioEquipamentoRepository;
import br.com.erplocacao.dto.response.relatorio.*;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.util.List;

@Service
@RequiredArgsConstructor
public class RelatorioService {

    private final LogDiarioEquipamentoRepository logRepo;

    public List<DieselEquipamentoItem> diesel(LocalDate inicio, LocalDate fim) {
        return logRepo.relatorioDiesel(inicio, fim);
    }

    public List<GastoEquipamentoItem> gastos(LocalDate inicio, LocalDate fim) {
        return logRepo.relatorioGastos(inicio, fim);
    }

    public List<LucroEquipamentoItem> lucro(LocalDate inicio, LocalDate fim) {
        return logRepo.relatorioLucro(inicio, fim);
    }

    public List<UtilizacaoEquipamentoItem> utilizacao(LocalDate inicio, LocalDate fim) {
        return logRepo.relatorioUtilizacao(inicio, fim);
    }

    public List<FinanceiroObraItem> financeiroObra(LocalDate inicio, LocalDate fim) {
        return logRepo.relatorioFinanceiroObra(inicio, fim);
    }
}
```

### RelatorioController

```java
// br.com.erplocacao.controller.RelatorioController
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.response.relatorio.*;
import br.com.erplocacao.service.RelatorioExportService;
import br.com.erplocacao.service.RelatorioService;
import lombok.RequiredArgsConstructor;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.io.IOException;
import java.time.LocalDate;
import java.util.List;

@RestController
@RequestMapping("/api/v1/relatorios")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'FINANCEIRO')")
public class RelatorioController {

    private final RelatorioService service;
    private final RelatorioExportService exportService;

    @GetMapping("/diesel")
    public List<DieselEquipamentoItem> diesel(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) {
        return service.diesel(inicio, fim);
    }

    @GetMapping("/gastos")
    public List<GastoEquipamentoItem> gastos(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) {
        return service.gastos(inicio, fim);
    }

    @GetMapping("/lucro")
    public List<LucroEquipamentoItem> lucro(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) {
        return service.lucro(inicio, fim);
    }

    @GetMapping("/utilizacao")
    public List<UtilizacaoEquipamentoItem> utilizacao(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) {
        return service.utilizacao(inicio, fim);
    }

    @GetMapping("/financeiro-obra")
    public List<FinanceiroObraItem> financeiroObra(
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) {
        return service.financeiroObra(inicio, fim);
    }

    @GetMapping("/exportar/excel")
    public ResponseEntity<byte[]> exportarExcel(
            @RequestParam String tipo,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) throws IOException {
        byte[] bytes = exportService.exportarExcel(tipo, inicio, fim);
        String filename = "relatorio-" + tipo + "_" + inicio + "_" + fim + ".xlsx";
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + filename + "\"")
                .contentType(MediaType.parseMediaType(
                        "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"))
                .body(bytes);
    }

    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam String tipo,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) throws IOException {
        byte[] bytes = exportService.exportarPdf(tipo, inicio, fim);
        String filename = "relatorio-" + tipo + "_" + inicio + "_" + fim + ".pdf";
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + filename + "\"")
                .contentType(MediaType.APPLICATION_PDF)
                .body(bytes);
    }
}
```

---

## Como funciona a exportação Excel (Apache POI)

### Dependência Maven

```xml
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>
    <version>5.3.0</version>
</dependency>
```

### RelatorioExportService — Excel e PDF

```java
// br.com.erplocacao.service.RelatorioExportService
package br.com.erplocacao.service;

import br.com.erplocacao.dto.response.relatorio.*;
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
import lombok.RequiredArgsConstructor;
import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;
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
@RequiredArgsConstructor
public class RelatorioExportService {

    private final RelatorioService relatorioService;

    // ─── Excel ───────────────────────────────────────────────────────────────

    public byte[] exportarExcel(String tipo, LocalDate inicio, LocalDate fim) throws IOException {
        try (XSSFWorkbook wb = new XSSFWorkbook()) {
            CellStyle hdr  = headerStyle(wb);
            CellStyle curr = currencyStyle(wb);
            CellStyle num  = numberStyle(wb);
            CellStyle tot  = totalStyle(wb);

            switch (tipo) {
                case "diesel"          -> sheetDiesel(wb, hdr, curr, num, tot, relatorioService.diesel(inicio, fim));
                case "gastos"          -> sheetGastos(wb, hdr, curr, tot, relatorioService.gastos(inicio, fim));
                case "lucro"           -> sheetLucro(wb, hdr, curr, tot, relatorioService.lucro(inicio, fim));
                case "utilizacao"      -> sheetUtilizacao(wb, hdr, num, tot, relatorioService.utilizacao(inicio, fim));
                case "financeiro-obra" -> sheetFinanceiro(wb, hdr, curr, tot, relatorioService.financeiroObra(inicio, fim));
                default -> throw new IllegalArgumentException("Tipo inválido: " + tipo);
            }

            ByteArrayOutputStream out = new ByteArrayOutputStream();
            wb.write(out);
            return out.toByteArray();
        }
    }

    private CellStyle headerStyle(Workbook wb) {
        CellStyle s = wb.createCellStyle();
        Font f = wb.createFont();
        f.setBold(true);
        f.setColor(IndexedColors.WHITE.getIndex());
        s.setFont(f);
        s.setFillForegroundColor(IndexedColors.DARK_BLUE.getIndex());
        s.setFillPattern(FillPatternType.SOLID_FOREGROUND);
        s.setAlignment(HorizontalAlignment.CENTER);
        s.setBorderBottom(BorderStyle.THIN);
        return s;
    }

    private CellStyle currencyStyle(Workbook wb) {
        CellStyle s = wb.createCellStyle();
        s.setDataFormat(wb.createDataFormat().getFormat("\"R$\" #,##0.00"));
        s.setAlignment(HorizontalAlignment.RIGHT);
        return s;
    }

    private CellStyle numberStyle(Workbook wb) {
        CellStyle s = wb.createCellStyle();
        s.setDataFormat(wb.createDataFormat().getFormat("#,##0.0"));
        s.setAlignment(HorizontalAlignment.RIGHT);
        return s;
    }

    private CellStyle totalStyle(Workbook wb) {
        CellStyle s = wb.createCellStyle();
        Font f = wb.createFont();
        f.setBold(true);
        s.setFont(f);
        s.setFillForegroundColor(IndexedColors.GREY_25_PERCENT.getIndex());
        s.setFillPattern(FillPatternType.SOLID_FOREGROUND);
        s.setBorderTop(BorderStyle.MEDIUM);
        return s;
    }

    private void hRow(Sheet sheet, CellStyle hdr, String... cols) {
        Row row = sheet.createRow(0);
        for (int i = 0; i < cols.length; i++) {
            Cell c = row.createCell(i);
            c.setCellValue(cols[i]);
            c.setCellStyle(hdr);
        }
    }

    private static double bd(BigDecimal v) { return v == null ? 0 : v.doubleValue(); }

    private void sheetDiesel(Workbook wb, CellStyle hdr, CellStyle curr, CellStyle num, CellStyle tot,
                              List<DieselEquipamentoItem> data) {
        Sheet s = wb.createSheet("Diesel Mensal");
        hRow(s, hdr, "Código", "Fabricante", "Modelo", "Dias c/ Log", "Total Litros", "Valor Diesel");
        int r = 1; double sumL = 0, sumV = 0;
        for (DieselEquipamentoItem d : data) {
            Row row = s.createRow(r++);
            row.createCell(0).setCellValue(d.codigo());
            row.createCell(1).setCellValue(d.fabricante());
            row.createCell(2).setCellValue(d.modelo());
            row.createCell(3).setCellValue(d.diasComLancamento() == null ? 0 : d.diasComLancamento());
            cell(row, 4, bd(d.totalLitros()), num);
            cell(row, 5, bd(d.totalValor()), curr);
            sumL += bd(d.totalLitros()); sumV += bd(d.totalValor());
        }
        Row tr = s.createRow(r);
        totLabel(tr, tot, 0); blankTot(tr, tot, 1, 3);
        cell(tr, 4, sumL, num); cell(tr, 5, sumV, curr);
        for (int i = 0; i < 6; i++) s.autoSizeColumn(i);
    }

    private void sheetGastos(Workbook wb, CellStyle hdr, CellStyle curr, CellStyle tot,
                              List<GastoEquipamentoItem> data) {
        Sheet s = wb.createSheet("Gastos por Equip.");
        hRow(s, hdr, "Código", "Fabricante", "Modelo", "Despesas", "Diesel", "Total");
        int r = 1; double sumD = 0, sumDi = 0, sumT = 0;
        for (GastoEquipamentoItem d : data) {
            Row row = s.createRow(r++);
            row.createCell(0).setCellValue(d.codigo());
            row.createCell(1).setCellValue(d.fabricante());
            row.createCell(2).setCellValue(d.modelo());
            cell(row, 3, bd(d.totalDespesas()), curr);
            cell(row, 4, bd(d.totalDiesel()), curr);
            cell(row, 5, bd(d.totalGeral()), curr);
            sumD += bd(d.totalDespesas()); sumDi += bd(d.totalDiesel()); sumT += bd(d.totalGeral());
        }
        Row tr = s.createRow(r);
        totLabel(tr, tot, 0); blankTot(tr, tot, 1, 2);
        cell(tr, 3, sumD, curr); cell(tr, 4, sumDi, curr); cell(tr, 5, sumT, curr);
        for (int i = 0; i < 6; i++) s.autoSizeColumn(i);
    }

    private void sheetLucro(Workbook wb, CellStyle hdr, CellStyle curr, CellStyle tot,
                             List<LucroEquipamentoItem> data) {
        Sheet s = wb.createSheet("Lucro por Equip.");
        hRow(s, hdr, "Código", "Fabricante", "Modelo", "Receita", "Custo", "Lucro");
        int r = 1; double sumR = 0, sumC = 0, sumL = 0;
        for (LucroEquipamentoItem d : data) {
            Row row = s.createRow(r++);
            row.createCell(0).setCellValue(d.codigo());
            row.createCell(1).setCellValue(d.fabricante());
            row.createCell(2).setCellValue(d.modelo());
            cell(row, 3, bd(d.receita()), curr);
            cell(row, 4, bd(d.custoTotal()), curr);
            cell(row, 5, bd(d.lucro()), curr);
            sumR += bd(d.receita()); sumC += bd(d.custoTotal()); sumL += bd(d.lucro());
        }
        Row tr = s.createRow(r);
        totLabel(tr, tot, 0); blankTot(tr, tot, 1, 2);
        cell(tr, 3, sumR, curr); cell(tr, 4, sumC, curr); cell(tr, 5, sumL, curr);
        for (int i = 0; i < 6; i++) s.autoSizeColumn(i);
    }

    private void sheetUtilizacao(Workbook wb, CellStyle hdr, CellStyle num, CellStyle tot,
                                  List<UtilizacaoEquipamentoItem> data) {
        Sheet s = wb.createSheet("Utilização");
        hRow(s, hdr, "Código", "Fabricante", "Modelo", "Dias Ativos", "H. Normais", "H. Extras", "Total Horas");
        int r = 1; long sumD = 0; double sumHN = 0, sumHE = 0;
        for (UtilizacaoEquipamentoItem d : data) {
            Row row = s.createRow(r++);
            row.createCell(0).setCellValue(d.codigo());
            row.createCell(1).setCellValue(d.fabricante());
            row.createCell(2).setCellValue(d.modelo());
            row.createCell(3).setCellValue(d.diasAtivos() == null ? 0 : d.diasAtivos());
            cell(row, 4, bd(d.horasTrabalhadas()), num);
            cell(row, 5, bd(d.horasExtras()), num);
            cell(row, 6, bd(d.horasTrabalhadas()) + bd(d.horasExtras()), num);
            sumD  += (d.diasAtivos() == null ? 0 : d.diasAtivos());
            sumHN += bd(d.horasTrabalhadas()); sumHE += bd(d.horasExtras());
        }
        Row tr = s.createRow(r);
        totLabel(tr, tot, 0); blankTot(tr, tot, 1, 2);
        tr.createCell(3).setCellValue(sumD);
        cell(tr, 4, sumHN, num); cell(tr, 5, sumHE, num); cell(tr, 6, sumHN + sumHE, num);
        for (int i = 0; i < 7; i++) s.autoSizeColumn(i);
    }

    private void sheetFinanceiro(Workbook wb, CellStyle hdr, CellStyle curr, CellStyle tot,
                                  List<FinanceiroObraItem> data) {
        Sheet s = wb.createSheet("Financeiro por Obra");
        hRow(s, hdr, "Obra", "Receita", "Custo Operacional", "Lucro", "Margem %");
        int r = 1; double sumR = 0, sumC = 0, sumL = 0;
        for (FinanceiroObraItem d : data) {
            Row row = s.createRow(r++);
            row.createCell(0).setCellValue(d.obraNome());
            cell(row, 1, bd(d.receita()), curr);
            cell(row, 2, bd(d.custoOperacional()), curr);
            cell(row, 3, bd(d.lucro()), curr);
            double m = bd(d.receita()) > 0 ? bd(d.lucro()) / bd(d.receita()) * 100 : 0;
            row.createCell(4).setCellValue(String.format(Locale.ROOT, "%.1f%%", m));
            sumR += bd(d.receita()); sumC += bd(d.custoOperacional()); sumL += bd(d.lucro());
        }
        Row tr = s.createRow(r);
        totLabel(tr, tot, 0);
        cell(tr, 1, sumR, curr); cell(tr, 2, sumC, curr); cell(tr, 3, sumL, curr);
        tr.createCell(4).setCellStyle(tot);
        for (int i = 0; i < 5; i++) s.autoSizeColumn(i);
    }

    private void cell(Row row, int col, double val, CellStyle style) {
        Cell c = row.createCell(col);
        c.setCellValue(val);
        c.setCellStyle(style);
    }

    private void totLabel(Row row, CellStyle tot, int col) {
        Cell c = row.createCell(col);
        c.setCellValue("TOTAL");
        c.setCellStyle(tot);
    }

    private void blankTot(Row row, CellStyle tot, int from, int to) {
        for (int i = from; i <= to; i++) row.createCell(i).setCellStyle(tot);
    }

    // ─── PDF (OpenPDF / iText) ────────────────────────────────────────────────
    // Dependência: com.github.librepdf:openpdf:1.3.30

    private static final Color PDF_HEADER_BG = new Color(30, 58, 138);
    private static final Color PDF_ROW_ALT   = new Color(241, 245, 249);
    private static final Color PDF_TOTAL_BG  = new Color(226, 232, 240);

    public byte[] exportarPdf(String tipo, LocalDate inicio, LocalDate fim) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 30, 30, 40, 30);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, new Color(30, 58, 138));
            com.lowagie.text.Font subtitleFont =
                FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph(getTitulo(tipo), titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            Paragraph sub = new Paragraph("Período: " + formatPeriodo(inicio, fim), subtitleFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            switch (tipo) {
                case "diesel"          -> pdfDiesel(doc, relatorioService.diesel(inicio, fim));
                case "gastos"          -> pdfGastos(doc, relatorioService.gastos(inicio, fim));
                case "lucro"           -> pdfLucro(doc, relatorioService.lucro(inicio, fim));
                case "utilizacao"      -> pdfUtilizacao(doc, relatorioService.utilizacao(inicio, fim));
                case "financeiro-obra" -> pdfFinanceiro(doc, relatorioService.financeiroObra(inicio, fim));
                default -> throw new IllegalArgumentException("Tipo inválido: " + tipo);
            }

            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF", e);
        }
        return out.toByteArray();
    }

    private PdfPTable newTable(int cols) {
        PdfPTable t = new PdfPTable(cols);
        t.setWidthPercentage(100);
        t.setSpacingBefore(6);
        return t;
    }

    private void pdfHdr(PdfPTable t, String... cols) {
        com.lowagie.text.Font f = FontFactory.getFont(FontFactory.HELVETICA_BOLD, 9, Color.WHITE);
        for (String col : cols) {
            PdfPCell c = new PdfPCell(new Phrase(col, f));
            c.setBackgroundColor(PDF_HEADER_BG);
            c.setPadding(5);
            c.setHorizontalAlignment(Element.ALIGN_CENTER);
            t.addCell(c);
        }
    }

    private void pdfCell(PdfPTable t, String text, int align, boolean alt, boolean bold) {
        com.lowagie.text.Font f = bold
            ? FontFactory.getFont(FontFactory.HELVETICA_BOLD, 8, Color.BLACK)
            : FontFactory.getFont(FontFactory.HELVETICA, 8, Color.BLACK);
        PdfPCell c = new PdfPCell(new Phrase(text, f));
        c.setBackgroundColor(bold ? PDF_TOTAL_BG : (alt ? PDF_ROW_ALT : Color.WHITE));
        c.setPadding(4);
        c.setHorizontalAlignment(align);
        t.addCell(c);
    }

    private String brl(double v) {
        return String.format(new Locale("pt", "BR"), "R$ %,.2f", v);
    }

    private String n1(double v) {
        return String.format(Locale.ROOT, "%.1f", v);
    }

    private void pdfDiesel(Document doc, List<DieselEquipamentoItem> data) throws DocumentException {
        PdfPTable t = newTable(6);
        pdfHdr(t, "Código", "Fabricante", "Modelo", "Dias c/ Log", "Total Litros", "Valor Diesel");
        double sumL = 0, sumV = 0;
        for (int i = 0; i < data.size(); i++) {
            DieselEquipamentoItem d = data.get(i);
            boolean alt = i % 2 == 1;
            pdfCell(t, d.codigo(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, d.fabricante(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, d.modelo(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, String.valueOf(d.diasComLancamento() == null ? 0 : d.diasComLancamento()), Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, n1(bd(d.totalLitros())) + " L", Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, brl(bd(d.totalValor())), Element.ALIGN_RIGHT, alt, false);
            sumL += bd(d.totalLitros()); sumV += bd(d.totalValor());
        }
        pdfCell(t, "TOTAL", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_RIGHT, false, true);
        pdfCell(t, n1(sumL) + " L", Element.ALIGN_RIGHT, false, true);
        pdfCell(t, brl(sumV), Element.ALIGN_RIGHT, false, true);
        doc.add(t);
    }

    private void pdfGastos(Document doc, List<GastoEquipamentoItem> data) throws DocumentException {
        PdfPTable t = newTable(6);
        pdfHdr(t, "Código", "Fabricante", "Modelo", "Despesas", "Diesel", "Total");
        double sumD = 0, sumDi = 0, sumT = 0;
        for (int i = 0; i < data.size(); i++) {
            GastoEquipamentoItem d = data.get(i);
            boolean alt = i % 2 == 1;
            pdfCell(t, d.codigo(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, d.fabricante(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, d.modelo(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, brl(bd(d.totalDespesas())), Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, brl(bd(d.totalDiesel())), Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, brl(bd(d.totalGeral())), Element.ALIGN_RIGHT, alt, false);
            sumD += bd(d.totalDespesas()); sumDi += bd(d.totalDiesel()); sumT += bd(d.totalGeral());
        }
        pdfCell(t, "TOTAL", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_LEFT, false, true);
        pdfCell(t, brl(sumD), Element.ALIGN_RIGHT, false, true);
        pdfCell(t, brl(sumDi), Element.ALIGN_RIGHT, false, true);
        pdfCell(t, brl(sumT), Element.ALIGN_RIGHT, false, true);
        doc.add(t);
    }

    private void pdfLucro(Document doc, List<LucroEquipamentoItem> data) throws DocumentException {
        PdfPTable t = newTable(6);
        pdfHdr(t, "Código", "Fabricante", "Modelo", "Receita", "Custo", "Lucro");
        double sumR = 0, sumC = 0, sumL = 0;
        for (int i = 0; i < data.size(); i++) {
            LucroEquipamentoItem d = data.get(i);
            boolean alt = i % 2 == 1;
            pdfCell(t, d.codigo(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, d.fabricante(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, d.modelo(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, brl(bd(d.receita())), Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, brl(bd(d.custoTotal())), Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, brl(bd(d.lucro())), Element.ALIGN_RIGHT, alt, false);
            sumR += bd(d.receita()); sumC += bd(d.custoTotal()); sumL += bd(d.lucro());
        }
        pdfCell(t, "TOTAL", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_LEFT, false, true);
        pdfCell(t, brl(sumR), Element.ALIGN_RIGHT, false, true);
        pdfCell(t, brl(sumC), Element.ALIGN_RIGHT, false, true);
        pdfCell(t, brl(sumL), Element.ALIGN_RIGHT, false, true);
        doc.add(t);
    }

    private void pdfUtilizacao(Document doc, List<UtilizacaoEquipamentoItem> data) throws DocumentException {
        PdfPTable t = newTable(7);
        pdfHdr(t, "Código", "Fabricante", "Modelo", "Dias Ativos", "H. Normais", "H. Extras", "Total Horas");
        long sumD = 0; double sumHN = 0, sumHE = 0;
        for (int i = 0; i < data.size(); i++) {
            UtilizacaoEquipamentoItem d = data.get(i);
            boolean alt = i % 2 == 1;
            pdfCell(t, d.codigo(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, d.fabricante(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, d.modelo(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, String.valueOf(d.diasAtivos() == null ? 0 : d.diasAtivos()), Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, n1(bd(d.horasTrabalhadas())) + "h", Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, n1(bd(d.horasExtras())) + "h", Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, n1(bd(d.horasTrabalhadas()) + bd(d.horasExtras())) + "h", Element.ALIGN_RIGHT, alt, false);
            sumD  += (d.diasAtivos() == null ? 0 : d.diasAtivos());
            sumHN += bd(d.horasTrabalhadas()); sumHE += bd(d.horasExtras());
        }
        pdfCell(t, "TOTAL", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_LEFT, false, true);
        pdfCell(t, "", Element.ALIGN_LEFT, false, true);
        pdfCell(t, String.valueOf(sumD), Element.ALIGN_RIGHT, false, true);
        pdfCell(t, n1(sumHN) + "h", Element.ALIGN_RIGHT, false, true);
        pdfCell(t, n1(sumHE) + "h", Element.ALIGN_RIGHT, false, true);
        pdfCell(t, n1(sumHN + sumHE) + "h", Element.ALIGN_RIGHT, false, true);
        doc.add(t);
    }

    private void pdfFinanceiro(Document doc, List<FinanceiroObraItem> data) throws DocumentException {
        PdfPTable t = newTable(5);
        pdfHdr(t, "Obra", "Receita", "Custo Operacional", "Lucro", "Margem %");
        double sumR = 0, sumC = 0, sumL = 0;
        for (int i = 0; i < data.size(); i++) {
            FinanceiroObraItem d = data.get(i);
            boolean alt = i % 2 == 1;
            pdfCell(t, d.obraNome(), Element.ALIGN_LEFT, alt, false);
            pdfCell(t, brl(bd(d.receita())), Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, brl(bd(d.custoOperacional())), Element.ALIGN_RIGHT, alt, false);
            pdfCell(t, brl(bd(d.lucro())), Element.ALIGN_RIGHT, alt, false);
            double m = bd(d.receita()) > 0 ? bd(d.lucro()) / bd(d.receita()) * 100 : 0;
            pdfCell(t, n1(m) + "%", Element.ALIGN_RIGHT, alt, false);
            sumR += bd(d.receita()); sumC += bd(d.custoOperacional()); sumL += bd(d.lucro());
        }
        pdfCell(t, "TOTAL", Element.ALIGN_LEFT, false, true);
        pdfCell(t, brl(sumR), Element.ALIGN_RIGHT, false, true);
        pdfCell(t, brl(sumC), Element.ALIGN_RIGHT, false, true);
        pdfCell(t, brl(sumL), Element.ALIGN_RIGHT, false, true);
        pdfCell(t, "", Element.ALIGN_RIGHT, false, true);
        doc.add(t);
    }

    private String getTitulo(String tipo) {
        return switch (tipo) {
            case "diesel"          -> "Diesel Mensal";
            case "gastos"          -> "Gastos por Equipamento";
            case "lucro"           -> "Lucro por Equipamento";
            case "utilizacao"      -> "Utilização da Frota";
            case "financeiro-obra" -> "Financeiro por Obra";
            default -> tipo;
        };
    }

    private String formatPeriodo(LocalDate inicio, LocalDate fim) {
        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        return inicio.format(fmt) + " a " + fim.format(fmt);
    }
}
```

---

## Frontend

### RelatoriosPage.tsx

```tsx
// src/pages/relatorios/RelatoriosPage.tsx
import { useState } from 'react';
import { useQuery } from '@tanstack/react-query';
import api from '../../services/api';
import type {
  DieselEquipamentoItem, GastoEquipamentoItem, LucroEquipamentoItem,
  UtilizacaoEquipamentoItem, FinanceiroObraItem,
} from '../../types';
import {
  BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend,
  ResponsiveContainer, PieChart, Pie, Cell,
} from 'recharts';
import { FileSpreadsheet, FileText } from 'lucide-react';

type Tab = 'diesel' | 'gastos' | 'lucro' | 'utilizacao' | 'obra';

const TABS: { id: Tab; label: string }[] = [
  { id: 'diesel',     label: 'Diesel Mensal'       },
  { id: 'gastos',     label: 'Gastos por Equip.'   },
  { id: 'lucro',      label: 'Lucro por Equip.'    },
  { id: 'utilizacao', label: 'Utilização'          },
  { id: 'obra',       label: 'Financeiro por Obra' },
];

const PIE_COLORS = ['#3b82f6', '#10b981', '#f59e0b', '#ef4444', '#8b5cf6'];

function fmt(v: number | null | undefined) {
  if (v == null) return '—';
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL', maximumFractionDigits: 0 }).format(v);
}
function fmtN(v: number | null | undefined, decimais = 1) {
  if (v == null) return '—';
  return v.toFixed(decimais).replace('.', ',');
}

function defaultRange() {
  const fim = new Date();
  const inicio = new Date();
  inicio.setDate(inicio.getDate() - 30);
  return {
    inicio: inicio.toISOString().slice(0, 10),
    fim: fim.toISOString().slice(0, 10),
  };
}

function EmptyState() {
  return (
    <div className="flex flex-col items-center justify-center py-16 text-slate-500">
      <p className="text-sm">Nenhum dado encontrado para o período selecionado.</p>
      <p className="text-xs mt-1">Registre logs diários para visualizar os relatórios.</p>
    </div>
  );
}

const TAB_TO_API: Record<Tab, string> = {
  diesel:     'diesel',
  gastos:     'gastos',
  lucro:      'lucro',
  utilizacao: 'utilizacao',
  obra:       'financeiro-obra',
};

export default function RelatoriosPage() {
  const [tab, setTab] = useState<Tab>('diesel');
  const [range, setRange] = useState(defaultRange);
  const [exporting, setExporting] = useState<'excel' | 'pdf' | null>(null);

  const params = `inicio=${range.inicio}&fim=${range.fim}`;

  async function baixar(formato: 'excel' | 'pdf') {
    setExporting(formato);
    try {
      const tipo = TAB_TO_API[tab];
      const url = `/api/v1/relatorios/exportar/${formato}?tipo=${tipo}&${params}`;
      const res = await api.get(url, { responseType: 'blob' });
      const ext = formato === 'excel' ? 'xlsx' : 'pdf';
      const blob = new Blob([res.data], {
        type: res.headers['content-type'] as string ?? 'application/octet-stream',
      });
      const link = document.createElement('a');
      link.href = URL.createObjectURL(blob);
      link.download = `relatorio-${tipo}_${range.inicio}_${range.fim}.${ext}`;
      link.click();
      URL.revokeObjectURL(link.href);
    } finally {
      setExporting(null);
    }
  }

  const diesel = useQuery<DieselEquipamentoItem[]>({
    queryKey: ['rel-diesel', range],
    queryFn: () => api.get(`/api/v1/relatorios/diesel?${params}`).then(r => r.data),
    enabled: tab === 'diesel',
  });
  const gastos = useQuery<GastoEquipamentoItem[]>({
    queryKey: ['rel-gastos', range],
    queryFn: () => api.get(`/api/v1/relatorios/gastos?${params}`).then(r => r.data),
    enabled: tab === 'gastos',
  });
  const lucro = useQuery<LucroEquipamentoItem[]>({
    queryKey: ['rel-lucro', range],
    queryFn: () => api.get(`/api/v1/relatorios/lucro?${params}`).then(r => r.data),
    enabled: tab === 'lucro',
  });
  const utilizacao = useQuery<UtilizacaoEquipamentoItem[]>({
    queryKey: ['rel-utilizacao', range],
    queryFn: () => api.get(`/api/v1/relatorios/utilizacao?${params}`).then(r => r.data),
    enabled: tab === 'utilizacao',
  });
  const obra = useQuery<FinanceiroObraItem[]>({
    queryKey: ['rel-obra', range],
    queryFn: () => api.get(`/api/v1/relatorios/financeiro-obra?${params}`).then(r => r.data),
    enabled: tab === 'obra',
  });

  const isLoading = { diesel, gastos, lucro, utilizacao, obra }[tab].isLoading;

  return (
    <div className="space-y-6">
      <div>
        <h1 className="text-2xl font-bold text-gray-900">Relatórios</h1>
        <p className="text-slate-500 text-sm mt-1">Análise operacional e financeira da frota</p>
      </div>

      {/* Filtro de período + exportar */}
      <div className="flex flex-wrap items-center gap-4 bg-white border border-slate-200 rounded-xl px-4 py-3">
        <span className="text-slate-500 text-sm font-medium">Período:</span>
        <input
          type="date" value={range.inicio}
          onChange={e => setRange(r => ({ ...r, inicio: e.target.value }))}
          className="bg-white border border-gray-300 rounded-lg px-3 py-1.5 text-gray-900 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <span className="text-slate-500 text-sm">até</span>
        <input
          type="date" value={range.fim}
          onChange={e => setRange(r => ({ ...r, fim: e.target.value }))}
          className="bg-white border border-gray-300 rounded-lg px-3 py-1.5 text-gray-900 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <div className="ml-auto flex gap-2">
          <button
            onClick={() => baixar('excel')}
            disabled={exporting !== null}
            className="flex items-center gap-1.5 px-3 py-1.5 bg-emerald-600 hover:bg-emerald-700 disabled:opacity-50 text-white text-sm font-medium rounded-lg transition-colors"
          >
            <FileSpreadsheet size={15} />
            {exporting === 'excel' ? 'Gerando...' : 'Excel'}
          </button>
          <button
            onClick={() => baixar('pdf')}
            disabled={exporting !== null}
            className="flex items-center gap-1.5 px-3 py-1.5 bg-red-600 hover:bg-red-700 disabled:opacity-50 text-white text-sm font-medium rounded-lg transition-colors"
          >
            <FileText size={15} />
            {exporting === 'pdf' ? 'Gerando...' : 'PDF'}
          </button>
        </div>
      </div>

      {/* Tabs */}
      <div className="flex gap-1 bg-white border border-slate-200 rounded-xl p-1">
        {TABS.map(t => (
          <button key={t.id} onClick={() => setTab(t.id)}
            className={`flex-1 text-sm font-medium px-3 py-2 rounded-lg transition-colors ${
              tab === t.id
                ? 'bg-blue-600 text-white'
                : 'text-slate-500 hover:text-gray-900 hover:bg-gray-100'
            }`}>
            {t.label}
          </button>
        ))}
      </div>

      {isLoading ? (
        <div className="flex justify-center py-16">
          <div className="w-8 h-8 border-2 border-blue-500 border-t-transparent rounded-full animate-spin" />
        </div>
      ) : (
        <>
          {tab === 'diesel'     && <DieselTab     data={diesel.data     ?? []} />}
          {tab === 'gastos'     && <GastosTab     data={gastos.data     ?? []} />}
          {tab === 'lucro'      && <LucroTab      data={lucro.data      ?? []} />}
          {tab === 'utilizacao' && <UtilizacaoTab data={utilizacao.data ?? []} />}
          {tab === 'obra'       && <ObraTab       data={obra.data       ?? []} />}
        </>
      )}
    </div>
  );
}

/* ── Diesel ── */
function DieselTab({ data }: { data: DieselEquipamentoItem[] }) {
  if (!data.length) return <EmptyState />;
  const chartData = data.map(d => ({ name: d.codigo, Litros: +(d.totalLitros ?? 0).toFixed(1) }));
  return (
    <div className="space-y-6">
      <div className="bg-white border border-slate-200 rounded-xl p-4">
        <h3 className="text-gray-600 text-sm font-semibold mb-4">Consumo de Diesel por Equipamento (litros)</h3>
        <ResponsiveContainer width="100%" height={260}>
          <BarChart data={chartData} margin={{ top: 4, right: 16, left: 0, bottom: 4 }}>
            <CartesianGrid strokeDasharray="3 3" stroke="#334155" />
            <XAxis dataKey="name" tick={{ fill: '#94a3b8', fontSize: 11 }} />
            <YAxis tick={{ fill: '#94a3b8', fontSize: 11 }} />
            <Tooltip contentStyle={{ background: '#1e293b', border: '1px solid #334155', color: '#e2e8f0' }} />
            <Bar dataKey="Litros" fill="#f59e0b" radius={[4, 4, 0, 0]} />
          </BarChart>
        </ResponsiveContainer>
      </div>
      <div className="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wider">
                <th className="px-4 py-3 text-left">Código</th>
                <th className="px-4 py-3 text-left">Fabricante / Modelo</th>
                <th className="px-4 py-3 text-right">Dias com Log</th>
                <th className="px-4 py-3 text-right">Total Litros</th>
                <th className="px-4 py-3 text-right">Valor Diesel</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {data.map(d => (
                <tr key={d.codigo} className="hover:bg-slate-50">
                  <td className="px-4 py-3 font-mono font-semibold text-yellow-600">{d.codigo}</td>
                  <td className="px-4 py-3">
                    <div className="text-gray-900 font-medium">{d.fabricante}</div>
                    <div className="text-slate-500 text-xs">{d.modelo}</div>
                  </td>
                  <td className="px-4 py-3 text-right text-gray-600">{d.diasComLancamento}</td>
                  <td className="px-4 py-3 text-right font-medium text-yellow-600">{fmtN(d.totalLitros)} L</td>
                  <td className="px-4 py-3 text-right text-gray-600">{fmt(d.totalValor)}</td>
                </tr>
              ))}
            </tbody>
            <tfoot className="border-t border-gray-300">
              <tr className="text-gray-600 font-semibold text-sm">
                <td colSpan={3} className="px-4 py-3 text-slate-500">Total</td>
                <td className="px-4 py-3 text-right text-yellow-600">
                  {fmtN(data.reduce((s, d) => s + (d.totalLitros ?? 0), 0))} L
                </td>
                <td className="px-4 py-3 text-right">
                  {fmt(data.reduce((s, d) => s + (d.totalValor ?? 0), 0))}
                </td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>
    </div>
  );
}

/* ── Gastos ── */
function GastosTab({ data }: { data: GastoEquipamentoItem[] }) {
  if (!data.length) return <EmptyState />;
  const chartData = data.map(d => ({
    name: d.codigo,
    Despesas: +(d.totalDespesas ?? 0),
    Diesel: +(d.totalDiesel ?? 0),
  }));
  return (
    <div className="space-y-6">
      <div className="bg-white border border-slate-200 rounded-xl p-4">
        <h3 className="text-gray-600 text-sm font-semibold mb-4">Gastos por Equipamento (R$)</h3>
        <ResponsiveContainer width="100%" height={260}>
          <BarChart data={chartData} margin={{ top: 4, right: 16, left: 0, bottom: 4 }}>
            <CartesianGrid strokeDasharray="3 3" stroke="#334155" />
            <XAxis dataKey="name" tick={{ fill: '#94a3b8', fontSize: 11 }} />
            <YAxis tick={{ fill: '#94a3b8', fontSize: 11 }} tickFormatter={v => `${(v / 1000).toFixed(0)}k`} />
            <Tooltip contentStyle={{ background: '#1e293b', border: '1px solid #334155', color: '#e2e8f0' }}
              formatter={(v) => fmt(v as number)} />
            <Legend wrapperStyle={{ fontSize: 12, color: '#94a3b8' }} />
            <Bar dataKey="Despesas" fill="#ef4444" stackId="a" radius={[0, 0, 0, 0]} />
            <Bar dataKey="Diesel" fill="#f59e0b" stackId="a" radius={[4, 4, 0, 0]} />
          </BarChart>
        </ResponsiveContainer>
      </div>
      <div className="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wider">
                <th className="px-4 py-3 text-left">Código</th>
                <th className="px-4 py-3 text-left">Fabricante / Modelo</th>
                <th className="px-4 py-3 text-right">Despesas</th>
                <th className="px-4 py-3 text-right">Diesel</th>
                <th className="px-4 py-3 text-right">Total</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {data.map(d => (
                <tr key={d.codigo} className="hover:bg-slate-50">
                  <td className="px-4 py-3 font-mono font-semibold text-blue-600">{d.codigo}</td>
                  <td className="px-4 py-3">
                    <div className="text-gray-900 font-medium">{d.fabricante}</div>
                    <div className="text-slate-500 text-xs">{d.modelo}</div>
                  </td>
                  <td className="px-4 py-3 text-right text-red-600">{fmt(d.totalDespesas)}</td>
                  <td className="px-4 py-3 text-right text-yellow-600">{fmt(d.totalDiesel)}</td>
                  <td className="px-4 py-3 text-right font-semibold text-gray-900">{fmt(d.totalGeral)}</td>
                </tr>
              ))}
            </tbody>
            <tfoot className="border-t border-gray-300">
              <tr className="text-gray-600 font-semibold text-sm">
                <td colSpan={2} className="px-4 py-3 text-slate-500">Total</td>
                <td className="px-4 py-3 text-right text-red-600">{fmt(data.reduce((s, d) => s + (d.totalDespesas ?? 0), 0))}</td>
                <td className="px-4 py-3 text-right text-yellow-600">{fmt(data.reduce((s, d) => s + (d.totalDiesel ?? 0), 0))}</td>
                <td className="px-4 py-3 text-right text-gray-900">{fmt(data.reduce((s, d) => s + d.totalGeral, 0))}</td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>
    </div>
  );
}

/* ── Lucro ── */
function LucroTab({ data }: { data: LucroEquipamentoItem[] }) {
  if (!data.length) return <EmptyState />;
  const chartData = data.map(d => ({
    name: d.codigo,
    Receita: +(d.receita ?? 0),
    Custo: +(d.custoTotal ?? 0),
    Lucro: +(d.lucro ?? 0),
  }));
  return (
    <div className="space-y-6">
      <div className="bg-white border border-slate-200 rounded-xl p-4">
        <h3 className="text-gray-600 text-sm font-semibold mb-4">Receita x Custo x Lucro por Equipamento (R$)</h3>
        <ResponsiveContainer width="100%" height={260}>
          <BarChart data={chartData} margin={{ top: 4, right: 16, left: 0, bottom: 4 }}>
            <CartesianGrid strokeDasharray="3 3" stroke="#334155" />
            <XAxis dataKey="name" tick={{ fill: '#94a3b8', fontSize: 11 }} />
            <YAxis tick={{ fill: '#94a3b8', fontSize: 11 }} tickFormatter={v => `${(v / 1000).toFixed(0)}k`} />
            <Tooltip contentStyle={{ background: '#1e293b', border: '1px solid #334155', color: '#e2e8f0' }}
              formatter={(v) => fmt(v as number)} />
            <Legend wrapperStyle={{ fontSize: 12, color: '#94a3b8' }} />
            <Bar dataKey="Receita" fill="#10b981" radius={[4, 4, 0, 0]} />
            <Bar dataKey="Custo" fill="#ef4444" radius={[4, 4, 0, 0]} />
            <Bar dataKey="Lucro" fill="#3b82f6" radius={[4, 4, 0, 0]} />
          </BarChart>
        </ResponsiveContainer>
      </div>
      <div className="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wider">
                <th className="px-4 py-3 text-left">Código</th>
                <th className="px-4 py-3 text-left">Fabricante / Modelo</th>
                <th className="px-4 py-3 text-right">Receita</th>
                <th className="px-4 py-3 text-right">Custo</th>
                <th className="px-4 py-3 text-right">Lucro</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {data.map(d => (
                <tr key={d.codigo} className="hover:bg-slate-50">
                  <td className="px-4 py-3 font-mono font-semibold text-blue-600">{d.codigo}</td>
                  <td className="px-4 py-3">
                    <div className="text-gray-900 font-medium">{d.fabricante}</div>
                    <div className="text-slate-500 text-xs">{d.modelo}</div>
                  </td>
                  <td className="px-4 py-3 text-right text-emerald-600">{fmt(d.receita)}</td>
                  <td className="px-4 py-3 text-right text-red-600">{fmt(d.custoTotal)}</td>
                  <td className={`px-4 py-3 text-right font-semibold ${(d.lucro ?? 0) >= 0 ? 'text-emerald-600' : 'text-red-600'}`}>
                    {fmt(d.lucro)}
                  </td>
                </tr>
              ))}
            </tbody>
            <tfoot className="border-t border-gray-300">
              <tr className="text-gray-600 font-semibold text-sm">
                <td colSpan={2} className="px-4 py-3 text-slate-500">Total</td>
                <td className="px-4 py-3 text-right text-emerald-600">{fmt(data.reduce((s, d) => s + (d.receita ?? 0), 0))}</td>
                <td className="px-4 py-3 text-right text-red-600">{fmt(data.reduce((s, d) => s + d.custoTotal, 0))}</td>
                <td className="px-4 py-3 text-right text-emerald-600">{fmt(data.reduce((s, d) => s + (d.lucro ?? 0), 0))}</td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>
    </div>
  );
}

/* ── Utilização ── */
function UtilizacaoTab({ data }: { data: UtilizacaoEquipamentoItem[] }) {
  if (!data.length) return <EmptyState />;
  const chartData = data.map(d => ({
    name: d.codigo,
    'H. Normais': +(d.horasTrabalhadas ?? 0).toFixed(1),
    'H. Extras': +(d.horasExtras ?? 0).toFixed(1),
  }));
  return (
    <div className="space-y-6">
      <div className="bg-white border border-slate-200 rounded-xl p-4">
        <h3 className="text-gray-600 text-sm font-semibold mb-4">Dias Ativos e Horas Trabalhadas por Equipamento</h3>
        <ResponsiveContainer width="100%" height={260}>
          <BarChart data={chartData} margin={{ top: 4, right: 16, left: 0, bottom: 4 }}>
            <CartesianGrid strokeDasharray="3 3" stroke="#334155" />
            <XAxis dataKey="name" tick={{ fill: '#94a3b8', fontSize: 11 }} />
            <YAxis tick={{ fill: '#94a3b8', fontSize: 11 }} />
            <Tooltip contentStyle={{ background: '#1e293b', border: '1px solid #334155', color: '#e2e8f0' }} />
            <Legend wrapperStyle={{ fontSize: 12, color: '#94a3b8' }} />
            <Bar dataKey="H. Normais" fill="#3b82f6" stackId="h" radius={[0, 0, 0, 0]} />
            <Bar dataKey="H. Extras" fill="#8b5cf6" stackId="h" radius={[4, 4, 0, 0]} />
          </BarChart>
        </ResponsiveContainer>
      </div>
      <div className="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wider">
                <th className="px-4 py-3 text-left">Código</th>
                <th className="px-4 py-3 text-left">Fabricante / Modelo</th>
                <th className="px-4 py-3 text-right">Dias Ativos</th>
                <th className="px-4 py-3 text-right">Horas Normais</th>
                <th className="px-4 py-3 text-right">Horas Extras</th>
                <th className="px-4 py-3 text-right">Total Horas</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {data.map(d => (
                <tr key={d.codigo} className="hover:bg-slate-50">
                  <td className="px-4 py-3 font-mono font-semibold text-blue-600">{d.codigo}</td>
                  <td className="px-4 py-3">
                    <div className="text-gray-900 font-medium">{d.fabricante}</div>
                    <div className="text-slate-500 text-xs">{d.modelo}</div>
                  </td>
                  <td className="px-4 py-3 text-right text-gray-600">{d.diasAtivos}</td>
                  <td className="px-4 py-3 text-right text-blue-600">{fmtN(d.horasTrabalhadas)}h</td>
                  <td className="px-4 py-3 text-right text-purple-600">{fmtN(d.horasExtras)}h</td>
                  <td className="px-4 py-3 text-right font-semibold text-gray-900">
                    {fmtN((d.horasTrabalhadas ?? 0) + (d.horasExtras ?? 0))}h
                  </td>
                </tr>
              ))}
            </tbody>
            <tfoot className="border-t border-gray-300">
              <tr className="text-gray-600 font-semibold text-sm">
                <td colSpan={2} className="px-4 py-3 text-slate-500">Total</td>
                <td className="px-4 py-3 text-right">{data.reduce((s, d) => s + d.diasAtivos, 0)}</td>
                <td className="px-4 py-3 text-right text-blue-600">
                  {fmtN(data.reduce((s, d) => s + (d.horasTrabalhadas ?? 0), 0))}h
                </td>
                <td className="px-4 py-3 text-right text-purple-600">
                  {fmtN(data.reduce((s, d) => s + (d.horasExtras ?? 0), 0))}h
                </td>
                <td className="px-4 py-3 text-right text-gray-900">
                  {fmtN(data.reduce((s, d) => s + (d.horasTrabalhadas ?? 0) + (d.horasExtras ?? 0), 0))}h
                </td>
              </tr>
            </tfoot>
          </table>
        </div>
      </div>
    </div>
  );
}

/* ── Financeiro por Obra ── */
function ObraTab({ data }: { data: FinanceiroObraItem[] }) {
  if (!data.length) return <EmptyState />;
  const pieData = data.map(d => ({ name: d.obraNome, value: +(d.receita ?? 0) }));
  return (
    <div className="space-y-6">
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <div className="bg-white border border-slate-200 rounded-xl p-4">
          <h3 className="text-gray-600 text-sm font-semibold mb-4">Receita por Obra (R$)</h3>
          <ResponsiveContainer width="100%" height={220}>
            <PieChart>
              <Pie data={pieData} dataKey="value" nameKey="name" cx="50%" cy="50%" outerRadius={80}
                label={({ name, percent }) => `${name} ${((percent ?? 0) * 100).toFixed(0)}%`}>
                {pieData.map((_, i) => <Cell key={i} fill={PIE_COLORS[i % PIE_COLORS.length]} />)}
              </Pie>
              <Tooltip contentStyle={{ background: '#1e293b', border: '1px solid #334155', color: '#e2e8f0' }}
                formatter={(v) => fmt(v as number)} />
            </PieChart>
          </ResponsiveContainer>
        </div>
        <div className="bg-white border border-slate-200 rounded-xl p-4">
          <h3 className="text-gray-600 text-sm font-semibold mb-4">Receita x Custo x Lucro por Obra (R$)</h3>
          <ResponsiveContainer width="100%" height={220}>
            <BarChart
              data={data.map(d => ({
                name: d.obraNome,
                Receita: +(d.receita ?? 0),
                Custo: +d.custoOperacional,
                Lucro: +(d.lucro ?? 0),
              }))}
              margin={{ top: 4, right: 8, left: 0, bottom: 4 }}>
              <CartesianGrid strokeDasharray="3 3" stroke="#334155" />
              <XAxis dataKey="name" tick={{ fill: '#94a3b8', fontSize: 10 }} />
              <YAxis tick={{ fill: '#94a3b8', fontSize: 10 }} tickFormatter={v => `${(v / 1000).toFixed(0)}k`} />
              <Tooltip contentStyle={{ background: '#1e293b', border: '1px solid #334155', color: '#e2e8f0' }}
                formatter={(v) => fmt(v as number)} />
              <Legend wrapperStyle={{ fontSize: 11, color: '#94a3b8' }} />
              <Bar dataKey="Receita" fill="#10b981" radius={[4, 4, 0, 0]} />
              <Bar dataKey="Custo" fill="#ef4444" radius={[4, 4, 0, 0]} />
              <Bar dataKey="Lucro" fill="#3b82f6" radius={[4, 4, 0, 0]} />
            </BarChart>
          </ResponsiveContainer>
        </div>
      </div>
      <div className="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        <div className="overflow-x-auto">
          <table className="w-full text-sm">
            <thead>
              <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wider">
                <th className="px-4 py-3 text-left">Obra</th>
                <th className="px-4 py-3 text-right">Receita Operacional</th>
                <th className="px-4 py-3 text-right">Custo Operacional</th>
                <th className="px-4 py-3 text-right">Lucro</th>
                <th className="px-4 py-3 text-right">Margem</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {data.map(d => {
                const receita = d.receita ?? 0;
                const margem = receita > 0 ? ((d.lucro ?? 0) / receita * 100) : 0;
                return (
                  <tr key={d.obraNome} className="hover:bg-slate-50">
                    <td className="px-4 py-3 font-medium text-gray-900">{d.obraNome}</td>
                    <td className="px-4 py-3 text-right text-emerald-600">{fmt(d.receita)}</td>
                    <td className="px-4 py-3 text-right text-red-600">{fmt(d.custoOperacional)}</td>
                    <td className={`px-4 py-3 text-right font-semibold ${(d.lucro ?? 0) >= 0 ? 'text-emerald-600' : 'text-red-600'}`}>
                      {fmt(d.lucro)}
                    </td>
                    <td className={`px-4 py-3 text-right text-xs font-medium ${margem >= 0 ? 'text-gray-600' : 'text-red-600'}`}>
                      {margem.toFixed(1)}%
                    </td>
                  </tr>
                );
              })}
            </tbody>
            <tfoot className="border-t border-gray-300">
              <tr className="text-gray-600 font-semibold text-sm">
                <td className="px-4 py-3 text-slate-500">Total</td>
                <td className="px-4 py-3 text-right text-emerald-600">{fmt(data.reduce((s, d) => s + (d.receita ?? 0), 0))}</td>
                <td className="px-4 py-3 text-right text-red-600">{fmt(data.reduce((s, d) => s + d.custoOperacional, 0))}</td>
                <td className="px-4 py-3 text-right text-emerald-600">{fmt(data.reduce((s, d) => s + (d.lucro ?? 0), 0))}</td>
                <td className="px-4 py-3" />
              </tr>
            </tfoot>
          </table>
        </div>
      </div>
    </div>
  );
}
```

---

## Arquivos a criar

- `backend/src/main/java/br/com/erplocacao/dto/response/relatorio/DieselEquipamentoItem.java`
- `backend/src/main/java/br/com/erplocacao/dto/response/relatorio/GastoEquipamentoItem.java`
- `backend/src/main/java/br/com/erplocacao/dto/response/relatorio/LucroEquipamentoItem.java`
- `backend/src/main/java/br/com/erplocacao/dto/response/relatorio/UtilizacaoEquipamentoItem.java`
- `backend/src/main/java/br/com/erplocacao/dto/response/relatorio/FinanceiroObraItem.java`
- `backend/src/main/java/br/com/erplocacao/service/RelatorioService.java`
- `backend/src/main/java/br/com/erplocacao/service/RelatorioExportService.java`
- `backend/src/main/java/br/com/erplocacao/controller/RelatorioController.java`
- `frontend/src/pages/relatorios/RelatoriosPage.tsx`
