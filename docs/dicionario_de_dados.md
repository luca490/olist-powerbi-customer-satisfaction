# Dicionário de Dados: Olist E-Commerce

## 1. Fonte e convenções de importação

- **Fonte:** Brazilian E-Commerce Public Dataset by Olist (Kaggle)
- **Período:** 2016 a 2018, com pedidos de marketplace no Brasil
- **Encoding:** UTF-8 (65001) em todos os CSVs
- **Delimitador:** vírgula
- **Regra de ouro:** os arquivos em `data/raw/` nunca são alterados. Toda transformação é feita no Power Query e fica registrada nas Etapas Aplicadas.

---

## 2. Visão geral das tabelas

| Tabela | Tipo | Grain (uma linha representa...) | PK |
|---|---|---|---|
| orders | Fato | um pedido | order_id |
| order_items | Fato | um item dentro de um pedido | order_id + order_item_id |
| order_payments | Fato | uma parcela/forma de pagamento de um pedido | order_id + payment_sequential |
| order_reviews | Fato | uma avaliação enviada por um cliente | review_id (ver observações) |
| customers | Dimensão | um cadastro de cliente por pedido | customer_id |
| products | Dimensão | um produto | product_id |
| sellers | Dimensão | um vendedor | seller_id |
| geolocation | Dimensão auxiliar | um ponto de coordenadas por CEP (várias por prefixo) | sem PK única |
| product_category_name_translation | Dimensão auxiliar | uma categoria e sua tradução | product_category_name |

---

## 3. Detalhamento por tabela

### 3.1 orders
**Grain:** um pedido.
**PK:** `order_id` | **FK:** `customer_id` → customers

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| order_id | Texto | Identificador único do pedido |
| customer_id | Texto | Cliente do pedido (muda a cada pedido, ver customers) |
| order_status | Texto | Situação: delivered, shipped, canceled, unavailable, invoiced, processing, created, approved |
| order_purchase_timestamp | Data/Hora | Momento da compra |
| order_approved_at | Data/Hora | Momento da aprovação do pagamento |
| order_delivered_carrier_date | Data/Hora | Momento em que o pedido foi entregue à transportadora |
| order_delivered_customer_date | Data/Hora | Momento da entrega real ao cliente |
| order_estimated_delivery_date | Data/Hora | Data estimada de entrega informada ao cliente |

**Observações:**
- 99.441 pedidos, `order_id` único.
- 2.965 pedidos sem `order_delivered_customer_date`, que no CSV vêm como texto vazio, não como null.
  Por status: shipped (1.107), canceled (619), unavailable (609), invoiced (314), processing (301), delivered (8), created (5), approved (2).
- Os 8 pedidos "delivered" sem data de entrega são inconsistência de dado.
- `dias_atraso` varia de -147 a 188. Extremos verificados e mantidos: +188 (prazo normal de 20 dias, entrega em 208, atraso real) e -147 (estimativa de ~150 dias, entrega em 3, estimativa inflada).
- 345 pedidos entregues com mais de 30 dias de atraso (0,36% dos entregues).
- A categoria "No prazo" inclui pedidos entregues muito antes da data estimada; análises usam faixas de dias e mediana.

**Decisões de tratamento:**
- Atraso calculado só para pedidos com data real de entrega.
- Pedidos sem entrega ficam como categoria à parte, nunca como "no prazo".
- Os 8 inconsistentes são sinalizados e excluídos das métricas de entrega.
- Colunas criadas: `qualidade_entrega` (OK/Inconsistente), `dias_atraso` (dias de calendário entre entrega real e estimada; vazio quando não há entrega ou quando inconsistente), `status_entrega` (No prazo / Atrasado / Sem entrega).
- Datas comparadas com `Date.From` para ignorar o horário.
- Valores extremos de `dias_atraso` (-147 a 188) mantidos; análise com faixas e mediana.
---

### 3.2 order_items
**Grain:** um item de um pedido.
**PK:** `order_id` + `order_item_id` | **FKs:** `order_id` → orders, `product_id` → products, `seller_id` → sellers

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| order_id | Texto | Pedido ao qual o item pertence |
| order_item_id | Número inteiro | Número sequencial do item dentro do pedido (1, 2, 3...) |
| product_id | Texto | Produto comprado |
| seller_id | Texto | Vendedor responsável pelo item |
| shipping_limit_date | Data/Hora | Prazo limite para o vendedor despachar ao transportador |
| price | Decimal | Preço do item |
| freight_value | Decimal | Frete do item (rateado quando o pedido tem vários itens) |

**Observações:** 112.650 linhas para 98.666 pedidos distintos (9.803 pedidos têm mais de um item). 775 pedidos de `orders` não têm nenhum item.
**Decisões de tratamento:** *(preencher na Etapa 3)*

---

### 3.3 order_payments
**Grain:** um registro de pagamento de um pedido.
**PK:** `order_id` + `payment_sequential` | **FK:** `order_id` → orders

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| order_id | Texto | Pedido pago |
| payment_sequential | Número inteiro | Sequência do pagamento quando há mais de uma forma no mesmo pedido |
| payment_type | Texto | credit_card, boleto, voucher, debit_card, not_defined |
| payment_installments | Número inteiro | Quantidade de parcelas |
| payment_value | Decimal | Valor pago nesse registro |

**Observações:** 103.886 linhas para 99.440 pedidos distintos (2.961 com mais de um pagamento). 1 pedido de `orders` não tem pagamento.
**Decisões de tratamento:** *(preencher na Etapa 3)*

---

### 3.4 order_reviews
**Grain:** uma avaliação.
**PK:** `review_id` (ver observações) | **FK:** `order_id` → orders

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| review_id | Texto | Identificador da avaliação |
| order_id | Texto | Pedido avaliado |
| review_score | Número inteiro | Nota de 1 a 5 |
| review_comment_title | Texto | Título do comentário (frequentemente vazio) |
| review_comment_message | Texto | Texto do comentário (frequentemente vazio) |
| review_creation_date | Data | Data em que a pesquisa de satisfação foi enviada |
| review_answer_timestamp | Data/Hora | Momento em que o cliente respondeu |

**Observações:** 99.224 linhas para 98.410 pedidos distintos. 789 pedidos têm mais de uma avaliação; 1.031 pedidos não têm avaliação.

**Decisões de tratamento:**
- Uma linha por pedido, mantendo a pior nota.
- Justificativa: o objetivo é identificar gargalos de satisfação.
- Limitação: pode superestimar a insatisfação quando o cliente reavaliou positivamente depois (impacto de ~0,8% dos pedidos avaliados).
- Pendente: testar se o ranking de categorias muda ao usar a avaliação mais recente.

---

### 3.5 customers
**Grain:** um cadastro de cliente associado a um pedido.
**PK:** `customer_id`

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| customer_id | Texto | Identificador usado para ligar ao pedido (um novo a cada compra) |
| customer_unique_id | Texto | Identificador real da pessoa, repetido entre pedidos |
| customer_zip_code_prefix | Texto | Cinco primeiros dígitos do CEP |
| customer_city | Texto | Cidade |
| customer_state | Texto | Estado (sigla) |

**Observações:** 99.441 `customer_id` para 96.096 `customer_unique_id`. Contagens de clientes devem usar `customer_unique_id`.
**Decisões de tratamento:** *(preencher na Etapa 3)*

---

### 3.6 products
**Grain:** um produto.
**PK:** `product_id` | **FK (lógica):** `product_category_name` → product_category_name_translation

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| product_id | Texto | Identificador do produto |
| product_category_name | Texto | Categoria em português |
| product_name_lenght | Número inteiro | Número de caracteres do nome (a grafia "lenght" é a original do dataset) |
| product_description_lenght | Número inteiro | Número de caracteres da descrição |
| product_photos_qty | Número inteiro | Quantidade de fotos no anúncio |
| product_weight_g | Número inteiro | Peso em gramas |
| product_length_cm | Número inteiro | Comprimento em cm |
| product_height_cm | Número inteiro | Altura em cm |
| product_width_cm | Número inteiro | Largura em cm |

**Observações:** existem produtos sem categoria e sem dimensões. Algumas categorias podem não ter correspondência na tabela de tradução.
**Decisões de tratamento:** *(preencher na Etapa 3)*

---

### 3.7 sellers
**Grain:** um vendedor.
**PK:** `seller_id`

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| seller_id | Texto | Identificador do vendedor |
| seller_zip_code_prefix | Texto | Cinco primeiros dígitos do CEP |
| seller_city | Texto | Cidade |
| seller_state | Texto | Estado (sigla) |

**Observações:** a grafia de cidades pode ter inconsistências (acentos, maiúsculas, erros de digitação).
**Decisões de tratamento:** *(preencher na Etapa 3)*

---

### 3.8 geolocation
**Grain:** um ponto de coordenadas associado a um prefixo de CEP (**vários registros por prefixo**).
**PK:** não há chave única natural.

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| geolocation_zip_code_prefix | Texto | Cinco primeiros dígitos do CEP |
| geolocation_lat | Decimal | Latitude |
| geolocation_lng | Decimal | Longitude |
| geolocation_city | Texto | Cidade |
| geolocation_state | Texto | Estado (sigla) |

**Observações:** tabela grande, com muitas linhas por CEP. Ligar diretamente a customers ou sellers geraria relação N:N e duplicaria linhas. Só deve entrar no modelo depois de agregada (um ponto por prefixo) e se o projeto precisar de mapa.
**Decisões de tratamento:** *(preencher na Etapa 3)*

---

### 3.9 product_category_name_translation
**Grain:** uma categoria.
**PK:** `product_category_name`

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| product_category_name | Texto | Nome da categoria em português |
| product_category_name_english | Texto | Nome da categoria em inglês |

**Observações:** tabela pequena, usada para traduzir a categoria dos produtos.
**Decisões de tratamento:** *(preencher na Etapa 3)*

---

## 4. Relacionamentos

| De | Para | Chave | Cardinalidade |
|---|---|---|---|
| orders | customers | customer_id | 1:1 nos dados (customer_id é único nas duas tabelas) |
| order_items | orders | order_id | N:1 |
| order_items | products | product_id | N:1 |
| order_items | sellers | seller_id | N:1 |
| order_payments | orders | order_id | N:1 |
| order_reviews | orders | order_id | N:1 |
| products | product_category_name_translation | product_category_name | N:1 |
| geolocation | (nenhuma) | - | Fora do modelo (ver seção 5) |

Observação: a recorrência de clientes está em `customer_unique_id`, não em `customer_id`.

---

## 5. Escopo do modelo

Pergunta central: quais categorias e vendedores concentram avaliações baixas, e quanto disso é explicado por atraso na entrega?

**Incluídas:** orders, order_reviews, order_items, products, product_category_name_translation, sellers, customers.
**Fora do escopo:** order_payments (não contribui para a pergunta central; possível análise futura) e geolocation (relação N:N por CEP; análise regional feita por estado via customer_state).

Caminho da avaliação até a categoria:
order_reviews → orders → order_items → products → product_category_name_translation

## 6. Limitações conhecidas dos dados

1. A nota de avaliação pertence ao pedido, não ao item ou ao vendedor. Em pedidos com itens de vários vendedores ou categorias, a nota vale para todos eles.
2. Há viés de resposta: 1.031 pedidos nunca foram avaliados.
3. Cerca de 97% dos cadastros são de compradores de pedido único, então a análise é feita por pedido, categoria, vendedor e região, e não por jornada do cliente.
4. Entre os pedidos sem entrega, 1.107 estão como "shipped", e os dados não permitem distinguir se estavam em trânsito ou foram extraviados.
5. Há 8 pedidos "delivered" sem data de entrega.
6. O dataset é uma amostra anonimizada de 2016 a 2018, sem dados de custo ou margem.