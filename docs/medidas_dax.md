# Medidas DAX

Todas as medidas ficam na tabela `_Medidas` (sem dados, só para organizar).

## Definições usadas
- **Nota baixa:** `nota_pior` igual a 1 ou 2 (14,7% dos pedidos avaliados). A nota 3 é tratada como neutra.
- **Nota do pedido:** `nota_pior` (pior nota por pedido). `order_reviews` tem uma linha por pedido.

## Medidas base

| Medida | Fórmula | O que responde |
|---|---|---|
| Pedidos | `DISTINCTCOUNT(orders[order_id])` | Quantos pedidos existem no recorte |
| Pedidos Avaliados | `COUNTROWS(order_reviews)` | Quantos pedidos têm avaliação (uma linha por pedido) |
| Nota Media | `AVERAGE(order_reviews[nota_pior])` | Nota média, usando a pior nota por pedido |
| Pedidos Nota Baixa | `CALCULATE(COUNTROWS(order_reviews), order_reviews[nota_pior] <= 2)` | Pedidos com nota 1 ou 2 |
| Taxa Nota Baixa | `DIVIDE([Pedidos Nota Baixa], [Pedidos Avaliados])` | Percentual de pedidos avaliados com nota baixa |

## Validação (sem filtros)

| Medida | Valor esperado |
|---|---|
| Pedidos | 99.441 |
| Pedidos Avaliados | 98.673 |
| Nota Media | 4,08 |
| Pedidos Nota Baixa | 14.533 |
| Taxa Nota Baixa | 14,7% |

Conferência por categoria: `moveis_escritorio` com 1.263 pedidos avaliados e nota média 3,61.

## Observações
- `DIVIDE` evita erro quando o recorte não tem pedidos avaliados.
- `CALCULATE` muda o contexto de filtro: conta só as linhas com nota 1 ou 2, dentro do recorte do visual.
- Pedidos de itens de várias categorias entram em cada categoria; a nota vale para todas.
