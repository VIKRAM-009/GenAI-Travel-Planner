# ✈️ GenAI Travel Planner

**Type a source and a destination, get every way to get there.**

A Streamlit app that uses Google Gemini (through LangChain) to compare travel options between two places: bike, cab, bus, train and flight, each with estimated distance, cost, travel time and useful details such as stops or traffic. It also suggests popular local food stops along the route.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-🦜-1C3C3C)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?logo=google&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

## ✨ Features

- 🗺️ Compare **bike, cab, bus, train and flight** for any route
- 💰 Estimated **cost, duration and distance** for each mode
- 🍜 **Food stops** worth trying along the way
- 🎨 Clean Streamlit UI with an icon for each travel mode

## 🛠️ Tech stack

| Part | Tool |
| :--- | :--- |
| UI | Streamlit |
| LLM orchestration | LangChain (`ChatPromptTemplate` → model → `StrOutputParser`) |
| Model | Google Gemini via `langchain-google-genai` |

## 🚀 Getting started

```bash
git clone https://github.com/VIKRAM-009/GenAI-Travel-Planner.git
cd GenAI-Travel-Planner
pip install -r requirements.txt
```

Get a free API key from [Google AI Studio](https://aistudio.google.com/apikey) and provide it in **one** of these ways:

```bash
# Option 1: environment variable
export GOOGLE_API_KEY="your-key"
```

```toml
# Option 2: .streamlit/secrets.toml (already in .gitignore)
GOOGLE_API_KEY = "your-key"
```

Then run:

```bash
streamlit run Travel.py
```

Optional: set `GEMINI_MODEL` to use a different Gemini model (default `gemini-3.8-flash`).

> ⚠️ Never commit your API key. Costs, times and distances are AI estimates, so check them before you book.

## 🔭 Ideas for later

- Day-wise itineraries with budget and dates
- Live weather and maps integration
- Multi-language output

## 📄 License

[MIT](LICENSE)
