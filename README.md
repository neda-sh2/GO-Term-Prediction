# Predicting Gene Ontology (GO) Terms from Protein Sequence

## Overview
This project builds a machine learning pipeline to predict Molecular Function (MF) Gene Ontology terms directly from raw protein sequences — no structural data, no homology search. Five classifiers are compared (Logistic Regression, KNN, Decision Tree, Random Forest, XGBoost), with model interpretability explored through feature importances and SHAP values.

## Biological Question
Can we predict what a protein does at the biochemical level — its molecular function — using only its amino acid sequence? This is a long-standing challenge in bioinformatics, since experimental GO annotation is expensive and the majority of sequenced proteins remain unannotated.

## Data
- **Training sequences:** UniProt-formatted FASTA file of protein sequences  
  Download: `!gdown 1dUMx8JktbTemOHLXfr3-oHkyr6fH9Cjh`
- **Training labels:** TSV file mapping protein IDs to GO terms and ontology branch  
  Download: `!gdown 1wURic977SivfxGqQQZHxLg6kTDUqJ8DR`
- **Test sequences:** Held-out FASTA file for final predictions  
  Download: `!gdown 1OencK6vcqFshlbXe6mfj4hMIIo9tkYLQ`

Data files are not included in this repository. All three can be downloaded automatically by running the notebook cells. Place downloaded files in the root project directory.

## Methods & Tools

**Language:** Python 3.10+

**Libraries:**
| Library | Purpose |
|---|---|
| `pandas` / `numpy` | Data loading and manipulation |
| `scikit-learn` | Preprocessing, classifiers, evaluation |
| `xgboost` | Gradient-boosted tree classifier |
| `shap` | Model interpretability |
| `matplotlib` | Visualization |

**Feature engineering (429 features per protein):**
| Feature type | Description | Count |
|---|---|---|
| Amino acid composition | Fraction of each of the 20 standard AAs | 20 |
| Dipeptide composition | Fraction of each AA pair | 400 |
| Physicochemical properties | Hydrophobicity, charge, polarity ratios | 5 |
| Terminus composition | N/C-terminal 30 AA window features | 4 |

**Pipeline:**
1. Parse FASTA and TSV files
2. Filter to Molecular Function GO terms; assign each protein its top MF term
3. Restrict to top 5 most frequent GO terms (5-class classification)
4. Engineer sequence-derived features
5. Train/validation split (80/20, stratified)
6. Train and evaluate 5 classifiers
7. Visualize results: confusion matrix, ROC AUC bar chart, feature importances, SHAP beeswarm
8. Generate predictions on held-out test set

## Key Results
- Tree ensemble methods (Random Forest, XGBoost) outperformed linear and instance-based models
- Sequence composition features alone carry meaningful functional signal even for simple classifiers
- SHAP analysis identified specific amino acid and dipeptide patterns that are most predictive of each GO term, providing biologically interpretable insight
- Final predictions for all test proteins saved to `go_predictions_MF.csv`

## How to Run

**Option 1 — Google Colab (recommended)**
1. Upload `GO_Term_Prediction.ipynb` to Google Colab
2. Run all cells top to bottom — datasets download automatically via `gdown`

**Option 2 — Local environment**
```bash
git clone https://github.com/yourusername/go-term-prediction
cd go-term-prediction
pip install -r requirements.txt
jupyter notebook GO_Term_Prediction.ipynb
```

## Project Structure
```
go-term-prediction/
├── README.md
├── GO_Term_Prediction.ipynb    # Main notebook
├── requirements.txt
├── data/                       # Not tracked — see Data section above
└── figures/                    # Output plots (optional)
```
