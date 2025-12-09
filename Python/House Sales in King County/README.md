# 🏠 Análise de Vendas de Imóveis - King County, EUA

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?style=flat-square&logo=pandas)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat-square&logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)

## 📋 Sobre o Projeto

Este projeto realiza uma análise completa de dados de vendas de imóveis em **King County, Washington, EUA** (região que inclui Seattle). O objetivo é explorar os dados, identificar padrões e construir modelos de Machine Learning para prever preços de imóveis.

O dataset contém informações de **21.613 imóveis** vendidos entre maio de 2014 e maio de 2015.

## 🎯 Objetivos

- Realizar análise exploratória de dados (EDA)
- Identificar os principais fatores que influenciam o preço dos imóveis
- Construir e comparar modelos de regressão para previsão de preços
- Aplicar técnicas de regularização e transformação polinomial

## 📊 Estrutura do Projeto

```
House Sales in King County/
│
├── House_Sales_in_King_Count_USA.ipynb   # Notebook principal com toda a análise
├── README.md                              # Este arquivo
```

## 🔍 Análise Realizada

### Módulo 1: Importação dos Dados
- Carregamento do dataset
- Visualização inicial dos dados

### Módulo 2: Limpeza de Dados (Data Wrangling)
- Remoção de colunas desnecessárias (`id`, `Unnamed: 0`)
- Tratamento de valores ausentes (preenchimento com a média)

### Módulo 3: Análise Exploratória (EDA)
- Distribuição de preços por vista para água (waterfront)
- Correlação entre área e preço
- Matriz de correlação das variáveis

### Módulo 4: Desenvolvimento de Modelos
- Regressão Linear Simples
- Regressão Linear Múltipla
- Pipeline com StandardScaler + PolynomialFeatures

### Módulo 5: Avaliação e Refinamento
- Divisão treino/teste (85%/15%)
- Regressão Ridge (regularização L2)
- Regressão Ridge com features polinomiais

## 📈 Resultados

| Modelo | R² Score |
|--------|----------|
| Regressão Linear (longitude) | ~0.00 |
| Regressão Linear (sqft_living) | ~0.49 |
| Regressão Linear Múltipla | ~0.65 |
| Pipeline (Escalonamento + Polinomial) | ~0.75 |
| Ridge (alpha=0.1) | ~0.65 |
| **Ridge + Polinomial (grau 2)** | **~0.70** |

> 🏆 O modelo **Ridge com Transformação Polinomial** apresentou o melhor equilíbrio entre performance e generalização.

## 🔑 Principais Insights

1. **Área útil (sqft_living)** é o fator mais correlacionado com o preço
2. Imóveis com **vista para água** têm preços significativamente maiores
3. A **localização (latitude)** tem forte influência no preço
4. **Grade** (qualidade da construção) é um importante preditor
5. Modelos com **múltiplas features** performam muito melhor que modelos simples

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas** - Manipulação e análise de dados
- **NumPy** - Computação numérica
- **Matplotlib** - Visualização de dados
- **Seaborn** - Visualização estatística
- **Scikit-learn** - Machine Learning
  - LinearRegression
  - Ridge
  - PolynomialFeatures
  - StandardScaler
  - Pipeline
  - train_test_split

## 🚀 Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/house-sales-king-county.git
```

2. Instale as dependências:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Execute o Jupyter Notebook:
```bash
jupyter notebook House_Sales_in_King_Count_USA.ipynb
```

## 📚 Dataset

O dataset é originário do [Kaggle - House Sales Prediction](https://www.kaggle.com/harlfoxem/housesalesprediction) e contém as seguintes variáveis:

| Variável | Descrição |
|----------|-----------|
| price | Preço de venda (variável alvo) |
| bedrooms | Número de quartos |
| bathrooms | Número de banheiros |
| sqft_living | Área útil (pés²) |
| sqft_lot | Área do terreno (pés²) |
| floors | Número de andares |
| waterfront | Vista para água (0/1) |
| view | Qualidade da vista (0-4) |
| condition | Condição do imóvel (1-5) |
| grade | Nota da construção |
| sqft_above | Área acima do solo |
| sqft_basement | Área do porão |
| yr_built | Ano de construção |
| yr_renovated | Ano da última renovação |
| zipcode | Código postal |
| lat / long | Coordenadas geográficas |

## 📝 Créditos

Este projeto foi desenvolvido como parte do curso **Data Analysis with Python** da **IBM** através da plataforma **Coursera**.

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---