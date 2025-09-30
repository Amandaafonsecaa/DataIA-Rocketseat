# 🔍 Detecção de Fraudes em Transações Financeiras com IA Generativa

Este projeto demonstra como aplicar **Machine Learning** e **IA Generativa** para resolver um problema clássico de **fraude em cartões de crédito**, enfrentando o desafio do **desbalanceamento de classes** (menos de 1% dos casos são fraudes).

---

## 📌 Objetivo

- Criar um **modelo baseline** de detecção de fraudes.  
- Utilizar **IA Generativa** para produzir exemplos sintéticos de fraudes.  
- Treinar um **modelo melhorado** com dataset aumentado.  
- Comparar as métricas entre o baseline e o modelo melhorado.

---

## 🗂 Dataset

- Fonte: [Credit Card Fraud Detection Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)  
- Total de registros: ~285 mil transações.  
- Classes:
  - `0` → Transação legítima (~99.8%).  
  - `1` → Transação fraudulenta (~0.2%).  

---

## ⚙️ Tecnologias Utilizadas

- **Linguagem:** Python  
- **Bibliotecas principais:**
  - `pandas`, `numpy` → manipulação de dados
  - `matplotlib`, `seaborn` → visualização
  - `scikit-learn` → machine learning (Logistic Regression, métricas)
  - `transformers` + `huggingface_hub` → IA Generativa (Bloom/Gemma)
  - `torch` → suporte para modelos de linguagem

---

## 🧠 Pipeline do Projeto

1. **Análise Exploratória (EDA)**  
   - Distribuição das classes (`df_fraud['Class'].value_counts(normalize=True)`).
   - Visualização de correlações e amostras fraudulentas.

2. **Modelo Baseline**  
   - `LogisticRegression` com treino/teste 70/30.  
   - Avaliação com *precision*, *recall*, *f1-score* e *matriz de confusão*.

3. **Geração de Dados Sintéticos**  
   - Prompt para IA Generativa criar novos exemplos de transações fraudulentas no formato JSON.  
   - Conversão para `DataFrame` e integração ao dataset de treino.

4. **Modelo Melhorado**  
   - Re-treino com dataset aumentado (`X_train_aumentado`, `y_train_aumentado`).  
   - Comparação de métricas com baseline.

---


