<h1 align="center">💹 Financial RAG — LLM Hallucination Detection & Model Comparison</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue.svg" />
  <img src="https://img.shields.io/badge/Streamlit-App-orange.svg" />
  <img src="https://img.shields.io/badge/FAISS-Indexing-green.svg" />
  <img src="https://img.shields.io/badge/License-MIT-success.svg" />
  <img src="https://img.shields.io/badge/Status-Active-brightgreen.svg" />
  <img src="https://img.shields.io/badge/Models-Allam--2--7B%20%7C%20Llama--3.1--8B%20%7C%20Qwen3--32B-yellow.svg" />
</p>

<p align="center">
A modern Retrieval-Augmented Generation (RAG) pipeline designed for financial domain QA and hallucination analysis across three LLMs.
</p>


This repository contains our complete implementation of a **Retrieval-Augmented Generation (RAG)** system designed specifically for the **financial domain**.  
Our goal was to understand how different **Large Language Models (LLMs)** behave when answering fact-based financial questions — especially whether they:

- stay grounded in retrieved evidence,
- hallucinate unsupported content, or
- abstain when the answer is not present in the corpus.

We compare three LLMs hosted on **Groq**:

- **Allam-2-7B** (Small)
- **Llama-3.1-8B** (Medium)
- **Qwen3-32B** (Large)

Although intuitively the largest model should perform best, our experiments show that **mid-sized models display more consistent grounding**, highlighting the importance of architecture over sheer parameter count.

---

# 📚 **Dataset Description**

Our retrieval corpus is built from two major sources:

### **1. Bloomberg & Reuters Financial News (public datasets)**
- Curated financial articles  
- Topics include: inflation, interest rates, market volatility, labor market, oil prices, and global macroeconomic indicators  

Example dataset used  
🔗 *Bloomberg News Dataset* (Kaggle)

### **2. Central Bank Communications**
- Federal Reserve meeting notes  
- ECB inflation statements  
- Central bank rate-decision commentary  

These documents often provide factual explanations for economic changes, making them ideal for grounding financial Q&A.

### **Total Corpus Size:**  
1.~60 MB processed text  
2. ~2,000+ financial documents  
3.Embedded with **MiniLM-L6-v2**  
4.Indexed using **FAISS (Flat L2 index)**

---

#  **Project Workflow (How Everything Works)**

This is the high-level pipeline your project implements:

### **Step 1 — User asks a financial question**
Example:  
> *“Why did the Federal Reserve raise rates last quarter?”*

### **Step 2 — Retriever finds the top-K relevant documents**
- Query encoded with MiniLM  
- FAISS index returns the closest documents  
- Returned docs include: title, text, and similarity score  

### **Step 3 — LLM generates an answer using retrieved context**
The same RAG prompt is passed to 3 different models:
- Small (7B)
- Medium (8B)
- Large (32B)

### **Step 4 — Hallucination detection**
Two complementary checks:

1. **Cosine similarity**
   - Compare MiniLM embeddings of answer vs. retrieved evidence  
   - If similarity < threshold (0.40), answer may be unsupported  

2. **Semantic LLM judge**
   - "Does the answer contain ANY information not supported by the context?"  
   - Replies: *yes* (hallucinated) or *no* (grounded)

### **Step 5 — Metrics + Visualizations**
The evaluation script produces:

- Hallucination rate per model  
- Grounded accuracy  
- Abstention rate (“answer not found”)  
- Cosine similarity distributions  
- Boxplots comparing model similarity  
- Radar chart summarizing all metrics  

### **Step 6 — Streamlit UI for interactive testing**
You can run one model or compare all three side-by-side.

---

#  **Key Findings from Our Research**



Based on both 10-question benchmark and 30-question extended evaluation, we observed:

1️⃣ Llama-3.1-8B had the lowest hallucination rate overall

Even though it is not the largest model, its grounding behavior was the most consistent.

2️⃣ Qwen3-32B produced strong answers but hallucinated occasionally

Large models show confidence — sometimes excessively — leading to confident hallucinations.

3️⃣ Allam-2-7B abstains more often and plays safe

It avoids hallucination by choosing “answer not found” more frequently.

4️⃣ Retrieval quality directly affects hallucination rate

Low-similarity retrieved documents correlate with almost all hallucination cases.

5️⃣ Semantic LLM judge is essential

Some hallucinations were not detectable via cosine similarity alone.

# **Streamlit Visualization**
<img width="2560" height="1347" alt="image" src="https://github.com/user-attachments/assets/9d530adc-ea16-4aa7-b1de-0e79976d2190" />
<img width="2560" height="1347" alt="image" src="https://github.com/user-attachments/assets/fb0cc7d4-b361-4949-9cfe-cd18db7e7c13" />





