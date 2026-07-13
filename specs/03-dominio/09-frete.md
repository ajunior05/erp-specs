# 09 — Solicitação de Frete

## Contexto

Módulo de solicitações de transporte/mobilização de equipamentos entre obras. Cada solicitação tem uma obra e um solicitante obrigatórios; equipamento, veículo e motorista são opcionais (nullable). Os KPIs da tela são calculados no frontend sobre os itens filtrados.

---

## Migration SQL

`backend/src/main/resources/db/migration/V14__create_solicitacao_frete.sql`

```sql
CREATE TABLE solicitacao_frete (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    obra_id         UUID NOT NULL REFERENCES obra_cliente(id),
    origem          VARCHAR(150) NOT NULL,
    destino         VARCHAR(150) NOT NULL,
    data_frete      DATE NOT NULL,
    solicitante_id  UUID NOT NULL REFERENCES funcionario(id),
    equipamento_id  UUID REFERENCES equipamento(id),
    veiculo_id      UUID REFERENCES equipamento(id),
    motorista_id    UUID REFERENCES funcionario(id),
    tipo_frete      VARCHAR(15) NOT NULL,
    valor_frete     NUMERIC(12,2),
    observacoes     TEXT,
    status          VARCHAR(20) NOT NULL,
    created_at      TIMESTAMP NOT NULL DEFAULT now(),
    updated_at      TIMESTAMP NOT NULL DEFAULT now()
);
```

---

## Enums

`backend/src/main/java/br/com/erplocacao/domain/enums/TipoFrete.java`

```java
package br.com.erplocacao.domain.enums;

public enum TipoFrete {
    PROPRIO, TERCEIRIZADO
}
```

`backend/src/main/java/br/com/erplocacao/domain/enums/StatusFrete.java`

```java
package br.com.erplocacao.domain.enums;

public enum StatusFrete {
    SOLICITADO, APROVADO, EM_TRANSITO, CONCLUIDO, CANCELADO
}
```

---

## Entidade

`backend/src/main/java/br/com/erplocacao/domain/entity/SolicitacaoFrete.java`

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.StatusFrete;
import br.com.erplocacao.domain.enums.TipoFrete;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
@Table(name = "solicitacao_frete")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class SolicitacaoFrete extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "obra_id", nullable = false)
    private ObraCliente obra;

    @Column(nullable = false)
    private String origem;

    @Column(nullable = false)
    private String destino;

    @Column(nullable = false)
    private LocalDate dataFrete;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "solicitante_id", nullable = false)
    private Funcionario solicitante;

    // Todos os três abaixo são opcionais (nullable):
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "equipamento_id")
    private Equipamento equipamento;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "veiculo_id")
    private Equipamento veiculo;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "motorista_id")
    private Funcionario motorista;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TipoFrete tipoFrete;

    @Column(precision = 12, scale = 2)
    private BigDecimal valorFrete;

    private String observacoes;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private StatusFrete status;
}
```

**Ponto crítico:** `equipamento`, `veiculo` e `motorista` NÃO têm `optional = false` — são completamente nullable. `obra` e `solicitante` são obrigatórios.

---

## Repository

`backend/src/main/java/br/com/erplocacao/domain/repository/SolicitacaoFreteRepository.java`

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.SolicitacaoFrete;
import br.com.erplocacao.domain.enums.StatusFrete;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

import java.time.LocalDate;
import java.util.List;
import java.util.UUID;

public interface SolicitacaoFreteRepository extends JpaRepository<SolicitacaoFrete, UUID> {
    Page<SolicitacaoFrete> findByStatus(StatusFrete status, Pageable pageable);
    Page<SolicitacaoFrete> findByObraId(UUID obraId, Pageable pageable);
    List<SolicitacaoFrete> findByDataFreteBetweenOrderByDataFreteDesc(LocalDate inicio, LocalDate fim);
}
```

---

## DTOs

### Request

`backend/src/main/java/br/com/erplocacao/dto/request/SolicitacaoFreteRequest.java`

```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.StatusFrete;
import br.com.erplocacao.domain.enums.TipoFrete;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record SolicitacaoFreteRequest(
        @NotNull UUID obraId,
        @NotBlank String origem,
        @NotBlank String destino,
        @NotNull LocalDate dataFrete,
        @NotNull UUID solicitanteId,
        UUID equipamentoId,
        UUID veiculoId,
        UUID motoristaId,
        @NotNull TipoFrete tipoFrete,
        BigDecimal valorFrete,
        String observacoes,
        @NotNull StatusFrete status
) {}
```

### Response

`backend/src/main/java/br/com/erplocacao/dto/response/SolicitacaoFreteResponse.java`

```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.SolicitacaoFrete;
import br.com.erplocacao.domain.enums.StatusFrete;
import br.com.erplocacao.domain.enums.TipoFrete;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record SolicitacaoFreteResponse(
        UUID id,
        UUID obraId,
        String obraNome,
        String origem,
        String destino,
        LocalDate dataFrete,
        UUID solicitanteId,
        String solicitanteNome,
        UUID equipamentoId,
        String equipamentoCodigo,
        UUID veiculoId,
        String veiculoCodigo,
        UUID motoristaId,
        String motoristaNome,
        TipoFrete tipoFrete,
        BigDecimal valorFrete,
        String observacoes,
        StatusFrete status
) {
    public static SolicitacaoFreteResponse from(SolicitacaoFrete f) {
        return new SolicitacaoFreteResponse(
                f.getId(),
                f.getObra().getId(),
                f.getObra().getNome(),
                f.getOrigem(),
                f.getDestino(),
                f.getDataFrete(),
                f.getSolicitante().getId(),
                f.getSolicitante().getNomeCompleto(),
                f.getEquipamento() != null ? f.getEquipamento().getId() : null,
                f.getEquipamento() != null ? f.getEquipamento().getCodigo() : null,
                f.getVeiculo() != null ? f.getVeiculo().getId() : null,
                f.getVeiculo() != null ? f.getVeiculo().getCodigo() : null,
                f.getMotorista() != null ? f.getMotorista().getId() : null,
                f.getMotorista() != null ? f.getMotorista().getNomeCompleto() : null,
                f.getTipoFrete(),
                f.getValorFrete(),
                f.getObservacoes(),
                f.getStatus());
    }
}
```

---

## Service

`backend/src/main/java/br/com/erplocacao/service/SolicitacaoFreteService.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.entity.SolicitacaoFrete;
import br.com.erplocacao.domain.enums.StatusFrete;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.domain.repository.SolicitacaoFreteRepository;
import br.com.erplocacao.dto.request.SolicitacaoFreteRequest;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.text.Normalizer;
import java.time.LocalDate;
import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class SolicitacaoFreteService {

    private final SolicitacaoFreteRepository freteRepository;
    private final ObraClienteRepository obraClienteRepository;
    private final FuncionarioRepository funcionarioRepository;
    private final EquipamentoRepository equipamentoRepository;

    public Page<SolicitacaoFrete> listar(StatusFrete status, Pageable pageable) {
        if (status != null) return freteRepository.findByStatus(status, pageable);
        return freteRepository.findAll(pageable);
    }

    public SolicitacaoFrete buscarPorId(UUID id) {
        return freteRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Frete não encontrado: " + id));
    }

    @Transactional
    public SolicitacaoFrete criar(SolicitacaoFreteRequest req) {
        ObraCliente obra = obraClienteRepository.findById(req.obraId())
                .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + req.obraId()));

        Funcionario solicitante = funcionarioRepository.findById(req.solicitanteId())
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + req.solicitanteId()));

        Equipamento equipamento = resolveEquipamento(req.equipamentoId());
        Equipamento veiculo = resolveEquipamento(req.veiculoId());
        Funcionario motorista = resolveFuncionario(req.motoristaId());

        SolicitacaoFrete frete = SolicitacaoFrete.builder()
                .obra(obra)
                .origem(req.origem())
                .destino(req.destino())
                .dataFrete(req.dataFrete())
                .solicitante(solicitante)
                .equipamento(equipamento)
                .veiculo(veiculo)
                .motorista(motorista)
                .tipoFrete(req.tipoFrete())
                .valorFrete(req.valorFrete())
                .observacoes(req.observacoes())
                .status(req.status())
                .build();

        return freteRepository.save(frete);
    }

    @Transactional
    public SolicitacaoFrete atualizar(UUID id, SolicitacaoFreteRequest req) {
        SolicitacaoFrete frete = buscarPorId(id);

        frete.setObra(obraClienteRepository.findById(req.obraId())
                .orElseThrow(() -> new ResourceNotFoundException("Obra não encontrada: " + req.obraId())));
        frete.setSolicitante(funcionarioRepository.findById(req.solicitanteId())
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + req.solicitanteId())));
        frete.setEquipamento(resolveEquipamento(req.equipamentoId()));
        frete.setVeiculo(resolveEquipamento(req.veiculoId()));
        frete.setMotorista(resolveFuncionario(req.motoristaId()));
        frete.setOrigem(req.origem());
        frete.setDestino(req.destino());
        frete.setDataFrete(req.dataFrete());
        frete.setTipoFrete(req.tipoFrete());
        frete.setValorFrete(req.valorFrete());
        frete.setObservacoes(req.observacoes());
        frete.setStatus(req.status());

        return freteRepository.save(frete);
    }

    @Transactional
    public void deletar(UUID id) {
        freteRepository.delete(buscarPorId(id));
    }

    /**
     * Para exportação PDF — aplica filtro de período e filtro NFD por obra.
     * Se período informado: usa findByDataFreteBetweenOrderByDataFreteDesc.
     * Sem período: findAll ordenado por dataFrete DESC.
     */
    public List<SolicitacaoFrete> listarParaPdf(String obra, LocalDate inicio, LocalDate fim) {
        List<SolicitacaoFrete> base;
        if (inicio != null && fim != null)
            base = freteRepository.findByDataFreteBetweenOrderByDataFreteDesc(inicio, fim);
        else
            base = freteRepository.findAll(Sort.by(Sort.Direction.DESC, "dataFrete"));

        String obraN = normalizar(obra);
        return obraN.isEmpty() ? base : base.stream()
                .filter(f -> normalizar(f.getObra().getNome()).contains(obraN))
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

    private Equipamento resolveEquipamento(UUID id) {
        if (id == null) return null;
        return equipamentoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Equipamento não encontrado: " + id));
    }

    private Funcionario resolveFuncionario(UUID id) {
        if (id == null) return null;
        return funcionarioRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado: " + id));
    }
}
```

---

## PDF Service

`backend/src/main/java/br/com/erplocacao/service/SolicitacaoFretePdfService.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.SolicitacaoFrete;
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
public class SolicitacaoFretePdfService {

    private static final Color HEADER_BG = new Color(30, 58, 138);
    private static final Color ROW_ALT   = new Color(241, 245, 249);
    private static final DateTimeFormatter BR = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    public byte[] gerar(List<SolicitacaoFrete> fretes) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        Document doc = new Document(PageSize.A4.rotate(), 25, 25, 40, 25);
        try {
            PdfWriter.getInstance(doc, out);
            doc.open();

            com.lowagie.text.Font titleFont =
                    FontFactory.getFont(FontFactory.HELVETICA_BOLD, 13, HEADER_BG);
            com.lowagie.text.Font subFont =
                    FontFactory.getFont(FontFactory.HELVETICA, 9, new Color(100, 116, 139));

            Paragraph title = new Paragraph("Relatório de Fretes", titleFont);
            title.setAlignment(Element.ALIGN_LEFT);
            doc.add(title);

            Paragraph sub = new Paragraph(
                    "Gerado em: " + LocalDate.now().format(BR) +
                    "   |   Total: " + fretes.size() + " solicitação(ões)", subFont);
            sub.setSpacingBefore(2);
            sub.setSpacingAfter(10);
            doc.add(sub);

            // 9 colunas: Data | Obra | Origem | Destino | Tipo | Equip. | Motorista | Valor | Status
            PdfPTable t = new PdfPTable(9);
            t.setWidthPercentage(100);
            t.setSpacingBefore(6);
            t.setWidths(new float[]{9, 18, 14, 14, 11, 9, 18, 11, 11});

            addHeader(t, "Data", "Obra", "Origem", "Destino", "Tipo",
                    "Equip.", "Motorista", "Valor", "Status");

            for (int i = 0; i < fretes.size(); i++) {
                SolicitacaoFrete f = fretes.get(i);
                boolean alt = i % 2 == 1;
                addCell(t, f.getDataFrete() != null ? f.getDataFrete().format(BR) : "—",    Element.ALIGN_CENTER, alt, false);
                addCell(t, f.getObra().getNome(),                                             Element.ALIGN_LEFT,   alt, false);
                addCell(t, f.getOrigem(),                                                     Element.ALIGN_LEFT,   alt, false);
                addCell(t, f.getDestino(),                                                    Element.ALIGN_LEFT,   alt, false);
                addCell(t, f.getTipoFrete() != null ? f.getTipoFrete().name() : "—",         Element.ALIGN_CENTER, alt, false);
                addCell(t, f.getEquipamento() != null ? f.getEquipamento().getCodigo() : "—", Element.ALIGN_CENTER, alt, false);
                addCell(t, f.getMotorista() != null ? f.getMotorista().getNomeCompleto() : "—", Element.ALIGN_LEFT, alt, false);
                addCell(t, fmtBRL(f.getValorFrete()),                                         Element.ALIGN_RIGHT,  alt, false);
                addCell(t, f.getStatus() != null ? f.getStatus().name() : "—",               Element.ALIGN_CENTER, alt, false);
            }

            doc.add(t);
            doc.close();
        } catch (DocumentException e) {
            throw new IOException("Erro ao gerar PDF de fretes", e);
        }
        return out.toByteArray();
    }

    private String fmtBRL(BigDecimal v) {
        if (v == null) return "—";
        return String.format(Locale.of("pt", "BR"), "R$ %,.2f", v);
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

## Controller

`backend/src/main/java/br/com/erplocacao/controller/SolicitacaoFreteController.java`

**ATENÇÃO CRÍTICA:** O endpoint `/exportar/pdf` DEVE ser declarado ANTES do `@GetMapping` principal (sem path), caso contrário o Spring MVC roteia `/exportar/pdf` para o handler de listagem e lança `MethodArgumentTypeMismatchException`.

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.domain.enums.StatusFrete;
import br.com.erplocacao.dto.request.SolicitacaoFreteRequest;
import br.com.erplocacao.dto.response.SolicitacaoFreteResponse;
import br.com.erplocacao.service.SolicitacaoFreteService;
import br.com.erplocacao.service.SolicitacaoFretePdfService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.io.IOException;
import java.time.LocalDate;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/fretes")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
public class SolicitacaoFreteController {

    private final SolicitacaoFreteService freteService;
    private final SolicitacaoFretePdfService pdfService;

    // CRÍTICO: /exportar/pdf ANTES do @GetMapping principal
    @GetMapping("/exportar/pdf")
    public ResponseEntity<byte[]> exportarPdf(
            @RequestParam(defaultValue = "") String obra,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) throws IOException {
        var lista = freteService.listarParaPdf(obra, inicio, fim);
        byte[] pdf = pdfService.gerar(lista);
        return ResponseEntity.ok()
                .contentType(MediaType.APPLICATION_PDF)
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"fretes.pdf\"")
                .body(pdf);
    }

    @GetMapping
    public Page<SolicitacaoFreteResponse> listar(
            @RequestParam(required = false) StatusFrete status,
            Pageable pageable) {
        return freteService.listar(status, pageable).map(SolicitacaoFreteResponse::from);
    }

    @GetMapping("/{id}")
    public SolicitacaoFreteResponse buscar(@PathVariable UUID id) {
        return SolicitacaoFreteResponse.from(freteService.buscarPorId(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public SolicitacaoFreteResponse criar(@Valid @RequestBody SolicitacaoFreteRequest req) {
        return SolicitacaoFreteResponse.from(freteService.criar(req));
    }

    @PutMapping("/{id}")
    public SolicitacaoFreteResponse atualizar(@PathVariable UUID id, @Valid @RequestBody SolicitacaoFreteRequest req) {
        return SolicitacaoFreteResponse.from(freteService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        freteService.deletar(id);
    }
}
```

---

## Frontend

`frontend/src/pages/fretes/FretesPage.tsx`

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { SolicitacaoFrete, ObraCliente, Funcionario, Equipamento, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import {
  Truck, CheckCircle, Clock, XCircle, Navigation,
  Plus, Pencil, ChevronUp, ChevronDown, ChevronsUpDown,
  Search, X, FileText,
} from 'lucide-react';

const statusColors: Record<string, string> = {
  SOLICITADO: 'bg-blue-50 text-blue-700',
  APROVADO: 'bg-purple-50 text-purple-700',
  EM_TRANSITO: 'bg-yellow-50 text-yellow-700',
  CONCLUIDO: 'bg-emerald-50 text-emerald-700',
  CANCELADO: 'bg-slate-100 text-slate-500',
};
const statusIcons: Record<string, React.ReactNode> = {
  SOLICITADO: <Clock size={12} />, APROVADO: <CheckCircle size={12} />,
  EM_TRANSITO: <Navigation size={12} />, CONCLUIDO: <CheckCircle size={12} />, CANCELADO: <XCircle size={12} />,
};

function formatBRL(v?: number) {
  if (v == null) return '—';
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);
}
function formatDate(d: string) {
  return new Date(d + 'T00:00:00').toLocaleDateString('pt-BR');
}
function normalize(s: string): string {
  return s
    .normalize('NFD')
    .replace(/[̀-ͯ]/g, '')
    .replace(/[^a-z0-9\s]/gi, '')
    .toLowerCase()
    .trim();
}

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

const empty = {
  obraId: '', origem: '', destino: '', dataFrete: new Date().toISOString().slice(0, 10),
  solicitanteId: '', equipamentoId: '', veiculoId: '', motoristaId: '',
  tipoFrete: 'PROPRIO', valorFrete: '', observacoes: '', status: 'SOLICITADO',
};

export default function FretesPage() {
  const qc = useQueryClient();
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<SolicitacaoFrete | null>(null);
  const [form, setForm] = useState<typeof empty>({ ...empty });
  const [err, setErr] = useState('');
  const [sortKey, setSortKey] = useState('dataFrete');
  const [sortDir, setSortDir] = useState<SortDir>('desc');
  const [filtroObra, setFiltroObra] = useState('');
  const [filtroInicio, setFiltroInicio] = useState('');
  const [filtroFim, setFiltroFim] = useState('');
  const [exporting, setExporting] = useState(false);

  const { data, isLoading } = useQuery<Page<SolicitacaoFrete>>({
    queryKey: ['fretes'],
    queryFn: () => api.get('/api/v1/fretes?size=200&sort=dataFrete,desc').then(r => r.data),
  });

  const { data: obras } = useQuery<Page<ObraCliente>>({
    queryKey: ['obras-select'],
    queryFn: () => api.get('/api/v1/obras?size=100&sort=nome').then(r => r.data),
  });

  const { data: funcionarios } = useQuery<Page<Funcionario>>({
    queryKey: ['funcionarios-select'],
    queryFn: () => api.get('/api/v1/funcionarios?size=100&sort=nomeCompleto').then(r => r.data),
  });

  const { data: equipamentos } = useQuery<Page<Equipamento>>({
    queryKey: ['equipamentos-select'],
    queryFn: () => api.get('/api/v1/equipamentos?size=100&sort=codigo').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) =>
      editing
        ? api.put(`/api/v1/fretes/${editing.id}`, payload)
        : api.post('/api/v1/fretes', payload),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['fretes'] }); closeModal(); },
    onError: (e: unknown) => {
      const err = e as { response?: { data?: { message?: string } } };
      setErr(err?.response?.data?.message ?? 'Erro ao salvar');
    },
  });

  function openNew() { setEditing(null); setForm({ ...empty }); setErr(''); setModal(true); }
  function openEdit(f: SolicitacaoFrete) {
    setEditing(f);
    setForm({
      obraId: f.obraId, origem: f.origem, destino: f.destino, dataFrete: f.dataFrete,
      solicitanteId: f.solicitanteId, equipamentoId: f.equipamentoId ?? '',
      veiculoId: f.veiculoId ?? '', motoristaId: f.motoristaId ?? '',
      tipoFrete: f.tipoFrete, valorFrete: f.valorFrete?.toString() ?? '',
      observacoes: f.observacoes ?? '', status: f.status,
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
      equipamentoId: form.equipamentoId || null,
      veiculoId: form.veiculoId || null,
      motoristaId: form.motoristaId || null,
      valorFrete: form.valorFrete ? Number(form.valorFrete) : null,
      observacoes: form.observacoes || null,
    });
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  function clearFiltros() { setFiltroObra(''); setFiltroInicio(''); setFiltroFim(''); }

  async function exportarPdf() {
    setExporting(true);
    try {
      const params = new URLSearchParams({ obra: filtroObra });
      if (filtroInicio) params.set('inicio', filtroInicio);
      if (filtroFim) params.set('fim', filtroFim);
      const res = await api.get(`/api/v1/fretes/exportar/pdf?${params}`, { responseType: 'blob' });
      const url = URL.createObjectURL(res.data);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'fretes.pdf';
      a.click();
      URL.revokeObjectURL(url);
    } finally {
      setExporting(false);
    }
  }

  const todos = useMemo(() => data?.content ?? [], [data]);

  // KPIs calculados sobre os itens filtrados (client-side)
  const filtrados = useMemo(() => {
    const obraN = normalize(filtroObra);
    return todos.filter(f => {
      if (obraN && !normalize(f.obraNome ?? '').includes(obraN)) return false;
      if (filtroInicio && f.dataFrete < filtroInicio) return false;
      if (filtroFim && f.dataFrete > filtroFim) return false;
      return true;
    });
  }, [todos, filtroObra, filtroInicio, filtroFim]);

  const sorted = useMemo(() => {
    return [...filtrados].sort((a, b) => {
      const k = sortKey as keyof SolicitacaoFrete;
      const av = String(a[k] ?? '');
      const bv = String(b[k] ?? '');
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [filtrados, sortKey, sortDir]);

  const temFiltro = filtroObra !== '' || filtroInicio !== '' || filtroFim !== '';

  // KPIs client-side sobre filtrados
  const kpiSolicitados = filtrados.filter(f => f.status === 'SOLICITADO').length;
  const kpiEmTransito  = filtrados.filter(f => f.status === 'EM_TRANSITO').length;
  const kpiValorTotal  = filtrados.reduce((s, f) => s + (f.valorFrete ?? 0), 0);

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
          <h1 className="text-2xl font-bold text-gray-900">Fretes</h1>
          <p className="text-slate-500 text-sm mt-1">Solicitações de mobilização e transporte</p>
        </div>
        <button onClick={openNew}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={16} /> Nova Solicitação
        </button>
      </div>

      {/* KPI Cards — calculados sobre filtrados */}
      <div className="grid grid-cols-2 sm:grid-cols-4 gap-4">
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">Total</div>
          <div className="text-2xl font-bold text-gray-900">
            {filtrados.length}{filtrados.length !== todos.length && <span className="text-sm text-slate-400 ml-1">/ {todos.length}</span>}
          </div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">Solicitados</div>
          <div className="text-2xl font-bold text-blue-600">{kpiSolicitados}</div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">Em Trânsito</div>
          <div className="text-2xl font-bold text-yellow-600">{kpiEmTransito}</div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">Valor Total</div>
          <div className="text-xl font-bold text-emerald-600">{formatBRL(kpiValorTotal)}</div>
        </div>
      </div>

      {/* Filtros */}
      <div className="flex flex-wrap items-end gap-3 bg-white rounded-xl p-4 border border-slate-200 shadow-sm">
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Período início</label>
          <input type="date" value={filtroInicio} onChange={e => setFiltroInicio(e.target.value)}
            className="bg-white border border-gray-300 rounded-lg px-3 py-2 text-sm text-gray-900 focus:outline-none focus:border-blue-500" />
        </div>
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Período fim</label>
          <input type="date" value={filtroFim} onChange={e => setFiltroFim(e.target.value)}
            className="bg-white border border-gray-300 rounded-lg px-3 py-2 text-sm text-gray-900 focus:outline-none focus:border-blue-500" />
        </div>
        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500">Obra</label>
          <div className="relative">
            <Search size={13} className="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 pointer-events-none" />
            <input
              value={filtroObra}
              onChange={e => setFiltroObra(e.target.value)}
              placeholder="Buscar por nome da obra…"
              className="pl-8 pr-3 py-2 text-sm bg-white border border-gray-300 rounded-lg text-gray-900 focus:outline-none focus:border-blue-500 w-60"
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
                  {thL('dataFrete', 'Data')}
                  {thL('obraNome', 'Obra')}
                  {thL('origem', 'Origem → Destino')}
                  {thL('tipoFrete', 'Tipo')}
                  {thL('equipamentoCodigo', 'Equipamento')}
                  {thL('motoristaNome', 'Motorista')}
                  {thR('valorFrete', 'Valor')}
                  {thL('status', 'Status')}
                  <th className="px-4 py-3" />
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {sorted.map(f => (
                  <tr key={f.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-4 py-3 text-gray-600">{formatDate(f.dataFrete)}</td>
                    <td className="px-4 py-3 text-gray-600">{f.obraNome}</td>
                    <td className="px-4 py-3">
                      <div className="flex items-center gap-1 text-gray-600">
                        <span>{f.origem}</span>
                        <Truck size={12} className="text-slate-500 mx-1" />
                        <span>{f.destino}</span>
                      </div>
                    </td>
                    <td className="px-4 py-3">
                      <span className="bg-slate-100 text-slate-600 text-xs px-2 py-0.5 rounded">{f.tipoFrete}</span>
                    </td>
                    <td className="px-4 py-3 text-slate-500">{f.equipamentoCodigo ?? '—'}</td>
                    <td className="px-4 py-3 text-slate-500">{f.motoristaNome ?? '—'}</td>
                    <td className="px-4 py-3 text-right font-medium text-gray-600">{formatBRL(f.valorFrete)}</td>
                    <td className="px-4 py-3">
                      <span className={`inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-xs font-medium ${statusColors[f.status] ?? ''}`}>
                        {statusIcons[f.status]}{f.status}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-right">
                      <button onClick={() => openEdit(f)} className="text-slate-500 hover:text-blue-600 transition-colors p-1">
                        <Pencil size={14} />
                      </button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
            {sorted.length === 0 && (
              <div className="text-center py-12 text-slate-500">Nenhuma solicitação de frete encontrada</div>
            )}
          </div>
          {filtrados.length !== todos.length && (
            <div className="px-4 py-3 border-t border-slate-200 text-slate-500 text-xs">
              Exibindo {filtrados.length} de {todos.length} solicitação(ões)
            </div>
          )}
        </div>
      )}

      <Modal open={modal} onClose={closeModal} title={editing ? 'Editar Frete' : 'Nova Solicitação de Frete'} size="xl">
        <form onSubmit={handleSubmit} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={2}>
            <Field label="Obra" required>
              <Select value={form.obraId} onChange={e => set('obraId', e.target.value)} required>
                <option value="">Selecione…</option>
                {obras?.content.map(o => <option key={o.id} value={o.id}>{o.nome}</option>)}
              </Select>
            </Field>
            <Field label="Data do Frete" required>
              <Input type="date" value={form.dataFrete} onChange={e => set('dataFrete', e.target.value)} required />
            </Field>
            <Field label="Origem" required>
              <Input value={form.origem} onChange={e => set('origem', e.target.value)} placeholder="Pátio Central" required />
            </Field>
            <Field label="Destino" required>
              <Input value={form.destino} onChange={e => set('destino', e.target.value)} placeholder="Obra R2X" required />
            </Field>
            <Field label="Solicitante" required>
              <Select value={form.solicitanteId} onChange={e => set('solicitanteId', e.target.value)} required>
                <option value="">Selecione…</option>
                {funcionarios?.content.filter(f => f.status === 'ATIVO').map(f => (
                  <option key={f.id} value={f.id}>{f.nomeCompleto}</option>
                ))}
              </Select>
            </Field>
            <Field label="Tipo de Frete" required>
              <Select value={form.tipoFrete} onChange={e => set('tipoFrete', e.target.value)} required>
                <option value="PROPRIO">Próprio</option>
                <option value="TERCEIRIZADO">Terceirizado</option>
              </Select>
            </Field>
            <Field label="Equipamento">
              <Select value={form.equipamentoId} onChange={e => set('equipamentoId', e.target.value)}>
                <option value="">Nenhum</option>
                {equipamentos?.content.map(e => <option key={e.id} value={e.id}>{e.codigo} — {e.modelo}</option>)}
              </Select>
            </Field>
            <Field label="Veículo">
              <Select value={form.veiculoId} onChange={e => set('veiculoId', e.target.value)}>
                <option value="">Nenhum</option>
                {equipamentos?.content.map(e => (
                  <option key={e.id} value={e.id}>{e.codigo} — {e.modelo}</option>
                ))}
              </Select>
            </Field>
            <Field label="Motorista">
              <Select value={form.motoristaId} onChange={e => set('motoristaId', e.target.value)}>
                <option value="">Nenhum</option>
                {funcionarios?.content.filter(f => f.status === 'ATIVO').map(f => (
                  <option key={f.id} value={f.id}>{f.nomeCompleto}</option>
                ))}
              </Select>
            </Field>
            <Field label="Valor do Frete (R$)">
              <Input type="number" value={form.valorFrete} onChange={e => set('valorFrete', e.target.value)} step="0.01" />
            </Field>
            <Field label="Status" required>
              <Select value={form.status} onChange={e => set('status', e.target.value)} required>
                <option value="SOLICITADO">Solicitado</option>
                <option value="APROVADO">Aprovado</option>
                <option value="EM_TRANSITO">Em Trânsito</option>
                <option value="CONCLUIDO">Concluído</option>
                <option value="CANCELADO">Cancelado</option>
              </Select>
            </Field>
            <Field label="Observações">
              <Input value={form.observacoes} onChange={e => set('observacoes', e.target.value)} placeholder="Informações adicionais…" />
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

## Regras de negócio

- `obra` e `solicitante` são obrigatórios (NOT NULL no banco + `@NotNull` no request).
- `equipamento`, `veiculo` e `motorista` são completamente opcionais — o frontend envia `null` quando não selecionados.
- Filtro PDF: se `inicio` + `fim` informados → `findByDataFreteBetweenOrderByDataFreteDesc`; caso contrário, `findAll` ordenado por `dataFrete DESC`.
- Filtro NFD por obra: normalização UTF-8 NFD removendo marcas diacríticas e caracteres especiais, comparação case-insensitive com `contains`.
- KPIs do frontend são calculados sobre a lista `filtrados` (subset client-side), não sobre o total da página.
- Valor do frete é nullable — exibido como "—" quando ausente.

---

## Testes (service)

`backend/src/test/java/br/com/erplocacao/service/SolicitacaoFreteServiceTest.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.entity.SolicitacaoFrete;
import br.com.erplocacao.domain.enums.StatusFrete;
import br.com.erplocacao.domain.enums.TipoFrete;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.domain.repository.SolicitacaoFreteRepository;
import br.com.erplocacao.dto.request.SolicitacaoFreteRequest;
import br.com.erplocacao.exception.ResourceNotFoundException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.data.domain.Sort;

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
class SolicitacaoFreteServiceTest {

    @Mock private SolicitacaoFreteRepository freteRepository;
    @Mock private ObraClienteRepository obraClienteRepository;
    @Mock private FuncionarioRepository funcionarioRepository;
    @Mock private EquipamentoRepository equipamentoRepository;

    @InjectMocks
    private SolicitacaoFreteService service;

    private ObraCliente obra(String nome) {
        return ObraCliente.builder().nome(nome).build();
    }
    private Funcionario funcionario() {
        Funcionario f = new Funcionario();
        f.setNomeCompleto("João");
        return f;
    }
    private SolicitacaoFreteRequest reqMinimo(UUID obraId, UUID solicitanteId) {
        return new SolicitacaoFreteRequest(obraId, "Origem", "Destino",
                LocalDate.of(2024, 3, 15), solicitanteId,
                null, null, null,
                TipoFrete.PROPRIO, new BigDecimal("1500"), null, StatusFrete.SOLICITADO);
    }

    @Test
    void criar_deveAssociarObraESolicitante() {
        UUID obraId = UUID.randomUUID();
        UUID funcId = UUID.randomUUID();
        ObraCliente obraObj = obra("Obra X");
        Funcionario func = funcionario();
        when(obraClienteRepository.findById(obraId)).thenReturn(Optional.of(obraObj));
        when(funcionarioRepository.findById(funcId)).thenReturn(Optional.of(func));
        when(freteRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        service.criar(reqMinimo(obraId, funcId));

        ArgumentCaptor<SolicitacaoFrete> cap = ArgumentCaptor.forClass(SolicitacaoFrete.class);
        verify(freteRepository).save(cap.capture());
        assertThat(cap.getValue().getObra()).isEqualTo(obraObj);
        assertThat(cap.getValue().getSolicitante()).isEqualTo(func);
        assertThat(cap.getValue().getEquipamento()).isNull();
        assertThat(cap.getValue().getMotorista()).isNull();
    }

    @Test
    void criar_quandoObraNaoEncontrada_deveLancarResourceNotFoundException() {
        UUID obraId = UUID.randomUUID();
        when(obraClienteRepository.findById(obraId)).thenReturn(Optional.empty());
        assertThatThrownBy(() -> service.criar(reqMinimo(obraId, UUID.randomUUID())))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessageContaining(obraId.toString());
    }

    @Test
    void criar_quandoSolicitanteNaoEncontrado_deveLancarResourceNotFoundException() {
        UUID obraId = UUID.randomUUID();
        UUID funcId = UUID.randomUUID();
        when(obraClienteRepository.findById(obraId)).thenReturn(Optional.of(obra("Obra Y")));
        when(funcionarioRepository.findById(funcId)).thenReturn(Optional.empty());
        assertThatThrownBy(() -> service.criar(reqMinimo(obraId, funcId)))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessageContaining(funcId.toString());
    }

    @Test
    void criar_comEquipamentoId_deveResolverEquipamento() {
        UUID obraId = UUID.randomUUID();
        UUID funcId = UUID.randomUUID();
        UUID eqId = UUID.randomUUID();
        Equipamento equip = Equipamento.builder().codigo("EQ-10").build();
        SolicitacaoFreteRequest req = new SolicitacaoFreteRequest(obraId, "Orig", "Dest",
                LocalDate.now(), funcId, eqId, null, null,
                TipoFrete.TERCEIRIZADO, new BigDecimal("2000"), null, StatusFrete.APROVADO);
        when(obraClienteRepository.findById(obraId)).thenReturn(Optional.of(obra("Obra Z")));
        when(funcionarioRepository.findById(funcId)).thenReturn(Optional.of(funcionario()));
        when(equipamentoRepository.findById(eqId)).thenReturn(Optional.of(equip));
        when(freteRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        service.criar(req);

        ArgumentCaptor<SolicitacaoFrete> cap = ArgumentCaptor.forClass(SolicitacaoFrete.class);
        verify(freteRepository).save(cap.capture());
        assertThat(cap.getValue().getEquipamento()).isEqualTo(equip);
    }

    @Test
    void buscarPorId_quandoNaoEncontrado_deveLancarResourceNotFoundException() {
        UUID id = UUID.randomUUID();
        when(freteRepository.findById(id)).thenReturn(Optional.empty());
        assertThatThrownBy(() -> service.buscarPorId(id))
                .isInstanceOf(ResourceNotFoundException.class);
    }

    @Test
    void deletar_deveRemoverFrete() {
        UUID id = UUID.randomUUID();
        SolicitacaoFrete frete = SolicitacaoFrete.builder().status(StatusFrete.SOLICITADO).build();
        when(freteRepository.findById(id)).thenReturn(Optional.of(frete));
        service.deletar(id);
        verify(freteRepository).delete(frete);
    }

    @Test
    void listarParaPdf_comPeriodo_deveUsarFindByDataFreteBetween() {
        LocalDate inicio = LocalDate.of(2024, 1, 1);
        LocalDate fim = LocalDate.of(2024, 1, 31);
        ObraCliente obra = obra("Construtora ABC");
        SolicitacaoFrete frete = SolicitacaoFrete.builder().obra(obra).build();
        when(freteRepository.findByDataFreteBetweenOrderByDataFreteDesc(inicio, fim))
                .thenReturn(List.of(frete));

        List<SolicitacaoFrete> resultado = service.listarParaPdf("", inicio, fim);

        assertThat(resultado).containsExactly(frete);
        verify(freteRepository, never()).findAll(any(Sort.class));
    }

    @Test
    void listarParaPdf_semPeriodo_deveUsarFindAllComSort() {
        ObraCliente obra = obra("Omega Engenharia");
        SolicitacaoFrete frete = SolicitacaoFrete.builder().obra(obra).build();
        when(freteRepository.findAll(any(Sort.class))).thenReturn(List.of(frete));

        List<SolicitacaoFrete> resultado = service.listarParaPdf("", null, null);

        assertThat(resultado).containsExactly(frete);
    }

    @Test
    void listarParaPdf_comFiltroNFDObra_deveRetornarApenasMatches() {
        ObraCliente obraA = obra("Construção São João");
        ObraCliente obraB = obra("Mineração Belo Horizonte");
        SolicitacaoFrete f1 = SolicitacaoFrete.builder().obra(obraA).build();
        SolicitacaoFrete f2 = SolicitacaoFrete.builder().obra(obraB).build();
        when(freteRepository.findAll(any(Sort.class))).thenReturn(List.of(f1, f2));

        List<SolicitacaoFrete> resultado = service.listarParaPdf("sao joao", null, null);

        assertThat(resultado).containsExactly(f1);
    }
}
```

---

## Arquivos a criar

```
backend/src/main/resources/db/migration/V14__create_solicitacao_frete.sql
backend/src/main/java/br/com/erplocacao/domain/enums/TipoFrete.java
backend/src/main/java/br/com/erplocacao/domain/enums/StatusFrete.java
backend/src/main/java/br/com/erplocacao/domain/entity/SolicitacaoFrete.java
backend/src/main/java/br/com/erplocacao/domain/repository/SolicitacaoFreteRepository.java
backend/src/main/java/br/com/erplocacao/dto/request/SolicitacaoFreteRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/SolicitacaoFreteResponse.java
backend/src/main/java/br/com/erplocacao/service/SolicitacaoFreteService.java
backend/src/main/java/br/com/erplocacao/service/SolicitacaoFretePdfService.java
backend/src/main/java/br/com/erplocacao/controller/SolicitacaoFreteController.java
frontend/src/pages/fretes/FretesPage.tsx
backend/src/test/java/br/com/erplocacao/service/SolicitacaoFreteServiceTest.java
```
