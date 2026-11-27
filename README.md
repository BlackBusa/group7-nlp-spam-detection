# Group 7 – Spam Detection under Character-Substitution Obfuscation

NLP 9MA02 course project (Option 1 – Spam Detection), Imam Abdulrahman Bin Faisal University.

**Question:** How well do a traditional model (TF-IDF word n-grams + logistic regression) and a
pretrained model (Sentence-BERT `all-MiniLM-L6-v2` embeddings + logistic regression) detect SMS spam
that has been obfuscated with character substitution (`cash → c4sh`, `free → fr33`) and deliberate
misspellings? How much does macro F1 drop from the clean to the obfuscated test set for each?

| Member | Student ID | Responsibility |
|---|---|---|
| Hamza AlSihati | 2230006810 | Data loading, cleaning, de-duplicated splits, obfuscated challenge set |
| Ahmed AlJumaia | 2230000236 | Method 1: TF-IDF + LR, dev tuning, Try-it cell |
| Ali AlMadan | 2230003993 | Method 2: Sentence-BERT + LR, results tables |

## Run it

**Google Colab (recommended):** open `Group7_Spam_Detection.ipynb` in Colab →
*Runtime → Run all*. A CPU runtime is enough; the full run takes ~3–5 min.
The notebook downloads the dataset from UCI and the model from Hugging Face by itself.

**Local Jupyter:**
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab Group7_Spam_Detection.ipynb     # then Run All
```

**Offline / UCI down:** place the file `SMSSpamCollection` (from the UCI zip) at
`data/SMSSpamCollection`; the notebook uses it instead of downloading.

## Repository layout
```
Group7_Spam_Detection.ipynb   main notebook (Setup, Data, Method 1, Method 2, Results, Try it, Sources)
requirements.txt              package list (exact versions of the reported run: results/environment.json)
data/                         SMSSpamCollection (downloaded) + splits/{train,dev,test,test_obfuscated}.csv
results/                      metrics.json, tables (.csv) and figures (.png) produced by the run
models/                       saved models used by the Try-it cell (created by the run)
```

## Reproducibility
* Fixed seed 42 for the split, the obfuscation and the classifiers.
* Exact duplicates (after cleaning) removed **before** splitting; an assert checks there is no
  text overlap between train / dev / test.
* Hyper-parameters chosen on dev only; the test set is used once per model.
* Sentence embeddings are computed on CPU so numbers repeat exactly.
* All reported numbers are written to `results/metrics.json`.

## Try it
Section 6 of the notebook: set `message = "..."` and run the cell. It prints Spam / Not spam with the
confidence of both methods, uses the saved models (no retraining) and handles blank input.

## Credits
* Data: Almeida, Gómez Hidalgo, Yamakami, *SMS Spam Collection*, UCI ML Repository (CC BY 4.0).
* Model: Reimers & Gurevych, Sentence-BERT (2019); weights `sentence-transformers/all-MiniLM-L6-v2`.
* Libraries: scikit-learn, sentence-transformers, PyTorch, pandas, NumPy, matplotlib, joblib.
* AI assistance: Claude (Anthropic) helped draft code and documents; the group reviewed, ran and
  edited everything.
