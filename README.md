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

