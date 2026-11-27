<h1 align="center">Kaggle — Projetos de Ciência de Dados e <em>Machine Learning</em></h1>

<p align="center">
<strong>Explorando dados, desenvolvendo modelos e transformando informações em previsões.</strong><br/>
Repositório dedicado à resolução de desafios de Ciência de Dados e <em>Machine Learning</em> disponibilizados na plataforma <em>Kaggle</em>.
</p>

<p align="center">
<a href="https://www.kaggle.com/tierrywillis">
<img src="https://img.shields.io/badge/Kaggle-Profile-20BEFF?logo=kaggle&logoColor=white">
</a>
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/XGBoost-189B5A">
<img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white">
</p>

---

## 📌 Sobre o Repositório

<div style="text-align: justify">

Este repositório reúne projetos desenvolvidos a partir de competições e desafios de Ciência de Dados disponibilizados na plataforma *Kaggle*.

O objetivo é aplicar, desenvolver e aprofundar conhecimentos em análise exploratória de dados, estatística, preparação de dados e algoritmos de *Machine Learning*, utilizando problemas reais como oportunidade de aprendizado e experimentação.

Cada projeto apresenta um fluxo de desenvolvimento próprio, contemplando desde a compreensão do problema e investigação dos dados até a construção, otimização e avaliação dos modelos preditivos.

Também são exploradas diferentes estratégias de modelagem, técnicas de validação cruzada, otimização de hiperparâmetros e métodos de *Ensemble Learning*, buscando identificar abordagens com melhor capacidade de generalização.

</div>

---

## 🎯 Objetivos

Os projetos reunidos neste repositório têm como principais objetivos:

- Desenvolver habilidades práticas em Ciência de Dados e *Machine Learning*.
- Aplicar técnicas de análise exploratória e interpretação de dados.
- Investigar relações, padrões e tendências presentes nos conjuntos de dados.
- Desenvolver processos de tratamento e preparação de dados.
- Implementar e comparar diferentes algoritmos de aprendizado de máquina.
- Experimentar técnicas de otimização de hiperparâmetros.
- Avaliar modelos utilizando métricas adequadas a cada problema.
- Explorar estratégias de combinação de modelos por meio de *Ensemble Learning*.
- Participar de competições e acompanhar os resultados obtidos no *Kaggle*.
- Documentar experimentos, resultados e aprendizados de cada projeto.

---

## 🛠 Tecnologias e Ferramentas

As principais tecnologias e ferramentas utilizadas nos projetos são:

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white">
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/XGBoost-189B5A">
<img src="https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white">
<img src="https://img.shields.io/badge/Imbalanced--learn-8A2BE2">
<img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white">
<img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white">
<img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white">
<img src="https://img.shields.io/badge/Kaggle-20BEFF?logo=kaggle&logoColor=white">

</div>

---

## 📂 Projetos Desenvolvidos

Atualmente, o repositório reúne dois projetos, de classificação e regressão, permitindo explorar diferentes abordagens de aprendizado supervisionado.

<h3 align='center'>Titanic — Machine Learning from Disaster</h3>

<details>
<summary><strong>📌 Classificação: Previsão de sobrevivência dos passageiros</strong></summary>

<br/>

<p align="center">
<a href="https://www.kaggle.com/competitions/titanic">
<img src="https://img.shields.io/badge/Kaggle-Titanic%20Competition-20BEFF?logo=kaggle&logoColor=white">
</a>
<img src="https://img.shields.io/badge/Tipo-Classificação-8A2BE2">
</p>

**Objetivo:** desenvolver modelos capazes de prever a sobrevivência dos passageiros do *Titanic* com base em características demográficas, socioeconômicas e familiares.

### Principais técnicas utilizadas

- Tratamento de valores ausentes.
- Codificação de variáveis categóricas.
- Padronização de variáveis numéricas.
- Classificação supervisionada.
- Balanceamento de classes utilizando SMOTE.
- Otimização de hiperparâmetros.
- *Ensemble Learning* com *VotingClassifier*.


### Modelos desenvolvidos

- *RandomForestClassifier*.
- *XGBClassifier*.
- *XGBClassifier* com SMOTE.
- SVC.
- *ExtraTreesClassifier*.
- *VotingClassifier*.

### Melhor resultado na competição

<p align="center">
<img src="https://img.shields.io/badge/Kaggle%20Score-0.78947-FFD700?style=for-the-badge&logo=kaggle&logoColor=black">
</p>

**Modelo selecionado:** *VotingClassifier*, combinando *XGBoost* e *ExtraTrees*.

*Acesso ao projeto:* `Titanic/`

**Principais aprendizados:** classificação supervisionada, avaliação de modelos, tratamento de classes desbalanceadas e combinação de algoritmos.

</details>

<h3 align='center'>House Prices — Advanced Regression Techniques</h3>

<details>
<summary><strong>📌 Regressão: Previsão dos preços de imóveis</strong></summary>

<br/>

<p align="center">
<a href="https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques">
<img src="https://img.shields.io/badge/Kaggle-House%20Prices%20Competition-20BEFF?logo=kaggle&logoColor=white">
</a>
<img src="https://img.shields.io/badge/Tipo-Regressão-189B5A">
</p>

**Objetivo:** desenvolver modelos capazes de estimar os preços de venda de imóveis, utilizando características estruturais, geográficas e socioeconômicas.

### Principais técnicas utilizadas:

- Tratamento de valores ausentes.
- Codificação de variáveis categóricas.
- Padronização de variáveis numéricas.
- Transformação logarítmica da variável-alvo.
- Otimização de hiperparâmetros.
- Validação cruzada.
- *Ensemble Learning* com *VotingRegressor*.

### Modelos desenvolvidos:

- SVR.
- *XGBRegressor*.
- *ExtraTreesRegressor*.
- *VotingRegressor*.

### Melhores resultados na competição:

<p align="center">
<img src="https://img.shields.io/badge/Kaggle%20Score-0.11780-FFD700?style=for-the-badge&logo=kaggle&logoColor=black">
</p>

**Modelo selecionado:** *VotingRegressor*, combinando SVR e *XGBoost* com `pesos [2, 1]`.

**Acesso ao projeto:** `House_Prices/`

**Principais aprendizados:** regressão supervisionada, transformação da variável-alvo, otimização de hiperparâmetros e combinação ponderada de modelos.

</details>

---

## 📊 Resumo dos Projetos

| **Projeto Problema** | **Melhor modelo** | ***Score Kaggle*** | 
| --- | --- | --- |
| *Titanic* - Classificação | *VotingClassifier* | 0.78947 |
| *House Prices* - Regressão | *VotingClassifier* | 0.11780 |

**Observação:** os *scores* apresentados correspondem às métricas específicas de cada competição. Portanto, não devem ser comparados diretamente entre si, pois representam problemas e critérios de avaliação diferentes.

---

## 🧠 Fluxo de Desenvolvimento

Embora cada competição apresente características próprias, os projetos seguem uma estrutura geral de desenvolvimento:

- **Compreensão do problema:** identificação dos objetivos, características dos dados e critérios de avaliação da competição.
- **Pré-processamento:** tratamento de valores ausentes, transformação e preparação das variáveis.
- **Modelagem:** implementação de diferentes algoritmos de aprendizado de máquina.
- **Otimização:** experimentação com hiperparâmetros utilizando técnicas de busca.
- **Validação:** avaliação dos modelos por meio de métricas e validação cruzada.
- ***Ensemble Learning:*** experimentação com combinações de modelos, quando aplicável.
- **Submissão:** geração dos arquivos de previsão e avaliação dos resultados na plataforma *Kaggle*.
- **Documentação:** registro dos experimentos, resultados e principais aprendizados.

---

## 📁 Estrutura do Repositório

```text
📂 Kaggle/
│
├── House_Prices/
│   ├── data/
│   ├── notebook/
│   ├── scores/
│   ├── submissions/
│   ├── README.md
│   └── requirements.txt
|
├── Titanic/
│   ├── data/
│   ├── notebook/
│   ├── scores/
│   ├── submissions/
│   ├── README.md
│   └── requirements.txt
|
└── README.md
```

**Cada projeto possui sua própria documentação, *notebooks*, dados, resultados e arquivos de submissão, permitindo consultar individualmente as etapas de desenvolvimento e os experimentos realizados.**

---

## 💡 Principais Aprendizados

O desenvolvimento dos projetos presentes neste repositório proporciona uma oportunidade contínua de aprendizado e aplicação prática de conceitos de Ciência de Dados.

Entre os principais conhecimentos desenvolvidos, destacam-se:

- Manipulação e análise de conjuntos de dados utilizando *Python*.
- Aplicação de técnicas de análise exploratória.
- Tratamento e preparação de variáveis numéricas e categóricas.
- Desenvolvimento de modelos de classificação e regressão.
- Interpretação de métricas de avaliação.
- Otimização de hiperparâmetros.
- Aplicação de validação cruzada.
- Experimentação com diferentes algoritmos de aprendizado de máquina.
- Utilização de técnicas de *Ensemble Learning*.
- Comparação entre resultados de validação local e desempenho em competições.
- Organização, documentação e versionamento de projetos.

---

## 🔗 Referências

- [Kaggle Competitions](https://www.kaggle.com/competitions)
- [ColumnTransformer](https://scikit-learn.ru/stable/modules/generated/sklearn.compose.ColumnTransformer.html)
- [ExtraTreesClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.ExtraTreesClassifier.html)
- [ExtraTreesRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.ExtraTreesRegressor.html)
- [ImbPipeline](https://imbalanced-learn.org/stable/references/generated/imblearn.pipeline.Pipeline.html)
- [Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html)
- [RandomizedSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html)
- [RandomForest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [SimpleImputer](https://scikit-learn.org/stable/modules/generated/sklearn.impute.SimpleImputer.html)
- [TransformedTargetRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.compose.TransformedTargetRegressor.html)
- [VotingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.VotingClassifier.html)
- [VotingRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.VotingRegressor.html)
- [XGBoost](https://xgboost.readthedocs.io/en/stable/parameter.html)

---

### Obrigado pela atenção!! =)

