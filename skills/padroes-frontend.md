# Padrões Frontend — ERP Locação

Descreve todos os padrões React/TypeScript utilizados no projeto: configuração do Axios, React
Query v5, filtros NFD client-side, sort client-side, paginação, formulários e estrutura de
componentes. Use este arquivo como referência canônica ao criar qualquer nova página.

---

## Configuração do Axios

```ts
// src/services/api.ts
import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL ?? 'http://localhost:8080',
  withCredentials: true, // envia cookies HttpOnly automaticamente
});

api.interceptors.response.use(
  (res) => res,
  (err) => {
    if (err.response?.status === 401) {
      sessionStorage.clear();
      window.location.href = '/login';
    }
    if (err.response?.status === 403) {
      window.location.href = '/';
    }
    return Promise.reject(err);
  }
);

export default api;
```

**Regras:**
- `withCredentials: true` — obrigatório para enviar cookies HttpOnly JWT.
- Interceptor 401: limpa sessão e redireciona para `/login`.
- Interceptor 403: redireciona para `/` (acesso negado ao módulo).
- `baseURL` lida de `VITE_API_URL`; em dev usar `http://localhost:8080`.

---

## QueryClient global

```tsx
// src/App.tsx (trecho relevante)
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 30_000, retry: 1 } },
});
```

---

## Padrão React Query v5

### useQuery

```tsx
import { useQuery } from '@tanstack/react-query';
import api from '../../services/api';
import type { Page, Cargo } from '../../types';

const { data, isLoading } = useQuery<Page<Cargo>>({
  queryKey: ['cargos'],
  queryFn: () => api.get('/api/v1/cargos?size=100&sort=nome').then(r => r.data),
});
```

- `queryKey` é sempre um array; use o nome do recurso em minúsculo como primeiro elemento.
- Para queries com parâmetros: `queryKey: ['funcionarios', { obra: obraId, mes }]`.
- O tipo genérico do `useQuery<T>` espelha o tipo da resposta do backend.

### useMutation

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';

const qc = useQueryClient();

const mutation = useMutation({
  mutationFn: (payload: Record<string, unknown>) =>
    editing
      ? api.put(`/api/v1/cargos/${editing.id}`, payload)
      : api.post('/api/v1/cargos', payload),
  onSuccess: () => {
    qc.invalidateQueries({ queryKey: ['cargos'] });
    closeModal();
  },
  onError: (e: unknown) => {
    const err = e as { response?: { data?: { message?: string } } };
    setErr(err?.response?.data?.message ?? 'Erro ao salvar');
  },
});

const deleteMutation = useMutation({
  mutationFn: (id: string) => api.delete(`/api/v1/cargos/${id}`),
  onSuccess: () => {
    qc.invalidateQueries({ queryKey: ['cargos'] });
    setConfirmDelete(null);
  },
  onError: (e: unknown) => {
    const err = e as { response?: { data?: { message?: string } } };
    setErr(err?.response?.data?.message ?? 'Erro ao excluir');
  },
});
```

- `onSuccess`: sempre invalida a query do recurso com `invalidateQueries`.
- `onError`: extrai `e.response?.data?.message` para exibir ao usuário.
- `mutation.isPending`: usar para desabilitar o botão de submit e mostrar "Salvando…".

---

## Padrão de filtros NFD client-side

Filtros aplicados no browser sobre a lista completa carregada do backend.

```tsx
function normalize(s: string): string {
  return s
    .normalize('NFD')
    .replace(/[̀-ͯ]/g, '')  // remove diacríticos
    .replace(/[^a-z0-9\s]/gi, '')     // remove caracteres especiais
    .toLowerCase()
    .trim();
}

// Uso com useMemo:
const filtrados = useMemo(() => {
  const nomeN = normalize(filtroNome);
  const matN  = normalize(filtroMatricula);
  return todos.filter(f =>
    (nomeN === '' || normalize(f.nomeCompleto).includes(nomeN)) &&
    (matN  === '' || normalize(f.matricula).includes(matN))
  );
}, [todos, filtroNome, filtroMatricula]);
```

**Regras:**
- `normalize()` é sempre local na página (não é um hook compartilhado).
- Filtros usam `includes()` (contém), não `startsWith()`.
- Sempre normalizar tanto o valor do filtro quanto o campo da entidade.
- `useMemo` com as dependências corretas para evitar recalcular desnecessariamente.
- Ao mudar um filtro, resetar a página: `setPageLocal(0)`.

---

## Padrão de sort client-side

```tsx
type SortDir = 'asc' | 'desc';

// Componente de ícone de sort
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc'
    ? <ChevronUp size={12} className="text-blue-600" />
    : <ChevronDown size={12} className="text-blue-600" />;
}

// State
const [sortKey, setSortKey] = useState('nomeCompleto');
const [sortDir, setSortDir] = useState<SortDir>('asc');

// Toggle
function toggleSort(key: string) {
  if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
  else { setSortKey(key); setSortDir('asc'); }
}

// Ordenação com useMemo (após filtros)
const sorted = useMemo(() => {
  return [...filtrados].sort((a, b) => {
    const k = sortKey as keyof Funcionario;
    const av = String(a[k] ?? '');
    const bv = String(b[k] ?? '');
    return sortDir === 'asc'
      ? av.localeCompare(bv, 'pt-BR', { numeric: true })
      : bv.localeCompare(av, 'pt-BR', { numeric: true });
  });
}, [filtrados, sortKey, sortDir]);

// Header clicável
const thL = (key: string, label: string) => (
  <th className="px-4 py-3 text-left cursor-pointer select-none hover:bg-slate-50"
      onClick={() => toggleSort(key)}>
    <span className="flex items-center gap-1">
      {label}
      <SortIcon col={key} sortKey={sortKey} dir={sortDir} />
    </span>
  </th>
);
```

---

## Padrão de paginação client-side

```tsx
const PAGE_SIZE = 20;

const [pageLocal, setPageLocal] = useState(0);

// Ao mudar filtros:
function onFiltroNomeChange(v: string) { setFiltroNome(v); setPageLocal(0); }

// Cálculo
const totalPages = Math.max(1, Math.ceil(sorted.length / PAGE_SIZE));
const pagina = sorted.slice(pageLocal * PAGE_SIZE, (pageLocal + 1) * PAGE_SIZE);

function changePage(p: number) {
  setPageLocal(Math.max(0, Math.min(p, totalPages - 1)));
}

// JSX de controles de paginação
{totalPages > 1 && (
  <div className="flex items-center justify-between px-4 py-3 border-t border-slate-200 text-sm">
    <button
      onClick={() => changePage(pageLocal - 1)}
      disabled={pageLocal === 0}
      className="text-blue-600 disabled:opacity-40"
    >
      ← Anterior
    </button>
    <span className="text-slate-500">
      Página {pageLocal + 1} de {totalPages}
    </span>
    <button
      onClick={() => changePage(pageLocal + 1)}
      disabled={pageLocal >= totalPages - 1}
      className="text-blue-600 disabled:opacity-40"
    >
      Próxima →
    </button>
  </div>
)}
```

**Regras:**
- Paginação é SEMPRE client-side sobre a lista filtrada+ordenada.
- O backend retorna `size=200` (ou `size=100`) para carregar tudo de uma vez.
- `pageLocal` reseta para `0` ao alterar qualquer filtro.
- Controles de paginação só aparecem se `totalPages > 1`.

---

## Componentes UI reutilizáveis

### Modal

```tsx
import Modal from '../../components/ui/Modal';

<Modal open={modal} onClose={closeModal} title="Novo Cargo" size="xl">
  <form onSubmit={handleSubmit}>...</form>
</Modal>
```

Tamanhos disponíveis: `sm` (max-w-md), `md` (max-w-lg), `lg` (max-w-2xl), `xl` (max-w-3xl).

O `Modal` implementa:
- Focus trap (Tab e Shift+Tab ciclam dentro do modal).
- Fecha com Escape.
- Foca o primeiro elemento focável ao abrir.
- Backdrop com `onClick={onClose}`.
- `aria-modal`, `role="dialog"`, `aria-labelledby`.

### FormField

```tsx
import { Field, Input, Select, Textarea, FormGrid, SubmitRow } from '../../components/ui/FormField';

<FormGrid cols={3}>
  <Field label="Nome do Cargo" required>
    <Input value={form.nome} onChange={e => set('nome', e.target.value)}
      placeholder="Operador de Máquinas Pesadas I" required />
  </Field>
  <Field label="Regime" required>
    <Select value={form.regime} onChange={e => set('regime', e.target.value)} required>
      <option value="CLT">CLT</option>
      <option value="PJ">PJ</option>
    </Select>
  </Field>
  <Field label="Observação" error={docErr}>
    <Textarea value={form.obs} onChange={e => set('obs', e.target.value)} rows={3} />
  </Field>
</FormGrid>

<SubmitRow onCancel={closeModal} loading={mutation.isPending} />
```

`FormGrid` aceita `cols={1|2|3}`. Em mobile sempre fica em 1 coluna.

`Field` gerencia: `label`, `required` (asterisco acessível), `error` (mensagem em vermelho com
`role="alert"`), associação `htmlFor/id` automática.

---

## Padrão de formulários

```tsx
// Estado simples (sem React Hook Form para formulários pequenos)
const empty = {
  nome: '', nivel: '', regime: 'CLT',
  salarioBase: '', valeTransporteDia: '',
};

const [form, setForm] = useState<typeof empty>({ ...empty });
const [err, setErr] = useState('');

function set(k: keyof typeof empty, v: string) {
  setForm(f => ({ ...f, [k]: v }));
}

function openNew() {
  setEditing(null);
  setForm({ ...empty });
  setErr('');
  setModal(true);
}

function openEdit(c: Cargo) {
  setEditing(c);
  setForm({
    nome: c.nome,
    nivel: c.nivel ?? '',
    regime: c.regime,
    salarioBase: c.salarioBase.toString(),
    valeTransporteDia: c.valeTransporteDia?.toString() ?? '',
  });
  setErr('');
  setModal(true);
}

function handleSubmit(e: React.FormEvent) {
  e.preventDefault();
  mutation.mutate({
    nome: form.nome,
    nivel: form.nivel || null,
    regime: form.regime,
    salarioBase: Number(form.salarioBase),
    valeTransporteDia: form.valeTransporteDia ? Number(form.valeTransporteDia) : null,
  });
}
```

**Regras:**
- React Hook Form + Zod é utilizado para formulários mais complexos.
- Para formulários simples (4–8 campos), usar state manual como acima.
- Todos os campos `number` são tratados como `string` no state do form e convertidos em
  `Number()` na hora do submit.
- Campos opcionais são enviados como `null` (não `undefined`) ao backend.
- `mutation.onError` extrai `e.response?.data?.message` para `setErr()`.

---

## Botão de exportar PDF

```tsx
// State
const [exporting, setExporting] = useState(false);

// Handler
async function exportarPdf() {
  setExporting(true);
  try {
    const params = new URLSearchParams({ nome: filtroNome, matricula: filtroMatricula });
    const res = await api.get(
      `/api/v1/funcionarios/exportar/pdf?${params}`,
      { responseType: 'blob' }
    );
    const url = URL.createObjectURL(res.data);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'funcionarios.pdf';
    a.click();
    URL.revokeObjectURL(url);
  } finally {
    setExporting(false);
  }
}

// JSX — dentro do card de filtros, alinhado à direita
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
```

**Regras:**
- Sempre `responseType: 'blob'`.
- Cria URL temporária com `URL.createObjectURL`, faz click programático, depois revoga.
- Desabilitado quando `exporting` ou quando não há dados (`sorted.length === 0`).
- Fica no card de filtros, alinhado à direita com `ml-auto`.
- Cor `bg-red-600` (padrão PDF no projeto).
- Repassa os filtros ativos como query params para o backend filtrar o PDF.

---

## Tipos TypeScript

```ts
// src/types/index.ts
// type aliases espelham exatamente os enums do backend
export type Regime = 'CLT' | 'PJ';
export type StatusFuncionario = 'ATIVO' | 'FERIAS' | 'AFASTADO' | 'DEMITIDO';
export type StatusEquipamento = 'DISPONIVEL' | 'LOCADO' | 'MANUTENCAO' | 'PARADO';
export type StatusContrato = 'ATIVO' | 'ENCERRADO' | 'SUSPENSO' | 'VENCENDO';
export type TipoLancamento = 'RECEITA' | 'DESPESA';

// interfaces espelham os records de response do backend
export interface Cargo {
  id: string;         // UUID vira string no TS
  nome: string;
  nivel: string | null;
  salarioBase: number;
  valeTransporteDia: number | null;
  regime: Regime;
  percInssPatronal: number;
  percRatFap: number;
  percTerceiros: number;
}

// Tipo genérico Page (Spring Data)
export interface Page<T> {
  content: T[];
  totalElements: number;
  totalPages: number;
  number: number;
  size: number;
}
```

**Regras:**
- UUID sempre `string` no TypeScript.
- `BigDecimal` do Java vira `number` no TypeScript.
- Campos opcionais Java (`nullable = true`) viram `T | null` (não `T | undefined`).
- Enums Java viram `type` union de strings literais.
- Todos os tipos ficam em `src/types/index.ts`.

---

## Estrutura de uma página CRUD completa

```
src/pages/<modulo>/<ModuloPage>.tsx
```

Estrutura típica de imports e state:

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { MinhaEntidade, Page } from '../../types';
import Modal from '../../components/ui/Modal';
import { Field, Input, Select, FormGrid, SubmitRow } from '../../components/ui/FormField';
import { Plus, Pencil, Trash2, ChevronUp, ChevronDown, ChevronsUpDown, Search, X, FileText } from 'lucide-react';

// — helpers ——————————————————————————
type SortDir = 'asc' | 'desc';
function SortIcon(...) { ... }
function normalize(s: string) { ... }
const PAGE_SIZE = 20;

// — estado do formulário ——————————
const empty = { campo1: '', campo2: '' };

export default function MinhaPage() {
  const qc = useQueryClient();
  // filtros
  const [filtro1, setFiltro1] = useState('');
  // paginação
  const [pageLocal, setPageLocal] = useState(0);
  // modal
  const [modal, setModal] = useState(false);
  const [editing, setEditing] = useState<MinhaEntidade | null>(null);
  const [form, setForm] = useState({ ...empty });
  const [err, setErr] = useState('');
  // sort
  const [sortKey, setSortKey] = useState('campo1');
  const [sortDir, setSortDir] = useState<SortDir>('asc');
  // export
  const [exporting, setExporting] = useState(false);

  // queries
  const { data, isLoading } = useQuery<Page<MinhaEntidade>>({ ... });

  // mutations
  const mutation = useMutation({ ... });
  const deleteMutation = useMutation({ ... });

  // handlers de formulário
  function openNew() { ... }
  function openEdit(item: MinhaEntidade) { ... }
  function closeModal() { ... }
  function set(k: keyof typeof empty, v: string) { setForm(f => ({ ...f, [k]: v })); }
  function handleSubmit(e: React.FormEvent) { ... }

  // sort handler
  function toggleSort(key: string) { ... }

  // pipeline de dados: todos → filtrados → sorted → pagina
  const todos = useMemo(() => data?.content ?? [], [data]);
  const filtrados = useMemo(() => { /* normalize + filter */ }, [todos, filtro1]);
  const sorted = useMemo(() => { /* sort com localeCompare */ }, [filtrados, sortKey, sortDir]);
  const totalPages = Math.max(1, Math.ceil(sorted.length / PAGE_SIZE));
  const pagina = sorted.slice(pageLocal * PAGE_SIZE, (pageLocal + 1) * PAGE_SIZE);

  // JSX
  return (
    <div className="space-y-6">
      {/* Header com título e botão Novo */}
      {/* KPI cards (opcional) */}
      {/* Card de filtros + botão PDF */}
      {/* Mensagem de erro global */}
      {/* Loading spinner ou tabela */}
      {/* Controles de paginação */}
      {/* Modal criar/editar */}
      {/* Modal confirmação de exclusão */}
    </div>
  );
}
```

---

## Arquivos a criar por módulo frontend

```
src/pages/<modulo>/
  <Modulo>Page.tsx
```

Não é necessário criar arquivos de tipos separados — adicionar à `src/types/index.ts`.
