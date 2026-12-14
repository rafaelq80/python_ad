# Base de Dados - Loja Oficial do Aurora Futebol Clube

A Base de dados **`db_aurora`** representa as operações da **Loja Oficial do Aurora Futebol Clube**, um clube de futebol centenário fictício, sediado em Minas Gerais e com uma grande torcida.

A base representa **um ano de operação da loja oficial**, incluindo vendas de produtos, catálogo, elenco de jogadores, regiões dos clientes e calendário de partidas.

Todos os dados são **fictícios**, gerados por código utilizando a biblioteca Python `Faker` e regras de negócio definidas para representar um cenário comercial realista.

---

## 1. Cenário

O **Aurora Futebol Clube** mantém uma loja oficial responsável pela comercialização de produtos relacionados ao clube durante a temporada.

Entre os produtos comercializados estão:

- Camisas oficiais;
- Camisas de jogadores;
- Camisas comemorativas;
- Ingressos;
- Acessórios.

A operação comercial é influenciada pelo calendário esportivo do clube. A base, portanto, relaciona as vendas aos produtos, regiões, jogadores e partidas disputadas pelo Aurora.

O período padrão da base é:

**01/01/2025 a 31/12/2025**

---

## 2. Objetivo da base

A base foi desenvolvida para representar um cenário de vendas de uma loja oficial de futebol, permitindo analisar o comportamento comercial do Aurora a partir de diferentes dimensões do negócio.

A estrutura foi projetada para representar situações como:

- maior movimentação comercial em dias de jogos;
- aumento das vendas nos dias próximos às partidas;
- diferença entre jogos em casa e fora;
- diferentes níveis de popularidade entre produtos;
- concentração regional das vendas;
- comportamento específico das vendas de camisas de jogadores;
- compras em grandes quantidades.

A base utiliza um **modelo dimensional em esquema estrela (*Star Schema*)**.

---

# 3. Características gerais

| Característica | Informação |
|---|---|
| Tipo | Base de dados sintética |
| Banco de dados | PostgreSQL |
| Período padrão | 01/01/2025 a 31/12/2025 |
| Tabelas | 5 |
| Regiões | 14 |
| Jogadores | 22 |
| Jogos | 50 |
| Produtos | 40 |
| Registros de vendas | 8.000 |

### Tabelas

| Tabela | Tipo | Registros | Descrição |
|---|---|---:|---|
| `dim_regiao` | Dimensão | 14 | Estados e regiões brasileiras |
| `dim_jogador` | Dimensão | 22 | Elenco fictício do Aurora |
| `dim_jogo` | Dimensão | 50 | Calendário de partidas |
| `dim_produto` | Dimensão | 40 | Catálogo de produtos |
| `fato_vendas` | Fato | 8.000 | Registros das vendas |

---

# 4. Modelo de dados

A base utiliza um **esquema estrela (*Star Schema*)**, no qual a tabela de fatos `fato_vendas` concentra os registros das vendas e se relaciona com as tabelas de dimensão.

A tabela `dim_produto` também possui um relacionamento com `dim_jogador`, utilizado exclusivamente para produtos da categoria **Camisa de Jogador**.

```mermaid
erDiagram
    dim_regiao ||--o{ fato_vendas : possui
    dim_produto ||--o{ fato_vendas : vendido
    dim_jogo |o--o{ fato_vendas : relacionado
    dim_jogador |o--o{ dim_produto : estampa

    dim_regiao {
        INTEGER id_regiao PK
        CHAR sigla_estado UK
        VARCHAR nome_estado
        VARCHAR regiao
    }

    dim_jogador {
        INTEGER id_jogador PK
        VARCHAR nome_jogador
        SMALLINT numero_camisa UK
        VARCHAR posicao
    }

    dim_jogo {
        INTEGER id_jogo PK
        DATE data_jogo UK
        TIME horario_jogo
        VARCHAR adversario
        VARCHAR mando_campo
        VARCHAR competicao
    }

    dim_produto {
        INTEGER id_produto PK
        VARCHAR nome_produto
        VARCHAR categoria
        NUMERIC preco_unitario
        NUMERIC custo_unitario
        INTEGER id_jogador FK
    }

    fato_vendas {
        INTEGER id_venda PK
        DATE data_venda
        INTEGER id_regiao FK
        INTEGER id_produto FK
        INTEGER id_jogo FK
        SMALLINT quantidade
        NUMERIC valor_venda
        NUMERIC custo
    }
```

---

# 5. Relacionamentos

| Tabela de origem | Chave | Tabela de destino | Relacionamento |
|---|---|---|---|
| `dim_regiao` | `id_regiao` | `fato_vendas.id_regiao` | 1:N |
| `dim_produto` | `id_produto` | `fato_vendas.id_produto` | 1:N |
| `dim_jogo` | `id_jogo` | `fato_vendas.id_jogo` | 1:N |
| `dim_jogador` | `id_jogador` | `dim_produto.id_jogador` | 1:N |

### Regras dos relacionamentos

Cada registro de venda pertence a:

- uma região;
- um produto;
- um jogo, quando existe um próximo jogo disponível.

O campo `fato_vendas.id_jogo` representa o **próximo jogo do Aurora a partir da data da venda, inclusive**.

Assim:

```text
data_venda = data_jogo
```

significa que a venda ocorreu no **dia do jogo**.

A diferença entre:

```text
data_jogo - data_venda
```

representa a quantidade de dias até a próxima partida.

Após o último jogo do período, `id_jogo` passa a ser `NULL`.

---

# 6. Dicionário de dados

**Legenda:**

- **PK** = Chave primária
- **FK** = Chave estrangeira
- **UQ** = Valor único
- **NN** = Não nulo

---

## 6.1 `dim_regiao`

Estados e regiões brasileiras utilizadas para representar a localização dos clientes.

| Coluna | Tipo PostgreSQL | Descrição | Chave | Restrições |
|---|---|---|---|---|
| `id_regiao` | `INTEGER` | Identificador da região | PK | — |
| `sigla_estado` | `CHAR(2)` | Sigla da UF | UQ | NN |
| `nome_estado` | `VARCHAR(30)` | Nome do estado | — | NN |
| `regiao` | `VARCHAR(15)` | Região geográfica | — | NN; CHECK |

As regiões permitidas são:

- Norte;
- Nordeste;
- Centro-Oeste;
- Sudeste;
- Sul.

---

## 6.2 `dim_jogador`

Elenco fictício do Aurora Futebol Clube.

| Coluna | Tipo PostgreSQL | Descrição | Chave | Restrições |
|---|---|---|---|---|
| `id_jogador` | `INTEGER` | Identificador do jogador | PK | — |
| `nome_jogador` | `VARCHAR(60)` | Nome fictício | — | NN |
| `numero_camisa` | `SMALLINT` | Número da camisa | UQ | NN; CHECK 1–99 |
| `posicao` | `VARCHAR(15)` | Posição do jogador | — | NN; CHECK |

Posições utilizadas:

- Goleiro;
- Zagueiro;
- Lateral;
- Meio-campista;
- Atacante.

A base possui **22 jogadores**.

---

## 6.3 `dim_jogo`

Calendário de partidas disputadas pelo Aurora.

| Coluna | Tipo PostgreSQL | Descrição | Chave | Restrições |
|---|---|---|---|---|
| `id_jogo` | `INTEGER` | Identificador da partida | PK | — |
| `data_jogo` | `DATE` | Data da partida | UQ | NN |
| `horario_jogo` | `TIME` | Horário de início | — | NN |
| `adversario` | `VARCHAR(60)` | Clube adversário fictício | — | NN |
| `mando_campo` | `VARCHAR(5)` | Casa ou Fora | — | NN; CHECK |
| `competicao` | `VARCHAR(15)` | Campeonato ou Copa | — | NN; CHECK |

Valores permitidos:

### `mando_campo`

- `Casa`
- `Fora`

### `competicao`

- `Campeonato`
- `Copa`

Os jogos são realizados somente às **quartas-feiras e domingos**.

A configuração padrão possui **50 partidas**.

---

## 6.4 `dim_produto`

Catálogo de produtos comercializados pela loja oficial.

| Coluna | Tipo PostgreSQL | Descrição | Chave | Restrições |
|---|---|---|---|---|
| `id_produto` | `INTEGER` | Identificador do produto | PK | — |
| `nome_produto` | `VARCHAR(80)` | Nome comercial | — | NN |
| `categoria` | `VARCHAR(25)` | Categoria do produto | — | NN; CHECK |
| `preco_unitario` | `NUMERIC(10,2)` | Preço de venda | — | NN; CHECK > 0 |
| `custo_unitario` | `NUMERIC(10,2)` | Custo do produto | — | NN; CHECK > 0 |
| `id_jogador` | `INTEGER` | Jogador estampado na camisa | FK | NULL permitido |

Categorias disponíveis:

- `Camisa Oficial`
- `Camisa Comemorativa`
- `Camisa de Jogador`
- `Ingresso`
- `Acessório`

### Regra de `id_jogador`

O campo `id_jogador` é preenchido somente quando:

```text
categoria = 'Camisa de Jogador'
```

Para as demais categorias, o campo permanece `NULL`.

---

## 6.5 `fato_vendas`

Tabela central da base, responsável por registrar as vendas realizadas pela loja.

| Coluna | Tipo PostgreSQL | Descrição | Chave | Restrições |
|---|---|---|---|---|
| `id_venda` | `INTEGER` | Identificador da venda | PK | — |
| `data_venda` | `DATE` | Data da venda | — | NN; índice |
| `id_regiao` | `INTEGER` | Região do cliente | FK | NN; índice |
| `id_produto` | `INTEGER` | Produto vendido | FK | NN; índice |
| `id_jogo` | `INTEGER` | Próximo jogo | FK | NULL; índice |
| `quantidade` | `SMALLINT` | Unidades vendidas | — | NN; CHECK > 0 |
| `valor_venda` | `NUMERIC(10,2)` | Valor total da venda | — | NN; CHECK > 0 |
| `custo` | `NUMERIC(10,2)` | Custo total da venda | — | NN; CHECK > 0 |

### Grão da tabela

Cada registro de `fato_vendas` representa a venda de **um único produto**, podendo conter mais de uma unidade.

Por exemplo:

| id_venda | id_produto | quantidade |
|---:|---:|---:|
| 1001 | 15 | 3 |

Esse registro representa uma venda do produto `15` com **3 unidades**.

Portanto, a quantidade de registros da tabela não representa necessariamente a quantidade total de produtos vendidos.

### Valores monetários

O valor total da venda é calculado por:

```text
valor_venda = preco_unitario × quantidade
```

O custo total é calculado por:

```text
custo = custo_unitario × quantidade
```

---

# 7. Regras de negócio

## 7.1 Regiões

A base possui **14 estados brasileiros**, distribuídos entre as cinco regiões do país.

Os estados possuem pesos diferentes de demanda.

Minas Gerais possui maior peso por representar o estado-sede do Aurora Futebol Clube.

---

## 7.2 Jogadores

O elenco possui **22 jogadores**, distribuídos entre:

- 3 goleiros;
- 4 zagueiros;
- 4 laterais;
- 6 meio-campistas;
- 5 atacantes.

Os nomes são fictícios e gerados utilizando a biblioteca `Faker`.

---

## 7.3 Produtos

O catálogo padrão possui:

- 18 produtos fixos;
- 22 camisas de jogadores.

Total:

**40 produtos.**

As camisas de jogadores possuem preço de **R$ 349,90** e custo de **R$ 140,00**.

---

## 7.4 Calendário

Os jogos são distribuídos entre:

- quartas-feiras;
- domingos.

No campeonato, os adversários jogam contra o Aurora em partidas de ida e volta.

A configuração padrão possui:

- 38 jogos de campeonato;
- 12 jogos de Copa;
- 50 jogos no total.

Os horários variam de acordo com o dia da partida.

---

## 7.5 Mando de campo

Cada partida possui um dos seguintes valores:

```text
Casa
Fora
```

Os jogos em casa recebem maior intensidade comercial na geração das vendas.

---

## 7.6 Proximidade das partidas

A intensidade comercial aumenta nos períodos próximos aos jogos.

São considerados especialmente:

- dia do jogo;
- um dia antes;
- dois dias antes.

Os jogos em casa possuem intensidade maior que os jogos fora.

---

## 7.7 Ingressos

Ingressos são vendidos somente quando existe um **jogo em casa nos próximos sete dias**.

A intensidade da venda varia de acordo com a proximidade da partida.

---

## 7.8 Camisas de jogadores

A popularidade das camisas varia conforme a posição do jogador.

Os fatores utilizados são:

| Posição | Fator |
|---|---:|
| Atacante | 2,2 |
| Meio-campista | 1,3 |
| Lateral | 0,8 |
| Zagueiro | 0,6 |
| Goleiro | 0,5 |

Existe também uma variação individual entre os jogadores.

---

## 7.9 Quantidade vendida

As quantidades são geradas conforme distribuições específicas para cada categoria de produto.

Para camisas:

| Quantidade | Probabilidade |
|---:|---:|
| 1 | 76% |
| 2 | 17% |
| 3 | 5% |
| 4 | 2% |

Para acessórios:

| Quantidade | Probabilidade |
|---:|---:|
| 1 | 62% |
| 2 | 24% |
| 3 | 10% |
| 4 | 4% |

Para ingressos, a quantidade varia de 1 a 6 unidades.

---

## 7.10 Compras em lote

Uma pequena parcela das vendas representa compras em grandes quantidades.

A probabilidade é de **0,4% por venda**, com quantidades entre **8 e 30 unidades**.

Essas compras representam situações como:

- torcidas organizadas;
- empresas;
- compras coletivas.

Elas também produzem valores extremos de quantidade e valor de venda.

---

# 8. Valores ausentes

A base possui valores `NULL` que fazem parte das regras de negócio.

Eles não representam necessariamente erros.

### `dim_produto.id_jogador`

É `NULL` para produtos que não são camisas de jogadores.

### `fato_vendas.id_jogo`

É `NULL` quando a venda ocorre após o último jogo disponível no período.

Esses valores fazem parte da estrutura natural da base.

---

# 9. Integridade dos dados

A geração da base realiza validações antes de produzir o arquivo final.

São verificados:

- chaves primárias;
- chaves estrangeiras;
- valores únicos;
- valores permitidos pelas restrições `CHECK`;
- existência dos registros relacionados.

A base não possui registros duplicados ou valores inválidos gerados propositalmente.

---

# 10. Características incorporadas à base

A base foi construída para representar um comportamento comercial realista.

Entre as características incorporadas estão:

| Característica | Representação |
|---|---|
| Dias de jogo | Maior intensidade de vendas |
| Proximidade dos jogos | Aumento das vendas nos dias anteriores |
| Jogos em casa | Maior intensidade comercial |
| Janeiro e dezembro | Menor intensidade comercial |
| Estado-sede | Maior concentração regional |
| Camisas de jogadores | Popularidade diferente por posição |
| Compras em lote | Valores extremos de quantidade e receita |
| Ingressos | Dependência da existência de jogos em casa |

Essas características são consequências das regras utilizadas na geração dos dados.

