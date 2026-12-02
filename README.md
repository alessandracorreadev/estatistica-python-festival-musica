# Análise de Ingressos e Atrações: Festival de Música

Análise exploratória de dados de vendas de ingressos de uma produtora de eventos, com foco em mix de ingressos, canais de venda e antecedência de compra.

## Dados

- `atracoes.csv`: 10.100 atrações (palco, gênero musical, data do show)
- `ingressos_vendidos.csv`: 55.000 ingressos (tipo, canal, valor, data da venda)

As tabelas foram unidas pela chave `atracao_id`.

## Metodologia

- **Validação dos dados:** verificação de tipos, nulos, integridade da chave e consistência temporal (nenhum ingresso órfão ou vendido após o show).
- **Estatística descritiva:** medidas de tendência central e dispersão do valor dos ingressos, no geral e por tipo, e da antecedência de compra, calculada como a diferença em dias entre o show e a venda.
- **Análise comparativa:** faturamento e ticket médio por palco, gênero musical e canal de venda.
- **Visualização:** boxplot do valor por tipo de ingresso e histograma da antecedência de compra.

## Principais resultados

- A distribuição do valor é assimétrica (média R$ 372,11, mediana R$ 227,56), por isso o ticket médio geral não representa bem a receita. O planejamento deve ser feito por tipo de ingresso.
- A compra acontece perto do show: mediana de 17 dias de antecedência.
- A demanda é concentrada: uma única atração responde por cerca de 33% dos ingressos.
- Site e app concentram cerca de 75% das vendas.

## Recomendações

- Projetar a receita por tipo de ingresso.
- Ampliar a oferta de VIP e camarote.
- Priorizar os canais digitais.
- Adotar lotes antecipados com desconto e lotes finais mais caros.
- Reduzir a dependência de headliners com pacotes que incluam atrações menores.

## Ferramentas

Python, pandas, matplotlib e Jupyter Notebook.

## Relatório

O relatório completo está em `relatorio_analise_ingressos_atracoes.pdf`.
