# ERP Locação — Orchestrator de Recriação

Este diretório contém todas as especificações necessárias para **recriar o projeto ERP Locação do zero**, módulo por módulo, usando sub-agentes independentes do Claude Code.

---

## Como usar

### Pré-requisitos
- Java 21 + Maven instalado
- Node 20+ instalado
- Docker Desktop rodando
- Repositório Git criado (pode ser vazio)

### Ordem de execução (obrigatória — respeita dependências)

Execute cada spec como um sub-agente independente, **em ordem**, passando como contexto:
1. O arquivo de skills relevante (sempre)
2. O arquivo de spec específico

```
Exemplo de invocação:
"Implemente o módulo X seguindo exatamente as specs em /home/junior/erp-specs/specs/XX-modulo/YY-arquivo.md
e os padrões em /home/junior/erp-specs/skills/"
```

---

## Fase 0 — Setup do Projeto

| Ordem | Arquivo | Sub-agente | Descrição |
|-------|---------|-----------|-----------|
| 0.1 | `specs/00-setup/01-estrutura-projeto.md` | `claude` | Estrutura de diretórios, pom.xml, package.json, docker-compose |
| 0.2 | `specs/00-setup/02-docker-postgres.md` | `claude` | docker-compose.yml, variáveis de ambiente, .env |
| 0.3 | `specs/00-setup/03-backend-base.md` | `claude` | ErpLocacaoApplication, application.yml, pom.xml completo |

---

## Fase 1 — Segurança

| Ordem | Arquivo | Sub-agente | Descrição |
|-------|---------|-----------|-----------|
| 1.1 | `specs/01-seguranca/01-jwt-cookies.md` | `claude` | JwtService, JwtAuthFilter, HttpOnly cookie, refresh token |
| 1.2 | `specs/01-seguranca/02-rbac-multi-role.md` | `claude` | Role enum, AuthContext, RoleGuard, seletor de perfil no sidebar |
| 1.3 | `specs/01-seguranca/03-filtros-seguranca.md` | `claude` | SecurityConfig, LoginRateLimiterFilter, PermissaoModuloFilter, StartupSecurityCheck |

---

## Fase 2 — Banco de Dados (Flyway)

| Ordem | Arquivo | Sub-agente | Descrição |
|-------|---------|-----------|-----------|
| 2.1 | `specs/02-migrations/01-ddl-v1-v17.md` | `claude` | Todas as migrations DDL: V1 (cargo) → V17 (permissao_modulo) |
| 2.2 | `specs/02-migrations/02-seeds.md` | `claude` | Seeds common (V50-V52), dev (V100-V105), hml (V100-V103) |

---

## Fase 3 — Domínio (Backend + Frontend)

> Cada módulo é independente após as migrations existirem.
> Skills obrigatórias: `skills/padroes-backend.md` + `skills/padroes-frontend.md`

| Ordem | Arquivo | Entidades | Dep. FK |
|-------|---------|----------|---------|
| 3.1 | `specs/03-dominio/01-cargo.md` | Cargo | — |
| 3.2 | `specs/03-dominio/02-usuario.md` | Usuario, Role | Cargo |
| 3.3 | `specs/03-dominio/03-funcionario.md` | Funcionario, HabilitacaoEquipamento | Cargo |
| 3.4 | `specs/03-dominio/04-equipamento.md` | Equipamento | — |
| 3.5 | `specs/03-dominio/05-obra-cliente.md` | ObraCliente | — |
| 3.6 | `specs/03-dominio/06-contrato-locacao.md` | ContratoLocacao | Equipamento, ObraCliente, Funcionario |
| 3.7 | `specs/03-dominio/07-log-diario.md` | LogDiarioEquipamento | Equipamento, ObraCliente, Funcionario, ContratoLocacao |
| 3.8 | `specs/03-dominio/08-ponto-funcionario.md` | PontoFuncionario | Funcionario, ObraCliente |
| 3.9 | `specs/03-dominio/09-frete.md` | SolicitacaoFrete | Equipamento, ObraCliente, Funcionario |
| 3.10 | `specs/03-dominio/10-estoque.md` | ProdutoEstoque, MovimentacaoEstoque | Funcionario, OrdemServico |
| 3.11 | `specs/03-dominio/11-financeiro.md` | LancamentoFinanceiro, CustoIndireto | ContratoLocacao, Funcionario, Equipamento |
| 3.12 | `specs/03-dominio/12-manutencao.md` | OrdemServico, ItemOrdemServico | Equipamento, Funcionario, ProdutoEstoque |
| 3.13 | `specs/03-dominio/13-controle-obra.md` | (derivado) | LogDiario, ContratoLocacao, Cargo |

---

## Fase 4 — Dashboard

| Ordem | Arquivo | Descrição |
|-------|---------|-----------|
| 4.1 | `specs/04-dashboard/01-kpis.md` | DashboardController, DashboardService, DashboardPage React |

---

## Fase 5 — Relatórios

| Ordem | Arquivo | Descrição |
|-------|---------|-----------|
| 5.1 | `specs/05-relatorios/01-5-abas-analiticas.md` | RelatorioController, RelatorioService, RelatoriosPage (5 abas) |

---

## Fase 6 — Configurações do Sistema

| Ordem | Arquivo | Descrição |
|-------|---------|-----------|
| 6.1 | `specs/06-configuracoes/01-permissoes-modulo.md` | PermissaoModulo entity, service, controller, PermissoesPage |
| 6.2 | `specs/06-configuracoes/02-usuarios-sistema.md` | UsuarioController, UsuarioService, UsuariosPage (CRUD + reset senha) |
| 6.3 | `specs/06-configuracoes/03-empresa-branding.md` | ConfiguracaoEmpresa, upload logo, BrandingSync, favicon dinâmico |

---

## Fase 7 — Deploy

| Ordem | Arquivo | Descrição |
|-------|---------|-----------|
| 7.1 | `specs/07-deploy/01-local.md` | start.sh, stop.sh, variáveis dev, debug JDWP, .vscode/launch.json |
| 7.2 | `specs/07-deploy/02-hml-cloud.md` | Render + Vercel + Neon: render.yaml, frontend Dockerfile, nginx.conf |
| 7.3 | `specs/07-deploy/03-prod-offgrid.md` | docker-compose.prod.yml, Cloudflare Tunnel, .env.prod.example |

---

## Skills (padrões transversais)

Estes arquivos devem ser incluídos como contexto em **todos** os sub-agentes:

| Arquivo | Conteúdo |
|---------|---------|
| `skills/stack.md` | Stack completa, versões, dependências (pom.xml + package.json) |
| `skills/padroes-backend.md` | Arquitetura de camadas, naming, MapStruct, exceções, validações |
| `skills/padroes-frontend.md` | React Query, filtros NFD, sort client-side, paginação, Axios |
| `skills/padroes-seguranca.md` | RBAC, @PreAuthorize, hasRole() no frontend, cookies HttpOnly |
| `skills/padroes-export.md` | Botão PDF (localização, estilo, disabled), OpenPDF A4 landscape |

---

## Prompt-padrão para sub-agente

```
Você é um engenheiro implementando o ERP Locação de Máquinas Pesadas.

Contexto obrigatório — leia estes arquivos ANTES de qualquer implementação:
- /home/junior/erp-specs/skills/stack.md
- /home/junior/erp-specs/skills/padroes-backend.md        (se implementar backend)
- /home/junior/erp-specs/skills/padroes-frontend.md       (se implementar frontend)
- /home/junior/erp-specs/skills/padroes-seguranca.md
- /home/junior/erp-specs/skills/padroes-export.md         (se o módulo tiver PDF)

Spec a implementar:
- /home/junior/erp-specs/specs/XX-grupo/YY-modulo.md

Regras:
1. Siga EXATAMENTE os padrões descritos nas skills — naming, estrutura de pastas, imports
2. Não adicione funcionalidades além do descrito na spec
3. Não crie comentários explicando o que o código faz
4. Ao terminar, liste os arquivos criados/modificados
```

---

## Recriação completa (modo autônomo)

Para recriar o projeto inteiro, execute este prompt no Claude Code (ajuste o diretório destino):

```
Recrie o projeto ERP Locação do zero no diretório /home/junior/erp-novo.
Siga TODAS as specs em /home/junior/erp-specs/specs/ na ordem definida em ORCHESTRATOR.md.
Para cada fase, leia o arquivo de spec e implemente antes de passar para a próxima.
Use os padrões em /home/junior/erp-specs/skills/ como contexto permanente.
Comece pela Fase 0 (setup) e avance sequencialmente.
```
