# Classificação Binária e Multiclasse de imagens com MNIST

## 1. Status do Projeto

> **Concluído — projeto de estudo.**
>
> O notebook contém os experimentos implementados e executados, incluindo classificação binária, comparação entre modelos, ajuste de limiar, classificação multiclasse, classificação multirrótulo e classificação multioutput. As conclusões abaixo consideram os dados obtidos nas execuções do notebook.

## 2. Objetivo e Contexto

Este projeto aplica técnicas de classificação supervisionada ao conjunto de dados **MNIST**, formado por 70.000 imagens de dígitos manuscritos em escala de cinza.

Cada imagem possui dimensões de **28 × 28 pixels**, totalizando **784 atributos** por instância. Os dígitos são divididos nas classes de 0 a 9.

Os principais temas desenvolvidos são:

- carregamento dos dados com `fetch_openml("mnist_784")`;
- separação das primeiras 60.000 imagens para treino e das 10.000 últimas para teste;
- detecção binária do dígito 5 usando `SGDClassifier`;
- avaliação por validação cruzada, matriz de confusão, precisão, recall e F1-score;
- análise do trade-off entre precisão e recall por meio do limiar de decisão;
- comparação das curvas ROC e dos valores ROC/AUC entre `SGDClassifier` e `RandomForestClassifier`;
- classificação multiclasse com `SVC`, estratégia One-vs-Rest e `SGDClassifier`;
- avaliação do impacto de `StandardScaler` em um classificador multiclasse;
- classificação multirrótulo com `KNeighborsClassifier`;
- reconstrução de imagens ruidosas com classificação multioutput.

## 3. Estrutura do Repositório

```text
03-MNIST-classificacao/
├── 03-MNIST-classificacao.ipynb  # Notebook com os experimentos desenvolvidos
├── README.md                     # Documentação do projeto
└── .ipynb_checkpoints/           # Arquivos temporários gerados pelo Jupyter
```

O arquivo principal é `03-MNIST-classificacao.ipynb`. Os dados não são armazenados no repositório: o notebook obtém o conjunto `mnist_784` diretamente do OpenML por meio da biblioteca Scikit-Learn.

## 4. Experimentos e Resultados

### 4.1 Preparação dos dados

O conjunto contém 70.000 instâncias e 784 atributos por imagem. Como o MNIST já vem dividido em uma ordem convencional, os dados foram separados da seguinte forma:

- **Treino:** 60.000 imagens;
- **Teste:** 10.000 imagens;
- **Target original:** dígitos de 0 a 9 convertidos de texto para inteiro.

### 4.2 Distribuição das classes

A distribuição dos dígitos no conjunto de treino é relativamente equilibrada, variando aproximadamente entre 9% e 11% por classe.

No problema binário, o dígito 5 representa aproximadamente 9% das imagens de treino. Por isso, a acurácia isolada não é uma métrica suficiente: um classificador que sempre preveja "não é 5" obteve cerca de 91% de acurácia, mas não identifica nenhuma instância positiva.

### 4.3 Classificação binária — detector de 5

Foi criado um classificador binário com `SGDClassifier(random_state=42)`, em que:

- `True` representa uma imagem do dígito 5;
- `False` representa todos os demais dígitos.

Os resultados obtidos com validação cruzada em três folds foram:

| Métrica / Modelo | Resultado |
|---|---|
| Acurácia do `SGDClassifier` | 95,035%; 96,035%; 96,040% |
| Acurácia do classificador trivial "Never 5" | aproximadamente 90,86%–91,27% |
| Precisão do `SGDClassifier` | 83,7088% |
| Recall do `SGDClassifier` | 65,1171% |
| F1-score do `SGDClassifier` | 73,2517% |

A matriz de confusão obtida com `cross_val_predict` foi:

|  | Previsto: Não é 5 | Previsto: É 5 |
|---|---:|---:|
| **Real: Não é 5** | 53.892 verdadeiros negativos | 687 falsos positivos |
| **Real: É 5** | 1.891 falsos negativos | 3.530 verdadeiros positivos |

### 4.4 Trade-off entre precisão e recall

Os scores de decisão foram utilizados para variar o limiar de classificação. Com o limiar padrão 0, o modelo prevê que o dígito observado é 5.

Um limiar maior foi ajustado para buscar **90% de precisão**:

- Precisão: 90,0035%;
- Recall: 47,9985%.

Nesse cenário, o modelo se torna mais conservador: reduz falsos positivos, mas deixa de detectar uma proporção maior de dígitos 5.

Também foram geradas:

- curva Precision-Recall;
- gráfico de precisão e recall em função do limiar;
- curva ROC.

### 4.5 Comparação `SGDClassifier` × `RandomForestClassifier`

A curva ROC mostrou que o modelo `RandomForestClassifier` apresentou melhor separação das classes positivas e negativas.

| Modelo | ROC/AUC | Precisão | Recall |
|---|---:|---:|---:|
| `SGDClassifier` | 96,0494% | 83,7088% | 65,1171% |
| `RandomForestClassifier` | 99,8344% | 98,9747% | 87,2533% |

A comparação indica que o `RandomForestClassifier` teve desempenho superior no problema binário segundo as métricas registradas.

### 4.6 Classificação multiclasse

Foram testadas três abordagens:

1. **SVC nativo:** utiliza internamente a estratégia One-vs-One por padrão e classificou corretamente o dígito de teste utilizado como 5;
2. **OneVsRestClassifier(SVC):** treinou 10 classificadores binários, um para cada classe;
3. **SGDClassifier:** foi treinado diretamente para as 10 classes.

Com `SGDClassifier` sem padronização, a acurácia obtida em validação cruzada com três folds foi:

- 87,745%;
- 85,835%;
- 86,980%.

Após aplicar `StandardScaler` aos dados de treino, os resultados foram:

- 89,835%;
- 89,020%;
- 90,095%.

Isso representa uma melhora em relação ao mesmo classificador sem padronização. O notebook registrou avisos de não convergência do `SGDClassifier`; aumentar `max_iter` ou ajustar outros hiperparâmetros seria uma possibilidade para experimentos futuros.

### 4.7 Classificação multirrótulo

Foi criada uma classificação com dois rótulos por imagem:

- o dígito pertence ao conjunto `{7, 8, 9}`;
- o dígito é ímpar.

Foi utilizado o `KNeighborsClassifier`, e o F1-score macro obtido com validação cruzada foi:

- **F1-score macro:** 97,6410%.

Para a primeira imagem do conjunto de treino, o modelo produziu os rótulos `[False, True]`, indicando que ela não pertence ao conjunto grande e é ímpar.

### 4.8 Classificação multioutput

Na etapa de classificação multioutput, ruído aleatório foi adicionado às imagens de treino e teste. Um `KNeighborsClassifier` foi treinado para reproduzir os pixels originais de cada imagem.

Como cada pixel é tratado como uma variável de saída com vários valores possíveis, o problema é uma generalização da classificação multirrótulo. O notebook apresenta a imagem limpa prevista pelo modelo a partir da entrada ruidosa.

## 5. Como Executar

1. Clone o repositório e entre na pasta do projeto:

```bash
git clone <URL_DO_REPOSITORIO>
cd ML_projetos/03-MNIST-classificacao
```

2. Crie e ative um ambiente virtual:

```bash
python -m venv .venv
source .venv/bin/activate
```

No Windows:

```powershell
.venv\Scripts\activate
```

3. Instale as dependências utilizadas no notebook:

```bash
python -m pip install jupyter scikit-learn numpy pandas matplotlib
```

4. Inicie o Jupyter:

```bash
jupyter notebook
```

5. Execute todas as células de `03-MNIST-classificacao.ipynb`.

Na primeira execução, o conjunto `mnist_784` será baixado do OpenML. É necessário acesso à internet nessa etapa e aguardar o download e o armazenamento em cache dos dados.

## 6. Conclusão

Os experimentos confirmaram que a acurácia isolada pode ser enganosa em conjuntos de dados desbalanceados. Para o detector do dígito 5, o `RandomForestClassifier` apresentou melhor precisão, recall e ROC/AUC do que o `SGDClassifier`.

Na classificação multiclasse, a padronização dos atributos aumentou a acurácia média do `SGDClassifier` em validação cruzada. A classificação multirrótulo obteve um alto F1-score macro, e o experimento multioutput demonstrou a capacidade do modelo de reconstruir uma versão limpa de uma imagem contendo ruído.
