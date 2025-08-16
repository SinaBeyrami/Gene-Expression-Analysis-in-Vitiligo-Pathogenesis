# Gene Expression Analysis in Vitiligo Pathogenesis

Short, end-to-end study of differential expression in vitiligo skin (lesional vs. non-lesional) using GEO microarray data (GSE75819). We perform QC, normalization, differential expression (limma), visualization (UMAP, volcano, MD plots), and downstream pathway / gene-set analyses (Reactome / Enrichr). Full write-up in the PDF report.&#x20;

* **Team:** Sina Beyrami (lead), Ali Heydari, Nasim Javdani — Sharif University of Technology.&#x20;
* **Report:** [`Vitiligo.pdf`](./Vitiligo.pdf) (6 pages; methods, figures, and references).&#x20;
* **Data:** GEO **GSE75819** (platform GPL6884), split analyses on **18** and **12** sample subsets (and a combined “all 30” view).&#x20;

---

## TL;DR — Key findings

* Clear separation between groups in UMAP when analyzed as **12** and **18** sample sets; **no clean separation** when combining all 30 samples → we therefore analyze the two subsets separately.&#x20;
* Enrichment highlights (lesional vs. non-lesional):

  * **Kinetochore Signal Amplification** (FDR ≈ 0.013, Avg FC ≈ 74.44) ↑
  * **Mitotic Spindle Checkpoint** (FDR ≈ 0.013, Avg FC ≈ 71.37) ↑
  * **Protein Lipoylation** (FDR ≈ 0.032, Avg FC ≈ 121.30) ↑
    Together, these point to **cell-cycle stress / mitotic control** and **mitochondrial / metabolic dysregulation** in lesional skin.&#x20;

---

## Repo structure

```
Results and Scripts/
├── 1 Raw data analysis/
│   ├── script 12.r
│   ├── script 18.r
│   ├── all genes 12.tsv
│   ├── all genes 18.tsv
│   ├── Boxplot of samples 12.jpg
│   └── Boxplot of samples 18.jpg
├── 2 Significance analysis/
│   ├── significant genes 12.tsv
│   ├── significant genes 18.tsv
│   ├── UMAP clusters 12.jpg
│   ├── UMAP clusters 18.jpg
│   └── UMAP clusters all.jpg
├── 3 Gene Set analyses/
│   ├── Enrichment table.csv
│   ├── Enrichment bar plot.png
│   └── Ontology plot.png
└── 4 Pathway analysis/
    └── GSA/
        ├── Pathway analysis of significantly regulated genes.pdf
        ├── Filtered Pathways (Reactome visualization).png
        ├── filtered Voronoi visualization (flattened).jpg
        └── filtered Voronoi visualization (hierarchical).jpg

Vitiligo.pdf
```

---

## How to reproduce (R / limma pipeline)

### 1) Environment

* **R ≥ 4.2**
* Packages: `GEOquery`, `limma`, `umap`, `maptools`

```r
install.packages(c("BiocManager"))
BiocManager::install(c("GEOquery", "limma"))
install.packages(c("umap", "maptools"))
```

### 2) Differential expression (two subsets)

Run each script from `Results and Scripts/1 Raw data analysis/`:

```r
# 12-sample analysis
source("Results and Scripts/1 Raw data analysis/script 12.r")

# 18-sample analysis
source("Results and Scripts/1 Raw data analysis/script 18.r")
```

What the scripts do:

* Fetch **GSE75819** and the **GPL6884** platform from GEO.
* **Log2 transform** (as needed) and **normalize** across arrays (`normalizeBetweenArrays`).
* Build design and contrast (lesional vs. control), fit with **limma** (`lmFit` → `contrasts.fit` → `eBayes`).
* **Thresholds:** adjusted *p* (Holm) ≤ 0.05 and |log2FC| ≥ 1.5 for significance (the same thresholds are used in the report).&#x20;
* Output top-tables (`all genes *.tsv`) and generate QC plots (boxplots, density, volcano, MD, QQ, UMAP).

### 3) Significance & visualization

* Use the exported `significant genes *.tsv` and generated images in `Results and Scripts/2 Significance analysis/` (UMAPs for 12 / 18 / all).

### 4) Pathway / gene-set analysis

* Gene-set enrichment performed against Reactome / Enrichr; see:

  * `Results and Scripts/3 Gene Set analyses/Enrichment table.csv` + bar / ontology plots.
  * `Results and Scripts/4 Pathway analysis/GSA/*` (Reactome diagrams and Voronoi visualizations).
* Consolidated interpretation in **`Vitiligo.pdf`**.&#x20;

---

## Results snapshot

| Pathway                          | Regulation | FDR   | Avg Fold Change | #Genes |
| -------------------------------- | ---------- | ----- | --------------- | -----: |
| Kinetochore Signal Amplification | Up         | 0.013 | 74.44           |     76 |
| Mitotic Spindle Checkpoint       | Up         | 0.013 | 71.37           |     91 |
| Protein Lipoylation              | Up         | 0.032 | 121.30          |      9 |

> Interpretation: enrichment patterns suggest **cell-cycle checkpoint stress** and **mitochondrial / metabolic alterations** in lesional skin, consistent with oxidative stress and immune-mediated melanocyte loss discussed in the report.&#x20;

---

## Figures (preview paths)

* UMAP clusters (12 / 18 / all):
  `Results and Scripts/2 Significance analysis/UMAP clusters 12.jpg`
  `Results and Scripts/2 Significance analysis/UMAP clusters 18.jpg`
  `Results and Scripts/2 Significance analysis/UMAP clusters all.jpg`
* Enrichment/GO plots:
  `Results and Scripts/3 Gene Set analyses/Enrichment bar plot.png`
  `Results and Scripts/3 Gene Set analyses/Ontology plot.png`
* Reactome / Voronoi:
  `Results and Scripts/4 Pathway analysis/GSA/Filtered Pathways (Reactome visualization).png`
  `Results and Scripts/4 Pathway analysis/GSA/filtered Voronoi visualization (flattened).jpg`

(See the PDF for the full figure set and captions.)&#x20;

---

## Notes & limitations

* Combining all 30 samples did **not** yield separable clusters → subset analyses (12 / 18) are more stable for interpretation.&#x20;
* This is a microarray-based reanalysis; thresholds and annotations follow **limma** best-practices and GEO2R conventions (Holm adjustment). Downstream enrichment is **exploratory** and should be validated on RNA-seq cohorts.&#x20;

---

## References

All references are listed in the PDF report (limma, GEO2R, Reactome, Enrichr, and key vitiligo literature).&#x20;

---
