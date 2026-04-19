# 🎙️ Arabic Audio Dataset Pipeline

> **Fully Free · Runs on Google Colab · No API Keys Required · GPU Accelerated**

---

## 📖 Description

**Arabic Audio Dataset Pipeline** is an end-to-end, automated pipeline that turns any **YouTube playlist** into a clean, structured **Arabic speech dataset** — ready for ASR, TTS, or any NLP training task.

Building high-quality Arabic speech datasets is hard: there's no free off-the-shelf tool that handles downloading, transcription, smart chunking, quality filtering, and export all in one place. This pipeline solves exactly that.

You give it a YouTube playlist URL. It gives you back thousands of labeled audio chunks with Arabic transcripts, stats, and a HuggingFace-compatible export — all for free.

---

## 📚 Table of Contents

- [Description](#-description)
- [Installation / Setup](#-installation--setup)
- [Usage](#-usage)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Output Structure](#-output-structure)
- [Contact / Author](#-contact--author)

---

## ⚙️ Installation / Setup

This project runs entirely inside **Google Colab** — no local setup needed!

### 1. Open the notebook in Google Colab

Upload `arabic_audio_dataset_pipeline.ipynb` to [colab.research.google.com](https://colab.research.google.com) or open it directly from GitHub.

### 2. Enable GPU for faster transcription

```
Runtime → Change runtime type → T4 GPU → Save
```

### 3. Install dependencies (Cell 1)

Run the first code cell — it handles everything automatically:

```bash
pip install yt-dlp
pip install openai-whisper
pip install datasets
pip install soundfile
pip install librosa
pip install tqdm
```

> ✅ `ffmpeg` is pre-installed on Google Colab — no extra step needed.

### 4. Configure your pipeline (Cell 2)

Edit the configuration cell with your playlist URL and preferences:

```python
PLAYLIST_URL  = "https://www.youtube.com/playlist?list=YOUR_PLAYLIST_ID"
WHISPER_MODEL = "large-v3"   # or "medium", "small"
MIN_CHUNK_DURATION = 2.0     # seconds
MAX_CHUNK_DURATION = 20.0    # seconds
```

Then just **Run All** and let it go! ☕


```python
# Load from local folder (HuggingFace AudioFolder format)
from datasets import load_dataset

dataset = load_dataset("audiofolder", data_dir="./arabic_speech_dataset")
print(dataset)
```

```python
# Or load directly from HuggingFace Hub (if pushed)
from datasets import load_dataset

ds = load_dataset("your-username/Arabic-speech-dataset", token="hf_YOUR_TOKEN")
```

```python
# Or load with pandas
import pandas as pd

df = pd.read_csv("./arabic_speech_dataset/metadata.csv")
print(df.head())
```

---

## ✨ Features

- 📥 **Bulk YouTube Downloading** — Downloads entire playlists automatically using `yt-dlp`
- 🔊 **Clean Audio Extraction** — Converts to 16kHz mono WAV (ASR/TTS standard) via FFmpeg
- 🤖 **State-of-the-art Transcription** — Uses OpenAI Whisper `large-v3` locally, completely free
- ✂️ **Smart Chunking** — Merges short Whisper segments into natural chunks (configurable min/max duration)
- 🧹 **Quality Filtering** — Skips noise, silence, and low-word-count chunks automatically
- 🔁 **Duplicate Re-transcription** — Detects and re-transcribes duplicate segments for better quality
- 💾 **Multiple Export Formats** — Outputs `metadata.csv`, `dataset.json`, `dataset_stats.json`, and `README.md`
- 🤗 **HuggingFace Hub Integration** — Push your dataset to the Hub with one cell
- 📊 **Built-in Visualization** — Auto-generates duration distribution, word count, and per-video stats charts
- 🎧 **In-Notebook Audio Preview** — Listen to random chunks directly inside Colab
- ☁️ **Google Drive Support** — Optional auto-save to your Drive

---

## 🛠️ Tech Stack

| Category | Tool / Library |
|----------|---------------|
| **Language** | Python 3.10+ |
| **Audio Download** | `yt-dlp` |
| **Speech Recognition** | `openai-whisper` (large-v3) |
| **Audio Processing** | `librosa`, `soundfile`, `ffmpeg` |
| **Data Handling** | `pandas`, `numpy` |
| **ML Framework** | `torch` (PyTorch) |
| **Dataset Format** | `datasets` (HuggingFace) |
| **Visualization** | `matplotlib` |
| **Progress Tracking** | `tqdm` |
| **Runtime** | Google Colab (T4 GPU) |

---

## 📁 Output Structure

```
arabic_speech_dataset/
├── metadata.csv             # HuggingFace AudioFolder compatible
├── metadata_updated.csv     # After duplicate re-transcription
├── dataset.json             # Full metadata for all chunks
├── dataset_stats.json       # Aggregate statistics
├── dataset_stats.png        # Visual statistics chart
├── README.md                # Auto-generated dataset card
└── audio/
    ├── chunk_00001_<video_id>_<timestamp>.wav
    ├── chunk_00002_<video_id>_<timestamp>.wav
    └── ...
```

**`metadata.csv` columns:**

| Column | Description |
|--------|-------------|
| `file_name` | WAV chunk filename |
| `transcription` | Arabic text transcript |
| `duration` | Chunk duration in seconds |
| `word_count` | Number of words in transcript |
| `source_video_id` | YouTube video ID |
| `source_video_title` | YouTube video title |
| `start_time` / `end_time` | Timestamps in original audio |

---

## 👤 Contact / Author

Made with ❤️ by **Anas**

| Platform | Link |
|----------|------|
| 🤗 HuggingFace | [anas187](https://huggingface.co/anas187) |
| 🐙 GitHub | *(https://github.com/anasemadsayed)* |
| 💼 LinkedIn | *(https://www.linkedin.com/in/anas-emad-mousa/)* |
| 📧 Email | *(anasemadsayed@gmail.com)* |

---

> 💡 **Tip:** For best Arabic transcription quality, always use `large-v3` on a T4 GPU. For faster prototyping, `medium` is a great balance of speed and accuracy.

> ⭐ If this project helped you, consider starring it on GitHub!
