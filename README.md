# Vigia — Experimentos de Machine Learning

Repositório dedicado aos experimentos de treinamento, avaliação e interpretabilidade dos modelos de Machine Learning desenvolvidos no **Projeto Vigia (Visão Inteligente para Gestão e Intervenção Acadêmica)**.

O projeto utiliza dados do **Sistema de Avaliação da Educação Básica (SAEB 2023)** para investigar padrões associados ao abandono escolar e desenvolver modelos capazes de identificar estudantes com maior probabilidade de apresentar esse histórico.

## Objetivo

Investigar e comparar diferentes algoritmos de classificação para identificar padrões associados ao abandono escolar, avaliando seu desempenho em um cenário de classes desbalanceadas.

Além da capacidade preditiva, os experimentos buscam compreender quais variáveis apresentam maior relevância nas decisões dos modelos, contribuindo para a interpretabilidade das previsões.

## Organização dos notebooks

O repositório está organizado em duas frentes experimentais:

### 1. VIGIA_REORGANIZADO.ipynb

Notebook principal de treinamento e avaliação dos modelos.

**Algoritmos avaliados:**

- Regressão Logística (Logistic Regression);
- Random Forest;
- HistGradientBoosting (Gradient Boosting).

**Experimentos realizados:**

- Carregamento e tratamento do dataset;
- Pré-processamento das variáveis;
- Divisão estratificada em treino (70%), validação (15%) e teste (15%);
- Treinamento dos três algoritmos;
- Comparação de desempenho;
- Análise de matrizes de confusão;
- Avaliação de diferentes limiares de decisão (thresholds);
- Análise de profundidade da Random Forest;
- Curvas de aprendizado;
- Análise de probabilidades individuais;
- Interpretabilidade por coeficientes, importância de atributos e Permutation Importance.

A comparação principal utiliza o conjunto de teste reservado, enquanto os experimentos de limiar e seleção de configurações utilizam o conjunto de validação.

O notebook também realiza a exportação dos modelos treinados utilizando `joblib`.

### 2. COMPARATIVO_SEMINSEAxCOMINSE.ipynb

Notebook dedicado à investigação do impacto dos indicadores socioeconômicos e acadêmicos na capacidade preditiva dos modelos.

São comparados dois cenários:

- **Modelo com INSE e proficiências:** considera o Indicador de Nível Socioeconômico do Aluno (INSE), a proficiência em Língua Portuguesa e a proficiência em Matemática.
- **Modelo sem INSE e proficiências:** remove esses indicadores, permitindo investigar o desempenho do modelo utilizando as demais variáveis disponíveis.

**Experimentos realizados:**

- Carregamento dos modelos e datasets;
- Comparação de métricas de classificação;
- Análise de importância das variáveis utilizando SHAP;
- Tradução das variáveis com apoio do dicionário do SAEB 2023;
- Comparação das principais features;
- Análise das matrizes de confusão;
- Avaliação de diferentes limiares de decisão.

O objetivo é investigar como a disponibilidade de indicadores socioeconômicos e de proficiência modifica o desempenho e a distribuição da importância das variáveis nos modelos.

## Métricas de avaliação

Devido ao desbalanceamento entre as classes, a avaliação não se limita à acurácia.

As principais métricas utilizadas são:

| Métrica | Objetivo |
|---|---|
| Accuracy (Acurácia) | Proporção geral de classificações corretas. |
| Precision (Precisão) | Proporção de previsões positivas que realmente pertencem à classe positiva. |
| Recall | Capacidade de identificar corretamente os exemplos da classe positiva. |
| F1-Score | Média harmônica entre precisão e recall. |
| ROC-AUC | Capacidade de discriminação entre as classes. |
| PR-AUC | Avaliação da relação entre precisão e recall, especialmente relevante em classes desbalanceadas. |

Também são utilizadas matrizes de confusão para investigar falsos positivos e falsos negativos.

## Interpretabilidade

A interpretabilidade é uma parte importante dos experimentos do Vigia.

São utilizadas diferentes abordagens:

- **Coeficientes da Regressão Logística:** análise da direção e magnitude das associações aprendidas pelo modelo.
- **Feature Importance da Random Forest:** avaliação da importância das variáveis baseada na redução de impureza.
- **Permutation Importance:** análise da influência das variáveis sobre o desempenho do HistGradientBoosting, utilizando Average Precision (PR-AUC).
- **SHAP:** investigação da contribuição das variáveis para as previsões dos modelos comparados.

Essas técnicas permitem compreender melhor os padrões utilizados pelos modelos. Entretanto, importância estatística e contribuição preditiva não representam causalidade.

## Tecnologias utilizadas

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- SHAP
- Joblib

## Como executar

Os notebooks foram preparados para execução no Google Colab.

**1. Clone o repositório:**

```bash
git clone https://github.com/Thyagovis/VIGIA_ML.git
cd VIGIA_ML
```

**2.** Abra os notebooks no Google Colab.

**3.** Disponibilize os arquivos de dados e modelos necessários no ambiente de execução.

**4.** Configure os caminhos dos arquivos conforme o ambiente utilizado.

**5.** Execute as células sequencialmente.

### Arquivos necessários

A execução dos notebooks depende dos seguintes artefatos:

- Dataset principal utilizado no treinamento;
- `VIGIA_DATASET_FINAL.csv`;
- `VIGIA_DATASET_SEM_PROFICIENCIA.csv`;
- `modelo_gradient_boosting_balanceado.joblib`;
- `modelo_vigia_gradient_boosting.joblib`;
- `Dicionario_Saeb_2023.xlsx`.

Os arquivos devem estar disponíveis nos caminhos definidos nos respectivos notebooks.

## Observações metodológicas

- A divisão dos dados é estratificada para preservar a distribuição das classes.
- O conjunto de teste permanece isolado durante a seleção de configurações e experimentos de limiar.
- O limiar de classificação influencia diretamente o equilíbrio entre falsos positivos e falsos negativos.
- A escolha do limiar operacional deve considerar o objetivo de identificação de estudantes potencialmente vulneráveis.
- As previsões representam estimativas estatísticas, não determinações sobre a trajetória individual dos estudantes.
- As análises de interpretabilidade não estabelecem relações de causa e efeito.

## Sobre o Projeto Vigia

O **Vigia (Visão Inteligente para Gestão e Intervenção Acadêmica)** é uma iniciativa voltada à utilização de Inteligência Artificial e análise de dados para apoiar a identificação de estudantes em situação de vulnerabilidade acadêmica.

A proposta é transformar informações educacionais em indicadores que possam auxiliar gestores escolares na identificação de possíveis riscos e no direcionamento de intervenções preventivas.

---

Desenvolvido como parte das atividades de pesquisa e desenvolvimento do Projeto Vigia.
