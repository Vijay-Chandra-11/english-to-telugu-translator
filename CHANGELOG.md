# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-08-10

This is the initial release of the **English to Telugu Translator & Corpus Collector**, representing the functional MVP developed during the SOAI 2025 Internship.

### Week 3 (August 3rd - August 10th, 2025) - Application Development & Deployment

This week focused on building the user-facing application, integrating the AI model, and overcoming significant deployment challenges to deliver a live, functional product.

#### Added

* **Streamlit Application:** Built the complete user-facing web application (`app.py`) with a clean and intuitive interface for translation and feedback.
* **Corpus Collection Feature:** Implemented the core functionality for users to submit corrections to AI translations, saving the contributions to a `corpus_contributions.csv` file.
* **Deployment Configuration:** Set up the project for deployment on Hugging Face Spaces, including pinned library versions in `requirements.txt` and Streamlit configuration files (`.streamlit/config.toml`).
* **Compliance Files:** Added `pyproject.toml` and `uv.lock` to meet project compliance standards.

#### Changed

* **Model Hosting:** Moved the large, fine-tuned model from the Git repository to the Hugging Face Hub (`VijayChandra/english-to-telugu-translator-nllb`) to solve Git push failures and improve repository management.
* **License:** Updated the project license from MIT to **AGPL-3.0** to meet compliance requirements.

#### Fixed

* Resolved multiple complex deployment issues, including Git LFS failures, Hugging Face Spaces build timeouts, and library versioning conflicts (`ImportError`).
* Corrected Hugging Face Spaces configuration errors related to `README.md` metadata and permissions.
* Fixed a critical bug in `app.py` related to loading a model from a subfolder on the Hugging Face Hub.

### Week 2 (July 27th - August 2nd, 2025) - Core Model Development

This week was dedicated to the core AI task: preparing the data and fine-tuning the translation model.

#### Added

* **Model Training Notebook:** Developed the `translator.ipynb` Jupyter Notebook to handle the end-to-end fine-tuning process.
* **Data Processing:** Created scripts to convert the `en_te_data.txt` file into the required `.jsonl` format for training.
* **Model Fine-Tuning:** Successfully fine-tuned the `facebook/nllb-200-distilled-600M` model on the custom English-Telugu dataset, creating the specialized AI engine for the application.

### Week 1 (July 20th - July 26th, 2025) - Ideation & Project Scaffolding

The first week focused on team formation, project planning, and establishing the foundational structure and strategy.

#### Added

* **Initial Project Setup:** Created the GitLab repository and the complete project structure with all required documentation placeholders (`README.md`, `LICENSE`, `CONTRIBUTING.md`, etc.).
* **User Acquisition Strategy:** Drafted the initial plan for user acquisition and growth, detailed in `USER_ACQUISITION.md`.

#### Changed

* **Project Strategy:** Pivoted the core application idea from a simple one-way translator to a "Corpus Collection Engine" to better align with the project's primary mission of collecting high-quality data.