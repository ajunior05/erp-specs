# Seeds do Banco de Dados — ERP Locação de Máquinas Pesadas

Os seeds são arquivos Flyway versionados organizados em três diretórios.
O Flyway carrega apenas os diretórios configurados no profile ativo.

---

## Tabela: qual seed roda em qual profile

| Arquivo | Diretório | Profile(s) | Conteúdo |
|---------|-----------|------------|---------|
| `V50__seed_admin_usuario.sql` | `seed/common` | dev, hml, **prod** | Usuário admin |
| `V51__seed_permissoes.sql` | `seed/common` | dev, hml, **prod** | Permissões por role |
| `V52__seed_configuracao_empresa.sql` | `seed/common` | dev, hml, **prod** | Config inicial da empresa |
| `V100__seed_cargos.sql` | `seed/dev` | dev | 10 cargos reais |
| `V101__seed_funcionarios.sql` | `seed/dev` | dev | 33 funcionários |
| `V102__seed_equipamentos.sql` | `seed/dev` | dev | 25 equipamentos |
| `V103__seed_obras.sql` | `seed/dev` | dev | 4 obras |
| `V104__seed_contratos.sql` | `seed/dev` | dev | 13 contratos |
| `V105__seed_usuarios_extra.sql` | `seed/dev` | dev | operador + financeiro |
| `V100__seed_cargos.sql` | `seed/hml` | hml | Mesmos 10 cargos |
| `V101__seed_equipamentos.sql` | `seed/hml` | hml | Mesmos 25 equipamentos |
| `V102__seed_obra_exemplo.sql` | `seed/hml` | hml | 1 obra (R2X) |
| `V103__seed_contrato_exemplo.sql` | `seed/hml` | hml | 1 contrato exemplo |

> Os arquivos de dev e hml têm o mesmo número de versão (`V100`, `V101`, …)
> mas estão em diretórios separados — o Flyway trata cada `(diretório, versão)`
> como namespace independente, desde que os dois diretórios não sejam
> carregados simultaneamente.

---

## Seeds Comuns (rodam em todos os profiles)

### V50 — Usuário admin inicial

```sql
-- Senha padrão: Admin@123 (bcrypt cost 10).
-- Trocar via tela de Usuários antes de qualquer uso em produção.
INSERT INTO usuario (username, password_hash, ativo)
VALUES ('admin', '$2b$10$Gs3JGqIpK2b3p.w5FQ0HuuV2io74zWPOOz4YjJqpA2LG2IxA.h9Wi', true);

INSERT INTO usuario_roles (usuario_id, role)
SELECT id, 'ADMIN' FROM usuario WHERE username = 'admin';
```

**Usuários e senhas criados:**

| Username | Senha padrão | Role | Profile |
|----------|-------------|------|---------|
| `admin` | `Admin@123` | ADMIN | todos |
| `operador` | `Admin@123` | OPERADOR | dev |
| `financeiro` | `Admin@123` | FINANCEIRO | dev |

O hash `$2b$10$Gs3JGqIpK2b3p.w5FQ0HuuV2io74zWPOOz4YjJqpA2LG2IxA.h9Wi`
corresponde a `Admin@123` com bcrypt cost 10.

---

### V51 — Permissões por módulo

```sql
INSERT INTO permissao_modulo (role, modulo, ativo) VALUES
-- ADMIN: acesso total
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

-- OPERADOR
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

-- FINANCEIRO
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

### V52 — Configuração inicial da empresa

```sql
INSERT INTO configuracao_empresa (id, nome_empresa, subtitulo, logo_url)
VALUES (1, 'ERP Locação', 'Máquinas Pesadas',
'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAzNCAzNCI+CiAgPHJlY3Qgd2lkdGg9IjM0IiBoZWlnaHQ9IjM0IiByeD0iOCIgZmlsbD0iIzNiODJmNiIvPgogIDxyZWN0IHg9IjkiIHk9IjEwIiB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHJ4PSIxIiBmaWxsPSJub25lIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjEuOCIvPgogIDxwYXRoIGQ9Ik03IDExIEwxNyA0IEwyNyAxMSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIxLjgiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz4KICA8cmVjdCB4PSIxNCIgeT0iMTkiIHdpZHRoPSI2IiBoZWlnaHQ9IjciIHJ4PSIwLjUiIGZpbGw9IndoaXRlIiBvcGFjaXR5PSIwLjkiLz4KICA8cmVjdCB4PSIxMCIgeT0iMTMiIHdpZHRoPSI0IiBoZWlnaHQ9IjMiIHJ4PSIwLjUiIGZpbGw9IndoaXRlIiBvcGFjaXR5PSIwLjc1Ii8+CiAgPHJlY3QgeD0iMjAiIHk9IjEzIiB3aWR0aD0iNCIgaGVpZ2h0PSIzIiByeD0iMC41IiBmaWxsPSJ3aGl0ZSIgb3BhY2l0eT0iMC43NSIvPgo8L3N2Zz4K');
```

O valor de `logo_url` é um SVG inline (ícone de prédio azul) codificado em base64.

---

## Seeds de Desenvolvimento (`seed/dev`)

### V100 — Cargos (dev)

```sql
INSERT INTO cargo (nome, nivel, salario_base, vale_transporte_dia, vale_refeicao_dia,
                   plano_de_saude, plano_odonto, seguro_vida, regime,
                   perc_inss_patronal, perc_rat_fap, perc_terceiros)
VALUES
  ('Jovem Aprendiz',                   '1', 760.00,    20.00, 0.00,  0,      0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Motorista',                        '1', 2687.65,   30.00, 0.00,  0,      0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Operador de Máquinas Pesadas I',   '1', 3295.60,   30.00, 25.00, 0,      0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Motorista III',                    '3', 3302.97,   30.00, 0.00,  0,      0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Operador de Máquinas Pesadas II',  '2', 4134.86,   30.00, 25.00, 0,      0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Assistente de Mecânico',           '2', 4134.86,   30.00, 0.00,  468.00, 0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Operador de Máquinas Pesadas III', '3', 4600.27,   30.00, 25.00, 0,      0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Analista de Logística Sênior',     'S', 5529.44,   0.00,  0.00,  425.75, 0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Técnico Mecânico',                 'S', 5800.00,   40.00, 0.00,  608.63, 0, 0, 'CLT', 0.20, 0.03, 0.058),
  ('Gerente de Logística',             'G', 10500.00,  0.00,  0.00,  0,      0, 0, 'PJ',  0.00, 0.00, 0.000);
```

---

### V101 — Funcionários (dev)

```sql
-- CLT: cpf preenchido, cnpj null
INSERT INTO funcionario (nome_completo, cpf, matricula, data_admissao, status, tipo_regime, cargo_id) VALUES
  ('BRUNO DE SA CASSERES',               '000.000.001-00','MAT001','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista')),
  ('CARLOS MULLER PESSANHA',             '000.000.002-00','MAT002','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista')),
  ('FLAVIO PEREIRA DE FREITAS',          '000.000.003-00','MAT003','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista')),
  ('HELIO BERNARDO DE SOUZA',            '000.000.004-00','MAT004','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista')),
  ('JOCEIR ALMEIDA DA SILVA',            '000.000.005-00','MAT005','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista')),
  ('LEANDRO WERNECK DA ROCHA',           '000.000.006-00','MAT006','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista')),
  ('PAULO ROBERTO GOMES SALOIO',         '000.000.007-00','MAT007','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista')),
  ('WAGNER SANTANA KAPLER',              '000.000.008-00','MAT008','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista')),
  ('MARCOS RIVA MARQUES DOS SANTOS',     '000.000.009-00','MAT009','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Motorista III')),
  ('CARLOS ROBERTO DA SILVA',            '000.000.010-00','MAT010','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('CLAUDIOVANI DOS SANTOS ROSA JUNIOR', '000.000.011-00','MAT011','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('ETEVALDO PAULO DA SILVA',            '000.000.012-00','MAT012','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('FELIPE DE ALMEIDA REIS',             '000.000.013-00','MAT013','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('HEITOR BEZERRA GOMES',               '000.000.014-00','MAT014','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('JOSE CARDOSO DE ALBUQUERQUE FILHO',  '000.000.015-00','MAT015','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('MARCIO SANTOS DA SILVA',             '000.000.016-00','MAT016','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('RODRIGO MACHADO DE ALMEIDA',         '000.000.017-00','MAT017','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('WILLIAN DE SOUZA',                   '000.000.018-00','MAT018','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas I')),
  ('EDUARDO CORREA SARAIVA',             '000.000.019-00','MAT019','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas II')),
  ('EDVALDO FERREIRA RODRIGUES',         '000.000.020-00','MAT020','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas II')),
  ('GEONICO DA SILVA ANDRADE',           '000.000.021-00','MAT021','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas II')),
  ('IVAN NUNES PACHECO',                 '000.000.022-00','MAT022','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas II')),
  ('LUIZ ALFREDO DE SOUZA NOGUEIRA',     '000.000.023-00','MAT023','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas II')),
  ('MAYCON ANTONIO DE OLIVEIRA',         '000.000.024-00','MAT024','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas II')),
  ('OSEIAS MELO DOS SANTOS',             '000.000.025-00','MAT025','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas II')),
  ('RONALDO AVACIL LASSECK DE CARVALHO', '000.000.026-00','MAT026','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas II')),
  ('DIOGO AURELIO LIMA DE SOUZA',        '000.000.027-00','MAT027','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Assistente de Mecânico')),
  ('EDMILSON XAVIER DOS SANTOS',         '000.000.028-00','MAT028','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas III')),
  ('EVERTON MIRANDA FERREIRA',           '000.000.029-00','MAT029','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas III')),
  ('JAILSON GOMES',                      '000.000.030-00','MAT030','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Operador de Máquinas Pesadas III')),
  ('PHELIPE BANDEIRA DIAS',              '000.000.031-00','MAT031','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Analista de Logística Sênior')),
  ('RONIEL OLIVEIRA FERREIRA',           '000.000.032-00','MAT032','2020-01-01','ATIVO','CLT',(SELECT id FROM cargo WHERE nome='Técnico Mecânico'));

-- PJ: cnpj preenchido, cpf null
INSERT INTO funcionario (nome_completo, cnpj, matricula, data_admissao, status, tipo_regime, cargo_id) VALUES
  ('FERNANDO WALTER MOREIRA MACHADO', '00.000.000/0001-33','MAT033','2020-01-01','ATIVO','PJ',(SELECT id FROM cargo WHERE nome='Gerente de Logística'));
```

---

### V102 — Equipamentos (dev)

```sql
INSERT INTO equipamento (codigo, categoria, tipo, fabricante, modelo,
                         ano_fabricacao, numero_serie, valor_compra, data_aquisicao, status)
VALUES
  ('E03','EQUIPAMENTO','MINI_ESCAVADEIRA',  'KUBOTA',       'U-50-5',             2014,'71000',              153000,'2014-01-01','MANUTENCAO'),
  ('E04','EQUIPAMENTO','RETROESCAVADEIRA',  'CASE',         '580 N 4x4 CAB',      2012,'NCAH07015',          205000,'2012-01-01','LOCADO'),
  ('E05','EQUIPAMENTO','RETROESCAVADEIRA',  'JCB',          '3CX 4x4',            2016,'1279027',            112000,'2016-01-01','DISPONIVEL'),
  ('E06','EQUIPAMENTO','ESCAVADEIRA',       'JCB',          'JS200',              2015,'1633910',            380000,'2015-01-01','LOCADO'),
  ('E07','EQUIPAMENTO','RETROESCAVADEIRA',  'JCB',          '3C',                 2014,'241953',             160000,'2014-01-01','LOCADO'),
  ('E08','EQUIPAMENTO','RETROESCAVADEIRA',  'JCB',          '3C',                 2014,'241954',             160000,'2014-01-01','LOCADO'),
  ('E09','EQUIPAMENTO','MINI_ESCAVADEIRA',  'YANMAR',       'VIO35-6B',           2019,'BF899',              252126,'2019-01-01','DISPONIVEL'),
  ('E10','EQUIPAMENTO','RETROESCAVADEIRA',  'JOHN DEERE',   '310L 4x4',           2020,'1BZ310LAALD003356',  218000,'2020-01-01','LOCADO'),
  ('E11','EQUIPAMENTO','RETROESCAVADEIRA',  'JOHN DEERE',   '310L 4x4',           2020,'1BZ310LATLD003428',  218000,'2020-01-01','LOCADO'),
  ('E12','EQUIPAMENTO','MINI_CARREGADEIRA', 'JCB',          'SSL 190',            2020,'3224382',            168000,'2020-01-01','DISPONIVEL'),
  ('E13','EQUIPAMENTO','ESCAVADEIRA',       'JCB',          'JS210',              2020,'2797628',            415000,'2020-01-01','LOCADO'),
  ('E14','EQUIPAMENTO','ESCAVADEIRA',       'JCB',          'JS130 LC',           2020,'2847397',            365000,'2020-01-01','LOCADO'),
  ('E15','EQUIPAMENTO','RETROESCAVADEIRA',  'JCB',          '3CX',                2020,'2936147',            218000,'2020-01-01','LOCADO'),
  ('E16','EQUIPAMENTO','ROLO_COMPACTADOR',  'JCB',          '116D',               2023,'3264866',            555000,'2023-01-01','LOCADO'),
  ('E17','EQUIPAMENTO','TRATOR_ESTEIRA',    'CATERPILLAR',  'D5',                 2011,'WWW01196',            300000,'2011-01-01','PARADO'),
  ('E18','EQUIPAMENTO','RETROESCAVADEIRA',  'CATERPILLAR',  '416',                2025,'CAT0416LL9P14471',   465000,'2025-01-01','DISPONIVEL'),
  ('E19','EQUIPAMENTO','RETROESCAVADEIRA',  'CATERPILLAR',  '416',                2025,'CAT0416VL9P14502',   465000,'2025-01-01','LOCADO'),
  ('E20','EQUIPAMENTO','ESCAVADEIRA',       'XCMG',         'XE224',              2025,'XUG00225CSPAQ00519', 726000,'2025-01-01','DISPONIVEL'),
  ('E21','EQUIPAMENTO','ESCAVADEIRA',       'XCMG',         'XE225',              2025,'XUG00225JSPA00521',  726000,'2025-01-01','LOCADO'),
  ('E22','EQUIPAMENTO','RETROESCAVADEIRA',  'JCB',          '3CX 4x4',            2025,'E15042526',          375000,'2025-01-01','LOCADO'),
  ('E23','EQUIPAMENTO','MINI_ESCAVADEIRA',  'XCMG',         'XE35U',              2025,'XUGR035UCSKA06639',  300000,'2025-01-01','DISPONIVEL'),
  ('E24','EQUIPAMENTO','MINI_ESCAVADEIRA',  'XCMG',         'XE55DA',             2025,'XUGF0551JSKA10984',  350000,'2025-01-01','PARADO'),
  ('C02','CAMINHAO',   'CAMINHAO',          'MERCEDES-BENZ','1016 Carroceria',    2020,'9BM979076LB176045',  295000,'2020-01-01','DISPONIVEL'),
  ('C03','CAMINHAO',   'CAMINHAO',          'MERCEDES-BENZ','2426 Basculante',    2020,'9BM958164LB166508',  437000,'2020-01-01','LOCADO'),
  ('C04','CAMINHAO',   'CAMINHAO',          'MERCEDES-BENZ','2430 Prancha',       2020,'9BM958166LB179986',  383000,'2020-01-01','LOCADO');
```

---

### V103 — Obras (dev)

```sql
INSERT INTO obra_cliente (nome, localizacao, status) VALUES
  ('R2X',          'Campos dos Goytacazes - RJ', 'ATIVA'),
  ('Cabo Frio',    'Cabo Frio - RJ',             'ATIVA'),
  ('Nova Iguaçu',  'Nova Iguaçu - RJ',           'ATIVA'),
  ('Pátio Central','Rio de Janeiro - RJ',         'ATIVA');
```

---

### V104 — Contratos (dev)

```sql
INSERT INTO contrato_locacao (equipamento_id, obra_cliente_id, tipo_locacao,
                              data_inicio, data_fim, valor_mensal, modalidade, status)
VALUES
-- R2X
((SELECT id FROM equipamento WHERE codigo='E04'), (SELECT id FROM obra_cliente WHERE nome='R2X'),        'E_D',   '2025-01-01','2026-06-30', 18500.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E06'), (SELECT id FROM obra_cliente WHERE nome='R2X'),        'E_O_D', '2025-01-01','2026-06-30', 35000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E07'), (SELECT id FROM obra_cliente WHERE nome='R2X'),        'E_O_D', '2025-02-01','2026-07-31', 32000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E08'), (SELECT id FROM obra_cliente WHERE nome='R2X'),        'E_O_D', '2025-02-01','2026-07-31', 32000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E10'), (SELECT id FROM obra_cliente WHERE nome='R2X'),        'E_O_D', '2025-03-01','2026-08-31', 28000.00,'MENSAL','ATIVO'),
-- Cabo Frio
((SELECT id FROM equipamento WHERE codigo='E11'), (SELECT id FROM obra_cliente WHERE nome='Cabo Frio'),  'E_O_D', '2025-01-15','2026-06-14', 28000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E13'), (SELECT id FROM obra_cliente WHERE nome='Cabo Frio'),  'E_O_D', '2025-01-15','2026-06-14', 38000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E14'), (SELECT id FROM obra_cliente WHERE nome='Cabo Frio'),  'E_O_D', '2025-03-01','2026-06-10', 30000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E15'), (SELECT id FROM obra_cliente WHERE nome='Cabo Frio'),  'E_O_D', '2025-04-01','2026-06-07', 26000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='C03'), (SELECT id FROM obra_cliente WHERE nome='Cabo Frio'),  'E_D',   '2025-04-01','2026-09-30', 22000.00,'MENSAL','ATIVO'),
-- Nova Iguaçu
((SELECT id FROM equipamento WHERE codigo='E16'), (SELECT id FROM obra_cliente WHERE nome='Nova Iguaçu'),'E_O_D', '2025-05-01','2026-10-31', 24000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E21'), (SELECT id FROM obra_cliente WHERE nome='Nova Iguaçu'),'E_O_D', '2025-05-01','2026-10-31', 40000.00,'MENSAL','ATIVO'),
((SELECT id FROM equipamento WHERE codigo='E22'), (SELECT id FROM obra_cliente WHERE nome='Nova Iguaçu'),'E_O_D', '2025-06-01','2026-11-30', 27000.00,'MENSAL','ATIVO');
```

---

### V105 — Usuários extras (dev)

```sql
-- Senha padrão: Admin@123 (bcrypt cost 10).
INSERT INTO usuario (username, password_hash, ativo) VALUES
  ('operador',  '$2b$10$Gs3JGqIpK2b3p.w5FQ0HuuV2io74zWPOOz4YjJqpA2LG2IxA.h9Wi', true),
  ('financeiro','$2b$10$Gs3JGqIpK2b3p.w5FQ0HuuV2io74zWPOOz4YjJqpA2LG2IxA.h9Wi', true);

INSERT INTO usuario_roles (usuario_id, role)
SELECT id, 'OPERADOR'  FROM usuario WHERE username = 'operador';

INSERT INTO usuario_roles (usuario_id, role)
SELECT id, 'FINANCEIRO' FROM usuario WHERE username = 'financeiro';
```

---

## Seeds de HML (`seed/hml`)

Os seeds de HML são subconjunto dos de dev. Servem para ter dados realistas
no ambiente de homologação sem sobrecarregar com 33 funcionários.

### V100 — Cargos (hml) — idêntico ao dev

Mesmo conteúdo do `seed/dev/V100__seed_cargos.sql`.

### V101 — Equipamentos (hml) — idêntico ao dev

Mesmo conteúdo do `seed/dev/V102__seed_equipamentos.sql`.

### V102 — Obra exemplo (hml)

```sql
INSERT INTO obra_cliente (nome, localizacao, status)
VALUES ('R2X', 'Campos dos Goytacazes - RJ', 'ATIVA');
```

### V103 — Contrato exemplo (hml)

```sql
INSERT INTO contrato_locacao (equipamento_id, obra_cliente_id, tipo_locacao,
                              data_inicio, data_fim, valor_mensal, modalidade, status)
VALUES (
    (SELECT id FROM equipamento   WHERE codigo = 'E04'),
    (SELECT id FROM obra_cliente  WHERE nome   = 'R2X'),
    'E_D', '2025-01-01', '2026-12-31', 18500.00, 'MENSAL', 'ATIVO'
);
```

---

## Como configurar o Spring para carregar seeds por profile

O mecanismo é exclusivamente via `spring.flyway.locations` nos arquivos de
configuração por profile. O Spring Boot carrega o profile pelo argumento
`--spring.profiles.active=dev` (ou via variável `SPRING_PROFILES_ACTIVE`).

```bash
# Desenvolvimento local
java -jar app.jar --spring.profiles.active=dev

# Homologação
java -jar app.jar --spring.profiles.active=hml

# Produção (sem seeds de dados — apenas admin + permissões)
java -jar app.jar
```

Em Docker Compose:
```yaml
environment:
  SPRING_PROFILES_ACTIVE: dev
```

---

## Arquivos a criar

```
backend/src/main/resources/db/seed/common/V50__seed_admin_usuario.sql
backend/src/main/resources/db/seed/common/V51__seed_permissoes.sql
backend/src/main/resources/db/seed/common/V52__seed_configuracao_empresa.sql
backend/src/main/resources/db/seed/dev/V100__seed_cargos.sql
backend/src/main/resources/db/seed/dev/V101__seed_funcionarios.sql
backend/src/main/resources/db/seed/dev/V102__seed_equipamentos.sql
backend/src/main/resources/db/seed/dev/V103__seed_obras.sql
backend/src/main/resources/db/seed/dev/V104__seed_contratos.sql
backend/src/main/resources/db/seed/dev/V105__seed_usuarios_extra.sql
backend/src/main/resources/db/seed/hml/V100__seed_cargos.sql
backend/src/main/resources/db/seed/hml/V101__seed_equipamentos.sql
backend/src/main/resources/db/seed/hml/V102__seed_obra_exemplo.sql
backend/src/main/resources/db/seed/hml/V103__seed_contrato_exemplo.sql
```
