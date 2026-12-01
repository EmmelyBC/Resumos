# DBSCAN

- Algoritmo de clusterização baseado em densidade de pontos
- Aprendizado não supervisionado
- Parâmetros:
    - Epsylon: estabelece a distância entre os pontos que devem formar um grupo
    - Número mínimo de pontos em um grupo
- Não força a inclusão de outliers para um determinado grupo como o KMeans o que o torna excelente para detecção de outliers
- É importante que tenha um equilíbrio do epsylon, poi s se grande demais vai incluir os outliers e se pequeno demais vai fazer muitos grupos com poucos pontos
