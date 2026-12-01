## Stuart Clark — AI Engineer, evaluation and reliability

**I build language-model systems for regulated, high-stakes services, where tested code carries the risk and a person approves the output.**

- Master of Science in Computer Science with Artificial Intelligence, First Class — Northumbria University (2026)
- 18 years in health and safety and public health: incident investigation, risk control, regulated settings (NEBOSH National Diploma, Chartered Institute of Environmental Health member)
- Core stack: Python · FastAPI · LangGraph · LangSmith · PostgreSQL · Pydantic · Gemini · Hugging Face Transformers · SHAP · Docker

---

### Projects

| Project | What it shows | Stack | Status |
| :--- | :--- | :--- | :--- |
| **[Apprenticeship Navigator](https://github.com/stuartclark-ml/apprentice-triage-app)** | A language model inside a public-facing service without letting it carry the risk. Postcode removed before the model, database or logs see it; the model receives six allow-listed facts; a careers adviser approves or rejects its text; a paused run survives a restart. 73 unit tests and a written [decision record](https://github.com/stuartclark-ml/apprentice-triage-app/blob/main/docs/DECISIONS.md). | LangGraph, PostgreSQL checkpointer, FastAPI, Gemini, LangSmith | Released November 2026 · [Video](https://youtu.be/zuvmYRW1N7s) |
| **[Care Home Incident Triage](https://github.com/stuartclark-ml/rag-triage-api)** | Severity classification of care home incidents with a fine-tuned BERT model, plus retrieval over RIDDOR 2013 and HSG220 guidance, with human review. | FastAPI, ChromaDB, Hugging Face, Gemini, Amazon Web Services | Evaluation in progress: 50 labelled cases, report due December 2026 · [Video](https://youtu.be/ixgaJu1ssU4) |
| **[Document Intelligence Pipeline](https://github.com/stuartclark-ml/ohs-document-parser)** | Extraction from unstructured compliance certificates (PDF and image) into validated records. | FastAPI, Gemini, PyMuPDF, Pydantic | [Live](https://comfortable-achievement-production.up.railway.app/) |

### Research

**Predicting Workplace Incident Severity Using BERT-Based Natural Language Processing** — master's dissertation. Severity classification of safety narratives, with SHAP explanations that exposed hidden model biases. Model: [Hugging Face: ohs-severity-classifier](https://huggingface.co/stuSterfc/ohs-severity-classifier)

---

[Portfolio](https://stuart-clark-portfolio.vercel.app) · [LinkedIn](https://linkedin.com/in/stuart-clark-161340164)

*Open to remote AI engineering roles in evaluation and reliability, in regulated and public services.*
