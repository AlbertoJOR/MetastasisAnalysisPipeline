# MetastasisAnalysisPipeline

Este repositorio contiene un pipeline de análisis bioinformático para estudiar la **expresión diferencial** y el **enriquecimiento funcional** de genes en muestras con metástasis en **nódulos linfáticos**, utilizando datos públicos del GEO.

## Contenido

- `Ex_dif.ipynb`: Análisis de expresión diferencial a partir de la serie GSE32490.
- `GeneSetEn.ipynb`: Análisis de enriquecimiento de conjuntos génicos (Gene Set Enrichment Analysis, GSEA) sobre los genes identificados como diferencialmente expresados.

## Herramientas utilizadas

- **R** y los paquetes de Bioconductor:
  - `GEOquery`, `limma`, `clusterProfiler`, `enrichplot`, `org.Hs.eg.db`, `pheatmap`, `ggplot2`, `ggrepel`, `preprocessCore`, entre otros.

## Requisitos

Instala los siguientes paquetes de R antes de ejecutar los notebooks:

```r
install.packages("BiocManager")
BiocManager::install(c(
  "GEOquery", "limma", "clusterProfiler", "enrichplot",
  "org.Hs.eg.db", "pheatmap", "preprocessCore"
))
install.packages(c("ggplot2", "ggrepel", "readr", "tidyr"))
```
