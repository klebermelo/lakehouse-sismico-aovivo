# lakehouse-sismico-aovivo

Pipeline medalhão (**Bronze → Silver → Gold**) de eventos sísmicos (USGS e EMSC) no Databricks Unity Catalog (`sismos`), empacotado como **Databricks Asset Bundle (DAB)** para compute **Serverless / Free Edition**.

## Estrutura do repositório

```text
.
├── databricks.yml                        # Configuração principal do Databricks Asset Bundle (variáveis e targets)
├── resources/
│   └── lakehouse_sismico.job.yml         # Definição do Job medalhão (tasks, dependências, parâmetros e schedule)
├── 02_bronze_ingestao.py                 # Extração APIs FDSN (USGS/EMSC) -> landing -> Auto Loader -> Bronze
├── 03_silver.py                          # Normalização no contrato único -> MERGE em sismos.silver.eventos
├── 04_gold_ajuste_tabelas.py             # Recálculo das 3 tabelas Gold (mês, magnitude e região)
├── 04_gold.py                            # Versão inicial da Gold (apenas terremotos_por_mes)
└── .gitignore
```

## Fluxo do Job (`lakehouse_sismico_pipeline`)

```text
bronze_usgs (fonte=usgs) ──► silver_usgs (fonte=usgs) ──┐
                                                        ├──► silver_emsc (fonte=emsc) ──► gold_tabelas
bronze_emsc (fonte=emsc) ───────────────────────────────┘
```

- **Bronze em paralelo:** `bronze_usgs` e `bronze_emsc` rodam o mesmo notebook (`02_bronze_ingestao.py`) com `fonte` via `base_parameters` e checkpoints isolados por fonte.
- **Silver sem corrida de escrita:** `silver_emsc` aguarda `silver_usgs` para evitar conflito de `CREATE TABLE` / `MERGE` simultâneo na mesma tabela `sismos.silver.eventos`.
- **Gold completa:** `gold_tabelas` executa `04_gold_ajuste_tabelas.py` para gerar `sismos.gold.terremotos_por_mes`, `sismos.gold.terremotos_por_magnitude` e `sismos.gold.terremotos_por_regiao`.
- **Serverless:** Nenhuma task declara cluster clássico, rodando diretamente em **Serverless Compute** (compatível com Databricks Free Edition).

## Como usar com Databricks CLI

### 1. Autenticação (se ainda não configurado)

```bash
databricks auth login --host https://<seu-workspace>.cloud.databricks.com
```

### 2. Validar o bundle

```bash
databricks bundle validate
databricks bundle validate --target prod
```

### 3. Fazer deploy

```bash
# Deploy no target padrão (dev)
databricks bundle deploy

# Deploy em produção
databricks bundle deploy --target prod

# Deploy em produção ativando o agendamento diário (06:00 America/Sao_Paulo)
databricks bundle deploy --target prod --var="pause_status=UNPAUSED"
```

### 4. Executar o pipeline

```bash
# Execução padrão (ano=2025, extrair=sim)
databricks bundle run lakehouse_sismico_pipeline

# Sobrescrevendo parâmetros do Job na execução (ex.: outro ano ou plano B sem chamar a API)
databricks bundle run lakehouse_sismico_pipeline --params ano=2024,extrair=sim
databricks bundle run lakehouse_sismico_pipeline --params ano=2025,extrair=nao
```

### 5. Remover recursos provisionados pelo bundle

```bash
databricks bundle destroy
```
