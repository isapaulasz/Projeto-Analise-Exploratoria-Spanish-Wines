# Análise Exploratória de Dados — Spanish Wines

**Status geral: 🟡 Em andamento** | Bootcamp de Ciência de Dados | 2026

Análise exploratória do [Spanish Wine Quality Dataset](https://www.kaggle.com/datasets/fedesoriano/spanish-wine-quality-dataset), com o objetivo de entender o comportamento das variáveis (preço, avaliação, corpo, acidez, região, entre outras) e extrair primeiros insights sobre o mercado de vinhos espanhóis.

Este notebook é baseado no template de EDA disponibilizado pelo bootcamp, sendo adaptado progressivamente ao longo do curso para o dataset de vinhos.

---

## Status por etapa

| Etapa | Status |
|---|---|
| Preparação e leitura dos dados | ✅ Concluído |
| Descrição dos dados (dicionário de variáveis) | ✅ Concluído |
| Análise univariada (estatísticas descritivas, distribuições, dados faltantes) | ✅ Concluído |
| Análise bivariada | 🔲 Planejado |
| Análise multivariada | 🔲 Planejado |
| Sumário de insights e hipóteses | 🔲 Planejado |

> O notebook publicado aqui contém apenas as etapas concluídas. As próximas seções serão adicionadas conforme o andamento do bootcamp.

---

## O que já foi feito

- **Preparação**: carregamento das bibliotecas (pandas, numpy, scipy, matplotlib, seaborn) e leitura do dataset.
- **Descrição dos dados**: classificação das 11 variáveis em quantitativas (contínuas/discretas) e qualitativas (nominais/ordinais), com dicionário de dados.
- **Análise univariada**:
  - Resumo estatístico das variáveis qualitativas e quantitativas (medidas de tendência central, moda).
  - Distribuição das variáveis qualitativas (`type`, `body`, `acidity`) com gráficos de contagem.
  - Distribuição das variáveis quantitativas (`year`, `rating`, `price`, `num_reviews`) com histogramas.
  - Identificação de dados faltantes (nulos em `body`, `acidity`, `type` e `year`).

### Alguns insights já observados

- `Rioja` é a região com mais vinhos, e `Rioja Red` é o tipo mais comum.
- O preço varia de 4,99€ a 3.119,08€, com média de 60,09€.
- Há maior concentração de vinhos entre os anos de 2010 e 2020, com algumas anomalias entre 1910 e 2002.
- `body` e `acidity` têm 1.169 valores nulos cada; `type` tem 545 nulos.

## Próximos passos

1. Análise bivariada (relação entre pares de variáveis quantitativas e qualitativas).
2. Análise multivariada.
3. Sumário final de insights e hipóteses sobre o dataset.

## Stack

Python, pandas, numpy, scipy, matplotlib, seaborn

## Estrutura do repositório

```
eda-spanish-wines/
├── notebooks/
│   └── eda_spanish_wines.ipynb
└── README.md
```

## Como executar

```bash
pip install pandas numpy scipy matplotlib seaborn
jupyter notebook notebooks/eda_spanish_wines.ipynb
```

---
*Projeto desenvolvido como parte do Bootcamp de Ciência de Dados (2026).*
