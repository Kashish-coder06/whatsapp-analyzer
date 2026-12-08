# WhatsApp Chat Analyzer

A Python application for exploring exported WhatsApp chat text through a Streamlit interface. The repository also includes a command-line script, dependency list, sample chat files, and project-flow/architecture documents.

**Live demo:** [whatsapp-analyzerapp.streamlit.app](https://whatsapp-analyzerapp.streamlit.app/)

## Problem

Exported conversations are plain text and can be difficult to explore for patterns. This project provides an application for loading an exported chat and examining its contents in a more visual format.

## Features

- Streamlit-based web interface with WhatsApp-inspired styling.
- Works with exported WhatsApp chat text files.
- Includes a CLI script (`cli.py`) alongside the web app (`app.py`).
- Sample chat text files and architecture/app-flow documents are included in the repository.

Feature behavior depends on the implementation and supported export format; test with a non-sensitive sample before using personal data.

## Technology

- Python
- Streamlit
- Pandas
- Plotly
- WordCloud
- Matplotlib
- emoji and regex

Dependencies and minimum versions are listed in [`requirements.txt`](requirements.txt).

## Run locally

1. Clone the repository and open its directory:

   ```bash
   git clone https://github.com/Kashish-coder06/whatsapp-analyzer.git
   cd whatsapp-analyzer
   ```

2. Create and activate a virtual environment:

   **Windows (PowerShell):**

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS/Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies and start the Streamlit app:

   ```bash
   python -m pip install -r requirements.txt
   streamlit run app.py
   ```

4. Open the local URL printed by Streamlit in your browser and use an exported chat text file supported by the app.

## Privacy note

Chat exports can contain private conversations and personal information. Prefer running the application locally with data you are authorized to process. Do not upload private conversations to the public demo or commit real chat exports to this repository. The public demo's data handling and retention are not verified here.

## Repository contents

- `app.py` — Streamlit application.
- `cli.py` — command-line script.
- `requirements.txt` — Python dependencies.
- `sample_chat_android.txt`, `sample_chat_ios.txt` — sample chat text files.
- `App Flow WhatsApp Chat Analyzer.docx`, `Architecture WhatsApp Chat Analyzer.docx` — project documentation.
- `whatsapp_chat_analyzer_deploy.zip` — deployment archive.

## Future improvements

- Document the supported export formats and CLI options.
- Add tests for parsing representative Android and iOS exports.
- Add screenshots and a short demo walkthrough.
- Document data handling for the hosted demo.

## Author

[Kashish Kumari](https://github.com/Kashish-coder06)
