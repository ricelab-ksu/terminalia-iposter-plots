# Terminalia 3D UMAP for an iPoster

This repository holds one interactive plot. An iPoster page shows it in an iframe.

## What the plot shows

- Single-cell data from male *Drosophila* terminalia at 48 h after puparium formation (APF).
- Source: Yanku et al. (2026), bioRxiv preprint. The authors gave permission to show their data.
- The plot is a 3D UMAP. It uses the first 20 principal components of the integrated object.
- The default view shows *D. melanogaster* cells. A switch also shows *D. simulans* cells.
- You can color cells by cell type, by species, or by the expression of ten marker genes.

## What this repository does not hold

- It does not hold the Seurat object.
- It does not hold cell barcodes or raw counts.
- It does not hold any female data. No female data exist yet.

## Files

- `index.html` holds the page and the plot data.
- `plotly.min.js` is the Plotly library. The page loads it from this folder. It makes no outside request.

## Limits

- The cell-type labels are the labels in the source object. They are not renamed.
- The gene values are log-normalized expression. They are not corrected for batch.
- A UMAP shows neighbor structure. Distances between far clusters have no direct meaning.
