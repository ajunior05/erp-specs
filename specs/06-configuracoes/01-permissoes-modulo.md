# Permissões por Módulo — Controle de Acesso Dinâmico

Sistema de permissões de dois níveis: Spring Security controla roles (RBAC estático via `@PreAuthorize`); `PermissaoModuloFilter` controla acesso a módulos funcionais por role (RBAC dinâmico configurável pelo ADMIN). ADMIN é sempre imune ao filtro.

---

## Conceito

- Cada módulo funcional (DASHBOARD, EQUIPAMENTOS, etc.) tem uma linha por role na tabela `permissao_modulo`
- O filtro Spring verifica se **alguma** das roles do usuário tem `ativo=true` para o módulo da URL requisitada
- ADMIN bypassa o filtro — não faz consulta, retorna 200 diretamente
- O frontend usa a matriz para esconder itens do menu e bloquear rotas via `ModuleGuard`

---

## Backend

### Entidade PermissaoModulo

```java
// br.com.erplocacao.domain.entity.PermissaoModulo
package br.com.erplocacao.domain.entity;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "permissao_modulo")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class PermissaoModulo {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 30)
    private String role;

    @Column(nullable = false, length = 50)
    private String modulo;

    @Column(nullable = false)
    private boolean ativo;
}
```

### PermissaoModuloRepository

```java
// br.com.erplocacao.domain.repository.PermissaoModuloRepository
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.PermissaoModulo;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Collection;
import java.util.List;
import java.util.Optional;

public interface PermissaoModuloRepository extends JpaRepository<PermissaoModulo, Long> {

    Optional<PermissaoModulo> findByRoleAndModulo(String role, String modulo);

    boolean existsByRoleInAndModuloAndAtivoTrue(Collection<String> roles, String modulo);

    List<PermissaoModulo> findAllByOrderByRoleAscModuloAsc();
}
```

### PermissaoModuloService

```java
// br.com.erplocacao.service.PermissaoModuloService
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.PermissaoModulo;
import br.com.erplocacao.domain.repository.PermissaoModuloRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.*;

@Service
@RequiredArgsConstructor
public class PermissaoModuloService {

    private static final String ROLE_ADMIN = "ADMIN";

    private final PermissaoModuloRepository repository;

    /** Retorna Map<role, Map<modulo, ativo>> com todas as permissões. */
    @Transactional(readOnly = true)
    public Map<String, Map<String, Boolean>> listarMatriz() {
        Map<String, Map<String, Boolean>> matriz = new LinkedHashMap<>();
        for (PermissaoModulo p : repository.findAllByOrderByRoleAscModuloAsc()) {
            matriz
                .computeIfAbsent(p.getRole(), k -> new LinkedHashMap<>())
                .put(p.getModulo(), p.isAtivo());
        }
        return matriz;
    }

    /**
     * Atualiza uma célula da matriz.
     * ADMIN não pode ser desativado — tentativas são silenciosamente ignoradas.
     */
    @Transactional
    public void atualizar(String role, String modulo, boolean ativo) {
        if (ROLE_ADMIN.equalsIgnoreCase(role)) {
            return; // ADMIN sempre tem acesso total
        }
        PermissaoModulo permissao = repository
            .findByRoleAndModulo(role.toUpperCase(), modulo.toUpperCase())
            .orElseGet(() -> PermissaoModulo.builder()
                .role(role.toUpperCase())
                .modulo(modulo.toUpperCase())
                .build());
        permissao.setAtivo(ativo);
        repository.save(permissao);
    }

    /** Verifica se pelo menos uma das roles tem acesso ao módulo. */
    @Transactional(readOnly = true)
    public boolean temAcesso(Collection<String> roles, String modulo) {
        return repository.existsByRoleInAndModuloAndAtivoTrue(roles, modulo);
    }
}
```

### PermissaoModuloRequest (DTO)

```java
// br.com.erplocacao.dto.request.PermissaoModuloRequest
package br.com.erplocacao.dto.request;

import jakarta.validation.constraints.NotBlank;

public record PermissaoModuloRequest(
    @NotBlank String role,
    @NotBlank String modulo,
    boolean ativo
) {}
```

### PermissaoModuloController

```java
// br.com.erplocacao.controller.PermissaoModuloController
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.PermissaoModuloRequest;
import br.com.erplocacao.service.PermissaoModuloService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("/api/v1/permissoes-modulo")
@RequiredArgsConstructor
public class PermissaoModuloController {

    private final PermissaoModuloService service;

    /** Leitura acessível a qualquer usuário autenticado para carregar o menu dinamicamente. */
    @GetMapping
    public Map<String, Map<String, Boolean>> listar() {
        return service.listarMatriz();
    }

    /** Atualização restrita ao ADMIN. */
    @PutMapping
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @PreAuthorize("hasRole('ADMIN')")
    public void atualizar(@Valid @RequestBody PermissaoModuloRequest req) {
        service.atualizar(req.role(), req.modulo(), req.ativo());
    }
}
```

### PermissaoModuloFilter (filtro Spring Security)

```java
// br.com.erplocacao.security.PermissaoModuloFilter
package br.com.erplocacao.security;

import br.com.erplocacao.service.PermissaoModuloService;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.http.MediaType;
import org.springframework.lang.NonNull;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.List;
import java.util.Map;
import java.util.Set;

@Component
@RequiredArgsConstructor
public class PermissaoModuloFilter extends OncePerRequestFilter {

    private final PermissaoModuloService permissaoModuloService;

    /**
     * Mapeamento prefixo-URL → módulo.
     * ORDEM IMPORTA: prefixos mais específicos primeiro (ex: /api/v1/controle-obra antes de /api/v1/contratos).
     */
    private static final List<Map.Entry<String, String>> URL_MODULE_MAP = List.of(
        Map.entry("/api/v1/controle-obra",  "CONTROLE_OBRAS"),
        Map.entry("/api/v1/ordens-servico", "MANUTENCAO"),
        Map.entry("/api/v1/logs-diarios",   "OPERACIONAL"),
        Map.entry("/api/v1/lancamentos",    "FINANCEIRO"),
        Map.entry("/api/v1/funcionarios",   "FUNCIONARIOS"),
        Map.entry("/api/v1/equipamentos",   "EQUIPAMENTOS"),
        Map.entry("/api/v1/relatorios",     "RELATORIOS"),
        Map.entry("/api/v1/contratos",      "LOCACOES"),
        Map.entry("/api/v1/estoque",        "ESTOQUE"),
        Map.entry("/api/v1/fretes",         "FRETES"),
        Map.entry("/api/v1/pontos",         "PONTO"),
        Map.entry("/api/v1/obras",          "OBRAS"),
        Map.entry("/api/v1/cargos",         "CARGOS"),
        Map.entry("/api/v1/usuarios",       "USUARIOS"),
        Map.entry("/api/v1/dashboard",      "DASHBOARD")
    );

    /** Prefixos excluídos do controle de módulo (públicos ou sem módulo mapeado). */
    private static final Set<String> EXCLUDED_PREFIXES = Set.of(
        "/api/v1/auth",
        "/api/v1/config",
        "/api/v1/permissoes-modulo",
        "/actuator",
        "/swagger-ui",
        "/api-docs",
        "/v3/api-docs",
        "/webjars"
    );

    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response,
            @NonNull FilterChain filterChain) throws ServletException, IOException {

        String path = request.getRequestURI();

        if (isExcluded(path)) {
            filterChain.doFilter(request, response);
            return;
        }

        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth == null || !auth.isAuthenticated() || auth.getAuthorities() == null) {
            filterChain.doFilter(request, response);
            return;
        }

        String modulo = resolveModulo(path);
        if (modulo == null) {
            // Qualquer /api/v1/* sem mapeamento explícito é bloqueado por padrão.
            // Para liberar um novo endpoint, adicione-o em URL_MODULE_MAP ou EXCLUDED_PREFIXES.
            if (path.startsWith("/api/v1/")) {
                response.setStatus(HttpServletResponse.SC_FORBIDDEN);
                response.setContentType(MediaType.APPLICATION_JSON_VALUE);
                new ObjectMapper().writeValue(response.getWriter(),
                    Map.of("error", "Endpoint não mapeado no controle de módulos"));
                return;
            }
            filterChain.doFilter(request, response);
            return;
        }

        List<String> roles = auth.getAuthorities().stream()
            .map(a -> a.getAuthority().replace("ROLE_", ""))
            .toList();

        // ADMIN bypassa o filtro — não consulta o banco
        if (roles.contains("ADMIN")) {
            filterChain.doFilter(request, response);
            return;
        }

        if (!permissaoModuloService.temAcesso(roles, modulo)) {
            response.setStatus(HttpServletResponse.SC_FORBIDDEN);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            new ObjectMapper().writeValue(response.getWriter(),
                Map.of("error", "Acesso negado: módulo " + modulo + " não permitido para seu perfil"));
            return;
        }

        filterChain.doFilter(request, response);
    }

    private boolean isExcluded(String path) {
        for (String prefix : EXCLUDED_PREFIXES) {
            if (path.startsWith(prefix)) return true;
        }
        return false;
    }

    private String resolveModulo(String path) {
        for (Map.Entry<String, String> entry : URL_MODULE_MAP) {
            if (path.startsWith(entry.getKey())) return entry.getValue();
        }
        return null;
    }
}
```

**Nota:** O filtro deve ser registrado na cadeia de segurança Spring **após** o `JwtAuthFilter` (que popula o SecurityContext). Em `SecurityConfig`:

```java
.addFilterAfter(permissaoModuloFilter, JwtAuthFilter.class)
```

---

## Seed V51 — Inicialização das permissões

```sql
-- V51__seed_permissoes.sql
INSERT INTO permissao_modulo (role, modulo, ativo) VALUES
-- ADMIN: acesso total (todos os módulos ativos)
('ADMIN', 'DASHBOARD',      true),
('ADMIN', 'FUNCIONARIOS',   true),
('ADMIN', 'CARGOS',         true),
('ADMIN', 'EQUIPAMENTOS',   true),
('ADMIN', 'OBRAS',          true),
('ADMIN', 'LOCACOES',       true),
('ADMIN', 'OPERACIONAL',    true),
('ADMIN', 'PONTO',          true),
('ADMIN', 'CONTROLE_OBRAS', true),
('ADMIN', 'FRETES',         true),
('ADMIN', 'ESTOQUE',        true),
('ADMIN', 'FINANCEIRO',     true),
('ADMIN', 'RELATORIOS',     true),
('ADMIN', 'MANUTENCAO',     true),
('ADMIN', 'USUARIOS',       true),
('ADMIN', 'PERMISSOES',     true),

-- OPERADOR: acesso operacional (sem financeiro, relatórios e gestão)
('OPERADOR', 'DASHBOARD',      true),
('OPERADOR', 'FUNCIONARIOS',   false),
('OPERADOR', 'CARGOS',         false),
('OPERADOR', 'EQUIPAMENTOS',   true),
('OPERADOR', 'OBRAS',          true),
('OPERADOR', 'LOCACOES',       true),
('OPERADOR', 'OPERACIONAL',    true),
('OPERADOR', 'PONTO',          true),
('OPERADOR', 'CONTROLE_OBRAS', true),
('OPERADOR', 'FRETES',         true),
('OPERADOR', 'ESTOQUE',        true),
('OPERADOR', 'FINANCEIRO',     false),
('OPERADOR', 'RELATORIOS',     false),
('OPERADOR', 'MANUTENCAO',     true),
('OPERADOR', 'USUARIOS',       false),
('OPERADOR', 'PERMISSOES',     false),

-- FINANCEIRO: acesso financeiro e análise (sem operacional)
('FINANCEIRO', 'DASHBOARD',      true),
('FINANCEIRO', 'FUNCIONARIOS',   false),
('FINANCEIRO', 'CARGOS',         false),
('FINANCEIRO', 'EQUIPAMENTOS',   false),
('FINANCEIRO', 'OBRAS',          true),
('FINANCEIRO', 'LOCACOES',       true),
('FINANCEIRO', 'OPERACIONAL',    false),
('FINANCEIRO', 'PONTO',          false),
('FINANCEIRO', 'CONTROLE_OBRAS', true),
('FINANCEIRO', 'FRETES',         false),
('FINANCEIRO', 'ESTOQUE',        false),
('FINANCEIRO', 'FINANCEIRO',     true),
('FINANCEIRO', 'RELATORIOS',     true),
('FINANCEIRO', 'MANUTENCAO',     false),
('FINANCEIRO', 'USUARIOS',       false),
('FINANCEIRO', 'PERMISSOES',     false);
```

---

## Frontend

### PermissoesPage.tsx

```tsx
// src/pages/permissoes/PermissoesPage.tsx
import { useState } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { ShieldCheck, Info } from 'lucide-react';
import api from '../../services/api';
import { useAuth } from '../../contexts/AuthContext';
import type { ModulePermissions } from '../../contexts/AuthContext';

type RoleKey = 'ADMIN' | 'OPERADOR' | 'FINANCEIRO';

const ROLES: RoleKey[] = ['ADMIN', 'OPERADOR', 'FINANCEIRO'];

const ROLE_LABELS: Record<RoleKey, string> = {
  ADMIN: 'Administrador',
  OPERADOR: 'Operador',
  FINANCEIRO: 'Financeiro',
};

const ROLE_COLORS: Record<RoleKey, { header: string; badge: string }> = {
  ADMIN:      { header: 'bg-purple-50 text-purple-700',   badge: 'bg-purple-100 text-purple-800' },
  OPERADOR:   { header: 'bg-blue-50 text-blue-700',       badge: 'bg-blue-100 text-blue-800' },
  FINANCEIRO: { header: 'bg-emerald-50 text-emerald-700', badge: 'bg-emerald-100 text-emerald-800' },
};

interface ModuloConfig {
  key: string;
  label: string;
  descricao: string;
}

const MODULOS: ModuloConfig[] = [
  { key: 'DASHBOARD',      label: 'Dashboard',        descricao: 'Painel com KPIs e resumo geral' },
  { key: 'FUNCIONARIOS',   label: 'Funcionários',      descricao: 'Cadastro e gestão de funcionários' },
  { key: 'CARGOS',         label: 'Cargos',            descricao: 'Cargos, salários e encargos' },
  { key: 'EQUIPAMENTOS',   label: 'Equipamentos',      descricao: 'Frota de máquinas e veículos' },
  { key: 'OBRAS',          label: 'Obras / Clientes',  descricao: 'Cadastro de obras e clientes' },
  { key: 'LOCACOES',       label: 'Locações',          descricao: 'Contratos de locação' },
  { key: 'OPERACIONAL',    label: 'Operacional',       descricao: 'Log diário de equipamentos' },
  { key: 'PONTO',          label: 'Ponto',             descricao: 'Controle de ponto dos funcionários' },
  { key: 'CONTROLE_OBRAS', label: 'Controle de Obras', descricao: 'Resultado operacional por obra' },
  { key: 'FRETES',         label: 'Fretes',            descricao: 'Solicitações de frete' },
  { key: 'ESTOQUE',        label: 'Estoque',           descricao: 'Produtos e movimentações de estoque' },
  { key: 'FINANCEIRO',     label: 'Financeiro',        descricao: 'Lançamentos financeiros' },
  { key: 'RELATORIOS',     label: 'Relatórios',        descricao: 'Relatórios analíticos e exportação' },
  { key: 'MANUTENCAO',     label: 'Manutenção',        descricao: 'Ordens de serviço de manutenção' },
  { key: 'USUARIOS',       label: 'Usuários',          descricao: 'Gestão de usuários do sistema' },
  { key: 'PERMISSOES',     label: 'Permissões',        descricao: 'Configuração de acesso por perfil' },
];

interface UpdatePayload {
  role: string;
  modulo: string;
  ativo: boolean;
}

export default function PermissoesPage() {
  const queryClient = useQueryClient();
  const { reloadPermissions } = useAuth();
  const [tooltip, setTooltip] = useState<string | null>(null);
  const [savedCell, setSavedCell] = useState<string | null>(null);

  const { data: matriz, isLoading } = useQuery<ModulePermissions>({
    queryKey: ['permissoes-modulo'],
    queryFn: () => api.get('/api/v1/permissoes-modulo').then(r => r.data),
  });

  const mutation = useMutation({
    mutationFn: (payload: UpdatePayload) => api.put('/api/v1/permissoes-modulo', payload),
    onSuccess: async (_, payload) => {
      await queryClient.invalidateQueries({ queryKey: ['permissoes-modulo'] });
      await reloadPermissions();
      const key = `${payload.role}_${payload.modulo}`;
      setSavedCell(key);
      setTimeout(() => setSavedCell(null), 1500);
    },
  });

  function toggle(role: RoleKey, modulo: string, currentValue: boolean) {
    if (role === 'ADMIN') return; // ADMIN sempre tem acesso total
    mutation.mutate({ role, modulo, ativo: !currentValue });
  }

  if (isLoading) {
    return (
      <div className="flex items-center justify-center h-64">
        <div className="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600" />
      </div>
    );
  }

  return (
    <div className="space-y-6">
      <div className="flex items-center gap-3">
        <ShieldCheck size={24} className="text-blue-600" />
        <div>
          <h1 className="text-2xl font-bold text-slate-800">Permissões por Perfil</h1>
          <p className="text-sm text-slate-500 mt-0.5">
            Configure quais módulos cada perfil pode acessar. ADMIN sempre tem acesso total.
          </p>
        </div>
      </div>

      <div className="bg-amber-50 border border-amber-200 rounded-lg px-4 py-3 flex gap-2 text-sm text-amber-800">
        <Info size={16} className="shrink-0 mt-0.5" />
        <span>
          Alterações entram em vigor na próxima vez que o usuário fizer login ou ao recarregar a página.
        </span>
      </div>

      <div className="bg-white rounded-xl border border-slate-200 overflow-x-auto shadow-sm">
        <table className="w-full text-sm">
          <thead>
            <tr className="border-b border-slate-200">
              <th className="text-left px-5 py-3.5 font-semibold text-slate-700 w-64">Módulo</th>
              {ROLES.map(role => (
                <th key={role} className="px-4 py-3.5 text-center w-36">
                  <span className={`inline-block px-3 py-1 rounded-full text-xs font-semibold ${ROLE_COLORS[role].badge}`}>
                    {ROLE_LABELS[role]}
                  </span>
                </th>
              ))}
            </tr>
          </thead>
          <tbody>
            {MODULOS.map((modulo, idx) => (
              <tr
                key={modulo.key}
                className={`border-b border-slate-100 last:border-0 ${idx % 2 === 0 ? 'bg-white' : 'bg-slate-50/50'}`}
              >
                <td className="px-5 py-3">
                  <div className="flex items-center gap-2">
                    <span className="font-medium text-slate-700">{modulo.label}</span>
                    <button
                      type="button"
                      onMouseEnter={() => setTooltip(modulo.key)}
                      onMouseLeave={() => setTooltip(null)}
                      className="text-slate-400 hover:text-slate-600 relative"
                      aria-label={`Descrição: ${modulo.descricao}`}
                    >
                      <Info size={13} />
                      {tooltip === modulo.key && (
                        <div className="absolute left-5 top-0 z-10 bg-slate-800 text-white text-xs rounded px-2.5 py-1.5 w-52 shadow-lg pointer-events-none">
                          {modulo.descricao}
                        </div>
                      )}
                    </button>
                  </div>
                </td>
                {ROLES.map(role => {
                  const ativo = matriz?.[role]?.[modulo.key] ?? false;
                  const isAdmin = role === 'ADMIN';
                  const cellKey = `${role}_${modulo.key}`;
                  const justSaved = savedCell === cellKey;

                  return (
                    <td key={role} className="px-4 py-3 text-center">
                      <div className="flex flex-col items-center gap-1">
                        <button
                          type="button"
                          onClick={() => toggle(role, modulo.key, ativo)}
                          disabled={isAdmin || mutation.isPending}
                          aria-label={`${ativo ? 'Desativar' : 'Ativar'} ${modulo.label} para ${ROLE_LABELS[role]}`}
                          aria-pressed={ativo}
                          className={[
                            'relative inline-flex h-5 w-9 items-center rounded-full transition-colors focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-1',
                            isAdmin
                              ? 'bg-purple-400 cursor-not-allowed opacity-80'
                              : ativo
                                ? 'bg-blue-600 cursor-pointer'
                                : 'bg-slate-300 cursor-pointer',
                          ].join(' ')}
                        >
                          <span
                            className={[
                              'inline-block h-3.5 w-3.5 transform rounded-full bg-white shadow transition-transform',
                              ativo ? 'translate-x-4' : 'translate-x-0.5',
                            ].join(' ')}
                          />
                        </button>
                        {justSaved && (
                          <span className="text-[10px] text-emerald-600 font-medium">salvo</span>
                        )}
                        {isAdmin && (
                          <span className="text-[10px] text-slate-400">fixo</span>
                        )}
                      </div>
                    </td>
                  );
                })}
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {mutation.isError && (
        <p className="text-sm text-red-600">
          Erro ao salvar permissão. Tente novamente.
        </p>
      )}
    </div>
  );
}
```

### Tipo ModulePermissions no AuthContext

```typescript
// Dentro de src/contexts/AuthContext.tsx
export type ModulePermissions = Record<string, Record<string, boolean>>;

// O AuthContext expõe:
// - hasModuleAccess(modulo: string): boolean — usa a role ativa do usuário
// - reloadPermissions(): Promise<void> — recarrega a matriz do backend
```

---

## Arquivos a criar

- `backend/src/main/java/br/com/erplocacao/domain/entity/PermissaoModulo.java`
- `backend/src/main/java/br/com/erplocacao/domain/repository/PermissaoModuloRepository.java`
- `backend/src/main/java/br/com/erplocacao/dto/request/PermissaoModuloRequest.java`
- `backend/src/main/java/br/com/erplocacao/service/PermissaoModuloService.java`
- `backend/src/main/java/br/com/erplocacao/controller/PermissaoModuloController.java`
- `backend/src/main/java/br/com/erplocacao/security/PermissaoModuloFilter.java`
- `backend/src/main/resources/db/seed/common/V51__seed_permissoes.sql`
- `frontend/src/pages/permissoes/PermissoesPage.tsx`
