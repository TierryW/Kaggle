<h1 align='center'>Titanic — Machine Learning from Disaster</h1>

<p align="center">
<strong>Meu primeiro desafio público em Ciência de Dados</strong><br/>
Classificação e previsão de sobrevivência dos passageiros do <em>Titanic</em> utilizando técnicas de <em>Machine Learning</em>.
</p>

<p align="center">
<a href="https://www.kaggle.com/competitions/titanic">
<img src="https://img.shields.io/badge/Kaggle-Titanic%20Competition-20BEFF?logo=kaggle&logoColor=white">
</a>
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/XGBoost-189B5A">
<img src="https://img.shields.io/badge/Imbalanced--learn-8A2BE2">
<img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white">
</p>

---

## 📌 Sobre o Projeto

<div style="text-align: justify">

Projeto de Ciência de Dados desenvolvido a partir do desafio <em>Titanic - Machine Learning from Disaster</em>, disponibilizado na plataforma <em>Kaggle</em>, com o objetivo de prever a sobrevivência dos passageiros do <em>Titanic</em> utilizando técnicas de <em>Machine Learning</em>.

</div>

<div style="text-align: justify">

A proposta consiste em explorar características dos passageiros, como idade, gênero, classe socioeconômica, tarifa e relações familiares, buscando identificar padrões associados à sobrevivência durante o desastre.

</div>

<div style="text-align: justify">

Para isso, foram realizadas etapas de análise e preparação dos dados, desenvolvimento de modelos de classificação, comparação de métricas de desempenho e experimentação com técnicas de <em>Ensemble Learning</em>, buscando identificar a abordagem com melhor capacidade preditiva.

</div>

<div style="text-align: justify">

Este projeto representa meu primeiro desafio público em Ciência de Dados e uma oportunidade de aplicar conhecimentos de programação, análise de dados e aprendizado de máquina em um problema real de classificação.

</div>

---

## 🛠 Tecnologias Utilizadas

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Pandas-Análise_de_Dados-150458?logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/Scikit--learn-Machine_Learning-F7931E?logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/XGBoost-Gradient_Boosting-189B5A">
<img src="https://img.shields.io/badge/Imbalanced--learn-SMOTE-8A2BE2">
<img src="https://img.shields.io/badge/SciPy-Otimização-8CAAE6?logo=scipy&logoColor=white">
<img src="https://img.shields.io/badge/Jupyter_Notebook-Análise-F37626?logo=jupyter&logoColor=white">
<img src="https://img.shields.io/badge/Kaggle-Competição-20BEFF?logo=kaggle&logoColor=white">
<img src="https://img.shields.io/badge/Git-Versionamento-F05032?logo=git&logoColor=white">
<img src="https://img.shields.io/badge/GitHub-Repositório-181717?logo=github&logoColor=white">

</div>

---

## 🎯 Objetivos do projeto

O desafio consiste em utilizar informações dos passageiros do *Titanic* para desenvolver modelos capazes de identificar padrões relacionados à sobrevivência.

Diante desse cenário, o projeto busca:

- Realizar uma análise exploratória para compreender as características dos passageiros.
- Identificar padrões e relações entre as variáveis disponíveis e a sobrevivência.
- Preparar os dados para aplicação dos algoritmos de *Machine Learning*.
- Desenvolver e comparar diferentes modelos de classificação.
- Experimentar técnicas de balanceamento de classes, como SMOTE.
- Avaliar os modelos utilizando métricas de classificação.
- Explorar estratégias de combinação de algoritmos por meio de *Ensemble Learning*.
- Comparar os resultados obtidos na validação local com as pontuações da competição no *Kaggle*.

---

## 🎲 Base de dados

O conjunto de dados utilizado foi disponibilizado pela plataforma *Kaggle*:

- **Competição:** *Titanic - Machine Learning*
- **Plataforma:** *Kaggle*
- **Tipo de problema:** Classificação binária supervisionada.
- **Variável-alvo:** *Survived*

A competição disponibiliza dois arquivos principais:

- **train.csv:** conjunto de treinamento, contendo informações dos passageiros e a variável que indica se sobreviveram ou não.
- **test.csv:** conjunto de teste, contendo informações dos passageiros, mas sem a variável-alvo, utilizada para gerar as previsões submetidas à competição.

### Grupos de variáveis

As informações disponíveis permitem explorar diferentes características dos passageiros:

- **Identificação:** identificador do passageiro (*PassengerId*).
- **Socioeconômicas:** classe da passagem (*Pclass*) e tarifa paga (*Fare*).
- **Demográficas:** idade (*Age*), gênero (*Sex*) e número da cabine (*Cabin*).
- **Familiares:** quantidade de irmãos e cônjuges a bordo (*SibSp*) e quantidade de pais e filhos a bordo (*Parch*).
- **Embarque:** porto de embarque (*Embarked*).
- **Informações adicionais:** nome do passageiro (*Name*) e identificação do bilhete (*Ticket*).

### Variável-alvo

A variável *Survived* representa a situação de sobrevivência do passageiro:

- **0:** Não sobreviveu
- **1:** Sobreviveu

---

## 📘 Metodologia

### Pré-processamento

Para preparar os dados para os algoritmos de classificação, foram realizadas etapas de tratamento e transformação das variáveis.

Entre os procedimentos realizados, destacam-se:

- Tratamento de valores ausentes.
- Transformação de variáveis categóricas.
- Codificação de informações para utilização nos modelos.
- Preparação das variáveis numéricas.
- Separação dos conjuntos utilizados no treinamento e na avaliação.
- Adequação dos dados às necessidades de cada algoritmo.

### Modelagem

Foram implementados e comparados seis modelos de classificação:

- ***RandomForest:*** algoritmo baseado na combinação de múltiplas árvores de decisão, utilizando amostragens e subconjuntos de variáveis.

- ***XGBoost:*** algoritmo de *Gradient Boosting* que constrói modelos sequenciais para melhorar progressivamente as previsões.

- ***XGBoost* com SMOTE:** aplicação do *XGBoost* em conjunto com a técnica SMOTE (*Synthetic Minority Over-sampling Technique*), utilizada para gerar amostras sintéticas da classe minoritária durante o treinamento.

- **SVC:** classificador baseado em Máquinas de Vetores de Suporte (*Support Vector Classification*).

- ***ExtraTrees:*** algoritmo baseado em um conjunto de árvores de decisão com maior aleatoriedade durante sua construção.

- ***VotingClassifier*:** estratégia de *Ensemble Learning* que combina as previsões do *XGBoost* e do *ExtraTrees*, buscando aproveitar características complementares dos modelos.


### Avaliação dos modelos

Para comparar os resultados, foram utilizadas diferentes métricas de avaliação:

- ***Accuracy:*** proporção de previsões corretas em relação ao total de observações.
- ***Precision:*** proporção de previsões positivas que realmente pertencem à classe positiva.
- ***Recall:*** proporção de observações positivas corretamente identificadas pelo modelo.
- ***F1-score:*** média harmônica entre *Precision* e *Recall*.
- ***Score* do *Kaggle:*** pontuação obtida nas submissões realizadas na competição.

As métricas foram analisadas separadamente para as classes 0 e 1, permitindo observar o comportamento dos modelos tanto na identificação de passageiros que não sobreviveram quanto na identificação dos sobreviventes.

---

## 🧮 Resultados

Após o desenvolvimento e a comparação dos algoritmos, foram observadas diferenças de desempenho entre os modelos, tanto nas métricas calculadas localmente quanto nas pontuações obtidas na competição do *Kaggle*.

| **Métrica** | `RandomForest` | `XGBoost` | `XGBoost(SMOTE)` | `SCV` | `ExtraTrees` | `VotingClassifier` |
| --- | --- | --- | --- | --- | --- | --- |
| `Accuracy` | **0.91** | 0.90 | 0.88 | 0.84 | 0.88 | 0.89 |
| `Precission` (Classe 0) | **0.92** | 0.90 | 0.88 | 0.86 | 0.86 | 0.88 |
| `F1-score` (Classe 0) | **0.93** | 0.92 | 0.91 | 0.88 | 0.90 | 0.91 |
| `Recall` (Classe 0) | 0.94 | **0.95** | 0.93 | 0.89 | **0.95** | 0.94 |
| `Precission` (Classe 1) | **0.90** | **0.90** | 0.88 | 0.82 | **0.90** | **0.90** |
| `F1-score` (Classe 1) | **0.88** | 0.87 | 0.84 | 0.79 | 0.83 | 0.84 |
| `Recall` (Classe 1) | **0.87** | 0.83 | 0.80 | 0.76 | 0.76 | 0.80 |
| `Score - Kaggle` | 0.75837 | 0.76794 | 0.77511 | 0.77511 | 0.77990 | **0.78947** |

### Análise dos resultados

A comparação demonstrou que os diferentes algoritmos apresentaram comportamentos distintos diante do problema de classificação da sobrevivência.

### RandomForest

Apresentou o melhor resultado em diversas métricas locais, alcançando *Accuracy* de 0.91 e *F1-score* de 0.88 para a classe 1.

Apesar do desempenho expressivo na avaliação local, seu resultado na competição do *Kaggle* foi inferior ao dos demais modelos, atingindo 0.75837.

### XGBoost

Apresentou resultados consistentes, destacando-se principalmente no *Recall* da classe 0, com 0.95.

Seu desempenho demonstrou boa capacidade de identificação dos passageiros que não sobreviveram, além de apresentar um *score* de 0.76794 no *Kaggle*.

### XGBoost com SMOTE

A aplicação do SMOTE proporcionou uma melhora no score da competição em comparação ao *XGBoost* tradicional, passando de 0.76794 para 0.77511.

Entretanto, essa melhoria foi acompanhada pela redução de algumas métricas locais, demonstrando que o balanceamento de classes não necessariamente proporciona ganhos em todos os indicadores de desempenho.

### ExtraTrees

Apresentou um desempenho competitivo, alcançando *score* de 0.77990 no *Kaggle* e superando os demais modelos individuais avaliados.

Esse resultado demonstrou o potencial de métodos baseados em conjuntos de árvores de decisão para o problema proposto.

### VotingClassifier

A combinação dos modelos *XGBoost* e *ExtraTrees* usando *VotingClassifier* apresentou o melhor resultado geral na competição, alcançando score de 0.78947.

Esse resultado reforça o potencial das técnicas de *Ensemble Learning*, que permitem combinar diferentes algoritmos e aproveitar características complementares para melhorar a capacidade preditiva.

---

## 🏆 Modelo com melhor desempenho: VotingClassifier

<p align="center">
<img src="https://img.shields.io/badge/Kaggle%20Score-0.78947-FFD700?style=for-the-badge&logo=kaggle&logoColor=black">
</p>

Considerando os resultados obtidos na competição, o *VotingClassifier* foi o modelo mais eficiente entre as abordagens testadas, seguido pelo *ExtraTrees*.

Embora o *RandomForest* tenha apresentado os melhores resultados em diversas métricas locais, sua pontuação no *Kaggle* foi inferior à dos modelos que obtiveram melhor desempenho na competição.

Essa diferença evidencia a importância de avaliar a capacidade de generalização dos modelos e não considerar apenas uma única métrica calculada durante a validação local.

---

## 💡 Principais aprendizados

A realização deste desafio proporcionou a oportunidade de aplicar conceitos importantes de Ciência de Dados e *Machine Learning* em um problema de classificação.

Entre os principais aprendizados, destacam-se:

- Compreensão das etapas de um projeto de *Machine Learning* supervisionado.
- Análise exploratória e interpretação de variáveis.
- Preparação de dados para algoritmos de classificação.
- Aplicação e comparação de diferentes modelos preditivos.
- Interpretação de métricas como *Accuracy*, *Precision*, *Recall* e *F1-score*.
- Experimentação com técnicas de balanceamento de classes utilizando SMOTE.
- Aplicação de *Ensemble Learning* com *VotingClassifier*.
- Comparação entre resultados de validação local e pontuações obtidas em uma competição.
- Importância da experimentação e da escolha adequada de métricas para avaliar modelos.

---

## 📚 Bibliotecas utilizadas

```python
import pandas as pd

from sklearn.ensemble import RandomForestClassifier, ExtraTreesClassifier, VotingClassifier
from xgboost import XGBClassifier
from sklearn.svm import SVC

from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from imblearn.pipeline import Pipeline as ImbPipeline

from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from imblearn.over_sampling import SMOTE
from sklearn.model_selection import StratifiedKFold, RandomizedSearchCV, GridSearchCV
from sklearn.metrics import classification_report
from scipy.stats import randint
```

---

## 📁 Estrutura do repositório

```text
📂 Kaggle/ Titanic/
│
├── data/
|   ├── train.csv
|   └── test.csv
│
├── notebook/
│   └── Kaggle_Titanic.ipynb
│
├── scores/
│   ├── ensemble_pipeline_kaggle.png
│   ├── extra_pipeline_kaggle.png
│   ├── randomforest_pipeline_kaggle.png
│   ├── svc_scaler_pipeline_kaggle.png
│   ├── xgb_pipeline_kaggle.png
│   └── xgb_smote_pipeline_kaggle.png
│
├── submissions/
│   ├── titanic_ensemble_pipeline.csv
│   ├── titanic_extra_pipeline.csv
│   ├── titanic_randomforest_pipeline.csv
│   ├── titanic_svc_scaler_pipeline.csv
│   ├── titanic_xgb_pipeline.csv
│   └── titanic_xgb_smote_pipeline.csv
|
├── README.md
│
└── requirements.txt
```

---

## 🚀 Como executar o projeto

1. Clone este repositório:

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
```

2. Acesse a pasta do projeto:

```bash
cd Kaggle/Titanic
```

3. Crie um ambiente virtual:

```bash
python -m venv venv
```

4. Ative o ambiente virtual:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

5. Instale as dependências:

```bash
pip install -r requirements.txt
```

6. Abra o *Jupyter Notebook*:

```bash
jupyter notebook
```

**Abra a pasta *`notebook`* contendo o `Kaggle_Titanic.ipynb` e execute as células para reproduzir a análise exploratória, a preparação dos dados, o treinamento dos modelos e a avaliação dos resultados.**

> **Observação:** os arquivos `train.csv` e `test.csv` deve estar no diretório esperado pelo código.

---

## ✔️ Considerações Finais

<div style="text-align: justify">

A partir dos experimentos realizados, foi possível observar que diferentes algoritmos apresentam comportamentos distintos diante de um mesmo problema de classificação. O <em>RandomForest</em> demonstrou excelente desempenho nas métricas de avaliação local, enquanto o <em>XGBoost</em> apresentou resultados consistentes, especialmente no <em>Recall</em> da classe 0. A aplicação do SMOTE proporcionou uma melhora na pontuação do <em>Kaggle</em> em relação ao <em>XGBoost</em> tradicional, enquanto o <em>ExtraTrees</em> apresentou o melhor resultado entre os modelos individuais.

</div>

<div style="text-align: justify">

Por fim, a combinação do <em>XGBoost</em> e do <em>ExtraTrees</em> por meio do <em>VotingClassifier</em> alcançou a maior pontuação na competição, com <em>score</em> de 0.78947. Esse resultado demonstrou o potencial das técnicas de <em>Ensemble Learning</em> e reforçou a importância de experimentar diferentes estratégias de modelagem para encontrar soluções com melhor desempenho preditivo.

</div>

<div style="text-align: justify">

Um dos principais aprendizados foi compreender que uma boa performance nas métricas locais não garante necessariamente uma pontuação superior em dados não utilizados durante o treinamento. Dessa forma, a avaliação dos modelos deve considerar diferentes métricas, estratégias de validação e, quando aplicável, resultados obtidos em conjuntos de dados externos.

</div>

<div style="text-align: justify">

Por ser meu primeiro desafio público em Ciência de Dados, este projeto também representa uma etapa importante do meu desenvolvimento na área, permitindo transformar conhecimentos teóricos em experimentações práticas e aprofundar meu entendimento sobre análise de dados, classificação e aprendizado de máquina.

</div>

---

## 🔗 Referências

- [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)
- [ColumnTransformer](https://scikit-learn.ru/stable/modules/generated/sklearn.compose.ColumnTransformer.html)
- [ExtraTreesClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.ExtraTreesClassifier.html)
- [ImbPipeline](https://imbalanced-learn.org/stable/references/generated/imblearn.pipeline.Pipeline.html)
- [Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html)
- [RandomizedSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html)
- [RandomForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [SimpleImputer](https://scikit-learn.org/stable/modules/generated/sklearn.impute.SimpleImputer.html)
- [VotingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.VotingClassifier.html)
- [XGBoost](https://xgboost.readthedocs.io/en/stable/parameter.html)

---

### Obrigado pela atenção!!   =)

