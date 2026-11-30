# Projeto da disciplina Sistemas de Apoio à Decisão

## Data Mart de Preços de Combustíveis em Pernambuco

**Aluna:** Eli Samara Oliveira de Lima (eli.samara@ufrpe.br) 

O projeto usa um processo ETL no **Pentaho Data Integration (PDI)** para ler os arquivos de preços de combustíveis da **ANP**. O processo limpa, padroniza e valida os dados e carrega um Data Mart dimensional no **PostgreSQL**, restrito ao estado de **Pernambuco** entre **01/01/2020 e 30/06/2026** (períodos 2020.1 a 2026.1). A análise OLAP é feita no **Power BI**.

```text
CSV bruto da ANP (semestral, nacional) → validação do layout → filtro PE → STAGING bruta → limpeza/validação
→ STAGING limpa → dimensões → fato → controle da carga → Power BI (OLAP)
                         ↘ etl_rejeitados (nada é descartado em silêncio)
```

###### Fonte dos dados brutos: [Série Histórica de Preços de Combustíveis – ANP](https://www.gov.br/anp/pt-br/centrais-de-conteudo/dados-abertos/serie-historica-de-precos-de-combustiveis)

---

## Estrutura do repositório

```text
├── ETL/
│   ├── data/      → arquivos CSV da ANP (ver observação abaixo)
│   ├── sql/       → scripts de criação do banco, tabelas e índices
│   ├── prints/    → imagens das transformações do Pentaho
│   └── *.ktr      → transformações do Pentaho
├── OLAP/
│   └── Analise_Precos_Combustiveis_PE.pbix  → painel do Power BI
└── Documentacao/
    ├── apresentação do projeto (.pptx)
    
```

> **Observação:** os CSVs da ANP são grandes e não ficam no repositório. Para rodar o ETL, baixe os arquivos semestrais (`ca-AAAA-0S.csv`) de 2020.1 a 2026.1 no link acima e coloque-os em `ETL/data/`.

---

## Estrutura do banco (esquema estrela)

```text
                 dim_tempo (semestre: id_tempo = ano*10 + semestre)
                         │
dim_combustivel ── fato_preco_combustivel ── dim_local (posto + município/UF/estado/região)
                         │
                   dim_bandeira
```

| Tabela | Linhas | Conteúdo |
|---|---|---|
| fato_preco_combustivel | 181.191 | Uma linha por coleta de preço (posto × combustível × data) |
| dim_tempo | 13 | Semestres de 2020.1 a 2026.1 |
| dim_local | 746 | Postos em 18 municípios de PE |
| dim_combustivel | 6 | Diesel, Diesel S10, Etanol, Gasolina, Gasolina Aditivada, GNV |
| dim_bandeira | 17 | Bandeiras das distribuidoras |

---

## Passo a passo para executar

### 1. Criar o banco no PostgreSQL

O banco se chama `dm_anp_pernambuco`. Com o PostgreSQL instalado, rode os scripts da pasta `ETL/sql/` nesta ordem, pelo **PSQL Tool** do pgAdmin ou pelo terminal:

```bash
# 1) banco (conectado ao banco postgres)
psql -U postgres -d postgres          -f ETL/sql/01_create_database.sql
# 2) a 5) tabelas e índices (conectado ao novo banco)
psql -U postgres -d dm_anp_pernambuco -f ETL/sql/02_create_staging.sql
psql -U postgres -d dm_anp_pernambuco -f ETL/sql/03_create_dimensions.sql
psql -U postgres -d dm_anp_pernambuco -f ETL/sql/04_create_fact.sql
psql -U postgres -d dm_anp_pernambuco -f ETL/sql/05_indexes.sql
```

<details>
<summary>Alternativa com Docker</summary>

Na pasta onde está o `docker-compose.yml`:

```bash
docker compose up -d
docker exec -i dw_combustiveis psql -U postgres -d postgres          < ETL/sql/01_create_database.sql
docker exec -i dw_combustiveis psql -U postgres -d dm_anp_pernambuco < ETL/sql/02_create_staging.sql
docker exec -i dw_combustiveis psql -U postgres -d dm_anp_pernambuco < ETL/sql/03_create_dimensions.sql
docker exec -i dw_combustiveis psql -U postgres -d dm_anp_pernambuco < ETL/sql/04_create_fact.sql
docker exec -i dw_combustiveis psql -U postgres -d dm_anp_pernambuco < ETL/sql/05_indexes.sql
```
</details>

Scripts:

- [01_create_database.sql](ETL/sql/01_create_database.sql)
- [02_create_staging.sql](ETL/sql/02_create_staging.sql)
- [03_create_dimensions.sql](ETL/sql/03_create_dimensions.sql)
- [04_create_fact.sql](ETL/sql/04_create_fact.sql)
- [05_indexes.sql](ETL/sql/05_indexes.sql)

### 2. Rodar o ETL no Pentaho

Abra as transformações de `ETL/` no Spoon e confira a conexão com o banco (servidor `localhost`, porta `5432`, banco `dm_anp_pernambuco`). Depois execute o processo principal.

### 3. Abrir o painel no Power BI

Abra `OLAP/Analise_Precos_Combustiveis_PE.pbix` no Power BI Desktop e clique em **Atualizar**. O painel lê o banco em `localhost`.

---

## Plano de Carga ETL

<div align="center">

**00_ETL_ANP_DataMart**

<img alt="00_ETL_ANP_DataMart" src="ETL/prints/00_ETL_ANP_DataMart.png" width="420px">

**00_Validar_Layout.ktr**

<img alt="00_Validar_Layout" src="ETL/prints/00_Validar_layout.png" width="420px">

**01_Carga_Staging.ktr**

<img alt="01_Carga_Staging" src="ETL/prints/01_Carga_Staging.png" width="420px">

**02_Limpeza_Dados.ktr**

<img alt="02_Limpeza_Dados" src="ETL/prints/02_Limpeza_Dados.png" width="420px">

**03_Dim_Tempo.ktr**

<img alt="03_Dim_Tempo" src="ETL/prints/03_Dim_Tempo.png" width="420px">

**04_Dim_Combustivel.ktr**

<img alt="04_Dim_Combustivel" src="ETL/prints/04_Dim_Combustivel.png" width="420px">

**05_Dim_Local.ktr**

<img alt="05_Dim_Local" src="ETL/prints/05_Dim_Local.png" width="420px">

**06_Dim_Bandeira.ktr**

<img alt="06_Dim_Bandeira" src="ETL/prints/06_Dim_Bandeira.png" width="420px">

**07_Carga_Fato_Preco.ktr**

<img alt="07_Carga_Fato_Preco" src="ETL/prints/07_Carga_Fato_Preco.png" width="420px">

</div>

---

## Aplicação OLAP (Power BI)

O painel responde às consultas de apoio à decisão do projeto, com filtros por **combustível**, **ano** e **município**:

1. **Como o preço evoluiu a cada semestre?** Gráfico de linha com o preço médio de 2020.1 a 2026.1.
2. **Subiu ou caiu em relação ao semestre anterior?** Variação semestral em %.
3. **Onde é mais caro?** Preço médio por município.

**Link do painel publicado:** _(https://app.powerbi.com/view?r=eyJrIjoiMTI2NDc4ODQtMzJjZS00ZjU0LWFlMjYtM2U2YzI5Y2JiNTY5IiwidCI6IjI2MTViMWY1LWYyZTEtNGQ5Mi05YWM2LTNiOTc5OWY5ZjkzYiJ9
 )

### Medidas DAX

Como **preço é uma métrica não aditiva**, os preços usam média, mínimo e máximo, nunca soma.

```DAX
-- Coluna calculada na dim_tempo: numera os semestres de 1 a 13
ordem_periodo = (dim_tempo[ano] - 2020) * 2 + dim_tempo[semestre]

Preço Médio  = AVERAGE(fato_preco_combustivel[valor_venda])
Menor Preço  = MIN(fato_preco_combustivel[valor_venda])
Maior Preço  = MAX(fato_preco_combustivel[valor_venda])
Qtd Coletas  = SUM(fato_preco_combustivel[quantidade_registros])

Preço Semestre Anterior =
VAR OrdemAtual = MAX(dim_tempo[ordem_periodo])
RETURN
    CALCULATE([Preço Médio], REMOVEFILTERS(dim_tempo),
              dim_tempo[ordem_periodo] = OrdemAtual - 1)

Variação Semestral % =
VAR Atual = [Preço Médio]
VAR Anterior = [Preço Semestre Anterior]
RETURN
    IF(NOT ISBLANK(Atual) && NOT ISBLANK(Anterior),
       DIVIDE(Atual - Anterior, Anterior))
```

