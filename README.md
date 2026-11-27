# Group 7 - Obfuscated SMS Spam Detection

NLP course project (9MA02), Option 1: Spam Detection.
Imam Abdulrahman Bin Faisal University, CCSIT.

Group members:
- Ahmed AlJumaia (2230000236) - team leader
- Hamza AlSihati (2230006810)
- Ali AlMadan (2230003993)

## What this project does

Spammers often write words like "cash" as "c4sh" or "free" as "fr33" to get past filters.
We compare two spam detectors on normal messages and on messages where the spam was changed this way:

1. TF-IDF word features + logistic regression
2. Sentence-BERT embeddings (all-MiniLM-L6-v2) + logistic regression

Our question: how much macro F1 does each method lose when the spam is obfuscated?

Short answer: on clean text both are close (0.966 and 0.976 macro F1). On obfuscated spam,
TF-IDF drops to 0.918 while Sentence-BERT only drops to 0.969.

## How to run

(Linux is used here as an example since the group leader developed the project on the Linux eco-system while other team members developed in Windows 11.)

We ran it in local Jupyter. Google Colab also works.

Local (Linux):

    python -m venv .venv
    source .venv/bin/activate
    pip install torch --index-url https://download.pytorch.org/whl/cpu
    pip install -r requirements.txt
    jupyter lab Group7_Spam_Detection.ipynb

Local (Windows 11, PowerShell, inside the project folder):

    python -m venv .venv
    .venv\Scripts\Activate.ps1
    pip install torch --index-url https://download.pytorch.org/whl/cpu
    pip install -r requirements.txt
    jupyter lab Group7_Spam_Detection.ipynb

If PowerShell blocks the activate script, run this once and try again:

    Set-ExecutionPolicy -Scope CurrentUser RemoteSigned

If `python` is not found, use `py` instead (for example `py -m venv .venv`).
In Command Prompt (cmd) the activate command is `.venv\Scripts\activate.bat`.

Then use Kernel > Restart Kernel and Run All Cells. A full run takes about 3 to 5 minutes on CPU.

Colab: upload the notebook and use Runtime > Run all.

The notebook downloads the dataset from UCI and the model from Hugging Face the first time.
The dataset is also included in `data/SMSSpamCollection`, so it still runs if the UCI site is down.

Package versions we used are saved in `results/environment.json`
(Python 3.12, scikit-learn 1.9.1, sentence-transformers 6.3.0, torch 2.15.0 CPU).

## Files

- `Group7_Spam_Detection.ipynb` - the notebook (Setup, Data, Method 1, Method 2, Results, Try it, Sources)
- `requirements.txt` - packages needed
- `data/` - the original dataset and our train/dev/test splits, plus the obfuscated test set
- `results/` - all numbers and figures from our run (`metrics.json` has the main results)

The trained models are saved to `models/` when the notebook runs. They are not in the repo
because Run All creates them again.

## Try it

Section 6 of the notebook. Change the `message` text and run the cell. It shows Spam or Not spam
and the confidence for both methods, using the saved models (no retraining). Empty input
prints a short message asking you to type something.

## Notes

- The split uses seed 42, so results repeat exactly.
- Duplicates were removed before splitting, so no message is in both train and test.
- The dataset has real spam, including some adult messages. We left them as they are.

## Credits

- Dataset: T. A. Almeida, J. M. Gomez Hidalgo, A. Yamakami, SMS Spam Collection,
  UCI Machine Learning Repository (CC BY 4.0).
- Model: N. Reimers and I. Gurevych, Sentence-BERT (2019), weights `sentence-transformers/all-MiniLM-L6-v2`.
- Libraries: scikit-learn, sentence-transformers, PyTorch, pandas, NumPy, matplotlib, joblib.
- We used Claude (Anthropic) as an assistant for parts of the code and for explaining concepts.
  We reviewed, edited, ran and tested all of the code ourselves.
