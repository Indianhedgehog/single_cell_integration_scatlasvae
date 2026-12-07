# Single-cell integration of CD8+ T cells with scAtlasVAE

Integrates CD8+ T cells from uveal melanoma (UM) with the huARdb CD8 atlas, followed by
differential expression (DEG) and T-cell receptor (TCR) analysis.

The integration is adapted from the
[scAtlasVAE documentation](https://huarc.net/notebook/scatlasvae/integration_final.html).

## Notebooks

Run the integration first. The other two notebooks use its output and can be run in any order.

| Step | Notebook | What it does |
|---|---|---|
| 1 | `Integration with_external datset_scatlasvae.ipynb` | Merges the UM cells with the atlas, trains the model, predicts cell types and plots UMAPs |
| 2 | `DEG_analysis.ipynb` | Compares UM cells of a chosen cell type with all other cell types, then runs GO enrichment |
| 3 | `clonal_analysis_um.ipynb` | Defines TCR clonotypes, measures clonal expansion and diversity, and matches UM TCRs to VDJdb |

The `processing_external_datasets/` folder has code to download and process GEO datasets:

- `geo_download.py` downloads a GEO study and its metadata with `pysradb`: `python geo_download.py <GSE_ID>`
- `durante.ipynb` processes the Durante dataset

## Before you run

- **Set the file paths.** Each notebook lists its settings in the Setup section at the top.
  The paths point to our cluster, so change them to your own.
- **Check the integrated file.** Each notebook names its own version of the integrated `.h5ad` file.
  After a new integration run, update `plot_file` (integration), `cells_file` (DEG) and
  `integrated_file` (clonal analysis).
- **Figures are not saved in the notebooks.** Run a notebook to create them.

## Environments

scAtlasVAE and scirpy have conflicting packages, so two environments are needed:

| Analysis | Python | Main packages |
|---|---|---|
| Integration and DEG | 3.8.20 | scatlasvae, torch, scanpy, umap-learn, gseapy |
| Clonal (TCR) analysis | 3.11.14 | scirpy (0.22 or newer), scanpy, seaborn |

## Hardware

- **Integration:** needs a GPU (run on a Titan RTX).
- **DEG and TCR analysis:** run on an RTX 2080 Ti, but could also run on CPU with more than 50 GB of memory.

## Contributors

- [Rajesh Pal](https://github.com/Indianhedgehog)
- [Claude](https://claude.com/claude-code) (Anthropic's AI assistant): simplified the notebooks and updated the README
