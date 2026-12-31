# Detecção de fraude em cartão de crédito

Desafio de Projeto da DIO: modelos em Python para detectar fraudes em
transações de cartão de crédito.

## O problema
Apenas 0,17% das transações da base são fraude. Um modelo que sempre
responde "não é fraude" tem cerca de 99,8% de acurácia e não detecta
nenhuma fraude. Por isso, a avaliação usa recall, precisão e F1 da classe
de fraude, além da curva Precision-Recall.

## Base de dados
https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

- Time: momento da transação
- Amount: valor
- V1 a V28: variáveis transformadas por PCA para proteger a privacidade
- Class: 1 para fraude, 0 para normal

## Preparação dos dados
- Log do valor da transação (np.log1p)
- Divisão estratificada: 60% treino, 20% validação e 20% teste
- Padronização dentro do Pipeline, ajustada só no treino

## Comparação dos modelos (validação)
| Modelo | Precisão | Recall | F1 | AP |
|---|---|---|---|---|
| Regressão logística | 0,816 | 0,633 | 0,713 | 0,67 |
| Random Forest | 0,828 | 0,735 | 0,778 | 0,77 |
| XGBoost ajustado | 0,936 | 0,745 | 0,830 | 0,80 |
| Regressão logística + undersampling | 0,056 | 0,878 | 0,105 | 0,58 |
| Regressão logística + SMOTE | 0,153 | 0,847 | 0,259 | 0,71 |

## Balanceamento dos dados
Na validação (98 fraudes), com a regressão logística:

| Abordagem | Fraudes detectadas | Alarmes falsos |
|---|---|---|
| Sem balanceamento | 62 | 14 |
| Undersampling | 86 | 1453 |
| SMOTE | 83 | 461 |

O balanceamento foi aplicado só no treino. As duas técnicas detectaram mais
fraudes, mas com muito mais alarmes falsos. Entre elas, o SMOTE teve
precisão, F1 e AP melhores. O XGBoost ajustado foi escolhido pelo melhor
equilíbrio entre precisão e recall.

## Limiar e resultado final
Modelo escolhido: XGBoost (max_depth=3, n_estimators=100), limiar 0,5.

Com limiar 0,3, a validação teve 1 fraude detectada a mais e 6 alarmes
falsos a mais. Por isso, mantive 0,5.

No teste: precisão 0,939, recall 0,778 e F1 0,851. Foram detectadas 77 de
99 fraudes, com 5 alarmes falsos.

## O que o SHAP mostrou
- V14 foi a variável mais influente: valores baixos aumentam o risco
- V4 vem em seguida: valores altos aumentam o risco
- Valores baixos de V10 e V12 também aumentam o risco
- Na fraude analisada, V14, V10, V4 e V12 foram os fatores que mais
  pesaram, com probabilidade estimada de cerca de 92%

Como V1 a V28 vêm de uma PCA, não é possível saber o que cada uma
representa na transação original.

## O que mudei em relação à aula
- Incluí um conjunto de validação
- Padronizei depois da divisão, para evitar vazamento de dados
- Apliquei o ajuste de limiar no XGBoost
- Usei learning_rate=0.1 e max_delta_step=1, porque a primeira busca gerou
  um modelo instável, com recall zero

## Limitações
- 22 das 99 fraudes do teste não foram detectadas
- A base tem 1.081 linhas duplicadas, que foram mantidas

## Como executar
Abra deteccao_fraude.ipynb no Google Colab e use
Ambiente de execução > Executar tudo.

## Conclusão
O XGBoost ajustado teve o melhor equilíbrio entre os três modelos
principais. Ele gera poucos alarmes falsos, mas ainda deixa passar cerca
de 22% das fraudes.
