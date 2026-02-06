# 📘 Research Paper Summarization Tool

A scalable, section-aware academic paper summarization system designed for long research documents (30–50 pages). The tool supports arXiv, IEEE, and ACM papers, applies **ScaleDown compression**, and generates **multi-level summaries** with technical accuracy. It also extracts figures, reconstructs methodology, suggests related work, and generates literature reviews.

---

## 🚀 Key Features

### 📥 Input

* Upload PDF papers
* Summarize from arXiv / IEEE / ACM URLs
* Batch processing (20+ papers)

---

### 🧠 Section-Aware Parsing

Automatically detects:

* Abstract
* Introduction
* Related Work
* Methodology
* Experiments
* Results
* Discussion
* Conclusion
* References

---

### ⚡ ScaleDown Compression

Optimized for long papers.

**Benefits:**

* 4× faster processing
* ~75% token reduction
* Preserves formulas, metrics, and methods
* Enables large batch comparisons

Method:

* Section-weighted sentence ranking
* TF-IDF + keyword scoring
* Citation & formula awareness

---

### 📝 Multi-Level Summaries

| Mode      | Output Style              |
| --------- | ------------------------- |
| ELI5      | Simple, beginner-friendly |
| Technical | Methods + metrics focused |
| Expert    | Deep technical analysis   |

---

### 📊 Extraction Modules

* Key figure & table detection
* Caption analysis
* Important metric highlighting
* Methodology pipeline reconstruction

---

### 🔗 Related Work Suggestions

* Semantic similarity search
* Embedding-based matching
* Complementary & contrasting paper suggestions

---

### 📚 Literature Review Generator

Across multiple papers:

* Method comparison table
* Dataset & metric comparison
* Trend analysis
* Research gap detection
* Auto-generated review text

---

### 📈 Evaluation Dashboard

Summary quality comparison using:

* ROUGE-1
* ROUGE-2
* ROUGE-L
* Compression ratio
* Processing time

---

## 🏗 Architecture

```
PDF / URL Input
   ↓
Document Fetcher
   ↓
Scientific PDF Parser
   ↓
Section Segmenter
   ↓
ScaleDown Compressor
   ↓
Summarization Model
   ↓
Multi-Level Generator
   ↓
Figure + Method Extractor
   ↓
Related Work Engine
   ↓
Literature Review Builder
```

---

## 🧰 Tech Stack

**Backend**

* FastAPI
* Python
* Transformers (LongT5 / LED / Pegasus-arXiv)
* PyMuPDF / GROBID
* FAISS vector search
* Celery + Redis

**Frontend**

* React / Next.js
* Summary dashboard UI
* Comparison charts

**ML/NLP**

* Scientific summarization models
* SciBERT embeddings
* ROUGE scoring

---

## 📦 Installation

```bash
git clone https://github.com/yourusername/research-summarizer.git
cd research-summarizer
pip install -r requirements.txt
```

---

## ▶️ Run Backend

```bash
uvicorn app.main:app --reload
```

---

## 🌐 Run Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## 🔌 API Endpoints

```
POST /summarize
POST /batch_summarize
POST /literature_review
GET  /metrics/{job_id}
```

---

## 🧪 Model Fine-Tuning

Datasets used:

* arXiv summarization
* PubMed
* SciTLDR
* S2ORC

Train:

```bash
python train_scientific_summarizer.py
```

---

## 📊 Performance Targets

| Metric                | Target     |
| --------------------- | ---------- |
| 40-page paper runtime | < 2 min    |
| Token reduction       | 70–80%     |
| ROUGE-L               | > 0.40     |
| Batch capacity        | 20+ papers |

---

## 🛣 Roadmap

* Citation network graphs
* Contradiction detection
* Meta-analysis generator
* Slide/poster auto creation

---

## 🤝 Contributing

Pull requests welcome. Please open an issue first for major changes.

---

## 📄 License

MIT License

---

## ⭐ Acknowledgment

Built using open scientific NLP datasets and transformer models from the research community.

---
