# Análise de Funil de Conversão e Receita
# 📌 Contexto

Este projeto tem como objetivo analisar o desempenho de leads qualificados e negócios fechados, avaliando eficiência de conversão, geração de receita e impacto dos canais de aquisição.

A análise busca responder:

Quais tipos de lead convertem melhor?

Quais canais geram mais receita?

Volume de conversão é suficiente para orientar decisões?

Existe trade-off entre tempo de conversão e valor gerado?

# 🗂 Base de Dados

A análise foi realizada a partir de duas tabelas:

qualified_leads

closed_deals

fonte: https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist

# Principais variáveis analisadas:

Lead Type

Business Type

Origin (canal de aquisição)

Tempo até conversão

Declared Monthly Revenue

# 🛠 Tecnologias Utilizadas

Pyspark e SparkSQL (Limpeza e tratamento)

BigQuery (armazenamento e tratamento)

Looker Studio (visualização e dashboard)

Análise Exploratória de Dados (EDA)

# 🔗 Link do Dashboard
https://lookerstudio.google.com/u/0/reporting/8d4cad91-2da2-4833-83d4-662daf023136/page/qzCoF

# 📈 Estrutura do Dashboard
1️⃣ Visão Geral

Evolução temporal das conversões

Tempo médio de conversão

Análise de tendência

2️⃣ Origem dos Leads

Volume de conversões por canal

Tempo médio por origem

Avaliação de eficiência de aquisição

3️⃣ Qualidade do Lead

Conversões por tipo de lead

Tempo médio por segmento

Análise de perfil comportamental

Identificação de inconsistências em categorização (unspecified, others, unknown)

4️⃣ Receita e Potencial de Valor

Receita total por lead

Receita por origem

Análise com e sem outliers

Relação entre tempo de conversão e valor gerado

5️⃣ Conclusões Estratégicas

Concentração de conversões em poucos segmentos

Destaque para o lead online_medium como perfil mais equilibrado

Importância de decisões orientadas por valor, não apenas volume

Recomendações de otimização e melhoria de governança de dados

# 🔎 Tratamento de Dados

Durante a análise foram identificados:

Valores Nulos

Valores extremos (outliers) na variável de receita

Inconsistências na padronização de categorias

Os outliers causaram distorcões nas análises gráficas e exploratórias, mas eram dados importantes e por isso não foram removidos

# 💡 Principais Insights

Volume de conversões não é suficiente para tomada de decisão estratégica.

O lead online_medium apresentou melhor equilíbrio entre volume, tempo e receita.

Organic_search e paid_search foram os canais com maior geração de receita.

Leads com maior ticket médio tendem a apresentar ciclos de conversão mais longos.

A qualidade da padronização de dados impacta diretamente a confiabilidade das análises.

# 🎯 Conclusão

A análise demonstra a importância de integrar métricas de volume, eficiência operacional e geração de valor para orientar decisões de marketing e vendas.

O projeto reforça a necessidade de:

Avaliação orientada por receita

Monitoramento contínuo de performance

Governança e padronização de dados
