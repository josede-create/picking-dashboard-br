# Picking Intelligence BR

Dashboard estatico para analisar tempo de separacao por loja, produto e categoria.

Por padrao, o dashboard usa sempre as duas ultimas semanas como referencia:

- na query SQL, a janela e movel para os ultimos 14 dias de calendario, incluindo hoje;
- no site, ao carregar um CSV, o filtro abre nos 14 dias mais recentes encontrados no arquivo.

## Como usar

1. Abra `index.html` no navegador.
2. Se abrir localmente por `file://`, mantenha `picking_dashboard_data.js` na mesma pasta do HTML para carregar os dados reais automaticamente.
3. Se o site estiver publicado/servido, mantenha `picking_dashboard_data_agg.csv` na mesma pasta do HTML.
4. Para auditar outro arquivo, use o botao **Carregar CSV da query** no menu lateral.

Os dados demonstrativos usam os nomes reais das lojas da ultima extracao. Em CSVs novos, o dashboard usa `WAREHOUSENAME` para exibir loja.

## Dados anexados

- `picking_dashboard_data.csv`: base bruta retornada do Snowflake, com 1.135.467 linhas.
- `picking_dashboard_data_agg.csv`: base agregada por dia, loja, produto e categoria, usada automaticamente pelo dashboard.
- `picking_dashboard_data.js`: mesma base agregada embutida para funcionar ao abrir `index.html` direto no navegador.

Ultima extracao:

- periodo: `2026-06-18` a `2026-07-01`
- scans validos: `1.135.467`
- produtos: `8.918`
- lojas: `38`
- subcategorias: `343`

Fontes principais:

- Categorias: `RP_SILVER_DB_PROD.TURBO_CORE.BR_CATALOG_DATASCIENCE.SUBCATEGORY_NAME`, via `EAN`.
- Lojas: `RP_SILVER_DB_PROD.TURBO_CORE.BR_WAREHOUSE_NEW.WAREHOUSE_NAME`.

O dashboard reconhece automaticamente estes campos da query original:

- `DATA_ESCANEAMENTO`
- `WAREHOUSENAME`
- `WAREHOUSE_ID`
- `ORDER_ID`
- `PRODUCT_ID`
- `EAN`
- `PRODUCT_NAME`
- `TEMPO_EM_SEGUNDOS`

Para habilitar as visoes por categoria, inclua no CSV uma coluna chamada uma destas opcoes:

- `CATEGORIA`
- `CATEGORY`
- `CATEGORY_NAME`
- `CATEGORIA_PRODUTO`
- `L1_CATEGORY`
- `LEVEL_1`
- `VERTICAL`

Sem uma dessas colunas, o dashboard agrupa os itens como `Sem categoria`.

## Regra de classificacao

O score de impacto usa percentis dentro da visao filtrada. Ele combina:

- 60% percentil de tempo total do item no picking
- 25% percentil de frequencia de scans
- 15% percentil de tempo medio, ponderado por volume

Faixas:

- `Critico`: exige volume relevante, minimo de 50 scans ou mediana de volume da visao, e score alto
- `Alerta`: item com score alto, mas menor massa operacional que um critico
- `OK`: demais itens

Essa regra prioriza produtos e categorias que saem muitas vezes e aumentam o tempo total. Itens raros com tempo medio alto nao viram criticos automaticamente.

## Publicacao

O site e autocontido em `index.html` e pode ser publicado em qualquer host estatico, como GitHub Pages, Netlify, Vercel ou um bucket S3.
