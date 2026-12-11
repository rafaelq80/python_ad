# Banco de dados db_hospital: documentação



## 1. Cenário - Hospital Vitalis

O **Hospital Vitalis** é uma instituição fictícia que oferece serviços de saúde à população, realizando consultas médicas, atendimentos de urgência e internações.

<img src="../logo/logo_vitalis_branco.png" width="50%">

Ao longo de um ano, o hospital registra diariamente seus atendimentos, armazenando informações sobre pacientes, especialidades médicas, profissionais, tipos de atendimento, datas e procedimentos realizados.

Esses dados permitem acompanhar o funcionamento da instituição, identificar períodos de maior demanda, analisar a distribuição dos atendimentos e compreender melhor a utilização dos serviços hospitalares.

Neste cenário, vamos explorar os dados de atendimentos do Hospital Vitalis ao longo de um ano, utilizando a análise de dados para transformar registros operacionais em informações que apoiem a tomada de decisões.

## 2. Visão Geral

| Tabela | Tipo | Linhas (bruto) | Linhas (limpo) |
|---|---|---|---|
| **`dim_paciente`** | dimensão | 5050 | 5000 |
| **`fato_atendimento`** | fato | 25250 | 25000 |

- Pacientes sem nenhum atendimento: 738 (úteis para comparar junção interna e à esquerda).

## 3. Dicionário de dados

### dim_paciente (dimensão)

| Coluna | Tipo (schema limpo) | Descrição |
|---|---|---|
| id_paciente | INTEGER (PK) | Identificador do paciente (1001, 1002, ...). |
| nome | TEXT | Nome completo gerado pelo Faker (pt_BR); único na base. |
| data_nascimento | DATE | Data de nascimento (AAAA-MM-DD). |
| idade | INTEGER | Idade em anos completos em 31/12/2025, derivada de data_nascimento (1 a 96). |
| genero | CHAR(1) | F ou M. |
| cidade | TEXT | São Paulo, Recife, Belo Horizonte, Curitiba, Porto Alegre ou Salvador. |
| endereco | TEXT | Logradouro gerado pelo Faker. |
| telefone | TEXT | Celular no formato (DD) 9XXXX-XXXX, com DDD coerente com a cidade. |
| email | TEXT | E-mail derivado do nome. |
| convenio | TEXT | Público, Privado, Empresarial ou Particular. |

### fato_atendimento (fato)

| Coluna | Tipo (schema limpo) | Descrição |
|---|---|---|
| id_atendimento | INTEGER (PK) | Identificador do atendimento (20001, ...), em ordem cronológica. |
| id_paciente | INTEGER (FK) | Referência a dim_paciente.id_paciente. |
| data_atendimento | DATE | Data do atendimento, ano 2025. Mais casos no inverno; consultas só em dias úteis. |
| departamento | TEXT | Cardiologia, Ortopedia, Pediatria, Oncologia ou Clínica Geral. |
| tipo_atendimento | TEXT | Consulta, Urgência ou Internação (3 classes: use como cor/agrupamento). |
| dias_internacao | INTEGER | Dias de internação (0 em consultas). |
| qtd_exames | INTEGER | Número de exames realizados. |
| tempo_espera_min | INTEGER | Tempo de espera, em minutos. |
| custo_atendimento | NUMERIC(12,2) | Custo do atendimento, em R$. |
| nota_satisfacao | SMALLINT | Nota de 1 a 5 (boa para imputar pela moda). |
| retorno_necessario | TEXT | Sim ou Não (retorno necessário). |

No schema `bruto` as colunas têm os mesmos nomes, mas os tipos são frouxos (texto nas datas, sem chaves nem restrições) para aceitar os erros.

### Relacionamento

```mermaid
erDiagram
    DIM_PACIENTE ||--o{ FATO_ATENDIMENTO : "id_paciente"
```

Relações construídas de propósito para as sessões: 

- **tipo_atendimento** separa 3 grupos nítidos em custo
- **dias** e **exames** (pairplot com cor por grupo)
- **custo** × **dias de internação** tem correlação (dispersão)
- **satisfação** cai com o tempo de espera (mapa de calor).

## 4. Carga no PostgreSQL

O arquivo `db_hospital.sql` será carregado no serviço gratuito de Banco de dados on-line **Neon**, que oferece instâncias PostgreSQL.

Para efetuar o processo, siga os passos disponíveis no tutorial: **[Criando o Banco de dados no Neon](neon.md)**

**Consultas de exemplo:**

```sql
-- junção + filtro
SELECT p.nome, p.cidade, t.departamento, t.custo_atendimento
FROM limpo.dim_paciente p
JOIN limpo.fato_atendimento t ON t.id_paciente = p.id_paciente
WHERE p.cidade = 'São Paulo' AND t.custo_atendimento > 5000;

-- agrupamento + agregação
SELECT departamento, tipo_atendimento, COUNT(*) AS atendimentos,
       ROUND(AVG(custo_atendimento), 2) AS custo_medio
FROM limpo.fato_atendimento
GROUP BY departamento, tipo_atendimento ORDER BY custo_medio DESC;
```

## 5. Onde estão os erros (dados que serão limpos)

Cada linha indica a coluna e os tipos de erro presentes nela. Cada célula recebe no máximo um erro.

| Tabela | Coluna | Erros presentes |
|---|---|---|
| dim_paciente | idade | valores ausentes; valores impossíveis (negativos, zero ou acima de 110) |
| dim_paciente | cidade | maiúsculas/minúsculas e espaços inconsistentes; grafia sem acento ('Sao Paulo'); abreviação ('SP') |
| dim_paciente | genero | variações de escrita (feminino, Masculino, ' f', 'm '...) |
| dim_paciente | convenio | maiúsculas/minúsculas e espaços inconsistentes |
| dim_paciente | telefone | formatos diferentes; valores ausentes |
| dim_paciente | email | maiúsculas/minúsculas e espaços inconsistentes; e-mails inválidos (sem '@'); valores ausentes |
| dim_paciente | (linha inteira) | linhas duplicadas |
| fato_atendimento | data_atendimento | formato DD/MM/AAAA; formato DD-mês-AAAA (ex.: 15-fev-2025); datas inválidas (N/D, 00/00/0000, 31/02/2025, 2025-13-45) |
| fato_atendimento | custo_atendimento | valores extremos (nem todos são erros); valores negativos; valores ausentes |
| fato_atendimento | dias_internacao | valores negativos; valores ausentes |
| fato_atendimento | tempo_espera_min | valores ausentes |
| fato_atendimento | nota_satisfacao | valores fora do intervalo de 1 a 5; valores ausentes |
| fato_atendimento | retorno_necessario | variações de escrita (sim, S, nao, N, não...); valores ausentes |
| fato_atendimento | departamento | maiúsculas/minúsculas e espaços inconsistentes |
| fato_atendimento | tipo_atendimento | maiúsculas/minúsculas e espaços inconsistentes |
| fato_atendimento | (linha inteira) | linhas duplicadas |

**Observações:**

- Os valores extremos em `custo_atendimento` incluem erros de digitação e também casos reais muito caros; é preciso olhar o contexto (dias de internação e exames) antes de decidir.
- As datas inválidas e os formatos mistos estão no formato texto (coluna `data_atendimento`).

## 6. Uso nas sessões

| Sessão | Conteúdo praticado |
|---|---|
| PY-02 Limpeza | valores ausentes (imputação por média, mediana e moda), inconsistência de texto, intervalos inválidos, duplicatas, valores extremos pelo IQR, datas em formatos mistos |
| PY-03 Manipulação | junção de dim_paciente com fato_atendimento por id_paciente; filtros com E, OU e NÃO; agrupamentos e agregações; ordenação; tabela dinâmica |
| PY-05 Visualização | dispersão (dias × custo), barras (custo por departamento), linha (atendimentos por mês), pizza (convênio), boxplot por tipo de atendimento, mapa de calor, pairplot por tipo de atendimento |
