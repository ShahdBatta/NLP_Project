# IMDb Movie Review Intelligence System

NLP semester project · Corpus Option 3: Stanford Large Movie Review Dataset (IMDb)
Shahd Batta, Raneem Amer · Supervisor: Dr. Ahmed Fahil
Faculty of Information Technology and Artificial Intelligence

The project reads an English movie review and says whether it is **Positive** or **Negative**.
It was built in two parts on the same data, the same train/test split and the same test set:

| Part | Approach | Best model | Test accuracy | F1 |
|---|---|---|---|---|
| Project 1 | Classical NLP | Bag of Words + Logistic Regression | 88.83% | 0.888 |
| Project 2 | Modern NLP | Ensemble: DistilBERT + Project 1 model | **91.48%** | **0.913** |

All results are on the official IMDb test set: 25,000 reviews that the models never saw during training.

**Presentation of both parts:** https://imdp-nlp.netlify.app

---

## Data

- **Corpus:** Stanford Large Movie Review Dataset, 50,000 English IMDb reviews, loaded from Hugging Face
  ([`stanfordnlp/imdb`](https://huggingface.co/datasets/stanfordnlp/imdb)).
- **Labels:** Positive (rating 7/10 or higher) and Negative (4/10 or lower). There are no neutral reviews.
- **Split:** the official split, used without changes. 25,000 training and 25,000 test reviews, both 50% positive.
- **Validation:** 10% of the training data (stratified, `random_state=42`) was used to choose settings.
  The test set was used only for the final evaluation.

---

## Project 1: Classical NLP pipeline

Text preprocessing, corpus statistics, N-gram analysis, a trigram language model,
a Bag of Words representation, and two classifiers.

**Preprocessing:** HTML removal, lowercasing, contraction expansion, removal of digits, punctuation and
stop words, and WordNet lemmatization. Two design decisions:
negation words (*not, no, never*) are kept, and written ratings are turned into words before digits are
removed (*2/10 → ratingbad*, *9/10 → ratinggood*). Both tokens became the strongest features of the model.

| Model (unigrams + bigrams) | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Logistic Regression | 0.8883 | 0.8913 | 0.8846 | 0.8879 |
| Multinomial Naive Bayes | 0.8564 | 0.8841 | 0.8203 | 0.8510 |

### Files

| Path | Content |
|---|---|
| `full_code.ipynb` | Full Project 1 code with saved outputs |
| `Report.pdf` | Project 1 report |
| `data/imdb_train.csv`, `data/imdb_test.csv` | Official split (ids `train_0` to `train_24999`, `test_0` to `test_24999`) |
| `models/` | Saved Bag of Words vectorizer, Logistic Regression model and its settings |
| `results/` | Tables and figures used in the report |

### How to run

1. Open `full_code.ipynb` in [Google Colab](https://colab.research.google.com).
2. Runtime → Run all. The notebook downloads the dataset from Hugging Face and recreates the same split.
3. For the live demo, remove the `#` before the `input()` line at the end.


---

## Project 2: Modern NLP extension

Project 2 keeps the Project 1 data, split and test set, and adds:

1. **Sentence embeddings** with `all-MiniLM-L6-v2` (384 numbers per review)
2. **Semantic search** over the 25,000 training reviews with cosine similarity
3. **Modern classifiers:** embeddings + Logistic Regression, a pretrained DistilBERT (SST-2),
   and an ensemble of DistilBERT with the Project 1 model
4. **Aspect-based sentiment:** the opinion on acting, story, music, directing and visuals
5. **A Gradio web application** that combines all of the above

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Project 1: BoW + Logistic Regression | 0.8883 | 0.8913 | 0.8846 | 0.8879 |
| (a) MiniLM embeddings + Logistic Regression | 0.8129 | 0.8153 | 0.8090 | 0.8122 |
| (b) DistilBERT (SST-2), no training | 0.8923 | 0.9151 | 0.8648 | 0.8892 |
| (c) Ensemble: 0.5 × DistilBERT + 0.5 × BoW | **0.9148** | **0.9299** | **0.8971** | **0.9132** |

### Files

| Path | Content |
|---|---|
| `Project2/01_Code/project2.ipynb` | Full Project 2 code in one notebook cell |
| `Project2/02_Data/` | Data source description and the official test split |
| `Project2/03_Results/` | Metrics, comparison table, confusion matrices, search and prediction outputs |
| `Project2/04_Report/Project2_Report.pdf` | Project 2 report |
| `Project2/05_Presentation/Project2_Presentation.pptx` | Project 2 presentation |
| `Project2/README.txt` | Detailed run instructions |

### How to run

1. Open `Project2/01_Code/project2.ipynb` in [Google Colab](https://colab.research.google.com).
2. Runtime → Change runtime type → **T4 GPU**.
3. Runtime → Run all, and allow access to Google Drive (the notebook works in `MyDrive/NLP_Project`).
4. At the end, open the public `gradio.live` link to use the app.

The first run takes about 15 minutes. Embeddings and DistilBERT predictions are saved to Drive,
so later runs take a few minutes. If the Project 1 files are not on Drive, the notebook downloads
the data and retrains the Project 1 model with the same settings.

**Packages:** `sentence-transformers` and `gradio` are installed by the notebook. `pandas`, `numpy`,
`scikit-learn`, `nltk`, `torch`, `transformers`, `datasets` and `matplotlib` are already in Colab.

---

## References

- A. L. Maas et al., "Learning word vectors for sentiment analysis," ACL 2011.
- N. Reimers and I. Gurevych, "Sentence-BERT: Sentence embeddings using Siamese BERT-networks," EMNLP-IJCNLP 2019.
- V. Sanh et al., "DistilBERT, a distilled version of BERT," arXiv:1910.01108, 2019.
- F. Pedregosa et al., "Scikit-learn: Machine learning in Python," JMLR, vol. 12, 2011.