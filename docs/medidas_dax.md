# Medidas DAX

Todas as medidas ficam na tabela `_Medidas` (sem dados, só para organizar).

## Definições usadas
- **Nota baixa:** `nota_pior` igual a 1 ou 2 (14,7% dos pedidos avaliados). A nota 3 é tratada como neutra.
- **Nota do pedido:** `nota_pior` (pior nota por pedido). `order_reviews` tem uma linha por pedido.
- **Pedido entregue:** `status_entrega` diferente de "Sem entrega". Os 8 pedidos inconsistentes ficam fora.
- **Pedido com item:** coluna `orders[tem_item]` igual a "Sim". Pedidos sem item (775) não chegam a nenhuma categoria nem vendedor.
- **Volume mínimo para ranking:** 100 pedidos avaliados.

## Coluna auxiliar

| Coluna | Fórmula | O que faz |
|---|---|---|
| orders[tem_item] | `IF(ISEMPTY(RELATEDTABLE(order_items)), "Nao", "Sim")` | Marca pedidos que têm pelo menos um item (98.666 "Sim" e 775 "Nao") |

## Medidas base

| Medida | Fórmula | O que responde |
|---|---|---|
| Pedidos | `DISTINCTCOUNT(orders[order_id])` | Quantos pedidos existem no recorte |
| Pedidos Avaliados | `COUNTROWS(order_reviews)` | Quantos pedidos têm avaliação (uma linha por pedido) |
| Nota Media | `AVERAGE(order_reviews[nota_pior])` | Nota média, usando a pior nota por pedido |
| Pedidos Nota Baixa | `CALCULATE(COUNTROWS(order_reviews), order_reviews[nota_pior] <= 2)` | Pedidos com nota 1 ou 2 |
| Taxa Nota Baixa | `DIVIDE([Pedidos Nota Baixa], [Pedidos Avaliados])` | Percentual de pedidos avaliados com nota baixa |

## Medidas de atraso e prioridade

| Medida | Fórmula | O que responde |
|---|---|---|
| Pedidos Entregues | `CALCULATE(COUNTROWS(orders), orders[status_entrega] <> "Sem entrega")` | Pedidos com entrega registrada |
| Pedidos Atrasados | `CALCULATE(COUNTROWS(orders), orders[status_entrega] = "Atrasado")` | Pedidos entregues após a data estimada |
| % Atrasados | `DIVIDE([Pedidos Atrasados], [Pedidos Entregues])` | Percentual de pedidos entregues com atraso |
| Taxa Nota Baixa Atrasados | `CALCULATE([Taxa Nota Baixa], orders[status_entrega] = "Atrasado")` | Taxa de nota baixa só nos pedidos atrasados |
| Taxa Nota Baixa No Prazo | `CALCULATE([Taxa Nota Baixa], orders[status_entrega] = "No prazo")` | Taxa de nota baixa só nos pedidos no prazo |
| Diferenca Taxa Atraso | `[Taxa Nota Baixa Atrasados] - [Taxa Nota Baixa No Prazo]` | Quanto o atraso aumenta a taxa de nota baixa (pontos percentuais) |
| Taxa Nota Baixa Geral | `CALCULATE([Taxa Nota Baixa], REMOVEFILTERS(products), REMOVEFILTERS(sellers), orders[tem_item] = "Sim")` | Referência (14,2%) ignorando categoria e vendedor, só com pedidos que têm item |
| Pedidos Nota Baixa Excesso | `[Pedidos Nota Baixa] - [Pedidos Avaliados] * [Taxa Nota Baixa Geral]` | Pedidos de nota baixa acima do esperado pela média |
| Mediana Dias Atraso | `CALCULATE(MEDIAN(orders[dias_atraso]), orders[status_entrega] = "Atrasado")` | Atraso típico (mediana) dos pedidos atrasados |

## Medidas de diagnóstico

| Medida | Fórmula | O que responde |
|---|---|---|
| Avaliados Sem Item | `CALCULATE([Pedidos Avaliados], orders[tem_item] = "Nao")` | Pedidos avaliados que não chegam a nenhuma categoria |
| Nota Baixa Sem Item | `CALCULATE([Pedidos Nota Baixa], orders[tem_item] = "Nao")` | Quantos deles têm nota baixa |
| % Notas Baixas em Atrasados | `DIVIDE(CALCULATE([Pedidos Nota Baixa], orders[status_entrega] = "Atrasado"), [Pedidos Nota Baixa])` | Parcela das notas baixas que está em pedidos atrasados |
| Pedidos Avaliados Atrasados | `CALCULATE([Pedidos Avaliados], orders[status_entrega] = "Atrasado")` | Pedidos atrasados que receberam avaliação |
| Notas Baixas Por Atraso | `[Pedidos Avaliados Atrasados] * ([Taxa Nota Baixa Atrasados] - [Taxa Nota Baixa No Prazo])` | Notas baixas a mais geradas pelos atrasados em relação à taxa dos pontuais |
| % Notas Baixas Por Atraso | `DIVIDE([Notas Baixas Por Atraso], [Pedidos Nota Baixa])` | Parcela das notas baixas atribuível ao atraso (sob a hipótese de que, sem atraso, valeria a taxa dos pontuais) |

## Validação (sem filtros)

| Medida | Valor |
|---|---|
| Pedidos | 99.441 |
| Pedidos Avaliados | 98.673 |
| Nota Media | 4,08 |
| Pedidos Nota Baixa | 14.533 |
| Taxa Nota Baixa | 14,7% |
| Pedidos Entregues | 96.476 |
| Pedidos Atrasados | 6.535 |
| % Atrasados | 6,8% |
| Taxa Nota Baixa Atrasados | 62,5% |
| Taxa Nota Baixa No Prazo | 9,3% |
| Diferenca Taxa Atraso | 53,15 pontos percentuais |
| Taxa Nota Baixa Geral | 14,2% |
| Avaliados Sem Item | 756 |
| Nota Baixa Sem Item | 601 (79,5% dos avaliados sem item) |
| % Notas Baixas em Atrasados | 27,4% |
| Pedidos Avaliados Atrasados | (preencher) |
| Notas Baixas Por Atraso | (preencher) |
| % Notas Baixas Por Atraso | (preencher) |

Conferência por categoria: `moveis_escritorio` com 1.263 pedidos avaliados, nota média 3,61, taxa de nota baixa de 22,8% e excesso de cerca de 102 pedidos.

## Observações
- `DIVIDE` devolve vazio quando o denominador é zero ou vazio, evitando erro.
- `CALCULATE` altera o contexto de filtro: acrescenta o filtro indicado ao recorte do visual.
- Cada linha de um visual cria um filtro que percorre os relacionamentos até `order_reviews`.
- A referência `Taxa Nota Baixa Geral` considera só pedidos com item. Com todos os pedidos (14,7%), o total do excesso por categoria saía negativo (-478,55), porque os pedidos avaliados sem item (79,5% de nota baixa) elevavam a referência sem aparecer em nenhuma categoria.
- O total do excesso na tabela não é a soma das linhas: um pedido com itens de várias categorias aparece em cada uma, mas conta uma vez no total.
- Pedidos com itens de várias categorias entram em cada categoria; a nota vale para todas.
- A taxa de nota baixa maior nos atrasados é uma associação. Não prova causa: produto, região e tipo de vendedor também podem influenciar.

