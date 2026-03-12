# Automated RNA-Seq Analysis Using R
This repository contains an automated R pipeline for bulk RNA-seq, differential expression analysis and downstream functional enrichment. Visualizations lnclude Volcano Plot highlighting top upregulated and downregulated genes, Heatmap of top differentially expressed genes and Dot Plots for Gene Ontology (GO) enrichment and KEGG pathway enrichment. Significant pathways are visualized using Pathview, generating pathway diagrams that map gene expression directly onto KEGG pathway maps.

## Purpose
This workflow is intended to provide a RNA-seq analysis pipeline that automates common downstream analyses and visualizations for transcriptomic disease datasets.

The pipeline dynamically supports: Human, Mouse and Rat organism dataset and automatically loads the required organism annotation databases.

## Outputs of this Pipeline:
This pipeline automatically generates:
1. Differential expression results (CSV)
2. Volcano plots
3. Heatmaps
4. STRING PPI network image
5. GO enrichment results and dot plots
6. KEGG enrichment results and dot plots
7. KEGG pathway gene mapping diagrams

All outputs are saved as CSV tables and high-resolution images in PNG/PDF format.
