# Classificação de Diabetes com Indicadores de Saúde

Trabalho final da disciplina de Introdução à Ciência de Dados. O projeto avalia em que medida é possível prever o diagnóstico de diabetes a partir de dados clínicos, demográficos e de hábitos de vida.

## Autores

- Johann Jakob Schimitz Bastos
- Paulo Sérgio Amorim Mônico
- Miguel Almeida Carlini

Curso: Ciência da Computação.

Vídeo de apresentação: https://www.youtube.com/watch?v=dBsrTWjhdf8

## Dataset

[Diabetes Health Indicators Dataset](https://www.kaggle.com/datasets/mohankrishnathalla/diabetes-health-indicators-dataset) (Kaggle): 100.000 registros sintéticos com 31 colunas, gerados a partir de distribuições estatísticas inspiradas em pesquisas médicas. O download é feito pelo próprio notebook via `kagglehub`.

Alvos utilizados:

- `diabetes_stage`: 5 classes (Type 2, Pre-Diabetes, No Diabetes, Gestational, Type 1), fortemente desbalanceadas.
- `diagnosed_diabetes`: binário (0 = não, 1 = sim).

## Metodologia

Para cada um dos dois problemas (multiclasse e binário):

1. Análise da distribuição das classes.
2. Seleção de 13 variáveis clínicas: IMC, relação cintura-quadril, pressão sistólica e diastólica, frequência cardíaca, colesterol (total, HDL, LDL), triglicerídeos, glicose em jejum e pós-prandial, insulina e HbA1c.
3. Separação treino/teste (70/30) e padronização com `StandardScaler`.
4. PCA com 3 componentes para visualizar a separabilidade das classes.
5. `RandomForestClassifier` com `GridSearchCV` (`n_estimators`, `max_depth`, `min_samples_split`; `cv=2`).
6. Avaliação com matriz de confusão normalizada e `classification_report`.

No problema binário também são analisadas a importância das features e a distribuição de HbA1c, glicose em jejum e glicose pós-prandial por classe.

## Resultados resumidos

| Problema | Acurácia (teste) | Observação |
|---|---|---|
| Multiclasse | 0,91 | Bom desempenho em No Diabetes, Pre-Diabetes e Type 2. Gestational e Type 1 não são identificadas (F1 = 0), por terem poucas amostras. |
| Binário | 0,92 | Classe 0: precisão 0,83, recall 1,00. Classe 1: precisão 1,00, recall 0,86. |

HbA1c, glicose pós-prandial e glicose em jejum são as variáveis mais relevantes. Como esses exames são critérios diagnósticos do diabetes, e o dataset é sintético, o desempenho elevado deve ser interpretado com cautela.

Os valores acima vêm dos outputs salvos no notebook e podem variar entre execuções, pois nem todas as etapas aleatórias têm semente fixa.

## Como executar

O notebook foi desenvolvido no Google Colab. Para executar localmente:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn plotly kagglehub jupyter
```

```bash
jupyter notebook datasci_projeto_final.ipynb
```

O `kagglehub` pode exigir credenciais do Kaggle para baixar o dataset (veja a [documentação](https://github.com/Kaggle/kagglehub)).

## Estrutura

```
.
├── datasci_projeto_final.ipynb   # análise completa, código e discussão
└── README.md
```
