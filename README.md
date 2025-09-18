# Gen-Ai-exchange-Hackathon
AI-powered tool that simplifies complex Indian legal documents into clear, plain-language guidance with clause-wise explanations and interactive Q&amp;A.
 # PlainLaw-AI

> **Demystifying legal documents with Generative AI**  
> An open-source tool that converts complex Indian legal agreements into clear, everyday language and answers clause-specific questions—securely and confidentially.

---

## 🌟 Why PlainLaw-AI?
Legal documents—rental agreements, loan contracts, business MoUs—are filled with dense jargon.  
Many students, entrepreneurs and everyday citizens sign these without fully understanding their rights and obligations.

**PlainLaw-AI** removes this barrier by using **Google Cloud’s Generative AI** to simplify and explain legal text in plain speech, empowering users to make informed decisions without fear of hidden clauses.

---

## ✨ Unique Selling Proposition (USP)
- **Clause-wise Simplification:** Every clause is rewritten in clear, concise language while preserving legal intent.  
- **Interactive Q&A:** Chat with the AI to clarify specific terms or scenarios.  
- **Multilingual Support:** Explanations in major Indian languages for wider accessibility.  
- **Privacy First:** All processing happens securely on Google Cloud—your documents remain confidential.

---

## 🔑 Key Features
- **Upload & Parse:** Drag-and-drop PDFs or DOCX files; the backend automatically segments legal clauses.  
- **Generative Summaries:** Bullet-point highlights of key rights, obligations and potential risks.  
- **Contextual Glossary:** One-click definitions of common legal terms.  
- **Risk Indicators:** Flags clauses that may require professional legal review.

---

## 🛠 Tech Stack
| Layer | Technology |
|------|-----------|
| Generative AI | **Google Cloud Vertex AI** (LLM fine-tuning & prompt engineering) |
| Backend | **FastAPI (Python)** + **Cloud Functions / Cloud Run** |
| Frontend | **React + Tailwind CSS** |
| Storage | **Cloud Firestore / Cloud Storage** |
| Parsing | **Python-docx**, **PDFplumber**, custom NLP pipeline |

---

## 💡 Inspiration
Legal literacy in India remains low and professional consultation is often expensive.  
**PlainLaw-AI** aims to democratize access to legal understanding—helping students, renters, small businesses and citizens confidently read and act on contracts.

---

## 🚀 Quick Start
```bash
# 1️⃣ Clone the repository
git clone https://github.com/<your-username>/plainlaw-ai.git
cd plainlaw-ai

# 2️⃣ Install dependencies
pip install -r requirements.txt

# 3️⃣ Set Google Cloud credentials
export GOOGLE_APPLICATION_CREDENTIALS="path/to/service-account.json"

# 4️⃣ Run the development server
uvicorn app.main:app --reload
