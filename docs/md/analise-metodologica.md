# Análise metodológica e conclusões

## Escopo

Este documento consolida o que foi verificado nos notebooks, nos dados e nos artefatos visuais do projeto `wine-clustering`. A análise é exploratória e não supervisionada: não há variável-alvo no conjunto usado pelo notebook, portanto os grupos não devem ser interpretados como classes verdadeiras sem uma validação externa.

## Dados e pré-processamento

- O conjunto contém 178 observações e 13 atributos numéricos relacionados à composição química de vinhos.
- O arquivo bruto é `data/raw/wine-clustering.csv`.
- O notebook `notebooks/preprocessed.ipynb` renomeia as colunas para português e salva `data/processed/wine-clustering_processed.csv`.
- Não foram encontrados valores ausentes nem linhas duplicadas nos arquivos bruto e processado.
- O notebook inspeciona distribuições e possíveis outliers, mas não aplica uma remoção automática de observações.
- Para os modelos multivariados, os atributos são padronizados com `StandardScaler`. Essa etapa é necessária porque as variáveis estão em escalas muito diferentes, especialmente `magnesio` e `prolina`.

## Estratégia de modelagem

O notebook `notebooks/clustering.ipynb` compara quatro famílias de métodos:

| Método | Espaço usado | Configuração principal | Leitura metodológica |
| --- | --- | --- | --- |
| K-Means | 13 atributos padronizados | `k=3`, `k-means++`, `random_state=42` | Boa referência para grupos compactos, mas sensível à escala e à forma dos grupos. |
| K-Means | 2 componentes de PCA | `k=3`, `k-means++`, `random_state=42` | Melhor separação interna entre as configurações avaliadas. |
| Aglomerativo | 2 componentes de PCA | `k=3`, distância euclidiana, ligação completa | Resultado próximo ao K-Means em PCA e útil para inspeção hierárquica. |
| DBSCAN | 2 componentes de PCA | `eps=0,7`, `min_samples=4` | Encontrou dois grupos e classificou seis observações como ruído. |
| Mean Shift | 13 atributos padronizados | `bandwidth=2,8` | Gerou muitos grupos pequenos, indicando forte sensibilidade ao bandwidth. |

O notebook também testa outras representações para DBSCAN e Mean Shift. Nesses casos, os parâmetros não são diretamente comparáveis, porque cada representação altera a geometria e a escala do espaço.

## Redução de dimensionalidade

O PCA foi ajustado depois da padronização. As duas primeiras componentes explicam 55,41% da variância total. Com três componentes, a variância explicada acumulada chega a 66,53%.

Isso torna o PCA útil para visualização e para um experimento de agrupamento mais compacto, mas também significa que o modelo em PCA descarta parte da informação dos 13 atributos originais. A escolha não deve ser tratada como automaticamente superior em qualquer aplicação.

## Avaliação dos modelos

Como o projeto não possui rótulos de referência, foram usadas métricas internas calculadas sobre as configurações registradas no notebook. Para DBSCAN, as métricas foram calculadas apenas sobre os pontos que não receberam o rótulo de ruído `-1`.

| Configuração | Grupos | Tamanhos dos grupos | Ruído | Silhouette | Calinski-Harabasz | Davies-Bouldin |
| --- | ---: | --- | ---: | ---: | ---: | ---: |
| K-Means, 13 atributos padronizados | 3 | 65, 51, 62 | 0 | 0,2849 | 70,94 | 1,3892 |
| K-Means, PCA-2 | 3 | 67, 50, 61 | 0 | **0,5602** | **343,95** | **0,5977** |
| Aglomerativo, PCA-2 | 3 | 68, 61, 49 | 0 | 0,5135 | 277,35 | 0,6268 |
| DBSCAN, PCA-2 | 2 | 126, 46 | 6 | 0,4798 | 159,38 | 0,7113 |
| Mean Shift, 13 atributos padronizados | 16 | 54, 52, 49 e grupos menores | 0 | 0,1767 | 16,90 | 0,9044 |

As métricas foram recalculadas sobre os CSVs presentes no repositório, usando as versões de bibliotecas declaradas em `requirements.txt` no ambiente disponível. Elas não são uma garantia de desempenho fora deste conjunto e não substituem a interpretação dos perfis dos grupos.

## Melhores modelos e recomendação

### Recomendação principal: K-Means em PCA-2

Para a finalidade exploratória deste projeto, o melhor modelo entre os experimentos comparados é o K-Means com três grupos aplicado às duas primeiras componentes principais. Ele apresentou a maior silhouette, o maior índice Calinski-Harabasz e o menor Davies-Bouldin.

O valor de `k=3` também foi consistente com a varredura de silhouette feita sobre `k=2` a `k=8` no mesmo espaço: a silhouette foi 0,4750 para `k=2`, 0,5602 para `k=3` e caiu para 0,4914 em `k=4`. Ainda assim, o método do cotovelo usado no notebook é uma heurística, não uma prova isolada de que três é o único número adequado.

### Alternativa interpretável: K-Means nos 13 atributos padronizados

O K-Means nos atributos originais padronizados preserva toda a informação disponível e produz três grupos de tamanhos equilibrados. Sua separação interna foi menor, mas essa configuração é preferível quando a redução de dimensionalidade dificultar a interpretação ou quando os centroides das 13 variáveis forem importantes para o uso final.

### Alternativa para inspeção de estrutura: aglomerativo em PCA-2

O agrupamento aglomerativo com ligação completa em PCA-2 teve desempenho próximo ao K-Means em PCA e acrescenta a leitura do dendrograma. É uma boa alternativa para investigar a hierarquia dos grupos, mas não superou o K-Means nas métricas calculadas.

### Modelos não recomendados como solução principal neste estado

- O DBSCAN em PCA encontrou apenas dois grupos e seis pontos de ruído. Ele pode ser útil para investigar observações isoladas, mas os resultados dependem fortemente de `eps` e `min_samples`.
- O DBSCAN em todos os atributos padronizados, com `eps=0,1`, classificou as 178 observações como ruído. Essa configuração não é útil para segmentação.
- O Mean Shift em todos os atributos padronizados produziu 16 grupos, vários deles com uma ou duas observações. Isso sugere que `bandwidth=2,8` não produz uma segmentação estável ou compacta para o objetivo atual.

## Conclusões

1. A padronização é uma decisão essencial para evitar que atributos de maior amplitude dominem as distâncias.
2. Existe uma separação exploratória clara em três regiões quando os dados são visualizados nas duas primeiras componentes principais.
3. O K-Means em PCA-2 é o melhor compromisso observado entre separação interna e simplicidade, mas explica apenas 55,41% da variância no espaço visualizado.
4. Os rótulos dos clusters são identificadores arbitrários. `grupo 0`, `grupo 1` e `grupo 2` não possuem ordem ou significado de qualidade.
5. Não é possível afirmar que os grupos representam categorias químicas ou origens específicas sem metadados externos e validação independente.

## Limitações e próximos passos

- O notebook não apresenta uma tabela padronizada de silhouette, Calinski-Harabasz ou Davies-Bouldin. A tabela acima foi produzida como análise complementar, não como saída original do notebook.
- A seleção de `k` deve ser documentada com métricas para vários valores, estabilidade entre inicializações e interpretação dos perfis dos grupos.
- Recomenda-se registrar `n_init` explicitamente no K-Means, repetir o experimento com várias sementes e verificar a estabilidade das atribuições.
- Recomenda-se comparar o modelo escolhido com uma validação externa, caso existam rótulos de cultivar ou origem disponíveis, sem usar esses rótulos no treinamento não supervisionado.
- O notebook importa `KPrototypes`, mas `kmodes` não está listado em `requirements.txt`. Essa dependência precisa ser adicionada ou o import precisa ser removido para que a execução seja reproduzível em um ambiente novo.
