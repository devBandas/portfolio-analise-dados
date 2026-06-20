# 02 — Formatos de Dados e Performance

Benchmarks e comparações entre formatos de armazenamento de dados tabulares.

## O que é medido

- **Tempo de leitura e escrita** por formato
- **Compressão** e tamanho em disco
- **Consumo de memória RAM** com `psutil`
- **Performance com dados reais** usando hardware monitorado

## Formatos comparados

| Formato | Biblioteca |
|---|---|
| CSV | pandas |
| JSON | pandas / json |
| Parquet | pyarrow |
| Feather/Arrow | pyarrow.feather |
| SequenceFile | struct / io |
