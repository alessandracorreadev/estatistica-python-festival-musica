## Tema 08 — Festival de Música (Produtora de Eventos)

- **Arquivos:** `atracoes.csv` (10.100 linhas) e `ingressos_vendidos.csv` (55.000 linhas)
- **Chave de ligação (FK):** `atracao_id`
- **Cenário de negócio:** A produtora de eventos (com 48 edições de festivais entre 2019 e 2026) quer otimizar o mix de ingressos (`pista` vs. `vip`/`camarote`), os canais de venda e o calendário de abertura de lotes.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `atracoes.csv` e `ingressos_vendidos.csv`, confira tipos, nulos e integridade de `atracao_id`.
   - Converta `dia_apresentacao` e `data_hora_venda` para datetime e confirme se há alguma venda registrada após o dia do show (consistência temporal).
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** de `valor` dos ingressos no geral e segmentado por `tipo_ingresso` (`pista`, `pista_premium`, `vip`, `camarote`).
   - Faça o *merge* com `atracoes.csv` por `atracao_id` e crie a coluna derivada `antecedencia_compra_dias = (dia_apresentacao - data_hora_venda).dt.days`. Calcule tendência central e dispersão de `antecedencia_compra_dias`.
   - Analise o volume de ingressos vendidos por atração (`groupby('atracao_id').size()`) e compare faturamento/ticket médio por `palco`, `genero_musical` e `canal_venda`.
3. **Insights e Recomendações de Decisão:**
   - Por que o ticket médio geral (R\$ 372,11) é tão distante da mediana (R\$ 227,56) e tem desvio padrão quase igual à média (R\$ 356,96)? Qual o risco de planejar a receita de um novo festival usando apenas o ticket médio geral?
   - O público compra ingressos com muita antecedência ou perto da data do show? E as vendas estão distribuídas igualmente entre as atrações ou concentradas em poucos *headliners*?
   - Redija **pelo menos 3 insights com recomendação prática** (ex.: estratégia de lotes antecipados, mix de setores VIP/camarote, investimento em canais digitais `site`/`app` vs. `bilheteria_fisica`).
4. **Diferencial (Gráfico):** Boxplot de `valor` por `tipo_ingresso` ou histograma de `antecedencia_compra_dias`.

> [!NOTE]
> **Cola rápida do instrutor (Tema 08):** `valor` tem média R\$ 372,11, mediana R\$ 227,56, dp R\$ 356,96 (de R\$ 80,02 a R\$ 1.999,98), pois `pista` representa 55% do volume enquanto `camarote` (7%) chega a R\$ 2.000. A demanda por atração segue **Pareto** (concentrada em poucas atrações) e `antecedencia_compra_dias` segue distribuição exponencial (média ~25 dias).
