# Phishing Email Detection: Classical ML vs Transformers
FC305 AI Essentials for Cybersecurity — Group Project (Fall 2026)

We build and compare four phishing email classifiers trained on the same data:

| Model | Features / input |
|---|---|
| Logistic Regression | TF-IDF (1–2-grams) + 16 hand-crafted security features |
| Decision Tree | same |
| Random Forest | same |
| DistilBERT (fine-tuned) | raw anonymised text, WordPiece tokens (max 256) |

Every model is evaluated with a confusion matrix, precision, recall, F1-score, false-positive rate (FPR),
ROC-AUC and PR-AUC on:
1. a held-out **test set** from the training corpora, and
2. an **unseen-source set** made of corpora never used in training (generalisation check).

We also run **evasion attacks** (MITRE ATLAS AML.T0043 → AML.T0015) and an input-normalisation
defence. The best model is deployed as a **web app** (Gradio) and a **command-line tool**.

---

## Project structure
```
phishing-detection/
├── notebooks/
│   ├── 01_data_preparation.ipynb        download, clean, anonymise, de-duplicate, split, EDA
│   ├── 02_classical_models.ipynb        LR / DT / RF: tuning, validation curves, evaluation, explainability, ablation
│   ├── 03_distilbert.ipynb              DistilBERT fine-tuning (run on a GPU)
│   └── 04_comparison_and_robustness.ipynb  comparison, per-corpus errors, unseen sources, thresholds, attacks + defence
├── src/
│   ├── data_prep.py      loading, cleaning, anonymisation, de-duplication, splitting
│   ├── features.py       hand-crafted features + TF-IDF pipeline
│   ├── evaluation.py     shared metrics and plots (same scoring for every model)
│   └── robustness.py     evasion attacks and the normalisation defence
├── app/
│   ├── app.py            Gradio web demo (paste an email → combined LR + DistilBERT verdict)
│   ├── predict_cli.py    command-line tool (single email or CSV)
│   └── predictor.py      loads the models and explains predictions
├── demo_emails/          example emails for the live demo (never used in training)
├── models/               trained models (*.joblib; distilbert/ after notebook 03)
├── results/              metrics JSON, prediction CSVs, figures
├── requirements.txt
└── README.md
```

## How to reproduce

### Option A: everything on Google Colab (recommended)
1. Upload `phishing-detection.zip` to Colab (Files panel), or `git clone` your GitHub copy.
2. **Runtime → Change runtime type → T4 GPU.**
3. Open and run, in order: `01` → `02` → `03` → `04`. The first cell of each notebook unzips/locates the project.
   On a T4, total run time is about 20 minutes (DistilBERT ≈ 10–15 min).
4. At the end of `03`, download `distilbert_model.zip` (the fine-tuned model + results) so you keep the model.
5. Demo on Colab: `!python app/app.py --share` gives a temporary public link (Gradio).

### Option B: local machine (classical models + demo)
```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook          # run notebooks 01, 02, (03 if you have a GPU or the downloaded model), 04
python app/app.py         # open http://127.0.0.1:7860
```
To use the DistilBERT model locally, unzip the `models/distilbert/` folder from Colab into `models/`.
The app and CLI automatically pick it up.

> If you get a scikit-learn version warning when loading `models/*.joblib`, re-run notebook 02 (≈2 minutes)
> to regenerate the models with your installed version.

### Command-line tool
```bash
python app/predict_cli.py --file demo_emails/05_synthetic_phish_account_suspended.txt
python app/predict_cli.py --csv data/processed/unseen.csv --out results/unseen_scored.csv
```

## Data
| Use | Corpus | Label | Emails used |
|---|---|---|---|
| train/val/test | Nazario phishing corpus | phishing | all |
| train/val/test | Nigerian (advance-fee) fraud | phishing | all |
| train/val/test | SpamAssassin, ham only | legitimate | all ham |
| train/val/test | Enron, ham only | legitimate | 4,000 random |
| unseen test | UC Berkeley phishing examples | phishing | all |
| unseen test | Ling-Spam, ham only | legitimate | 400 random |

* Split: 70 / 15 / 15 stratified by corpus and label (seed 42), after removing duplicate emails.
* Anonymisation: URLs, e-mail addresses and phone numbers are replaced with tokens before modelling.
* SpamAssassin *spam* (advertising) rows are excluded, because spam is not phishing.
* `demo_emails/01`–`04` come from the unseen-source corpora. `05`–`06` are **synthetic** emails written by the team for the demo.

**Dataset sources: cite these in the report.**
* A. I. Champa, M. F. Rabbi, M. F. Zibran, *Phishing Email Curated Datasets*, Zenodo, 2023, DOI 10.5281/zenodo.8339691 (CC BY 4.0).
  Mirror used for download: https://github.com/rokibulroni/Phishing-Email-Dataset
* A. I. Champa, M. F. Rabbi, M. F. Zibran, "Curated Datasets and Feature Analysis for Phishing Email Detection with Machine Learning", IEEE ICMI, 2024.
* Original corpora: J. Nazario phishing corpus; Apache SpamAssassin public corpus; Enron email dataset (CMU); Ling-Spam (Androutsopoulos et al., 2000); Nigerian fraud corpus; UC Berkeley phishing examples (`PhishingEmailData.csv`, as packaged in the mirror above; verify the original source before citing).
* Model: V. Sanh et al., "DistilBERT, a distilled version of BERT", 2019 (`distilbert-base-uncased`, Hugging Face).

## Ethics and safety
* Only public research corpora are used. Personal identifiers are masked (Saudi PDPL / privacy).
* All attack experiments modify text inside our own notebook. No real systems or mailboxes are involved.
* The app is **advisory**: it shows a risk score and the reasons for it. A human decides what to do.

## Trained model files
`models/LogisticRegression.joblib`, `models/DecisionTree.joblib`, `models/RandomForest.joblib` (feature pipeline + classifier in one file).
`models/distilbert/` is created by notebook 03 (~260 MB). Upload it to Google Drive or a GitHub release and put the link here:
**DistilBERT model link:** _TODO_
