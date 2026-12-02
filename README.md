# Trabalho Prático de Machine Learning
## Desafio Kaggle: Ghouls, Goblins, and Ghosts... Boo!

Este projeto apresenta a análise exploratória dos dados (EDA), a preparação dos atributos e a comparação de diferentes técnicas de aprendizado de máquina para classificar criaturas em três categorias: `Ghoul`, `Goblin` e `Ghost`.

O trabalho foi desenvolvido em Python, utilizando Google Colab e bibliotecas de análise de dados e Machine Learning.

### 1. Objetivo

Comparar três técnicas distintas de classificação multiclasse, utilizando a acurácia como métrica oficial do desafio:

- Regressão Logística;
- Random Forest;
- Support Vector Machine (SVM), com kernel RBF.

Também foi utilizado um modelo baseline como referência de desempenho.

### 2. Tecnologias e bibliotecas

- Python 3.13.18
- Pandas 2.2.3
- NumPy
- Scikit-learn 1.6.1
- Matplotlib
- Seaborn

O notebook foi desenvolvido para execução no Google Colab, que já disponibiliza as principais bibliotecas utilizadas.

### 3. Arquivos necessários

Para executar o notebook, são necessários os seguintes arquivos, disponíveis na seção **Data** da competição Kaggle:

| Arquivo | Descrição |
|---|---|
| `train.csv` | Dados de treinamento, contendo os atributos e a variável-alvo. |
| `test.csv` | Dados de teste, sem a variável-alvo, utilizados para gerar previsões. |
| `sample_submission.csv` | Modelo de arquivo para submissão ao Kaggle. |

Os arquivos devem ser baixados e extraídos dos respectivos ZIPs antes da execução.

### 4. Como executar

**Etapa 1 — Acessar o Google Colab**

Acesse https://colab.research.google.com/ e entre com sua conta Google.

**Etapa 2 — Abrir o notebook**

Selecione a opção de carregar notebook e envie o arquivo `ML_Kaggle_Grosselli_Fragas.ipynb`.

**Etapa 3 — Enviar os arquivos de dados**

Na célula de importação dos dados, o notebook solicitará o envio dos arquivos caso eles ainda não estejam disponíveis no ambiente.

Selecione os três arquivos:

- `train.csv`
- `test.csv`
- `sample_submission.csv`

**Etapa 4 — Executar o notebook**

Após carregar os arquivos, execute as células em sequência, utilizando a opção:

`Ambiente de execução → Executar tudo`

A execução contempla as seguintes etapas:

1. Configuração do ambiente e importação dos dados;
2. Análise exploratória dos dados (EDA);
3. Preparação dos dados e engenharia de atributos;
4. Definição do protocolo de avaliação e baseline;
5. Treinamento e avaliação das três técnicas;
6. Comparação dos resultados;
7. Geração dos arquivos de submissão.

**Atenção:** aguarde a conclusão de todas as células. A validação cruzada e a busca de hiperparâmetros podem exigir alguns minutos de processamento.

### 5. Resultados e arquivos gerados

Ao final da execução, serão gerados quatro arquivos CSV, correspondentes às previsões de cada abordagem:

| Arquivo | Modelo |
|---|---|
| `submission_baseline.csv` | Baseline |
| `submission_regressao_logistica.csv` | Regressão Logística |
| `submission_random_forest.csv` | Random Forest |
| `submission_svm_rbf.csv` | SVM com kernel RBF |

Esses arquivos seguem o formato exigido pela competição e podem ser enviados individualmente na seção **Submit Predictions** do Kaggle.

### 6. Avaliação

A avaliação local utiliza validação cruzada estratificada, com semente fixa, permitindo comparar as técnicas sob o mesmo protocolo.

A métrica oficial da competição é a acurácia (*Accuracy*).

Os resultados são apresentados por meio de tabelas e gráficos, incluindo a comparação entre treino, validação e pontuações obtidas nas submissões do Kaggle.

### 7. Competição Kaggle

**Ghouls, Goblins, and Ghosts... Boo!**

Plataforma: Kaggle

https://www.kaggle.com/competitions/ghouls-goblins-and-ghosts-boo

**Integrantes:**
- Guilherme Grosselli
- Leticia de Fragas

**Disciplina:** Machine Learning