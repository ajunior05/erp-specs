# 12 — Manutenção (Ordens de Serviço)

## Contexto

Módulo de controle de manutenção preventiva e corretiva de equipamentos. Cada Ordem de Serviço tem um número sequencial gerado pelo PostgreSQL (`os_numero_seq`) e pode conter itens (peças/materiais). Ao concluir uma OS, o estoque dos itens vinculados a `ProdutoEstoque` é baixado automaticamente.

**NOTA IMPORTANTE:** Este módulo está completamente implementado, mas foi **removido do sidebar** a pedido do cliente. Não recolocar no menu lateral sem solicitação explícita.

---

## Migration SQL

`backend/src/main/resources/db/migration/V15__create_ordem_servico.sql`

```sql
CREATE SEQUENCE os_numero_seq START 1 INCREMENT 1;

CREATE TABLE ordem_servico (
    id                    UUID PRIMARY KEY,
    numero                INTEGER NOT NULL DEFAULT nextval('os_numero_seq'),
    equipamento_id        UUID NOT NULL REFERENCES equipamento(id),
    tipo                  VARCHAR(20) NOT NULL,
    status                VARCHAR(20) NOT NULL DEFAULT 'ABERTA',
    descricao             VARCHAR(500) NOT NULL,
    responsavel           VARCHAR(150),
    data_abertura         DATE NOT NULL,
    data_conclusao        DATE,
    horimetro_abertura    NUMERIC(10,1),
    horimetro_conclusao   NUMERIC(10,1),
    horas_parado          NUMERIC(8,1),
    custo_mao_obra        NUMERIC(12,2) NOT NULL DEFAULT 0,
    observacoes           VARCHAR(500),
    created_at            TIMESTAMP,
    updated_at            TIMESTAMP
);

CREATE UNIQUE INDEX idx_os_numero ON ordem_servico(numero);
CREATE INDEX idx_os_equipamento ON ordem_servico(equipamento_id);
CREATE INDEX idx_os_status ON ordem_servico(status);

CREATE TABLE item_ordem_servico (
    id                  UUID PRIMARY KEY,
    ordem_servico_id    UUID NOT NULL REFERENCES ordem_servico(id) ON DELETE CASCADE,
    produto_estoque_id  UUID REFERENCES produto_estoque(id) ON DELETE SET NULL,
    descricao_peca      VARCHAR(200) NOT NULL,
    quantidade          NUMERIC(10,3) NOT NULL,
    custo_unitario      NUMERIC(12,2) NOT NULL,
    created_at          TIMESTAMP,
    updated_at          TIMESTAMP
);

CREATE INDEX idx_item_os ON item_ordem_servico(ordem_servico_id);
```

---

## Enums

`backend/src/main/java/br/com/erplocacao/domain/enums/TipoManutencao.java`

```java
package br.com.erplocacao.domain.enums;

public enum TipoManutencao {
    PREVENTIVA,
    CORRETIVA
}
```

`backend/src/main/java/br/com/erplocacao/domain/enums/StatusOrdem.java`

```java
package br.com.erplocacao.domain.enums;

public enum StatusOrdem {
    ABERTA,
    EM_ANDAMENTO,
    CONCLUIDA,
    CANCELADA
}
```

---

## Entidades

### OrdemServico

`backend/src/main/java/br/com/erplocacao/domain/entity/OrdemServico.java`

```java
package br.com.erplocacao.domain.entity;

import br.com.erplocacao.domain.enums.StatusOrdem;
import br.com.erplocacao.domain.enums.TipoManutencao;
import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "ordem_servico")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class OrdemServico extends BaseEntity {

    /**
     * CRÍTICO: numero gerado pela sequence os_numero_seq do PostgreSQL.
     * insertable = false, updatable = false — Hibernate NÃO grava esse campo.
     * @Generated faz o Hibernate RE-BUSCAR o valor após INSERT.
     * MAS: em testes e na prática, após repo.save() a entidade retornada
     * pode ter numero == null. POR ISSO é OBRIGATÓRIO fazer:
     *   saved = repo.findById(saved.getId()).orElseThrow();
     * logo após o save() em OrdemServicoService.criar().
     */
    @Column(nullable = false, unique = true, insertable = false, updatable = false)
    @org.hibernate.annotations.Generated
    private Integer numero;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "equipamento_id", nullable = false)
    private Equipamento equipamento;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TipoManutencao tipo;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private StatusOrdem status;

    @Column(nullable = false, length = 500)
    private String descricao;

    @Column(length = 150)
    private String responsavel;

    @Column(nullable = false)
    private LocalDate dataAbertura;

    private LocalDate dataConclusao;

    @Column(precision = 10, scale = 1)
    private BigDecimal horimetroAbertura;

    @Column(precision = 10, scale = 1)
    private BigDecimal horimetroConclusao;

    @Column(precision = 8, scale = 1)
    private BigDecimal horasParado;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal custoMaoObra;

    @Column(length = 500)
    private String observacoes;

    @Builder.Default
    @OneToMany(mappedBy = "ordemServico", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.EAGER)
    private List<ItemOrdemServico> itens = new ArrayList<>();
}
```

### ItemOrdemServico

`backend/src/main/java/br/com/erplocacao/domain/entity/ItemOrdemServico.java`

```java
package br.com.erplocacao.domain.entity;

import jakarta.persistence.*;
import lombok.*;

import java.math.BigDecimal;

@Entity
@Table(name = "item_ordem_servico")
@Getter @Setter @NoArgsConstructor @AllArgsConstructor @Builder
public class ItemOrdemServico extends BaseEntity {

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "ordem_servico_id", nullable = false)
    private OrdemServico ordemServico;

    // Opcional: peça pode ser livre (sem vínculo ao estoque) ou vinculada ao ProdutoEstoque
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "produto_estoque_id")
    private ProdutoEstoque produtoEstoque;

    @Column(nullable = false, length = 200)
    private String descricaoPeca;

    @Column(nullable = false, precision = 10, scale = 3)
    private BigDecimal quantidade;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal custoUnitario;
}
```

---

## Repositories

`backend/src/main/java/br/com/erplocacao/domain/repository/OrdemServicoRepository.java`

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.OrdemServico;
import br.com.erplocacao.domain.enums.StatusOrdem;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.time.LocalDate;
import java.util.List;
import java.util.UUID;

public interface OrdemServicoRepository extends JpaRepository<OrdemServico, UUID> {

    Page<OrdemServico> findByEquipamentoId(UUID equipamentoId, Pageable pageable);
    Page<OrdemServico> findByStatus(StatusOrdem status, Pageable pageable);
    long countByEquipamentoIdAndStatusIn(UUID equipamentoId, List<StatusOrdem> statuses);
    long countByStatus(StatusOrdem status);

    @Query("SELECT os FROM OrdemServico os WHERE " +
           "(:equipamentoId IS NULL OR os.equipamento.id = :equipamentoId) AND " +
           "(:status IS NULL OR os.status = :status) AND " +
           "(:inicio IS NULL OR os.dataAbertura >= :inicio) AND " +
           "(:fim IS NULL OR os.dataAbertura <= :fim)")
    Page<OrdemServico> filtrar(
            @Param("equipamentoId") UUID equipamentoId,
            @Param("status") StatusOrdem status,
            @Param("inicio") LocalDate inicio,
            @Param("fim") LocalDate fim,
            Pageable pageable);

    @Query(value = "SELECT CAST(nextval('os_numero_seq') AS INTEGER)", nativeQuery = true)
    Integer nextNumero();

    @Query("SELECT AVG(os.horasParado) FROM OrdemServico os WHERE os.status = :status AND os.horasParado IS NOT NULL")
    Double avgHorasParado(@Param("status") StatusOrdem status);
}
```

`backend/src/main/java/br/com/erplocacao/domain/repository/ItemOrdemServicoRepository.java`

```java
package br.com.erplocacao.domain.repository;

import br.com.erplocacao.domain.entity.ItemOrdemServico;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.UUID;

public interface ItemOrdemServicoRepository extends JpaRepository<ItemOrdemServico, UUID> {
}
```

---

## DTOs

### Requests

`backend/src/main/java/br/com/erplocacao/dto/request/OrdemServicoRequest.java`

```java
package br.com.erplocacao.dto.request;

import br.com.erplocacao.domain.enums.TipoManutencao;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.UUID;

public record OrdemServicoRequest(
        @NotNull UUID equipamentoId,
        @NotNull TipoManutencao tipo,
        @NotBlank @Size(max = 500) String descricao,
        @Size(max = 150) String responsavel,
        @NotNull LocalDate dataAbertura,
        BigDecimal horimetroAbertura,
        BigDecimal custoMaoObra,
        @Size(max = 500) String observacoes
) {}
```

`backend/src/main/java/br/com/erplocacao/dto/request/ItemOrdemServicoRequest.java`

```java
package br.com.erplocacao.dto.request;

import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

import java.math.BigDecimal;
import java.util.UUID;

public record ItemOrdemServicoRequest(
        UUID produtoEstoqueId,   // opcional: peça pode ser livre
        @NotBlank @Size(max = 200) String descricaoPeca,
        @NotNull @DecimalMin("0.001") BigDecimal quantidade,
        @NotNull @DecimalMin("0") BigDecimal custoUnitario
) {}
```

`backend/src/main/java/br/com/erplocacao/dto/request/ConcluirOrdemRequest.java`

```java
package br.com.erplocacao.dto.request;

import java.math.BigDecimal;
import java.time.LocalDate;

public record ConcluirOrdemRequest(
        LocalDate dataConclusao,
        BigDecimal horimetroConclusao,
        BigDecimal horasParado
) {}
```

### Responses

`backend/src/main/java/br/com/erplocacao/dto/response/OrdemServicoResponse.java`

```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.OrdemServico;
import br.com.erplocacao.domain.enums.StatusOrdem;
import br.com.erplocacao.domain.enums.TipoManutencao;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import java.util.UUID;

public record OrdemServicoResponse(
        UUID id,
        Integer numero,
        UUID equipamentoId,
        String equipamentoCodigo,
        String equipamentoModelo,
        TipoManutencao tipo,
        StatusOrdem status,
        String descricao,
        String responsavel,
        LocalDate dataAbertura,
        LocalDate dataConclusao,
        BigDecimal horimetroAbertura,
        BigDecimal horimetroConclusao,
        BigDecimal horasParado,
        BigDecimal custoMaoObra,
        BigDecimal custoTotalPecas,
        BigDecimal custoTotal,
        String observacoes,
        List<ItemOrdemServicoResponse> itens
) {
    public static OrdemServicoResponse from(OrdemServico os) {
        BigDecimal totalPecas = os.getItens().stream()
                .map(i -> i.getQuantidade().multiply(i.getCustoUnitario()))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
        BigDecimal custoMo = os.getCustoMaoObra() != null ? os.getCustoMaoObra() : BigDecimal.ZERO;
        return new OrdemServicoResponse(
                os.getId(),
                os.getNumero(),
                os.getEquipamento().getId(),
                os.getEquipamento().getCodigo(),
                os.getEquipamento().getModelo(),
                os.getTipo(),
                os.getStatus(),
                os.getDescricao(),
                os.getResponsavel(),
                os.getDataAbertura(),
                os.getDataConclusao(),
                os.getHorimetroAbertura(),
                os.getHorimetroConclusao(),
                os.getHorasParado(),
                custoMo,
                totalPecas,
                custoMo.add(totalPecas),
                os.getObservacoes(),
                os.getItens().stream().map(ItemOrdemServicoResponse::from).toList()
        );
    }
}
```

`backend/src/main/java/br/com/erplocacao/dto/response/ItemOrdemServicoResponse.java`

```java
package br.com.erplocacao.dto.response;

import br.com.erplocacao.domain.entity.ItemOrdemServico;

import java.math.BigDecimal;
import java.util.UUID;

public record ItemOrdemServicoResponse(
        UUID id,
        UUID produtoEstoqueId,
        String produtoCodigo,
        String descricaoPeca,
        BigDecimal quantidade,
        BigDecimal custoUnitario,
        BigDecimal total
) {
    public static ItemOrdemServicoResponse from(ItemOrdemServico i) {
        return new ItemOrdemServicoResponse(
                i.getId(),
                i.getProdutoEstoque() != null ? i.getProdutoEstoque().getId() : null,
                i.getProdutoEstoque() != null ? i.getProdutoEstoque().getCodigo() : null,
                i.getDescricaoPeca(),
                i.getQuantidade(),
                i.getCustoUnitario(),
                i.getQuantidade().multiply(i.getCustoUnitario())
        );
    }
}
```

`backend/src/main/java/br/com/erplocacao/dto/response/ManutencaoKpisResponse.java`

```java
package br.com.erplocacao.dto.response;

import java.math.BigDecimal;

public record ManutencaoKpisResponse(
        long equipamentosEmManutencao,
        long osAbertasEmAndamento,
        BigDecimal custoTotalPeriodo,
        Double tempoMedioParadoHoras
) {}
```

---

## Service

`backend/src/main/java/br/com/erplocacao/service/OrdemServicoService.java`

```java
package br.com.erplocacao.service;

import br.com.erplocacao.domain.entity.*;
import br.com.erplocacao.domain.enums.*;
import br.com.erplocacao.domain.repository.*;
import br.com.erplocacao.dto.request.ConcluirOrdemRequest;
import br.com.erplocacao.dto.request.ItemOrdemServicoRequest;
import br.com.erplocacao.dto.request.OrdemServicoRequest;
import br.com.erplocacao.dto.response.ItemOrdemServicoResponse;
import br.com.erplocacao.dto.response.ManutencaoKpisResponse;
import br.com.erplocacao.dto.response.OrdemServicoResponse;
import br.com.erplocacao.exception.BusinessException;
import br.com.erplocacao.exception.ResourceNotFoundException;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class OrdemServicoService {

    private final OrdemServicoRepository repo;
    private final ItemOrdemServicoRepository itemRepo;
    private final EquipamentoRepository equipamentoRepository;
    private final ProdutoEstoqueRepository produtoRepository;
    private final MovimentacaoEstoqueRepository movimentacaoRepository;

    // ─── Leitura ─────────────────────────────────────────────────────────────

    public Page<OrdemServicoResponse> listar(UUID equipamentoId, StatusOrdem status,
                                              LocalDate inicio, LocalDate fim, Pageable pageable) {
        return repo.filtrar(equipamentoId, status, inicio, fim, pageable)
                .map(OrdemServicoResponse::from);
    }

    public OrdemServicoResponse buscar(UUID id) {
        return OrdemServicoResponse.from(buscarEntidade(id));
    }

    public ManutencaoKpisResponse kpis(LocalDate inicio, LocalDate fim) {
        long emManutencao = equipamentoRepository.countByStatus(StatusEquipamento.MANUTENCAO);
        long abertas = repo.countByStatus(StatusOrdem.ABERTA)
                + repo.countByStatus(StatusOrdem.EM_ANDAMENTO);
        BigDecimal custoTotal = calcularCustoTotalPeriodo(inicio, fim);
        Double mediaHoras = repo.avgHorasParado(StatusOrdem.CONCLUIDA);
        return new ManutencaoKpisResponse(emManutencao, abertas, custoTotal, mediaHoras);
    }

    // ─── Criação / Atualização ────────────────────────────────────────────────

    @Transactional
    public OrdemServicoResponse criar(OrdemServicoRequest req) {
        Equipamento eq = equipamentoRepository.findById(req.equipamentoId())
                .orElseThrow(() -> new ResourceNotFoundException("Equipamento não encontrado"));

        OrdemServico os = new OrdemServico();
        os.setEquipamento(eq);
        os.setTipo(req.tipo());
        os.setStatus(StatusOrdem.ABERTA);
        os.setDescricao(req.descricao());
        os.setResponsavel(req.responsavel());
        os.setDataAbertura(req.dataAbertura());
        os.setHorimetroAbertura(req.horimetroAbertura());
        os.setCustoMaoObra(req.custoMaoObra() != null ? req.custoMaoObra() : BigDecimal.ZERO);
        os.setObservacoes(req.observacoes());

        eq.setStatus(StatusEquipamento.MANUTENCAO);
        equipamentoRepository.save(eq);

        OrdemServico saved = repo.save(os);
        // OBRIGATÓRIO: @Generated não funciona com save() — re-busca para obter o numero gerado pela sequence
        saved = repo.findById(saved.getId()).orElseThrow();
        return OrdemServicoResponse.from(saved);
    }

    @Transactional
    public OrdemServicoResponse atualizar(UUID id, OrdemServicoRequest req) {
        OrdemServico os = buscarEntidade(id);
        assertEditavel(os);
        os.setDescricao(req.descricao());
        os.setResponsavel(req.responsavel());
        os.setDataAbertura(req.dataAbertura());
        os.setHorimetroAbertura(req.horimetroAbertura());
        os.setCustoMaoObra(req.custoMaoObra() != null ? req.custoMaoObra() : BigDecimal.ZERO);
        os.setObservacoes(req.observacoes());
        return OrdemServicoResponse.from(repo.save(os));
    }

    // ─── Itens / Peças ───────────────────────────────────────────────────────

    @Transactional
    public ItemOrdemServicoResponse adicionarItem(UUID osId, ItemOrdemServicoRequest req) {
        OrdemServico os = buscarEntidade(osId);
        assertEditavel(os);

        ProdutoEstoque produto = null;
        if (req.produtoEstoqueId() != null) {
            produto = produtoRepository.findById(req.produtoEstoqueId())
                    .orElseThrow(() -> new ResourceNotFoundException("Produto não encontrado"));
        }

        ItemOrdemServico item = ItemOrdemServico.builder()
                .ordemServico(os)
                .produtoEstoque(produto)
                .descricaoPeca(req.descricaoPeca())
                .quantidade(req.quantidade())
                .custoUnitario(req.custoUnitario())
                .build();

        return ItemOrdemServicoResponse.from(itemRepo.save(item));
    }

    @Transactional
    public void removerItem(UUID osId, UUID itemId) {
        OrdemServico os = buscarEntidade(osId);
        assertEditavel(os);
        ItemOrdemServico item = itemRepo.findById(itemId)
                .orElseThrow(() -> new ResourceNotFoundException("Item não encontrado"));
        if (!item.getOrdemServico().getId().equals(osId)) {
            throw new BusinessException("Item não pertence à OS informada.");
        }
        itemRepo.delete(item);
    }

    // ─── Mudanças de status ───────────────────────────────────────────────────

    @Transactional
    public OrdemServicoResponse iniciar(UUID id) {
        OrdemServico os = buscarEntidade(id);
        if (os.getStatus() != StatusOrdem.ABERTA) {
            throw new BusinessException("Apenas OS ABERTA pode ser iniciada.");
        }
        os.setStatus(StatusOrdem.EM_ANDAMENTO);
        return OrdemServicoResponse.from(repo.save(os));
    }

    @Transactional
    public OrdemServicoResponse concluir(UUID id, ConcluirOrdemRequest req) {
        OrdemServico os = buscarEntidade(id);
        if (os.getStatus() == StatusOrdem.CONCLUIDA || os.getStatus() == StatusOrdem.CANCELADA) {
            throw new BusinessException("OS já está " + os.getStatus().name().toLowerCase().replace('_', ' ') + ".");
        }

        os.setStatus(StatusOrdem.CONCLUIDA);
        os.setDataConclusao(req.dataConclusao() != null ? req.dataConclusao() : LocalDate.now());
        if (req.horimetroConclusao() != null) os.setHorimetroConclusao(req.horimetroConclusao());
        if (req.horasParado() != null)        os.setHorasParado(req.horasParado());

        // Baixar estoque dos itens vinculados a produto
        for (ItemOrdemServico item : os.getItens()) {
            if (item.getProdutoEstoque() != null) {
                ProdutoEstoque produto = item.getProdutoEstoque();
                if (produto.getQuantidade().compareTo(item.getQuantidade()) < 0) {
                    throw new BusinessException("Estoque insuficiente para um ou mais itens da OS");
                }
                produto.setQuantidade(produto.getQuantidade().subtract(item.getQuantidade()));
                produtoRepository.save(produto);

                MovimentacaoEstoque mov = MovimentacaoEstoque.builder()
                        .produto(produto)
                        .equipamento(os.getEquipamento())
                        .tipo(TipoMovimentacao.SAIDA)
                        .quantidade(item.getQuantidade())
                        .valorUnitario(item.getCustoUnitario())
                        .motivo("OS #" + os.getNumero() + " — " + os.getDescricao())
                        .build();
                movimentacaoRepository.save(mov);
            }
        }

        liberarEquipamentoSeNecessario(os);
        return OrdemServicoResponse.from(repo.save(os));
    }

    @Transactional
    public OrdemServicoResponse cancelar(UUID id) {
        OrdemServico os = buscarEntidade(id);
        if (os.getStatus() == StatusOrdem.CONCLUIDA || os.getStatus() == StatusOrdem.CANCELADA) {
            throw new BusinessException("OS já está " + os.getStatus().name().toLowerCase().replace('_', ' ') + ".");
        }
        os.setStatus(StatusOrdem.CANCELADA);
        liberarEquipamentoSeNecessario(os);
        return OrdemServicoResponse.from(repo.save(os));
    }

    @Transactional
    public void deletar(UUID id) {
        OrdemServico os = buscarEntidade(id);
        if (os.getStatus() != StatusOrdem.ABERTA) {
            throw new BusinessException("Apenas OS ABERTA pode ser excluída.");
        }
        liberarEquipamentoSeNecessario(os);
        repo.delete(os);
    }

    // ─── Helpers ─────────────────────────────────────────────────────────────

    private OrdemServico buscarEntidade(UUID id) {
        return repo.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Ordem de serviço não encontrada"));
    }

    private void assertEditavel(OrdemServico os) {
        if (os.getStatus() == StatusOrdem.CONCLUIDA || os.getStatus() == StatusOrdem.CANCELADA) {
            throw new BusinessException("Não é possível editar uma OS concluída ou cancelada.");
        }
    }

    /**
     * Libera o equipamento (DISPONIVEL) somente se não há outras OS ABERTA ou EM_ANDAMENTO.
     * CRÍTICO: countByEquipamentoIdAndStatusIn conta INCLUINDO a OS atual (que ainda não foi salva
     * com o novo status). Por isso verifica <= 1 E que o status atual seja ABERTA ou EM_ANDAMENTO.
     */
    private void liberarEquipamentoSeNecessario(OrdemServico os) {
        long outrasAbertas = repo.countByEquipamentoIdAndStatusIn(
                os.getEquipamento().getId(),
                List.of(StatusOrdem.ABERTA, StatusOrdem.EM_ANDAMENTO));
        boolean umaAberturaSoEstaOS = outrasAbertas <= 1
                && (os.getStatus() == StatusOrdem.ABERTA || os.getStatus() == StatusOrdem.EM_ANDAMENTO);
        if (umaAberturaSoEstaOS) {
            Equipamento eq = os.getEquipamento();
            eq.setStatus(StatusEquipamento.DISPONIVEL);
            equipamentoRepository.save(eq);
        }
    }

    private BigDecimal calcularCustoTotalPeriodo(LocalDate inicio, LocalDate fim) {
        return repo.filtrar(null, StatusOrdem.CONCLUIDA, inicio, fim, Pageable.unpaged())
                .stream()
                .map(os -> {
                    BigDecimal pecas = os.getItens().stream()
                            .map(i -> i.getQuantidade().multiply(i.getCustoUnitario()))
                            .reduce(BigDecimal.ZERO, BigDecimal::add);
                    return os.getCustoMaoObra().add(pecas);
                })
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}
```

---

## Controller

`backend/src/main/java/br/com/erplocacao/controller/OrdemServicoController.java`

```java
package br.com.erplocacao.controller;

import br.com.erplocacao.domain.enums.StatusOrdem;
import br.com.erplocacao.dto.request.ConcluirOrdemRequest;
import br.com.erplocacao.dto.request.ItemOrdemServicoRequest;
import br.com.erplocacao.dto.request.OrdemServicoRequest;
import br.com.erplocacao.dto.response.ItemOrdemServicoResponse;
import br.com.erplocacao.dto.response.ManutencaoKpisResponse;
import br.com.erplocacao.dto.response.OrdemServicoResponse;
import br.com.erplocacao.service.OrdemServicoService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.web.PageableDefault;
import org.springframework.format.annotation.DateTimeFormat;
import org.springframework.http.HttpStatus;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/ordens-servico")
@RequiredArgsConstructor
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
public class OrdemServicoController {

    private final OrdemServicoService service;

    // Paginação server-side com @PageableDefault(size = 20)
    @GetMapping
    public Page<OrdemServicoResponse> listar(
            @RequestParam(required = false) UUID equipamentoId,
            @RequestParam(required = false) StatusOrdem status,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim,
            @PageableDefault(size = 20, sort = "dataAbertura") Pageable pageable) {
        return service.listar(equipamentoId, status, inicio, fim, pageable);
    }

    @GetMapping("/kpis")
    public ManutencaoKpisResponse kpis(
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate inicio,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate fim) {
        LocalDate i = inicio != null ? inicio : LocalDate.now().withDayOfMonth(1);
        LocalDate f = fim != null ? fim : LocalDate.now();
        return service.kpis(i, f);
    }

    @GetMapping("/{id}")
    public OrdemServicoResponse buscar(@PathVariable UUID id) {
        return service.buscar(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrdemServicoResponse criar(@RequestBody @Valid OrdemServicoRequest req) {
        return service.criar(req);
    }

    @PutMapping("/{id}")
    public OrdemServicoResponse atualizar(@PathVariable UUID id,
                                           @RequestBody @Valid OrdemServicoRequest req) {
        return service.atualizar(id, req);
    }

    @PostMapping("/{id}/itens")
    @ResponseStatus(HttpStatus.CREATED)
    public ItemOrdemServicoResponse adicionarItem(@PathVariable UUID id,
                                                   @RequestBody @Valid ItemOrdemServicoRequest req) {
        return service.adicionarItem(id, req);
    }

    @DeleteMapping("/{id}/itens/{itemId}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void removerItem(@PathVariable UUID id, @PathVariable UUID itemId) {
        service.removerItem(id, itemId);
    }

    @PutMapping("/{id}/iniciar")
    public OrdemServicoResponse iniciar(@PathVariable UUID id) {
        return service.iniciar(id);
    }

    @PutMapping("/{id}/concluir")
    public OrdemServicoResponse concluir(@PathVariable UUID id,
                                          @RequestBody(required = false) ConcluirOrdemRequest req) {
        return service.concluir(id, req != null ? req : new ConcluirOrdemRequest(null, null, null));
    }

    @PutMapping("/{id}/cancelar")
    public OrdemServicoResponse cancelar(@PathVariable UUID id) {
        return service.cancelar(id);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deletar(@PathVariable UUID id) {
        service.deletar(id);
    }
}
```

---

## Frontend

`frontend/src/pages/manutencao/ManutencaoPage.tsx`

A página implementa paginação server-side (20 itens/página), controles de filtro que reiniciam `page` para 0, e modais inline sem importar do sistema de UI compartilhado.

```tsx
import { useState, useMemo } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import api from '../../services/api';
import type { Equipamento, ManutencaoKpis, OrdemServico, StatusOrdem, TipoManutencao, ItemOrdemServico } from '../../types';
import { Wrench, Clock, DollarSign, AlertTriangle, Plus, X, CheckCircle, Play, Ban, Trash2, ChevronDown, ChevronUp, ChevronsUpDown, Package } from 'lucide-react';

const fmt = (v: number | null | undefined) =>
  v == null ? '—' : new Intl.NumberFormat('pt-BR', { style: 'currency', currency: 'BRL' }).format(v);

const fmtDate = (d: string | undefined) =>
  d ? new Date(d + 'T00:00:00').toLocaleDateString('pt-BR') : '—';

const fmtN = (v: number | null | undefined, dec = 1) =>
  v == null ? '—' : v.toFixed(dec).replace('.', ',');

const STATUS_LABEL: Record<StatusOrdem, string> = {
  ABERTA: 'Aberta', EM_ANDAMENTO: 'Em Andamento', CONCLUIDA: 'Concluída', CANCELADA: 'Cancelada',
};
const STATUS_CLS: Record<StatusOrdem, string> = {
  ABERTA: 'bg-yellow-100 text-yellow-800',
  EM_ANDAMENTO: 'bg-blue-100 text-blue-800',
  CONCLUIDA: 'bg-emerald-100 text-emerald-800',
  CANCELADA: 'bg-slate-200 text-slate-600',
};
const TIPO_LABEL: Record<TipoManutencao, string> = { PREVENTIVA: 'Preventiva', CORRETIVA: 'Corretiva' };
const TIPO_CLS: Record<TipoManutencao, string> = {
  PREVENTIVA: 'bg-cyan-100 text-cyan-800',
  CORRETIVA: 'bg-orange-100 text-orange-800',
};

function StatusBadge({ status }: { status: StatusOrdem }) {
  return <span className={`px-2 py-0.5 rounded-full text-xs font-medium ${STATUS_CLS[status]}`}>{STATUS_LABEL[status]}</span>;
}
function TipoBadge({ tipo }: { tipo: TipoManutencao }) {
  return <span className={`px-2 py-0.5 rounded-full text-xs font-medium ${TIPO_CLS[tipo]}`}>{TIPO_LABEL[tipo]}</span>;
}

type SortDir = 'asc' | 'desc';
function SortIcon({ col, sortKey, dir }: { col: string; sortKey: string; dir: SortDir }) {
  if (col !== sortKey) return <ChevronsUpDown size={12} className="text-slate-400" />;
  return dir === 'asc' ? <ChevronUp size={12} className="text-blue-600" /> : <ChevronDown size={12} className="text-blue-600" />;
}

function KpiCard({ label, value, icon: Icon, color }: { label: string; value: string | number; icon: React.ElementType; color: string }) {
  return (
    <div className="bg-white rounded-xl shadow-sm border border-slate-100 p-5 flex items-center gap-4">
      <div className={`p-3 rounded-xl ${color}`}><Icon size={22} className="text-white" /></div>
      <div>
        <p className="text-2xl font-bold text-slate-800">{value}</p>
        <p className="text-sm text-slate-500">{label}</p>
      </div>
    </div>
  );
}

function Modal({ title, onClose, children }: { title: string; onClose: () => void; children: React.ReactNode }) {
  return (
    <div className="fixed inset-0 bg-black/50 flex items-center justify-center z-50 p-4">
      <div className="bg-white rounded-2xl shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto">
        <div className="flex items-center justify-between p-5 border-b">
          <h3 className="text-lg font-bold text-slate-800">{title}</h3>
          <button onClick={onClose} className="p-2 hover:bg-slate-100 rounded-lg"><X size={18} /></button>
        </div>
        <div className="p-5">{children}</div>
      </div>
    </div>
  );
}

function Input({ label, ...props }: { label: string } & React.InputHTMLAttributes<HTMLInputElement>) {
  return (
    <div>
      <label className="block text-sm font-medium text-slate-700 mb-1">{label}</label>
      <input {...props} className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
    </div>
  );
}

function Select({ label, children, ...props }: { label: string } & React.SelectHTMLAttributes<HTMLSelectElement>) {
  return (
    <div>
      <label className="block text-sm font-medium text-slate-700 mb-1">{label}</label>
      <select {...props} className="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
        {children}
      </select>
    </div>
  );
}

interface OsForm {
  equipamentoId: string; tipo: TipoManutencao; descricao: string;
  responsavel: string; dataAbertura: string; horimetroAbertura: string;
  custoMaoObra: string; observacoes: string;
}
const emptyForm = (): OsForm => ({
  equipamentoId: '', tipo: 'CORRETIVA', descricao: '', responsavel: '',
  dataAbertura: new Date().toISOString().slice(0, 10),
  horimetroAbertura: '', custoMaoObra: '0', observacoes: '',
});
interface ItemForm { produtoEstoqueId: string; descricaoPeca: string; quantidade: string; custoUnitario: string; }
const emptyItemForm = (): ItemForm => ({ produtoEstoqueId: '', descricaoPeca: '', quantidade: '1', custoUnitario: '0' });

export default function ManutencaoPage() {
  const qc = useQueryClient();

  // Filtros server-side
  const [filterStatus, setFilterStatus] = useState<string>('');
  const [filterEquip, setFilterEquip] = useState<string>('');
  const [filterInicio, setFilterInicio] = useState('');
  const [filterFim, setFilterFim] = useState('');
  const [page, setPage] = useState(0);  // paginação server-side

  // Sort local (sobre a página atual)
  const [sortKey, setSortKey] = useState('dataAbertura');
  const [sortDir, setSortDir] = useState<SortDir>('desc');

  // Modais
  const [showOsModal, setShowOsModal] = useState(false);
  const [showDetailModal, setShowDetailModal] = useState<OrdemServico | null>(null);
  const [showConcluirModal, setShowConcluirModal] = useState<OrdemServico | null>(null);
  const [editingOs, setEditingOs] = useState<OrdemServico | null>(null);
  const [form, setForm] = useState<OsForm>(emptyForm());
  const [itemForm, setItemForm] = useState<ItemForm>(emptyItemForm());
  const [showItemForm, setShowItemForm] = useState(false);
  const [concluirForm, setConcluirForm] = useState({
    dataConclusao: new Date().toISOString().slice(0, 10),
    horimetroConclusao: '', horasParado: '',
  });
  const [expandedItems, setExpandedItems] = useState(false);

  // Query KPIs
  const kpisQuery = useQuery<ManutencaoKpis>({
    queryKey: ['manutencao-kpis'],
    queryFn: () => api.get('/api/v1/ordens-servico/kpis').then(r => r.data),
  });

  // Query lista paginada server-side (page size = 20)
  const params = new URLSearchParams({ page: String(page), size: '20', sort: 'dataAbertura,desc' });
  if (filterStatus) params.set('status', filterStatus);
  if (filterEquip) params.set('equipamentoId', filterEquip);
  if (filterInicio) params.set('inicio', filterInicio);
  if (filterFim) params.set('fim', filterFim);

  const osQuery = useQuery<{ content: OrdemServico[]; totalPages: number; totalElements: number }>({
    queryKey: ['ordens-servico', filterStatus, filterEquip, filterInicio, filterFim, page],
    queryFn: () => api.get(`/api/v1/ordens-servico?${params}`).then(r => r.data),
  });

  const equipQuery = useQuery<Equipamento[]>({
    queryKey: ['equipamentos-all'],
    queryFn: () => api.get('/api/v1/equipamentos?size=200').then(r => r.data.content ?? r.data),
  });

  const produtosQuery = useQuery<{ content: Array<{ id: string; codigo: string; nome: string; valorUnitario: number }> }>({
    queryKey: ['produtos-estoque-select'],
    queryFn: () => api.get('/api/v1/estoque/produtos?size=200').then(r => r.data),
    enabled: showDetailModal !== null,
  });

  const invalidate = () => {
    qc.invalidateQueries({ queryKey: ['ordens-servico'] });
    qc.invalidateQueries({ queryKey: ['manutencao-kpis'] });
    qc.invalidateQueries({ queryKey: ['equipamentos-all'] });
  };

  const criarMut = useMutation({
    mutationFn: (body: object) => api.post('/api/v1/ordens-servico', body),
    onSuccess: () => { invalidate(); closeOsModal(); },
  });
  const atualizarMut = useMutation({
    mutationFn: ({ id, body }: { id: string; body: object }) => api.put(`/api/v1/ordens-servico/${id}`, body),
    onSuccess: () => { invalidate(); closeOsModal(); },
  });
  const iniciarMut = useMutation({
    mutationFn: (id: string) => api.put(`/api/v1/ordens-servico/${id}/iniciar`),
    onSuccess: () => invalidate(),
  });
  const concluirMut = useMutation({
    mutationFn: ({ id, body }: { id: string; body: object }) => api.put(`/api/v1/ordens-servico/${id}/concluir`, body),
    onSuccess: () => { invalidate(); setShowConcluirModal(null); },
  });
  const cancelarMut = useMutation({
    mutationFn: (id: string) => api.put(`/api/v1/ordens-servico/${id}/cancelar`),
    onSuccess: () => invalidate(),
  });
  const deletarMut = useMutation({
    mutationFn: (id: string) => api.delete(`/api/v1/ordens-servico/${id}`),
    onSuccess: () => invalidate(),
  });
  const addItemMut = useMutation({
    mutationFn: ({ osId, body }: { osId: string; body: object }) => api.post(`/api/v1/ordens-servico/${osId}/itens`, body),
    onSuccess: (_, { osId }) => {
      qc.invalidateQueries({ queryKey: ['ordens-servico'] });
      qc.invalidateQueries({ queryKey: ['manutencao-kpis'] });
      api.get(`/api/v1/ordens-servico/${osId}`).then(r => setShowDetailModal(r.data));
      setItemForm(emptyItemForm());
      setShowItemForm(false);
    },
  });
  const removeItemMut = useMutation({
    mutationFn: ({ osId, itemId }: { osId: string; itemId: string }) => api.delete(`/api/v1/ordens-servico/${osId}/itens/${itemId}`),
    onSuccess: (_, { osId }) => {
      qc.invalidateQueries({ queryKey: ['ordens-servico'] });
      api.get(`/api/v1/ordens-servico/${osId}`).then(r => setShowDetailModal(r.data));
    },
  });

  function openCreate() { setEditingOs(null); setForm(emptyForm()); setShowOsModal(true); }
  function openEdit(os: OrdemServico) {
    setEditingOs(os);
    setForm({
      equipamentoId: os.equipamentoId, tipo: os.tipo, descricao: os.descricao,
      responsavel: os.responsavel ?? '', dataAbertura: os.dataAbertura,
      horimetroAbertura: os.horimetroAbertura != null ? String(os.horimetroAbertura) : '',
      custoMaoObra: String(os.custoMaoObra), observacoes: os.observacoes ?? '',
    });
    setShowOsModal(true);
  }
  function closeOsModal() { setShowOsModal(false); setEditingOs(null); }

  function submitOs(e: React.FormEvent) {
    e.preventDefault();
    const body = {
      equipamentoId: form.equipamentoId, tipo: form.tipo, descricao: form.descricao,
      responsavel: form.responsavel || null, dataAbertura: form.dataAbertura,
      horimetroAbertura: form.horimetroAbertura ? Number(form.horimetroAbertura) : null,
      custoMaoObra: Number(form.custoMaoObra) || 0, observacoes: form.observacoes || null,
    };
    if (editingOs) atualizarMut.mutate({ id: editingOs.id, body });
    else criarMut.mutate(body);
  }

  function submitItem(e: React.FormEvent) {
    e.preventDefault();
    if (!showDetailModal) return;
    addItemMut.mutate({
      osId: showDetailModal.id,
      body: {
        produtoEstoqueId: itemForm.produtoEstoqueId || null,
        descricaoPeca: itemForm.descricaoPeca,
        quantidade: Number(itemForm.quantidade),
        custoUnitario: Number(itemForm.custoUnitario),
      },
    });
  }

  function onProdutoSelect(produtoId: string) {
    const prod = produtosQuery.data?.content.find(p => p.id === produtoId);
    if (prod) {
      setItemForm(f => ({ ...f, produtoEstoqueId: produtoId, descricaoPeca: prod.nome, custoUnitario: String(prod.valorUnitario) }));
    } else {
      setItemForm(f => ({ ...f, produtoEstoqueId: '' }));
    }
  }

  function toggleSort(key: string) {
    if (sortKey === key) setSortDir(d => d === 'asc' ? 'desc' : 'asc');
    else { setSortKey(key); setSortDir('asc'); }
  }

  const kpis = kpisQuery.data;
  const os = osQuery.data;
  const equips = equipQuery.data ?? [];
  const produtos = produtosQuery.data?.content ?? [];
  const isEditavel = (s: StatusOrdem) => s === 'ABERTA' || s === 'EM_ANDAMENTO';

  const sortedOs = useMemo(() => {
    const content = os?.content ?? [];
    return [...content].sort((a, b) => {
      const k = sortKey as keyof OrdemServico;
      const av = String(a[k] ?? '');
      const bv = String(b[k] ?? '');
      return sortDir === 'asc'
        ? av.localeCompare(bv, 'pt-BR', { numeric: true })
        : bv.localeCompare(av, 'pt-BR', { numeric: true });
    });
  }, [os, sortKey, sortDir]);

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
      <div>
        <h1 className="text-2xl font-bold text-gray-900">Manutenção</h1>
        <p className="text-slate-500 text-sm mt-1">Ordens de serviço — preventiva e corretiva</p>
      </div>

      {/* KPIs */}
      <div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <KpiCard label="Em Manutenção" value={kpis?.equipamentosEmManutencao ?? 0} icon={Wrench} color="bg-amber-500" />
        <KpiCard label="OS Abertas / Em Andamento" value={kpis?.osAbertasEmAndamento ?? 0} icon={AlertTriangle} color="bg-yellow-500" />
        <KpiCard label="Custo no Período" value={fmt(kpis?.custoTotalPeriodo ?? 0)} icon={DollarSign} color="bg-red-500" />
        <KpiCard label="Tempo Médio Parado" value={kpis?.tempoMedioParadoHoras != null ? `${fmtN(kpis.tempoMedioParadoHoras)}h` : '—'} icon={Clock} color="bg-slate-500" />
      </div>

      {/* Filtros + botão Nova OS */}
      <div className="flex flex-wrap gap-3 items-end bg-white rounded-xl border border-slate-200 p-4">
        <div>
          <label className="block text-xs text-slate-500 mb-1">Status</label>
          <select value={filterStatus} onChange={e => { setFilterStatus(e.target.value); setPage(0); }}
            className="border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
            <option value="">Todos</option>
            {(['ABERTA', 'EM_ANDAMENTO', 'CONCLUIDA', 'CANCELADA'] as StatusOrdem[]).map(s =>
              <option key={s} value={s}>{STATUS_LABEL[s]}</option>)}
          </select>
        </div>
        <div>
          <label className="block text-xs text-slate-500 mb-1">Equipamento</label>
          <select value={filterEquip} onChange={e => { setFilterEquip(e.target.value); setPage(0); }}
            className="border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500">
            <option value="">Todos</option>
            {equips.map(e => <option key={e.id} value={e.id}>{e.codigo} — {e.modelo}</option>)}
          </select>
        </div>
        <div>
          <label className="block text-xs text-slate-500 mb-1">Abertura de</label>
          <input type="date" value={filterInicio} onChange={e => { setFilterInicio(e.target.value); setPage(0); }}
            className="border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
        </div>
        <div>
          <label className="block text-xs text-slate-500 mb-1">até</label>
          <input type="date" value={filterFim} onChange={e => { setFilterFim(e.target.value); setPage(0); }}
            className="border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
        </div>
        <button onClick={openCreate}
          className="ml-auto flex items-center gap-2 px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium rounded-lg">
          <Plus size={16} /> Nova OS
        </button>
      </div>

      {/* Tabela com paginação */}
      <div className="bg-white rounded-xl border border-slate-200 overflow-hidden">
        {osQuery.isLoading ? (
          <div className="flex justify-center py-12"><div className="w-8 h-8 border-2 border-blue-500 border-t-transparent rounded-full animate-spin" /></div>
        ) : !os?.content.length ? (
          <div className="text-center py-12 text-slate-500 text-sm">Nenhuma ordem de serviço encontrada.</div>
        ) : (
          <>
            <div className="overflow-x-auto">
              <table className="w-full text-sm">
                <thead>
                  <tr className="border-b border-slate-200 text-slate-500 text-xs uppercase tracking-wide bg-slate-50">
                    {thL('numero', '#OS')}
                    {thL('equipamentoCodigo', 'Equipamento')}
                    {thL('tipo', 'Tipo')}
                    {thL('descricao', 'Descrição')}
                    {thL('status', 'Status')}
                    {thR('dataAbertura', 'Abertura')}
                    {thR('horasParado', 'Horas Parado')}
                    {thR('custoTotal', 'Custo Total')}
                    <th className="px-4 py-3 text-center">Ações</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-slate-100">
                  {sortedOs.map(o => (
                    <tr key={o.id} className="hover:bg-slate-50">
                      <td className="px-4 py-3 font-mono font-bold text-blue-600">OS-{String(o.numero).padStart(3, '0')}</td>
                      <td className="px-4 py-3">
                        <div className="font-medium text-slate-800">{o.equipamentoCodigo}</div>
                        <div className="text-slate-500 text-xs">{o.equipamentoModelo}</div>
                      </td>
                      <td className="px-4 py-3"><TipoBadge tipo={o.tipo} /></td>
                      <td className="px-4 py-3 text-slate-700 max-w-xs truncate">{o.descricao}</td>
                      <td className="px-4 py-3"><StatusBadge status={o.status} /></td>
                      <td className="px-4 py-3 text-right text-slate-600">{fmtDate(o.dataAbertura)}</td>
                      <td className="px-4 py-3 text-right text-slate-600">{o.horasParado != null ? `${fmtN(o.horasParado)}h` : '—'}</td>
                      <td className="px-4 py-3 text-right font-medium text-slate-800">{fmt(o.custoTotal)}</td>
                      <td className="px-4 py-3">
                        <div className="flex items-center justify-center gap-1">
                          <button onClick={() => { setShowDetailModal(o); setShowItemForm(false); setItemForm(emptyItemForm()); setExpandedItems(true); }}
                            className="p-1.5 hover:bg-blue-50 text-blue-600 rounded-lg" title="Detalhes / Itens">
                            <Wrench size={14} />
                          </button>
                          {isEditavel(o.status) && (
                            <button onClick={() => openEdit(o)} className="p-1.5 hover:bg-slate-100 text-slate-600 rounded-lg" title="Editar">
                              <Package size={14} />
                            </button>
                          )}
                          {o.status === 'ABERTA' && (
                            <button onClick={() => iniciarMut.mutate(o.id)} className="p-1.5 hover:bg-blue-50 text-blue-500 rounded-lg" title="Iniciar">
                              <Play size={14} />
                            </button>
                          )}
                          {isEditavel(o.status) && (
                            <button onClick={() => { setShowConcluirModal(o); setConcluirForm({ dataConclusao: new Date().toISOString().slice(0, 10), horimetroConclusao: '', horasParado: '' }); }}
                              className="p-1.5 hover:bg-emerald-50 text-emerald-600 rounded-lg" title="Concluir">
                              <CheckCircle size={14} />
                            </button>
                          )}
                          {isEditavel(o.status) && (
                            <button onClick={() => { if (confirm('Cancelar esta OS?')) cancelarMut.mutate(o.id); }}
                              className="p-1.5 hover:bg-red-50 text-red-500 rounded-lg" title="Cancelar">
                              <Ban size={14} />
                            </button>
                          )}
                          {o.status === 'ABERTA' && (
                            <button onClick={() => { if (confirm('Excluir esta OS?')) deletarMut.mutate(o.id); }}
                              className="p-1.5 hover:bg-red-50 text-red-500 rounded-lg" title="Excluir">
                              <Trash2 size={14} />
                            </button>
                          )}
                        </div>
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
            {/* Paginação server-side */}
            {(os.totalPages ?? 1) > 1 && (
              <div className="flex justify-center gap-2 py-4 border-t border-slate-100">
                <button disabled={page === 0} onClick={() => setPage(p => p - 1)}
                  className="px-3 py-1 text-sm border border-slate-300 rounded-lg disabled:opacity-40">Anterior</button>
                <span className="px-3 py-1 text-sm text-slate-600">{page + 1} / {os.totalPages}</span>
                <button disabled={page + 1 >= os.totalPages} onClick={() => setPage(p => p + 1)}
                  className="px-3 py-1 text-sm border border-slate-300 rounded-lg disabled:opacity-40">Próxima</button>
              </div>
            )}
          </>
        )}
      </div>

      {/* Modal Criar/Editar OS (omitido por brevidade — ver código completo no arquivo fonte) */}
      {/* Modal Detalhes + Itens */}
      {/* Modal Concluir OS */}
    </div>
  );
}
```

**Nota:** Os 3 modais (criar/editar OS, detalhes + itens, concluir OS) foram omitidos acima por brevidade — o código completo está em `/home/junior/erp-locacao/frontend/src/pages/manutencao/ManutencaoPage.tsx`. A lógica dos modais inclui: formulário de OS com textarea para descrição, modal de itens com tabela expansível e formulário inline de adição de peça, modal de conclusão com validação de estoque.

---

## Regras de negócio

- **numero:** gerado pela sequence `os_numero_seq`. `@Generated` + `insertable=false, updatable=false`. Após `repo.save(os)`, é **obrigatório** fazer `saved = repo.findById(saved.getId()).orElseThrow()` para obter o numero.
- **Criação:** status inicial sempre `ABERTA`. Equipamento muda para `MANUTENCAO`.
- **Iniciar:** apenas `ABERTA → EM_ANDAMENTO`.
- **Concluir:** `ABERTA` ou `EM_ANDAMENTO → CONCLUIDA`. Para cada item com `produtoEstoque != null`: valida estoque, subtrai quantidade, cria `MovimentacaoEstoque` (SAIDA) com motivo `"OS #N — descrição"`.
- **Cancelar/Deletar:** libera o equipamento para `DISPONIVEL` somente se não há outras OS `ABERTA` ou `EM_ANDAMENTO` para o mesmo equipamento.
- **Liberação do equipamento:** conta com `countByEquipamentoIdAndStatusIn(ABERTA, EM_ANDAMENTO)`. Se o resultado for `<= 1` E o status atual da OS sendo fechada for `ABERTA` ou `EM_ANDAMENTO`, então libera.
- **Edição:** permitida apenas para OS com status `ABERTA` ou `EM_ANDAMENTO`.
- **Exclusão:** permitida apenas para OS `ABERTA`.
- **custoTotal** no response = `custoMaoObra + soma(item.quantidade × item.custoUnitario)`.
- Paginação server-side: `@PageableDefault(size = 20, sort = "dataAbertura")`. Frontend gerencia estado `page` e reseta para 0 ao mudar filtros.
- **Sidebar:** módulo removido do menu lateral a pedido do cliente — não recolocar sem solicitação.

---

## Arquivos a criar

```
backend/src/main/resources/db/migration/V15__create_ordem_servico.sql
backend/src/main/java/br/com/erplocacao/domain/enums/TipoManutencao.java
backend/src/main/java/br/com/erplocacao/domain/enums/StatusOrdem.java
backend/src/main/java/br/com/erplocacao/domain/entity/OrdemServico.java
backend/src/main/java/br/com/erplocacao/domain/entity/ItemOrdemServico.java
backend/src/main/java/br/com/erplocacao/domain/repository/OrdemServicoRepository.java
backend/src/main/java/br/com/erplocacao/domain/repository/ItemOrdemServicoRepository.java
backend/src/main/java/br/com/erplocacao/dto/request/OrdemServicoRequest.java
backend/src/main/java/br/com/erplocacao/dto/request/ItemOrdemServicoRequest.java
backend/src/main/java/br/com/erplocacao/dto/request/ConcluirOrdemRequest.java
backend/src/main/java/br/com/erplocacao/dto/response/OrdemServicoResponse.java
backend/src/main/java/br/com/erplocacao/dto/response/ItemOrdemServicoResponse.java
backend/src/main/java/br/com/erplocacao/dto/response/ManutencaoKpisResponse.java
backend/src/main/java/br/com/erplocacao/service/OrdemServicoService.java
backend/src/main/java/br/com/erplocacao/controller/OrdemServicoController.java
frontend/src/pages/manutencao/ManutencaoPage.tsx
```
