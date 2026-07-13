# Padrões de Segurança — ERP Locação

Descreve toda a camada de segurança: JWT em cookies HttpOnly, filtros Spring Security, roles,
permissões por módulo, AuthContext React e guards de rota/módulo no frontend.

---

## Role enum

```java
package br.com.erplocacao.domain.enums;

public enum Role {
    ADMIN, OPERADOR, FINANCEIRO;
}
```

- `ADMIN`: acesso total, gerencia usuários, cargos, permissões e empresa.
- `OPERADOR`: acesso operacional (logs, ponto, fretes, ordens de serviço).
- `FINANCEIRO`: acesso ao módulo financeiro e relatórios.

---

## Entidade Usuario (implementa UserDetails)

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.Role;
import jakarta.persistence.*;
import lombok.*;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.time.LocalDateTime;
import java.util.*;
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

**Observação:** `Usuario` NÃO estende `BaseEntity` pois tem seu próprio `@Id` e gerencia
`createdAt`/`updatedAt` manualmente (por ser `UserDetails`).

---

## JwtService

```java
package br.com.erplocacao.security;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Service;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.function.Function;

@Service
public class JwtService {

    @Value("${jwt.secret}")
    private String secret;

    @PostConstruct
    void validateSecret() {
        if (secret == null || secret.length() < 32) {
            throw new IllegalStateException(
                "JWT_SECRET deve ter pelo menos 32 caracteres. " +
                "Defina a variável de ambiente JWT_SECRET antes de iniciar a aplicação."
            );
        }
    }

    @Value("${jwt.expiration}")
    private long expiration;

    @Value("${jwt.refresh-expiration}")
    private long refreshExpiration;

    public String generateToken(UserDetails userDetails) {
        Map<String, Object> claims = new HashMap<>();
        List<String> roles = userDetails.getAuthorities().stream()
                .map(a -> a.getAuthority().replace("ROLE_", ""))
                .toList();
        claims.put("roles", roles);
        return buildToken(claims, userDetails, expiration);
    }

    public String generateRefreshToken(UserDetails userDetails) {
        return buildToken(new HashMap<>(), userDetails, refreshExpiration);
    }

    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
    }

    private String buildToken(Map<String, Object> extraClaims, UserDetails userDetails,
                               long expMs) {
        return Jwts.builder()
                .claims(extraClaims)
                .subject(userDetails.getUsername())
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + expMs))
                .signWith(getSigningKey())
                .compact();
    }

    private boolean isTokenExpired(String token) {
        return extractExpiration(token).before(new Date());
    }

    private Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    private <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        return claimsResolver.apply(extractAllClaims(token));
    }

    private Claims extractAllClaims(String token) {
        return Jwts.parser()
                .verifyWith(getSigningKey())
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    private SecretKey getSigningKey() {
        return Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
    }
}
```

**Regras:**
- `@PostConstruct validateSecret()` — falha imediatamente na startup se o secret for fraco.
- JWT secret via `${jwt.secret}` → variável de ambiente `JWT_SECRET` (mínimo 32 chars).
- `expiration`: 86400000ms (24h), `refresh-expiration`: 604800000ms (7 dias).
- O claim `roles` é incluído no access token para uso futuro; a autorização real usa o banco.

---

## JwtAuthFilter

```java
package br.com.erplocacao.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.lang.NonNull;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
@RequiredArgsConstructor
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(
            @NonNull HttpServletRequest request,
            @NonNull HttpServletResponse response,
            @NonNull FilterChain filterChain) throws ServletException, IOException {

        // 1. Tenta extrair o JWT do cookie HttpOnly
        String jwt = extractFromCookie(request);
        // 2. Fallback: header Authorization: Bearer <token>
        if (jwt == null) {
            jwt = extractFromHeader(request);
        }

        if (jwt == null) {
            filterChain.doFilter(request, response);
            return;
        }

        final String username = jwtService.extractUsername(jwt);

        if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);
            if (jwtService.isTokenValid(jwt, userDetails)) {
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                            userDetails, null, userDetails.getAuthorities());
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        filterChain.doFilter(request, response);
    }

    private String extractFromCookie(HttpServletRequest request) {
        Cookie[] cookies = request.getCookies();
        if (cookies == null) return null;
        for (Cookie cookie : cookies) {
            if ("access_token".equals(cookie.getName())) {
                return cookie.getValue();
            }
        }
        return null;
    }

    private String extractFromHeader(HttpServletRequest request) {
        String header = request.getHeader("Authorization");
        if (header != null && header.startsWith("Bearer ")) {
            return header.substring(7);
        }
        return null;
    }
}
```

---

## UserDetailsServiceImpl

```java
package br.com.erplocacao.security;

import br.com.erplocacao.domain.repository.UsuarioRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class UserDetailsServiceImpl implements UserDetailsService {

    private final UsuarioRepository usuarioRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return usuarioRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException(
                    "Usuário não encontrado: " + username));
    }
}
```

---

## SecurityConfig completo

```java
package br.com.erplocacao.config;

import br.com.erplocacao.security.JwtAuthFilter;
import br.com.erplocacao.security.LoginRateLimiterFilter;
import br.com.erplocacao.security.PermissaoModuloFilter;
import br.com.erplocacao.security.UserDetailsServiceImpl;
import lombok.RequiredArgsConstructor;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.ProviderManager;
import org.springframework.security.authentication.dao.DaoAuthenticationProvider;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import java.util.List;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    @Value("${app.cors.allowed-origins:http://localhost:5173}")
    private String allowedOrigins;

    private final JwtAuthFilter jwtAuthFilter;
    private final PermissaoModuloFilter permissaoModuloFilter;
    private final LoginRateLimiterFilter loginRateLimiterFilter;
    private final UserDetailsServiceImpl userDetailsService;

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(10);
    }

    @Bean
    public AuthenticationManager authenticationManager() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return new ProviderManager(provider);
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(AbstractHttpConfigurer::disable)
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(
                    "/api/v1/auth/login",
                    "/api/v1/auth/logout",
                    "/api/v1/config/**",
                    "/actuator/health",
                    "/actuator/**",
                    "/swagger-ui/**",
                    "/swagger-ui.html",
                    "/swagger-ui/index.html",
                    "/api-docs/**",
                    "/v3/api-docs/**",
                    "/v3/api-docs.yaml",
                    "/webjars/**"
                ).permitAll()
                .anyRequest().authenticated()
            )
            // Ordem dos filtros: rate limiter → JWT → permissão de módulo
            .addFilterBefore(loginRateLimiterFilter, UsernamePasswordAuthenticationFilter.class)
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .addFilterAfter(permissaoModuloFilter, JwtAuthFilter.class);

        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        // allowedOriginPatterns suporta wildcard; necessário com allowCredentials=true
        config.setAllowedOriginPatterns(List.of(allowedOrigins.split(",")));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

---

## AuthController (login, logout, alterar senha)

```java
package br.com.erplocacao.controller;

// imports omitidos — ver arquivo real

@RestController
@RequestMapping("/api/v1/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthenticationManager authenticationManager;
    private final UserDetailsServiceImpl userDetailsService;
    private final JwtService jwtService;
    private final UsuarioRepository usuarioRepository;
    private final PasswordEncoder passwordEncoder;

    @Value("${jwt.expiration}")       private long jwtExpiration;
    @Value("${jwt.refresh-expiration}") private long refreshExpiration;
    @Value("${app.cookie.secure:false}") private boolean cookieSecure;

    @PostMapping("/login")
    public ResponseEntity<?> login(@Valid @RequestBody LoginRequest request,
                                   HttpServletResponse response) {
        try {
            authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(request.username(), request.password()));
        } catch (BadCredentialsException ex) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                .body("{\"error\":\"Usuário ou senha inválidos\"}");
        }
        UserDetails user = userDetailsService.loadUserByUsername(request.username());
        String accessToken  = jwtService.generateToken(user);
        String refreshToken = jwtService.generateRefreshToken(user);
        List<String> roles  = user.getAuthorities().stream()
            .map(a -> a.getAuthority().replace("ROLE_", "")).toList();

        addCookie(response, "access_token",  accessToken,  (int) (jwtExpiration    / 1000));
        addCookie(response, "refresh_token", refreshToken, (int) (refreshExpiration / 1000));

        return ResponseEntity.ok(new AuthResponse(roles));
    }

    @PostMapping("/logout")
    public ResponseEntity<Void> logout(HttpServletResponse response) {
        clearCookie(response, "access_token");
        clearCookie(response, "refresh_token");
        return ResponseEntity.noContent().build();
    }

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

    private void addCookie(HttpServletResponse response, String name, String value,
                           int maxAgeSeconds) {
        ResponseCookie cookie = ResponseCookie.from(name, value)
            .httpOnly(true)
            .secure(cookieSecure)
            .path("/")
            .maxAge(maxAgeSeconds)
            .sameSite(cookieSecure ? "None" : "Lax")
            .build();
        response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
    }

    private void clearCookie(HttpServletResponse response, String name) {
        ResponseCookie cookie = ResponseCookie.from(name, "")
            .httpOnly(true)
            .secure(cookieSecure)
            .path("/")
            .maxAge(0)
            .sameSite(cookieSecure ? "None" : "Lax")
            .build();
        response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
    }
}
```

**Regras de cookie:**
- `httpOnly(true)` — inacessível ao JavaScript.
- `secure(false)` em dev (HTTP local), `secure(true)` em produção (HTTPS).
- `sameSite("Lax")` em dev; `"None"` em produção (requer `secure=true`).
- Controlado por `APP_COOKIE_SECURE=true` em produção.

---

## Como usar @PreAuthorize no backend

```java
// Na classe: restringe TODOS os endpoints do controller
@PreAuthorize("hasRole('ADMIN')")
public class CargoController { ... }

// Em método específico: sobrescreve a anotação da classe
@GetMapping
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
public Page<CargoResponse> listar(Pageable pageable) { ... }

// Verifica role do usuário autenticado
@PreAuthorize("hasRole('FINANCEIRO')")
public Page<LancamentoResponse> listar() { ... }
```

**Importante:** `@EnableMethodSecurity` está em `SecurityConfig`. As roles no Spring Security
têm prefixo `ROLE_` internamente, mas `hasRole('ADMIN')` equivale a `ROLE_ADMIN`.

---

## PermissaoModuloFilter

Camada extra de controle: além das roles, o sistema tem uma tabela `permissao_modulo` que
define quais módulos cada role pode acessar. O filtro `PermissaoModuloFilter` bloqueia qualquer
role que não tenha permissão para o módulo acessado.

```java
// Mapeamento URL → módulo (ordem importa: prefixos mais específicos primeiro)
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

// Prefixos excluídos do controle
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
```

Ao adicionar um novo módulo, é obrigatório adicionar a entrada no `URL_MODULE_MAP` ou
`EXCLUDED_PREFIXES`, caso contrário o filtro bloqueia com 403.

---

## AuthContext React

```tsx
// src/contexts/AuthContext.tsx
import { createContext, useContext, useState, ReactNode } from 'react';
import api from '../services/api';

export type ModulePermissions = Record<string, Record<string, boolean>>;

interface AuthState {
  roles: string[];
  activeRole: string;
  modulePermissions: ModulePermissions;
}

interface AuthContextType {
  auth: AuthState | null;
  login: (username: string, password: string) => Promise<void>;
  logout: () => Promise<void>;
  isAuthenticated: boolean;
  hasRole: (...roles: string[]) => boolean;
  setActiveRole: (role: string) => void;
  hasModuleAccess: (modulo: string) => boolean;
  reloadPermissions: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | null>(null);
const session = sessionStorage;

function parseStoredPermissions(): ModulePermissions {
  try {
    const raw = session.getItem('modulePermissions');
    return raw ? JSON.parse(raw) : {};
  } catch { return {}; }
}

export function AuthProvider({ children }: { children: ReactNode }) {
  const [auth, setAuth] = useState<AuthState | null>(() => {
    const roles = session.getItem('roles');
    const activeRole = session.getItem('activeRole');
    if (!roles) return null;
    const parsedRoles: string[] = JSON.parse(roles);
    return {
      roles: parsedRoles,
      activeRole: activeRole && parsedRoles.includes(activeRole)
        ? activeRole : parsedRoles[0],
      modulePermissions: parseStoredPermissions(),
    };
  });

  const login = async (username: string, password: string) => {
    const { data } = await api.post('/api/v1/auth/login', { username, password });
    const roles: string[] = data.roles;
    const activeRole = roles[0];
    session.setItem('roles', JSON.stringify(roles));
    session.setItem('activeRole', activeRole);

    let modulePermissions: ModulePermissions = {};
    try {
      const permRes = await api.get('/api/v1/permissoes-modulo');
      modulePermissions = permRes.data;
      session.setItem('modulePermissions', JSON.stringify(modulePermissions));
    } catch { /* silencioso */ }

    setAuth({ roles, activeRole, modulePermissions });
  };

  const logout = async () => {
    try { await api.post('/api/v1/auth/logout'); } catch { /* silencioso */ }
    session.clear();
    setAuth(null);
  };

  const setActiveRole = (role: string) => {
    if (!auth || !auth.roles.includes(role)) return;
    session.setItem('activeRole', role);
    setAuth({ ...auth, activeRole: role });
  };

  const hasRole = (...roles: string[]) => !!auth && roles.includes(auth.activeRole);

  const hasModuleAccess = (modulo: string): boolean => {
    if (!auth) return false;
    const perms = auth.modulePermissions[auth.activeRole];
    if (!perms) return false;
    return perms[modulo] === true;
  };

  const reloadPermissions = async () => {
    if (!auth) return;
    try {
      const { data } = await api.get<ModulePermissions>('/api/v1/permissoes-modulo');
      session.setItem('modulePermissions', JSON.stringify(data));
      setAuth({ ...auth, modulePermissions: data });
    } catch { /* silencioso */ }
  };

  return (
    <AuthContext.Provider value={{
      auth, login, logout,
      isAuthenticated: !!auth,
      hasRole, setActiveRole,
      hasModuleAccess, reloadPermissions,
    }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be used within AuthProvider');
  return ctx;
}
```

**Regras:**
- JWT fica APENAS no cookie HttpOnly — inacessível ao JavaScript.
- `sessionStorage` armazena apenas: `roles`, `activeRole`, `modulePermissions` (dados não
  sensíveis, apenas para exibição e controle de UI).
- Ao fechar o browser, `sessionStorage` é limpo automaticamente.
- `hasRole()` verifica a `activeRole` (perfil ativo), não todas as roles do usuário.
- `hasModuleAccess()` verifica a matriz de permissões carregada do banco.

---

## Guards de rota/módulo no frontend

```tsx
// ModuleGuard — bloqueia rota se activeRole não tiver acesso ao módulo
function ModuleGuard({ modulo, children }: { modulo: string; children: ReactNode }) {
  const { hasModuleAccess } = useAuth();
  return hasModuleAccess(modulo) ? <>{children}</> : <Navigate to="/" replace />;
}

// AdminGuard — apenas ADMIN
function AdminGuard({ children }: { children: ReactNode }) {
  const { hasRole } = useAuth();
  return hasRole('ADMIN') ? <>{children}</> : <Navigate to="/" replace />;
}

// Uso nas rotas
<Route path="/funcionarios" element={
  <ModuleGuard modulo="FUNCIONARIOS">
    <FuncionariosPage />
  </ModuleGuard>
} />

<Route path="/empresa" element={
  <AdminGuard>
    <EmpresaPage />
  </AdminGuard>
} />
```

O Sidebar também filtra os itens de menu com `hasModuleAccess(l.modulo)` para não exibir
links para módulos bloqueados.

---

## Como usar hasRole() no frontend

```tsx
const { hasRole, hasModuleAccess } = useAuth();

// Verificar role ativa
if (hasRole('ADMIN')) { /* mostrar botão de exclusão */ }
if (hasRole('ADMIN', 'FINANCEIRO')) { /* permitir ver financeiro */ }

// Verificar acesso a módulo (preferível)
if (hasModuleAccess('RELATORIOS')) { /* mostrar link */ }
```

---

## Arquivos a criar

```
backend:
  domain/enums/Role.java
  domain/entity/Usuario.java
  domain/repository/UsuarioRepository.java
  security/JwtService.java
  security/JwtAuthFilter.java
  security/UserDetailsServiceImpl.java
  security/PermissaoModuloFilter.java
  security/LoginRateLimiterFilter.java
  config/SecurityConfig.java
  controller/AuthController.java
  dto/request/LoginRequest.java
  dto/request/AlterarSenhaRequest.java
  dto/response/AuthResponse.java
  db/migration/V2__create_usuario.sql

frontend:
  src/contexts/AuthContext.tsx
  src/services/api.ts
```
