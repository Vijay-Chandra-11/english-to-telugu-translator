---
title: English to Telugu Translator
emoji: '🚀'
colorFrom: blue
colorTo: green
sdk: streamlit
sdk_version: "1.35.0"
app_file: app.py
pinned: false
---

# English to Telugu Translator & Corpus Collector

![SOAI 2025 Banner](https://img.shields.io/badge/SOAI%202025-Internship%20Project-blue)
![Language](https://img.shields.io/badge/Language-Python-blue)
![Framework](https://img.shields.io/badge/Framework-Streamlit-ff4b4b)
![Model](https://img.shields.io/badge/Model-NLLB--200-lightgrey)

This project is an AI-powered translation tool built for the **SOAI 2025 Internship Program**. It serves a dual purpose:

1.  **Utility:** It provides a simple and effective way to translate text from English to Telugu using a fine-tuned open-source AI model.
2.  **Corpus Collection:** Its primary mission is to act as a "Corpus Collection Engine." By allowing users to submit corrections to the AI's translations, the application gathers high-quality, human-verified data (parallel corpora) which is essential for training more accurate and culturally nuanced AI models in the future.

---

## Live Application & Model

-   **Live App:** [https://huggingface.co/spaces/VijayChandra/english-to-telugu-translator](https://huggingface.co/spaces/VijayChandra/english-to-telugu-translator)
-   **AI Model:** The fine-tuned model is hosted on the Hugging Face Hub here: [VijayChandra/english-to-telugu-translator-nllb](https://huggingface.co/VijayChandra/english-to-telugu-translator-nllb)

---

## Features

-   **AI-Powered Translation:** Utilizes a fine-tuned `facebook/nllb-200-distilled-600M` model hosted on the Hugging Face Hub.
-   **Interactive UI:** A clean and user-friendly web interface built with Streamlit.
-   **Corpus Contribution:** Users can easily submit their own, improved translations.
-   **Data Persistence:** All user contributions are saved to a CSV file (`corpus_contributions.csv`).

---

## How to Run Locally

The application is designed to be simple to run. It automatically downloads the required AI model from the Hugging Face Hub on the first run.

1.  **Clone the repository:**
    ```bash
    git clone <your-repo-url>
    cd <your-repo-folder>
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows, use `.venv\Scripts\activate`
    ```

3.  **Install the required libraries:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Run the application:**
    ```bash
    streamlit run app.py
    ```
    The first time you run it, it will take a few minutes to download the model files. Subsequent runs will be much faster.

---

## For Developers: Training the Model

The training code and initial dataset are included in this repository for reproducibility.

-   **Training Notebook:** `translato.ipynb`
-   **Dataset:** `en_te_data.txt`

To retrain the model, open and run the cells in the `translato.ipynb` notebook.

---

## Contribution

The core of this project is community contribution. Every time a user submits a correction, they are helping to build a more robust and accurate open-source AI for Indian languages. Thank you for contributing!