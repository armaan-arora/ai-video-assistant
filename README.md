# 🎥 AI Video Assistant

> Transform any meeting, lecture, podcast, or YouTube video into searchable knowledge using AI.

An intelligent meeting assistant that transcribes audio/video, generates structured summaries, extracts action items, identifies key decisions, and lets you chat with your meeting using Retrieval-Augmented Generation (RAG).

---

## ✨ Features

- 🎬 Supports **YouTube URLs**, audio, and video files
- 🎙️ **English Transcription** using local Whisper AI
- 🇮🇳 **Hindi & Hinglish Transcription** using Sarvam AI
- 📝 AI-generated meeting summaries
- ✅ Extracts action items with owners & deadlines
- 🤝 Identifies key decisions
- ❓ Detects open questions and follow-ups
- 💬 Chat with your meeting using **RAG + ChromaDB**
- 📄 Export reports as **PDF** or **TXT**

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python |
| UI | Streamlit |
| Transcription | OpenAI Whisper |
| Hindi Speech | Sarvam AI |
| LLM | Mistral AI |
| Framework | LangChain LCEL |
| Vector Database | ChromaDB |
| Embeddings | HuggingFace Embeddings |

---

## 📂 Project Structure

```text
AI-Video-Assistant/
│
├── core/
├── utils/
├── app.py
├── main.py
├── test.py
├── Requirements.txt
└── .gitignore
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/your-username/AI-Video-Assistant.git
cd AI-Video-Assistant
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r Requirements.txt
```

---

## ▶️ Run the Project

```bash
streamlit run app.py
```

or

```bash
python main.py
```

---

## 💡 How It Works

1. Upload an audio/video file or paste a YouTube URL.
2. Choose the transcription language.
3. Generate the transcript.
4. Receive:
   - Meeting Summary
   - Action Items
   - Key Decisions
   - Open Questions
5. Ask questions about the meeting using the AI chat interface.
6. Export the report as PDF or TXT.

---

## 🎯 Use Cases

- Team Meetings
- Client Calls
- Online Lectures
- Podcasts
- Webinars
- Interview Analysis
- Project Discussions

---

## 🔮 Future Improvements

- Speaker Diarization
- Multi-language Support
- Timeline-based Navigation
- Meeting Analytics Dashboard
- Cloud Storage Integration

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!
