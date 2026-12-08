[README.md](https://github.com/user-attachments/files/36018734/README.md)
# PhishGuard AI — Malicious URL Classification

A machine learning project that classifies URLs into four classes (**benign, phishing, defacement, malware**) using only the URL text. It never visits or opens a URL. The project compares three classifiers and includes an error analysis showing what the best model actually learned. The analysis covers its weaknesses as well as its strengths.

📄 **Research paper:** [PhishGuard AI: Machine Learning-Based Phishing Website Detection and Feature Analysis](paper/PhishGuard_AI_IEEE_Paper.pdf) (IEEE format)

---

## Dataset

- **Source:** [Malicious URLs dataset (Kaggle, sid321axn)](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset), file `malicious_phish.csv`
- **Raw size:** 651,191 URLs, with 2 columns (`url`, `type`)
- **After cleaning:** 641,113 URLs. Empty rows, 10,066 exact duplicates and URLs with conflicting labels were removed.
- **Used for modelling:** a stratified sample of 150,000 URLs, split 80/20 into 120,000 for training and 30,000 for testing

| Class      | Share of cleaned data |
|------------|----------------------:|
| benign     | 66.77% |
| defacement | 14.87% |
| phishing   | 14.68% |
| malware    | 3.69%  |

![Class distribution](images/class_distribution.png)

> The dataset is not included in this repository. Download it from Kaggle before running the notebook.

## Method

1. **Cleaning.** Column names are normalised, empty values and exact duplicate URL–label pairs are dropped, and ambiguous URLs that appear with more than one label are removed.
2. **Splitting.** A stratified train/test split is made *before* feature extraction, so the test set doesn't leak into the TF-IDF vocabulary.
3. **Features.** Character-level TF-IDF uses 3–5-grams, a 100,000-feature limit and sublinear TF.
4. **Models.**
   - Multinomial Naive Bayes (baseline)
   - Linear SVM (`class_weight="balanced"`)
   - SGD Classifier (log loss, `class_weight="balanced"`)
5. **Model selection.** The best model is chosen by **macro F1-score**, so each class counts equally despite the class imbalance.

## Results (30,000 held-out URLs)

| Model | Accuracy | Precision (macro) | Recall (macro) | F1 (macro) |
|---|---:|---:|---:|---:|
| **Linear SVM** | **0.9703** | **0.9640** | **0.9541** | **0.9589** |
| SGD Classifier | 0.9190 | 0.9144 | 0.8589 | 0.8806 |
| Multinomial Naive Bayes | 0.8884 | 0.8631 | 0.8410 | 0.8514 |

![Model comparison](images/model_comparison.png)

**Per-class F1 for the Linear SVM:** benign 0.981, defacement 0.991, malware 0.963, phishing 0.901

![Confusion matrix](images/confusion_matrix.png)

## Error analysis and limitations

- **Phishing is the hardest class.** 81.8% of the Linear SVM's errors are benign↔phishing confusions: 386 phishing URLs were predicted as benign and 342 benign URLs were predicted as phishing.
- **The model learns dataset artefacts.** The coefficients show that formatting features such as `www`, `http:` and a trailing `.com/` carry a lot of weight. These reflect how each class was collected for the dataset more than what makes a URL malicious. As a result, real-world URLs such as `https://www.wikipedia.org/` are misclassified as phishing.
- **No out-of-distribution test.** All reported scores come from a single run on one dataset. Performance on URLs from other sources is likely to be lower.

So this is a research and learning project, **not** a production security tool.

## Future work

- Normalise URLs before vectorising (strip the scheme, `www.` and trailing slashes) to reduce artefact learning
- Tune hyperparameters on a separate validation set
- Evaluate on an independent, more recent phishing feed
- Add hand-crafted lexical and host-based features
- Build a simple web demo (Flask/FastAPI backend with a React frontend)

## How to run

The notebook is written for **Google Colab**:

1. Download `malicious_phish.csv` from the Kaggle link above.
2. Open `PhishGuard_AI_Malicious_URL_Detection.ipynb` in Colab.
3. Run all cells and upload the CSV when prompted.

To run locally, install the dependencies with `pip install -r requirements.txt`. Then replace the `files.upload()` cell with `CSV_PATH = "malicious_phish.csv"` and remove the `google.colab` import and the `files.download(...)` calls.

`SAMPLE_LIMIT` (default 150,000) controls how many rows are used. Set it to `None` to use the full cleaned dataset, which needs more RAM.

## Tech stack

Python · scikit-learn · Pandas · NumPy · Matplotlib · Seaborn · Google Colab

## Author

**Anish Kumar** — B.Tech Computer Engineering, Marwadi University, Rajkot
[GitHub](https://github.com/anishk19) · [LinkedIn](https://www.linkedin.com/in/anish-keshri/)
