# Módulo ObraCliente — spec completa para recriação do zero

Cobre a entidade `ObraCliente`, o enum `StatusObra`, repositório, serviço (filtro NFD em nome e CNPJ,
soft delete = ENCERRADA), serviço de PDF (OpenPDF, A4 paisagem, 5 colunas), controller com endpoint
`GET /exportar/pdf` e `GET /ativas`, todos os DTOs e a página React `ObrasPage.tsx`.

---

## 1. Enum

### `StatusObra.java`
```java
package br.com.erplocacao.domain.enums;

public enum StatusObra {
    ATIVA, ENCERRADA
}
```

---

## 2. Entidade

### `ObraCliente.java`
```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.StatusObra;
import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "obra_cliente")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class ObraCliente extends BaseEntity {

    @Column(nullable = false)
    private String nome;

    private String localizacao;

    private String contato;

    private String cnpj;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private StatusObra status;
}
```

**Observações:**
- `cnpj` é opcional (nullable). Suporta CNPJ alfanumérico (IN RFB 2229/2024).
- Soft delete: ao "excluir" uma obra, o `status` é setado para `ENCERRADA`.
- Não há `unique` no CNPJ a nível de banco (uma empresa pode ter múltiplas obras).

---

## 3. Repository

### `ObraClienteRepository.java`
```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.enums.StatusObra;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.UUID;

public interface ObraClienteRepository extends JpaRepository<ObraCliente, UUID> {
    List<ObraCliente> findByStatus(StatusObra status);
}
```

---

## 4. Service

### `ObraClienteService.java`
```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.enums.StatusObra;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.dto.request.ObraClienteRequest;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.text.Normalizer;
import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class ObraClienteService {

    private final ObraClienteRepository obraClienteRepository;

    public Page<ObraCliente> listar(Pageable pageable) {
        return obraClienteRepository.findAll(pageable);
    }

    public List<ObraCliente> listarTodos() {
        return obraClienteRepository.findAll();
    }

    public List<ObraCliente> listarFiltrados(String nome, String cnpj, String status) {
        String nomeN = normalizar(nome);
        String cnpjN = normalizarCnpj(cnpj);
        return listarTodos().stream()
                .filter(o -> nomeN.isEmpty() || normalizar(o.getNome()).contains(nomeN))
                .filter(o -> cnpjN.isEmpty() || normalizarCnpj(o.getCnpj()).contains(cnpjN))
                .filter(o -> status == null || status.isBlank()
                        || (o.getStatus() != null && o.getStatus().name().equals(status)))
                .toList();
    }

    public List<ObraCliente> listarAtivas() {
        return obraClienteRepository.findByStatus(StatusObra.ATIVA);
    }

    public ObraCliente buscarPorId(UUID id) {
        return obraClienteRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + id));
    }

    @Transactional
    public ObraCliente criar(ObraClienteRequest req) {
        ObraCliente obra = ObraCliente.builder()
                .nome(req.nome())
                .localizacao(req.localizacao())
                .contato(req.contato())
                .cnpj(req.cnpj())
                .status(req.status())
                .build();
        return obraClienteRepository.save(obra);
    }

    @Transactional
    public ObraCliente atualizar(UUID id, ObraClienteRequest req) {
        ObraCliente obra = buscarPorId(id);
        obra.setNome(req.nome());
        obra.setLocalizacao(req.localizacao());
        obra.setContato(req.contato());
        obra.setCnpj(req.cnpj());
        obra.setStatus(req.status());
        return obraClienteRepository.save(obra);
    }

    private String normalizar(String s) {
        if (s == null || s.isBlank()) return "";
        return Normalizer.normalize(s, Normalizer.Form.NFD)
                .replaceAll("[\\p{InCombiningDiacriticalMarks}]", "")
                .replaceAll("[^a-zA-Z0-9\\s]", "")
                .toLowerCase()
                .trim();
    }

    private String normalizarCnpj(String s) {
        if (s == null || s.isBlank()) return "";
        return s.replaceAll("[^a-zA-Z0-9]", "").toUpperCase();
    }

    @Transactional
    public void deletar(UUID id) {
        ObraCliente obra = buscarPorId(id);
        obra.setStatus(StatusObra.ENCERRADA);
        obraClienteRepository.save(obra);
    }
}
```

**Detalhes do filtro:**
- `normalizar()` usa `Normalizer.Form.NFD` — remove acentos e caracteres especiais, converte para lowercase.
- `normalizarCnpj()` remove tudo que não é alfanumérico e converte para uppercase (suporta CNPJ com letras).
- O filtro de status compara a string com o `.name()` do enum.

### `ObraClientePdfService.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ObraCliente;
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
public class ObraClientePdfService {

    private static final Color HEADER_BG = new Color(30, 58, 138);
    private static final Color ROW_ALT   = new Color(241, 245, 249);
    private static final DateTimeFormatter BR = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    public byte[] gerar(List<ObraCliente> obras) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 30, 30, 40, 30);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, HEADER_BG);
            com.lowagie.text.Font subFont =
                    FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph("Relatório de Obras / Clientes", titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            Paragraph sub = new Paragraph(
                    "Gerado em: " + LocalDate.now().format(BR) +
                    "   |   Total: " + obras.size() + " obra(s)", subFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            PdfPTable t = new PdfPTable(5);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{28, 18, 22, 20, 12});

            addHeader(t, "Nome", "CNPJ", "Localização", "Contato", "Status");

            for (int i = 0; i < obras.size(); i++) {
                ObraCliente o = obras.get(i);
                boolean alt = i % 2 == 1;
                addCell(t, o.getNome(),                                              Element.ALIGN_LEFT,   alt, false);
                addCell(t, o.getCnpj() != null ? o.getCnpj() : "—",                 Element.ALIGN_LEFT,   alt, false);
                addCell(t, o.getLocalizacao() != null ? o.getLocalizacao() : "—",   Element.ALIGN_LEFT,   alt, false);
                addCell(t, o.getContato() != null ? o.getContato() : "—",           Element.ALIGN_LEFT,   alt, false);
                addCell(t, o.getStatus() != null ? o.getStatus().name() : "",       Element.ALIGN_CENTER, alt, false);
            }

            doc.add(t);
            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF de obras", e);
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

**Colunas do PDF (5 colunas, widths `{28, 18, 22, 20, 12}`):**
| Col | Header | Align |
|-----|--------|-------|
| 1 | Nome | LEFT |
| 2 | CNPJ (ou "—") | LEFT |
| 3 | Localização (ou "—") | LEFT |
| 4 | Contato (ou "—") | LEFT |
| 5 | Status | CENTER |

---

## 5. Controller

### `ObraClienteController.java`
```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.ObraClienteRequest;
import br.com.erplocacao.dto.response.ObraClienteResponse;
import br.com.erplocacao.service.ObraClientePdfService;
import br.com.erplocacao.service.ObraClienteService;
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
@RequestMapping("/api/v1/obras")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR', 'FINANCEIRO')")
public class ObraClienteController {

    private final ObraClienteService obraClienteService;
    private final ObraClientePdfService obraClientePdfService;

    @GetMapping
    public Page<ObraClienteResponse> listar(Pageable pageable) {
        return obraClienteService.listar(pageable).map(ObraClienteResponse::from);
    }

    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String nome,
            @RequestParam(defaultValue = "") String cnpj,
            @RequestParam(defaultValue = "") String status) throws IOException {
        var lista = obraClienteService.listarFiltrados(nome, cnpj, status);
        byte[] pdf = obraClientePdfService.gerar(lista);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"obras.pdf\"")
                .body(pdf);
    }

    @GetMapping("/ativas")
    public List<ObraClienteResponse> listarAtivas() {
        return obraClienteService.listarAtivas().stream().map(ObraClienteResponse::from).toList();
    }

    @GetMapping("/{id}")
    public ObraClienteResponse buscar(@PathVariable UUID id) {
        return ObraClienteResponse.from(obraClienteService.buscarPorId(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    @PreAuthorize("hasRole('ADMIN')")
    public ObraClienteResponse criar(@Valid @RequestBody ObraClienteRequest req) {
        return ObraClienteResponse.from(obraClienteService.criar(req));
    }

    @PutMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ObraClienteResponse atualizar(@PathVariable UUID id, @Valid @RequestBody ObraClienteRequest req) {
        return ObraClienteResponse.from(obraClienteService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @PreAuthorize("hasRole('ADMIN')")
    public void deletar(@PathVariable UUID id) {
        obraClienteService.deletar(id);
    }
}
```

**Endpoints:**
| Método | Path | Role | Descrição |
|--------|------|------|-----------|
| GET | /api/v1/obras | ADMIN, OPERADOR, FINANCEIRO | Listagem paginada |
| GET | /api/v1/obras/exportar/pdf | ADMIN, OPERADOR, FINANCEIRO | PDF filtrado |
| GET | /api/v1/obras/ativas | ADMIN, OPERADOR, FINANCEIRO | Lista status=ATIVA |
| GET | /api/v1/obras/{id} | ADMIN, OPERADOR, FINANCEIRO | Busca por ID |
| POST | /api/v1/obras | ADMIN | Criar |
| PUT | /api/v1/obras/{id} | ADMIN | Atualizar |
| DELETE | /api/v1/obras/{id} | ADMIN | Soft delete (→ ENCERRADA) |

---

## 6. DTOs

### `ObraClienteRequest.java`
```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.StatusObra;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

public record ObraClienteRequest(
        @NotBlank String nome,
        String localizacao,
        String contato,
        String cnpj,
        @NotNull StatusObra status
) {}
```

### `ObraClienteResponse.java`
```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.enums.StatusObra;

import java.util.UUID;

public record ObraClienteResponse(
        UUID id,
        String nome,
        String localizacao,
        String contato,
        String cnpj,
        StatusObra status
) {
    public static ObraClienteResponse from(ObraCliente o) {
        return new ObraClienteResponse(
                o.getId(), o.getNome(), o.getLocalizacao(),
                o.getContato(), o.getCnpj(), o.getStatus());
    }
}
```

---

## 7. Frontend

### `frontend/src/pages/obras/ObrasPage.tsx`

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { ObraCliente, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { Plus, Pencil, PowerOff, MapPin, CheckCircle, XCircle, ChevronUp, ChevronDown, ChevronsUpDown, FileText } from 'lucide-react';
import { useAuth } from '../../contexts/AuthContext';
import { maskCNPJ, stripCNPJ, validateCNPJ } from '../../utils/cpfCnpj';

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

function normalize(s: string): string {
  return (s ?? '')
    .normalize('NFD')
    .replace(/[̀-ͯ]/g, '')
    .replace(/[^a-zA-Z0-9\s]/g, '')
    .toLowerCase()
    .trim();
}

function normalizeCnpj(s: string): string {
  return (s ?? '').replace(/[^a-zA-Z0-9]/g, '').toUpperCase();
}

const empty = {
  nome: '', localizacao: '', contato: '', cnpj: '', status: 'ATIVA',
};

export default function ObrasPage() {
  const qc = useQueryClient();
  const { hasRole } = useAuth();
  const isAdmin = hasRole('ADMIN');

  const [filtroNome, setFiltroNome] = useState('');
  const [filtroCnpj, setFiltroCnpj] = useState('');
  const [filtroStatus, setFiltroStatus] = useState('');
  const [exporting, setExporting] = useState(false);
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<ObraCliente | null>(null);
  const [form, setForm] = useState<typeof empty>({ ...empty });
  const [err, setErr] = useState('');
  const [cnpjErr, setCnpjErr] = useState('');
  const [sortKey, setSortKey] = useState('nome');
  const [sortDir, setSortDir] = useState<SortDir>('asc');

  const { data, isLoading } = useQuery<Page<ObraCliente>>({
    queryKey: ['obras'],
    queryFn: () => api.get('/api/v1/obras?size=200&sort=nome').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) =>
      editing
        ? api.put(`/api/v1/obras/${editing.id}`, payload)
        : api.post('/api/v1/obras', payload),
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: ['obras'] });
      qc.invalidateQueries({ queryKey: ['obras-select'] });
      closeModal();
    },
    onError: (e: any) => setErr(e.response?.data?.message ?? 'Erro ao salvar'),
  });

  const encerrarMutation = useMutation({
    mutationFn: (id: string) => api.delete(`/api/v1/obras/${id}`),
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: ['obras'] });
      qc.invalidateQueries({ queryKey: ['obras-select'] });
    },
  });

  function openNew() { setEditing(null); setForm({ ...empty }); setErr(''); setCnpjErr(''); setModal(true); }
  function openEdit(o: ObraCliente) {
    setEditing(o);
    setForm({
      nome: o.nome, localizacao: o.localizacao ?? '',
      contato: o.contato ?? '',
      cnpj: o.cnpj ? maskCNPJ(o.cnpj) : '',
      status: o.status,
    });
    setErr('');
    setCnpjErr('');
    setModal(true);
  }
  function closeModal() { setModal(false); setEditing(null); }
  function set(k: keyof typeof empty, v: string) { setForm(f => ({ ...f, [k]: v })); }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    const rawCnpj = form.cnpj ? stripCNPJ(form.cnpj) : null;
    if (rawCnpj && !validateCNPJ(rawCnpj)) {
      setCnpjErr('CNPJ inválido');
      return;
    }
    mutation.mutate({
      nome: form.nome,
      localizacao: form.localizacao || null,
      contato: form.contato || null,
      cnpj: rawCnpj || null,
      status: form.status,
    });
  }

  async function exportarPdf() {
    setExporting(true);
    try {
      const params = new URLSearchParams({ nome: filtroNome, cnpj: filtroCnpj, status: filtroStatus });
      const res = await api.get(`/api/v1/obras/exportar/pdf?${params}`, { responseType: 'blob' });
      const url = URL.createObjectURL(res.data);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'obras.pdf';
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

  const obras = data?.content ?? [];
  const ativas = obras.filter(o => o.status === 'ATIVA').length;
  const encerradas = obras.filter(o => o.status === 'ENCERRADA').length;

  const filtradas = useMemo(() => obras
    .filter(o => filtroNome === '' || normalize(o.nome).includes(normalize(filtroNome)))
    .filter(o => filtroCnpj === '' || normalizeCnpj(o.cnpj ?? '').includes(normalizeCnpj(filtroCnpj)))
    .filter(o => filtroStatus === '' || o.status === filtroStatus),
    [obras, filtroNome, filtroCnpj, filtroStatus]);

  const sorted = useMemo(() => {
    return [...filtradas].sort((a, b) => {
      const k = sortKey as keyof ObraCliente;
      const av = String(a[k] ?? '');
      const bv = String(b[k] ?? '');
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [filtradas, sortKey, sortDir]);

  const thL = (key: string, label: string, cls = '') => (
    <th className={`px-4 py-3 text-left cursor-pointer select-none hover:bg-slate-50 ${cls}`}
        onClick={() => toggleSort(key)}>
      <span className="flex items-center gap-1">{label}<SortIcon col={key} sortKey={sortKey} dir={sortDir} /></span>
    </th>
  );

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-gray-900">Obras / Clientes</h1>
          <p className="text-slate-500 text-sm mt-1">{data?.totalElements ?? 0} obras cadastradas</p>
        </div>
        {isAdmin && (
          <button onClick={openNew}
            className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
            <Plus size={16} /> Nova Obra
          </button>
        )}
      </div>

      {/* KPI cards */}
      <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4 flex items-center gap-3">
          <MapPin size={20} className="text-blue-600" />
          <div>
            <div className="text-2xl font-bold text-gray-900">{obras.length}</div>
            <div className="text-xs text-slate-500">Total</div>
          </div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4 flex items-center gap-3">
          <CheckCircle size={20} className="text-emerald-600" />
          <div>
            <div className="text-2xl font-bold text-gray-900">{ativas}</div>
            <div className="text-xs text-slate-500">Ativas</div>
          </div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4 flex items-center gap-3">
          <XCircle size={20} className="text-slate-500" />
          <div>
            <div className="text-2xl font-bold text-gray-900">{encerradas}</div>
            <div className="text-xs text-slate-500">Encerradas</div>
          </div>
        </div>
      </div>

      {/* Filtros */}
      <div className="bg-white rounded-xl p-4 border border-slate-200 shadow-sm">
        <div className="flex flex-wrap gap-4 items-end">
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Nome</label>
            <input
              value={filtroNome}
              onChange={e => setFiltroNome(e.target.value)}
              placeholder="Buscar por nome..."
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-52"
            />
          </div>
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">CNPJ</label>
            <input
              value={filtroCnpj}
              onChange={e => setFiltroCnpj(e.target.value)}
              placeholder="Buscar por CNPJ..."
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-44"
            />
          </div>
          <div className="flex flex-col gap-1">
            <label className="text-xs text-slate-500">Status</label>
            <select
              value={filtroStatus}
              onChange={e => setFiltroStatus(e.target.value)}
              className="border border-gray-300 rounded-lg px-3 py-1.5 text-sm text-gray-900 bg-white focus:outline-none focus:ring-2 focus:ring-blue-500 w-36"
            >
              <option value="">Todos</option>
              <option value="ATIVA">Ativa</option>
              <option value="ENCERRADA">Encerrada</option>
            </select>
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
        {filtradas.length !== obras.length && (
          <p className="text-xs text-slate-400 mt-2">
            Exibindo {filtradas.length} de {obras.length} obra(s)
          </p>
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
                {thL('nome', 'Nome')}
                {thL('cnpj', 'CNPJ', 'hidden md:table-cell')}
                {thL('localizacao', 'Localização', 'hidden lg:table-cell')}
                {thL('contato', 'Contato', 'hidden lg:table-cell')}
                {thL('status', 'Status')}
                {isAdmin && <th className="px-4 py-3" />}
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-100">
              {sorted.map(o => (
                <tr key={o.id} className="hover:bg-slate-50 transition-colors">
                  <td className="px-4 py-3 font-medium text-gray-900">{o.nome}</td>
                  <td className="px-4 py-3 text-slate-500 font-mono text-xs hidden md:table-cell">{o.cnpj ? maskCNPJ(o.cnpj) : '—'}</td>
                  <td className="px-4 py-3 text-slate-500 hidden lg:table-cell">{o.localizacao ?? '—'}</td>
                  <td className="px-4 py-3 text-slate-500 hidden lg:table-cell">{o.contato ?? '—'}</td>
                  <td className="px-4 py-3">
                    <span className={`inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-xs font-medium ${
                      o.status === 'ATIVA'
                        ? 'bg-emerald-50 text-emerald-700'
                        : 'bg-slate-100 text-slate-500'
                    }`}>
                      {o.status === 'ATIVA' ? <CheckCircle size={11} /> : <XCircle size={11} />}
                      {o.status === 'ATIVA' ? 'Ativa' : 'Encerrada'}
                    </span>
                  </td>
                  {isAdmin && (
                    <td className="px-4 py-3 text-right">
                      <div className="flex items-center justify-end gap-1">
                        <button onClick={() => openEdit(o)}
                          className="text-slate-500 hover:text-blue-600 transition-colors p-1">
                          <Pencil size={14} />
                        </button>
                        {o.status === 'ATIVA' && (
                          <button onClick={() => encerrarMutation.mutate(o.id)}
                            title="Encerrar obra"
                            className="text-slate-500 hover:text-red-600 transition-colors p-1">
                            <PowerOff size={14} />
                          </button>
                        )}
                      </div>
                    </td>
                  )}
                </tr>
              ))}
            </tbody>
          </table>
          </div>
          {sorted.length === 0 && (
            <div className="text-center py-12 text-slate-500">Nenhuma obra encontrada</div>
          )}
        </div>
      )}

      <Modal open={modal} onClose={closeModal}
        title={editing ? 'Editar Obra / Cliente' : 'Nova Obra / Cliente'} size="lg">
        <form onSubmit={handleSubmit} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={2}>
            <Field label="Nome da Obra / Cliente" required>
              <Input value={form.nome} onChange={e => set('nome', e.target.value)}
                placeholder="Ex: Obra Cabo Frio" required />
            </Field>
            <Field label="Localização">
              <Input value={form.localizacao} onChange={e => set('localizacao', e.target.value)}
                placeholder="Ex: Campos dos Goytacazes - RJ" />
            </Field>
            <Field label="Contato">
              <Input value={form.contato} onChange={e => set('contato', e.target.value)}
                placeholder="Nome ou telefone do responsável" />
            </Field>
            <Field label="CNPJ" error={cnpjErr}>
              <Input value={form.cnpj}
                onChange={e => { setCnpjErr(''); set('cnpj', maskCNPJ(e.target.value)); }}
                onBlur={() => {
                  const raw = stripCNPJ(form.cnpj);
                  if (raw.length === 14 && !validateCNPJ(raw)) setCnpjErr('CNPJ inválido');
                }}
                placeholder="00.000.000/0000-00" />
            </Field>
            <Field label="Status" required>
              <Select value={form.status} onChange={e => set('status', e.target.value)} required>
                <option value="ATIVA">Ativa</option>
                <option value="ENCERRADA">Encerrada</option>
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

### `ObraClienteServiceTest.java`
```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.enums.StatusObra;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.dto.request.ObraClienteRequest;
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
class ObraClienteServiceTest {

    @Mock
    private ObraClienteRepository obraClienteRepository;

    @InjectMocks
    private ObraClienteService service;

    @Test
    void criar_deveSalvarObraComDados() {
        ObraClienteRequest req = new ObraClienteRequest("Obra Central", "Rio de Janeiro", "21-9999", "12345678000195", StatusObra.ATIVA);
        ObraCliente salva = ObraCliente.builder().nome("Obra Central").status(StatusObra.ATIVA).build();

        when(obraClienteRepository.save(any())).thenReturn(salva);

        ObraCliente resultado = service.criar(req);

        assertThat(resultado.getNome()).isEqualTo("Obra Central");
        ArgumentCaptor<ObraCliente> captor = ArgumentCaptor.forClass(ObraCliente.class);
        verify(obraClienteRepository).save(captor.capture());
        assertThat(captor.getValue().getCnpj()).isEqualTo("12345678000195");
        assertThat(captor.getValue().getStatus()).isEqualTo(StatusObra.ATIVA);
    }

    @Test
    void criar_semCnpj_deveSalvarComCnpjNulo() {
        ObraClienteRequest req = new ObraClienteRequest("Obra Norte", null, null, null, StatusObra.ATIVA);
        when(obraClienteRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        ObraCliente resultado = service.criar(req);

        assertThat(resultado.getCnpj()).isNull();
    }

    @Test
    void deletar_deveMudarStatusParaEncerrada() {
        UUID id = UUID.randomUUID();
        ObraCliente obra = ObraCliente.builder().nome("Obra Sul").status(StatusObra.ATIVA).build();
        when(obraClienteRepository.findById(id)).thenReturn(Optional.of(obra));

        service.deletar(id);

        ArgumentCaptor<ObraCliente> captor = ArgumentCaptor.forClass(ObraCliente.class);
        verify(obraClienteRepository).save(captor.capture());
        assertThat(captor.getValue().getStatus()).isEqualTo(StatusObra.ENCERRADA);
    }

    @Test
    void buscarPorId_quandoNaoEncontrada_deveLancarResourceNotFoundException() {
        UUID id = UUID.randomUUID();
        when(obraClienteRepository.findById(id)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.buscarPorId(id))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessageContaining("Obra");
    }

    @Test
    void atualizar_deveAtualizarCamposDaObraExistente() {
        UUID id = UUID.randomUUID();
        ObraCliente existente = ObraCliente.builder().nome("Antigo").status(StatusObra.ATIVA).build();
        ObraClienteRequest req = new ObraClienteRequest("Novo Nome", "SP", "11-8888", "98765432000100", StatusObra.ENCERRADA);

        when(obraClienteRepository.findById(id)).thenReturn(Optional.of(existente));
        when(obraClienteRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        ObraCliente resultado = service.atualizar(id, req);

        assertThat(resultado.getNome()).isEqualTo("Novo Nome");
        assertThat(resultado.getCnpj()).isEqualTo("98765432000100");
        assertThat(resultado.getStatus()).isEqualTo(StatusObra.ENCERRADA);
    }
}
```

---

## 9. Arquivos a criar

```
backend/src/main/java/br/com/erplocacao/domain/enums/StatusObra.java
backend/src/main/java/br/com/erplocacao/domain/entity/ObraCliente.java
backend/src/main/java/br/com/erplocacao/domain/repository/ObraClienteRepository.java
backend/src/main/java/br/com/erplocacao/service/ObraClienteService.java
backend/src/main/java/br/com/erplocacao/service/ObraClientePdfService.java
backend/src/main/java/br/com/erplocacao/controller/ObraClienteController.java
backend/src/main/java/br/com/erplocacao/dto/request/ObraClienteRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/ObraClienteResponse.java
frontend/src/pages/obras/ObrasPage.tsx
backend/src/test/java/br/com/erplocacao/service/ObraClienteServiceTest.java
```
