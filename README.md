# 🎬 Auto Subtitled Video Generator

A Streamlit web application that automatically generates subtitles for videos using OpenAI Whisper speech recognition and FFmpeg.

---

## ✨ Features

* Upload video files and generate subtitles automatically
* Supports:

  * Transcribe mode (original language)
  * Translate mode (translate subtitles to English)
* Download subtitles as:

  * `.srt`
  * `.vtt`
  * `.txt`
* Generate final video with burned-in subtitles
* Supports multiple Whisper models:

  * tiny
  * base
  * small
  * medium
  * large

---

## 🗂️ Project Structure

```text id="2n0qee"
Auto-Subtitled-Video-Generator-master/
│
├── Upload_Video.py
├── utils.py
├── cli.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
│
├── pages/
│   ├── __init__.py
│   ├── Upload_Video.py
│   │
│   ├── local/
│   │   └── output/
│   │       └── .gitkeep
│   │
│   ├── local_audio/
│   │   └── output/
│   │       └── .gitkeep
│   │
│   └── local_transcript/
│       └── output/
│           └── .gitkeep
│
├── local_youtube/
│   └── output/
│       └── .gitkeep
│
└── venv/   (ignored by git)
```

---

## 🛠️ Tech Stack

| Tool           | Purpose                    |
| -------------- | -------------------------- |
| Streamlit      | Web application frontend   |
| OpenAI Whisper | AI speech recognition      |
| FFmpeg         | Audio and video processing |
| Python         | Core programming language  |
| MoviePy        | Video editing              |
| NumPy          | Numerical operations       |

---

## ⚙️ Setup & Installation

### 1. Clone Repository

```bash
git clone https://github.com/rohanht-dev/automated-video-subtitle-generator.git
cd automated-video-subtitle-generator
```

### 2. Create Virtual Environment

```powershell
python -m venv venv
```

### 3. Activate Virtual Environment

```powershell
venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
streamlit run Upload_Video.py
```

Open browser:

```text id="8h3o8q"
http://localhost:8501
```

---

## 📋 How to Use

1. Run the Streamlit application
2. Select Whisper model size
3. Upload video file
4. Choose:

   * Transcribe
   * Translate
5. Generate subtitles
6. Download subtitle files or final video

---

## 📦 Requirements

* Python 3.8+
* FFmpeg installed on system
* Internet connection for Whisper model download
* GPU recommended for larger models

---

## 🔄 Workflow

```text id="m1nttr"
Video Upload
      ↓
Audio Extraction using FFmpeg
      ↓
Speech Recognition using Whisper
      ↓
Subtitle Generation
      ↓
Export as SRT / VTT / TXT / Final Video
```

---

## ⚠️ Important Notes

* `venv/` is ignored using `.gitignore`
* Runtime generated files are excluded from GitHub
* `.gitkeep` files preserve empty folders in Git

---

## 🚀 Future Improvements

* YouTube URL subtitle generation
* Multi-language subtitle export
* Subtitle editor inside UI
* Cloud deployment
* Faster GPU inference

---

## 🙏 Credits

Inspired by open-source subtitle generation projects using OpenAI Whisper and Streamlit.

Developed and maintained by:
[rohanht-dev](https://github.com/rohanht-dev)
