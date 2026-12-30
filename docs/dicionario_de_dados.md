# Dicionário de Dados: Olist E-Commerce

## 1. Fonte e convenções de importação

- **Fonte:** Brazilian E-Commerce Public Dataset by Olist (Kaggle)
- **Período:** 2016 a 2018, com pedidos de marketplace no Brasil
- **Encoding:** UTF-8 (65001) em todos os CSVs
- **Delimitador:** vírgula
- **Localidade do arquivo no Power BI:** Inglês (EUA), porque os CSVs usam ponto como separador decimal. Com a localidade pt-BR, valores numéricos ficam multiplicados por 100 sem gerar erro.
- **Regra de ouro:** os arquivos em `data/raw/` nunca são alterados. Toda transformação é feita no Power Query e fica registrada nas Etapas Aplicadas.
- **Reprodução:** os CSVs não são versionados (tamanho e licença). Instruções em `data/raw/README.md`.

---

## 2. Visão geral das tabelas

| Tabela | Tipo | Grain (uma linha representa...) | PK |
|---|---|---|---|
| orders | Fato | um pedido | order_id |
| order_items | Fato | um item dentro de um pedido | order_id + order_item_id |
| order_payments | Fato | um pagamento realizado em um pedido | order_id + payment_sequential |
| order_reviews | Fato | uma avaliação de um pedido (após o tratamento: uma linha por pedido) | order_id (após agrupamento) |
| customers | Dimensão | um cadastro de cliente associado a um pedido | customer_id |
| products | Dimensão | um produto do catálogo | product_id |
| sellers | Dimensão | um vendedor | seller_id |
| geolocation | Dimensão auxiliar | um ponto de coordenadas de um prefixo de CEP (vários por prefixo) | sem PK única |
| product_category_name_translation | Dimensão auxiliar | uma categoria e sua tradução | product_category_name |

---

## 3. Detalhamento por tabela

### 3.1 orders
**Grain:** um pedido.
**PK:** `order_id` | **FK:** `customer_id` → customers

| Coluna | Tipo | Descrição |
|---|---|---|
| order_id | Texto | Identificador único do pedido |
| customer_id | Texto | Cadastro do cliente no pedido (muda a cada pedido, ver customers) |
| order_status | Texto | Situação: delivered, shipped, canceled, unavailable, invoiced, processing, created, approved |
| order_purchase_timestamp | Data/Hora | Momento da compra |
| order_approved_at | Data/Hora | Momento da aprovação do pagamento |
| order_delivered_carrier_date | Data/Hora | Momento em que o pedido foi entregue à transportadora |
| order_delivered_customer_date | Data/Hora | Momento da entrega real ao cliente |
| order_estimated_delivery_date | Data/Hora | Data estimada de entrega informada ao cliente |
| qualidade_entrega | Texto (criada) | `OK` ou `Inconsistente` (pedido "delivered" sem data de entrega) |
| dias_atraso | Inteiro (criada) | Dias de calendário entre entrega real e estimada. Positivo = atraso, negativo = adiantamento. Vazio quando não há entrega ou quando inconsistente |
| status_entrega | Texto (criada) | `No prazo`, `Atrasado` ou `Sem entrega` |
| data_compra | Data (criada) | Data da compra sem horário, usada na relação com `Calendario` |

**Observações:**
- 99.441 pedidos, `order_id` único.
- 2.965 pedidos sem `order_delivered_customer_date`. No CSV, o vazio vem como texto vazio e não como null; a conversão para Data/Hora o transforma em null.
- Por status, os pedidos sem data de entrega são: shipped (1.107), canceled (619), unavailable (609), invoiced (314), processing (301), delivered (8), created (5) e approved (2).
- Os 8 pedidos "delivered" sem data de entrega são inconsistência de dado.
- Os 1.107 pedidos "shipped" sem entrega são ambíguos: os dados não permitem saber se estavam em trânsito na coleta ou foram extraviados.
- 775 pedidos não têm nenhum item em `order_items` (junção anti-esquerda): unavailable (603), canceled (164), created (5), invoiced (2) e shipped (1). Os 772 primeiros são explicados pelo status (pedido que não avançou no fluxo). Os 3 pedidos invoiced/shipped sem item são inconsistência de dado. Nenhum pedido delivered está sem item.
- `dias_atraso` varia de -147 a 188. Extremos verificados e mantidos:
  - +188: prazo estimado normal (20 dias), entrega em 208 dias; atraso real.
  - -147: estimativa de cerca de 150 dias, entrega em 3 dias; estimativa inflada.
- 345 pedidos entregues com mais de 30 dias de atraso (0,36% dos entregues).
- A categoria "No prazo" inclui pedidos entregues muito antes da data estimada (centenas de pedidos com 30 dias ou mais de adiantamento), o que sugere estimativas conservadoras.

**Decisões de tratamento:**
- As 5 colunas de data foram convertidas para Data/Hora.
- Atraso calculado só para pedidos com data real de entrega.
- Datas comparadas com `Date.From` para ignorar o horário e medir dias de calendário.
- Pedidos sem entrega ficam como categoria à parte, nunca como "no prazo".
- Os 8 inconsistentes são sinalizados em `qualidade_entrega` e excluídos das métricas de entrega (caem em "Sem entrega").
- Valores extremos de `dias_atraso` mantidos; as análises usam faixas de dias e mediana.
- Distribuição de `status_entrega`: No prazo (89.941), Atrasado (6.535), Sem entrega (2.965). Dos 96.476 pedidos entregues, 6,8% chegaram atrasados.

---

### 3.2 order_items
**Grain:** um item de um pedido.
**PK:** `order_id` + `order_item_id` | **FKs:** `order_id` → orders, `product_id` → products, `seller_id` → sellers

| Coluna | Tipo | Descrição |
|---|---|---|
| order_id | Texto | Pedido ao qual o item pertence |
| order_item_id | Número inteiro | Número sequencial do item dentro do pedido (1, 2, 3...) |
| product_id | Texto | Produto comprado |
| seller_id | Texto | Vendedor responsável pelo item |
| shipping_limit_date | Data/Hora | Prazo limite para o vendedor despachar ao transportador |
| price | Decimal fixo | Preço do item |
| freight_value | Decimal fixo | Frete do item (rateado quando o pedido tem vários itens) |

**Observações:**
- 112.650 linhas para 98.666 pedidos distintos (9.803 pedidos têm mais de um item).
- 775 pedidos de `orders` não têm nenhum item (ver observações de `orders`). Esses pedidos não chegam a nenhuma categoria nem a nenhum vendedor.
- É a tabela-ponte do modelo: carrega `product_id` e `seller_id`, que ligam o pedido à categoria e ao vendedor.
- Verificação dos valores monetários: `price` entre 0,85 e 6.735,00; `freight_value` entre 0 e 409,68 (frete 0 = frete grátis).

**Decisões de tratamento:**
- Tipos definidos: `order_item_id` (inteiro), `shipping_limit_date` (Data/Hora), `price` e `freight_value` (Decimal fixo).
- `price` e `freight_value` convertidos com localidade Inglês (EUA), porque os CSVs usam ponto como separador decimal. Com a localidade pt-BR, os valores ficavam multiplicados por 100 (preço máximo de 673.500 em vez de 6.735), sem gerar erro.
- Chave composta `order_id` + `order_item_id` validada como única: remover duplicatas manteve as 112.650 linhas.

---

### 3.3 order_payments
**Grain:** um pagamento realizado em um pedido.
**PK:** `order_id` + `payment_sequential` | **FK:** `order_id` → orders

| Coluna | Tipo sugerido | Descrição |
|---|---|---|
| order_id | Texto | Pedido pago |
| payment_sequential | Número inteiro | Sequência do pagamento quando há mais de uma forma no mesmo pedido |
| payment_type | Texto | credit_card, boleto, voucher, debit_card, not_defined |
| payment_installments | Número inteiro | Quantidade de parcelas |
| payment_value | Decimal | Valor pago nesse registro |

**Observações:**
- 103.886 linhas para 99.440 pedidos distintos (2.961 com mais de um pagamento).
- 1 pedido de `orders` não tem pagamento.
- Somar `payment_value` depois de juntar com `order_items` infla o valor (um pedido com 3 itens e 2 pagamentos viraria 6 linhas).

**Decisões de tratamento:** fora do escopo da pergunta central. Consulta mantida no Power Query com carga desabilitada, para possível análise futura.

---

### 3.4 order_reviews
**Grain:** uma avaliação de um pedido na origem; após o tratamento, uma linha por pedido.
**PK:** `order_id` após o tratamento. Na origem não há PK única: `review_id` tem 98.410 valores distintos em 99.224 linhas.
**FK:** `order_id` → orders

| Coluna | Tipo | Descrição |
|---|---|---|
| review_id | Texto | Identificador da avaliação (não é único na origem) |
| order_id | Texto | Pedido avaliado |
| review_score | Número inteiro | Nota de 1 a 5 |
| review_comment_title | Texto | Título do comentário (frequentemente vazio) |
| review_comment_message | Texto | Texto do comentário (frequentemente vazio) |
| review_creation_date | Data/Hora | Data em que a pesquisa de satisfação foi enviada |
| review_answer_timestamp | Data/Hora | Momento em que o cliente respondeu |

Colunas da tabela tratada: `order_id`, `nota_pior` (inteiro) e `qtd_avaliacoes` (inteiro).

**Observações:**
- 99.224 linhas na origem, para 98.673 pedidos distintos.
- 547 pedidos têm mais de uma avaliação (543 com 2 e 4 com 3).
- 768 pedidos não têm avaliação (99.441 − 98.673).
- A coluna `order_id` foi validada por mesclagem com `orders`: 98.673 de 99.441 pedidos correspondem.
- Distribuição das 99.224 avaliações na origem: nota 5 (57.328), 4 (19.142), 1 (11.424), 3 (8.179), 2 (3.151).
- A nota 1 é mais frequente que as notas 2 e 3, padrão típico de viés de resposta (responde quem ficou muito satisfeito ou muito insatisfeito).
- Os comentários têm quebras de linha, o que exige `QuoteStyle.Csv` na importação.

**Decisões de tratamento:**
- Agrupado por `order_id`, com uma linha por pedido (98.673 linhas).
- `nota_pior` = mínimo de `review_score`. `qtd_avaliacoes` = número de avaliações do pedido.
- Justificativa do mínimo: o objetivo é localizar insatisfação. A média diluiria o sinal (notas 5 e 1 virariam 3) e geraria uma nota que ninguém deu.
- Comentários e datas de avaliação descartados no agrupamento.
- Distribuição de `nota_pior` (98.673 pedidos): 5 (56.955), 4 (19.047), 1 (11.393), 3 (8.138), 2 (3.140). Nota média geral: 4,08.
- Limitação: o mínimo pode superestimar a insatisfação quando o cliente reavaliou positivamente depois (até 547 pedidos, 0,55% dos avaliados).
- Pendente: testar a sensibilidade da conclusão comparando pior nota e avaliação mais recente.

---

### 3.5 customers
**Grain:** um cadastro de cliente associado a um pedido.
**PK:** `customer_id`

| Coluna | Tipo | Descrição |
|---|---|---|
| customer_id | Texto | Identificador usado para ligar ao pedido (um novo a cada compra) |
| customer_unique_id | Texto | Identificador real da pessoa, repetido entre pedidos |
| customer_zip_code_prefix | Texto | Cinco primeiros dígitos do CEP |
| customer_city | Texto | Cidade (preenchimento livre) |
| customer_state | Texto | Estado (sigla) |

**Observações:**
- 99.441 linhas; `customer_id` único. 96.096 `customer_unique_id` distintos: 93.099 pessoas (96,9%) aparecem uma vez e 2.997 (3,1%) têm mais de um cadastro (6.342 cadastros no total).
- 27 estados distintos, todos com sigla de 2 letras.
- 4.119 cidades distintas, de preenchimento livre; não foi feita revisão completa da grafia.

**Decisões de tratamento:**
- Todas as colunas como Texto (CEP como texto para preservar zeros à esquerda).
- `customer_city` e `customer_state` com espaços e caracteres invisíveis removidos; `customer_state` em maiúsculas.
- Contagens de clientes usam `customer_unique_id`. A região é analisada por `customer_state`; `customer_city` não entra na análise.

---

### 3.6 products
**Grain:** um produto do catálogo.
**PK:** `product_id` | **FK (lógica):** `product_category_name` → product_category_name_translation

| Coluna | Tipo | Descrição |
|---|---|---|
| product_id | Texto | Identificador do produto |
| product_category_name | Texto | Categoria em português (texto vazio quando ausente) |
| categoria_pt | Texto (criada) | Categoria em português, com `sem_categoria` no lugar do vazio |
| product_name_lenght | Número inteiro | Número de caracteres do nome (a grafia "lenght" é a original do dataset) |
| product_description_lenght | Número inteiro | Número de caracteres da descrição |
| product_photos_qty | Número inteiro | Quantidade de fotos no anúncio |
| product_weight_g | Número inteiro | Peso em gramas |
| product_length_cm | Número inteiro | Comprimento em cm |
| product_height_cm | Número inteiro | Altura em cm |
| product_width_cm | Número inteiro | Largura em cm |

**Observações:**
- 32.951 produtos, `product_id` único.
- 610 produtos (1,9%) sem categoria. O ausente vem como texto vazio e não como null; as estatísticas de "Vazio" mostravam 0, e a contagem correta estava em "Cadeia de caracteres vazia".
- 73 categorias reais. 2 delas não têm tradução (13 produtos): `pc_gamer` (3) e `portateis_cozinha_e_preparadores_de_alimentos` (10).
- 4 produtos com `product_weight_g` igual a 0; máximo de 40.425 g (plausível).

**Decisões de tratamento:**
- Criada `categoria_pt`: igual a `product_category_name`, com `sem_categoria` no lugar do texto vazio (610 produtos mantidos nas análises). Resultado: 74 valores distintos.
- `product_weight_g` igual a 0 trocado por vazio (dado ausente). Após a troca: 6 vazios (4 tratados + 2 ausentes na origem) e mínimo de 2 g.
- Peso e dimensões não entram na pergunta central.
- O dashboard usa as categorias em português; a tabela de tradução fica fora do modelo.

---

### 3.7 sellers
**Grain:** um vendedor.
**PK:** `seller_id`

| Coluna | Tipo | Descrição |
|---|---|---|
| seller_id | Texto | Identificador do vendedor |
| seller_zip_code_prefix | Texto | Cinco primeiros dígitos do CEP |
| seller_city | Texto | Cidade (preenchimento livre) |
| seller_state | Texto | Estado (sigla) |

**Observações:**
- 3.095 vendedores, `seller_id` único.
- Vendedores em 23 estados (5 estados com um único vendedor), todos com sigla de 2 letras.
- 611 cidades distintas, 342 delas com um único vendedor.
- `seller_city` é de preenchimento livre e tem inconsistências: cidade e sigla do estado no mesmo campo (ex.: "brasilia df") e valores com números. Remover espaços e padronizar a caixa não alterou a contagem de distintos (611), então o problema é de conteúdo e não de formatação.

**Decisões de tratamento:**
- Todas as colunas como Texto (CEP como texto para preservar zeros à esquerda).
- `seller_city` e `seller_state` com espaços e caracteres invisíveis removidos; `seller_state` em maiúsculas.
- Grafias de `seller_city` não corrigidas: o campo não entra na análise. A região do vendedor é analisada por `seller_state`.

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
**Decisões de tratamento:** fora do escopo do modelo. Consulta mantida no Power Query com carga desabilitada (reduz o `.pbix` e evita a relação N:N).

---

### 3.9 product_category_name_translation
**Grain:** uma categoria e sua tradução.
**PK:** `product_category_name`

| Coluna | Tipo | Descrição |
|---|---|---|
| product_category_name | Texto | Nome da categoria em português |
| product_category_name_english | Texto | Nome da categoria em inglês |

**Observações:**
- 71 categorias na origem. A primeira linha do CSV foi lida como dado e o cabeçalho foi promovido no Power Query.
- Cobre 71 das 73 categorias de `products`; `pc_gamer` e `portateis_cozinha_e_preparadores_de_alimentos` não têm tradução.

**Decisões de tratamento:** cabeçalho promovido. Tabela fora do modelo (o dashboard usa `categoria_pt` em português); consulta mantida com carga desabilitada.

---

## 4. Relacionamentos

| De | Para | Chave | Cardinalidade | Direção do filtro |
|---|---|---|---|---|
| orders | customers | customer_id | 1:1 (customer_id é único nas duas tabelas) | Ambas |
| order_items | orders | order_id | N:1 | Ambas (ver nota) |
| order_items | products | product_id | N:1 | Única (de products) |
| order_items | sellers | seller_id | N:1 | Única (de sellers) |
| order_reviews | orders | order_id | 1:1 após o tratamento (N:1 na origem) | Ambas |
| Calendario | orders | Date → data_compra | 1:N | Única |
| order_payments | orders | order_id | N:1 | Fora do modelo |
| products | product_category_name_translation | product_category_name | N:1 | Fora do modelo |
| geolocation | (nenhuma) | - | - | Fora do modelo |

Observações:
- A recorrência de clientes está em `customer_unique_id`, não em `customer_id`.
- A relação `order_items` → `orders` usa filtro em ambas as direções para que o filtro de categoria e de vendedor alcance as avaliações. Sem isso, a média de nota repete o mesmo valor em todas as categorias (o filtro não sobe de `order_items` para `orders`). Alternativa para a Etapa 5: manter filtro único e usar `CROSSFILTER` em medidas.

---

## 5. Escopo do modelo

Pergunta central: quais categorias e vendedores concentram avaliações baixas, e quanto disso é explicado por atraso na entrega?

**Incluídas no modelo:** orders, order_reviews, order_items, products, sellers, customers e Calendario.
**Fora do escopo (consulta mantida, carga desabilitada):**
- order_payments: não contribui para a pergunta central; possível análise futura.
- geolocation: relação N:N por CEP; análise regional feita por estado (`customer_state`, `seller_state`).
- product_category_name_translation: o dashboard usa os nomes em português (`categoria_pt`); 2 categorias não têm tradução.

Caminho da avaliação até a categoria:
order_reviews → orders → order_items → products (`categoria_pt`)

Caminho da avaliação até o vendedor:
order_reviews → orders → order_items → sellers

A tabela `order_items` é a ponte: só ela carrega `product_id` e `seller_id`.

---

## 6. Limitações conhecidas dos dados

1. A nota de avaliação pertence ao pedido, não ao item ou ao vendedor. Em pedidos com itens de vários vendedores ou categorias, a nota vale para todos eles.
2. Há viés de resposta: 768 pedidos nunca foram avaliados, e a nota 1 é mais frequente que as notas 2 e 3.
3. 96,9% dos clientes (93.099 de 96.096) compraram uma única vez, então a análise é feita por pedido, categoria, vendedor e região, e não por jornada do cliente.
4. Entre os pedidos sem entrega, 1.107 estão como "shipped", e os dados não permitem distinguir se estavam em trânsito ou foram extraviados.
5. Há 8 pedidos "delivered" sem data de entrega.
6. 775 pedidos não têm item (772 explicados pelo status) e, por isso, não chegam a nenhuma categoria nem a nenhum vendedor. O total de pedidos do dashboard difere do total das análises por categoria.
7. Há estimativas de entrega muito folgadas (pedidos entregues semanas antes do prazo), o que pode mascarar o desempenho real de entrega na categoria "No prazo".
8. A regra da pior nota pode superestimar a insatisfação em até 547 pedidos (0,55% dos avaliados).
9. `seller_city` e `customer_city` são de preenchimento livre e inconsistentes; a região é analisada por estado.
10. 610 produtos (1,9%) não têm categoria e aparecem como `sem_categoria`.
11. Um pedido com itens de mais de uma categoria é contado em cada uma delas, então a soma dos pedidos por categoria é maior que o total de pedidos distintos.
12. O dataset é uma amostra anonimizada de 2016 a 2018, sem dados de custo ou margem.

---

## 7. Registro de correções

- Na exploração de `order_reviews`, as estatísticas das colunas `order_id` e `review_id` foram lidas com os rótulos trocados, o que gerou contagens erradas (789 pedidos com mais de uma avaliação e 1.031 sem avaliação). A mesclagem com `orders` (98.673 de 99.441 pedidos correspondidos) validou a coluna correta, e as contagens foram corrigidas para 547 e 768.
- Inicialmente `review_id` foi tratado como chave primária. Os dados mostraram que ele se repete (98.410 distintos em 99.224 linhas), então a chave passou a ser `order_id` após o agrupamento.
- A cardinalidade entre `orders` e `customers` foi corrigida de N:1 para 1:1, pois `customer_id` é único nas duas tabelas.
- Detectado erro silencioso de localidade na importação de valores monetários: nenhum erro foi sinalizado (Erro = 0), mas os valores apareciam 100 vezes maiores. Corrigido com a localidade em Inglês (EUA) e validado por mínimo e máximo plausíveis.
- Em `products`, o ausente de `product_category_name` vem como texto vazio; a estatística "Vazio" mostrava 0 e a correta estava em "Cadeia de caracteres vazia" (610).
- Na tabela de tradução, o cabeçalho foi lido como dado (72 linhas em vez de 71) e foi promovido.
- Os caminhos das fontes apontavam para uma pasta antiga e foram atualizados para `data/raw/`.
- A coluna `data_compra` foi criada com tipo texto, e a tabela `Calendario` falhou com "a data de início não pode ser posterior à data de término". Com o tipo corrigido para Data, o `MIN` e o `MAX` funcionaram.

---

## 8. Regras de análise

**Volume mínimo para ranking**
- Categorias só entram em rankings com pelo menos 100 pedidos avaliados.
- Margem de erro aproximada da média (desvio-padrão das notas ≈ 1,35): ±0,26 com 100 pedidos, ±0,08 com 1.000 e ±0,94 com 8.

**Resultados preliminares (nota média por categoria, mínimo de 100 pedidos; média geral 4,08)**
- Menores médias: moveis_escritorio (3,61; 1.263 pedidos), fashion_roupa_masculina (3,70; 111), audio (3,83; 347), construcao_ferramentas_seguranca (3,85; 166) e casa_conforto (3,86; 395).
- Maiores médias: livros_interesse_geral (4,46; 503), livros_tecnicos (4,40; 257), alimentos_bebidas (4,38; 226), malas_acessorios (4,33; 1.030) e alimentos (4,28; 445).
- Destaque por volume: cama_mesa_banho (3,96) tem a maior base (9.313 pedidos). `sem_categoria` tem 3,91 com 1.439 pedidos.

**Decisões de modelagem e análise**
- Nota baixa = 1 ou 2 (14,7% dos pedidos avaliados). A nota 3 é tratada como neutra, pois fica cerca de um ponto abaixo da média geral (4,08).
- `Calendario` criada a partir de `orders[data_compra]` (1 linha por dia, 1.096 linhas de 2016 a 2018), marcada como tabela de datas e relacionada a `orders` (1:N, filtro único). A coluna `data_compra` existe porque o timestamp tem horário e não casaria com datas à meia-noite.
- Validação: a contagem distinta de `order_id` por ano soma 99.441.
- A nota média sozinha esconde volume. As medidas da Etapa 5 incluem quantidade e percentual de pedidos com nota baixa.

**Pendências**
- Definição de "nota baixa" (1 e 2, ou até 3).
- Criar `data_compra` em `orders` e a tabela `Calendario`, marcada como tabela de datas, relacionada a `orders[data_compra]`.
- Teste de sensibilidade: ranking de categorias com a pior nota versus a avaliação mais recente, e apenas com pedidos de categoria única.
---

## 9. Achados da Etapa 5 (preliminares)

- Pedidos atrasados têm taxa de nota baixa de 62,5%, contra 9,3% nos pedidos no prazo (diferença de 53 pontos percentuais; cerca de 6,7 vezes mais).
- 27,4% das notas baixas estão em pedidos atrasados, que são cerca de 6,5% dos pedidos avaliados. Ainda assim, 72,6% das notas baixas vêm de outras situações.
- Pelo cálculo de excesso, o atraso responde por cerca de ___% das notas baixas (sob a hipótese de que, sem atraso, valeria a taxa dos pontuais).
- 756 pedidos avaliados não chegam a nenhuma categoria (sem item), com 79,5% de nota baixa (601 pedidos). Em geral são pedidos cancelados ou indisponíveis.
- A coluna `orders[tem_item]` foi criada para separar esses pedidos. A referência de nota baixa por categoria considera só pedidos com item (14,2%).
- `moveis_escritorio` tem taxa de nota baixa de 22,8% e cerca de 102 pedidos de nota baixa acima do esperado.
- Limitação: taxa maior nos atrasados é uma associação e não prova que o atraso causa a nota baixa.
- Pedidos por número de categorias: 0 (775, sem item), 1 (97.880), 2 (768) e 3 (18). Só 786 pedidos (0,8%) misturam categorias.
- Teste da categoria única: o ranking de taxa de nota baixa não muda (diferença de até 1 ponto percentual). fashion_roupa_masculina (26,1%), moveis_escritorio (22,8%), audio (21,9%), construcao_ferramentas_seguranca (20,5%) e telefonia_fixa (18,7%) lideram.
- Confiança: fashion_roupa_masculina tem 111 pedidos (margem de cerca de ±8 pontos percentuais); moveis_escritorio tem 1.263 (cerca de ±2,3), sendo o resultado mais confiável.
