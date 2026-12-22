# EduQuery AI 🎓🤖

An **Adaptive Learning & Student Query Assistant** built with **Retrieval-Augmented Generation (RAG)** and local **LLMs**. It answers questions about college admissions, courses, and campus information accurately and reliably—reducing manual enquiry workload while minimizing AI hallucinations.

---

## 🚀 Problem & Solution
* **Problem:** Students and prospective applicants often face delays getting accurate answers to repetitive questions about admissions, courses, and campus guidelines.
* **Solution:** Built an end-to-end RAG pipeline that retrieves relevant context from institutional documents before generating answers, ensuring responses are grounded in real data and available 24/7.

---

## 🛠️ Tech Stack
* **Language:** Python
* **LLM & Serving:** Google Gemma 2, Ollama
* **RAG Framework:** LangChain
* **Vector Database:** ChromaDB
* **Frontend / UI:** Streamlit

---

## ⚙️ How It Works
1. **Document Ingestion:** Loads and splits institutional documents into manageable text chunks.
2. **Embedding & Indexing:** Converts chunks into vector embeddings and stores them in **ChromaDB**.
3. **Retrieval:** Matches a user's question against the vector database to pull the most relevant context.
4. **Generation:** Feeds the retrieved context and user query into **Google Gemma 2 (via Ollama)** through **LangChain** to produce a grounded, concise response.
5. **Testing & Validation:** Tested prompts and edge cases to verify response accuracy, reduce off-topic/hallucinated answers, and refine retrieval quality.

---

## 💻 How to Run Locally

```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/EduQuery-AI.git
cd EduQuery-AI

# 2. Install dependencies
pip install -r requirements.txt

# 3. Make sure Ollama is running with Gemma 2 pulled
ollama run gemma2

# 4. Run the Streamlit app
streamlit run app.py
