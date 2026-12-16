# Estudos Práticos de Machine Learning

Repositório dedicado aos meus projetos, experimentos e anotações práticas baseados no livro **Mãos à Obra: Aprendizado de Máquina** (*Hands-On Machine Learning*, O'Reilly).

Além de acompanhar os exemplos do livro Mãos à Obra: Aprendizado de Máquina, deixe explícito que dentro de cada subpasta de projeto eu também desenvolvo testes próprios, variações de código e exercícios pessoais para fixar os conceitos e explorar diferentes abordagens, modelos e métricas.

Reflita isso tanto na seção Apresentação do Repositório quanto na descrição da Estrutura interna de cada projeto (mostrando que cada pasta pode conter os notebooks/scripts base do capítulo e arquivos/seções dedicados a exercícios e experimentos autorais).

Cada subpasta corresponde a um projeto ou estudo de caso específico, cobrindo desde a preparação e exploração de dados até o treinamento, ajuste de hiperparâmetros e avaliação de modelos.

## Índice de Projetos

| Subpasta | Tema / Problema | Técnicas e Modelos | Status |
| :--- | :--- | :--- | :--- |
| [01-Housing-Regressão](./caminho-da-pasta) | Previsão de preços de imóveis (Regressão) | `RandomForestRegressor`, Pipelines, Validação Cruzada, `GridSearchCV` (RMSE) | ✅ Concluído |
| [03-MNIST-Classificacão](./03-MNIST-classificacao) | Classificação Binária e Multiclasse de Dígitos Manuscritos com Visão Computacional (MNIST) | `SGDClassifier`, `RandomForestClassifier`, Matriz de Confusão, Precisão, *Recall*, F1-Score, ROC/AUC | 🚧 Em andamento |

## Stack Principal
- **Linguagem:** Python
- **Manipulação e Análise de Dados:** `pandas`, `numpy`
- **Machine Learning:** `scikit-learn`
- **Visualização e Ambiente:** `matplotlib`, Jupyter Notebooks

## Como Executar Localmente

1. **Clone o repositório e acesse a pasta do projeto desejado:**
   ```powershell
   git clone <URL_DO_REPOSITORIO>
   cd ML_projetos/<pasta-do-projeto>
