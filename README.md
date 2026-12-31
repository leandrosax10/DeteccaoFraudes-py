# Detecção de Fraudes em Transações

Este projeto explora técnicas de classificação para identificar transações potencialmente fraudulentas em um conjunto de dados desbalanceado. O estudo está documentado no notebook [`DeteccaoFraudes.ipynb`](./DeteccaoFraudes.ipynb).

## Conteúdo

O notebook percorre as seguintes etapas:

- Carregamento e exploração dos dados de transações;
- Preparação de variáveis e divisão entre treino e teste;
- Comparação de modelos de Regressão Logística, Random Forest e XGBoost;
- Avaliação com relatório de classificação, curva ROC e curva Precision-Recall;
- Experimentos com undersampling, SMOTE e ajuste de limiar;
- Busca de hiperparâmetros e interpretação das variáveis com SHAP.

## Dados

O notebook carrega o arquivo `creditcard.csv` diretamente desta URL:

<https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv>

É necessário ter acesso à internet para executar a célula de carregamento. A coluna `Class` é usada como rótulo da classificação.

## Como executar

1. Instale o Python e abra um terminal na pasta do projeto.
2. Instale as dependências utilizadas pelo notebook:

   ```bash
   python -m pip install pandas numpy scikit-learn imbalanced-learn xgboost shap matplotlib jupyter
   ```

3. Inicie o Jupyter:

   ```bash
   jupyter notebook DeteccaoFraudes.ipynb
   ```

4. Execute as células em ordem.

O notebook também pode ser aberto e executado pelo Visual Studio Code com a extensão Jupyter instalada.

## Observação

Este é um projeto de estudo. Os resultados dependem da execução, dos dados e das configurações dos modelos; portanto, não devem ser considerados um sistema de detecção pronto para uso em produção.
