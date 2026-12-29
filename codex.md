# Contexto técnico do projeto

## Propósito

Projeto didático e exploratório de agrupamento não supervisionado sobre um conjunto de dados de vinhos com 178 observações e 13 atributos químicos numéricos.

## Estrutura verificada

- `data/raw/wine-clustering.csv`: conjunto bruto.
- `data/processed/wine-clustering_processed.csv`: conjunto com colunas renomeadas em português.
- `notebooks/preprocessed.ipynb`: download, organização, inspeção e pré-processamento.
- `notebooks/clustering.ipynb`: experimentos com K-Means, PCA, agrupamento aglomerativo, DBSCAN e Mean Shift.
- `presentation/figures/`: figuras usadas nos notebooks e na apresentação.
- `presentation/pdf/`: materiais em PDF sobre os métodos.
- `docs/md/analise-metodologica.md`: decisões metodológicas, métricas complementares, conclusões e recomendação de modelos.
- `requirements.txt`: dependências Python declaradas.

## Fluxo confirmado

O dataset bruto é lido, tem as colunas renomeadas e é salvo em `data/processed`. No notebook de clustering, os atributos são padronizados, opcionalmente reduzidos por PCA e usados em diferentes algoritmos de agrupamento. Os grupos são anexados aos DataFrames para inspeção e visualização.

## Observações

- Os dados bruto e processado têm 178 linhas, 13 colunas numéricas, nenhum valor ausente e nenhuma duplicata.
- Não há rótulo-alvo usado na modelagem.
- O notebook importa `kmodes.kprototypes.KPrototypes`, mas `kmodes` não aparece em `requirements.txt`.
