# Módulo Cargo — ERP Locação de Máquinas Pesadas

Cargos definem o perfil profissional e os parâmetros financeiros dos funcionários.
Cada cargo guarda salário base, benefícios e percentuais de encargos patronais CLT.
O `CustoFuncionarioService` usa esses dados para calcular o custo total mensal e o
valor da hora de trabalho (HH normal, HH extra 50%/70%/100%).

---

## Entity

### `BaseEntity.java`

```java
package br.com.erplocacao.domain.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.LocalDateTime;
import java.util.UUID;

@Getter
@Setter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

### `Cargo.java`

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.Regime;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;

@Entity
@Table(name = "cargo")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Cargo extends BaseEntity {

    @Column(nullable = false, unique = true)
    private String nome;

    private String nivel;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal salarioBase;

    @Column(precision = 8, scale = 2)
    private BigDecimal valeTransporteDia;

    @Column(precision = 8, scale = 2)
    private BigDecimal valeRefeicaoDia;

    @Column(precision = 10, scale = 2)
    private BigDecimal planoDeSaude;

    @Column(precision = 10, scale = 2)
    private BigDecimal planoOdonto;

    @Column(precision = 10, scale = 2)
    private BigDecimal seguroVida;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Regime regime;

    @Column(precision = 5, scale = 4)
    @Builder.Default
    private BigDecimal percInssPatronal = new BigDecimal("0.20");

    @Column(precision = 5, scale = 4)
    @Builder.Default
    private BigDecimal percRatFap = new BigDecimal("0.03");

    @Column(precision = 5, scale = 4)
    @Builder.Default
    private BigDecimal percTerceiros = new BigDecimal("0.058");
}
```

### `Regime.java`

```java
package br.com.erplocacao.domain.enums;

public enum Regime {
    CLT, PJ
}
```

---

## Repository

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.enums.Regime;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;
import java.util.UUID;

public interface CargoRepository extends JpaRepository<Cargo, UUID> {
    Optional<Cargo> findByNome(String nome);
    List<Cargo> findByRegime(Regime regime);
}
```

---

## Service

### `CargoService.java`

Regras de negócio:
- Nome é único; tentar criar com nome duplicado lança `BusinessException`
- Exclusão é **direta** (`cargoRepository.delete(cargo)`) — não há soft delete
- Cargos vinculados a funcionários não podem ser excluídos (banco gera
  `DataIntegrityViolationException` por FK constraint)

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.repository.CargoRepository;
import br.com.erplocacao.dto.request.CargoRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

@Service
@RequiredArgsConstructor
public class CargoService {

    private final CargoRepository cargoRepository;

    public Page<Cargo> listar(Pageable pageable) {
        return cargoRepository.findAll(pageable);
    }

    public Cargo buscarPorId(UUID id) {
        return cargoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Cargo não encontrado"));
    }

    @Transactional
    public Cargo criar(CargoRequest req) {
        cargoRepository.findByNome(req.nome()).ifPresent(c -> {
            throw new BusinessException("Já existe um cargo com este nome");
        });
        Cargo cargo = Cargo.builder()
                .nome(req.nome()).nivel(req.nivel())
                .salarioBase(req.salarioBase())
                .valeTransporteDia(req.valeTransporteDia())
                .valeRefeicaoDia(req.valeRefeicaoDia())
                .planoDeSaude(req.planoDeSaude())
                .planoOdonto(req.planoOdonto())
                .seguroVida(req.seguroVida())
                .regime(req.regime())
                .build();
        return cargoRepository.save(cargo);
    }

    @Transactional
    public Cargo atualizar(UUID id, CargoRequest req) {
        Cargo cargo = buscarPorId(id);
        cargo.setNome(req.nome());
        cargo.setNivel(req.nivel());
        cargo.setSalarioBase(req.salarioBase());
        cargo.setValeTransporteDia(req.valeTransporteDia());
        cargo.setValeRefeicaoDia(req.valeRefeicaoDia());
        cargo.setPlanoDeSaude(req.planoDeSaude());
        cargo.setPlanoOdonto(req.planoOdonto());
        cargo.setSeguroVida(req.seguroVida());
        cargo.setRegime(req.regime());
        return cargoRepository.save(cargo);
    }

    @Transactional
    public void deletar(UUID id) {
        Cargo cargo = buscarPorId(id);
        cargoRepository.delete(cargo);
    }
}
```

### `CustoFuncionarioService.java`

Calcula custo total mensal e valor-hora de cada funcionário com base no cargo.

**Fórmula CLT:**
```
custoTotal = salarioBase
           + (valeTransporteDia × 22)
           + (valeRefeicaoDia × 22)
           + planoDeSaude + planoOdonto + seguroVida
           + salarioBase × (percInssPatronal + percRatFap + percTerceiros)   -- encargos
           + salarioBase / 12                                                  -- férias (1/12)
           + salarioBase / 12                                                  -- 13º (1/12)
           + salarioBase × 0.08                                                -- FGTS 8%
           + salarioBase × 0.40 / 12                                           -- multa FGTS (1/12)
```

**Fórmula PJ:**
```
custoTotal = salarioBase + (valeTransporteDia × 22)
```

**Valor HH:**
- NORMAL   = custoTotal / 220
- EXTRA50  = hhNormal × 1.5
- EXTRA70  = hhNormal × 1.7
- EXTRA100 = hhNormal × 2.0

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.enums.TipoHH;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.math.RoundingMode;

@Service
public class CustoFuncionarioService {

    private static final BigDecimal DIAS_UTEIS = BigDecimal.valueOf(22);
    private static final BigDecimal HORAS_MES = BigDecimal.valueOf(220);
    private static final BigDecimal FGTS = new BigDecimal("0.08");
    private static final BigDecimal MULTA_FGTS = new BigDecimal("0.40");

    public BigDecimal calcularCustoTotal(Funcionario funcionario) {
        Cargo cargo = funcionario.getCargo();

        if (funcionario.getTipoRegime() == Regime.PJ) {
            BigDecimal vt = safe(cargo.getValeTransporteDia()).multiply(DIAS_UTEIS);
            return cargo.getSalarioBase().add(vt);
        }

        BigDecimal salario    = cargo.getSalarioBase();
        BigDecimal vt         = safe(cargo.getValeTransporteDia()).multiply(DIAS_UTEIS);
        BigDecimal vr         = safe(cargo.getValeRefeicaoDia()).multiply(DIAS_UTEIS);
        BigDecimal beneficios = safe(cargo.getPlanoDeSaude())
                                    .add(safe(cargo.getPlanoOdonto()))
                                    .add(safe(cargo.getSeguroVida()));

        BigDecimal percEncargos = safe(cargo.getPercInssPatronal())
                                    .add(safe(cargo.getPercRatFap()))
                                    .add(safe(cargo.getPercTerceiros()));
        BigDecimal encargos     = salario.multiply(percEncargos).setScale(2, RoundingMode.HALF_UP);

        BigDecimal ferias         = salario.divide(BigDecimal.valueOf(12), 2, RoundingMode.HALF_UP);
        BigDecimal decimoTerceiro = ferias;
        BigDecimal fgts           = salario.multiply(FGTS).setScale(2, RoundingMode.HALF_UP);
        BigDecimal multaFgts      = salario.multiply(MULTA_FGTS)
                                           .divide(BigDecimal.valueOf(12), 2, RoundingMode.HALF_UP);

        return salario
                .add(vt).add(vr).add(beneficios).add(encargos)
                .add(ferias).add(decimoTerceiro).add(fgts).add(multaFgts);
    }

    public BigDecimal calcularValorHH(Funcionario funcionario, TipoHH tipo) {
        BigDecimal custoTotal = calcularCustoTotal(funcionario);
        BigDecimal hhNormal = custoTotal.divide(HORAS_MES, 4, RoundingMode.HALF_UP);
        return switch (tipo) {
            case NORMAL   -> hhNormal;
            case EXTRA50  -> hhNormal.multiply(new BigDecimal("1.5")).setScale(4, RoundingMode.HALF_UP);
            case EXTRA70  -> hhNormal.multiply(new BigDecimal("1.7")).setScale(4, RoundingMode.HALF_UP);
            case EXTRA100 -> hhNormal.multiply(new BigDecimal("2.0")).setScale(4, RoundingMode.HALF_UP);
        };
    }

    private BigDecimal safe(BigDecimal value) {
        return value != null ? value : BigDecimal.ZERO;
    }
}
```

---

## Controller

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.CargoRequest;
import br.com.erplocacao.dto.response.CargoResponse;
import br.com.erplocacao.service.CargoService;
import br.com.erplocacao.service.CustoFuncionarioService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.UUID;

@RestController
@RequestMapping("/api/v1/cargos")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMIN')")
public class CargoController {

    private final CargoService cargoService;
    private final CustoFuncionarioService custoService;

    @GetMapping
    public Page<CargoResponse> listar(Pageable pageable) {
        return cargoService.listar(pageable).map(CargoResponse::from);
    }

    @GetMapping("/{id}")
    public CargoResponse buscar(@PathVariable UUID id) {
        return CargoResponse.from(cargoService.buscarPorId(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public CargoResponse criar(@Valid @RequestBody CargoRequest req) {
        return CargoResponse.from(cargoService.criar(req));
    }

    @PutMapping("/{id}")
    public CargoResponse atualizar(@PathVariable UUID id, @Valid @RequestBody CargoRequest req) {
        return CargoResponse.from(cargoService.atualizar(id, req));
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        cargoService.deletar(id);
    }
}
```

**Segurança:** todas as rotas exigem `ROLE_ADMIN`.

---

## DTOs

### `CargoRequest.java`

```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.Regime;
import jakarta.validation.constraints.*;

import java.math.BigDecimal;

public record CargoRequest(
        @NotBlank String nome,
        String nivel,
        @NotNull @Positive BigDecimal salarioBase,
        BigDecimal valeTransporteDia,
        BigDecimal valeRefeicaoDia,
        BigDecimal planoDeSaude,
        BigDecimal planoOdonto,
        BigDecimal seguroVida,
        @NotNull Regime regime
) {}
```

### `CargoResponse.java`

```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.enums.Regime;

import java.math.BigDecimal;
import java.util.UUID;

public record CargoResponse(
        UUID id,
        String nome,
        String nivel,
        BigDecimal salarioBase,
        BigDecimal valeTransporteDia,
        BigDecimal valeRefeicaoDia,
        BigDecimal planoDeSaude,
        BigDecimal planoOdonto,
        BigDecimal seguroVida,
        Regime regime,
        BigDecimal percInssPatronal,
        BigDecimal percRatFap,
        BigDecimal percTerceiros
) {
    public static CargoResponse from(Cargo c) {
        return new CargoResponse(c.getId(), c.getNome(), c.getNivel(), c.getSalarioBase(),
                c.getValeTransporteDia(), c.getValeRefeicaoDia(), c.getPlanoDeSaude(),
                c.getPlanoOdonto(), c.getSeguroVida(), c.getRegime(),
                c.getPercInssPatronal(), c.getPercRatFap(), c.getPercTerceiros());
    }
}
```

### `CustoFuncionarioResponse.java`

```java
package br.com.erplocacao.dto.response;

import java.math.BigDecimal;
import java.util.UUID;

public record CustoFuncionarioResponse(
        UUID funcionarioId,
        String nomeCompleto,
        BigDecimal custoTotal,
        BigDecimal hhNormal,
        BigDecimal hhExtra50,
        BigDecimal hhExtra70,
        BigDecimal hhExtra100
) {}
```

### `TipoHH.java`

```java
package br.com.erplocacao.domain.enums;

public enum TipoHH {
    NORMAL, EXTRA50, EXTRA70, EXTRA100
}
```

---

## Frontend

### Tipo TypeScript (`types/index.ts` — trecho Cargo)

```typescript
export type Regime = 'CLT' | 'PJ';

export interface Cargo {
  id: string;
  nome: string;
  nivel: string | null;
  salarioBase: number;
  valeTransporteDia: number | null;
  valeRefeicaoDia: number | null;
  planoDeSaude: number | null;
  planoOdonto: number | null;
  seguroVida: number | null;
  regime: Regime;
  percInssPatronal: number;
  percRatFap: number;
  percTerceiros: number;
}
```

### `CargosPage.tsx`

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { Cargo, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { Plus, Pencil, Trash2, ChevronUp, ChevronDown, ChevronsUpDown } from 'lucide-react';

function formatBRL(v?: number | null) {
  if (v == null) return '—';
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);
}
function fmtPct(v?: number | null) {
  if (v == null) return '—';
  return (v * 100).toFixed(1) + '%';
}

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

const empty = {
  nome: '', nivel: '', regime: 'CLT',
  salarioBase: '', valeTransporteDia: '', valeRefeicaoDia: '',
  planoDeSaude: '', planoOdonto: '', seguroVida: '',
};

export default function CargosPage() {
  const qc = useQueryClient();
  const [filtroRegime, setFiltroRegime] = useState('');
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<Cargo | null>(null);
  const [form, setForm] = useState<typeof empty>({ ...empty });
  const [err, setErr] = useState('');
  const [confirmDelete, setConfirmDelete] = useState<Cargo | null>(null);
  const [sortKey, setSortKey] = useState('nome');
  const [sortDir, setSortDir] = useState<SortDir>('asc');

  const { data, isLoading } = useQuery<Page<Cargo>>({
    queryKey: ['cargos'],
    queryFn: () => api.get('/api/v1/cargos?size=100&sort=nome').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) =>
      editing
        ? api.put(`/api/v1/cargos/${editing.id}`, payload)
        : api.post('/api/v1/cargos', payload),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['cargos'] }); closeModal(); },
    onError: (e: any) => setErr(e.response?.data?.message ?? 'Erro ao salvar'),
  });

  const deleteMutation = useMutation({
    mutationFn: (id: string) => api.delete(`/api/v1/cargos/${id}`),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['cargos'] }); setConfirmDelete(null); },
    onError: (e: any) => { setConfirmDelete(null); setErr(e.response?.data?.message ?? 'Erro ao excluir'); },
  });

  function openNew() { setEditing(null); setForm({ ...empty }); setErr(''); setModal(true); }
  function openEdit(c: Cargo) {
    setEditing(c);
    setForm({
      nome: c.nome, nivel: c.nivel ?? '', regime: c.regime,
      salarioBase: c.salarioBase.toString(),
      valeTransporteDia: c.valeTransporteDia?.toString() ?? '',
      valeRefeicaoDia: c.valeRefeicaoDia?.toString() ?? '',
      planoDeSaude: c.planoDeSaude?.toString() ?? '',
      planoOdonto: c.planoOdonto?.toString() ?? '',
      seguroVida: c.seguroVida?.toString() ?? '',
    });
    setErr('');
    setModal(true);
  }
  function closeModal() { setModal(false); setEditing(null); setErr(''); }
  function set(k: keyof typeof empty, v: string) { setForm(f => ({ ...f, [k]: v })); }
  function num(s: string) { return s ? Number(s) : null; }

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    mutation.mutate({
      nome: form.nome, nivel: form.nivel || null, regime: form.regime,
      salarioBase: Number(form.salarioBase),
      valeTransporteDia: num(form.valeTransporteDia),
      valeRefeicaoDia: num(form.valeRefeicaoDia),
      planoDeSaude: num(form.planoDeSaude),
      planoOdonto: num(form.planoOdonto),
      seguroVida: num(form.seguroVida),
    });
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  const cargos = data?.content ?? [];
  const filtrados = filtroRegime ? cargos.filter(c => c.regime === filtroRegime) : cargos;
  const totalCLT = cargos.filter(c => c.regime === 'CLT').length;
  const totalPJ = cargos.filter(c => c.regime === 'PJ').length;

  const sorted = useMemo(() => {
    return [...filtrados].sort((a, b) => {
      const av = (a as any)[sortKey] ?? '';
      const bv = (b as any)[sortKey] ?? '';
      const cmp = av < bv ? -1 : av > bv ? 1 : 0;
      return sortDir === 'asc' ? cmp : -cmp;
    });
  }, [filtrados, sortKey, sortDir]);

  const thLeft = (key: string, label: string) => (
    <th className="px-4 py-3 text-left cursor-pointer select-none hover:bg-slate-50"
        onClick={() => toggleSort(key)}>
      <span className="flex items-center gap-1">{label}<SortIcon col={key} sortKey={sortKey} dir={sortDir} /></span>
    </th>
  );
  const thRight = (key: string, label: string, extra?: string) => (
    <th className={`px-4 py-3 text-right cursor-pointer select-none hover:bg-slate-50 ${extra ?? ''}`}
        onClick={() => toggleSort(key)}>
      <span className="flex items-center justify-end gap-1">{label}<SortIcon col={key} sortKey={sortKey} dir={sortDir} /></span>
    </th>
  );

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-gray-900">Cargos</h1>
          <p className="text-slate-500 text-sm mt-1">{data?.totalElements ?? 0} cargos cadastrados</p>
        </div>
        <button onClick={openNew}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={16} /> Novo Cargo
        </button>
      </div>

      {/* KPI cards */}
      <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">Total</div>
          <div className="text-2xl font-bold text-gray-900">{cargos.length}</div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">CLT</div>
          <div className="text-2xl font-bold text-blue-600">{totalCLT}</div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">PJ</div>
          <div className="text-2xl font-bold text-purple-600">{totalPJ}</div>
        </div>
      </div>

      {/* Filtro regime */}
      <div className="flex gap-2">
        {[['', 'Todos'], ['CLT', 'CLT'], ['PJ', 'PJ']].map(([val, label]) => (
          <button key={val} onClick={() => setFiltroRegime(val)}
            className={`px-3 py-1.5 rounded-lg text-sm font-medium transition-colors ${
              filtroRegime === val
                ? 'bg-blue-600 text-white'
                : 'bg-white border border-slate-200 text-slate-500 hover:text-gray-900'
            }`}>
            {label}
          </button>
        ))}
      </div>

      {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}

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
                  {thLeft('nome', 'Cargo / Nível')}
                  {thLeft('regime', 'Regime')}
                  {thRight('salarioBase', 'Salário Base')}
                  {thRight('valeTransporteDia', 'VT / dia')}
                  {thRight('valeRefeicaoDia', 'VR / dia')}
                  {thRight('planoDeSaude', 'Saúde')}
                  {thRight('planoOdonto', 'Odonto')}
                  {thRight('seguroVida', 'Seg. Vida')}
                  <th className="px-4 py-3 text-right whitespace-nowrap">Enc. Patronal</th>
                  <th className="px-4 py-3" />
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {sorted.map(c => (
                  <tr key={c.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-4 py-3">
                      <div className="font-medium text-gray-900">{c.nome}</div>
                      {c.nivel && <div className="text-xs text-slate-500">{c.nivel}</div>}
                    </td>
                    <td className="px-4 py-3">
                      <span className={`px-2 py-0.5 rounded text-xs font-medium ${
                        c.regime === 'CLT'
                          ? 'bg-blue-50 text-blue-700'
                          : 'bg-purple-50 text-purple-700'
                      }`}>
                        {c.regime}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-right font-medium text-emerald-600">{formatBRL(c.salarioBase)}</td>
                    <td className="px-4 py-3 text-right text-gray-600">{formatBRL(c.valeTransporteDia)}</td>
                    <td className="px-4 py-3 text-right text-gray-600">{formatBRL(c.valeRefeicaoDia)}</td>
                    <td className="px-4 py-3 text-right text-gray-600">{formatBRL(c.planoDeSaude)}</td>
                    <td className="px-4 py-3 text-right text-gray-600">{formatBRL(c.planoOdonto)}</td>
                    <td className="px-4 py-3 text-right text-gray-600">{formatBRL(c.seguroVida)}</td>
                    <td className="px-4 py-3 text-right text-slate-500 text-xs whitespace-nowrap">
                      {fmtPct(c.percInssPatronal)} / {fmtPct(c.percRatFap)} / {fmtPct(c.percTerceiros)}
                    </td>
                    <td className="px-4 py-3 text-right">
                      <div className="flex items-center justify-end gap-1">
                        <button onClick={() => openEdit(c)}
                          className="text-slate-500 hover:text-blue-600 transition-colors p-1">
                          <Pencil size={14} />
                        </button>
                        <button onClick={() => setConfirmDelete(c)}
                          className="text-slate-500 hover:text-red-600 transition-colors p-1">
                          <Trash2 size={14} />
                        </button>
                      </div>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
            {sorted.length === 0 && (
              <div className="text-center py-12 text-slate-500">Nenhum cargo encontrado</div>
            )}
          </div>
        </div>
      )}

      {/* Modal criar/editar */}
      <Modal open={modal} onClose={closeModal}
        title={editing ? 'Editar Cargo' : 'Novo Cargo'} size="xl">
        <form onSubmit={handleSubmit} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}

          <FormGrid cols={3}>
            <Field label="Nome do Cargo" required>
              <Input value={form.nome} onChange={e => set('nome', e.target.value)}
                placeholder="Operador de Máquinas Pesadas I" required />
            </Field>
            <Field label="Nível">
              <Input value={form.nivel} onChange={e => set('nivel', e.target.value)}
                placeholder="Júnior, Pleno, Sênior…" />
            </Field>
            <Field label="Regime" required>
              <Select value={form.regime} onChange={e => set('regime', e.target.value)} required>
                <option value="CLT">CLT</option>
                <option value="PJ">PJ</option>
              </Select>
            </Field>
            <Field label="Salário Base (R$)" required>
              <Input type="number" value={form.salarioBase}
                onChange={e => set('salarioBase', e.target.value)}
                placeholder="3295.60" step="0.01" min="0" required />
            </Field>
          </FormGrid>

          <div className="border-t border-slate-200 pt-4">
            <p className="text-xs text-slate-500 uppercase tracking-wider mb-3">Benefícios</p>
            <FormGrid cols={3}>
              <Field label="Vale Transporte / dia (R$)">
                <Input type="number" value={form.valeTransporteDia}
                  onChange={e => set('valeTransporteDia', e.target.value)}
                  placeholder="15.00" step="0.01" min="0" />
              </Field>
              <Field label="Vale Refeição / dia (R$)">
                <Input type="number" value={form.valeRefeicaoDia}
                  onChange={e => set('valeRefeicaoDia', e.target.value)}
                  placeholder="35.00" step="0.01" min="0" />
              </Field>
              <Field label="Plano de Saúde / mês (R$)">
                <Input type="number" value={form.planoDeSaude}
                  onChange={e => set('planoDeSaude', e.target.value)}
                  placeholder="250.00" step="0.01" min="0" />
              </Field>
              <Field label="Plano Odonto / mês (R$)">
                <Input type="number" value={form.planoOdonto}
                  onChange={e => set('planoOdonto', e.target.value)}
                  placeholder="30.00" step="0.01" min="0" />
              </Field>
              <Field label="Seguro de Vida / mês (R$)">
                <Input type="number" value={form.seguroVida}
                  onChange={e => set('seguroVida', e.target.value)}
                  placeholder="20.00" step="0.01" min="0" />
              </Field>
            </FormGrid>
          </div>

          <div className="border-t border-slate-200 pt-3">
            <p className="text-xs text-slate-500">
              Encargos patronais padrão: INSS 20% · RAT/FAP 3% · Terceiros 5,8%
            </p>
          </div>

          <SubmitRow onCancel={closeModal} loading={mutation.isPending} />
        </form>
      </Modal>

      {/* Modal confirmação exclusão */}
      <Modal open={!!confirmDelete} onClose={() => setConfirmDelete(null)}
        title="Excluir Cargo" size="sm">
        <div className="space-y-4">
          <p className="text-gray-600 text-sm">
            Tem certeza que deseja excluir o cargo{' '}
            <span className="font-semibold text-gray-900">"{confirmDelete?.nome}"</span>?
          </p>
          <p className="text-slate-500 text-xs">
            Esta ação não pode ser desfeita. Cargos vinculados a funcionários não podem ser excluídos.
          </p>
          <div className="flex justify-end gap-3 pt-2">
            <button onClick={() => setConfirmDelete(null)}
              className="px-4 py-2 text-sm text-slate-500 hover:text-gray-900 transition-colors">
              Cancelar
            </button>
            <button
              onClick={() => confirmDelete && deleteMutation.mutate(confirmDelete.id)}
              disabled={deleteMutation.isPending}
              className="px-4 py-2 text-sm bg-red-600 hover:bg-red-500 text-white rounded-lg transition-colors disabled:opacity-50">
              {deleteMutation.isPending ? 'Excluindo…' : 'Excluir'}
            </button>
          </div>
        </div>
      </Modal>
    </div>
  );
}
```

---

## Testes

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Cargo;
import br.com.erplocacao.domain.enums.Regime;
import br.com.erplocacao.domain.repository.CargoRepository;
import br.com.erplocacao.dto.request.CargoRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;
import java.util.UUID;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class CargoServiceTest {

    @Mock private CargoRepository cargoRepository;
    @InjectMocks private CargoService service;

    @Test
    void criar_quandoNomeNaoExiste_deveSalvar() {
        CargoRequest req = new CargoRequest("Operador", null, new BigDecimal("3000"), null, null, null, null, null, Regime.CLT);
        Cargo cargoSalvo = Cargo.builder().nome("Operador").regime(Regime.CLT).salarioBase(new BigDecimal("3000")).build();

        when(cargoRepository.findByNome("Operador")).thenReturn(Optional.empty());
        when(cargoRepository.save(any())).thenReturn(cargoSalvo);

        Cargo resultado = service.criar(req);

        assertThat(resultado.getNome()).isEqualTo("Operador");
        verify(cargoRepository).save(any(Cargo.class));
    }

    @Test
    void criar_quandoNomeDuplicado_deveLancarBusinessException() {
        CargoRequest req = new CargoRequest("Operador", null, new BigDecimal("3000"), null, null, null, null, null, Regime.CLT);
        when(cargoRepository.findByNome("Operador")).thenReturn(Optional.of(Cargo.builder().nome("Operador").build()));

        assertThatThrownBy(() -> service.criar(req))
                .isInstanceOf(BusinessException.class)
                .hasMessageContaining("Já existe um cargo com este nome");

        verify(cargoRepository, never()).save(any());
    }

    @Test
    void buscarPorId_quandoNaoEncontrado_deveLancarResourceNotFoundException() {
        UUID id = UUID.randomUUID();
        when(cargoRepository.findById(id)).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.buscarPorId(id))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessageContaining("Cargo não encontrado");
    }

    @Test
    void atualizar_deveAtualizarCamposDoCargoExistente() {
        UUID id = UUID.randomUUID();
        Cargo existente = Cargo.builder().nome("Antigo").regime(Regime.CLT).salarioBase(new BigDecimal("2000")).build();
        CargoRequest req = new CargoRequest("Novo", "Junior", new BigDecimal("2500"), null, null, null, null, null, Regime.PJ);

        when(cargoRepository.findById(id)).thenReturn(Optional.of(existente));
        when(cargoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        Cargo resultado = service.atualizar(id, req);

        assertThat(resultado.getNome()).isEqualTo("Novo");
        assertThat(resultado.getNivel()).isEqualTo("Junior");
        assertThat(resultado.getRegime()).isEqualTo(Regime.PJ);
    }

    @Test
    void deletar_deveChamarDeleteComCargo() {
        UUID id = UUID.randomUUID();
        Cargo cargo = Cargo.builder().nome("Motorista").regime(Regime.CLT).build();
        when(cargoRepository.findById(id)).thenReturn(Optional.of(cargo));

        service.deletar(id);

        ArgumentCaptor<Cargo> captor = ArgumentCaptor.forClass(Cargo.class);
        verify(cargoRepository).delete(captor.capture());
        assertThat(captor.getValue().getNome()).isEqualTo("Motorista");
    }
}
```

---

## Arquivos a criar

```
backend/src/main/java/br/com/erplocacao/domain/entity/BaseEntity.java
backend/src/main/java/br/com/erplocacao/domain/entity/Cargo.java
backend/src/main/java/br/com/erplocacao/domain/enums/Regime.java
backend/src/main/java/br/com/erplocacao/domain/enums/TipoHH.java
backend/src/main/java/br/com/erplocacao/domain/repository/CargoRepository.java
backend/src/main/java/br/com/erplocacao/service/CargoService.java
backend/src/main/java/br/com/erplocacao/service/CustoFuncionarioService.java
backend/src/main/java/br/com/erplocacao/controller/CargoController.java
backend/src/main/java/br/com/erplocacao/dto/request/CargoRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/CargoResponse.java
backend/src/main/java/br/com/erplocacao/dto/response/CustoFuncionarioResponse.java
backend/src/test/java/br/com/erplocacao/service/CargoServiceTest.java
frontend/src/pages/cargos/CargosPage.tsx
```
