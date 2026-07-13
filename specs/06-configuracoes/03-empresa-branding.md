# Configuração da Empresa e Branding

Módulo de identidade visual do ERP. Permite ao ADMIN configurar nome, subtítulo e logo da empresa. O GET é público (sem autenticação) para carregar branding antes do login. O frontend sincroniza `document.title` e `favicon` dinamicamente via componente `BrandingSync`.

---

## Backend

### Entidade ConfiguracaoEmpresa

```java
// br.com.erplocacao.domain.entity.ConfiguracaoEmpresa
package br.com.erplocacao.domain.entity;

import jakarta.persistence.*;
import lombok.*;

@Entity
@Table(name = "configuracao_empresa")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class ConfiguracaoEmpresa {

    @Id
    private Long id;

    @Column(name = "nome_empresa", nullable = false, length = 100)
    private String nomeEmpresa;

    @Column(nullable = false, length = 100)
    private String subtitulo;

    /**
     * Logo armazenada como Data URL Base64 (ex: data:image/png;base64,...).
     * Nullable — sem logo, o sidebar exibe as iniciais do nome da empresa.
     * Limite recomendado: 500 KB na UI (o banco aceita TEXT ilimitado).
     */
    @Column(name = "logo_url", columnDefinition = "TEXT")
    private String logoUrl;
}
```

### ConfiguracaoEmpresaRepository

```java
// br.com.erplocacao.domain.repository.ConfiguracaoEmpresaRepository
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.ConfiguracaoEmpresa;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ConfiguracaoEmpresaRepository extends JpaRepository<ConfiguracaoEmpresa, Long> {
    // Sempre usa findById(1L) — registro único (singleton pattern)
}
```

### DTOs

```java
// br.com.erplocacao.dto.request.EmpresaConfigRequest
package br.com.erplocacao.dto.request;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record EmpresaConfigRequest(
        @NotBlank @Size(max = 100) String nomeEmpresa,
        @NotBlank @Size(max = 100) String subtitulo,
        String logoUrl   // nullable — string vazia ou null remove a logo
) {}
```

```java
// br.com.erplocacao.dto.response.EmpresaConfigResponse
package br.com.erplocacao.dto.response;

public record EmpresaConfigResponse(String nomeEmpresa, String subtitulo, String logoUrl) {}
```

### ConfiguracaoEmpresaService

```java
// br.com.erplocacao.service.ConfiguracaoEmpresaService
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.ConfiguracaoEmpresa;
import br.com.erplocacao.domain.repository.ConfiguracaoEmpresaRepository;
import br.com.erplocacao.dto.request.EmpresaConfigRequest;
import br.com.erplocacao.dto.response.EmpresaConfigResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class ConfiguracaoEmpresaService {

    /**
     * Fallback retornado quando não existe nenhum registro no banco.
     * Logo null — sidebar exibe iniciais.
     */
    private static final EmpresaConfigResponse DEFAULT =
            new EmpresaConfigResponse("ERP Locação", "Máquinas Pesadas", null);

    private final ConfiguracaoEmpresaRepository repository;

    public EmpresaConfigResponse getConfig() {
        return repository.findById(1L)
                .map(c -> new EmpresaConfigResponse(c.getNomeEmpresa(), c.getSubtitulo(), c.getLogoUrl()))
                .orElse(DEFAULT);
    }

    @Transactional
    public EmpresaConfigResponse atualizar(EmpresaConfigRequest req) {
        ConfiguracaoEmpresa config = repository.findById(1L)
                .orElseGet(() -> new ConfiguracaoEmpresa(1L, "ERP Locação", "Máquinas Pesadas", null));
        config.setNomeEmpresa(req.nomeEmpresa());
        config.setSubtitulo(req.subtitulo());
        // String vazia equivale a null — remove logo
        config.setLogoUrl(req.logoUrl() != null && req.logoUrl().isBlank() ? null : req.logoUrl());
        repository.save(config);
        return new EmpresaConfigResponse(config.getNomeEmpresa(), config.getSubtitulo(), config.getLogoUrl());
    }
}
```

### ConfiguracaoController

```java
// br.com.erplocacao.controller.ConfiguracaoController
package br.com.erplocacao.controller;

import br.com.erplocacao.dto.request.EmpresaConfigRequest;
import br.com.erplocacao.dto.response.EmpresaConfigResponse;
import br.com.erplocacao.service.ConfiguracaoEmpresaService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

/**
 * GET /api/v1/config/empresa — público (permitAll no SecurityConfig).
 *   Carregado antes do login para exibir nome/logo na tela de login.
 *   Também usado pelo BrandingSync em App.tsx.
 *
 * PUT /api/v1/config/empresa — requer ADMIN.
 *   @PreAuthorize funciona mesmo com permitAll porque o JwtAuthFilter
 *   já populou o SecurityContext quando há token válido na requisição.
 */
@RestController
@RequestMapping("/api/v1/config")
@RequiredArgsConstructor
public class ConfiguracaoController {

    private final ConfiguracaoEmpresaService service;

    @GetMapping("/empresa")
    public EmpresaConfigResponse getEmpresa() {
        return service.getConfig();
    }

    @PutMapping("/empresa")
    @PreAuthorize("hasRole('ADMIN')")
    public EmpresaConfigResponse atualizarEmpresa(@Valid @RequestBody EmpresaConfigRequest req) {
        return service.atualizar(req);
    }
}
```

**Configuração no SecurityConfig** — o prefixo `/api/v1/config` deve ser adicionado como `permitAll`:

```java
.requestMatchers("/api/v1/config/**").permitAll()
```

---

## Seed V52 — Configuração inicial da empresa

```sql
-- V52__seed_configuracao_empresa.sql
-- Logo padrão: ícone SVG de casa/edifício em Base64 (34x34px, fundo azul)
INSERT INTO configuracao_empresa (id, nome_empresa, subtitulo, logo_url)
VALUES (1, 'ERP Locação', 'Máquinas Pesadas',
'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAzNCAzNCI+CiAgPHJlY3Qgd2lkdGg9IjM0IiBoZWlnaHQ9IjM0IiByeD0iOCIgZmlsbD0iIzNiODJmNiIvPgogIDxyZWN0IHg9IjkiIHk9IjEwIiB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHJ4PSIxIiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjEuOCIvPgogIDxwYXRoIGQ9Ik03IDExIEwxNyA0IEwyNyAxMSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIxLjgiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz4KICA8cmVjdCB4PSIxNCIgeT0iMTkiIHdpZHRoPSI2IiBoZWlnaHQ9IjciIHJ4PSIwLjUiIGZpbGw9IndoaXRlIiBvcGFjaXR5PSIwLjkiLz4KICA8cmVjdCB4PSIxMCIgeT0iMTMiIHdpZHRoPSI0IiBoZWlnaHQ9IjMiIHJ4PSIwLjUiIGZpbGw9IndoaXRlIiBvcGFjaXR5PSIwLjc1Ii8+CiAgPHJlY3QgeD0iMjAiIHk9IjEzIiB3aWR0aD0iNCIgaGVpZ2h0PSIzIiByeD0iMC41IiBmaWxsPSJ3aGl0ZSIgb3BhY2l0eT0iMC43NSIvPgo8L3N2Zz4K');
```

---

## Frontend

### EmpresaPage.tsx

```tsx
// src/pages/empresa/EmpresaPage.tsx
import { useState, useEffect, useRef } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { Building2, Save, Upload, X } from 'lucide-react';
import api from '../../services/api';

interface EmpresaConfig {
  nomeEmpresa: string;
  subtitulo: string;
  logoUrl: string | null;
}

const MAX_SIZE_BYTES = 500 * 1024; // 500 KB

export default function EmpresaPage() {
  const qc = useQueryClient();
  const inputRef = useRef<HTMLInputElement>(null);

  const { data, isLoading } = useQuery<EmpresaConfig>({
    queryKey: ['config-empresa'],
    queryFn: () => api.get('/api/v1/config/empresa').then(r => r.data),
  });

  const [nome, setNome] = useState('');
  const [subtitulo, setSubtitulo] = useState('');
  const [logoUrl, setLogoUrl] = useState('');
  const [fileError, setFileError] = useState('');

  useEffect(() => {
    if (data) {
      setNome(data.nomeEmpresa);
      setSubtitulo(data.subtitulo);
      setLogoUrl(data.logoUrl ?? '');
    }
  }, [data]);

  function handleFile(file: File) {
    setFileError('');
    if (file.size > MAX_SIZE_BYTES) {
      setFileError('Imagem muito grande. Máximo 500 KB.');
      return;
    }
    if (!file.type.startsWith('image/')) {
      setFileError('Selecione um arquivo de imagem (PNG, JPG, SVG...).');
      return;
    }
    // Converte para Data URL Base64 usando FileReader
    const reader = new FileReader();
    reader.onload = e => setLogoUrl(e.target?.result as string);
    reader.readAsDataURL(file);
  }

  function handleDrop(e: React.DragEvent) {
    e.preventDefault();
    const file = e.dataTransfer.files[0];
    if (file) handleFile(file);
  }

  function removerLogo() {
    setLogoUrl('');
    setFileError('');
    if (inputRef.current) inputRef.current.value = '';
  }

  const mutation = useMutation({
    mutationFn: (payload: { nomeEmpresa: string; subtitulo: string; logoUrl: string }) =>
      api.put('/api/v1/config/empresa', payload).then(r => r.data),
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: ['config-empresa'] });
    },
  });

  function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    if (fileError) return;
    mutation.mutate({ nomeEmpresa: nome, subtitulo, logoUrl });
  }

  if (isLoading) {
    return (
      <div className="flex items-center justify-center h-64 text-slate-400">
        Carregando...
      </div>
    );
  }

  return (
    <div className="p-6 max-w-2xl mx-auto space-y-6">
      <div className="flex items-center gap-3">
        <Building2 size={22} className="text-blue-600" />
        <h1 className="text-xl font-bold text-slate-800">Configurações da Empresa</h1>
      </div>

      <form onSubmit={handleSubmit} className="bg-white rounded-xl border border-slate-200 shadow-sm p-6 space-y-5">

        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500 font-medium">Nome da Empresa</label>
          <input
            value={nome}
            onChange={e => setNome(e.target.value)}
            required
            maxLength={100}
            className="border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        <div className="flex flex-col gap-1">
          <label className="text-xs text-slate-500 font-medium">Subtítulo</label>
          <input
            value={subtitulo}
            onChange={e => setSubtitulo(e.target.value)}
            required
            maxLength={100}
            className="border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
        </div>

        {/* Upload de logo */}
        <div className="flex flex-col gap-2">
          <label className="text-xs text-slate-500 font-medium">Logo da Empresa</label>

          {logoUrl ? (
            <div className="flex items-center gap-4">
              <div className="w-20 h-20 rounded-xl border border-slate-200 bg-slate-50 overflow-hidden flex items-center justify-center">
                <img src={logoUrl} alt="Logo" className="w-full h-full object-contain" />
              </div>
              <div className="flex flex-col gap-2">
                <button
                  type="button"
                  onClick={() => inputRef.current?.click()}
                  className="flex items-center gap-2 text-sm text-blue-600 hover:text-blue-500 font-medium"
                >
                  <Upload size={14} /> Trocar imagem
                </button>
                <button
                  type="button"
                  onClick={removerLogo}
                  className="flex items-center gap-2 text-sm text-red-500 hover:text-red-400 font-medium"
                >
                  <X size={14} /> Remover logo
                </button>
              </div>
            </div>
          ) : (
            <div
              onClick={() => inputRef.current?.click()}
              onDrop={handleDrop}
              onDragOver={e => e.preventDefault()}
              className="border-2 border-dashed border-slate-300 rounded-xl p-8 flex flex-col items-center gap-2 cursor-pointer hover:border-blue-400 hover:bg-blue-50 transition-colors"
            >
              <Upload size={24} className="text-slate-400" />
              <span className="text-sm text-slate-500">Clique ou arraste uma imagem</span>
              <span className="text-xs text-slate-400">PNG, JPG, SVG — máx. 500 KB</span>
            </div>
          )}

          <input
            ref={inputRef}
            type="file"
            accept="image/*"
            className="hidden"
            onChange={e => { if (e.target.files?.[0]) handleFile(e.target.files[0]); }}
          />

          {fileError && <p className="text-xs text-red-500">{fileError}</p>}
          {!logoUrl && !fileError && (
            <p className="text-xs text-slate-400">Sem logo, o sidebar exibe as iniciais do nome.</p>
          )}
        </div>

        <div className="flex items-center gap-3 pt-2">
          <button
            type="submit"
            disabled={mutation.isPending || !!fileError}
            className="flex items-center gap-2 bg-blue-600 hover:bg-blue-500 disabled:opacity-60 text-white text-sm font-medium px-4 py-2 rounded-lg transition-colors"
          >
            <Save size={15} />
            {mutation.isPending ? 'Salvando...' : 'Salvar'}
          </button>

          {mutation.isSuccess && (
            <span className="text-sm text-green-600 font-medium">Salvo com sucesso!</span>
          )}
          {mutation.isError && (
            <span className="text-sm text-red-600 font-medium">Erro ao salvar.</span>
          )}
        </div>
      </form>
    </div>
  );
}
```

### BrandingSync — componente em App.tsx

O `BrandingSync` é um componente sem DOM próprio (`return null`) que sincroniza `document.title` e o `<link id="favicon">` do `index.html` com os dados do banco. É montado fora do `AuthProvider` para funcionar inclusive na tela de login.

```tsx
// Trecho de src/App.tsx

function BrandingSync() {
  const { data } = useQuery<{ nomeEmpresa: string; logoUrl: string | null }>({
    queryKey: ['config-empresa'],
    queryFn: () => api.get('/api/v1/config/empresa').then(r => r.data),
    // staleTime herdado do QueryClient global (30s)
  });

  useEffect(() => {
    if (!data) return;
    // Atualiza o título da aba do browser
    document.title = data.nomeEmpresa;
    // Atualiza o favicon se houver logo (Data URL Base64)
    if (data.logoUrl) {
      const link = document.getElementById('favicon') as HTMLLinkElement | null;
      if (link) link.href = data.logoUrl;
    }
  }, [data]);

  return null;
}

// No App:
export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <BrandingSync />   {/* fora do AuthProvider — roda antes do login */}
      <AuthProvider>
        <BrowserRouter>
          {/* rotas... */}
        </BrowserRouter>
      </AuthProvider>
    </QueryClientProvider>
  );
}
```

**index.html** — o favicon precisa de `id="favicon"` para que `BrandingSync` possa atualizá-lo:

```html
<head>
  <link id="favicon" rel="icon" type="image/svg+xml" href="/vite.svg" />
  <title>ERP Locação</title>
</head>
```

### Rota protegida por AdminGuard

```tsx
// src/App.tsx — trecho de rotas
function AdminGuard({ children }: { children: ReactNode }) {
  const { hasRole } = useAuth();
  return hasRole('ADMIN') ? <>{children}</> : <Navigate to="/" replace />;
}

// Rota:
<Route path="/empresa" element={
  <AdminGuard><EmpresaPage /></AdminGuard>
} />
```

---

## Fluxo de upload de logo

1. Usuário clica na área de drop ou arrasta arquivo
2. `handleFile(file)` verifica tamanho (max 500 KB) e tipo (`image/*`)
3. `FileReader.readAsDataURL(file)` converte para Base64
4. Estado `logoUrl` recebe a Data URL (ex: `data:image/png;base64,iVBORw0K...`)
5. Ao salvar, a Data URL é enviada via `PUT /api/v1/config/empresa` no campo `logoUrl`
6. Backend persiste a string TEXT no banco sem processamento adicional
7. `BrandingSync` busca novamente e atualiza `document.title` + favicon

---

## Arquivos a criar

- `backend/src/main/java/br/com/erplocacao/domain/entity/ConfiguracaoEmpresa.java`
- `backend/src/main/java/br/com/erplocacao/domain/repository/ConfiguracaoEmpresaRepository.java`
- `backend/src/main/java/br/com/erplocacao/dto/request/EmpresaConfigRequest.java`
- `backend/src/main/java/br/com/erplocacao/dto/response/EmpresaConfigResponse.java`
- `backend/src/main/java/br/com/erplocacao/service/ConfiguracaoEmpresaService.java`
- `backend/src/main/java/br/com/erplocacao/controller/ConfiguracaoController.java`
- `backend/src/main/resources/db/seed/common/V52__seed_configuracao_empresa.sql`
- `frontend/src/pages/empresa/EmpresaPage.tsx`
- `frontend/src/App.tsx` (adicionar BrandingSync e rota /empresa)
- `frontend/index.html` (adicionar id="favicon" no link do favicon)
