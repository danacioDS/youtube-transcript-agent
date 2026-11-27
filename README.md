# 🎬 YouTube Transcript Agent

**An AI-powered application to extract YouTube video transcripts and generate downloadable documents.**

YouTube Transcript Agent is a Python application that automates the extraction of YouTube video transcripts and converts them into structured documents in TXT and Microsoft Word formats.

The project combines Python, Streamlit, and YouTube Transcript API to provide a simple and accessible interface for processing video transcripts.

https://danaciods-youtube-transcript-agent-app-432x42.streamlit.app/

## 🚀 Features

- **YouTube Transcript Extraction:** Extract transcripts directly from YouTube videos using their URLs.
- **Streamlit Web Interface:** User-friendly interface accessible through a web browser.
- **Automatic Video Identification:** Extract YouTube video IDs from standard URLs, Shorts, and embedded links.
- **Word Document Generation:** Export transcripts into professionally formatted `.docx` files.
- **TXT Export:** Generate plain-text transcript files.
- **Batch Processing:** Process multiple videos using a JSON configuration file.
- **Automated File Organization:** Store generated documents in dedicated output directories.
- **Error Handling:** Track unsuccessful transcript extraction attempts.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Web application interface |
| youtube-transcript-api | YouTube transcript extraction |
| python-docx | Microsoft Word document generation |
| python-dotenv | Environment variable management |
| JSON | Video configuration |

## 📁 Project Structure

```text
youtube-transcript-agent/
│
├── agent/
│   ├── __init__.py
│   ├── document.py
│   ├── main.py
│   └── transcript.py
│
├── config/
│   └── videos.json
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/danacioDS/youtube-transcript-agent.git

cd youtube-transcript-agent
```

### 2. Create a virtual environment

**Linux / macOS / WSL**

```bash
python3 -m venv .venv

source .venv/bin/activate
```

**Windows PowerShell**

```powershell
python -m venv .venv

.venv\Scripts\Activate.ps1
```

### 3. Upgrade pip

```bash
python -m pip install --upgrade pip
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

Alternatively, install the main dependencies manually:

```bash
pip install streamlit youtube-transcript-api python-docx python-dotenv
```

## ▶️ Run the Application Locally

Start the Streamlit application:

```bash
streamlit run app.py
```

Streamlit will start a local web server.

Open your browser at:

```text
http://localhost:8501
```

## ☁️ Deploy on Streamlit Community Cloud

You can deploy the application directly from GitHub using Streamlit Community Cloud.

### Deployment Steps

1. Push your project to GitHub.
2. Visit [Streamlit Community Cloud](https://share.streamlit.io/).
3. Sign in using your GitHub account.
4. Select **Create app**.
5. Choose the repository:

   `danacioDS/youtube-transcript-agent`

6. Select the branch:

   `main`

7. Set the main file path:

   `app.py`

8. Click **Deploy**.

Streamlit will install the dependencies listed in `requirements.txt` and launch the application.

**Important:** The application must use cloud-compatible file paths. Avoid hardcoded paths that reference your local computer.

## 📦 Requirements

Your `requirements.txt` should include:

```text
streamlit
youtube-transcript-api
python-docx
python-dotenv
```

## 🧪 Batch Processing

The project also supports processing multiple videos through a JSON configuration file.

Example `config/videos.json`:

```json
[
    {
        "titulo": "Example Video",
        "archivo": "example_video",
        "url": "https://www.youtube.com/watch?v=VIDEO_ID"
    }
]
```

Run the batch-processing module:

```bash
python -m agent.main
```

Generated documents and execution logs are stored in the configured output directories.

## 📄 Output Formats

The application supports:

- `.docx` — formatted Microsoft Word documents.
- `.txt` — plain-text transcripts.

Word documents include the video title, video ID, transcript language, formatted paragraphs, and character count.

## ⚠️ Limitations

- Transcript availability depends on the video and YouTube's caption settings.
- Not every YouTube video provides accessible transcripts.
- YouTube may restrict automated requests from certain hosting environments.
- Streamlit Community Cloud may experience inactivity-related sleeping and application restarts.
- Generated files should be downloaded if they need to be retained permanently.

## 🔮 Future Improvements

- AI-powered transcript summarization.
- Automatic key-point extraction.
- Multilingual transcript processing.
- Transcript translation.
- Batch processing through the web interface.
- Integration with Large Language Models (LLMs).
- Agentic workflows for video content analysis.

## 👨‍💻 Author

**Daniel Canedo Donoso**

Python Developer | AI Applications | Agentic Systems | Data Analytics

- GitHub: [@danacioDS](https://github.com/danacioDS)

---

*Built with Python and Streamlit.*
