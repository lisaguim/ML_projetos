# Modelo Preditivo de Preço de Imóvel

## 1. Visão geral do problema (aprendizado supervisionado)

Projeto de aprendizado supervisionado para estimar o valor mediano de imóveis na Califórnia a partir de atributos socioeconômicos e geográficos.

A variável-alvo é median_house_value; o modelo é treinado com dados do censo disponíveis em housing.csv.

Dataset: foi utilizado o conjunto Housing do repositório ageron/handson-ml2.

## 2. Estrutura dos dados e preparação

- Separação entre atributos e variável-alvo:
  - X: atributos removendo median_house_value.
  - y: coluna median_house_value.

- Divisão treino/teste: amostragem estratificada por categoria de renda (income_cat), usando StratifiedShuffleSplit com 20% para teste e random_state=42.
- Atributos numéricos: imputação pela mediana, criação de atributos derivados e padronização com StandardScaler.
- Atributo categórico ocean_proximity: codificação com OneHotEncoder.
- Transformações organizadas em um Pipeline numérico e um ColumnTransformer que aplica simultaneamente as transformações numéricas e categóricas.
- Durante a preparação, o notebook cria rooms_per_household, bedrooms_per_household, population_per_household e atributos derivados no pipeline.

## 3. Modelagem e avaliação

Modelos testados:

- Regressão linear:
  - RMSE de treinamento: 68627.87.
- Árvore de decisão:
  - RMSE zero no próprio conjunto de treinamento, indicando possível sobreajuste.
  - RMSE médio em validação cruzada com 10 folds: 71730.78; desvio padrão: 3024.34.
- Random Forest:
  - RMSE no conjunto de treinamento: 18599.17.
  - RMSE médio em validação cruzada com 10 folds: 50321.02; desvio padrão: 2334.02.
- GridSearchCV com Random Forest, 5 folds e busca por n_estimators, max_features e bootstrap.
  - Avaliação no conjunto de teste:
  - RMSE final: 47010.78.
  - Intervalo de confiança de 95% informado pelo notebook: aproximadamente 45033.40 a 48908.28.
- Os atributos mais relevantes encontrados pelo modelo incluem median_income, INLAND, pop_per_hhold e longitude.

## 4. Como reproduzir / estrutura de pastas

```
ML_projetos/
└── 01_housing/
    ├── Housing.ipynb
    └── datasets/
        └── housing/
            ├── housing.csv
            └── housing.tgz
```

- Entre na pasta 01_housing.
- Execute Housing.ipynb em Jupyter Notebook/JupyterLab.
- O notebook baixa e extrai os dados a partir da URL configurada em HOUSING_URL.
- Execute as células em sequência.
