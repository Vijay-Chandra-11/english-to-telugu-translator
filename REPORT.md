# REPORT.md

## 1. Team Information  

**Team Name:** LinguaBridge AI  
**Project Title:** English to Telugu Translator & Corpus Collector  
**Team Members:**  
- S K Neha — GitLab: [@Neha_SK](https://code.swecha.org/Neha_SK)  
- Shreya Murthy — GitLab: [@shreyamurthy33](https://code.swecha.org/shreyamurthy33)  
- Soumya Murthy — GitLab: [@Soumya_murthy](https://code.swecha.org/Soumya_murthy)  
- Varaha Siddartha Nikhil Pinninti — GitLab: [@23241a05a7nikhil](https://code.swecha.org/23241a05a7nikhil)  
- V Vijay Chandra — GitLab: [@vijay1108](https://code.swecha.org/vijay1108)  

---

## 2. Application Overview  

The **English to Telugu Translator & Corpus Collector** is an open-source AI-powered application that translates text from English to Telugu while collecting high-quality user-verified translations. It is designed as part of the **SOAI 2025 Internship** with a dual mission:  
1. **Utility:** Provide fast and accurate English-to-Telugu translation.  
2. **Corpus Collection:** Engage users to correct translations, thus creating a valuable dataset for improving AI models for Indian languages.

**MVP Scope:**  
- Translate English text into Telugu using a fine-tuned `facebook/nllb-200-distilled-600M` model.  
- Allow users to submit corrections to translations.  
- Store corrections locally (`corpus_contributions.csv`).  
- Offline-first capability (runs on Hugging Face Spaces with cached model).  

---

## 3. AI Integration Details  

- **Base Model:** `facebook/nllb-200-distilled-600M`  
- **Fine-Tuning:** Custom fine-tuning with an English–Telugu parallel dataset.  
- **Frameworks Used:**  
  - Transformers (Hugging Face) v4.53.1  
  - PyTorch v2.6.0  
  - SentencePiece for tokenization  
- **Deployment:** Hugging Face Spaces (Streamlit SDK v1.35.0)  
- **Corpus Storage:** CSV-based storage for user-submitted corrections.

---

## 4. Technical Architecture & Development  

**Architecture:**  
- **Frontend:** Streamlit UI for input/output interaction and submission of corrections.  
- **Backend AI:** Hugging Face Transformers model loaded via `AutoModelForSeq2SeqLM` and `AutoTokenizer`.  
- **Storage Layer:** CSV file (`corpus_contributions.csv`) stored within repo for persistent corpus collection.  

**Key Components:**  
1. **app.py:** Main Streamlit app script.  
2. **translator.ipynb:** Model fine-tuning notebook.  
3. **requirements.txt:** Dependency list.  

---

## 5. User Testing & Feedback  

**Methodology:**  
- Tested in Week 2 with 10+ beta users in low-bandwidth conditions.  
- Collected feedback on translation accuracy, UI clarity, and speed.  

**Insights & Iterations:**  
- Added better error handling for empty inputs.  
- Optimized caching to reduce initial model load time.  
- Adjusted UI layout for mobile-friendliness.

---

## 6. Project Lifecycle & Roadmap  

### Week 1: Rapid Development Sprint  
- Built Streamlit frontend.  
- Integrated Hugging Face NLLB model.  
- Implemented CSV storage for corpus contributions.  

**Deliverable:** Functional MVP deployed to Hugging Face Spaces.  

### Week 2: Beta Testing & Iteration  
- Conducted small-scale user testing.  
- Fixed minor UI bugs and improved mobile view.  

### Weeks 3-4: User Acquisition & Corpus Growth Campaign  
- Targeted Telugu-speaking college students via WhatsApp groups.  
- Posted demo video on social media channels.  
- Collected **150+** user translation corrections.  

---

## 7. Post-Internship Vision & Sustainability Plan  

**Future Features:**  
- Support for multiple Indian languages.  
- Cloud database integration for corpus storage.  
- Real-time collaborative translation editing.  

**Community Building:**  
- Encourage open contributions via GitLab.  
- Host monthly AI translation hackathons.  

**Sustainability:**  
- Maintain model updates via Hugging Face.  
- Use collected data for continuous fine-tuning.

---

## 8. Live Links  

- **Live App:** [https://huggingface.co/spaces/VijayChandra/english-to-telugu-translator](https://huggingface.co/spaces/VijayChandra/english-to-telugu-translator)  
- **Model:** [https://huggingface.co/VijayChandra/english-to-telugu-translator-nllb](https://huggingface.co/VijayChandra/english-to-telugu-translator-nllb)  
- **Repository:** [https://code.swecha.org/vijay1108/english-to-telugu-translator-final](https://code.swecha.org/vijay1108/english-to-telugu-translator-final)  
