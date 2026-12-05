# E2E Search Lab

A notebook collection for experimenting with text retrieval and product category prediction. The retrieval notebooks explore how tokenization, BM25 tuning, field weighting, and embeddings affect ranking on Quora, WANDS, and HotpotQA. The classification notebooks compare linear and neural models on Icecat.

## Experiment notebooks

| Notebook | What it explores |
| --- | --- |
| [Tokenization](tokenization/tokenization.ipynb) | How different tokenizers affect BM25 rankings with scoring parameters held fixed. |
| [BM25 parameter tuning](retrieval/bm25_parameter_tuning.ipynb) | How term-frequency saturation and document-length normalization affect retrieval. |
| [Field weighting](retrieval/field_weighting.ipynb) | Separate BM25 scores for document fields versus a single concatenated index on WANDS and HotpotQA. |
| [WANDS product fields](retrieval/field_weighting_wands.ipynb) | Which product fields contribute to ranking on WANDS. |
| [BM25 vs. semantic search](retrieval/semantic_vs_bm25_wands.ipynb) | Optimized BM25 versus GTE-small across Quora, WANDS, and HotpotQA. |
| [Hybrid search](retrieval/hybrid_bm25_gte.ipynb) | BM25 and GTE-small rankings combined with reciprocal rank fusion. |
| [Icecat classification with Linear SVM](category_prediction/icecat_baseline.ipynb) | Classifier and TF-IDF feature comparisons for product category prediction. |
| [Icecat classification with neural models](category_prediction/icecat_neural_classification.ipynb) | ModernBERT, DistilBERT, and Char-CNN compared on product titles and descriptions. |

## Run a notebook

1. Open a notebook in JupyterLab or VS Code with a Python kernel. The Icecat runs used Python 3.12.
2. Follow the dependency and data setup cells in that notebook. WANDS experiments expect the local dataset files under `datasets/wands/`. The Icecat baseline notebook can download the official splits.
3. Run the cells in order. Adjust dataset or cached artifact paths where indicated, especially for the hybrid search experiment. The neural Icecat notebook is configured for CUDA and can reuse checkpoints from prior runs when available.

Datasets, model weights, and generated artifacts are stored locally. The notebooks include saved results that can be read directly on GitHub.

## License

[Apache License 2.0](LICENSE)
