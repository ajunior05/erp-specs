# Dashboard — KPIs e Alertas de Contratos

Painel principal do ERP. Exibe 8 KPIs de frota e uma faixa de alerta para contratos vencidos ou próximos do vencimento. Não usa Recharts — apenas cards e alertas. Acessível a ADMIN, OPERADOR e FINANCEIRO.

---

## Backend

### DashboardKpisResponse (DTO)

```java
// br.com.erplocacao.dto.response.DashboardKpisResponse
package br.com.erplocacao.dto.response;

import java.math.BigDecimal;

public record DashboardKpisResponse(
        long totalEquipamentos,
        long equipamentosLocados,
        long equipamentosDisponiveis,
        long equipamentosManutencao,
        long totalFuncionariosAtivos,
        long totalLocacoesAtivas,
        long contratosVencendo,
        BigDecimal receitaMensalAtiva
) {}
```

### DashboardService

```java
// br.com.erplocacao.service.DashboardService
package br.com.erplocacao.service;

import br.com.erplocacao.domain.enums.StatusContrato;
import br.com.erplocacao.domain.enums.StatusEquipamento;
import br.com.erplocacao.domain.enums.StatusFuncionario;
import br.com.erplocacao.domain.repository.ContratoLocacaoRepository;
import br.com.erplocacao.domain.repository.EquipamentoRepository;
import br.com.erplocacao.domain.repository.FuncionarioRepository;
import br.com.erplocacao.dto.response.DashboardKpisResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.LocalDate;

@Service
@RequiredArgsConstructor
public class DashboardService {

    private final EquipamentoRepository equipamentoRepository;
    private final FuncionarioRepository funcionarioRepository;
    private final ContratoLocacaoRepository contratoRepository;

    public DashboardKpisResponse getKpis() {
        long total       = equipamentoRepository.count();
        long locados     = equipamentoRepository.countByStatus(StatusEquipamento.LOCADO);
        long disponiveis = equipamentoRepository.countByStatus(StatusEquipamento.DISPONIVEL);
        long manutencao  = equipamentoRepository.countByStatus(StatusEquipamento.MANUTENCAO);
        long funcionariosAtivos = funcionarioRepository.countByStatus(StatusFuncionario.ATIVO);
        long locacoesAtivas = contratoRepository.countByStatus(StatusContrato.ATIVO);
        // Contratos que vencem nos próximos 15 dias (ou já vencidos)
        long vencendo = contratoRepository.countContratosAlertaVencimento(LocalDate.now().plusDays(15));
        BigDecimal receita = contratoRepository.sumReceitaMensalAtiva();

        return new DashboardKpisResponse(total, locados, disponiveis, manutencao,
                funcionariosAtivos, locacoesAtivas, vencendo,
                receita != null ? receita : BigDecimal.ZERO);
    }
}
```

### DashboardController

```java
// br.com.erplocacao.controller.DashboardController
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.response.DashboardKpisResponse;
import br.com.erplocacao.service.DashboardService;
import lombok.RequiredArgsConstructor;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/v1/dashboard")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR', 'FINANCEIRO')")
public class DashboardController {

    private final DashboardService dashboardService;

    @GetMapping("/kpis")
    public DashboardKpisResponse kpis() {
        return dashboardService.getKpis();
    }
}
```

### Queries de repositório dependentes

O DashboardService depende de queries específicas em outros repositórios:

**ContratoLocacaoRepository** (queries necessárias):
```java
// countContratosAlertaVencimento: conta contratos ATIVO com dataFim <= limite
@Query("SELECT COUNT(c) FROM ContratoLocacao c WHERE c.status = 'ATIVO' AND c.dataFim <= :limite")
long countContratosAlertaVencimento(@Param("limite") LocalDate limite);

// sumReceitaMensalAtiva: soma valorMensal de todos os contratos ATIVO
@Query("SELECT SUM(c.valorMensal) FROM ContratoLocacao c WHERE c.status = 'ATIVO'")
java.math.BigDecimal sumReceitaMensalAtiva();
```

**EquipamentoRepository**: precisa de `countByStatus(StatusEquipamento status)` (query derivada padrão Spring Data).

**FuncionarioRepository**: precisa de `countByStatus(StatusFuncionario status)` (query derivada padrão Spring Data).

---

## Frontend

### Tipos TypeScript

```typescript
// src/types/index.ts — trecho relevante
export interface DashboardKpis {
  totalEquipamentos: number;
  equipamentosLocados: number;
  equipamentosDisponiveis: number;
  equipamentosManutencao: number;
  totalFuncionariosAtivos: number;
  totalLocacoesAtivas: number;
  contratosVencendo: number;
  receitaMensalAtiva: number;
}
```

### DashboardPage.tsx

```tsx
// src/pages/dashboard/DashboardPage.tsx
import { useQuery } from '@tanstack/react-query';
import { useNavigate } from 'react-router-dom';
import api from '../../services/api';
import type { ContratoLocacao, DashboardKpis } from '../../types';
import { Wrench, Users, FileText, DollarSign, AlertTriangle, CheckCircle, Settings } from 'lucide-react';

function KpiCard({ label, value, icon: Icon, color, onClick }: {
  label: string; value: string | number; icon: React.ElementType; color: string; onClick?: () => void;
}) {
  return (
    <div
      onClick={onClick}
      className={`bg-white rounded-xl shadow-sm border border-slate-100 p-5 flex items-center gap-4 ${onClick ? 'cursor-pointer hover:shadow-md transition-shadow' : ''}`}
    >
      <div className={`p-3 rounded-xl ${color}`}>
        <Icon size={22} className="text-white" />
      </div>
      <div>
        <p className="text-2xl font-bold text-slate-800">{value}</p>
        <p className="text-sm text-slate-500">{label}</p>
      </div>
    </div>
  );
}

function formatDate(d: string) {
  return new Date(d + 'T00:00:00').toLocaleDateString('pt-BR');
}
function daysUntil(d: string) {
  return Math.ceil((new Date(d + 'T00:00:00').getTime() - Date.now()) / 86400000);
}

export default function DashboardPage() {
  const navigate = useNavigate();

  const { data, isLoading } = useQuery<DashboardKpis>({
    queryKey: ['dashboard-kpis'],
    queryFn: () => api.get('/api/v1/dashboard/kpis').then(r => r.data),
  });

  const { data: vencendo } = useQuery<ContratoLocacao[]>({
    queryKey: ['contratos-vencendo'],
    queryFn: () => api.get('/api/v1/contratos/vencendo').then(r => r.data),
  });

  if (isLoading) return (
    <div className="flex items-center justify-center h-64 text-slate-500">Carregando KPIs...</div>
  );

  const fmt = (v: number) => new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);

  return (
    <div>
      <h2 className="text-xl font-bold text-slate-800 mb-6">Dashboard</h2>

      {vencendo && vencendo.length > 0 && (() => {
        const vencidos = vencendo.filter(c => daysUntil(c.dataFim) <= 0);
        const aVencer  = vencendo.filter(c => daysUntil(c.dataFim) > 0);
        const titulo = vencidos.length > 0 && aVencer.length > 0
          ? `${vencidos.length} vencido(s), ${aVencer.length} vencendo`
          : vencidos.length > 0
          ? `${vencidos.length} contrato${vencidos.length > 1 ? 's' : ''} vencido(s)`
          : `${aVencer.length} contrato${aVencer.length > 1 ? 's' : ''} vencendo nos próximos 15 dias`;
        return (
          <div
            onClick={() => navigate('/locacoes')}
            className="mb-6 bg-red-50 border border-red-200 rounded-xl p-4 cursor-pointer hover:bg-red-100 transition-colors"
          >
            <div className="flex items-center gap-2 text-red-700 font-semibold mb-2">
              <AlertTriangle size={18} />
              {titulo}
            </div>
            <div className="space-y-1">
              {vencendo.slice(0, 3).map(c => (
                <div key={c.id} className="flex items-center justify-between text-sm text-red-600">
                  <span>{c.equipamentoCodigo} — {c.obraClienteNome}</span>
                  <span className="font-medium">
                    {daysUntil(c.dataFim) <= 0
                      ? `Vencido há ${Math.abs(daysUntil(c.dataFim))}d (${formatDate(c.dataFim)})`
                      : `Vence em ${daysUntil(c.dataFim)}d (${formatDate(c.dataFim)})`}
                  </span>
                </div>
              ))}
              {vencendo.length > 3 && (
                <p className="text-xs text-red-500 mt-1">+ {vencendo.length - 3} outros — clique para ver todos</p>
              )}
            </div>
          </div>
        );
      })()}

      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
        <KpiCard label="Equipamentos Totais"   value={data?.totalEquipamentos ?? 0}      icon={Wrench}        color="bg-blue-500" />
        <KpiCard label="Locados Atualmente"    value={data?.equipamentosLocados ?? 0}     icon={CheckCircle}   color="bg-green-500" />
        <KpiCard label="Disponíveis"           value={data?.equipamentosDisponiveis ?? 0} icon={CheckCircle}   color="bg-emerald-400" />
        <KpiCard label="Em Manutenção"         value={data?.equipamentosManutencao ?? 0}  icon={Settings}      color="bg-amber-500" />
        <KpiCard label="Funcionários Ativos"   value={data?.totalFuncionariosAtivos ?? 0} icon={Users}         color="bg-violet-500" />
        <KpiCard label="Locações Ativas"       value={data?.totalLocacoesAtivas ?? 0}     icon={FileText}      color="bg-cyan-500" />
        <KpiCard
          label="Contratos Vencendo"
          value={data?.contratosVencendo ?? 0}
          icon={AlertTriangle}
          color="bg-red-500"
          onClick={() => navigate('/locacoes')}
        />
        <KpiCard label="Receita Mensal" value={fmt(data?.receitaMensalAtiva ?? 0)} icon={DollarSign} color="bg-teal-500" />
      </div>
    </div>
  );
}
```

### Endpoint secundário: contratos vencendo

O dashboard também consome `GET /api/v1/contratos/vencendo` (sem parâmetros — hardcoded 15 dias no backend) para montar a faixa de alerta com detalhes dos contratos. Esse endpoint retorna `List<ContratoLocacao>` com campos `id`, `equipamentoCodigo`, `obraClienteNome`, `dataFim`.

---

## Fluxo de dados

1. `DashboardPage` monta — React Query dispara dois fetches em paralelo: `/kpis` e `/contratos/vencendo`
2. 8 KpiCards exibem os valores
3. Se há contratos vencendo/vencidos, a faixa vermelha aparece acima dos cards — clicável, redireciona para `/locacoes`
4. Card "Contratos Vencendo" também clicável, redireciona para `/locacoes`

---

## Arquivos a criar

- `backend/src/main/java/br/com/erplocacao/dto/response/DashboardKpisResponse.java`
- `backend/src/main/java/br/com/erplocacao/service/DashboardService.java`
- `backend/src/main/java/br/com/erplocacao/controller/DashboardController.java`
- `frontend/src/pages/dashboard/DashboardPage.tsx`
