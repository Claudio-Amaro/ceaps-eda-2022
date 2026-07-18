# 📊 Análise dos Reembolsos da CEAPS – Exercício 2022

## 📖 Sobre o Projeto

Este projeto apresenta uma análise exploratória dos dados públicos da **Cota para o Exercício da Atividade Parlamentar dos Senadores (CEAPS)** referentes ao ano de **2022**.

O objetivo é aplicar técnicas de Ciência de Dados para compreender o comportamento dos reembolsos realizados pelo Senado Federal, identificando padrões de despesas, principais categorias, fornecedores, parlamentares e evolução mensal dos gastos.

Todo o projeto foi desenvolvido utilizando Python, Pandas e Plotly, seguindo uma metodologia padronizada para permitir comparações com os anos de 2021, 2023 e 2024.

---

# 🎯 Objetivos

- Realizar a limpeza e preparação dos dados.
- Desenvolver uma Análise Exploratória de Dados (EDA).
- Construir indicadores (KPIs) para apoio à decisão.
- Desenvolver um Dashboard Interativo.
- Identificar padrões e principais insights.
- Produzir uma análise executiva dos resultados.
- Disponibilizar os resultados em formato HTML e GitHub.

---

# 🛠 Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Plotly
- Jupyter Notebook

---

# 📂 Estrutura do Projeto

```
CEAPS_2022/
│
├── Análise_CEAPS_2022.ipynb
├── Análise_CEAPS_2022.html
├── despesas_ceaps_2022.csv
├── README.md
├── categorias.png
├── fornecedores.png
├── mensal.png
├── senadores.png
└── heatmap.png
```

---

# 📊 Principais Indicadores (KPIs)

Durante a análise foram desenvolvidos indicadores como:

- Valor total reembolsado
- Número de despesas
- Número de senadores
- Número de fornecedores
- Ticket médio dos reembolsos
- Categoria com maior volume financeiro
- Principal fornecedor
- Mês com maior volume de gastos

---

# 📈 Dashboard

O dashboard desenvolvido reúne as principais visualizações do projeto.

## Total Reembolsado por Categoria

![Categorias](categorias.png)

---

## Top 10 Senadores por Valor Reembolsado

![Senadores](senadores.png)

---

## Top 10 Fornecedores por Valor Reembolsado

![Fornecedores](fornecedores.png)

---

## Evolução Mensal dos Reembolsos

![Mensal](mensal.png)

---

## Heatmap dos Gastos por Categoria

![Heatmap](heatmap.png)

---

# 🔎 Principais Insights

A análise evidenciou que:

- A maior parte dos recursos concentrou-se em poucas categorias de despesas.
- Consultorias, passagens e despesas de locomoção representam a maior parcela dos reembolsos.
- Os gastos apresentam concentração em um grupo reduzido de fornecedores.
- Existem diferenças significativas entre os valores reembolsados pelos parlamentares.
- O dashboard facilita a identificação de padrões e da evolução mensal dos gastos públicos.

---

# 📋 Conclusão

O projeto permitiu aplicar técnicas de limpeza, tratamento, análise exploratória e visualização de dados para compreender a utilização da CEAPS durante o exercício de 2022.

Os resultados demonstram que os gastos seguem padrões relativamente consistentes, possibilitando comparações entre diferentes exercícios financeiros.

Este notebook faz parte de uma série de análises desenvolvidas para os anos de 2021, 2022, 2023 e 2024, permitindo a construção de uma visão histórica da utilização da CEAPS.

---

# 📚 Fonte dos Dados

Portal de Dados Abertos do Senado Federal.

https://www12.senado.leg.br/transparencia/dados-abertos-transparencia/dados-abertos-ceaps

---

# 👤 Autor

**Claudio Amaro**

Projeto desenvolvido para fins de estudo, desenvolvimento profissional e composição de portfólio em Ciência de Dados.
