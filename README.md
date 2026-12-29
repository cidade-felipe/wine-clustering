# wine-clustering

Projeto de análise exploratória de agrupamento não supervisionado aplicado a dados químicos de vinhos. O repositório usa notebooks Jupyter para organizar o dataset, padronizar os atributos, comparar algoritmos de clustering e gerar visualizações didáticas.

## Objetivo

Investigar se os vinhos podem ser organizados em grupos com características químicas semelhantes, sem usar uma variável-alvo durante o agrupamento.

O conjunto analisado possui 178 observações e 13 atributos numéricos, como álcool, acidez málica, magnésio, fenóis, intensidade da cor, tonalidade, densidade óptica e prolina.

## Resultados principais

Entre as configurações comparadas, o melhor resultado exploratório foi obtido pelo K-Means com três grupos aplicado às duas primeiras componentes principais após a padronização dos dados. Essa configuração alcançou silhouette 0,5602, enquanto o agrupamento aglomerativo no mesmo espaço alcançou 0,5135.

O K-Means aplicado aos 13 atributos padronizados também foi avaliado. Ele preserva toda a informação original, mas teve silhouette 0,2849. As métricas são internas e não comprovam que os grupos representam categorias reais de vinho.

As decisões, métricas complementares, conclusões e limitações estão detalhadas em [`docs/md/analise-metodologica.md`](docs/md/analise-metodologica.md).

## Organização do projeto

```text
wine-clustering/
├── data/
│   ├── raw/
│   │   └── wine-clustering.csv
│   └── processed/
│       └── wine-clustering_processed.csv
├── docs/
│   └── md/
│       └── analise-metodologica.md
├── notebooks/
│   ├── preprocessed.ipynb
│   └── clustering.ipynb
├── presentation/
│   ├── figures/
│   └── pdf/
├── requirements.txt
├── codex.md
├── LICENSE
└── README.md
```

## Notebooks

### `preprocessed.ipynb`

Organiza o dataset, lê o arquivo bruto, renomeia as colunas para português, verifica valores ausentes e inspeciona distribuições e possíveis outliers. Ao final, salva o arquivo processado em `data/processed/wine-clustering_processed.csv`.

### `clustering.ipynb`

Apresenta a teoria e executa experimentos com:

- K-Means nos atributos selecionados e nos 13 atributos padronizados;
- PCA para visualização em duas e três dimensões;
- agrupamento aglomerativo com dendrograma;
- DBSCAN em espaços reduzidos e padronizados;
- Mean Shift com diferentes representações e larguras de janela.

## Tecnologias

- Python e Jupyter Notebook;
- pandas e NumPy para manipulação dos dados;
- scikit-learn para padronização, PCA e algoritmos de clustering;
- SciPy para distâncias e dendrogramas;
- Plotly para visualizações interativas;
- KaggleHub para o download do dataset no notebook de pré-processamento.

As versões declaradas estão em [`requirements.txt`](requirements.txt).

## Instalação

É necessário ter Python instalado. Em seguida, crie e ative um ambiente virtual e instale as dependências:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Depois, abra os notebooks em um ambiente Jupyter compatível.

## Execução recomendada

Execute primeiro [`notebooks/preprocessed.ipynb`](notebooks/preprocessed.ipynb), pois ele gera o arquivo processado. Depois execute [`notebooks/clustering.ipynb`](notebooks/clustering.ipynb) para rodar os experimentos e visualizar os grupos.

O notebook de clustering importa `KPrototypes` do pacote `kmodes`, mas essa dependência não está declarada em `requirements.txt`. Para uma instalação limpa, é necessário corrigir essa inconsistência antes de executar todas as células.

## Limitações

- O projeto não usa rótulos de referência, portanto os clusters são interpretações exploratórias.
- O notebook usa o método do cotovelo, visualizações e configurações manuais, mas não registra uma avaliação sistemática de estabilidade entre sementes.
- O PCA em duas componentes explica 55,41% da variância, então parte da informação é descartada no modelo recomendado.
- Os identificadores dos grupos são arbitrários e não representam uma escala de qualidade.

## Licença

Consulte o arquivo [`LICENSE`](LICENSE).
