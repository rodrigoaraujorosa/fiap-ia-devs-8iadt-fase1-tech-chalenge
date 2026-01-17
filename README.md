# Tech Challenge - Diagnóstico de Doenças 🏥

Projeto de Machine Learning desenvolvido como parte do **Tech Challenge - Fase 1** do curso **FIAP AI para DEVs (8IADT)**. O objetivo é criar um sistema inteligente de suporte ao diagnóstico para um hospital universitário, focado inicialmente na predição de diabetes.

## 👥 Integrantes - Grupo 40
- Rodrigo de Araújo Rosa
- Elias Maximiano da Silva
- Danilo Pereira
- Fábia Gomes de Jesus

## 📊 Sobre o Projeto

Um grande hospital universitário busca implementar um sistema inteligente de suporte ao diagnóstico para auxiliar médicos e equipes clínicas. Nesta primeira fase, o desafio foi construir um modelo de Machine Learning capaz de analisar dados clínicos para prever a probabilidade de um paciente possuir diabetes.

### Objetivo
Construir uma solução inicial de IA para processamento de dados médicos, aplicando fundamentos de Machine Learning para análise automática de exames e triagem de pacientes.

### Dataset
- **Arquivo**: `data/raw/diabetes.csv`
- **Contexto**: Dados clínicos de pacientes para detecção de diabetes.
- **Variável Target**: `Outcome` (0 = Não Diabético, 1 = Diabético)

## 📈 Pipeline de Machine Learning

### 1. Análise Exploratória de Dados (EDA)
- ✅ **Verificação de Consistência**: Identificação de dados nulos e valores zerados em colunas críticas (`Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`).
- ✅ **Análise de Outliers**: Utilização de Boxplots e Violinplots para detectar anomalias.
- ✅ **Análise de Distribuição**: Histogramas e Pairplots para entender o comportamento das variáveis variáveis.
- ✅ **Correlação**: Matriz de correlação (Heatmap) para identificar variáveis preditoras fortes (ex: `Glucose`, `BMI`, `Age`).

### 2. Pré-processamento
- **Tratamento de Dados Faltantes**: Substituição de valores zero pela **média** das colunas (validado como superior à mediana neste caso).
- **Divisão do Dataset**: 80% para treino e 20% para teste, com estratificação baseada no target.
- **Escalonamento**: Aplicação de `StandardScaler` para normalizar dados em modelos sensíveis à escala (KNN, Regressão Logística).

### 3. Modelos Treinados
- **Regressão Logística**: Avaliação de parâmetros de regularização (C).
- **KNN (K-Nearest Neighbors)**: Otimização do número de vizinhos (Definido K=19 após análise de taxa de erro).
- **Árvore de Decisão**: Poda da árvore (`max_depth=2`) para evitar overfitting.
- **Random Forest (Floresta Aleatória)**: Otimização de hiperparâmetros via `GridSearchCV` (n_estimators, max_depth, etc.).

### 4. Validação e Explicabilidade
- ✅ **Métricas**: Matriz de Confusão, Acurácia, Precision, Recall e F1-Score.
- ✅ **Curvas ROC**: Comparação da área sob a curva (AUC) para medir capacidade de discriminação.
- ✅ **SHAP Values**: Análise com `shap.force_plot` e `shap.summary_plot` para explicar a importância das features em cada modelo.
- ✅ **Visualização de Árvore**: Uso de `dtreeviz` para interpretar as regras de decisão.

## 🏆 Resultados Obtidos

Foram avaliados quatro modelos de classificação. O **Random Forest (Floresta Aleatória)** apresentou o melhor desempenho geral, sendo o modelo escolhido para a solução.

| Modelo               | Acurácia | AUC  | Conclusão                         |
|----------------------|----------|------|-----------------------------------|
| **Floresta Aleatória**   | **75.32%**   | **0,81** | **Melhor modelo global. Equilibrado.**            |
| KNN                  | 72,73%   | 0,79 | Bom desempenho, útil para triagem inicial.       |
| Regressão Logística  | 70.78%   | 0,81 | Bom para entender relações lineares (ex: Glicose). |
| Árvore de Decisão    | 68,83%   | 0,69 | Desempenho inferior e instável.   |

## 🗂️ Estrutura do Projeto

```
├── data/
│   ├── raw/                    # Dados brutos (diabetes.csv)
├── notebooks/
│   └── FIAP_AI_para_DEVs_8IADT_Fase_1_Tech_Chalenge.ipynb  # Notebook principal com toda a análise
├── README.md                   # Documentação do projeto
├── requirements.txt            # Dependências do projeto
└── requirements-dev.txt        # Dependências de desenvolvimento
```

## 🚀 Como Executar

### Pré-requisitos
- Python 3.10 ou superior
- pip (gerenciador de pacotes Python)
- Graphviz (para visualização de árvores de decisão). Baixe e instale o Graphviz através do [site oficial](https://graphviz.org/download/).
- VS Code com extensão Jupyter (recomendado)

### Passo a Passo

1. **Clone o repositório** e acesse a pasta do projeto.

2. **Crie e ative um ambiente virtual**
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# Linux/Mac
python3 -m venv .venv
source .venv/bin/activate
```

3. **Instale as dependências**
```bash
pip install -r requirements.txt
```

4. **Execute o Notebook**
- Abra o arquivo `notebooks/FIAP_AI_para_DEVs_8IADT_Fase_1_Tech_Chalenge.ipynb` no VS Code.
- Selecione o kernel do seu ambiente virtual (`.venv`).
- Execute as células para visualizar a análise exploratória, o treinamento dos modelos e os resultados.

## 🛠️ Tecnologias Utilizadas
- Python
- Pandas / NumPy (Manipulação de dados)
- Matplotlib / Seaborn (Visualização)
- Scikit-learn (Machine Learning)
- SHAP (Explicabilidade do modelo)

## ⚠️ Dicas e Solução de Problemas

### Erro ao carregar o CSV
- Confirme que o arquivo está em `data/raw/diabetes.csv`
- No notebook, o caminho relativo é `diabetes.csv` pois o notebook está em `notebooks/`

### Kernel errado
- Selecione o kernel Python do ambiente virtual `.venv` no canto superior direito do notebook

### Avisos (Warnings)
- O notebook já inclui `warnings.filterwarnings("ignore")` para silenciar avisos não críticos

## 🔄 Reprodutibilidade

Todos os processos aleatórios usam `random_state=42` para garantir resultados reprodutíveis:
- Divisão treino/teste
- Inicialização de modelos
- Seed do NumPy

## 📄 Licença

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Uso educacional. Ajuste conforme necessário para seu contexto.

---

**Desenvolvido como parte do Tech Chalenge FIAP - AI para DEVs (Fase 1) - Turma 8IADT - 2025/2026**