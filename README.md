# 🚢 Previsão de Movimentação de Cargas - Porto de Santos

Este repositório contém o projeto para análise e previsão do volume de movimentação de cargas (TEUs) no Porto de Santos, utilizando dados reais da ABTRA cobrindo o período de 2019 a 2025, com projeções até o final de 2026.

## 🎯 Objetivo
Desenvolver um modelo preditivo robusto capaz de antecipar picos de demanda e identificar gargalos logísticos no maior complexo portuário da América Latina, considerando eventos exógenos como a pandemia de COVID-19, sazonalidade do varejo e o Ano Novo Chinês.

## 📊 Destaques da Análise (EDA)
Antes da modelagem, realizamos uma análise exploratória profunda que revelou:
*   **Sazonalidade do Varejo:** Pico claro de importação no 3º trimestre (Q3) visando o Natal e Black Friday.
*   **Impacto da Pandemia:** Identificação do "Lockdown Duplo" (China/Brasil) em 2020 e a subsequente crise dos containers.
*   **Análise de Gargalo:** Comparativo entre Carga Descarregada (Situação D) vs. Internalizada (Situação I), mostrando a eficiência do fluxo portuário.

## 🤖 Modelagem e Resultados
Comparamos abordagens estatísticas clássicas contra algoritmos de Machine Learning modernos. Foram testados:
1.  **SARIMA** (Seasonal AutoRegressive Integrated Moving Average)
2.  **Prophet** (Meta)
3.  **XGBoost** (com Feature Engineering de lags e médias móveis)

### 🏆 O Veredito
O modelo **SARIMA** apresentou a melhor performance, com um **MAPE (Erro Percentual Absoluto Médio) de 5.68%**. 

Ao contrário dos modelos baseados em árvores, que superestimaram a tendência de alta baseando-se no "boom" atípico de 2024, o SARIMA demonstrou maior robustez e capacidade de capturar a reversão à média observada em 2025.

**Projeção:** O modelo estima um novo recorde de estresse operacional para Outubro de 2026, superando a barreira de 140k TEUs mensais.

## 🛠️ Tecnologias Utilizadas
*   Python 3.x
*   Pandas & Numpy
*   Matplotlib & Seaborn
*   Statsmodels (SARIMA)
*   Prophet
*   XGBoost
*   Scikit-learn

## 📂 Como Executar
O projeto consiste em um único *Jupyter Notebook* que contém toda a pipeline, desde a limpeza dos dados até a previsão final.

1.  Clone este repositório.
2.  Abra o arquivo `porto-santos-time-series.ipynb`
3.  Instale as dependências listadas nas células iniciais do notebook.
4.  Execute.

---

## 👨‍🏫 Agradecimentos e Autores

**Orientação:**
*   Prof. Ricardo Pupo Larguesa

**Autores:**
*   Fernando Gomes Cruz
*   Helena Barboza
*   Mariana Kobayashi

---
*Disclaimer: Os dados utilizados são provenientes da ABTRA e foram utilizados para fins estritamente acadêmicos.*
