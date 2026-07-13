# Usuários do Sistema — CRUD, Multi-role e Troca de Senha

Módulo de gestão de usuários do ERP. Suporta múltiplos roles por usuário (junction table `usuario_roles` via `@ElementCollection`). O ADMIN pode criar, editar, resetar senha e alternar ativo. O próprio usuário pode trocar sua senha via modal no header.

---

## Backend

### Enum Role

```java
// br.com.erplocacao.domain.enums.Role
package br.com.erplocacao.domain.enums;

public enum Role {
    ADMIN,
    OPERADOR,
    FINANCEIRO
}
```

### Entidade Usuario

```java
// br.com.erplocacao.domain.entity.Usuario
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.Role;
import jakarta.persistence.*;
import lombok.*;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.time.LocalDateTime;
import java.util.Collection;
import java.util.HashSet;
import java.util.Set;
import java.util.UUID;
import java.util.stream.Collectors;

@Entity
@Table(name = "usuario")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class Usuario implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false, unique = true, length = 50)
    private String username;

    @Column(name = "password_hash", nullable = false, length = 100)
    private String password;

    /**
     * Multi-role: junction table usuario_roles.
     * Cada linha: (usuario_id UUID, role VARCHAR(20))
     * FetchType.EAGER necessário pois roles são lidas em todo acesso autenticado.
     */
    @ElementCollection(fetch = FetchType.EAGER)
    @CollectionTable(name = "usuario_roles", joinColumns = @JoinColumn(name = "usuario_id"))
    @Enumerated(EnumType.STRING)
    @Column(name = "role", nullable = false, length = 20)
    @Builder.Default
    private Set<Role> roles = new HashSet<>();

    @Column(nullable = false)
    @Builder.Default
    private boolean ativo = true;

    @Column(updatable = false)
    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return roles.stream()
                .map(r -> new SimpleGrantedAuthority("ROLE_" + r.name()))
                .collect(Collectors.toList());
    }

    @Override public boolean isAccountNonExpired()     { return true; }
    @Override public boolean isAccountNonLocked()      { return true; }
    @Override public boolean isCredentialsNonExpired() { return true; }
    @Override public boolean isEnabled()               { return ativo; }
}
```

### UsuarioRepository

```java
// br.com.erplocacao.domain.repository.UsuarioRepository
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.Usuario;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;
import java.util.UUID;

public interface UsuarioRepository extends JpaRepository<Usuario, UUID> {

    Optional<Usuario> findByUsername(String username);

    boolean existsByUsername(String username);

    boolean existsByUsernameAndIdNot(String username, UUID id);
}
```

### DTOs

```java
// br.com.erplocacao.dto.request.UsuarioRequest
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.Role;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.Size;

import java.util.Set;

public record UsuarioRequest(
        @NotBlank @Size(min = 3, max = 50) String username,
        String password,   // null/blank = não altera (apenas no PUT)
        @NotEmpty Set<Role> roles,
        boolean ativo
) {}
```

```java
// br.com.erplocacao.dto.response.UsuarioResponse
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.Usuario;
import br.com.erplocacao.domain.enums.Role;

import java.time.LocalDateTime;
import java.util.Set;
import java.util.UUID;

public record UsuarioResponse(
        UUID id,
        String username,
        Set<Role> roles,
        boolean ativo,
        LocalDateTime createdAt
) {
    public static UsuarioResponse from(Usuario u) {
        return new UsuarioResponse(
            u.getId(), u.getUsername(), u.getRoles(), u.isAtivo(), u.getCreatedAt());
    }
}
```

```java
// br.com.erplocacao.dto.response.ResetSenhaResponse
package br.com.erplocacao.dto.response;

public record ResetSenhaResponse(String senhaTemporaria) {}
```

```java
// br.com.erplocacao.dto.request.AlterarSenhaRequest
package br.com.erplocacao.dto.request;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record AlterarSenhaRequest(
        @NotBlank String senhaAtual,
        @NotBlank @Size(min = 6, message = "A nova senha deve ter pelo menos 6 caracteres") String novaSenha,
        @NotBlank String confirmarSenha
) {}
```

### UsuarioService

```java
// br.com.erplocacao.service.UsuarioService
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.Usuario;
import br.com.erplocacao.domain.repository.UsuarioRepository;
import br.com.erplocacao.dto.request.UsuarioRequest;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

import java.security.SecureRandom;
import java.time.LocalDateTime;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class UsuarioService {

    private final UsuarioRepository usuarioRepository;
    private final PasswordEncoder passwordEncoder;

    public Page<Usuario> listar(Pageable pageable) {
        return usuarioRepository.findAll(pageable);
    }

    public Usuario buscarPorId(UUID id) {
        return usuarioRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Usuário não encontrado"));
    }

    public Usuario criar(UsuarioRequest req) {
        if (req.password() == null || req.password().isBlank()) {
            throw new BusinessException("Senha é obrigatória ao criar um usuário");
        }
        if (req.password().length() < 6) {
            throw new BusinessException("Senha deve ter no mínimo 6 caracteres");
        }
        if (usuarioRepository.existsByUsername(req.username())) {
            throw new BusinessException("Username já está em uso");
        }
        Usuario usuario = Usuario.builder()
                .username(req.username())
                .password(passwordEncoder.encode(req.password()))
                .roles(req.roles())
                .ativo(req.ativo())
                .createdAt(LocalDateTime.now())
                .updatedAt(LocalDateTime.now())
                .build();
        return usuarioRepository.save(usuario);
    }

    public Usuario atualizar(UUID id, UsuarioRequest req) {
        Usuario usuario = buscarPorId(id);
        if (usuarioRepository.existsByUsernameAndIdNot(req.username(), id)) {
            throw new BusinessException("Username já está em uso");
        }
        usuario.setUsername(req.username());
        usuario.setRoles(req.roles());
        usuario.setAtivo(req.ativo());
        usuario.setUpdatedAt(LocalDateTime.now());
        if (req.password() != null && !req.password().isBlank()) {
            if (req.password().length() < 6) {
                throw new BusinessException("Senha deve ter no mínimo 6 caracteres");
            }
            usuario.setPassword(passwordEncoder.encode(req.password()));
        }
        return usuarioRepository.save(usuario);
    }

    public void alternarAtivo(UUID id) {
        Usuario usuario = buscarPorId(id);
        usuario.setAtivo(!usuario.isAtivo());
        usuario.setUpdatedAt(LocalDateTime.now());
        usuarioRepository.save(usuario);
    }

    public String resetarSenha(UUID id) {
        Usuario usuario = buscarPorId(id);
        String tempPassword = gerarSenhaTemporaria();
        usuario.setPassword(passwordEncoder.encode(tempPassword));
        usuario.setUpdatedAt(LocalDateTime.now());
        usuarioRepository.save(usuario);
        return tempPassword;
    }

    // Charset sem caracteres ambíguos (0/O, 1/l/I)
    private static final String CHARS = "ABCDEFGHJKLMNPQRSTUVWXYZabcdefghjkmnpqrstuvwxyz23456789";

    private String gerarSenhaTemporaria() {
        SecureRandom rnd = new SecureRandom();
        StringBuilder sb = new StringBuilder(10);
        for (int i = 0; i < 10; i++) {
            sb.append(CHARS.charAt(rnd.nextInt(CHARS.length())));
        }
        return sb.toString();
    }
}
```

### UsuarioController

```java
// br.com.erplocacao.controller.UsuarioController
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.UsuarioRequest;
import br.com.erplocacao.dto.response.ResetSenhaResponse;
import br.com.erplocacao.dto.response.UsuarioResponse;
import br.com.erplocacao.service.UsuarioService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.util.UUID;

@RestController
@RequestMapping("/api/v1/usuarios")
@RequiredArgsConstructor
@PreAuthorize("hasRole('ADMIN')")
public class UsuarioController {

    private final UsuarioService usuarioService;

    @GetMapping
    public Page<UsuarioResponse> listar(Pageable pageable) {
        return usuarioService.listar(pageable).map(UsuarioResponse::from);
    }

    @GetMapping("/{id}")
    public UsuarioResponse buscar(@PathVariable UUID id) {
        return UsuarioResponse.from(usuarioService.buscarPorId(id));
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public UsuarioResponse criar(@Valid @RequestBody UsuarioRequest req) {
        return UsuarioResponse.from(usuarioService.criar(req));
    }

    @PutMapping("/{id}")
    public UsuarioResponse atualizar(@PathVariable UUID id, @Valid @RequestBody UsuarioRequest req) {
        return UsuarioResponse.from(usuarioService.atualizar(id, req));
    }

    @PatchMapping("/{id}/ativo")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void alternarAtivo(@PathVariable UUID id) {
        usuarioService.alternarAtivo(id);
    }

    @PostMapping("/{id}/reset-senha")
    public ResetSenhaResponse resetarSenha(@PathVariable UUID id) {
        return new ResetSenhaResponse(usuarioService.resetarSenha(id));
    }
}
```

### POST /api/v1/auth/change-password — troca de senha pelo próprio usuário

Este endpoint fica em `AuthController` (não em `UsuarioController`). Permite que qualquer usuário autenticado troque sua própria senha, validando a senha atual.

```java
// Trecho do AuthController — apenas o endpoint change-password
@PostMapping("/change-password")
public ResponseEntity<?> alterarSenha(@Valid @RequestBody AlterarSenhaRequest req,
                                       @AuthenticationPrincipal UserDetails principal) {
    if (!req.novaSenha().equals(req.confirmarSenha())) {
        return ResponseEntity.badRequest()
            .body("{\"error\":\"A nova senha e a confirmação não conferem\"}");
    }

    Usuario usuario = usuarioRepository.findByUsername(principal.getUsername())
            .orElseThrow(() -> new RuntimeException("Usuário não encontrado"));

    if (!passwordEncoder.matches(req.senhaAtual(), usuario.getPassword())) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
            .body("{\"error\":\"Senha atual incorreta\"}");
    }

    usuario.setPassword(passwordEncoder.encode(req.novaSenha()));
    usuarioRepository.save(usuario);

    return ResponseEntity.noContent().build();
}
```

---

## Frontend

### UsuariosPage.tsx

```tsx
// src/pages/usuarios/UsuariosPage.tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import {
  Plus, Pencil, PowerOff, Power, KeyRound, Copy, Check,
  ChevronUp, ChevronDown, ChevronsUpDown,
} from 'lucide-react';
import api from '../../services/api';

type RoleKey = 'ADMIN' | 'OPERADOR' | 'FINANCEIRO';

interface Usuario {
  id: string;
  username: string;
  roles: RoleKey[];
  ativo: boolean;
  createdAt: string;
}

const ROLES: RoleKey[] = ['ADMIN', 'OPERADOR', 'FINANCEIRO'];

const ROLE_LABELS: Record<RoleKey, string> = {
  ADMIN: 'Administrador',
  OPERADOR: 'Operador',
  FINANCEIRO: 'Financeiro',
};

const ROLE_COLORS: Record<RoleKey, string> = {
  ADMIN: 'bg-purple-50 text-purple-700',
  OPERADOR: 'bg-blue-50 text-blue-700',
  FINANCEIRO: 'bg-emerald-50 text-emerald-700',
};

const schema = z.object({
  username: z.string().min(3, 'Mínimo 3 caracteres').max(50),
  password: z
    .string()
    .refine(v => !v || v.length >= 6, 'Mínimo 6 caracteres')
    .optional()
    .or(z.literal('')),
  roles: z.array(z.enum(['ADMIN', 'OPERADOR', 'FINANCEIRO'])).min(1, 'Selecione ao menos um perfil'),
  ativo: z.boolean(),
});

type FormData = z.infer<typeof schema>;
type SortDir = 'asc' | 'desc';

function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc'
    ? <ChevronUp size={12} className="text-blue-600" />
    : <ChevronDown size={12} className="text-blue-600" />;
}

export default function UsuariosPage() {
  const [modalOpen, setModalOpen] = useState(false);
  const [editing, setEditing] = useState<Usuario | null>(null);
  const [apiError, setApiError] = useState<string | null>(null);
  const [resetModal, setResetModal] = useState<{ username: string; senha: string } | null>(null);
  const [copied, setCopied] = useState(false);
  const [sortKey, setSortKey] = useState('username');
  const [sortDir, setSortDir] = useState<SortDir>('asc');
  const qc = useQueryClient();

  const { data, isLoading } = useQuery<{ content: Usuario[] }>({
    queryKey: ['usuarios'],
    queryFn: () => api.get('/api/v1/usuarios?size=50&sort=username').then(r => r.data),
  });

  const { register, handleSubmit, reset, formState: { errors } } = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: { ativo: true, roles: [] },
  });

  function extractApiError(err: unknown): string {
    const e = err as { response?: { data?: { detail?: string; title?: string } } };
    return e?.response?.data?.detail ?? e?.response?.data?.title ?? 'Erro ao salvar usuário';
  }

  const criar = useMutation({
    mutationFn: (d: FormData) => api.post('/api/v1/usuarios', d),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['usuarios'] }); closeModal(); },
    onError: (err) => setApiError(extractApiError(err)),
  });

  const atualizar = useMutation({
    mutationFn: ({ id, d }: { id: string; d: FormData }) => api.put(`/api/v1/usuarios/${id}`, d),
    onSuccess: () => { qc.invalidateQueries({ queryKey: ['usuarios'] }); closeModal(); },
    onError: (err) => setApiError(extractApiError(err)),
  });

  const toggleAtivo = useMutation({
    mutationFn: (id: string) => api.patch(`/api/v1/usuarios/${id}/ativo`),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['usuarios'] }),
  });

  const resetSenha = useMutation({
    mutationFn: (u: Usuario) =>
      api.post<{ senhaTemporaria: string }>(`/api/v1/usuarios/${u.id}/reset-senha`).then(r => ({
        username: u.username,
        senha: r.data.senhaTemporaria,
      })),
    onSuccess: (data) => { setCopied(false); setResetModal(data); },
  });

  function openCreate() {
    setEditing(null);
    setApiError(null);
    reset({ username: '', password: '', roles: ['OPERADOR'], ativo: true });
    setModalOpen(true);
  }

  function openEdit(u: Usuario) {
    setEditing(u);
    setApiError(null);
    reset({ username: u.username, password: '', roles: u.roles, ativo: u.ativo });
    setModalOpen(true);
  }

  function closeModal() {
    setModalOpen(false);
    setEditing(null);
    setApiError(null);
  }

  function onSubmit(d: FormData) {
    if (editing) atualizar.mutate({ id: editing.id, d });
    else criar.mutate(d);
  }

  function copiarSenha(senha: string) {
    navigator.clipboard.writeText(senha).then(() => {
      setCopied(true);
      setTimeout(() => setCopied(false), 2000);
    });
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  const usuarios = data?.content ?? [];

  const sorted = useMemo(() => {
    return [...usuarios].sort((a, b) => {
      const k = sortKey as keyof Usuario;
      const av = String(a[k] ?? '');
      const bv = String(b[k] ?? '');
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [usuarios, sortKey, sortDir]);

  const thL = (key: string, label: string) => (
    <th
      className="px-4 py-3 text-left cursor-pointer select-none hover:bg-slate-50"
      onClick={() => toggleSort(key)}
    >
      <span className="flex items-center gap-1">
        {label}
        <SortIcon col={key} sortKey={sortKey} dir={sortDir} />
      </span>
    </th>
  );

  return (
    <div className="space-y-6">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-gray-900">Usuários do Sistema</h1>
          <p className="text-slate-500 text-sm mt-1">Gerencie os acessos ao ERP</p>
        </div>
        <button
          onClick={openCreate}
          className="flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg text-sm font-medium transition-colors"
        >
          <Plus size={16} /> Novo Usuário
        </button>
      </div>

      <div className="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
        {isLoading ? (
          <div className="flex justify-center py-16">
            <div className="w-8 h-8 border-2 border-blue-500 border-t-transparent rounded-full animate-spin" />
          </div>
        ) : (
          <div className="overflow-x-auto">
            <table className="w-full text-sm">
              <thead>
                <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wider">
                  {thL('username', 'Username')}
                  <th className="px-4 py-3 text-left">Perfis</th>
                  {thL('ativo', 'Status')}
                  {thL('createdAt', 'Criado em')}
                  <th className="px-4 py-3 text-right">Ações</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-slate-100">
                {sorted.map(u => (
                  <tr key={u.id} className="hover:bg-slate-50">
                    <td className="px-4 py-3 font-mono font-semibold text-gray-900">{u.username}</td>
                    <td className="px-4 py-3">
                      <div className="flex flex-wrap gap-1">
                        {u.roles.map(r => (
                          <span key={r} className={`text-xs font-medium px-2 py-0.5 rounded-full ${ROLE_COLORS[r]}`}>
                            {ROLE_LABELS[r]}
                          </span>
                        ))}
                      </div>
                    </td>
                    <td className="px-4 py-3">
                      <span className={`text-xs font-medium px-2 py-1 rounded-full ${
                        u.ativo ? 'bg-emerald-50 text-emerald-700' : 'bg-slate-100 text-slate-500'
                      }`}>
                        {u.ativo ? 'Ativo' : 'Inativo'}
                      </span>
                    </td>
                    <td className="px-4 py-3 text-slate-500 text-xs">
                      {u.createdAt ? new Date(u.createdAt).toLocaleDateString('pt-BR') : '—'}
                    </td>
                    <td className="px-4 py-3">
                      <div className="flex items-center justify-end gap-2">
                        <button
                          onClick={() => openEdit(u)}
                          className="p-1.5 text-slate-500 hover:text-gray-900 hover:bg-gray-100 rounded-lg transition-colors"
                          title="Editar"
                        >
                          <Pencil size={15} />
                        </button>
                        <button
                          onClick={() => resetSenha.mutate(u)}
                          disabled={resetSenha.isPending}
                          className="p-1.5 text-slate-500 hover:text-amber-600 hover:bg-amber-50 rounded-lg transition-colors disabled:opacity-40"
                          title="Redefinir senha"
                        >
                          <KeyRound size={15} />
                        </button>
                        <button
                          onClick={() => toggleAtivo.mutate(u.id)}
                          className={`p-1.5 rounded-lg transition-colors ${
                            u.ativo
                              ? 'text-red-600 hover:text-red-600 hover:bg-red-50'
                              : 'text-emerald-600 hover:text-emerald-700 hover:bg-emerald-50'
                          }`}
                          title={u.ativo ? 'Desativar' : 'Ativar'}
                        >
                          {u.ativo ? <PowerOff size={15} /> : <Power size={15} />}
                        </button>
                      </div>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}
      </div>

      {/* Modal reset de senha */}
      {resetModal && (
        <div className="fixed inset-0 bg-black/40 flex items-center justify-center z-50 p-4">
          <div className="bg-white border border-slate-200 rounded-xl shadow-2xl w-full max-w-sm">
            <div className="px-6 py-4 border-b border-slate-200 flex items-center gap-2">
              <KeyRound size={18} className="text-amber-500" />
              <h2 className="text-gray-900 font-semibold">Senha Redefinida</h2>
            </div>
            <div className="p-6 space-y-4">
              <p className="text-sm text-slate-600">
                A senha de{' '}
                <span className="font-semibold text-gray-900 font-mono">{resetModal.username}</span>{' '}
                foi redefinida. Repasse a senha temporária abaixo ao usuário.
              </p>
              <div className="flex items-center gap-2 bg-amber-50 border border-amber-200 rounded-lg px-4 py-3">
                <span className="flex-1 font-mono text-lg font-bold text-amber-800 tracking-widest select-all">
                  {resetModal.senha}
                </span>
                <button
                  onClick={() => copiarSenha(resetModal.senha)}
                  className="p-1.5 text-amber-600 hover:text-amber-700 hover:bg-amber-100 rounded-lg transition-colors"
                  title="Copiar senha"
                >
                  {copied ? <Check size={16} className="text-emerald-600" /> : <Copy size={16} />}
                </button>
              </div>
              <p className="text-xs text-slate-400">O usuário deverá trocar a senha após o próximo login.</p>
            </div>
            <div className="px-6 py-4 border-t border-slate-200">
              <button
                onClick={() => setResetModal(null)}
                className="w-full px-4 py-2 text-sm bg-slate-100 hover:bg-slate-200 text-gray-700 rounded-lg transition-colors font-medium"
              >
                Fechar
              </button>
            </div>
          </div>
        </div>
      )}

      {/* Modal criar/editar usuário */}
      {modalOpen && (
        <div className="fixed inset-0 bg-black/60 flex items-center justify-center z-50 p-4">
          <div className="bg-white border border-slate-200 rounded-xl shadow-sm w-full max-w-md">
            <div className="px-6 py-4 border-b border-slate-200">
              <h2 className="text-gray-900 font-semibold">
                {editing ? 'Editar Usuário' : 'Novo Usuário'}
              </h2>
            </div>
            <form onSubmit={handleSubmit(onSubmit)} className="p-6 space-y-4">
              <div>
                <label className="block text-sm text-gray-600 mb-1">Username</label>
                <input
                  {...register('username')}
                  className="w-full bg-white border border-gray-300 rounded-lg px-3 py-2 text-gray-900 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                />
                {errors.username && (
                  <p className="text-red-600 text-xs mt-1">{errors.username.message}</p>
                )}
              </div>

              <div>
                <label className="block text-sm text-gray-600 mb-1">
                  Senha{' '}
                  {editing && (
                    <span className="text-slate-500">(deixe em branco para não alterar)</span>
                  )}
                </label>
                <input
                  {...register('password')}
                  type="password"
                  className="w-full bg-white border border-gray-300 rounded-lg px-3 py-2 text-gray-900 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
                />
                {errors.password && (
                  <p className="text-red-600 text-xs mt-1">{errors.password.message}</p>
                )}
              </div>

              <div>
                <label className="block text-sm text-gray-600 mb-2">Perfis de acesso</label>
                <div className="space-y-2">
                  {ROLES.map(r => (
                    <label key={r} className="flex items-center gap-3 cursor-pointer group">
                      <input
                        type="checkbox"
                        value={r}
                        {...register('roles')}
                        className="w-4 h-4 rounded border-gray-300 bg-white text-blue-500 focus:ring-blue-500"
                      />
                      <span className={`text-xs font-medium px-2 py-0.5 rounded-full ${ROLE_COLORS[r]}`}>
                        {ROLE_LABELS[r]}
                      </span>
                    </label>
                  ))}
                </div>
                {errors.roles && (
                  <p className="text-red-600 text-xs mt-1">{errors.roles.message}</p>
                )}
              </div>

              <div className="flex items-center gap-3">
                <input
                  {...register('ativo')}
                  type="checkbox"
                  id="ativo"
                  className="w-4 h-4 rounded border-gray-300 bg-white text-blue-500 focus:ring-blue-500"
                />
                <label htmlFor="ativo" className="text-sm text-gray-600">Usuário ativo</label>
              </div>

              {apiError && (
                <div className="bg-red-50 border border-red-200 rounded-lg px-3 py-2 text-red-600 text-sm">
                  {apiError}
                </div>
              )}

              <div className="flex gap-3 pt-2">
                <button
                  type="button"
                  onClick={closeModal}
                  className="flex-1 px-4 py-2 text-sm text-gray-600 hover:text-gray-900 border border-gray-300 hover:border-slate-500 rounded-lg transition-colors"
                >
                  Cancelar
                </button>
                <button
                  type="submit"
                  disabled={criar.isPending || atualizar.isPending}
                  className="flex-1 px-4 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-lg transition-colors disabled:opacity-50"
                >
                  {criar.isPending || atualizar.isPending ? 'Salvando...' : 'Salvar'}
                </button>
              </div>
            </form>
          </div>
        </div>
      )}
    </div>
  );
}
```

### AlterarSenhaModal.tsx (no header de todas as páginas)

```tsx
// src/components/layout/AlterarSenhaModal.tsx
import { useState } from 'react';
import { X, Eye, EyeOff } from 'lucide-react';
import api from '../../services/api';

interface Props {
  onClose: () => void;
}

export default function AlterarSenhaModal({ onClose }: Props) {
  const [form, setForm] = useState({ senhaAtual: '', novaSenha: '', confirmarSenha: '' });
  const [showSenhaAtual, setShowSenhaAtual] = useState(false);
  const [showNovaSenha, setShowNovaSenha] = useState(false);
  const [loading, setLoading] = useState(false);
  const [erro, setErro] = useState('');
  const [sucesso, setSucesso] = useState(false);

  const set = (field: string) => (e: React.ChangeEvent<HTMLInputElement>) =>
    setForm(f => ({ ...f, [field]: e.target.value }));

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setErro('');

    if (form.novaSenha !== form.confirmarSenha) {
      setErro('A nova senha e a confirmação não conferem.');
      return;
    }
    if (form.novaSenha.length < 6) {
      setErro('A nova senha deve ter pelo menos 6 caracteres.');
      return;
    }

    setLoading(true);
    try {
      await api.post('/api/v1/auth/change-password', {
        senhaAtual: form.senhaAtual,
        novaSenha: form.novaSenha,
        confirmarSenha: form.confirmarSenha,
      });
      setSucesso(true);
      setTimeout(onClose, 1500);
    } catch (err: any) {
      const msg = err.response?.data?.error;
      setErro(msg ?? 'Erro ao alterar a senha. Tente novamente.');
    } finally {
      setLoading(false);
    }
  }

  return (
    <div
      className="fixed inset-0 z-50 flex items-center justify-center bg-black/40"
      role="dialog"
      aria-modal="true"
      aria-labelledby="alterar-senha-title"
      onMouseDown={(e) => { if (e.target === e.currentTarget) onClose(); }}
    >
      <div className="bg-white rounded-xl shadow-lg w-full max-w-sm mx-4 p-6">
        <div className="flex items-center justify-between mb-5">
          <h2 id="alterar-senha-title" className="text-base font-semibold text-slate-800">
            Alterar senha
          </h2>
          <button
            onClick={onClose}
            className="text-slate-400 hover:text-slate-600 transition-colors"
            aria-label="Fechar"
          >
            <X size={18} />
          </button>
        </div>

        {sucesso ? (
          <p className="text-center text-green-600 font-medium py-4">Senha alterada com sucesso!</p>
        ) : (
          <form onSubmit={handleSubmit} className="space-y-4">
            <div>
              <label className="block text-sm font-medium text-slate-700 mb-1">Senha atual</label>
              <div className="relative">
                <input
                  type={showSenhaAtual ? 'text' : 'password'}
                  value={form.senhaAtual}
                  onChange={set('senhaAtual')}
                  required
                  autoFocus
                  className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm pr-10 focus:outline-none focus:ring-2 focus:ring-blue-500"
                />
                <button
                  type="button"
                  onClick={() => setShowSenhaAtual(v => !v)}
                  className="absolute right-2 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600"
                  tabIndex={-1}
                  aria-label={showSenhaAtual ? 'Ocultar senha' : 'Mostrar senha'}
                >
                  {showSenhaAtual ? <EyeOff size={16} /> : <Eye size={16} />}
                </button>
              </div>
            </div>

            <div>
              <label className="block text-sm font-medium text-slate-700 mb-1">Nova senha</label>
              <div className="relative">
                <input
                  type={showNovaSenha ? 'text' : 'password'}
                  value={form.novaSenha}
                  onChange={set('novaSenha')}
                  required
                  minLength={6}
                  className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm pr-10 focus:outline-none focus:ring-2 focus:ring-blue-500"
                />
                <button
                  type="button"
                  onClick={() => setShowNovaSenha(v => !v)}
                  className="absolute right-2 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600"
                  tabIndex={-1}
                  aria-label={showNovaSenha ? 'Ocultar senha' : 'Mostrar senha'}
                >
                  {showNovaSenha ? <EyeOff size={16} /> : <Eye size={16} />}
                </button>
              </div>
            </div>

            <div>
              <label className="block text-sm font-medium text-slate-700 mb-1">
                Confirmar nova senha
              </label>
              <input
                type="password"
                value={form.confirmarSenha}
                onChange={set('confirmarSenha')}
                required
                className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
              />
            </div>

            {erro && (
              <p className="text-sm text-red-600" role="alert">{erro}</p>
            )}

            <div className="flex gap-3 pt-1">
              <button
                type="button"
                onClick={onClose}
                className="flex-1 px-4 py-2 text-sm border border-slate-300 rounded-lg text-slate-600 hover:bg-slate-50 transition-colors"
              >
                Cancelar
              </button>
              <button
                type="submit"
                disabled={loading}
                className="flex-1 px-4 py-2 text-sm bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:opacity-60 transition-colors"
              >
                {loading ? 'Salvando...' : 'Alterar senha'}
              </button>
            </div>
          </form>
        )}
      </div>
    </div>
  );
}
```

O modal é aberto pelo header em `Layout.tsx`:

```tsx
// Trecho do Layout.tsx
const [showAlterarSenha, setShowAlterarSenha] = useState(false);

// No header:
<button
  onClick={() => setShowAlterarSenha(true)}
  className="flex items-center gap-2 text-sm text-slate-500 hover:text-blue-600 transition-colors"
>
  <KeyRound size={16} />
  Alterar senha
</button>

// Ao final do JSX:
{showAlterarSenha && (
  <AlterarSenhaModal onClose={() => setShowAlterarSenha(false)} />
)}
```

---

## Arquivos a criar

- `backend/src/main/java/br/com/erplocacao/domain/enums/Role.java`
- `backend/src/main/java/br/com/erplocacao/domain/entity/Usuario.java`
- `backend/src/main/java/br/com/erplocacao/domain/repository/UsuarioRepository.java`
- `backend/src/main/java/br/com/erplocacao/dto/request/UsuarioRequest.java`
- `backend/src/main/java/br/com/erplocacao/dto/request/AlterarSenhaRequest.java`
- `backend/src/main/java/br/com/erplocacao/dto/response/UsuarioResponse.java`
- `backend/src/main/java/br/com/erplocacao/dto/response/ResetSenhaResponse.java`
- `backend/src/main/java/br/com/erplocacao/service/UsuarioService.java`
- `backend/src/main/java/br/com/erplocacao/controller/UsuarioController.java`
- `backend/src/main/java/br/com/erplocacao/controller/AuthController.java` (endpoint `/change-password`)
- `frontend/src/pages/usuarios/UsuariosPage.tsx`
- `frontend/src/components/layout/AlterarSenhaModal.tsx`
