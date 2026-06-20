# 03 — Big Data com RAIS Amazonas

Processamento de grandes volumes de dados usando a base RAIS (Relação Anual de Informações Sociais) do Amazonas — período 2018–2023.

## Etapas do projeto

1. **Definição e validação de schemas** com Pandera
2. **Leitura eficiente** de Parquet via fsspec e PyArrow
3. **Processamento paralelo** com Dask (LocalCluster)
4. **Análise estatística** com Polars e NumPy
5. **Relatório de eficiência** paralela

## Dataset

- Fonte: RAIS / Ministério do Trabalho
- Acesso via [Base dos Dados](https://basedosdados.org) e arquivos `.parquet` locais
- Estado: Amazonas (AM)
