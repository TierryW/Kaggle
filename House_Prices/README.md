<h1 align='center'>House Prices — Advanced Regression Techniques</h1>

<p align="center">
<strong>Previsão de preços de imóveis utilizando Machine Learning</strong><br/>
Regressão e estimativa dos preços de venda de imóveis, utilizando técnicas de <em>Machine Learning</em>.
</p>

<p align="center">
<a href="https://www.kaggle.com/competitions/titanic">
<img src="https://img.shields.io/badge/Kaggle-Titanic%20Competition-20BEFF?logo=kaggle&logoColor=white">
</a>
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/XGBoost-189B5A">
<img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white">
</p>

---

## 📌 Sobre o Projeto

<div style="text-align: justify">

Projeto de Ciência de Dados desenvolvido a partir do desafio *House Prices - Advanced Regression Techniques*, disponibilizado na plataforma *Kaggle*, com o objetivo de prever os preços de venda de imóveis utilizando técnicas de *Machine Learning*.

A proposta consiste em explorar diferentes características dos imóveis, como área construída, qualidade dos materiais, localização, condições estruturais, quantidade de cômodos e ano de construção, buscando identificar padrões que influenciam seus respectivos valores de mercado.

Para isso, foram realizadas etapas de análise exploratória, tratamento e preparação dos dados, desenvolvimento de modelos de regressão, otimização de hiperparâmetros e comparação de métricas de desempenho.

Também foram exploradas estratégias de *Ensemble Learning*, buscando combinar diferentes algoritmos e aproveitar suas características complementares para melhorar a capacidade preditiva.

O projeto permitiu aplicar conhecimentos de programação, análise de dados, regressão e aprendizado de máquina em um problema real de previsão de valores imobiliários.

</div>

---

## 🛠 Tecnologias Utilizadas

<div align="center">

<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/Pandas-Análise_de_Dados-150458?logo=pandas&logoColor=white">
<img src="https://img.shields.io/badge/NumPy-Computação_Numérica-013243?logo=numpy&logoColor=white">
<img src="https://img.shields.io/badge/Scikit--learn-Machine_Learning-F7931E?logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/XGBoost-Gradient_Boosting-189B5A">
<img src="https://img.shields.io/badge/SciPy-Otimização-8CAAE6?logo=scipy&logoColor=white">
<img src="https://img.shields.io/badge/Jupyter_Notebook-Análise-F37626?logo=jupyter&logoColor=white">
<img src="https://img.shields.io/badge/Kaggle-Competição-20BEFF?logo=kaggle&logoColor=white">
<img src="https://img.shields.io/badge/Git-Versionamento-F05032?logo=git&logoColor=white">
<img src="https://img.shields.io/badge/GitHub-Repositório-181717?logo=github&logoColor=white">

</div>

---

## 🎯 Objetivos do Projeto

O desafio consiste em utilizar informações relacionadas às características dos imóveis para desenvolver modelos capazes de estimar seus respectivos preços de venda.

Diante desse cenário, o projeto busca:

- Realizar uma análise exploratória para compreender as características do conjunto de dados.
- Identificar padrões e relações entre as variáveis disponíveis e os preços dos imóveis.
- Investigar a distribuição da variável-alvo e possíveis assimetrias.
- Preparar os dados para aplicação dos algoritmos de regressão.
- Desenvolver e comparar diferentes modelos de *Machine Learning*.
- Aplicar técnicas de transformação da variável-alvo.
- Otimizar os hiperparâmetros utilizando *RandomizedSearchCV*.
- Avaliar os modelos por meio de validação cruzada e da métrica RMSLE.
- Experimentar estratégias de combinação de algoritmos utilizando *VotingRegressor*.
- Comparar os resultados da validação local com as pontuações obtidas na competição do *Kaggle*.

---

## 🎲 Base de Dados

O conjunto de dados utilizado foi disponibilizado pela plataforma *Kaggle*:

- **Competição:** *House Prices - Advanced Regression Techniques*
- **Plataforma:** *Kaggle*
- **Tipo de problema:** Regressão supervisionada.
- **Variável-alvo:** *SalePrice*.

A competição disponibiliza dois arquivos principais:

- **train.csv:** conjunto de treinamento, contendo características dos imóveis e seus respectivos preços de venda.
- **test.csv:** conjunto de teste, contendo características dos imóveis, mas sem a variável-alvo, utilizado para gerar as previsões submetidas à competição.

### Grupos de Variáveis

As informações disponíveis permitem explorar diferentes características dos imóveis:

- **Identificação:** identificador do imóvel (*Id*).
- **Localização:** bairro (*Neighborhood*), zona de classificação do imóvel (*MSZoning*) e configuração do terreno (*LotConfig*).
- **Características do terreno:** área do lote (*LotArea*), inclinação (*LandSlope*) e formato (*LotShape*).
- **Características estruturais:** tipo de construção (*BldgType*), estilo da residência (*HouseStyle*) e material do telhado (*RoofMatl*).
- **Qualidade e condições:** qualidade geral (*OverallQual*), condição geral (*OverallCond*) e qualidade dos acabamentos (*ExterQual*).
- **Características internas:** área habitável (*GrLivArea*), quantidade de quartos (*BedroomAbvGr*), banheiros (*FullBath*) e cozinhas (*KitchenAbvGr*).
- **Informações temporais:** ano de construção (*YearBuilt*) e ano da última reforma (*YearRemodAdd*).
- **Características adicionais:** área de garagem (*GarageArea*), área do porão (*TotalBsmtSF*) e lareira (*Fireplaces*).

### Variável-alvo

A variável *SalePrice* representa o preço final de venda do imóvel.

**Por se tratar de um problema de regressão, o objetivo consiste em estimar um valor numérico contínuo para cada imóvel presente no conjunto de teste.**

---

## 📘 Metodologia

### Pré-processamento

Para preparar os dados para os algoritmos de regressão, foram desenvolvidas etapas de tratamento e transformação das variáveis.

O pré-processamento foi estruturado utilizando *ColumnTransformer* e *Pipeline* do *Scikit-learn*, permitindo organizar as transformações de acordo com os tipos de variáveis.

Entre os procedimentos utilizados, destacam-se:

- Tratamento de valores ausentes.
- Imputação de valores numéricos utilizando a mediana.
- Padronização das variáveis numéricas utilizando StandardScaler.
- Preparação e transformação das variáveis categóricas.
- Organização das transformações em um pipeline de pré-processamento.
- Integração do pré-processamento ao treinamento dos modelos.

### Transformação da Variável-Alvo

Uma das estratégias utilizadas foi a transformação logarítmica da variável *SalePrice*.

Como os preços dos imóveis apresentam assimetria positiva, foi utilizada a função *log1p*, por meio de *TransformedTargetRegressor*, durante o treinamento dos modelos.

A transformação aplicada é:

<p align="center">
  <img src="images/cal1.png" alt="Cal1">
</p>

Para recuperar os valores na escala original, foi utilizada a transformação inversa:

<p align="center">
  <img src="images/cal2.png" alt="Cal2">
</p>

Essa abordagem permite trabalhar com uma distribuição transformada durante o treinamento, mantendo as previsões na escala original dos preços.

### Modelagem

Foram implementados e comparados quatro modelos de regressão:

- **SVR (*Support Vector Regression*):** algoritmo baseado em Máquinas de Vetores de Suporte, capaz de identificar relações não lineares entre as variáveis e a variável-alvo por meio de funções de *kernel*.
- ***XGBoost:*** algoritmo de *Gradient Boosting* baseado em árvores de decisão, que constrói modelos sequenciais para reduzir progressivamente os erros de previsão.
- ***ExtraTrees:*** algoritmo baseado em conjuntos de árvores de decisão com maior aleatoriedade durante sua construção, permitindo capturar relações não lineares e diferentes interações entre as variáveis.

- ***VotingRegressor*:** estratégia de *Ensemble Learning* que combina as previsões do *SVR* e do *XGBoost*, buscando aproveitar características complementares dos modelos.

### Avaliação dos Modelos

A principal métrica utilizada para avaliar os modelos foi o RMSLE (*Root Mean Squared Logarithmic Error*), que também é utilizada na avaliação da competição do *Kaggle*.

**Quanto menor o RMSLE, melhor o desempenho do modelo.**

Além da métrica principal, foram analisados:

- **RMSLE médio na validação cruzada:** permite avaliar o desempenho médio do modelo em diferentes divisões dos dados.
- **Desvio-padrão da validação cruzada:** indica a variação dos resultados entre os *folds*.
- ***Score* do *Kaggle*:** representa o desempenho obtido nas submissões realizadas na competição.

---

## 🧮 Resultados

Após o desenvolvimento e a comparação dos algoritmos, foram observadas diferenças de desempenho entre os modelos, tanto nas métricas calculadas durante a validação cruzada quanto nas pontuações obtidas na competição do *Kaggle*.

| **Métrica** | `SVR` | `XGBoost` | `ExtraTrees` | `VotingRegressor` |
| --- | --- | --- | --- | --- |
| Melhor RMSLE na validação cruzada | 0.12139 | 0.12525 | 0.14050 | **0.11899** |
| Desvio-padrão da validação cruzada | 0.02 | 0.02 | **0.01** | 0.02 |
| `Score - Kaggle` | 0.11835 | 0.12708 | 0.14411 | **0.11780** |

### Análise dos Resultados

A comparação demonstrou que os diferentes algoritmos apresentaram comportamentos distintos diante do problema de previsão dos preços dos imóveis.

### SVR

O SVR apresentou um bom desempenho individual, alcançando RMSLE de 0.12139 na validação cruzada e *score* de 0.11835 no *Kaggle*.

Além disso, demonstrou estabilidade durante a validação cruzada, com desvio-padrão de 0.02.

Seu desempenho indica que o algoritmo conseguiu identificar padrões relevantes entre as características dos imóveis e seus respectivos preços de venda.

### XGBoost

O *XGBoost* obteve RMSLE de 0.12525 na validação cruzada e *score* de 0.12708 no *Kaggle*.

Embora tenha apresentado desempenho inferior ao SVR individualmente, demonstrou potencial para complementar outros modelos, especialmente em estratégias de combinação de algoritmos.

Sua utilização no *ensemble* contribuiu para aproveitar características de aprendizado diferentes das exploradas pelo SVR.

### ExtraTrees

O *ExtraTrees* apresentou o desempenho mais baixo entre os modelos avaliados, alcançando RMSLE de 0.14050 na validação cruzada e *score* de 0.14411 no *Kaggle*.

Entretanto, apresentou o menor desvio-padrão entre os modelos, com valor de 0.01, indicando menor variação dos resultados entre os *folds* da validação cruzada.

Apesar dessa estabilidade, seu desempenho preditivo foi inferior ao dos demais algoritmos testados.

### VotingRegressor

O *VotingRegressor*, combinando SVR e *XGBoost* com `pesos [2, 1]`, apresentou o melhor desempenho geral.

O modelo alcançou RMSLE de 0.11899 na validação cruzada e score de 0.11780 no *Kaggle*, superando os resultados dos três modelos individuais.

**Esse resultado demonstra que a combinação de algoritmos com características distintas conseguiu melhorar a capacidade preditiva em relação às abordagens individuais.**

---

## 🏆 Modelo com Melhor Desempenho: VotingRegressor

<p align="center">
<img src="https://img.shields.io/badge/Kaggle%20Score-0.11780-FFD700?style=for-the-badge&logo=kaggle&logoColor=black">
</p>

Considerando os resultados obtidos, o *VotingRegressor* foi selecionado como modelo final, pois apresentou o menor erro tanto na validação cruzada quanto na avaliação da competição do *Kaggle*.

A combinação entre SVR e *XGBoost* permitiu aproveitar características complementares dos dois algoritmos, proporcionando um desempenho superior ao dos modelos individuais.

A configuração final utilizou `pesos [2, 1]`, atribuindo maior influência ao SVR, que apresentou o melhor desempenho individual, sem eliminar a contribuição do *XGBoost*.

Dessa forma, o *ensemble* foi considerado a melhor abordagem entre as estratégias experimentadas para a previsão dos preços dos imóveis.

---

## 💡 Principais Aprendizados

A realização deste desafio proporcionou a oportunidade de aplicar e aprofundar conceitos importantes de Ciência de Dados e *Machine Learning* em um problema de regressão.

Entre os principais aprendizados, destacam-se:

- Compreensão das etapas de um projeto de regressão supervisionada.
- Análise exploratória e interpretação de variáveis numéricas e categóricas.
- Identificação de padrões e relações entre características dos imóveis e seus preços.
- Tratamento de valores ausentes e preparação dos dados utilizando *pipelines*.
- Aplicação de transformações na variável-alvo utilizando *TransformedTargetRegressor*.
- Desenvolvimento e comparação de diferentes algoritmos de regressão.
- Otimização de hiperparâmetros utilizando *RandomizedSearchCV*.
- Avaliação de modelos utilizando validação cruzada.
- Interpretação da métrica RMSLE e sua aplicação em problemas de previsão de preços.
- Experimentação com estratégias de *Ensemble Learning* utilizando *VotingRegressor*.
- Comparação entre resultados de validação local e pontuações obtidas em uma competição do *Kaggle*.
- Importância da experimentação e da escolha adequada de modelos e hiperparâmetros para melhorar a capacidade preditiva.

---

## 📚 Bibliotecas Utilizadas

```python
import pandas as pd
import numpy as np 

from sklearn.svm import SVR
from xgboost import XGBRegressor
from sklearn.ensemble import ExtraTreesRegressor, VotingRegressor

from sklearn.compose import ColumnTransformer, TransformedTargetRegressor
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.metrics import root_mean_squared_error, make_scorer
from sklearn.model_selection import RandomizedSearchCV, StratifiedKFold, cross_val_score
```

---

## 📁 Estrutura do Repositório

```text
📂 Kaggle/ House_Prices/
│
├── data/
│   ├── train.csv
│   └── test.csv
│
├── notebook/
│   └── Kaggle_House_Prices.ipynb
│
├── scores/
│   ├── house_prices_ensemble_pipeline_kaggle.png
│   ├── house_prices_extra_pipeline_kaggle.png
│   ├── house_prices_svr_pipeline_kaggle.png
│   └── house_prices_xgb_pipeline_kaggle.png
│
├── submissions/
│   ├── house_prices_ensemble_pipeline.csv
│   ├── house_prices_extra_pipeline.csv
│   ├── house_prices_svm_pipeline.csv
│   └── house_prices_xgb_pipeline.csv
│
├── README.md
│
└── requirements.txt
```
---

## 🚀 Como Executar o Projeto

1. Clone este repositório:

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
```

2. Acesse a pasta do projeto:

```bash
cd Kaggle/House_Prices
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

**Abra a pasta *`notebook`* contendo o `Kaggle_House_Prices.ipynb` e execute as células para reproduzir a análise exploratória, a preparação dos dados, o treinamento dos modelos e a avaliação dos resultados.**

> **Observação:** os arquivos `train.csv` e `test.csv` deve estar no diretório esperado pelo código.

---

## ✔️ Considerações Finais

<div style="text-align: justify">

A partir dos experimentos realizados, foi possível observar que diferentes algoritmos apresentam comportamentos distintos diante de um mesmo problema de regressão. O SVR demonstrou excelente desempenho individual, alcançando RMSLE de 0.12139 na validação cruzada e *score* de 0.11835 no *Kaggle*. O *XGBoost*, por sua vez, apresentou resultados consistentes e mostrou potencial para complementar outros algoritmos. Já o *ExtraTrees* obteve o menor desvio-padrão entre os modelos avaliados, embora tenha apresentado desempenho preditivo inferior.

</div>

<div style="text-align: justify">

Por fim, a combinação do SVR e do *XGBoost* por meio do *VotingRegressor* alcançou o melhor resultado geral, com RMSLE de 0.11899 na validação cruzada e *score* de 0.11780 na competição do *Kaggle*. Esse resultado demonstrou o potencial das técnicas de *Ensemble Learning* e reforçou a importância de experimentar diferentes estratégias de modelagem para encontrar soluções com melhor desempenho preditivo.

</div>

<div style="text-align: justify">

Um dos principais aprendizados foi compreender a importância da transformação da variável-alvo, da otimização de hiperparâmetros e da utilização de validação cruzada para avaliar a capacidade de generalização dos modelos. Além disso, os experimentos demonstraram que a combinação de algoritmos pode proporcionar ganhos de desempenho, desde que os modelos utilizados apresentem características complementares.

</div>

<div style="text-align: justify">

Este projeto representa mais uma etapa do meu desenvolvimento em Ciência de Dados, permitindo aprofundar conhecimentos sobre análise exploratória, preparação de dados, regressão, otimização de modelos e técnicas de *Ensemble Learning*, além de transformar conhecimentos teóricos em experimentações práticas por meio de uma competição real.

</div>

---

## 🔗 Referências

- [House Prices - Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
- [ColumnTransformer](https://scikit-learn.ru/stable/modules/generated/sklearn.compose.ColumnTransformer.html)
- [ExtraTreesRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.ExtraTreesRegressor.html)
- [Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html)
- [RandomizedSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html)
- [SimpleImputer](https://scikit-learn.org/stable/modules/generated/sklearn.impute.SimpleImputer.html)
- [TransformedTargetRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.compose.TransformedTargetRegressor.html)
- [VotingRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.VotingRegressor.html)
- [XGBoost](https://xgboost.readthedocs.io/en/stable/parameter.html)

---

### Obrigado pela atenção!! =)

