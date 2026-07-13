# Padrões de Exportação — ERP Locação

Descreve o padrão completo para exportação de dados em PDF (OpenPDF) e Excel (Apache POI),
incluindo estrutura do serviço, endpoint no controller e botão no frontend.

---

## Dependências necessárias

```xml
<!-- PDF (OpenPDF — fork do iText 2.x, licença LGPL) -->
<dependency>
  <groupId>com.github.librepdf</groupId>
  <artifactId>openpdf</artifactId>
  <version>1.3.43</version>
</dependency>

<!-- Excel (Apache POI) -->
<dependency>
  <groupId>org.apache.poi</groupId>
  <artifactId>poi-ooxml</artifactId>
  <version>5.3.0</version>
</dependency>
```

Ambas já estão no `pom.xml` padrão do projeto.

---

## Template completo de um PdfService

O exemplo abaixo é o `FuncionarioPdfService.java`. Use-o como template para qualquer novo
serviço de PDF.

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

    // Cores padrão do projeto
    private static final Color HEADER_BG = new Color(30, 58, 138);   // azul escuro (#1e3a8a)
    private static final Color ROW_ALT   = new Color(241, 245, 249); // slate-100 (#f1f5f9)
    private static final DateTimeFormatter BR = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    public byte[] gerar(List<Funcionario> funcionarios) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        // A4 landscape, margens: left=30, right=30, top=40, bottom=30
        Document doc = new Document(PageSize.A4.rotate(), 30, 30, 40, 30);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            // — Cabeçalho do documento ——————————————————————————————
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

            // — Tabela ——————————————————————————————————————————————
            // 7 colunas; larguras relativas em float[]
            PdfPTable t = new PdfPTable(7);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{8, 28, 18, 8, 10, 10, 10});

            // Header row
            addHeader(t, "Matrícula", "Nome Completo", "Cargo",
                         "Regime", "Status", "Admissão", "Demissão");

            // Data rows
            for (int i = 0; i < funcionarios.size(); i++) {
                Funcionario f = funcionarios.get(i);
                boolean alt = i % 2 == 1; // zebra striping
                addCell(t, f.getMatricula(),                                   Element.ALIGN_LEFT,   alt, false);
                addCell(t, f.getNomeCompleto(),                                 Element.ALIGN_LEFT,   alt, false);
                addCell(t, f.getCargo() != null ? f.getCargo().getNome() : "", Element.ALIGN_LEFT,   alt, false);
                addCell(t, f.getTipoRegime() != null ? f.getTipoRegime().name() : "", Element.ALIGN_CENTER, alt, false);
                addCell(t, f.getStatus() != null ? f.getStatus().name() : "",  Element.ALIGN_CENTER, alt, false);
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

    // ——— helpers ———————————————————————————————————————————————————

    private void addHeader(PdfPTable t, String... cols) {
        com.lowagie.text.Font f =
            FontFactory.getFont(FontFactory.HELVETICA_BOLD, 9, Color.WHITE);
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

**Regras do PdfService:**
- Sempre `PageSize.A4.rotate()` (landscape) para tabelas com muitas colunas.
- Margens padrão: `30, 30, 40, 30` (left, right, top, bottom).
- Cor do cabeçalho da tabela: `new Color(30, 58, 138)` — azul `#1e3a8a`.
- Zebra striping: linhas pares brancas, ímpares `new Color(241, 245, 249)` — slate-100.
- Font size header: 9pt bold branco; cells: 8pt normal.
- Sempre retornar `byte[]`.
- Sempre converter `null` para string vazia ou "—".
- Data formatada com `DateTimeFormatter.ofPattern("dd/MM/yyyy")`.
- O service NÃO acessa o banco diretamente — recebe a lista pronta do controller via service.

---

## Endpoint no controller

**CRITICAL:** O endpoint de exportação `/exportar/pdf` DEVE ser declarado ANTES do
`@GetMapping("/{id}")` para não ser tratado como path variable.

```java
@RestController
@RequestMapping("/api/v1/funcionarios")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMIN')")
public class FuncionarioController {

    private final FuncionarioService funcionarioService;
    private final FuncionarioPdfService funcionarioPdfService;

    // 1. Listagem padrão
    @GetMapping
    public Page<FuncionarioResponse> listar(
            @PageableDefault(size = 10, sort = "nomeCompleto") Pageable pageable) {
        return funcionarioService.listar(pageable).map(FuncionarioResponse::from);
    }

    // 2. EXPORTAÇÃO — ANTES de /{id} para não conflitar
    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String nome,
            @RequestParam(defaultValue = "") String matricula) throws IOException {
        List<Funcionario> lista = funcionarioService.listarFiltrados(nome, matricula);
        byte[] pdf = funcionarioPdfService.gerar(lista);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION,
                        "attachment; filename=\"funcionarios.pdf\"")
                .body(pdf);
    }

    // 3. Busca por ID — DEPOIS das rotas estáticas
    @GetMapping("/{id}")
    public FuncionarioResponse buscar(@PathVariable UUID id) {
        return FuncionarioResponse.from(funcionarioService.buscarPorId(id));
    }

    // ... restante do CRUD
}
```

**Regras do endpoint:**
- `MediaType.APPLICATION_PDF` como content-type.
- `Content-Disposition: attachment; filename="recurso.pdf"` para forçar download.
- `@RequestParam(defaultValue = "")` para os filtros — mesmos filtros da tela.
- O service de negócio tem método `listarFiltrados(filtros...)` que retorna `List<Entidade>`.
- Declarar o endpoint `/exportar/pdf` ANTES de `/{id}` no arquivo Java.

---

## Botão de exportar PDF no frontend

O botão fica sempre no card de filtros, alinhado à direita com `ml-auto`.

```tsx
import { FileText } from 'lucide-react';

// State
const [exporting, setExporting] = useState(false);

// Handler — repassa filtros ativos como query params
async function exportarPdf() {
  setExporting(true);
  try {
    const params = new URLSearchParams({
      nome: filtroNome,
      matricula: filtroMatricula,
    });
    const res = await api.get(
      `/api/v1/funcionarios/exportar/pdf?${params}`,
      { responseType: 'blob' }   // OBRIGATÓRIO para binário
    );
    const url = URL.createObjectURL(res.data);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'funcionarios.pdf';
    a.click();
    URL.revokeObjectURL(url);    // libera memória
  } finally {
    setExporting(false);
  }
}

// JSX — dentro do card de filtros
<div className="flex flex-wrap items-end gap-3 bg-white rounded-xl p-4 border border-slate-200 shadow-sm">
  {/* ... campos de filtro ... */}

  {/* Botão PDF alinhado à direita */}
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
```

**Regras do botão:**
- Cor sempre `bg-red-600` (padrão PDF no projeto).
- `disabled` quando `exporting === true` ou quando não há dados (`sorted.length === 0`).
- Texto muda para `'Gerando…'` durante o processamento.
- `responseType: 'blob'` obrigatório na chamada axios.
- Repassa os filtros ativos da tela como query params.
- `URL.revokeObjectURL(url)` após o click para não vazar memória.
- Fica dentro do card de filtros, não no header da página.

---

## Padrão para exportação Excel (Apache POI)

```java
// Em RelatorioExportService.java ou similar
import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

public byte[] gerarExcel(List<MinhaEntidade> dados) throws IOException {
    try (Workbook wb = new XSSFWorkbook();
         ByteArrayOutputStream out = new ByteArrayOutputStream()) {

        Sheet sheet = wb.createSheet("Dados");

        // Estilo para header
        CellStyle headerStyle = wb.createCellStyle();
        Font headerFont = wb.createFont();
        headerFont.setBold(true);
        headerFont.setColor(IndexedColors.WHITE.getIndex());
        headerStyle.setFont(headerFont);
        headerStyle.setFillForegroundColor(IndexedColors.DARK_BLUE.getIndex());
        headerStyle.setFillPattern(FillPatternType.SOLID_FOREGROUND);

        // Linha de header
        Row header = sheet.createRow(0);
        String[] cols = { "ID", "Nome", "Status" };
        for (int i = 0; i < cols.length; i++) {
            Cell cell = header.createCell(i);
            cell.setCellValue(cols[i]);
            cell.setCellStyle(headerStyle);
        }

        // Linhas de dados
        int rowNum = 1;
        for (MinhaEntidade item : dados) {
            Row row = sheet.createRow(rowNum++);
            row.createCell(0).setCellValue(item.getId().toString());
            row.createCell(1).setCellValue(item.getNome());
            row.createCell(2).setCellValue(item.getStatus().name());
        }

        // Auto-ajusta largura das colunas
        for (int i = 0; i < cols.length; i++) {
            sheet.autoSizeColumn(i);
        }

        wb.write(out);
        return out.toByteArray();
    }
}
```

Endpoint no controller para Excel:

```java
@GetMapping("/exportar/excel")
public ResponseEntity<byte[]> exportarExcel(...) throws IOException {
    byte[] excel = meuExcelService.gerar(lista);
    return ResponseEntity.ok()
        .contentType(MediaType.parseMediaType(
            "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"))
        .header(HttpHeaders.CONTENT_DISPOSITION,
                "attachment; filename=\"dados.xlsx\"")
        .body(excel);
}
```

---

## Arquivos a criar por módulo de exportação

```
backend:
  service/<Recurso>PdfService.java
  service/<Recurso>ExcelService.java   (se tiver Excel)

frontend:
  (código inline na página, sem arquivo separado)
```
