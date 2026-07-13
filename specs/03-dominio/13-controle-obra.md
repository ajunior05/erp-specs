# 13 — Controle por Obra (Medição)

> **IMPORTANTE**: Este módulo **não possui tabela própria**. Todo o dado é derivado de
> `LogDiarioEquipamento`, `ContratoLocacao` e `Cargo`. Não crie nenhuma migration para este módulo.

Rota frontend: `/medicao`  
Base da API: `/api/v1/controle-obra`  
RBAC: `ADMIN`, `OPERADOR`, `FINANCEIRO`

---

## Visão geral

O módulo consolida, por obra, o resultado operacional do período selecionado:

- **Faturamento** — soma de `receitaGanhos` dos logs da obra
- **Custo Diesel** — soma de `valorDiesel` dos logs
- **Custo Operacional** — soma de `despesas` dos logs
- **Custo Pessoal** — calculado por funcionário (regime CLT ou PJ), multiplicando custo-diário pelo
  número de dias distintos que ele apareceu nos logs da obra
- **Custo Total** = Diesel + Operacional + Pessoal
- **Lucro Líquido** = Faturamento − Custo Total
- **Margem (%)** = Lucro Líquido / Faturamento × 100

Cálculo do custo-diário de um funcionário (baseado no `Cargo`):

```
CLT: custoDiario = salarioBase × (1 + percInssPatronal + percRatFap + percTerceiros + 0.2466) / 22
PJ:  custoDiario = salarioBase / 22
```

Constantes:
- `CLT_EXTRA = 0.2466` (FGTS 8% + 1/12 férias + 1/3 férias + 13º)
- `DIAS_UTEIS_MES = 22`

---

## Backend

### DTO de resposta

**Arquivo:** `dto/response/ControleObraItem.java`

```java
package br.com.erplocacao.dto.response;

import java.math.BigDecimal;
import java.util.UUID;

public record ControleObraItem(
        UUID obraId,
        String obraNome,
        int contratosAtivos,
        BigDecimal receitaContratual,
        int qtdEquipamentos,
        int qtdFuncionarios,
        int diasComLog,
        BigDecimal faturamento,
        BigDecimal custoDiesel,
        BigDecimal custoOperacional,
        BigDecimal custoPessoal,
        BigDecimal custoTotal,
        BigDecimal lucroLiquido,
        Double margemPercent
) {}
```

---

### Query no LogDiarioEquipamentoRepository

Adicionar ao `LogDiarioEquipamentoRepository` (já existente):

```java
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
        @Param("inicio") LocalDate inicio,
        @Param("fim") LocalDate fim);
```

### Query no ContratoLocacaoRepository

Adicionar ao `ContratoLocacaoRepository` (já existente):

```java
@Query("""
        SELECT c.obraCliente.id, COUNT(c), COALESCE(SUM(c.valorMensal), 0)
        FROM ContratoLocacao c
        WHERE c.status IN :statuses
        GROUP BY c.obraCliente.id
        """)
List<Object[]> countAndSumByObra(@Param("statuses") List<StatusContrato> statuses);
```

---

### Service

**Arquivo:** `service/ControleObraService.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.entity.LogDiarioEquipamento;
import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.enums.StatusContrato;
import br.com.erplocacao.domain.repository.ContratoLocacaoRepository;
import br.com.erplocacao.domain.repository.LogDiarioEquipamentoRepository;
import br.com.erplocacao.dto.response.ControleObraItem;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.text.Normalizer;
import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

@Service
@RequiredArgsConstructor
public class ControleObraService {

    private final LogDiarioEquipamentoRepository logRepo;
    private final ContratoLocacaoRepository contratoRepo;

    // FGTS 8% + 1/12 férias + 1/3 férias + 13º
    private static final BigDecimal CLT_EXTRA = new BigDecimal("0.2466");
    private static final BigDecimal DIAS_UTEIS_MES = new BigDecimal("22");

    @Transactional(readOnly = true)
    public List<ControleObraItem> listar(UUID obraId, LocalDate inicio, LocalDate fim) {
        List<LogDiarioEquipamento> logs = logRepo.findForControleObra(inicio, fim);

        // Contratos ativos/vencendo agrupados por obra
        Map<UUID, BigDecimal[]> contratosMap = new HashMap<>();
        for (Object[] row : contratoRepo.countAndSumByObra(
                List.of(StatusContrato.ATIVO, StatusContrato.VENCENDO))) {
            UUID oid    = (UUID) row[0];
            long count  = ((Number) row[1]).longValue();
            BigDecimal soma = (BigDecimal) row[2];
            contratosMap.put(oid, new BigDecimal[]{BigDecimal.valueOf(count), soma});
        }

        // Agrupa logs por obra
        Map<UUID, List<LogDiarioEquipamento>> logsPorObra = logs.stream()
                .collect(Collectors.groupingBy(l -> l.getObraCliente().getId()));

        // Filtra por obraId se fornecido
        if (obraId != null) {
            logsPorObra = logsPorObra.entrySet().stream()
                    .filter(e -> e.getKey().equals(obraId))
                    .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));
        }

        List<ControleObraItem> result = new ArrayList<>();
        for (Map.Entry<UUID, List<LogDiarioEquipamento>> entry : logsPorObra.entrySet()) {
            UUID oid = entry.getKey();
            List<LogDiarioEquipamento> obraLogs = entry.getValue();
            String obraNome = obraLogs.get(0).getObraCliente().getNome();

            BigDecimal faturamento      = sum(obraLogs, LogDiarioEquipamento::getReceitaGanhos);
            BigDecimal custoDiesel      = sum(obraLogs, LogDiarioEquipamento::getValorDiesel);
            BigDecimal custoOperacional = sum(obraLogs, LogDiarioEquipamento::getDespesas);

            int qtdEquip  = (int) obraLogs.stream()
                    .map(l -> l.getEquipamento().getId()).distinct().count();
            int qtdFunc   = (int) obraLogs.stream()
                    .map(l -> l.getFuncionario().getId()).distinct().count();
            int diasComLog = (int) obraLogs.stream()
                    .map(LogDiarioEquipamento::getData).distinct().count();

            // Custo pessoal: por funcionário, conta dias distintos e calcula custo diário
            Map<UUID, FuncAgregado> funcAgregados = new LinkedHashMap<>();
            for (LogDiarioEquipamento l : obraLogs) {
                UUID fid = l.getFuncionario().getId();
                funcAgregados.computeIfAbsent(fid, k -> new FuncAgregado(
                        l.getFuncionario().getTipoRegime(),
                        l.getFuncionario().getCargo(),
                        new HashSet<>()
                )).dias.add(l.getData());
            }
            BigDecimal custoPessoal = funcAgregados.values().stream()
                    .map(fa -> custoDiario(fa.regime, fa.cargo)
                            .multiply(BigDecimal.valueOf(fa.dias.size())))
                    .reduce(BigDecimal.ZERO, BigDecimal::add);

            BigDecimal custoTotal   = custoDiesel.add(custoOperacional).add(custoPessoal);
            BigDecimal lucroLiquido = faturamento.subtract(custoTotal);
            Double margem = faturamento.compareTo(BigDecimal.ZERO) != 0
                    ? lucroLiquido.divide(faturamento, 4, RoundingMode.HALF_UP)
                              .multiply(BigDecimal.valueOf(100))
                              .doubleValue()
                    : null;

            BigDecimal[] contratos = contratosMap.getOrDefault(
                    oid, new BigDecimal[]{BigDecimal.ZERO, BigDecimal.ZERO});
            result.add(new ControleObraItem(
                    oid, obraNome,
                    contratos[0].intValue(), contratos[1],
                    qtdEquip, qtdFunc, diasComLog,
                    faturamento, custoDiesel, custoOperacional, custoPessoal,
                    custoTotal, lucroLiquido, margem
            ));
        }

        result.sort(Comparator.comparing(ControleObraItem::obraNome));
        return result;
    }

    /** Para exportação PDF: filtra por nome de obra com NFD (sem acentos). */
    public List<ControleObraItem> listarParaPdf(String obra, LocalDate inicio, LocalDate fim) {
        List<ControleObraItem> todos = listar(null, inicio, fim);
        String obraN = normalizar(obra);
        return obraN.isEmpty() ? todos : todos.stream()
                .filter(i -> normalizar(i.obraNome()).contains(obraN))
                .toList();
    }

    private BigDecimal custoDiario(Regime regime, Cargo c) {
        if (regime == Regime.CLT) {
            BigDecimal encargos = c.getPercInssPatronal()
                    .add(c.getPercRatFap())
                    .add(c.getPercTerceiros())
                    .add(CLT_EXTRA);
            return c.getSalarioBase()
                    .multiply(BigDecimal.ONE.add(encargos))
                    .divide(DIAS_UTEIS_MES, 2, RoundingMode.HALF_UP);
        } else {
            return c.getSalarioBase().divide(DIAS_UTEIS_MES, 2, RoundingMode.HALF_UP);
        }
    }

    private BigDecimal sum(List<LogDiarioEquipamento> logs,
                           java.util.function.Function<LogDiarioEquipamento, BigDecimal> getter) {
        return logs.stream()
                .map(getter)
                .filter(Objects::nonNull)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    private String normalizar(String s) {
        if (s == null || s.isBlank()) return "";
        return Normalizer.normalize(s, Normalizer.Form.NFD)
                .replaceAll("[\\p{InCombiningDiacriticalMarks}]", "")
                .replaceAll("[^a-zA-Z0-9\\s]", "")
                .toLowerCase()
                .trim();
    }

    private record FuncAgregado(Regime regime, Cargo cargo, Set<LocalDate> dias) {}
}
```

---

### PDF Service

**Arquivo:** `service/ControleObraPdfService.java`

10 colunas: Obra | Contr. | Equip. | Func. | Faturamento | Diesel | Pessoal | Custo Total | Lucro Líq. | Margem  
Widths: `{22, 6, 6, 6, 14, 13, 13, 14, 14, 8}`  
Formato BRL: `R$ %,.0f` (sem casas decimais)  
Formato %: `%.1f%%`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.dto.response.ControleObraItem;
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
public class ControleObraPdfService {

    private static final Color HEADER_BG = new Color(30, 58, 138);
    private static final Color ROW_ALT   = new Color(241, 245, 249);
    private static final DateTimeFormatter BR = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    public byte[] gerar(List<ControleObraItem> items, LocalDate inicio, LocalDate fim)
            throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 25, 25, 40, 25);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, HEADER_BG);
            com.lowagie.text.Font subFont =
                    FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph(
                    "Controle por Obra — Resultado Operacional", titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            String periodo = (inicio != null && fim != null)
                    ? inicio.format(BR) + " a " + fim.format(BR)
                    : "—";
            Paragraph sub = new Paragraph(
                    "Período: " + periodo + "   |   " + items.size() + " obra(s)", subFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            PdfPTable t = new PdfPTable(10);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{22, 6, 6, 6, 14, 13, 13, 14, 14, 8});

            addHeader(t, "Obra", "Contr.", "Equip.", "Func.",
                    "Faturamento", "Diesel", "Pessoal", "Custo Total", "Lucro Líq.", "Margem");

            for (int i = 0; i < items.size(); i++) {
                ControleObraItem row = items.get(i);
                boolean alt = i % 2 == 1;
                addCell(t, row.obraNome(),                         Element.ALIGN_LEFT,   alt, false);
                addCell(t, String.valueOf(row.contratosAtivos()),   Element.ALIGN_CENTER, alt, false);
                addCell(t, String.valueOf(row.qtdEquipamentos()),   Element.ALIGN_CENTER, alt, false);
                addCell(t, String.valueOf(row.qtdFuncionarios()),   Element.ALIGN_CENTER, alt, false);
                addCell(t, fmtBRL(row.faturamento()),              Element.ALIGN_RIGHT,  alt, false);
                addCell(t, fmtBRL(row.custoDiesel()),              Element.ALIGN_RIGHT,  alt, false);
                addCell(t, fmtBRL(row.custoPessoal()),             Element.ALIGN_RIGHT,  alt, false);
                addCell(t, fmtBRL(row.custoTotal()),               Element.ALIGN_RIGHT,  alt, false);
                addCell(t, fmtBRL(row.lucroLiquido()),             Element.ALIGN_RIGHT,  alt, true);
                addCell(t, fmtPct(row.margemPercent()),            Element.ALIGN_RIGHT,  alt, true);
            }

            doc.add(t);
            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF de controle de obra", e);
        }
        return out.toByteArray();
    }

    private String fmtBRL(BigDecimal v) {
        if (v == null) return "—";
        return String.format(Locale.of("pt", "BR"), "R$ %,.0f", v);
    }

    private String fmtPct(Double v) {
        if (v == null) return "—";
        return String.format(Locale.of("pt", "BR"), "%.1f%%", v);
    }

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

---

### Controller

**Arquivo:** `controller/ControleObraController.java`

> **CRÍTICO**: o endpoint `/exportar/pdf` DEVE ser declarado **ANTES** do `@GetMapping` principal
> (sem path). Caso contrário o Spring MVC interpreta "exportar" como `obraId` e a rota falha.

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.response.ControleObraItem;
import br.com.erplocacao.service.ControleObraService;
import br.com.erplocacao.service.ControleObraPdfService;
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
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/controle-obra")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR', 'FINANCEIRO')")
public class ControleObraController {

    private final ControleObraService service;
    private final ControleObraPdfService pdfService;

    // ATENÇÃO: /exportar/pdf ANTES do @GetMapping principal
    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String obra,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim)
            throws IOException {
        var lista = service.listarParaPdf(obra, inicio, fim);
        byte[] pdf = pdfService.gerar(lista, inicio, fim);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION,
                        "attachment; filename=\"controle-obra.pdf\"")
                .body(pdf);
    }

    @GetMapping
    public List<ControleObraItem> listar(
            @RequestParam(required = false) UUID obraId,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) {
        return service.listar(obraId, inicio, fim);
    }
}
```

**Notas:**
- `inicio` e `fim` são **obrigatórios** (sem `required = false`).
- `obra` no endpoint PDF tem `defaultValue = ""` (opcional para filtro).
- `obraId` no endpoint JSON é opcional (`required = false`).

---

## Frontend

### TypeScript type

Adicionar ao `frontend/src/types/index.ts`:

```typescript
export interface ControleObraItem {
  obraId: string;
  obraNome: string;
  contratosAtivos: number;
  receitaContratual: number;
  qtdEquipamentos: number;
  qtdFuncionarios: number;
  diasComLog: number;
  faturamento: number;
  custoDiesel: number;
  custoOperacional: number;
  custoPessoal: number;
  custoTotal: number;
  lucroLiquido: number;
  margemPercent: number | null;
}
```

### Rota

Registrar em `App.tsx` (ou onde ficam as rotas):

```tsx
<Route path="/medicao" element={<MedicaoPage />} />
```

### MedicaoPage

**Arquivo:** `frontend/src/pages/medicao/MedicaoPage.tsx`

Comportamento principal:
- Período padrão: primeiro dia do mês corrente até hoje
- `useQuery` com `queryKey: ['controle-obra', inicio, fim]` e `enabled: !!inicio && !!fim`
- Filtro de obra: NFD (sem acentos), client-side sobre `obraNome`
- Ordenação: todas as colunas, client-side, clicável
- `totais` (useMemo): agrega todos os campos numéricos de `filtrados`; `tfoot` renderizado apenas quando `filtrados.length > 1`
- Cores: `margemColor` — verde ≥ 20%, amarelo ≥ 5%, vermelho < 5%; `lucroColor` — verde se ≥ 0, vermelho se negativo
- KPI cards exibidos apenas quando `filtrados.length > 0`: Obras, Contratos Ativos, Equipamentos, Funcionários
- PDF: `GET /api/v1/controle-obra/exportar/pdf?inicio=&fim=&obra=`, `responseType: 'blob'`
- Colunas `Rec. Contrat.` e `Dias Log` ocultas em telas < lg (`hidden lg:table-cell`)
- Coluna `Op. Extra` oculta em telas < xl (`hidden xl:table-cell`)

```tsx
import { useState, useMemo } from 'react';
import { useQuery } from '@tanstack/react-query';
import api from '../../services/api';
import type { ControleObraItem } from '../../types';
import {
  TrendingUp, TrendingDown, ChevronUp, ChevronDown, ChevronsUpDown,
  Building2, FileText, Users, Wrench, Search, X,
} from 'lucide-react';
import type { ReactNode } from 'react';

function formatBRL(v?: number | null) {
  if (v == null) return '—';
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);
}

function formatPct(v?: number | null) {
  if (v == null) return '—';
  return v.toFixed(1) + '%';
}

function normalize(s: string): string {
  return s
    .normalize('NFD')
    .replace(/[̀-ͯ]/g, '')
    .replace(/[^a-z0-9\s]/gi, '')
    .toLowerCase()
    .trim();
}

type SortKey = keyof ControleObraItem;
type SortDir = 'asc' | 'desc';

function SortIcon({ col, sortKey, dir }: { col: SortKey; sortKey: SortKey; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-600" />;
  return dir === 'asc'
    ? <ChevronUp size={12} className="text-blue-600" />
    : <ChevronDown size={12} className="text-blue-600" />;
}

function hoje() { return new Date().toISOString().slice(0, 10); }
function primeiroDiaMes() {
  const d = new Date();
  return new Date(d.getFullYear(), d.getMonth(), 1).toISOString().slice(0, 10);
}

export default function MedicaoPage() {
  const [inicio, setInicio]       = useState(primeiroDiaMes());
  const [fim, setFim]             = useState(hoje());
  const [filtroObra, setFiltroObra] = useState('');
  const [sortKey, setSortKey]     = useState<SortKey>('obraNome');
  const [sortDir, setSortDir]     = useState<SortDir>('asc');
  const [exporting, setExporting] = useState(false);

  const { data: items = [], isFetching } = useQuery<ControleObraItem[]>({
    queryKey: ['controle-obra', inicio, fim],
    queryFn: () => {
      const params = new URLSearchParams({ inicio, fim });
      return api.get(`/api/v1/controle-obra?${params}`).then(r => r.data);
    },
    enabled: !!inicio && !!fim,
  });

  function toggleSort(key: SortKey) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  const filtrados = useMemo(() => {
    const n = normalize(filtroObra);
    if (n === '') return items;
    return items.filter(i => normalize(i.obraNome).includes(n));
  }, [items, filtroObra]);

  const sorted = useMemo(() => {
    return [...filtrados].sort((a, b) => {
      const av = a[sortKey] ?? '';
      const bv = b[sortKey] ?? '';
      const cmp = av < bv ? -1 : av > bv ? 1 : 0;
      return sortDir === 'asc' ? cmp : -cmp;
    });
  }, [filtrados, sortKey, sortDir]);

  const totais = useMemo<Partial<ControleObraItem>>(() => {
    if (!filtrados.length) return {};
    const sum = (k: keyof ControleObraItem) =>
      filtrados.reduce((acc, i) => acc + ((i[k] as number) ?? 0), 0);
    const faturamento = sum('faturamento');
    const custoTotal  = sum('custoTotal');
    const lucro       = faturamento - custoTotal;
    return {
      contratosAtivos:  sum('contratosAtivos'),
      receitaContratual: sum('receitaContratual'),
      qtdEquipamentos:  sum('qtdEquipamentos'),
      qtdFuncionarios:  sum('qtdFuncionarios'),
      diasComLog:       sum('diasComLog'),
      faturamento,
      custoDiesel:      sum('custoDiesel'),
      custoOperacional: sum('custoOperacional'),
      custoPessoal:     sum('custoPessoal'),
      custoTotal,
      lucroLiquido:     lucro,
      margemPercent:    faturamento ? (lucro / faturamento) * 100 : null,
    };
  }, [filtrados]);

  async function exportarPdf() {
    setExporting(true);
    try {
      const params = new URLSearchParams({ inicio, fim, obra: filtroObra });
      const res = await api.get(
        `/api/v1/controle-obra/exportar/pdf?${params}`,
        { responseType: 'blob' }
      );
      const url = URL.createObjectURL(res.data);
      const a   = document.createElement('a');
      a.href     = url;
      a.download = 'controle-obra.pdf';
      a.click();
      URL.revokeObjectURL(url);
    } finally {
      setExporting(false);
    }
  }

  function th(label: string, key: SortKey, align = 'text-right') {
    return (
      <th
        className={`px-2 py-3 ${align} cursor-pointer select-none whitespace-nowrap`}
        onClick={() => toggleSort(key)}
      >
        <span className="inline-flex items-center gap-1">
          {label}
          <SortIcon col={key} sortKey={sortKey} dir={sortDir} />
        </span>
      </th>
    );
  }

  const margemColor = (m?: number | null) => {
    if (m == null) return 'text-slate-500';
    if (m >= 20) return 'text-emerald-600';
    if (m >= 5)  return 'text-yellow-600';
    return 'text-red-600';
  };

  const lucroColor = (v?: number | null) => {
    if (v == null) return 'text-slate-500';
    return v >= 0 ? 'text-emerald-600' : 'text-red-600';
  };

  const temFiltroObra = filtroObra !== '';

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-xl font-bold text-gray-900">Controle por Obra</h1>
          <p className="text-slate-500 text-sm mt-0.5">
            Resultado operacional consolidado por obra
          </p>
        </div>
      </div>

      {/* Filtros */}
      <div className="flex flex-wrap items-end gap-3 bg-white rounded-xl p-4 border border-slate-200 shadow-sm">
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Período início</label>
          <input
            type="date"
            value={inicio}
            onChange={e => setInicio(e.target.value)}
            className="bg-white border border-gray-300 rounded-lg px-3 py-2 text-sm text-gray-900 focus:outline-none focus:border-blue-500"
          />
        </div>
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Período fim</label>
          <input
            type="date"
            value={fim}
            onChange={e => setFim(e.target.value)}
            className="bg-white border border-gray-300 rounded-lg px-3 py-2 text-sm text-gray-900 focus:outline-none focus:border-blue-500"
          />
        </div>
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Obra</label>
          <div className="relative">
            <Search
              size={13}
              className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 pointer-events-none"
            />
            <input
              value={filtroObra}
              onChange={e => setFiltroObra(e.target.value)}
              placeholder="Buscar por nome da obra…"
              className="pl-8 pr-3 py-2 text-sm bg-white border border-gray-300 rounded-lg text-gray-900 focus:outline-none focus:border-blue-500 w-60"
            />
          </div>
        </div>
        {temFiltroObra && (
          <button
            onClick={() => setFiltroObra('')}
            className="flex items-center gap-1 pb-0.5 text-sm text-slate-500 hover:text-gray-900 transition-colors"
          >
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

      {/* KPI cards */}
      {filtrados.length > 0 && (
        <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
          <KpiCard
            icon={<Building2 size={20} />}
            label="Obras"
            value={String(filtrados.length)}
            color="blue"
          />
          <KpiCard
            icon={<FileText size={20} />}
            label="Contratos Ativos"
            value={String(totais.contratosAtivos ?? 0)}
            color="purple"
          />
          <KpiCard
            icon={<Wrench size={20} />}
            label="Equipamentos"
            value={String(totais.qtdEquipamentos ?? 0)}
            color="amber"
          />
          <KpiCard
            icon={<Users size={20} />}
            label="Funcionários"
            value={String(totais.qtdFuncionarios ?? 0)}
            color="teal"
          />
        </div>
      )}

      {isFetching ? (
        <div className="flex justify-center py-12">
          <div className="w-8 h-8 border-2 border-blue-500 border-t-transparent rounded-full animate-spin" />
        </div>
      ) : (
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div className="overflow-x-auto">
            <table className="w-full text-xs">
              <thead>
                <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wider">
                  {th('Obra', 'obraNome', 'text-left')}
                  {th('Contr.', 'contratosAtivos')}
                  <th
                    className="hidden lg:table-cell px-2 py-3 text-right cursor-pointer select-none whitespace-nowrap"
                    onClick={() => toggleSort('receitaContratual')}
                  >
                    <span className="inline-flex items-center gap-1">
                      Rec. Contrat.
                      <SortIcon col="receitaContratual" sortKey={sortKey} dir={sortDir} />
                    </span>
                  </th>
                  {th('Equip.', 'qtdEquipamentos')}
                  {th('Func.', 'qtdFuncionarios')}
                  <th
                    className="hidden lg:table-cell px-2 py-3 text-right cursor-pointer select-none whitespace-nowrap"
                    onClick={() => toggleSort('diasComLog')}
                  >
                    <span className="inline-flex items-center gap-1">
                      Dias Log
                      <SortIcon col="diasComLog" sortKey={sortKey} dir={sortDir} />
                    </span>
                  </th>
                  {th('Faturamento', 'faturamento')}
                  {th('Diesel', 'custoDiesel')}
                  <th
                    className="hidden xl:table-cell px-2 py-3 text-right cursor-pointer select-none whitespace-nowrap"
                    onClick={() => toggleSort('custoOperacional')}
                  >
                    <span className="inline-flex items-center gap-1">
                      Op. Extra
                      <SortIcon col="custoOperacional" sortKey={sortKey} dir={sortDir} />
                    </span>
                  </th>
                  {th('Pessoal', 'custoPessoal')}
                  {th('Custo Total', 'custoTotal')}
                  {th('Lucro Líq.', 'lucroLiquido')}
                  {th('Margem', 'margemPercent')}
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {sorted.map(row => (
                  <tr key={row.obraId} className="hover:bg-slate-50 transition-colors">
                    <td className="px-2 py-2 font-medium text-gray-900">{row.obraNome}</td>
                    <td className="px-2 py-2 text-right text-gray-600">{row.contratosAtivos}</td>
                    <td className="hidden lg:table-cell px-2 py-2 text-right text-gray-600">
                      {formatBRL(row.receitaContratual)}
                    </td>
                    <td className="px-2 py-2 text-right text-gray-600">{row.qtdEquipamentos}</td>
                    <td className="px-2 py-2 text-right text-gray-600">{row.qtdFuncionarios}</td>
                    <td className="hidden lg:table-cell px-2 py-2 text-right text-gray-600">
                      {row.diasComLog}
                    </td>
                    <td className="px-2 py-2 text-right text-emerald-600">
                      {formatBRL(row.faturamento)}
                    </td>
                    <td className="px-2 py-2 text-right text-red-600">
                      {formatBRL(row.custoDiesel)}
                    </td>
                    <td className="hidden xl:table-cell px-2 py-2 text-right text-red-600">
                      {formatBRL(row.custoOperacional)}
                    </td>
                    <td className="px-2 py-2 text-right text-orange-600">
                      {formatBRL(row.custoPessoal)}
                    </td>
                    <td className="px-2 py-2 text-right text-red-600 font-medium">
                      {formatBRL(row.custoTotal)}
                    </td>
                    <td className={`px-2 py-2 text-right font-semibold ${lucroColor(row.lucroLiquido)}`}>
                      <span className="inline-flex items-center gap-1 justify-end">
                        {(row.lucroLiquido ?? 0) >= 0
                          ? <TrendingUp size={12} />
                          : <TrendingDown size={12} />}
                        {formatBRL(row.lucroLiquido)}
                      </span>
                    </td>
                    <td className={`px-2 py-2 text-right font-semibold ${margemColor(row.margemPercent)}`}>
                      {formatPct(row.margemPercent)}
                    </td>
                  </tr>
                ))}
              </tbody>
              {filtrados.length > 1 && (
                <tfoot>
                  <tr className="border-t-2 border-gray-300 bg-slate-100 text-xs font-semibold">
                    <td className="px-2 py-2 text-gray-600 uppercase tracking-wider">Total</td>
                    <td className="px-2 py-2 text-right text-gray-600">
                      {totais.contratosAtivos}
                    </td>
                    <td className="hidden lg:table-cell px-2 py-2 text-right text-gray-600">
                      {formatBRL(totais.receitaContratual)}
                    </td>
                    <td className="px-2 py-2 text-right text-gray-600">
                      {totais.qtdEquipamentos}
                    </td>
                    <td className="px-2 py-2 text-right text-gray-600">
                      {totais.qtdFuncionarios}
                    </td>
                    <td className="hidden lg:table-cell px-2 py-2 text-right text-gray-600">
                      {totais.diasComLog}
                    </td>
                    <td className="px-2 py-2 text-right text-emerald-600">
                      {formatBRL(totais.faturamento)}
                    </td>
                    <td className="px-2 py-2 text-right text-red-600">
                      {formatBRL(totais.custoDiesel)}
                    </td>
                    <td className="hidden xl:table-cell px-2 py-2 text-right text-red-600">
                      {formatBRL(totais.custoOperacional)}
                    </td>
                    <td className="px-2 py-2 text-right text-orange-600">
                      {formatBRL(totais.custoPessoal)}
                    </td>
                    <td className="px-2 py-2 text-right text-red-600">
                      {formatBRL(totais.custoTotal)}
                    </td>
                    <td className={`px-2 py-2 text-right ${lucroColor(totais.lucroLiquido)}`}>
                      {formatBRL(totais.lucroLiquido)}
                    </td>
                    <td className={`px-2 py-2 text-right ${margemColor(totais.margemPercent)}`}>
                      {formatPct(totais.margemPercent)}
                    </td>
                  </tr>
                </tfoot>
              )}
            </table>
            {sorted.length === 0 && !isFetching && (
              <div className="text-center py-12 text-slate-500">
                Nenhum dado para o período selecionado
              </div>
            )}
          </div>
        </div>
      )}
    </div>
  );
}

function KpiCard({
  icon, label, value, color,
}: {
  icon: ReactNode;
  label: string;
  value: string;
  color: 'blue' | 'purple' | 'amber' | 'teal';
}) {
  const colors = {
    blue:   'bg-blue-50 border-blue-200 text-blue-700',
    purple: 'bg-purple-50 border-purple-200 text-purple-700',
    amber:  'bg-amber-50 border-amber-200 text-amber-700',
    teal:   'bg-teal-50 border-teal-200 text-teal-700',
  };
  return (
    <div className={`rounded-xl border p-4 flex items-center gap-3 ${colors[color]}`}>
      <div className="opacity-80">{icon}</div>
      <div>
        <div className="text-2xl font-bold text-gray-900">{value}</div>
        <div className="text-xs font-medium">{label}</div>
      </div>
    </div>
  );
}
```

---

## Arquivos a criar

```
backend/src/main/java/br/com/erplocacao/
  dto/response/
    ControleObraItem.java                    ← record de resposta (14 campos)
  service/
    ControleObraService.java                 ← lógica de cálculo CLT/PJ
    ControleObraPdfService.java              ← PDF A4 landscape, 10 colunas
  controller/
    ControleObraController.java              ← /api/v1/controle-obra

  # Queries adicionais (nos repositórios já existentes):
  domain/repository/
    LogDiarioEquipamentoRepository.java      ← adicionar findForControleObra()
    ContratoLocacaoRepository.java           ← adicionar countAndSumByObra()

frontend/src/
  types/index.ts                             ← adicionar interface ControleObraItem
  pages/medicao/
    MedicaoPage.tsx                          ← rota /medicao
```

> **Sem migration**: este módulo não possui tabela própria. Nenhum arquivo `V*.sql` deve ser criado.
