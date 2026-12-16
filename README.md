# Análise de Vendas com SQL — Portfólio

## Visão geral
Projeto de portfólio que simula a análise de uma loja de tecnologia usando SQL e SQLite. Os dados são **fictícios**, gerados para fins educacionais, e não representam uma empresa real.

## Perguntas de negócio
- Qual é o faturamento e o ticket médio?
- Como o faturamento evolui mensalmente?
- Quais produtos e categorias geram mais receita?
- Quais clientes compram mais?
- Como as vendas se distribuem por estado?
- Qual é a taxa de cancelamento?
- Há produtos sem vendas concluídas ou com estoque baixo?

## Modelo de dados
- `clientes`: cadastro, cidade e estado.
- `produtos`: nome, categoria, marca, preço de lista e estoque.
- `pedidos`: data, cliente e status.
- `itens_pedido`: produto, quantidade e preço unitário vendido.

Relacionamentos: clientes 1:N pedidos; pedidos 1:N itens_pedido; produtos 1:N itens_pedido.

## Técnicas
SQL/SQLite, chaves primárias e estrangeiras, JOINs, VIEW, SUM, COUNT, GROUP BY, ORDER BY, CASE WHEN, CTEs e funções de janela (`LAG`, `DENSE_RANK`).

## Principais resultados
- Faturamento de pedidos concluídos: **R$ 164.421,87**
- Pedidos concluídos: **137**
- Unidades vendidas: **275**
- Ticket médio: **R$ 1.200,16**
- Categoria líder: **Informática — R$ 92.514,93**
- Produto líder: **Notebook 14 pol. — R$ 65.436,97**
- Estado com maior faturamento: **SC — R$ 25.923,49**
- Mês de maior faturamento: **2025-05 — R$ 29.294,21**
- Mês de menor faturamento: **2025-09 — R$ 14.390,27**
- Taxa de cancelamento: **23.89%** (43 de 180 pedidos)

## Metodologia e limitações
Os pedidos cancelados são excluídos dos indicadores de receita, unidades e ticket médio, mas incluídos no cálculo da taxa de cancelamento. O faturamento é calculado por quantidade × preço unitário registrado no item. A base é sintética e pequena; os resultados demonstram técnicas, não comportamento real de mercado. O estoque é estático e não simula movimentações.

## Arquivos
- `analise_vendas.sql`: script comentado com criação de tabelas, carga e 13 consultas.
- `analise_vendas.db`: banco SQLite pronto para abrir.
- CSVs: dados de origem.
- `resultados/`: exportações das principais consultas.
- `relatorio_analise_vendas_sql.pdf`: relatório resumido.
- `texto_linkedin.txt`: descrição pronta para a seção Projetos.

## Como executar
Abra `analise_vendas.db` no DB Browser for SQLite, SQLiteStudio ou extensão SQLite do VS Code. Para recriar o banco, execute `analise_vendas.sql` em um banco SQLite vazio.
