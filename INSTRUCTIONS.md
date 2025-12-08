# 📘 Financial RAG Project — Instructions

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Siri-sha-27/financial-rag-project.git
cd financial-rag-project
2️⃣ Create a Virtual Environment
Windows (PowerShell)
bash
Copy code
python -m venv .venv
.venv\Scripts\activate
Mac / Linux
bash
Copy code
python3 -m venv .venv
source .venv/bin/activate
3️⃣ Install Dependencies
bash
Copy code
pip install -r requirements.txt
4️⃣ Set Your API Key
This project uses Groq LLMs.

Windows (PowerShell)
bash
Copy code
setx GROQ_API_KEY "your_api_key_here"
Mac / Linux
bash
Copy code
export GROQ_API_KEY="your_api_key_here"
5️⃣ Start the Streamlit App
bash
Copy code
streamlit run streamlit_app.py
This launches the UI where users can:

Ask financial-domain questions

Compare Allam-2-7B, Llama-3.1-8B, Qwen3-32B

Detect hallucinations using cosine similarity + semantic judge

Inspect retrieved financial documents

View all validation metadata

📊 Running Evaluation Scripts
✅ A. Full 30-Question Evaluation
Generates:

Cosine similarity distribution plots

Accuracy vs hallucination rate plots

CSV summary metrics

Comparison visuals

Run:

bash
Copy code
python -m src.evaluation_local
Outputs saved in:

Copy code
results/
│   metrics_summary.csv
│   hallucination_failures.csv
│   grounded_failures.csv
└── plots/
✅ B. 10-Question Model Comparison (Short Demo)
Run:

bash
Copy code
python -m src.compare_models_10q
Outputs saved in:

markdown
Copy code
results_raw/
    model_comparison_10q.csv
    cosine_similarity_distribution.png
    model_accuracy.png
    model_hallucination_rate.png
    model_cosine_similarity.png
    model_radar.png
📘 Flow of Execution (System Pipeline)
User asks a question in Streamlit UI

Query is encoded using MiniLM retriever

FAISS returns top-k financial documents

LLM generates an answer using retrieved text

Hallucination detection:

Cosine similarity check

Semantic judge LLM

System outputs:

Generated answer

Similarity score

Hallucination vs grounded flag

Retrieved evidence snippets

Evaluation scripts compare:

Accuracy

Hallucination rates

Cosine similarity

Reliability across all 3 models

All results saved into results/ & results_raw/
