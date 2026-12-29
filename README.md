# Resumo do Projeto: Detecção de Fraude

### 1. O Problema e Desbalanceamento
* **Desafio:** Apenas **0,17%** das transações são fraudes.
* **Avaliação:** Acurácia comum não funciona (sempre daria ~99.8%). Focamos no **Recall** (garantir que pegamos as fraudes) e na **Precisão** (evitar bloquear clientes legítimos por engano).

### 2. Preparação de Dados
* **Valor Logarítmico:** Aplicado `np.log1p` em `Amount` para reduzir o efeito de valores discrepantes, "comprimindo" os valores.
* **Padronização:** Escalonamento com `StandardScaler` para normalizar as magnitudes das variáveis numéricas. Tornando médias iguais a 0 e desvios padrões iguais a 1.
* **Divisão Estratificada:** Divisão de treino/teste com `stratify` para manter exatamente os mesmos 0,17% de fraudes em ambos os grupos.

### 3. Comparação de Modelos (Foco na Fraude)
* **Regressão Logística:** Precisão 86% | Recall 61% | F1 0.72
* **Random Forest:** Precisão 84% | Recall 76% | F1 0.80
* **XGBoost:** **Precisão 94% | Recall 78% | F1 0.85** (Melhor modelo)

### 4. Limiar e SHAP
* **Limiar de 0.3:** Reduzir o corte de classificação de 0.5 para 0.3 aumentou o recall da Regressão Logística para **71%**.
* **SHAP:** Mostrou que as variáveis resultantes de PCA (especialmente `V14`, `V10` e `V12`) são as que mais pesam para o modelo decidir se é fraude.

### 5. O que mudou em relação à Expert
* **Pipelines:** Implementamos as pipelines de Random Forest e XGB que não existiam.
* **Busca Otimizada:** Diversificamos novos parâmetros no `GridSearchCV` focado em otimizar o **Recall** do XGBoost.
