# Detecção de fraude em cartão de crédito | Credit card fraud detection

[Português](#português) | [English](#english)

---

## Português

Este projeto faz parte do Bootcamp Santander - Dados com Python e IA da DIO. Usei transações reais de cartão de crédito para treinar modelos que identificam fraudes, compará-los e entender o que pesou em cada decisão.

O notebook completo, com gráficos e resultados, está em [credit_card_fraud_detection.ipynb](credit_card_fraud_detection.ipynb).

**Resultado:** o modelo final encontrou 114 das 142 fraudes do teste (80,3%), com 45 alarmes falsos em 84.976 transações normais.

### 1. O problema

A base tem 284.807 transações, e só 0,17% são fraude. Isso muda a forma de avaliar um modelo.

Para mostrar o motivo, comecei com um modelo que responde sempre "não é fraude". Ele teve **99,83% de acurácia e não encontrou nenhuma das 142 fraudes do teste**. A nota parece ótima, mas o modelo não serve para nada.

Por isso, avaliei os modelos olhando para a classe fraude:

- **Recall:** de todas as fraudes que existiam, quantas o modelo encontrou?
- **Precisão:** de tudo o que o modelo marcou como fraude, quanto era fraude mesmo?
- **F1:** um equilíbrio entre os dois.

Os dois erros têm custo. Uma fraude perdida é prejuízo. Um alarme falso é um cliente insatisfeito que teve sua compra bloqueada.

### 2. Preparação dos dados

- **Linhas duplicadas:** removi 1.081 linhas repetidas, sendo 19 fraudes. Se a mesma linha caísse no treino e no teste, o modelo seria avaliado com algo que já tinha visto. Restaram 283.726 transações, com 473 fraudes.
- **Valor da compra:** a maioria das compras é pequena, mas há algumas muito altas (até 25.691,16). Apliquei o logaritmo (`np.log1p`) para reduzir essa diferença de escala. A assimetria caiu de 16,98 para 0,16.
- **Tempo:** a coluna `Time` conta os segundos desde a primeira transação. Eu a transformei em `Hour`, uma posição de 0 a 23 em um ciclo de 24 horas. Não é a hora do relógio, porque a base não informa quando foi a primeira transação.
- **Treino e teste:** usei 70% dos dados para treinar e 30% para testar. Com `stratify`, os dois grupos ficaram com a mesma proporção de fraudes (0,167%).
- **Pipeline:** juntei a padronização e o modelo em um `Pipeline`. Assim, a escala é calculada só com os dados de treino, e nenhuma informação do teste vaza para o modelo.

### 3. Comparação dos modelos

Resultados no conjunto de teste, para a classe fraude, em ordem de recall:

| Modelo | Limiar | Precisão | Recall | F1 |
|---|---:|---:|---:|---:|
| Regressão logística + undersampling | 0,5 | 0,034 | 0,887 | 0,066 |
| Regressão logística com peso nas fraudes | 0,5 | 0,051 | 0,887 | 0,096 |
| Regressão logística + SMOTE | 0,5 | 0,048 | 0,887 | 0,091 |
| Random Forest | 0,3 | 0,462 | 0,824 | 0,592 |
| **XGBoost final (ajustado)** | **0,5** | **0,717** | **0,803** | **0,757** |
| Random Forest | 0,5 | 0,782 | 0,782 | 0,782 |
| XGBoost | 0,5 | 0,908 | 0,761 | 0,828 |
| Regressão logística | 0,3 | 0,826 | 0,634 | 0,717 |
| Regressão logística | 0,5 | 0,859 | 0,556 | 0,675 |
| Sempre "não é fraude" | 0,5 | 0,000 | 0,000 | 0,000 |

O que a tabela me ensinou:

- **O maior recall não é sempre a melhor escolha.** A regressão logística com peso encontrou 126 fraudes, mas gerou 2.349 alarmes falsos. São quase 19 para cada fraude encontrada.
- **Equilibrar os dados não fez milagre.** Undersampling (retirar transações normais) e SMOTE (criar fraudes sintéticas) tiveram o mesmo recall que dar mais peso às fraudes, que é mais simples.
- **O XGBoost sem ajuste teve o melhor F1.** Ele encontrou 108 fraudes, com só 11 alarmes falsos. O modelo final encontrou 6 fraudes a mais, com 34 alarmes falsos a mais. Fiquei com o final porque o foco do desafio é o recall. Se o custo do alarme falso fosse alto, eu escolheria o outro.

### 4. Limiar de decisão e SHAP

**Limiar.** O modelo calcula uma probabilidade, e o limiar define a partir de que ponto ela vira um alerta. O desafio sugere baixar de 0,5 para 0,3, e o efeito dependeu do modelo:

- Na regressão logística, o limiar de 0,3 ajudou: foram 11 fraudes a mais em troca de 6 alarmes falsos a mais.
- No Random Forest, foram 6 fraudes a mais, mas os alarmes falsos subiram de 31 para 136.

Para o modelo final, busquei o maior recall com precisão de pelo menos 0,80, usando só os dados de treino. O limiar escolhido foi **0,5**. Com 0,3, a precisão cairia para 0,682.

No teste, a precisão ficou em 0,717, abaixo dos 0,808 da validação. Não voltei para ajustar o modelo, porque isso seria escolher olhando para a resposta da prova.

**SHAP.** O SHAP mostra quanto cada variável empurrou a decisão, e para que lado:

- As variáveis que mais pesaram foram `V14`, `V4`, `V12` e `V10`.
- Valores baixos de `V14`, `V12` e `V10` empurram para fraude. Em `V4`, são os valores altos.
- Também analisei uma fraude específica que o modelo acertou. As mesmas quatro variáveis foram as que mais pesaram, com `V14` em primeiro lugar.

As variáveis `V1` a `V28` foram transformadas por PCA para proteger a privacidade. Por isso, consigo dizer quais pesaram, mas não o que elas representam.

### 5. O que mudei em relação à Expert

- **Modelo "sempre não é fraude":** incluí esse ponto de partida para provar, com números, que a acurácia engana.
- **Remoção das duplicadas:** fiz isso antes de separar treino e teste, para a avaliação ser mais justa.
- **Limiar por validação cruzada:** em vez de usar 0,3 direto, comparei nove limiares usando só os dados de treino.
- **Precisão mínima de 0,80:** escolhendo só pelo recall, a busca de parâmetros indicaria um modelo com precisão de 0,257. A regra evitou isso. O valor de 0,80 é uma suposição minha. Em um banco, ele viria do custo real de cada erro.

### Limitações e próximos passos

- O teste tem só 142 fraudes, então poucos casos já mudam os resultados.
- A base cobre dois dias e não identifica o cartão. Não dá para analisar o histórico de cada cliente.
- Como próximos passos, quero testar outros algoritmos e definir o limiar pelo custo de cada tipo de erro.

### Como executar

1. Baixe este repositório.
2. Instale as bibliotecas: `pip install -r requirements.txt`
3. Abra o notebook no VS Code, no Jupyter ou no Google Colab e execute todas as células.

A base é lida direto [deste link](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv). Ela não está no repositório porque passa do limite de 100 MB do GitHub.

---

## English

This project is part of a DIO challenge. I used real credit card transactions to train models that detect fraud, compare them and understand what weighed in each decision.

The full notebook, with charts and results, is in [credit_card_fraud_detection.ipynb](credit_card_fraud_detection.ipynb).

**Result:** the final model caught 114 of the 142 frauds in the test set (80.3%), with 45 false alarms among 84,976 normal transactions.

### 1. The problem

The dataset has 284,807 transactions, and only 0.17% are fraud. This changes how a model should be evaluated.

To show why, I started with a model that always answers "not fraud". It reached **99.83% accuracy and caught none of the 142 frauds in the test set**. The score looks great, but the model is useless.

So I evaluated the models by looking at the fraud class:

- **Recall:** of all the frauds that existed, how many did the model find?
- **Precision:** of everything the model flagged as fraud, how much was really fraud?
- **F1:** a balance between the two.

Both mistakes have a cost. A missed fraud is a loss. A false alarm is an unhappy customer with a blocked purchase.

### 2. Data preparation

- **Duplicated rows:** I removed 1,081 repeated rows, 19 of them frauds. If the same row were in both train and test, the model would be evaluated on something it had already seen. This left 283,726 transactions, with 473 frauds.
- **Amount:** most purchases are small, but a few are very large (up to 25,691.16). I applied a logarithm (`np.log1p`) to reduce this difference in scale. Skewness dropped from 16.98 to 0.16.
- **Time:** the `Time` column counts the seconds since the first transaction. I turned it into `Hour`, a position from 0 to 23 in a 24-hour cycle. It is not clock time, because the dataset does not say when the first transaction happened.
- **Train and test:** I used 70% of the data for training and 30% for testing. With `stratify`, both sets kept the same fraud rate (0.167%).
- **Pipeline:** I put scaling and the model together in a `Pipeline`. This way, the scale is calculated from the training data only, and no information from the test set leaks into the model.

### 3. Model comparison

Test set results for the fraud class, ordered by recall:

| Model | Threshold | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Logistic regression + undersampling | 0.5 | 0.034 | 0.887 | 0.066 |
| Logistic regression with fraud weight | 0.5 | 0.051 | 0.887 | 0.096 |
| Logistic regression + SMOTE | 0.5 | 0.048 | 0.887 | 0.091 |
| Random Forest | 0.3 | 0.462 | 0.824 | 0.592 |
| **Final XGBoost (tuned)** | **0.5** | **0.717** | **0.803** | **0.757** |
| Random Forest | 0.5 | 0.782 | 0.782 | 0.782 |
| XGBoost | 0.5 | 0.908 | 0.761 | 0.828 |
| Logistic regression | 0.3 | 0.826 | 0.634 | 0.717 |
| Logistic regression | 0.5 | 0.859 | 0.556 | 0.675 |
| Always "not fraud" | 0.5 | 0.000 | 0.000 | 0.000 |

What the table taught me:

- **The highest recall is not always the best choice.** Logistic regression with fraud weight caught 126 frauds, but raised 2,349 false alarms. That is almost 19 for each fraud caught.
- **Balancing the data did not work miracles.** Undersampling (removing normal transactions) and SMOTE (creating synthetic frauds) had the same recall as giving more weight to frauds, which is simpler.
- **XGBoost without tuning had the best F1.** It caught 108 frauds with only 11 false alarms. The final model caught 6 more frauds, with 34 more false alarms. I kept the final one because the challenge focuses on recall. If false alarms were expensive, I would choose the other.

### 4. Decision threshold and SHAP

**Threshold.** The model calculates a probability, and the threshold sets the point where it becomes an alert. The challenge suggests lowering it from 0.5 to 0.3, and the effect depended on the model:

- In logistic regression, a threshold of 0.3 helped: 11 more frauds caught in exchange for 6 more false alarms.
- In Random Forest, it caught 6 more frauds, but false alarms went from 31 to 136.

For the final model, I looked for the highest recall with a precision of at least 0.80, using only the training data. The chosen threshold was **0.5**. With 0.3, precision would drop to 0.682.

On the test set, precision was 0.717, below the 0.808 from validation. I did not go back to adjust the model, because that would be like choosing after seeing the exam answers.

**SHAP.** SHAP shows how much each feature pushed the decision, and in which direction:

- The features that weighed most were `V14`, `V4`, `V12` and `V10`.
- Low values of `V14`, `V12` and `V10` push towards fraud. For `V4`, it is the high values.
- I also analyzed one specific fraud that the model got right. The same four features weighed most, with `V14` in first place.

Features `V1` to `V28` were transformed with PCA to protect privacy. So I can say which ones weighed most, but not what they represent.

### 5. What I changed from the Expert's version

- **"Always not fraud" model:** I added this starting point to prove, with numbers, that accuracy is misleading.
- **Removing duplicates:** I did this before splitting train and test, to make the evaluation fairer.
- **Threshold by cross-validation:** instead of using 0.3 directly, I compared nine thresholds using only the training data.
- **Minimum precision of 0.80:** choosing by recall alone, the parameter search would pick a model with a precision of 0.257. The rule prevented that. The 0.80 value is my own assumption. In a bank, it would come from the real cost of each mistake.

### Limitations and next steps

- The test set has only 142 frauds, so a few cases can change the results.
- The dataset covers two days and does not identify the card. It is not possible to analyze each customer's history.
- As next steps, I want to test other algorithms and set the threshold based on the cost of each type of mistake.

### How to run

1. Download this repository.
2. Install the libraries: `pip install -r requirements.txt`
3. Open the notebook in VS Code, Jupyter or Google Colab and run all cells.

The dataset is read directly from [this link](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv). It is not in the repository because it exceeds GitHub's 100 MB limit.
