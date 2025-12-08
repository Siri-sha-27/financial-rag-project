# 📊 Financial RAG System — Hallucination Detection & Model Comparison

This project implements a **Retrieval-Augmented Generation (RAG)** system for **financial question answering**, comparing three LLMs hosted on **Groq**:

- **Allam-2-7B** (Small)
- **Llama-3.1-8B** (Medium)
- **Qwen3-32B** (Large)

The system evaluates **hallucinations**, **factual grounding**, **cosine similarity**, and **abstention behavior** across models using both:

- Vector similarity checks  
- A semantic LLM judge  

The entire workflow includes **retrieval**, **generation**, **evaluation**, **visualization**, and a **Streamlit-based user interface**.

---

## 🧠 Key Features

### ✔ Retrieval-Augmented Generation (RAG)
- Uses **FAISS index** and **MiniLM embeddings**  
- Selects top-K relevant financial documents  

### ✔ LLM Comparison Framework
Evaluate 3 models simultaneously on:
- Accuracy  
- Hallucination rate  
- Abstention behavior  
- Average embedding similarity  

### ✔ Hallucination Detection
Two complementary checks:
1. **Cosine Similarity Score**  
2. **Semantic Judge LLM**  

### ✔ 10-Question Fixed Benchmark + Expanded 30-Question Benchmark
Both are included for reproducible evaluation.

### ✔ Streamlit UI
A modern interactive interface for:
- Running RAG queries  
- Comparing models visually  
- Viewing retrieved documents  

---

# 📁 **Project Structure**

