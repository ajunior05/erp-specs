# 11 — Financeiro

## Contexto

Módulo de controle financeiro com dois conceitos: `LancamentoFinanceiro` (receitas e despesas operacionais, geradas manualmente ou automaticamente pelo LogDiário) e `CustoIndireto` (custos de pessoal e veículo não alocados diretamente em obras). Todas as associações do LancamentoFinanceiro são opcionais (`contratoId`, `obraClienteId`, `equipamentoId`). A tela exibe a origem do lançamento (Auto via logDiarioId ou Manual).

---

## Migrations SQL

`backend/src/main/resources/db/migration/V13__create_lancamento_financeiro.sql`

```sql
CREATE TABLE lancamento_financeiro (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    log_diario_id     UUID REFERENCES log_diario_equipamento(id),
    contrato_id       UUID REFERENCES contrato_locacao(id),
    obra_cliente_id   UUID REFERENCES obra_cliente(id),
    equipamento_id    UUID REFERENCES equipamento(id),
    tipo              VARCHAR(10) NOT NULL,
    categoria         VARCHAR(20) NOT NULL,
    valor             NUMERIC(12,2) NOT NULL,
    data_competencia  DATE NOT NULL,
    data_vencimento   DATE NOT NULL,
    data_pagamento    DATE,
    status            VARCHAR(15) NOT NULL,
    descricao         TEXT,
    created_at        TIMESTAMP NOT NULL DEFAULT now(),
    updated_at        TIMESTAMP NOT NULL DEFAULT now()
);

CREATE INDEX idx_lancamento_log ON lancamento_financeiro(log_diario_id);
```

`backend/src/main/resources/db/migration/V12__create_custo_indireto.sql`

```sql
CREATE TABLE custo_indireto (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    funcionario_id   UUID NOT NULL REFERENCES funcionario(id),
    mes_referencia   DATE NOT NULL,
    custo_pessoal    NUMERIC(12,2),
    custo_veiculo    NUMERIC(12,2),
    categoria        VARCHAR(20) NOT NULL,
    total            NUMERIC(12,2) NOT NULL,
    created_at       TIMESTAMP NOT NULL DEFAULT now(),
    updated_at       TIMESTAMP NOT NULL DEFAULT now()
);
```

---

## Enums

`backend/src/main/java/br/com/erplocacao/domain/enums/TipoLancamento.java`

```java
package br.com.erplocacao.domain.enums;

public enum TipoLancamento {
    RECEITA, DESPESA
}
```

`backend/src/main/java/br/com/erplocacao/domain/enums/CategoriaLancamento.java`

```java
package br.com.erplocacao.domain.enums;

public enum CategoriaLancamento {
    LOCACAO, PESSOAL, DIESEL, MANUTENCAO, ADMINISTRATIVO
}
```

`backend/src/main/java/br/com/erplocacao/domain/enums/StatusLancamento.java`

```java
package br.com.erplocacao.domain.enums;

public enum StatusLancamento {
    PENDENTE, PAGO, CANCELADO
}
```

`backend/src/main/java/br/com/erplocacao/domain/enums/CategoriaIndireta.java`

```java
package br.com.erplocacao.domain.enums;

public enum CategoriaIndireta {
    PESSOAL, VEICULO, ADMINISTRATIVO
}
```

---

## Entidades

### LancamentoFinanceiro

`backend/src/main/java/br/com/erplocacao/domain/entity/LancamentoFinanceiro.java`

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.CategoriaLancamento;
import br.com.erplocacao.domain.enums.StatusLancamento;
import br.com.erplocacao.domain.enums.TipoLancamento;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
@Table(name = "lancamento_financeiro")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class LancamentoFinanceiro extends BaseEntity {

    // logDiario: preenchido automaticamente quando gerado pelo LogDiarioService
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "log_diario_id")
    private LogDiarioEquipamento logDiario;

    // Todas as associações abaixo são opcionais (sem optional = false)
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "contrato_id")
    private ContratoLocacao contrato;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "obra_cliente_id")
    private ObraCliente obraCliente;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "equipamento_id")
    private Equipamento equipamento;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TipoLancamento tipo;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private CategoriaLancamento categoria;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal valor;

    @Column(nullable = false)
    private LocalDate dataCompetencia;

    @Column(nullable = false)
    private LocalDate dataVencimento;

    private LocalDate dataPagamento;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private StatusLancamento status;

    private String descricao;
}
```

### CustoIndireto

`backend/src/main/java/br/com/erplocacao/domain/entity/CustoIndireto.java`

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.CategoriaIndireta;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
@Table(name = "custo_indireto")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class CustoIndireto extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "funcionario_id", nullable = false)
    private Funcionario funcionario;

    @Column(nullable = false)
    private LocalDate mesReferencia;

    @Column(precision = 12, scale = 2)
    private BigDecimal custoPessoal;

    @Column(precision = 12, scale = 2)
    private BigDecimal custoVeiculo;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private CategoriaIndireta categoria;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal total;
}
```

---

## Repository

`backend/src/main/java/br/com/erplocacao/domain/repository/LancamentoFinanceiroRepository.java`

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.LancamentoFinanceiro;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.UUID;

public interface LancamentoFinanceiroRepository extends JpaRepository<LancamentoFinanceiro, UUID> {

    /**
     * Usado pelo LogDiarioService ao atualizar um log:
     * apaga os lançamentos gerados automaticamente antes de recriar.
     */
    @Modifying
    @Query("DELETE FROM LancamentoFinanceiro l WHERE l.logDiario.id = :logId")
    void deleteByLogDiarioId(@Param("logId") UUID logId);
}
```

---

## DTOs

### Request

`backend/src/main/java/br/com/erplocacao/dto/request/LancamentoFinanceiroRequest.java`

```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.CategoriaLancamento;
import br.com.erplocacao.domain.enums.StatusLancamento;
import br.com.erplocacao.domain.enums.TipoLancamento;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record LancamentoFinanceiroRequest(
        UUID contratoId,          // opcional
        UUID obraClienteId,       // opcional
        UUID equipamentoId,       // opcional
        @NotNull TipoLancamento tipo,
        @NotNull CategoriaLancamento categoria,
        @NotNull @Positive BigDecimal valor,
        @NotNull LocalDate dataCompetencia,
        @NotNull LocalDate dataVencimento,
        LocalDate dataPagamento,  // opcional
        @NotNull StatusLancamento status,
        String descricao          // opcional
) {}
```

### Response

`backend/src/main/java/br/com/erplocacao/dto/response/LancamentoFinanceiroResponse.java`

```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.LancamentoFinanceiro;
import br.com.erplocacao.domain.enums.CategoriaLancamento;
import br.com.erplocacao.domain.enums.StatusLancamento;
import br.com.erplocacao.domain.enums.TipoLancamento;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record LancamentoFinanceiroResponse(
        UUID id,
        UUID logDiarioId,        // não-null = gerado automaticamente pelo LogDiário
        UUID contratoId,
        UUID obraClienteId,
        String obraClienteNome,
        UUID equipamentoId,
        String equipamentoCodigo,
        TipoLancamento tipo,
        CategoriaLancamento categoria,
        BigDecimal valor,
        LocalDate dataCompetencia,
        LocalDate dataVencimento,
        LocalDate dataPagamento,
        StatusLancamento status,
        String descricao
) {
    public static LancamentoFinanceiroResponse from(LancamentoFinanceiro l) {
        return new LancamentoFinanceiroResponse(
                l.getId(),
                l.getLogDiario() != null ? l.getLogDiario().getId() : null,
                l.getContrato() != null ? l.getContrato().getId() : null,
                l.getObraCliente() != null ? l.getObraCliente().getId() : null,
                l.getObraCliente() != null ? l.getObraCliente().getNome() : null,
                l.getEquipamento() != null ? l.getEquipamento().getId() : null,
                l.getEquipamento() != null ? l.getEquipamento().getCodigo() : null,
                l.getTipo(),
                l.getCategoria(),
                l.getValor(),
                l.getDataCompetencia(),
                l.getDataVencimento(),
                l.getDataPagamento(),
                l.getStatus(),
                l.getDescricao());
    }
}
```

---

## Service

`backend/src/main/java/br/com/erplocacao/service/LancamentoFinanceiroService.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ContratoLocacao;
import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.entity.LancamentoFinanceiro;
import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.repository.ContratoLocacaoRepository;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.LancamentoFinanceiroRepository;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.dto.request.LancamentoFinanceiroRequest;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

@Service
@RequiredArgsConstructor
public class LancamentoFinanceiroService {

    private final LancamentoFinanceiroRepository lancamentoRepository;
    private final ContratoLocacaoRepository contratoRepository;
    private final ObraClienteRepository obraClienteRepository;
    private final EquipamentoRepository equipamentoRepository;

    public Page<LancamentoFinanceiro> listar(Pageable pageable) {
        return lancamentoRepository.findAll(pageable);
    }

    public LancamentoFinanceiro buscarPorId(UUID id) {
        return lancamentoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Lançamento não encontrado: " + id));
    }

    @Transactional
    public LancamentoFinanceiro criar(LancamentoFinanceiroRequest req) {
        // resolveOptional retorna null se id == null, busca no repo se != null
        ContratoLocacao contrato   = resolveOptional(req.contratoId(), contratoRepository, "Contrato");
        ObraCliente obra           = resolveOptional(req.obraClienteId(), obraClienteRepository, "Obra");
        Equipamento equipamento    = resolveOptional(req.equipamentoId(), equipamentoRepository, "Equipamento");

        LancamentoFinanceiro lancamento = LancamentoFinanceiro.builder()
                .contrato(contrato)
                .obraCliente(obra)
                .equipamento(equipamento)
                .tipo(req.tipo())
                .categoria(req.categoria())
                .valor(req.valor())
                .dataCompetencia(req.dataCompetencia())
                .dataVencimento(req.dataVencimento())
                .dataPagamento(req.dataPagamento())
                .status(req.status())
                .descricao(req.descricao())
                .build();

        return lancamentoRepository.save(lancamento);
    }

    @Transactional
    public LancamentoFinanceiro atualizar(UUID id, LancamentoFinanceiroRequest req) {
        LancamentoFinanceiro lancamento = buscarPorId(id);

        lancamento.setContrato(resolveOptional(req.contratoId(), contratoRepository, "Contrato"));
        lancamento.setObraCliente(resolveOptional(req.obraClienteId(), obraClienteRepository, "Obra"));
        lancamento.setEquipamento(resolveOptional(req.equipamentoId(), equipamentoRepository, "Equipamento"));
        lancamento.setTipo(req.tipo());
        lancamento.setCategoria(req.categoria());
        lancamento.setValor(req.valor());
        lancamento.setDataCompetencia(req.dataCompetencia());
        lancamento.setDataVencimento(req.dataVencimento());
        lancamento.setDataPagamento(req.dataPagamento());
        lancamento.setStatus(req.status());
        lancamento.setDescricao(req.descricao());

        return lancamentoRepository.save(lancamento);
    }

    @Transactional
    public void deletar(UUID id) {
        lancamentoRepository.delete(buscarPorId(id));
    }

    /**
     * Resolve FK opcional: se id == null retorna null; se id != null busca ou lança ResourceNotFoundException.
     */
    @SuppressWarnings("unchecked")
    private <T, R extends org.springframework.data.jpa.repository.JpaRepository<T, UUID>> T resolveOptional(
            UUID id, R repo, String name) {
        if (id == null) return null;
        return repo.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException(name + " não encontrado: " + id));
    }
}
```

---

## Controller

`backend/src/main/java/br/com/erplocacao/controller/LancamentoFinanceiroController.java`

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.LancamentoFinanceiroRequest;
import br.com.erplocacao.dto.response.LancamentoFinanceiroResponse;
import br.com.erplocacao.service.LancamentoFinanceiroService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.UUID;

@RestController
@RequestMapping("/api/v1/lancamentos")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'FINANCEIRO')")
public class LancamentoFinanceiroController {

    private final LancamentoFinanceiroService lancamentoService;

    @GetMapping
    public Page<LancamentoFinanceiroResponse> listar(Pageable pageable) {
        return lancamentoService.listar(pageable).map(LancamentoFinanceiroResponse::from);
    }

    @GetMapping("/{id}")
    public LancamentoFinanceiroResponse buscar(@PathVariable UUID id) {
        return LancamentoFinanceiroResponse.from(lancamentoService.buscarPorId(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public LancamentoFinanceiroResponse criar(@Valid @RequestBody LancamentoFinanceiroRequest req) {
        return LancamentoFinanceiroResponse.from(lancamentoService.criar(req));
    }

    @PutMapping("/{id}")
    public LancamentoFinanceiroResponse atualizar(@PathVariable UUID id, @Valid @RequestBody LancamentoFinanceiroRequest req) {
        return LancamentoFinanceiroResponse.from(lancamentoService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        lancamentoService.deletar(id);
    }
}
```

**Nota:** RBAC é `ADMIN` ou `FINANCEIRO` (diferente dos demais módulos que usam `OPERADOR`).

---

## Frontend

`frontend/src/pages/financeiro/FinanceiroPage.tsx`

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { LancamentoFinanceiro, ObraCliente, Equipamento, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { TrendingUp, TrendingDown, Clock, CheckCircle, XCircle, AlertTriangle, Plus, Pencil, Zap, ChevronUp, ChevronDown, ChevronsUpDown } from 'lucide-react';

const statusColors: Record<string, string> = {
  PENDENTE: 'bg-yellow-50 text-yellow-700',
  PAGO: 'bg-emerald-50 text-emerald-700',
  CANCELADO: 'bg-slate-100 text-slate-500',
  VENCIDO: 'bg-red-50 text-red-600',
};
const statusIcons: Record<string, React.ReactNode> = {
  PENDENTE: <Clock size={12} />, PAGO: <CheckCircle size={12} />,
  CANCELADO: <XCircle size={12} />, VENCIDO: <AlertTriangle size={12} />,
};

function formatBRL(v: number) {
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);
}
function formatDate(d: string) {
  return new Date(d + 'T00:00:00').toLocaleDateString('pt-BR');
}

const CATEGORIA_LABELS: Record<string, string> = {
  LOCACAO: 'Locação', PESSOAL: 'Pessoal', DIESEL: 'Diesel',
  MANUTENCAO: 'Manutenção', ADMINISTRATIVO: 'Administrativo',
};

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

const empty = {
  contratoId: '', obraClienteId: '', equipamentoId: '', tipo: 'RECEITA',
  categoria: 'LOCACAO', valor: '', dataCompetencia: new Date().toISOString().slice(0, 10),
  dataVencimento: '', dataPagamento: '', status: 'PENDENTE', descricao: '',
};

export default function FinanceiroPage() {
  const qc = useQueryClient();
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<LancamentoFinanceiro | null>(null);
  const [form, setForm] = useState<typeof empty>({ ...empty });
  const [err, setErr] = useState('');
  const [sortKey, setSortKey] = useState('dataVencimento');
  const [sortDir, setSortDir] = useState<SortDir>('desc');

  const { data, isLoading } = useQuery<Page<LancamentoFinanceiro>>({
    queryKey: ['lancamentos'],
    queryFn: () => api.get('/api/v1/lancamentos?size=50&sort=dataVencimento,desc').then(r => r.data),
  });

  const { data: obras } = useQuery<Page<ObraCliente>>({
    queryKey: ['obras-select'],
    queryFn: () => api.get('/api/v1/obras?size=100&sort=nome').then(r => r.data),
  });

  const { data: equipamentos } = useQuery<Page<Equipamento>>({
    queryKey: ['equipamentos-select'],
    queryFn: () => api.get('/api/v1/equipamentos?size=100&sort=codigo').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) =>
      editing
        ? api.put(`/api/v1/lancamentos/${editing.id}`, payload)
        : api.post('/api/v1/lancamentos', payload),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['lancamentos'] }); closeModal(); },
    onError: (e: any) => setErr(e.response?.data?.message ?? 'Erro ao salvar'),
  });

  function openNew() { setEditing(null); setForm({ ...empty }); setErr(''); setModal(true); }
  function openEdit(l: LancamentoFinanceiro) {
    setEditing(l);
    setForm({
      contratoId: '', obraClienteId: l.obraClienteId ?? '',
      equipamentoId: l.equipamentoId ?? '', tipo: l.tipo,
      categoria: l.categoria, valor: l.valor.toString(),
      dataCompetencia: l.dataCompetencia, dataVencimento: l.dataVencimento,
      dataPagamento: l.dataPagamento ?? '', status: l.status, descricao: l.descricao ?? '',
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
      contratoId: form.contratoId || null,
      obraClienteId: form.obraClienteId || null,
      equipamentoId: form.equipamentoId || null,
      dataPagamento: form.dataPagamento || null,
      valor: Number(form.valor),
    });
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  const lancamentos = data?.content ?? [];
  // KPIs sobre todos os lançamentos da página
  const receitas = lancamentos.filter(l => l.tipo === 'RECEITA' && l.status === 'PAGO').reduce((s, l) => s + l.valor, 0);
  const despesas = lancamentos.filter(l => l.tipo === 'DESPESA' && l.status === 'PAGO').reduce((s, l) => s + l.valor, 0);
  const pendentes = lancamentos.filter(l => l.status === 'PENDENTE').length;

  const sorted = useMemo(() => {
    return [...lancamentos].sort((a, b) => {
      const k = sortKey as keyof LancamentoFinanceiro;
      const av = String(a[k] ?? '');
      const bv = String(b[k] ?? '');
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [lancamentos, sortKey, sortDir]);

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
          <h1 className="text-2xl font-bold text-gray-900">Financeiro</h1>
          <p className="text-slate-500 text-sm mt-1">Lançamentos de receitas e despesas</p>
        </div>
        <button onClick={openNew}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={16} /> Novo Lançamento
        </button>
      </div>

      {/* KPI Cards */}
      <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="flex items-center gap-2 text-slate-500 text-xs uppercase tracking-wider mb-2">
            <TrendingUp size={14} className="text-emerald-600" /> Receitas Pagas
          </div>
          <div className="text-2xl font-bold text-emerald-600">{formatBRL(receitas)}</div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="flex items-center gap-2 text-slate-500 text-xs uppercase tracking-wider mb-2">
            <TrendingDown size={14} className="text-red-600" /> Despesas Pagas
          </div>
          <div className="text-2xl font-bold text-red-600">{formatBRL(despesas)}</div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="flex items-center gap-2 text-slate-500 text-xs uppercase tracking-wider mb-2">
            <Clock size={14} className="text-yellow-600" /> Pendentes
          </div>
          <div className="text-2xl font-bold text-yellow-600">{pendentes}</div>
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
                  {thL('tipo', 'Tipo')}
                  {thL('categoria', 'Categoria')}
                  {thL('descricao', 'Descrição')}
                  {thL('obraClienteNome', 'Obra')}
                  {thL('dataCompetencia', 'Competência')}
                  {thL('dataVencimento', 'Vencimento')}
                  {thR('valor', 'Valor')}
                  {thL('status', 'Status')}
                  <th className="px-4 py-3 text-left">Origem</th>
                  <th className="px-4 py-3" />
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {sorted.map(l => (
                  <tr key={l.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-4 py-3">
                      <span className={`inline-flex items-center gap-1 text-xs font-medium ${l.tipo === 'RECEITA' ? 'text-emerald-600' : 'text-red-600'}`}>
                        {l.tipo === 'RECEITA' ? <TrendingUp size={12} /> : <TrendingDown size={12} />}{l.tipo}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-slate-500 text-xs">{CATEGORIA_LABELS[l.categoria] ?? l.categoria}</td>
                    <td className="px-4 py-3 text-gray-600">{l.descricao ?? '—'}</td>
                    <td className="px-4 py-3 text-slate-500">{l.obraClienteNome ?? '—'}</td>
                    <td className="px-4 py-3 text-slate-500">{formatDate(l.dataCompetencia)}</td>
                    <td className="px-4 py-3 text-slate-500">{formatDate(l.dataVencimento)}</td>
                    <td className="px-4 py-3 text-right font-medium">
                      <span className={l.tipo === 'RECEITA' ? 'text-emerald-600' : 'text-red-600'}>{formatBRL(l.valor)}</span>
                    </td>
                    <td className="px-4 py-3">
                      <span className={`inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-xs font-medium ${statusColors[l.status] ?? ''}`}>
                        {statusIcons[l.status]}{l.status}
                      </span>
                    </td>
                    <td className="px-4 py-3">
                      {l.logDiarioId ? (
                        // Lançamento gerado automaticamente pelo LogDiário
                        <span className="inline-flex items-center gap-1 text-xs text-blue-600 bg-blue-50 px-2 py-0.5 rounded-full">
                          <Zap size={10} /> Auto
                        </span>
                      ) : (
                        <span className="text-xs text-slate-600">Manual</span>
                      )}
                    </td>
                    <td className="px-4 py-3 text-right">
                      <button onClick={() => openEdit(l)} className="text-slate-500 hover:text-blue-600 transition-colors p-1">
                        <Pencil size={14} />
                      </button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
            {sorted.length === 0 && <div className="text-center py-12 text-slate-500">Nenhum lançamento cadastrado</div>}
          </div>
          {data && (
            <div className="px-4 py-3 border-t border-slate-200 text-slate-500 text-xs">{data.totalElements} lançamentos</div>
          )}
        </div>
      )}

      <Modal open={modal} onClose={closeModal} title={editing ? 'Editar Lançamento' : 'Novo Lançamento'} size="lg">
        <form onSubmit={handleSubmit} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={2}>
            <Field label="Tipo" required>
              <Select value={form.tipo} onChange={e => set('tipo', e.target.value)} required>
                <option value="RECEITA">Receita</option>
                <option value="DESPESA">Despesa</option>
              </Select>
            </Field>
            <Field label="Categoria" required>
              <Select value={form.categoria} onChange={e => set('categoria', e.target.value)} required>
                <option value="LOCACAO">Locação</option>
                <option value="PESSOAL">Pessoal</option>
                <option value="DIESEL">Diesel</option>
                <option value="MANUTENCAO">Manutenção</option>
                <option value="ADMINISTRATIVO">Administrativo</option>
              </Select>
            </Field>
            <Field label="Valor (R$)" required>
              <Input type="number" value={form.valor} onChange={e => set('valor', e.target.value)} step="0.01" required />
            </Field>
            <Field label="Status" required>
              <Select value={form.status} onChange={e => set('status', e.target.value)} required>
                <option value="PENDENTE">Pendente</option>
                <option value="PAGO">Pago</option>
                <option value="CANCELADO">Cancelado</option>
              </Select>
            </Field>
            <Field label="Data de Competência" required>
              <Input type="date" value={form.dataCompetencia} onChange={e => set('dataCompetencia', e.target.value)} required />
            </Field>
            <Field label="Data de Vencimento" required>
              <Input type="date" value={form.dataVencimento} onChange={e => set('dataVencimento', e.target.value)} required />
            </Field>
            <Field label="Data de Pagamento">
              <Input type="date" value={form.dataPagamento} onChange={e => set('dataPagamento', e.target.value)} />
            </Field>
            <Field label="Obra / Cliente">
              <Select value={form.obraClienteId} onChange={e => set('obraClienteId', e.target.value)}>
                <option value="">Nenhuma</option>
                {obras?.content.map(o => <option key={o.id} value={o.id}>{o.nome}</option>)}
              </Select>
            </Field>
            <Field label="Equipamento">
              <Select value={form.equipamentoId} onChange={e => set('equipamentoId', e.target.value)}>
                <option value="">Nenhum</option>
                {equipamentos?.content.map(e => <option key={e.id} value={e.id}>{e.codigo} — {e.modelo}</option>)}
              </Select>
            </Field>
            <Field label="Descrição">
              <Input value={form.descricao} onChange={e => set('descricao', e.target.value)} placeholder="Observações…" />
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

- `contratoId`, `obraClienteId`, `equipamentoId` são completamente opcionais — o frontend envia `null` quando não selecionados.
- `resolveOptional(id, repo, name)`: se `id == null` retorna `null`; se `id != null` busca no repository ou lança `ResourceNotFoundException`.
- `logDiarioId` é preenchido apenas pelo `LogDiarioService` (criação automática) — nunca pelo controller de lançamentos.
- KPIs da tela: "Receitas Pagas" = soma de RECEITA com status PAGO; "Despesas Pagas" = soma de DESPESA com status PAGO; "Pendentes" = count de status PENDENTE.
- A coluna "Origem" exibe badge "Auto" (azul, ícone Zap) quando `logDiarioId != null`, ou "Manual" quando null.
- `deleteByLogDiarioId` no repository é usado pelo `LogDiarioService.atualizar()` para limpar lançamentos antes de recriar.
- RBAC: roles `ADMIN` e `FINANCEIRO` (não `OPERADOR`).

---

## Testes (service)

`backend/src/test/java/br/com/erplocacao/service/LancamentoFinanceiroServiceTest.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ContratoLocacao;
import br.com.erplocacao.domain.entity.LancamentoFinanceiro;
import br.com.erplocacao.domain.entity.ObraCliente;
import br.com.erplocacao.domain.enums.CategoriaLancamento;
import br.com.erplocacao.domain.enums.StatusLancamento;
import br.com.erplocacao.domain.enums.TipoLancamento;
import br.com.erplocacao.domain.repository.ContratoLocacaoRepository;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.LancamentoFinanceiroRepository;
import br.com.erplocacao.domain.repository.ObraClienteRepository;
import br.com.erplocacao.dto.request.LancamentoFinanceiroRequest;
import br.com.erplocacao.exception.ResourceNotFoundException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Optional;
import java.util.UUID;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class LancamentoFinanceiroServiceTest {

    @Mock private LancamentoFinanceiroRepository lancamentoRepository;
    @Mock private ContratoLocacaoRepository contratoRepository;
    @Mock private ObraClienteRepository obraClienteRepository;
    @Mock private EquipamentoRepository equipamentoRepository;

    @InjectMocks
    private LancamentoFinanceiroService service;

    private LancamentoFinanceiroRequest req(UUID contratoId, UUID obraId, UUID equipamentoId) {
        return new LancamentoFinanceiroRequest(contratoId, obraId, equipamentoId,
                TipoLancamento.RECEITA, CategoriaLancamento.LOCACAO,
                new BigDecimal("5000"),
                LocalDate.of(2024, 3, 1), LocalDate.of(2024, 3, 31),
                null, StatusLancamento.PENDENTE, "Locação mensal");
    }

    @Test
    void criar_semAssociacoes_deveSalvarLancamento() {
        when(lancamentoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));
        service.criar(req(null, null, null));

        ArgumentCaptor<LancamentoFinanceiro> cap = ArgumentCaptor.forClass(LancamentoFinanceiro.class);
        verify(lancamentoRepository).save(cap.capture());
        assertThat(cap.getValue().getContrato()).isNull();
        assertThat(cap.getValue().getObraCliente()).isNull();
        assertThat(cap.getValue().getEquipamento()).isNull();
        assertThat(cap.getValue().getTipo()).isEqualTo(TipoLancamento.RECEITA);
        assertThat(cap.getValue().getValor()).isEqualByComparingTo(new BigDecimal("5000"));
    }

    @Test
    void criar_comContratoEObra_deveAssociarAmbos() {
        UUID contratoId = UUID.randomUUID();
        UUID obraId = UUID.randomUUID();
        ContratoLocacao contrato = new ContratoLocacao();
        ObraCliente obra = ObraCliente.builder().nome("Obra A").build();
        when(contratoRepository.findById(contratoId)).thenReturn(Optional.of(contrato));
        when(obraClienteRepository.findById(obraId)).thenReturn(Optional.of(obra));
        when(lancamentoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        service.criar(req(contratoId, obraId, null));

        ArgumentCaptor<LancamentoFinanceiro> cap = ArgumentCaptor.forClass(LancamentoFinanceiro.class);
        verify(lancamentoRepository).save(cap.capture());
        assertThat(cap.getValue().getContrato()).isEqualTo(contrato);
        assertThat(cap.getValue().getObraCliente()).isEqualTo(obra);
    }

    @Test
    void criar_quandoContratoNaoEncontrado_deveLancarResourceNotFoundException() {
        UUID contratoId = UUID.randomUUID();
        when(contratoRepository.findById(contratoId)).thenReturn(Optional.empty());
        assertThatThrownBy(() -> service.criar(req(contratoId, null, null)))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessageContaining(contratoId.toString());
    }

    @Test
    void atualizar_deveAtualizarCampos() {
        UUID id = UUID.randomUUID();
        LancamentoFinanceiro lancamento = LancamentoFinanceiro.builder()
                .tipo(TipoLancamento.RECEITA).categoria(CategoriaLancamento.LOCACAO)
                .valor(new BigDecimal("3000"))
                .dataCompetencia(LocalDate.of(2024, 1, 1))
                .dataVencimento(LocalDate.of(2024, 1, 31))
                .status(StatusLancamento.PENDENTE).build();
        when(lancamentoRepository.findById(id)).thenReturn(Optional.of(lancamento));
        when(lancamentoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        LancamentoFinanceiroRequest req = new LancamentoFinanceiroRequest(
                null, null, null, TipoLancamento.DESPESA, CategoriaLancamento.PESSOAL,
                new BigDecimal("1200"), LocalDate.of(2024, 3, 1), LocalDate.of(2024, 3, 31),
                LocalDate.of(2024, 3, 20), StatusLancamento.PAGO, "Salário");
        service.atualizar(id, req);

        assertThat(lancamento.getTipo()).isEqualTo(TipoLancamento.DESPESA);
        assertThat(lancamento.getValor()).isEqualByComparingTo(new BigDecimal("1200"));
        assertThat(lancamento.getStatus()).isEqualTo(StatusLancamento.PAGO);
        assertThat(lancamento.getDataPagamento()).isEqualTo(LocalDate.of(2024, 3, 20));
    }
}
```

---

## Arquivos a criar

```
backend/src/main/resources/db/migration/V12__create_custo_indireto.sql
backend/src/main/resources/db/migration/V13__create_lancamento_financeiro.sql
backend/src/main/java/br/com/erplocacao/domain/enums/TipoLancamento.java
backend/src/main/java/br/com/erplocacao/domain/enums/CategoriaLancamento.java
backend/src/main/java/br/com/erplocacao/domain/enums/StatusLancamento.java
backend/src/main/java/br/com/erplocacao/domain/enums/CategoriaIndireta.java
backend/src/main/java/br/com/erplocacao/domain/entity/LancamentoFinanceiro.java
backend/src/main/java/br/com/erplocacao/domain/entity/CustoIndireto.java
backend/src/main/java/br/com/erplocacao/domain/repository/LancamentoFinanceiroRepository.java
backend/src/main/java/br/com/erplocacao/dto/request/LancamentoFinanceiroRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/LancamentoFinanceiroResponse.java
backend/src/main/java/br/com/erplocacao/service/LancamentoFinanceiroService.java
backend/src/main/java/br/com/erplocacao/controller/LancamentoFinanceiroController.java
frontend/src/pages/financeiro/FinanceiroPage.tsx
backend/src/test/java/br/com/erplocacao/service/LancamentoFinanceiroServiceTest.java
```
