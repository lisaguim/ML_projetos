# 03 - Classificação com MNIST

## Status do Projeto

> **Em andamento — projeto de estudo.**
>
> Este repositório contém exercícios e experimentos em desenvolvimento. Parte do conteúdo já foi implementado no notebook, mas métricas finais, comparação completa entre modelos e documentação dos resultados ainda estão em construção.

## Objetivo e Contexto

Este projeto tem como objetivo estudar problemas de **classificação binária e multiclasse** usando o conjunto de dados de dígitos MNIST.

Os principais temas planejados ou em desenvolvimento são:

- compreender o formato do conjunto de dados MNIST, composto por imagens 28 × 28 em escala de cinza;
- carregar os dados por meio de `fetch_openml("mnist_784")`;
- separar os dados em conjuntos de treinamento e teste;
- implementar um classificador binário que identifique se um dígito é ou não o número 5;
- avaliar modelos com validação cruzada, matriz de confusão, precisão, recall e F1-score;
- analisar trade-offs por meio de limiar de decisão, curva Precision-Recall e curva ROC/AUC;
- comparar abordagens para classificação binária, incluindo `SGDClassifier` e `RandomForestClassifier`;
- iniciar experimentos de classificação multiclasse com `SVC`, estratégia One-vs-Rest e `SGDClassifier`;
- estudar o efeito da padronização dos atributos em modelos multiclasse.

Este é um projeto educacional e não há métricas finais consolidadas neste README enquanto os experimentos não estiverem concluídos e validados.

## Estrutura do Repositório

```text
03-MNIST-classificacao/
├── 03-MNIST-classificacao.ipynb  # Notebook com os exercícios e experimentos
├── README.md                     # Documentação do projeto
└── .ipynb_checkpoints/           # Arquivos temporários gerados pelo Jupyter
```

O arquivo principal é o notebook `03-MNIST-classificacao.ipynb`. Os dados utilizados não estão armazenados na pasta: o notebook os obtém diretamente do OpenML por meio do Scikit-Learn.

## Como Executar / Preparar o Ambiente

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

No Windows, a ativação pode ser feita com:

```bash
.venv\Scripts\activate
```

3. Instale as principais dependências usadas pelo notebook:

```bash
python -m pip install jupyter scikit-learn numpy pandas matplotlib
```

4. Abra o Jupyter Notebook:

```bash
jupyter notebook
```

5. Execute `03-MNIST-classificacao.ipynb` célula por célula.

Na primeira execução, o conjunto `mnist_784` será baixado do OpenML. É necessário ter acesso à internet nessa etapa e aguardar a conclusão do download/cache.

## Próximos Passos (Checklist)

- [ ] Revisar e corrigir nomes de variáveis e erros encontrados durante a execução do notebook.
- [ ] Executar todas as células e registrar quais partes estão completas ou precisam ser ajustadas.
- [ ] Validar a divisão original de treinamento/teste e documentar o formato dos dados.
- [ ] Consolidar a avaliação do classificador binário `SGDClassifier`.
- [ ] Comparar o desempenho binário de `SGDClassifier` e `RandomForestClassifier`.
- [ ] Registrar métricas apenas após as execuções serem concluídas: precisão, recall, F1-score e ROC/AUC.
- [ ] Finalizar os gráficos de limiar, Precision-Recall e curva ROC com interpretações verificadas.
- [ ] Completar os experimentos multiclasse com `SVC`, One-vs-Rest e `SGDClassifier`.
- [ ] Avaliar o impacto do `StandardScaler` na classificação multiclasse.
- [ ] Organizar o notebook em seções, remover testes provisórios e manter saídas consistentes.
- [ ] Documentar decisões, comparações e conclusões obtidas ao final dos experimentos.
