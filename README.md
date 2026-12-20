# Análise de Tendências a Cancelamento de Cartão de Crédito

Projeto de Análise Exploratória de Dados (EDA) desenvolvido com Python e Pandas para investigar o comportamento de clientes de cartão de crédito e identificar os principais fatores associados ao *churn* (cancelamento).
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1bXUWEIIlNTQv6BKwjt_0XnjYnt0XfQS3?usp=sharing)

## Contexto e Problema de Negócio

Uma operadora de cartão de crédito registrou um aumento expressivo na taxa de cancelamento de cartões, impactando diretamente a receita e os custos de aquisição. O objetivo desta análise é diagnosticar o perfil dos clientes propensos ao *churn* e extrair *insights* que apoiem estratégias de retenção.

## Fonte de Dados
* **Dataset:** [Credit Card Customers (Kaggle)](https://www.kaggle.com/sakshigoyal7/credit-card-customers)
* **Escopo:** Registros contendo informações dos clientes, limites, histórico de transações e status do cliente (ativo vs. cancelado).

## Metodologia e Etapas
1. **Ingestão e Inspeção Inicial:** Carregamento dos dados, verificação de dimensionalidade, tipos de dados (`dtypes`) e consistência geral.
2. **Tratamento e Limpeza (Data Cleaning):** Identificação e tratamento de valores ausentes, remoção de colunas irrelevantes e padronização de registros.
3. **Análise Exploratória (EDA):** Cálculo de métricas descritivas, cruzamento de variáveis categóricas e numéricas, e comparação entre os segmentos *Active* e *Attrited* (cancelados).
4. **Visualização de Dados:** Construção de gráficos para evidenciar distribuições e correlações relevantes para o negócio.

## Principais Insights

* **[Insight 1]:** (Clientes com menor volume e quantidade de transações nos últimos 12 meses apresentam maior concentração de churn)
* **[Insight 2]:** *(Ex.: A queda no uso do limite de crédito e maior número de contatos com o suporte sinalizam risco de cancelamento.)*
* **[Insight 3]:** *(Ex.: Recomenda-se direcionar campanhas de retenção preventiva para clientes que atingirem esses gatilhos comportamentais.)*

## Stack Tecnológica
* **Linguagem:** Python 3
* **Manipulação de Dados:** Pandas
* **Visualização:** Plotly / Matplotlib / Seaborn *(mantenha apenas as que você utilizou)*
* **Ambiente:** Google Colab / Jupyter Notebook

## Como Executar o Projeto
1. Clone o repositório:
   ```bash
   git clone [https://github.com/Thaleis/analise-tendencia-cancelamento-cartao-credito.git](https://github.com/Thaleis/analise-tendencia-cancelamento-cartao-credito.git)
