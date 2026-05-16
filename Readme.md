# 🎧 VibeTunes — Mood-Based Music Recommender

> A Streamlit web app that recommends songs based on your **mood** and **preferred language** — supports Hindi, Punjabi, English, and Indie tracks. Type how you feel in Hinglish or just pick from a list.

---

## ✨ About

VibeTunes is a **mood-aware music recommender** built with Streamlit. It does two things differently from typical recommender demos:

1. **Bilingual mood detection** — type "I'm feeling mast" or "mood off hai" and it understands.
2. **Multi-language song catalog** — 60+ curated tracks across Hindi (Bollywood), Punjabi/DHH, English, and Indie.

Built as a self-driven project to practice **Streamlit, text processing, and building interactive Python apps**.

## 🎯 Features

- 🌐 **4 language modes** — Hindi, Punjabi, English, Indie, or All
- 🎭 **6 mood categories** — Happy, Sad, Energetic, Relaxed, Romantic, Angry
- 💬 **Two ways to set mood** — pick from a dropdown OR describe in plain text
- 🇮🇳 **Hinglish keyword support** — recognizes words like `mast`, `dukh`, `gussa`, `ishq`, `josh`
- 🎲 **Smart shuffling** — up to 10 random picks per recommendation
- 🔗 **Direct YouTube links** — one click to play
- 🎨 **Clean Streamlit UI** — responsive layout with columns and spinners

## 🛠️ Tech Stack

- **Python 3.10+**
- **Streamlit** — UI framework
- **Standard library** — `random`, `time` (no external NLP libs!)

## 📁 Project Structure
```
VibeTunes_Music_App/
├── vibetune.py        # Single-file Streamlit app
└── README.md
```
## 🚀 Getting Started

### Prerequisites
```bash
python >= 3.10
```

### Installation

```bash
# Clone the repo
git clone https://github.com/tanmaytiwari37/VibeTunes_Music_App.git
cd VibeTunes_Music_App

# Create virtual environment
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate

# Activate (Mac/Linux)
source .venv/bin/activate

# Install Streamlit
pip install streamlit
```

### Run

```bash
streamlit run vibetune.py
```

⚠️ Use `streamlit run`, **not** `python vibetune.py` — Streamlit needs to launch its own server. The app will auto-open at `http://localhost:8501`.

## 📋 How to Use

1. **Pick a language** — Hindi, Punjabi, English, Indie, or All
2. **Set your mood** — either:
   - Choose from the dropdown (Happy, Sad, Energetic, etc.), OR
   - Type how you're feeling: *"I'm heartbroken"*, *"bahut khush hu aaj"*, *"mood off hai"*
3. **Click "Get Recommendations"**
4. **Play on YouTube** — each result has a direct link

### Bilingual Mood Detection

The `MoodAnalyzer` class uses a **keyword-scoring approach** — counts how often mood-related words appear and picks the winner:

```python
keywords = {
    'Happy':     ['happy', 'great', 'mast', 'badhiya'],
    'Sad':       ['sad', 'cry', 'dukh', 'bura'],
    'Energetic': ['gym', 'pumped', 'josh', 'hard'],
    'Relaxed':   ['chill', 'peace', 'sukoon'],
    'Romantic':  ['love', 'heart', 'pyar', 'ishq'],
    'Angry':     ['mad', 'rage', 'gussa', 'fight']
}
```

Each keyword match increments that mood's score. Highest score wins. If no match → asks user to pick from dropdown instead.

### Song Database

The catalog (60+ songs) is stored as a Python list of dictionaries:

```python
{
    "title": "Channa Mereya",
    "artist": "Arijit Singh",
    "mood": "Sad",
    "lang": "Hindi",
    "link": "https://www.youtube.com/results?search_query=..."
}
```

Two filters run in sequence: mood → language → random sample → display.

## 🎨 Sample Use Cases

| You Type / Pick | What You Get |
|---|---|
| Mood: **Happy**, Lang: **Punjabi** | Excuses, Bijlee Bijlee, Jadugar... |
| Type: *"I miss her so much"* | Sad songs (cross-language) |
| Type: *"gym time, full josh"* | Energetic tracks |
| Mood: **Romantic**, Lang: **English** | Perfect (Ed Sheeran), Night Changes... |
| Type: *"bahut sukoon chahiye"* | Relaxed Indie / Hindi tracks |

## 🧠 What I Learned

- **Streamlit basics** — radio buttons, selectboxes, columns, spinners, containers
- **Class-based mood analysis** — encapsulating logic into a `MoodAnalyzer` class
- **List comprehensions for filtering** — two-stage filter pipeline (mood → lang)
- **Safe random sampling** — using `min()` to prevent `random.sample` crashes on small lists
- **Hinglish handling** — building keyword dictionaries that work across English + Hindi
- **State-free UI** — Streamlit's reactive model: button click → recompute → display

## ⚠️ Known Limitations

- **Keyword matching is naïve** — misses sarcasm, negation, and context
- **Static database** — songs are hardcoded, not pulled from any music API
- **YouTube links are search queries** — they take you to results, not direct video pages
- **No real audio playback** — recommendations only, not a player

## 👤 About Me

**Tanmay Tiwari** — 1st-year B.Tech Aerospace Engineering, VIT Bhopal

- 🌐 GitHub: [@tanmaytiwari37](https://github.com/tanmaytiwari37)
- 📧 itanmaytiwari37@gmail.com
- 🎯 Currently exploring: Streamlit apps, ML for engineering, and full-stack Python projects

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and learn from it.

---