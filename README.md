# CSL7640-PA2
NLU - Programming Assignment_2 
# CSL7640 Assignment 2 — NLU

**Roll Number:** B23CS1013 | **IIT Jodhpur**

## Problem 1: Word Embeddings from IIT Jodhpur Data

Train CBOW and Skip-gram Word2Vec models on a corpus scraped from iitj.ac.in.

### How to run
1. Open `Problem1_Word2Vec/PA2_Problem1_v2.ipynb` in Google Colab
2. Run all cells top to bottom
3. Optionally upload the Academic Regulations PDF when prompted (Cell 5)
4. Outputs save to `outputs/` and `models/`

**Dependencies:** `pip install gensim wordcloud pdfplumber`  
(all other deps are pre-installed on Colab)

---

## Problem 2: Character-Level Name Generation

Compare Vanilla RNN, BiLSTM, and Attention+RNN for Indian name generation.

### How to run
1. Open `Problem2_NameGeneration/PA2_Problem2.ipynb` in Google Colab
2. Run all cells — dataset is generated in Cell 3, no uploads needed
3. Training takes ~5 min on GPU, ~15 min on CPU
4. Generated names and metrics save to `outputs/`

**Key finding:** VanillaRNN produces the best qualitative results.  
BLSTM and AttentionRNN overfit the small dataset and fail during generation.
