# Módulo Equipamento — spec completa para recriação do zero

Cobre a entidade `Equipamento`, os três enums relacionados (`CategoriaEquipamento`, `TipoEquipamento`,
`StatusEquipamento`), repositório, serviço (soft delete = PARADO, filtros), serviço de PDF (OpenPDF,
A4 paisagem, 7 colunas), controller com endpoints de PDF e `/disponiveis`, todos os DTOs e a página
React `EquipamentosPage.tsx`.

---

## 1. Enums

### `CategoriaEquipamento.java`
```java
package br.com.erplocacao.domain.enums;

public enum CategoriaEquipamento {
    EQUIPAMENTO, CAMINHAO, VEICULO_APOIO
}
```

### `TipoEquipamento.java`
```java
package br.com.erplocacao.domain.enums;

public enum TipoEquipamento {
    RETROESCAVADEIRA, ESCAVADEIRA, MINI_ESCAVADEIRA, MINI_CARREGADEIRA,
    ROLO_COMPACTADOR, TRATOR_ESTEIRA, CAMINHAO
}
```

### `StatusEquipamento.java`
```java
package br.com.erplocacao.domain.enums;

public enum StatusEquipamento {
    DISPONIVEL, LOCADO, MANUTENCAO, PARADO
}
```

---

## 2. Entidade

### `Equipamento.java`
```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.CategoriaEquipamento;
import br.com.erplocacao.domain.enums.StatusEquipamento;
import br.com.erplocacao.domain.enums.TipoEquipamento;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
@Table(name = "equipamento")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Equipamento extends BaseEntity {

    @Column(nullable = false, unique = true, length = 10)
    private String codigo;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private CategoriaEquipamento categoria;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TipoEquipamento tipo;

    @Column(nullable = false)
    private String fabricante;

    @Column(nullable = false)
    private String modelo;

    private Integer anoFabricacao;
    private Integer anoModelo;

    private String numeroSerie;
    private String chassi;

    @Column(precision = 12, scale = 2)
    private BigDecimal valorCompra;

    private LocalDate dataAquisicao;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private StatusEquipamento status;
}
```

**Observações:**
- `codigo` é único no banco (ex.: `E03`, `C02`).
- Soft delete: ao "excluir" um equipamento, o `status` é setado para `PARADO`.
- `valorCompra` usa `BigDecimal(precision=12, scale=2)` — armazenado como NUMERIC no banco.

---

## 3. Repository

### `EquipamentoRepository.java`
```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.enums.StatusEquipamento;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;
import java.util.UUID;

public interface EquipamentoRepository extends JpaRepository<Equipamento, UUID> {
    Optional<Equipamento> findByCodigo(String codigo);
    List<Equipamento> findByStatus(StatusEquipamento status);
    long countByStatus(StatusEquipamento status);
}
```

---

## 4. Service

### `EquipamentoService.java`
```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.enums.StatusEquipamento;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.dto.request.EquipamentoRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class EquipamentoService {

    private final EquipamentoRepository equipamentoRepository;

    public Page<Equipamento> listar(Pageable pageable) {
        return equipamentoRepository.findAll(pageable);
    }

    public List<Equipamento> listarTodos() {
        return equipamentoRepository.findAll(Sort.by("codigo"));
    }

    public List<Equipamento> listarFiltrados(String codigo, String tipo, String status) {
        String codigoN = codigo == null ? "" : codigo.trim().toLowerCase();
        return listarTodos().stream()
            .filter(e -> (codigoN.isEmpty() || e.getCodigo().toLowerCase().contains(codigoN))
                      && (tipo == null   || tipo.isEmpty()   || e.getTipo().name().equals(tipo))
                      && (status == null || status.isEmpty() || e.getStatus().name().equals(status)))
            .toList();
    }

    public Equipamento buscarPorId(UUID id) {
        return equipamentoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Equipamento não encontrado"));
    }

    public List<Equipamento> listarDisponiveis() {
        return equipamentoRepository.findByStatus(StatusEquipamento.DISPONIVEL);
    }

    @Transactional
    public Equipamento criar(EquipamentoRequest req) {
        equipamentoRepository.findByCodigo(req.codigo()).ifPresent(e -> {
            throw new BusinessException("Código de equipamento já cadastrado");
        });
        Equipamento e = Equipamento.builder()
                .codigo(req.codigo()).categoria(req.categoria()).tipo(req.tipo())
                .fabricante(req.fabricante()).modelo(req.modelo())
                .anoFabricacao(req.anoFabricacao()).anoModelo(req.anoModelo())
                .numeroSerie(req.numeroSerie()).chassi(req.chassi())
                .valorCompra(req.valorCompra()).dataAquisicao(req.dataAquisicao())
                .status(req.status())
                .build();
        return equipamentoRepository.save(e);
    }

    @Transactional
    public Equipamento atualizar(UUID id, EquipamentoRequest req) {
        Equipamento e = buscarPorId(id);
        e.setCodigo(req.codigo()); e.setCategoria(req.categoria()); e.setTipo(req.tipo());
        e.setFabricante(req.fabricante()); e.setModelo(req.modelo());
        e.setAnoFabricacao(req.anoFabricacao()); e.setAnoModelo(req.anoModelo());
        e.setNumeroSerie(req.numeroSerie()); e.setChassi(req.chassi());
        e.setValorCompra(req.valorCompra()); e.setDataAquisicao(req.dataAquisicao());
        e.setStatus(req.status());
        return equipamentoRepository.save(e);
    }

    @Transactional
    public void deletar(UUID id) {
        Equipamento e = buscarPorId(id);
        e.setStatus(StatusEquipamento.PARADO);
        equipamentoRepository.save(e);
    }
}
```

### `EquipamentoPdfService.java`

Usa OpenPDF (`com.lowagie`). Gera relatório A4 landscape, 7 colunas.

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Equipamento;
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
public class EquipamentoPdfService {

    private static final Color HEADER_BG = new Color(30, 58, 138);
    private static final Color ROW_ALT   = new Color(241, 245, 249);
    private static final DateTimeFormatter BR = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    public byte[] gerar(List<Equipamento> equipamentos) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 30, 30, 40, 30);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, HEADER_BG);
            com.lowagie.text.Font subFont =
                    FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph("Relatório de Equipamentos", titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            Paragraph sub = new Paragraph(
                    "Gerado em: " + LocalDate.now().format(BR) +
                    "   |   Total: " + equipamentos.size() + " equipamento(s)", subFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            PdfPTable t = new PdfPTable(7);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{7, 14, 16, 16, 7, 10, 14});

            addHeader(t, "Código", "Fabricante", "Modelo", "Tipo", "Ano", "Status", "Valor Compra");

            for (int i = 0; i < equipamentos.size(); i++) {
                Equipamento e = equipamentos.get(i);
                boolean alt = i % 2 == 1;
                addCell(t, e.getCodigo(),                                                   Element.ALIGN_LEFT,   alt, false);
                addCell(t, e.getFabricante(),                                               Element.ALIGN_LEFT,   alt, false);
                addCell(t, e.getModelo(),                                                   Element.ALIGN_LEFT,   alt, false);
                addCell(t, e.getTipo() != null ? e.getTipo().name().replace("_", " ") : "", Element.ALIGN_LEFT,   alt, false);
                addCell(t, e.getAnoFabricacao() != null ? String.valueOf(e.getAnoFabricacao()) : "—", Element.ALIGN_CENTER, alt, false);
                addCell(t, e.getStatus() != null ? e.getStatus().name() : "",              Element.ALIGN_CENTER, alt, false);
                addCell(t, brl(e.getValorCompra()),                                         Element.ALIGN_RIGHT,  alt, false);
            }

            doc.add(t);
            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF de equipamentos", e);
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

**Colunas do PDF (7 colunas, widths `{7, 14, 16, 16, 7, 10, 14}`):**
| Col | Header | Align |
|-----|--------|-------|
| 1 | Código | LEFT |
| 2 | Fabricante | LEFT |
| 3 | Modelo | LEFT |
| 4 | Tipo (replace `_` → ` `) | LEFT |
| 5 | Ano (anoFabricacao ou "—") | CENTER |
| 6 | Status | CENTER |
| 7 | Valor Compra (`R$ %,.0f` pt-BR ou "—") | RIGHT |

---

## 5. Controller

### `EquipamentoController.java`
```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.EquipamentoRequest;
import br.com.erplocacao.dto.response.EquipamentoResponse;
import br.com.erplocacao.service.EquipamentoService;
import br.com.erplocacao.service.EquipamentoPdfService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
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
@RequestMapping("/api/v1/equipamentos")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
public class EquipamentoController {

    private final EquipamentoService equipamentoService;
    private final EquipamentoPdfService equipamentoPdfService;

    @GetMapping
    public Page<EquipamentoResponse> listar(Pageable pageable) {
        return equipamentoService.listar(pageable).map(EquipamentoResponse::from);
    }

    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String codigo,
            @RequestParam(defaultValue = "") String tipo,
            @RequestParam(defaultValue = "") String status) throws IOException {
        List<br.com.erplocacao.domain.entity.Equipamento> lista =
                equipamentoService.listarFiltrados(codigo, tipo, status);
        byte[] pdf = equipamentoPdfService.gerar(lista);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"equipamentos.pdf\"")
                .body(pdf);
    }

    @GetMapping("/{id}")
    public EquipamentoResponse buscar(@PathVariable UUID id) {
        return EquipamentoResponse.from(equipamentoService.buscarPorId(id));
    }

    @GetMapping("/disponiveis")
    public List<EquipamentoResponse> disponiveis() {
        return equipamentoService.listarDisponiveis().stream().map(EquipamentoResponse::from).toList();
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public EquipamentoResponse criar(@Valid @RequestBody EquipamentoRequest req) {
        return EquipamentoResponse.from(equipamentoService.criar(req));
    }

    @PutMapping("/{id}")
    public EquipamentoResponse atualizar(@PathVariable UUID id, @Valid @RequestBody EquipamentoRequest req) {
        return EquipamentoResponse.from(equipamentoService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        equipamentoService.deletar(id);
    }
}
```

**Endpoints:**
| Método | Path | Role | Descrição |
|--------|------|------|-----------|
| GET | /api/v1/equipamentos | ADMIN, OPERADOR | Listagem paginada |
| GET | /api/v1/equipamentos/exportar/pdf | ADMIN, OPERADOR | PDF filtrado |
| GET | /api/v1/equipamentos/{id} | ADMIN, OPERADOR | Busca por ID |
| GET | /api/v1/equipamentos/disponiveis | ADMIN, OPERADOR | Lista com status=DISPONIVEL |
| POST | /api/v1/equipamentos | ADMIN, OPERADOR | Criar |
| PUT | /api/v1/equipamentos/{id} | ADMIN, OPERADOR | Atualizar |
| DELETE | /api/v1/equipamentos/{id} | ADMIN, OPERADOR | Soft delete (→ PARADO) |

---

## 6. DTOs

### `EquipamentoRequest.java`
```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.CategoriaEquipamento;
import br.com.erplocacao.domain.enums.StatusEquipamento;
import br.com.erplocacao.domain.enums.TipoEquipamento;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

import java.math.BigDecimal;
import java.time.LocalDate;

public record EquipamentoRequest(
        @NotBlank String codigo,
        @NotNull CategoriaEquipamento categoria,
        @NotNull TipoEquipamento tipo,
        @NotBlank String fabricante,
        @NotBlank String modelo,
        Integer anoFabricacao,
        Integer anoModelo,
        String numeroSerie,
        String chassi,
        BigDecimal valorCompra,
        LocalDate dataAquisicao,
        @NotNull StatusEquipamento status
) {}
```

### `EquipamentoResponse.java`
```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.enums.CategoriaEquipamento;
import br.com.erplocacao.domain.enums.StatusEquipamento;
import br.com.erplocacao.domain.enums.TipoEquipamento;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record EquipamentoResponse(
        UUID id, String codigo, CategoriaEquipamento categoria, TipoEquipamento tipo,
        String fabricante, String modelo, Integer anoFabricacao, Integer anoModelo,
        String numeroSerie, String chassi, BigDecimal valorCompra,
        LocalDate dataAquisicao, StatusEquipamento status
) {
    public static EquipamentoResponse from(Equipamento e) {
        return new EquipamentoResponse(e.getId(), e.getCodigo(), e.getCategoria(), e.getTipo(),
                e.getFabricante(), e.getModelo(), e.getAnoFabricacao(), e.getAnoModelo(),
                e.getNumeroSerie(), e.getChassi(), e.getValorCompra(),
                e.getDataAquisicao(), e.getStatus());
    }
}
```

---

## 7. Frontend

### `frontend/src/pages/equipamentos/EquipamentosPage.tsx`

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { Equipamento, Page, StatusEquipamento, TipoEquipamento } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { Plus, Pencil, ChevronUp, ChevronDown, ChevronsUpDown, FileText, Search, X } from 'lucide-react';

const statusColors: Record<StatusEquipamento, string> = {
  DISPONIVEL: 'bg-emerald-50 text-emerald-700',
  LOCADO: 'bg-blue-50 text-blue-700',
  MANUTENCAO: 'bg-yellow-50 text-yellow-700',
  PARADO: 'bg-slate-100 text-slate-500',
};

const statusLabel: Record<StatusEquipamento, string> = {
  DISPONIVEL: 'Disponível', LOCADO: 'Locado', MANUTENCAO: 'Manutenção', PARADO: 'Parado',
};

const tipoLabel: Record<TipoEquipamento, string> = {
  ESCAVADEIRA: 'Escavadeira',
  MINI_ESCAVADEIRA: 'Mini Escavadeira',
  RETROESCAVADEIRA: 'Retroescavadeira',
  MINI_CARREGADEIRA: 'Mini Carregadeira',
  ROLO_COMPACTADOR: 'Rolo Compactador',
  TRATOR_ESTEIRA: 'Trator de Esteira',
  CAMINHAO: 'Caminhão',
};

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

const PAGE_SIZE = 20;

const empty = {
  codigo: '', categoria: 'EQUIPAMENTO', tipo: 'ESCAVADEIRA', fabricante: '', modelo: '',
  anoFabricacao: '', anoModelo: '', numeroSerie: '', chassi: '',
  valorCompra: '', dataAquisicao: '', status: 'DISPONIVEL',
};

export default function EquipamentosPage() {
  const qc = useQueryClient();
  const [pageLocal, setPageLocal] = useState(0);
  const [filtroCodigo, setFiltroCodigo] = useState('');
  const [filtroTipo, setFiltroTipo] = useState('');
  const [filtroStatus, setFiltroStatus] = useState('');
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<Equipamento | null>(null);
  const [form, setForm] = useState<typeof empty>({ ...empty });
  const [err, setErr] = useState('');
  const [sortKey, setSortKey] = useState('codigo');
  const [sortDir, setSortDir] = useState<SortDir>('asc');
  const [exporting, setExporting] = useState(false);

  const { data, isLoading } = useQuery<Page<Equipamento>>({
    queryKey: ['equipamentos'],
    queryFn: () => api.get('/api/v1/equipamentos?size=200&sort=codigo').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) =>
      editing
        ? api.put(`/api/v1/equipamentos/${editing.id}`, payload)
        : api.post('/api/v1/equipamentos', payload),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['equipamentos'] }); closeModal(); },
    onError: (e: unknown) => {
      const err = e as { response?: { data?: { message?: string } } };
      setErr(err?.response?.data?.message ?? 'Erro ao salvar');
    },
  });

  function openNew() { setEditing(null); setForm({ ...empty }); setErr(''); setModal(true); }

  function openEdit(e: Equipamento) {
    setEditing(e);
    setForm({
      codigo: e.codigo, categoria: e.categoria, tipo: e.tipo,
      fabricante: e.fabricante, modelo: e.modelo,
      anoFabricacao: e.anoFabricacao?.toString() ?? '',
      anoModelo: e.anoModelo?.toString() ?? '',
      numeroSerie: e.numeroSerie ?? '', chassi: e.chassi ?? '',
      valorCompra: e.valorCompra?.toString() ?? '',
      dataAquisicao: e.dataAquisicao ?? '', status: e.status,
    });
    setErr('');
    setModal(true);
  }

  function closeModal() { setModal(false); setEditing(null); }
  function set(key: keyof typeof empty, value: string) { setForm(f => ({ ...f, [key]: value })); }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    const payload: Record<string, unknown> = {
      ...form,
      anoFabricacao: form.anoFabricacao ? Number(form.anoFabricacao) : null,
      anoModelo: form.anoModelo ? Number(form.anoModelo) : null,
      valorCompra: form.valorCompra ? Number(form.valorCompra) : null,
      dataAquisicao: form.dataAquisicao || null,
      numeroSerie: form.numeroSerie || null,
      chassi: form.chassi || null,
    };
    mutation.mutate(payload);
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  function clearFiltros() {
    setFiltroCodigo(''); setFiltroTipo(''); setFiltroStatus('');
    setPageLocal(0);
  }

  async function exportarPdf() {
    setExporting(true);
    try {
      const params = new URLSearchParams({ codigo: filtroCodigo, tipo: filtroTipo, status: filtroStatus });
      const res = await api.get(`/api/v1/equipamentos/exportar/pdf?${params}`, { responseType: 'blob' });
      const url = URL.createObjectURL(res.data);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'equipamentos.pdf';
      a.click();
      URL.revokeObjectURL(url);
    } finally {
      setExporting(false);
    }
  }

  const todos = useMemo(() => data?.content ?? [], [data]);

  const filtrados = useMemo(() => {
    const codigoN = filtroCodigo.trim().toLowerCase();
    return todos.filter(e =>
      (codigoN === ''     || e.codigo.toLowerCase().includes(codigoN)) &&
      (filtroTipo === ''   || e.tipo === filtroTipo) &&
      (filtroStatus === '' || e.status === filtroStatus)
    );
  }, [todos, filtroCodigo, filtroTipo, filtroStatus]);

  const sorted = useMemo(() => {
    return [...filtrados].sort((a, b) => {
      const k = sortKey as keyof Equipamento;
      const av = String(a[k] ?? '');
      const bv = String(b[k] ?? '');
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [filtrados, sortKey, sortDir]);

  const totalPages = Math.max(1, Math.ceil(sorted.length / PAGE_SIZE));
  const pagina = sorted.slice(pageLocal * PAGE_SIZE, (pageLocal + 1) * PAGE_SIZE);

  function changePage(p: number) { setPageLocal(Math.max(0, Math.min(p, totalPages - 1))); }
  function onFiltroCodigoChange(v: string) { setFiltroCodigo(v); setPageLocal(0); }
  function onFiltroTipoChange(v: string)   { setFiltroTipo(v);   setPageLocal(0); }
  function onFiltroStatusChange(v: string) { setFiltroStatus(v); setPageLocal(0); }

  const temFiltro = filtroCodigo !== '' || filtroTipo !== '' || filtroStatus !== '';

  const fmt = (v?: number) => v ? new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL', maximumFractionDigits: 0 }).format(v) : '—';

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
          <h1 className="text-2xl font-bold text-gray-900">Equipamentos</h1>
          <p className="text-slate-500 text-sm mt-1">
            {sorted.length} {sorted.length === todos.length ? 'equipamentos' : `de ${todos.length} equipamentos`}
          </p>
        </div>
        <button onClick={openNew}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={16} /> Novo
        </button>
      </div>

      {/* Filtros */}
      <div className="flex flex-wrap items-end gap-3 bg-white rounded-xl p-4 border border-slate-200 shadow-sm">
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Código</label>
          <div className="relative">
            <Search size={13} className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 pointer-events-none" />
            <input
              value={filtroCodigo}
              onChange={e => onFiltroCodigoChange(e.target.value)}
              placeholder="Ex: E03, C02…"
              className="pl-8 pr-3 py-2 text-sm bg-white border border-gray-300 rounded-lg text-gray-900 focus:outline-none focus:border-blue-500 w-40"
            />
          </div>
        </div>
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Tipo</label>
          <select
            value={filtroTipo}
            onChange={e => onFiltroTipoChange(e.target.value)}
            className="py-2 px-3 text-sm bg-white border border-gray-300 rounded-lg text-gray-900 focus:outline-none focus:border-blue-500 w-48">
            <option value="">Todos</option>
            {(Object.keys(tipoLabel) as TipoEquipamento[]).map(t => (
              <option key={t} value={t}>{tipoLabel[t]}</option>
            ))}
          </select>
        </div>
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Status</label>
          <select
            value={filtroStatus}
            onChange={e => onFiltroStatusChange(e.target.value)}
            className="py-2 px-3 text-sm bg-white border border-gray-300 rounded-lg text-gray-900 focus:outline-none focus:border-blue-500 w-36">
            <option value="">Todos</option>
            <option value="DISPONIVEL">Disponível</option>
            <option value="LOCADO">Locado</option>
            <option value="MANUTENCAO">Manutenção</option>
            <option value="PARADO">Parado</option>
          </select>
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
                  {thL('codigo', 'Código')}
                  {thL('fabricante', 'Fabricante / Modelo')}
                  {thL('tipo', 'Tipo')}
                  {thL('anoFabricacao', 'Ano')}
                  {thR('valorCompra', 'Valor Compra')}
                  {thL('status', 'Status')}
                  <th className="px-4 py-3" />
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {pagina.length === 0 ? (
                  <tr>
                    <td colSpan={7} className="text-center py-10 text-slate-400 text-sm">
                      Nenhum equipamento encontrado
                    </td>
                  </tr>
                ) : pagina.map(e => (
                  <tr key={e.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-4 py-3 font-mono font-semibold text-blue-600">{e.codigo}</td>
                    <td className="px-4 py-3">
                      <div className="font-medium text-gray-900">{e.fabricante}</div>
                      <div className="text-xs text-slate-500">{e.modelo}</div>
                    </td>
                    <td className="px-4 py-3 text-slate-500 text-xs">{tipoLabel[e.tipo]}</td>
                    <td className="px-4 py-3 text-slate-500">{e.anoFabricacao}</td>
                    <td className="px-4 py-3 text-right text-gray-600 font-medium">{fmt(e.valorCompra)}</td>
                    <td className="px-4 py-3">
                      <span className={`px-2 py-0.5 rounded-full text-xs font-medium ${statusColors[e.status]}`}>
                        {statusLabel[e.status]}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-right">
                      <button onClick={() => openEdit(e)} className="text-slate-500 hover:text-blue-600 transition-colors p-1">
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

      <Modal open={modal} onClose={closeModal} title={editing ? 'Editar Equipamento' : 'Novo Equipamento'} size="xl">
        <form onSubmit={handleSubmit} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={3}>
            <Field label="Código" required>
              <Input value={form.codigo} onChange={e => set('codigo', e.target.value)} placeholder="E01" required />
            </Field>
            <Field label="Categoria" required>
              <Select value={form.categoria} onChange={e => set('categoria', e.target.value)} required>
                <option value="EQUIPAMENTO">Equipamento</option>
                <option value="CAMINHAO">Caminhão</option>
                <option value="VEICULO_APOIO">Veículo de Apoio</option>
              </Select>
            </Field>
            <Field label="Tipo" required>
              <Select value={form.tipo} onChange={e => set('tipo', e.target.value)} required>
                <option value="ESCAVADEIRA">Escavadeira</option>
                <option value="MINI_ESCAVADEIRA">Mini Escavadeira</option>
                <option value="RETROESCAVADEIRA">Retroescavadeira</option>
                <option value="MINI_CARREGADEIRA">Mini Carregadeira</option>
                <option value="ROLO_COMPACTADOR">Rolo Compactador</option>
                <option value="TRATOR_ESTEIRA">Trator de Esteira</option>
                <option value="CAMINHAO">Caminhão</option>
              </Select>
            </Field>
            <Field label="Fabricante" required>
              <Input value={form.fabricante} onChange={e => set('fabricante', e.target.value)} placeholder="JCB" required />
            </Field>
            <Field label="Modelo" required>
              <Input value={form.modelo} onChange={e => set('modelo', e.target.value)} placeholder="3CX" required />
            </Field>
            <Field label="Status" required>
              <Select value={form.status} onChange={e => set('status', e.target.value)} required>
                <option value="DISPONIVEL">Disponível</option>
                <option value="LOCADO">Locado</option>
                <option value="MANUTENCAO">Manutenção</option>
                <option value="PARADO">Parado</option>
              </Select>
            </Field>
            <Field label="Ano Fabricação">
              <Input type="number" value={form.anoFabricacao} onChange={e => set('anoFabricacao', e.target.value)} placeholder="2020" min="1990" max="2030" />
            </Field>
            <Field label="Ano Modelo">
              <Input type="number" value={form.anoModelo} onChange={e => set('anoModelo', e.target.value)} placeholder="2021" min="1990" max="2030" />
            </Field>
            <Field label="Valor de Compra (R$)">
              <Input type="number" value={form.valorCompra} onChange={e => set('valorCompra', e.target.value)} placeholder="350000" step="0.01" />
            </Field>
            <Field label="Número de Série">
              <Input value={form.numeroSerie} onChange={e => set('numeroSerie', e.target.value)} />
            </Field>
            <Field label="Chassi">
              <Input value={form.chassi} onChange={e => set('chassi', e.target.value)} />
            </Field>
            <Field label="Data de Aquisição">
              <Input type="date" value={form.dataAquisicao} onChange={e => set('dataAquisicao', e.target.value)} />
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

### `EquipamentoServiceTest.java`
```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.enums.CategoriaEquipamento;
import br.com.erplocacao.domain.enums.StatusEquipamento;
import br.com.erplocacao.domain.enums.TipoEquipamento;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.dto.request.EquipamentoRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;
import java.util.UUID;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class EquipamentoServiceTest {

    @Mock
    private EquipamentoRepository equipamentoRepository;

    @InjectMocks
    private EquipamentoService service;

    private EquipamentoRequest reqValido(String codigo) {
        return new EquipamentoRequest(codigo, CategoriaEquipamento.EQUIPAMENTO, TipoEquipamento.ESCAVADEIRA,
                "Caterpillar", "320D", 2020, 2020, null, null, null, null, StatusEquipamento.DISPONIVEL);
    }

    @Test
    void criar_quandoCodigoUnico_deveSalvar() {
        Equipamento salvo = Equipamento.builder().codigo("EQ-001").status(StatusEquipamento.DISPONIVEL).build();

        when(equipamentoRepository.findByCodigo("EQ-001")).thenReturn(Optional.empty());
        when(equipamentoRepository.save(any())).thenReturn(salvo);

        Equipamento resultado = service.criar(reqValido("EQ-001"));

        assertThat(resultado.getCodigo()).isEqualTo("EQ-001");
        verify(equipamentoRepository).save(any(Equipamento.class));
    }

    @Test
    void criar_quandoCodigoDuplicado_deveLancarBusinessException() {
        when(equipamentoRepository.findByCodigo("EQ-001"))
                .thenReturn(Optional.of(Equipamento.builder().codigo("EQ-001").build()));

        assertThatThrownBy(() -> service.criar(reqValido("EQ-001")))
                .isInstanceOf(BusinessException.class)
                .hasMessageContaining("Código de equipamento já cadastrado");

        verify(equipamentoRepository, never()).save(any());
    }

    @Test
    void deletar_deveMudarStatusParaParado() {
        UUID id = UUID.randomUUID();
        Equipamento eq = Equipamento.builder().codigo("EQ-002").status(StatusEquipamento.DISPONIVEL).build();
        when(equipamentoRepository.findById(id)).thenReturn(Optional.of(eq));

        service.deletar(id);

        ArgumentCaptor<Equipamento> captor = ArgumentCaptor.forClass(Equipamento.class);
        verify(equipamentoRepository).save(captor.capture());
        assertThat(captor.getValue().getStatus()).isEqualTo(StatusEquipamento.PARADO);
    }

    @Test
    void buscarPorId_quandoNaoEncontrado_deveLancarResourceNotFoundException() {
        UUID id = UUID.randomUUID();
        when(equipamentoRepository.findById(id)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.buscarPorId(id))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessageContaining("Equipamento");
    }

    @Test
    void atualizar_quandoEquipamentoExiste_deveAtualizarCampos() {
        UUID id = UUID.randomUUID();
        Equipamento existente = Equipamento.builder().codigo("EQ-OLD").status(StatusEquipamento.DISPONIVEL).build();
        EquipamentoRequest req = reqValido("EQ-NEW");

        when(equipamentoRepository.findById(id)).thenReturn(Optional.of(existente));
        when(equipamentoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        Equipamento resultado = service.atualizar(id, req);

        assertThat(resultado.getCodigo()).isEqualTo("EQ-NEW");
        assertThat(resultado.getFabricante()).isEqualTo("Caterpillar");
    }
}
```

---

## 9. Arquivos a criar

```
backend/src/main/java/br/com/erplocacao/domain/enums/CategoriaEquipamento.java
backend/src/main/java/br/com/erplocacao/domain/enums/TipoEquipamento.java
backend/src/main/java/br/com/erplocacao/domain/enums/StatusEquipamento.java
backend/src/main/java/br/com/erplocacao/domain/entity/Equipamento.java
backend/src/main/java/br/com/erplocacao/domain/repository/EquipamentoRepository.java
backend/src/main/java/br/com/erplocacao/service/EquipamentoService.java
backend/src/main/java/br/com/erplocacao/service/EquipamentoPdfService.java
backend/src/main/java/br/com/erplocacao/controller/EquipamentoController.java
backend/src/main/java/br/com/erplocacao/dto/request/EquipamentoRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/EquipamentoResponse.java
frontend/src/pages/equipamentos/EquipamentosPage.tsx
backend/src/test/java/br/com/erplocacao/service/EquipamentoServiceTest.java
```
