# Dashboard de Controle de Estoque em Excel

[Read in English](README.md)

Planilha de exemplo para uma pequena loja de casa e construção: uma exportação de estoque bagunçada é limpa, cada correção é registrada e um dashboard de uma página mostra ao dono **o que comprar e onde o dinheiro está parado**.

> **Todos os dados são fictícios.** Feito para mostrar o tipo de trabalho que ofereço: limpeza de planilhas e dashboards simples em Excel.

![Dashboard](docs/dashboard.png)

## O que o dono recebe

- **Lista de compra:** itens a pedir, com fornecedor, dias restantes, quantidade, custo e ação sugerida. Itens em falta primeiro, depois os campeões de venda.
- **Orçamento por fornecedor:** quanto cada fornecedor precisa esta semana.
- **Dinheiro parado:** os maiores itens em excesso ou sem vendas, com ação sugerida (pausar compras, liquidar ou devolver).
- **Resumo e gráfico:** valor do estoque, dinheiro parado, rupturas, dias de estoque e valor por categoria.

## Abas

| Aba | Função |
|---|---|
| Dashboard | Resumo de uma página, lista de compra, orçamento por fornecedor, dinheiro parado |
| Stock Data | Lista limpa (200 itens) com colunas calculadas |
| Raw Data | A exportação bagunçada, como recebida |
| Cleaning Log | Cada correção: o que foi achado, quantas linhas, o que foi feito |
| Notes | Parâmetros (células amarelas), regras de status, como atualizar |

## Limpeza (Raw Data para Stock Data)

217 linhas recebidas, 200 itens entregues. Corrigidos: linhas em branco e de total, duplicatas, espaços extras, categorias e unidades inconsistentes, números e datas gravados como texto. Custos ausentes, estoque negativo e um preço suspeito são **sinalizados, nunca inventados**. O Cleaning Log tem a lista completa e uma conferência de contagem de linhas.

## Como a lógica funciona

- **Ponto de pedido** = venda diária x (prazo do fornecedor + dias de segurança)
- **Dias restantes** = estoque / venda diária
- **Status:** Check, Stockout, No sales, Reorder, Excess ou OK (regras na aba Notes)
- **Quantidade a pedir** = ponto de pedido + 1 mês de vendas - estoque
- **Classe ABC** pelas vendas anuais a custo: A = primeiros 80%, B = próximos 15%, C = o resto
- Dias de segurança, limite de excesso, regra de liquidação e cortes do ABC são parâmetros editáveis.

As listas do dashboard usam `MENOR`/`MAIOR` + `CORRESP` + `ÍNDICE`, então se atualizam sozinhas, sem macros e sem tabelas dinâmicas.

## Como usar

1. Baixe `Stock_Control_Sample.xlsx` (Excel 2016 ou mais novo; feito no Microsoft 365).
2. Cole sua exportação nas colunas azul-escuras da aba **Stock Data**. As colunas verdes calculam sozinhas.
3. Ajuste **Data as of** na aba Notes.

## Observações

- Feito com apoio de ferramentas de IA; só entrego trabalho que consigo explicar e sustentar.
- Aberto a pequenos trabalhos de limpeza de planilhas e dashboards em Excel no Fiverr.
