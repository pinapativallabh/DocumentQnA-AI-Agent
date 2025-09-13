# DocQA Agent (Assessment Prototype)

## Goal
Prototype for enterprise-ready Document Q&A Agent:
- Ingest multiple PDFs
- Extract structured text (titles, sections, tables, references)
- Index with FAISS
- Query via local LLM (Flan-T5)
- API (FastAPI) + Demo UI (Streamlit)

## Setup
```bash
python -m venv venv
source venv/bin/activate   # or venv\Scripts\activate on Windows
pip install -r requirements.txt

