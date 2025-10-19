# Classificação de Espécies de Íris com Árvore de Decisão (Excel)

Este projeto apresenta uma implementação manual de uma árvore de decisão para classificar espécies de íris (Iris-setosa, Iris-versicolor, Iris-virginica), utilizando o conjunto de dados Iris Dataset.

## Objetivo

Construir uma árvore de decisão capaz de classificar corretamente as espécies de íris com base em quatro atributos morfológicos:

- Sepal Length (Comprimento da sépala)
- Sepal Width (Largura da sépala)
- Petal Length (Comprimento da pétala)
- Petal Width (Largura da pétala)

## Arquivo Principal

- `iris_decision_tree_project_renato_medeiros.xlsx`  
  Estrutura da planilha:
  - **Dados**: 150 observações do Iris Dataset
  - **Trabalho**: estatísticas descritivas, entropia, ganho de informação
  - **Resultado**: árvore de decisão final e matriz de confusão

## Metodologia

- Cálculo da entropia inicial do conjunto
- Avaliação do ganho de informação por atributo
- Escolha dos melhores pontos de corte
- Construção da árvore com até 2 níveis de profundidade
- Classificação de novas observações
- Cálculo da acurácia e matriz de confusão

## Estrutura da Árvore

![Estrutura da Árvore de Decisão](tree_structure.png)

## Resultados

- Acurácia obtida: **94.67%**
- Espécie com maior precisão: **Iris-setosa** (100% de acerto)
- Atributos mais relevantes: **Petal Width** e **Petal Length**

## Dataset

- Fonte: [UCI Machine Learning Repository – Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris)
- Total de observações: 150
- Classes balanceadas: 50 amostras por espécie

## Autor

Renato Medeiros