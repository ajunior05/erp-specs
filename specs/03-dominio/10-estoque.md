# 10 — Estoque

## Contexto

Módulo de controle de estoque de peças, materiais e insumos (diesel, óleos, filtros etc.). Composto por duas entidades: `ProdutoEstoque` (cadastro do produto) e `MovimentacaoEstoque` (histórico de entradas/saídas). A tela exibe uma coluna calculada "Total" (quantidade × valor unitário) e uma coluna de status "Baixo/OK" baseada no campo `abaixoDoMinimo` (retornado pelo backend).

---

## Migrations SQL

`backend/src/main/resources/db/migration/V10__create_produto_estoque.sql`

```sql
CREATE TABLE produto_estoque (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    codigo          VARCHAR(30) NOT NULL UNIQUE,
    nome            VARCHAR(120) NOT NULL,
    categoria       VARCHAR(60),
    unidade         VARCHAR(5) NOT NULL,
    quantidade      NUMERIC(12,3) NOT NULL DEFAULT 0,
    estoque_minimo  NUMERIC(12,3) NOT NULL DEFAULT 0,
    valor_unitario  NUMERIC(10,2) NOT NULL DEFAULT 0,
    created_at      TIMESTAMP NOT NULL DEFAULT now(),
    updated_at      TIMESTAMP NOT NULL DEFAULT now()
);
```

`backend/src/main/resources/db/migration/V11__create_movimentacao_estoque.sql`

```sql
CREATE TABLE movimentacao_estoque (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    produto_id      UUID NOT NULL REFERENCES produto_estoque(id),
    funcionario_id  UUID REFERENCES funcionario(id),
    equipamento_id  UUID REFERENCES equipamento(id),
    tipo            VARCHAR(10) NOT NULL,
    quantidade      NUMERIC(12,3) NOT NULL,
    valor_unitario  NUMERIC(10,2) NOT NULL,
    motivo          TEXT,
    created_at      TIMESTAMP NOT NULL DEFAULT now(),
    updated_at      TIMESTAMP NOT NULL DEFAULT now()
);
```

---

## Enums

`backend/src/main/java/br/com/erplocacao/domain/enums/TipoMovimentacao.java`

```java
package br.com.erplocacao.domain.enums;

public enum TipoMovimentacao {
    ENTRADA, SAIDA, AJUSTE
}
```

`backend/src/main/java/br/com/erplocacao/domain/enums/UnidadeEstoque.java`

```java
package br.com.erplocacao.domain.enums;

public enum UnidadeEstoque {
    L, KG, UN, M
}
```

---

## Entidades

### ProdutoEstoque

`backend/src/main/java/br/com/erplocacao/domain/entity/ProdutoEstoque.java`

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.UnidadeEstoque;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;

@Entity
@Table(name = "produto_estoque")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class ProdutoEstoque extends BaseEntity {

    @Column(nullable = false, unique = true)
    private String codigo;

    @Column(nullable = false)
    private String nome;

    private String categoria;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private UnidadeEstoque unidade;

    @Column(nullable = false, precision = 12, scale = 3)
    private BigDecimal quantidade;

    @Column(nullable = false, precision = 12, scale = 3)
    private BigDecimal estoqueMinimo;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal valorUnitario;
}
```

### MovimentacaoEstoque

`backend/src/main/java/br/com/erplocacao/domain/entity/MovimentacaoEstoque.java`

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.TipoMovimentacao;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;

@Entity
@Table(name = "movimentacao_estoque")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class MovimentacaoEstoque extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "produto_id", nullable = false)
    private ProdutoEstoque produto;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "funcionario_id")
    private Funcionario funcionario;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "equipamento_id")
    private Equipamento equipamento;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TipoMovimentacao tipo;

    @Column(nullable = false, precision = 12, scale = 3)
    private BigDecimal quantidade;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal valorUnitario;

    private String motivo;
}
```

---

## Repositories

`backend/src/main/java/br/com/erplocacao/domain/repository/ProdutoEstoqueRepository.java`

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.ProdutoEstoque;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import java.util.List;
import java.util.Optional;
import java.util.UUID;

public interface ProdutoEstoqueRepository extends JpaRepository<ProdutoEstoque, UUID> {
    Optional<ProdutoEstoque> findByCodigo(String codigo);

    @Query("SELECT p FROM ProdutoEstoque p WHERE p.quantidade <= p.estoqueMinimo")
    List<ProdutoEstoque> findAbaixoDoMinimo();
}
```

`backend/src/main/java/br/com/erplocacao/domain/repository/MovimentacaoEstoqueRepository.java`

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.MovimentacaoEstoque;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.UUID;

public interface MovimentacaoEstoqueRepository extends JpaRepository<MovimentacaoEstoque, UUID> {
    Page<MovimentacaoEstoque> findByProdutoId(UUID produtoId, Pageable pageable);
}
```

---

## DTOs

### Requests

`backend/src/main/java/br/com/erplocacao/dto/request/ProdutoEstoqueRequest.java`

```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.UnidadeEstoque;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.PositiveOrZero;

import java.math.BigDecimal;

public record ProdutoEstoqueRequest(
        @NotBlank String codigo,
        @NotBlank String nome,
        String categoria,
        @NotNull UnidadeEstoque unidade,
        @NotNull @PositiveOrZero BigDecimal estoqueMinimo,
        @NotNull @PositiveOrZero BigDecimal valorUnitario
) {}
```

`backend/src/main/java/br/com/erplocacao/dto/request/MovimentacaoEstoqueRequest.java`

```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.TipoMovimentacao;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;

import java.math.BigDecimal;
import java.util.UUID;

public record MovimentacaoEstoqueRequest(
        @NotNull UUID produtoId,
        @NotNull UUID funcionarioId,
        UUID equipamentoId,
        @NotNull TipoMovimentacao tipo,
        @NotNull @Positive BigDecimal quantidade,
        @NotNull @Positive BigDecimal valorUnitario,
        String motivo
) {}
```

### Responses

`backend/src/main/java/br/com/erplocacao/dto/response/ProdutoEstoqueResponse.java`

```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.ProdutoEstoque;
import br.com.erplocacao.domain.enums.UnidadeEstoque;

import java.math.BigDecimal;
import java.util.UUID;

public record ProdutoEstoqueResponse(
        UUID id,
        String codigo,
        String nome,
        String categoria,
        UnidadeEstoque unidade,
        BigDecimal quantidade,
        BigDecimal estoqueMinimo,
        BigDecimal valorUnitario,
        boolean abaixoDoMinimo
) {
    public static ProdutoEstoqueResponse from(ProdutoEstoque p) {
        return new ProdutoEstoqueResponse(
                p.getId(),
                p.getCodigo(),
                p.getNome(),
                p.getCategoria(),
                p.getUnidade(),
                p.getQuantidade(),
                p.getEstoqueMinimo(),
                p.getValorUnitario(),
                // abaixoDoMinimo: true quando quantidade <= estoqueMinimo
                p.getQuantidade().compareTo(p.getEstoqueMinimo()) <= 0);
    }
}
```

`backend/src/main/java/br/com/erplocacao/dto/response/MovimentacaoEstoqueResponse.java`

```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.MovimentacaoEstoque;
import br.com.erplocacao.domain.enums.TipoMovimentacao;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.UUID;

public record MovimentacaoEstoqueResponse(
        UUID id,
        UUID produtoId,
        String produtoNome,
        String produtoCodigo,
        UUID funcionarioId,
        String funcionarioNome,
        UUID equipamentoId,
        String equipamentoCodigo,
        TipoMovimentacao tipo,
        BigDecimal quantidade,
        BigDecimal valorUnitario,
        BigDecimal valorTotal,
        String motivo,
        LocalDateTime createdAt
) {
    public static MovimentacaoEstoqueResponse from(MovimentacaoEstoque m) {
        return new MovimentacaoEstoqueResponse(
                m.getId(),
                m.getProduto().getId(),
                m.getProduto().getNome(),
                m.getProduto().getCodigo(),
                m.getFuncionario().getId(),
                m.getFuncionario().getNomeCompleto(),
                m.getEquipamento() != null ? m.getEquipamento().getId() : null,
                m.getEquipamento() != null ? m.getEquipamento().getCodigo() : null,
                m.getTipo(),
                m.getQuantidade(),
                m.getValorUnitario(),
                m.getQuantidade().multiply(m.getValorUnitario()),
                m.getMotivo(),
                m.getCreatedAt());
    }
}
```

---

## Service

`backend/src/main/java/br/com/erplocacao/service/EstoqueService.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.entity.MovimentacaoEstoque;
import br.com.erplocacao.domain.entity.ProdutoEstoque;
import br.com.erplocacao.domain.enums.TipoMovimentacao;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.domain.repository.MovimentacaoEstoqueRepository;
import br.com.erplocacao.domain.repository.ProdutoEstoqueRepository;
import br.com.erplocacao.dto.request.MovimentacaoEstoqueRequest;
import br.com.erplocacao.dto.request.ProdutoEstoqueRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class EstoqueService {

    private final ProdutoEstoqueRepository produtoRepository;
    private final MovimentacaoEstoqueRepository movimentacaoRepository;
    private final FuncionarioRepository funcionarioRepository;
    private final EquipamentoRepository equipamentoRepository;

    // --- Produtos ---

    public Page<ProdutoEstoque> listarProdutos(Pageable pageable) {
        return produtoRepository.findAll(pageable);
    }

    public List<ProdutoEstoque> listarAbaixoDoMinimo() {
        return produtoRepository.findAbaixoDoMinimo();
    }

    public ProdutoEstoque buscarProdutoPorId(UUID id) {
        return produtoRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Produto não encontrado"));
    }

    @Transactional
    public ProdutoEstoque criarProduto(ProdutoEstoqueRequest req) {
        // Verifica duplicidade de código antes de criar
        produtoRepository.findByCodigo(req.codigo()).ifPresent(p -> {
            throw new BusinessException("Código de produto já cadastrado");
        });

        ProdutoEstoque produto = ProdutoEstoque.builder()
                .codigo(req.codigo())
                .nome(req.nome())
                .categoria(req.categoria())
                .unidade(req.unidade())
                .quantidade(BigDecimal.ZERO) // SEMPRE inicia com zero — nunca usar req.quantidade()
                .estoqueMinimo(req.estoqueMinimo())
                .valorUnitario(req.valorUnitario())
                .build();

        return produtoRepository.save(produto);
    }

    @Transactional
    public ProdutoEstoque atualizarProduto(UUID id, ProdutoEstoqueRequest req) {
        ProdutoEstoque produto = buscarProdutoPorId(id);
        produto.setNome(req.nome());
        produto.setCategoria(req.categoria());
        produto.setUnidade(req.unidade());
        produto.setEstoqueMinimo(req.estoqueMinimo());
        produto.setValorUnitario(req.valorUnitario());
        // NOTA: código não pode ser alterado (business rule)
        return produtoRepository.save(produto);
    }

    @Transactional
    public void deletarProduto(UUID id) {
        produtoRepository.delete(buscarProdutoPorId(id));
    }

    // --- Movimentações ---

    public Page<MovimentacaoEstoque> listarMovimentacoes(Pageable pageable) {
        return movimentacaoRepository.findAll(pageable);
    }

    public Page<MovimentacaoEstoque> listarMovimentacoesPorProduto(UUID produtoId, Pageable pageable) {
        return movimentacaoRepository.findByProdutoId(produtoId, pageable);
    }

    @Transactional
    public MovimentacaoEstoque movimentar(MovimentacaoEstoqueRequest req) {
        ProdutoEstoque produto = buscarProdutoPorId(req.produtoId());

        Funcionario funcionario = funcionarioRepository.findById(req.funcionarioId())
                .orElseThrow(() -> new ResourceNotFoundException("Funcionário não encontrado"));

        Equipamento equipamento = null;
        if (req.equipamentoId() != null) {
            equipamento = equipamentoRepository.findById(req.equipamentoId())
                    .orElseThrow(() -> new ResourceNotFoundException("Equipamento não encontrado"));
        }

        if (req.tipo() == TipoMovimentacao.SAIDA) {
            // Valida estoque suficiente antes de subtrair
            if (produto.getQuantidade().compareTo(req.quantidade()) < 0) {
                throw new BusinessException("Estoque insuficiente para a quantidade solicitada");
            }
            produto.setQuantidade(produto.getQuantidade().subtract(req.quantidade()));
        } else {
            // ENTRADA e AJUSTE: soma a quantidade
            produto.setQuantidade(produto.getQuantidade().add(req.quantidade()));
        }

        produtoRepository.save(produto);

        MovimentacaoEstoque mov = MovimentacaoEstoque.builder()
                .produto(produto)
                .funcionario(funcionario)
                .equipamento(equipamento)
                .tipo(req.tipo())
                .quantidade(req.quantidade())
                .valorUnitario(req.valorUnitario())
                .motivo(req.motivo())
                .build();

        return movimentacaoRepository.save(mov);
    }
}
```

---

## Controller

`backend/src/main/java/br/com/erplocacao/controller/EstoqueController.java`

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.MovimentacaoEstoqueRequest;
import br.com.erplocacao.dto.request.ProdutoEstoqueRequest;
import br.com.erplocacao.dto.response.MovimentacaoEstoqueResponse;
import br.com.erplocacao.dto.response.ProdutoEstoqueResponse;
import br.com.erplocacao.service.EstoqueService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/estoque")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
public class EstoqueController {

    private final EstoqueService estoqueService;

    @GetMapping("/produtos")
    public Page<ProdutoEstoqueResponse> listarProdutos(Pageable pageable) {
        return estoqueService.listarProdutos(pageable).map(ProdutoEstoqueResponse::from);
    }

    @GetMapping("/produtos/alerta")
    public List<ProdutoEstoqueResponse> listarAbaixoDoMinimo() {
        return estoqueService.listarAbaixoDoMinimo().stream().map(ProdutoEstoqueResponse::from).toList();
    }

    @GetMapping("/produtos/{id}")
    public ProdutoEstoqueResponse buscarProduto(@PathVariable UUID id) {
        return ProdutoEstoqueResponse.from(estoqueService.buscarProdutoPorId(id));
    }

    @PostMapping("/produtos")
    @ResponseStatus(HttpStatus.CREATED)
    public ProdutoEstoqueResponse criarProduto(@Valid @RequestBody ProdutoEstoqueRequest req) {
        return ProdutoEstoqueResponse.from(estoqueService.criarProduto(req));
    }

    @PutMapping("/produtos/{id}")
    public ProdutoEstoqueResponse atualizarProduto(@PathVariable UUID id, @Valid @RequestBody ProdutoEstoqueRequest req) {
        return ProdutoEstoqueResponse.from(estoqueService.atualizarProduto(id, req));
    }

    @DeleteMapping("/produtos/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletarProduto(@PathVariable UUID id) {
        estoqueService.deletarProduto(id);
    }

    @GetMapping("/movimentacoes")
    public Page<MovimentacaoEstoqueResponse> listarMovimentacoes(Pageable pageable) {
        return estoqueService.listarMovimentacoes(pageable).map(MovimentacaoEstoqueResponse::from);
    }

    @GetMapping("/movimentacoes/produto/{produtoId}")
    public Page<MovimentacaoEstoqueResponse> listarMovimentacoesPorProduto(@PathVariable UUID produtoId, Pageable pageable) {
        return estoqueService.listarMovimentacoesPorProduto(produtoId, pageable).map(MovimentacaoEstoqueResponse::from);
    }

    @PostMapping("/movimentacoes")
    @ResponseStatus(HttpStatus.CREATED)
    public MovimentacaoEstoqueResponse movimentar(@Valid @RequestBody MovimentacaoEstoqueRequest req) {
        return MovimentacaoEstoqueResponse.from(estoqueService.movimentar(req));
    }
}
```

---

## Frontend

`frontend/src/pages/estoque/EstoquePage.tsx`

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { ProdutoEstoque, Funcionario, Equipamento, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { AlertTriangle, Package, Plus, ArrowUpCircle, ArrowDownCircle, ChevronUp, ChevronDown, ChevronsUpDown } from 'lucide-react';

function formatBRL(v: number) {
  return new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);
}

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

const emptyProduto = { codigo: '', nome: '', categoria: '', unidade: 'UN', estoqueMinimo: '', valorUnitario: '' };
const emptyMov = { produtoId: '', funcionarioId: '', equipamentoId: '', tipo: 'ENTRADA', quantidade: '', valorUnitario: '', motivo: '' };

export default function EstoquePage() {
  const qc = useQueryClient();
  const [modalProduto, setModalProduto] = useState(false);
  const [modalMov, setModalMov] = useState(false);
  const [editing, setEditing] = useState<ProdutoEstoque | null>(null);
  const [formProduto, setFormProduto] = useState<typeof emptyProduto>({ ...emptyProduto });
  const [formMov, setFormMov] = useState<typeof emptyMov>({ ...emptyMov });
  const [err, setErr] = useState('');
  const [sortKey, setSortKey] = useState('nome');
  const [sortDir, setSortDir] = useState<SortDir>('asc');

  const { data, isLoading } = useQuery<Page<ProdutoEstoque>>({
    queryKey: ['produtos-estoque'],
    queryFn: () => api.get('/api/v1/estoque/produtos?size=100&sort=nome,asc').then(r => r.data),
  });

  const { data: funcionarios } = useQuery<Page<Funcionario>>({
    queryKey: ['funcionarios-select'],
    queryFn: () => api.get('/api/v1/funcionarios?size=100&sort=nomeCompleto').then(r => r.data),
  });

  const { data: equipamentos } = useQuery<Page<Equipamento>>({
    queryKey: ['equipamentos-select'],
    queryFn: () => api.get('/api/v1/equipamentos?size=100&sort=codigo').then(r => r.data),
  });

  const produtoMutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) =>
      editing
        ? api.put(`/api/v1/estoque/produtos/${editing.id}`, payload)
        : api.post('/api/v1/estoque/produtos', payload),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['produtos-estoque'] }); setModalProduto(false); setEditing(null); },
    onError: (e: any) => setErr(e.response?.data?.message ?? 'Erro ao salvar'),
  });

  const movMutation = useMutation({
    mutationFn: (payload: Record<string, unknown>) => api.post('/api/v1/estoque/movimentacoes', payload),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['produtos-estoque'] }); setModalMov(false); },
    onError: (e: any) => setErr(e.response?.data?.message ?? 'Erro ao registrar'),
  });

  function openNovoProduto() { setEditing(null); setFormProduto({ ...emptyProduto }); setErr(''); setModalProduto(true); }
  function openEditProduto(p: ProdutoEstoque) {
    setEditing(p);
    setFormProduto({ codigo: p.codigo, nome: p.nome, categoria: p.categoria ?? '', unidade: p.unidade, estoqueMinimo: p.estoqueMinimo.toString(), valorUnitario: p.valorUnitario.toString() });
    setErr('');
    setModalProduto(true);
  }
  function openMovimentacao(p: ProdutoEstoque) {
    setFormMov({ ...emptyMov, produtoId: p.id, valorUnitario: p.valorUnitario.toString() });
    setErr('');
    setModalMov(true);
  }

  function handleProduto(e: React.FormEvent) {
    e.preventDefault();
    produtoMutation.mutate({
      ...formProduto,
      estoqueMinimo: Number(formProduto.estoqueMinimo),
      valorUnitario: Number(formProduto.valorUnitario),
    });
  }

  function handleMov(e: React.FormEvent) {
    e.preventDefault();
    movMutation.mutate({
      ...formMov,
      equipamentoId: formMov.equipamentoId || null,
      quantidade: Number(formMov.quantidade),
      valorUnitario: Number(formMov.valorUnitario),
      motivo: formMov.motivo || null,
    });
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  const produtos = data?.content ?? [];
  const alertas = produtos.filter(p => p.abaixoDoMinimo);

  const sorted = useMemo(() => {
    return [...produtos].sort((a, b) => {
      let av: string;
      let bv: string;
      if (sortKey === 'total') {
        // Coluna virtual: quantidade * valorUnitario
        av = String(a.quantidade * a.valorUnitario);
        bv = String(b.quantidade * b.valorUnitario);
      } else if (sortKey === 'abaixoDoMinimo') {
        av = String(a.abaixoDoMinimo ? 1 : 0);
        bv = String(b.abaixoDoMinimo ? 1 : 0);
      } else {
        const k = sortKey as keyof ProdutoEstoque;
        av = String(a[k] ?? '');
        bv = String(b[k] ?? '');
      }
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [produtos, sortKey, sortDir]);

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
  const thC = (key: string, label: string) => (
    <th className="px-4 py-3 text-center cursor-pointer select-none hover:bg-slate-50"
        onClick={() => toggleSort(key)}>
      <span className="flex items-center justify-center gap-1">{label}<SortIcon col={key} sortKey={sortKey} dir={sortDir} /></span>
    </th>
  );

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-gray-900">Estoque</h1>
          <p className="text-slate-500 text-sm mt-1">Controle de produtos e materiais</p>
        </div>
        <button onClick={openNovoProduto}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors">
          <Plus size={16} /> Novo Produto
        </button>
      </div>

      {/* Banner de alertas */}
      {alertas.length > 0 && (
        <div className="bg-yellow-50 border border-yellow-200 rounded-xl p-4">
          <div className="flex items-center gap-2 text-yellow-700 font-semibold mb-2">
            <AlertTriangle size={18} /> {alertas.length} produto(s) abaixo do estoque mínimo
          </div>
          <div className="flex flex-wrap gap-2">
            {alertas.map(p => (
              <span key={p.id} className="bg-yellow-100 text-yellow-800 text-xs px-2 py-1 rounded">
                {p.codigo} — {p.nome} ({p.quantidade} {p.unidade})
              </span>
            ))}
          </div>
        </div>
      )}

      {/* KPIs */}
      <div className="grid grid-cols-2 sm:grid-cols-4 gap-4">
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">Total de Itens</div>
          <div className="text-2xl font-bold text-gray-900">{data?.totalElements ?? 0}</div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">Alertas</div>
          <div className="text-2xl font-bold text-yellow-600">{alertas.length}</div>
        </div>
        <div className="bg-white rounded-xl border border-slate-200 shadow-sm p-4 col-span-2">
          <div className="text-slate-500 text-xs uppercase tracking-wider mb-1">Valor em Estoque</div>
          <div className="text-2xl font-bold text-emerald-600">
            {formatBRL(produtos.reduce((s, p) => s + p.quantidade * p.valorUnitario, 0))}
          </div>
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
                  {thL('nome', 'Nome')}
                  {thL('categoria', 'Categoria')}
                  {thC('unidade', 'Un.')}
                  {thR('quantidade', 'Qtd.')}
                  {thR('estoqueMinimo', 'Mín.')}
                  {thR('valorUnitario', 'Valor Unit.')}
                  {thR('total', 'Total')}        {/* coluna virtual: qtd × valor */}
                  {thC('abaixoDoMinimo', 'Status')}
                  <th className="px-4 py-3" />
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {sorted.map(p => (
                  <tr key={p.id} className="hover:bg-slate-50 transition-colors">
                    <td className="px-4 py-3 font-mono text-gray-600 text-xs">{p.codigo}</td>
                    <td className="px-4 py-3">
                      <div className="font-medium text-gray-900 flex items-center gap-2">
                        <Package size={14} className="text-slate-500" />{p.nome}
                      </div>
                    </td>
                    <td className="px-4 py-3 text-slate-500">{p.categoria ?? '—'}</td>
                    <td className="px-4 py-3 text-center text-slate-500">{p.unidade}</td>
                    <td className="px-4 py-3 text-right font-medium text-gray-900">{p.quantidade.toLocaleString('pt-BR')}</td>
                    <td className="px-4 py-3 text-right text-slate-500">{p.estoqueMinimo.toLocaleString('pt-BR')}</td>
                    <td className="px-4 py-3 text-right text-gray-600">{formatBRL(p.valorUnitario)}</td>
                    <td className="px-4 py-3 text-right text-emerald-600">{formatBRL(p.quantidade * p.valorUnitario)}</td>
                    <td className="px-4 py-3 text-center">
                      {p.abaixoDoMinimo
                        ? <span className="inline-flex items-center gap-1 bg-yellow-50 text-yellow-700 text-xs px-2 py-0.5 rounded-full"><AlertTriangle size={11} />Baixo</span>
                        : <span className="bg-emerald-50 text-emerald-700 text-xs px-2 py-0.5 rounded-full">OK</span>}
                    </td>
                    <td className="px-4 py-3 text-right">
                      <div className="flex items-center justify-end gap-1">
                        <button onClick={() => openMovimentacao(p)} title="Movimentar estoque"
                          className="text-slate-500 hover:text-emerald-600 transition-colors p-1">
                          <ArrowUpCircle size={14} />
                        </button>
                        <button onClick={() => openEditProduto(p)}
                          className="text-slate-500 hover:text-blue-600 transition-colors p-1">
                          <ArrowDownCircle size={14} className="rotate-180" />
                        </button>
                      </div>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
            {sorted.length === 0 && <div className="text-center py-12 text-slate-500">Nenhum produto cadastrado</div>}
          </div>
        </div>
      )}

      {/* Modal Produto */}
      <Modal open={modalProduto} onClose={() => { setModalProduto(false); setEditing(null); }}
        title={editing ? 'Editar Produto' : 'Novo Produto'}>
        <form onSubmit={handleProduto} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={2}>
            <Field label="Código" required>
              <Input value={formProduto.codigo} onChange={e => setFormProduto(f => ({ ...f, codigo: e.target.value }))}
                placeholder="OLEO-15W40" required disabled={!!editing} />
            </Field>
            <Field label="Nome" required>
              <Input value={formProduto.nome} onChange={e => setFormProduto(f => ({ ...f, nome: e.target.value }))} required />
            </Field>
            <Field label="Categoria">
              <Input value={formProduto.categoria} onChange={e => setFormProduto(f => ({ ...f, categoria: e.target.value }))} placeholder="Lubrificantes" />
            </Field>
            <Field label="Unidade" required>
              <Select value={formProduto.unidade} onChange={e => setFormProduto(f => ({ ...f, unidade: e.target.value }))} required>
                <option value="UN">Unidade (UN)</option>
                <option value="KG">Quilograma (KG)</option>
                <option value="L">Litro (L)</option>
                <option value="M">Metro (M)</option>
              </Select>
            </Field>
            <Field label="Estoque Mínimo" required>
              <Input type="number" value={formProduto.estoqueMinimo} onChange={e => setFormProduto(f => ({ ...f, estoqueMinimo: e.target.value }))} step="0.001" required />
            </Field>
            <Field label="Valor Unitário (R$)" required>
              <Input type="number" value={formProduto.valorUnitario} onChange={e => setFormProduto(f => ({ ...f, valorUnitario: e.target.value }))} step="0.01" required />
            </Field>
          </FormGrid>
          <SubmitRow onCancel={() => { setModalProduto(false); setEditing(null); }} loading={produtoMutation.isPending} />
        </form>
      </Modal>

      {/* Modal Movimentação */}
      <Modal open={modalMov} onClose={() => setModalMov(false)} title="Movimentar Estoque">
        <form onSubmit={handleMov} className="space-y-4">
          {err && <div className="bg-red-50 text-red-600 text-sm px-3 py-2 rounded-lg">{err}</div>}
          <FormGrid cols={2}>
            <Field label="Tipo" required>
              <Select value={formMov.tipo} onChange={e => setFormMov(f => ({ ...f, tipo: e.target.value }))} required>
                <option value="ENTRADA">Entrada</option>
                <option value="SAIDA">Saída</option>
              </Select>
            </Field>
            <Field label="Responsável" required>
              <Select value={formMov.funcionarioId} onChange={e => setFormMov(f => ({ ...f, funcionarioId: e.target.value }))} required>
                <option value="">Selecione…</option>
                {funcionarios?.content.filter(f => f.status === 'ATIVO').map(f => (
                  <option key={f.id} value={f.id}>{f.nomeCompleto}</option>
                ))}
              </Select>
            </Field>
            <Field label="Quantidade" required>
              <Input type="number" value={formMov.quantidade} onChange={e => setFormMov(f => ({ ...f, quantidade: e.target.value }))} step="0.001" required />
            </Field>
            <Field label="Valor Unitário (R$)" required>
              <Input type="number" value={formMov.valorUnitario} onChange={e => setFormMov(f => ({ ...f, valorUnitario: e.target.value }))} step="0.01" required />
            </Field>
            <Field label="Equipamento (opcional)">
              <Select value={formMov.equipamentoId} onChange={e => setFormMov(f => ({ ...f, equipamentoId: e.target.value }))}>
                <option value="">Nenhum</option>
                {equipamentos?.content.map(e => (
                  <option key={e.id} value={e.id}>{e.codigo} — {e.modelo}</option>
                ))}
              </Select>
            </Field>
            <Field label="Motivo">
              <Input value={formMov.motivo} onChange={e => setFormMov(f => ({ ...f, motivo: e.target.value }))} placeholder="Reposição, consumo…" />
            </Field>
          </FormGrid>
          <SubmitRow onCancel={() => setModalMov(false)} loading={movMutation.isPending} label="Registrar" />
        </form>
      </Modal>
    </div>
  );
}
```

---

## Regras de negócio

- Novo produto sempre inicia com `quantidade = BigDecimal.ZERO` — nunca do request.
- Código de produto é único e imutável após criação (campo `disabled` no form de edição).
- `ENTRADA`: `produto.quantidade = produto.quantidade + req.quantidade`
- `SAIDA`: verifica `produto.quantidade < req.quantidade` → lança `BusinessException("Estoque insuficiente para a quantidade solicitada")`. Depois: `produto.quantidade = produto.quantidade - req.quantidade`.
- `abaixoDoMinimo`: calculado no `ProdutoEstoqueResponse.from()` como `quantidade.compareTo(estoqueMinimo) <= 0` (igual ou abaixo do mínimo).
- Coluna "Total" na tabela = `quantidade × valorUnitario` (calculado no frontend).
- Coluna "Status" exibe "Baixo" (amarelo) se `abaixoDoMinimo == true`, "OK" (verde) caso contrário.
- O endpoint `GET /api/v1/estoque/produtos/alerta` retorna lista (não paginada) de produtos abaixo do mínimo para uso em dashboards/widgets.

---

## Testes (service)

`backend/src/test/java/br/com/erplocacao/service/EstoqueServiceTest.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Equipamento;
import br.com.erplocacao.domain.entity.Funcionario;
import br.com.erplocacao.domain.entity.MovimentacaoEstoque;
import br.com.erplocacao.domain.entity.ProdutoEstoque;
import br.com.erplocacao.domain.enums.TipoMovimentacao;
import br.com.erplocacao.domain.enums.UnidadeEstoque;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.domain.repository.MovimentacaoEstoqueRepository;
import br.com.erplocacao.domain.repository.ProdutoEstoqueRepository;
import br.com.erplocacao.dto.request.MovimentacaoEstoqueRequest;
import br.com.erplocacao.dto.request.ProdutoEstoqueRequest;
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
class EstoqueServiceTest {

    @Mock private ProdutoEstoqueRepository produtoRepository;
    @Mock private MovimentacaoEstoqueRepository movimentacaoRepository;
    @Mock private FuncionarioRepository funcionarioRepository;
    @Mock private EquipamentoRepository equipamentoRepository;

    @InjectMocks
    private EstoqueService service;

    private ProdutoEstoqueRequest reqProduto(String codigo) {
        return new ProdutoEstoqueRequest(codigo, "Óleo Motor", "Lubrificantes",
                UnidadeEstoque.L, new BigDecimal("10"), new BigDecimal("45.00"));
    }

    private ProdutoEstoque produto(BigDecimal quantidade) {
        return ProdutoEstoque.builder()
                .codigo("OL-001").nome("Óleo Motor").unidade(UnidadeEstoque.L)
                .quantidade(quantidade).estoqueMinimo(new BigDecimal("5"))
                .valorUnitario(new BigDecimal("45")).build();
    }

    @Test
    void criarProduto_comCodigoNovo_deveSalvarComQuantidadeZero() {
        when(produtoRepository.findByCodigo("OL-001")).thenReturn(Optional.empty());
        when(produtoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        ProdutoEstoque criado = service.criarProduto(reqProduto("OL-001"));

        assertThat(criado.getQuantidade()).isEqualByComparingTo(BigDecimal.ZERO);
        assertThat(criado.getCodigo()).isEqualTo("OL-001");
    }

    @Test
    void criarProduto_quandoCodigoDuplicado_deveLancarBusinessException() {
        when(produtoRepository.findByCodigo("OL-001")).thenReturn(Optional.of(produto(BigDecimal.TEN)));
        assertThatThrownBy(() -> service.criarProduto(reqProduto("OL-001")))
                .isInstanceOf(BusinessException.class)
                .hasMessageContaining("Código de produto já cadastrado");
    }

    @Test
    void movimentar_entrada_deveAdicionarQuantidade() {
        UUID prodId = UUID.randomUUID();
        UUID funcId = UUID.randomUUID();
        ProdutoEstoque prod = produto(new BigDecimal("10"));
        when(produtoRepository.findById(prodId)).thenReturn(Optional.of(prod));
        when(funcionarioRepository.findById(funcId)).thenReturn(Optional.of(new Funcionario()));
        when(movimentacaoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        MovimentacaoEstoqueRequest req = new MovimentacaoEstoqueRequest(
                prodId, funcId, null, TipoMovimentacao.ENTRADA,
                new BigDecimal("5"), new BigDecimal("45"), "Reposição");
        service.movimentar(req);

        ArgumentCaptor<ProdutoEstoque> cap = ArgumentCaptor.forClass(ProdutoEstoque.class);
        verify(produtoRepository).save(cap.capture());
        assertThat(cap.getValue().getQuantidade()).isEqualByComparingTo(new BigDecimal("15"));
    }

    @Test
    void movimentar_saida_comEstoqueSuficiente_deveSubtrairQuantidade() {
        UUID prodId = UUID.randomUUID();
        UUID funcId = UUID.randomUUID();
        ProdutoEstoque prod = produto(new BigDecimal("10"));
        when(produtoRepository.findById(prodId)).thenReturn(Optional.of(prod));
        when(funcionarioRepository.findById(funcId)).thenReturn(Optional.of(new Funcionario()));
        when(movimentacaoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        MovimentacaoEstoqueRequest req = new MovimentacaoEstoqueRequest(
                prodId, funcId, null, TipoMovimentacao.SAIDA,
                new BigDecimal("4"), new BigDecimal("45"), "Uso em manutenção");
        service.movimentar(req);

        ArgumentCaptor<ProdutoEstoque> cap = ArgumentCaptor.forClass(ProdutoEstoque.class);
        verify(produtoRepository).save(cap.capture());
        assertThat(cap.getValue().getQuantidade()).isEqualByComparingTo(new BigDecimal("6"));
    }

    @Test
    void movimentar_saida_comEstoqueInsuficiente_deveLancarBusinessException() {
        UUID prodId = UUID.randomUUID();
        UUID funcId = UUID.randomUUID();
        ProdutoEstoque prod = produto(new BigDecimal("3"));
        when(produtoRepository.findById(prodId)).thenReturn(Optional.of(prod));
        when(funcionarioRepository.findById(funcId)).thenReturn(Optional.of(new Funcionario()));

        MovimentacaoEstoqueRequest req = new MovimentacaoEstoqueRequest(
                prodId, funcId, null, TipoMovimentacao.SAIDA,
                new BigDecimal("5"), new BigDecimal("45"), "Excesso");
        assertThatThrownBy(() -> service.movimentar(req))
                .isInstanceOf(BusinessException.class)
                .hasMessageContaining("Estoque insuficiente");
    }

    @Test
    void movimentar_comEquipamento_deveAssociarEquipamento() {
        UUID prodId = UUID.randomUUID();
        UUID funcId = UUID.randomUUID();
        UUID eqId = UUID.randomUUID();
        ProdutoEstoque prod = produto(new BigDecimal("20"));
        Equipamento equip = Equipamento.builder().codigo("EQ-01").build();
        when(produtoRepository.findById(prodId)).thenReturn(Optional.of(prod));
        when(funcionarioRepository.findById(funcId)).thenReturn(Optional.of(new Funcionario()));
        when(equipamentoRepository.findById(eqId)).thenReturn(Optional.of(equip));
        when(movimentacaoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        MovimentacaoEstoqueRequest req = new MovimentacaoEstoqueRequest(
                prodId, funcId, eqId, TipoMovimentacao.SAIDA,
                new BigDecimal("2"), new BigDecimal("45"), "Troca de óleo");
        service.movimentar(req);

        ArgumentCaptor<MovimentacaoEstoque> cap = ArgumentCaptor.forClass(MovimentacaoEstoque.class);
        verify(movimentacaoRepository).save(cap.capture());
        assertThat(cap.getValue().getEquipamento()).isEqualTo(equip);
    }
}
```

---

## Arquivos a criar

```
backend/src/main/resources/db/migration/V10__create_produto_estoque.sql
backend/src/main/resources/db/migration/V11__create_movimentacao_estoque.sql
backend/src/main/java/br/com/erplocacao/domain/enums/TipoMovimentacao.java
backend/src/main/java/br/com/erplocacao/domain/enums/UnidadeEstoque.java
backend/src/main/java/br/com/erplocacao/domain/entity/ProdutoEstoque.java
backend/src/main/java/br/com/erplocacao/domain/entity/MovimentacaoEstoque.java
backend/src/main/java/br/com/erplocacao/domain/repository/ProdutoEstoqueRepository.java
backend/src/main/java/br/com/erplocacao/domain/repository/MovimentacaoEstoqueRepository.java
backend/src/main/java/br/com/erplocacao/dto/request/ProdutoEstoqueRequest.java
backend/src/main/java/br/com/erplocacao/dto/request/MovimentacaoEstoqueRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/ProdutoEstoqueResponse.java
backend/src/main/java/br/com/erplocacao/dto/response/MovimentacaoEstoqueResponse.java
backend/src/main/java/br/com/erplocacao/service/EstoqueService.java
backend/src/main/java/br/com/erplocacao/controller/EstoqueController.java
frontend/src/pages/estoque/EstoquePage.tsx
backend/src/test/java/br/com/erplocacao/service/EstoqueServiceTest.java
```
