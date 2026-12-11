# Dados brutos

Os CSVs originais **não são versionados** neste repositório (tamanho e licença do dataset).

## Como obter
1. Baixe o dataset **Brazilian E-Commerce Public Dataset by Olist** no Kaggle:
   https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
2. Extraia os 9 arquivos CSV nesta pasta (`data/raw/`).
3. Abra `pbix/olist_dashboard.pbix` e, se necessário, atualize o caminho das fontes em
   *Transformar dados > Configurações da fonte de dados*.

## Arquivos esperados
- olist_orders_dataset.csv
- olist_order_items_dataset.csv
- olist_order_payments_dataset.csv
- olist_order_reviews_dataset.csv
- olist_customers_dataset.csv
- olist_products_dataset.csv
- olist_sellers_dataset.csv
- olist_geolocation_dataset.csv
- product_category_name_translation.csv

Todos os arquivos usam encoding UTF-8 e delimitador vírgula.
