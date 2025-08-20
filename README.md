# NLP 
# NLP Text Preprocessing 📝

This project demonstrates **basic NLP preprocessing techniques** using Python, NLTK, and scikit-learn.  
It covers the full pipeline of converting raw text into numerical features for Machine Learning models.  

---

## 🚀 Steps Covered
1. **Tokenization** (splitting text into words)
2. **Stopword Removal** (removing common words like "is", "the", "and")
3. **Stemming** (reducing words to root form, e.g., "running" → "run")
4. **Lemmatization** (getting dictionary root, e.g., "better" → "good")
5. **Bag of Words (BoW)**
6. **TF-IDF Vectorization**

---

## 📂 Project Files
- `nlp_assignment.ipynb` → Jupyter Notebook with step-by-step code  
- `README.md` → Project description  

---

## 🛠️ Requirements
Install the following libraries before running:
```bash
pip install nltk scikit-learn
Also download NLTK resources inside Python:

import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')

📊 Example Output

Tokens after preprocessing

Bag of Words matrix

TF-IDF matrix
