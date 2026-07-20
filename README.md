# 🌍 AI Trip Planner

An agentic AI travel assistant that plans your entire trip from a single sentence. Tell it where you want to go, and it researches, reasons, and builds a complete itinerary for you — powered by LangGraph, Groq, and real-time web tools.

**🚀 [Try the live app](https://your-app-name.streamlit.app)** ← replace with your actual Streamlit URL

---

## ✨ What it does

Type something like:

> "Plan a trip to Goa for 5 days"

...and the agent takes it from there — researching destinations, attractions, and travel details, then returning a structured, day-by-day travel plan you can act on.

## 🧠 How it works

This isn't a static template generator — it's a LangGraph-powered agent that reasons step by step:

1. Your request is passed to a **ReAct-style agent graph** (built with LangGraph)
2. The agent decides which tools it needs (search, places, etc.) and calls them
3. It synthesizes the results into a clean, human-readable travel plan
4. The plan is rendered instantly in the Streamlit UI

## 🛠️ Tech Stack

| Layer | Tech |
|---|---|
| UI | Streamlit |
| Agent framework | LangGraph, LangChain |
| LLM | Groq |
| Backend API | FastAPI |
| Tools | Tavily Search, Google Places/Community tools |

## 📸 Screenshot

*(Add a screenshot here after deploying — drag an image into this README on GitHub, or save one to a `screenshots/` folder and reference it like below)*

```
![App screenshot](screenshots/demo.png)
```

## 🚀 Run it locally

**1. Clone the repo**
```bash
git clone https://github.com/Muskan136/AI_Trip_Planner.git
cd AI_Trip_Planner
```

**2. Create a virtual environment and install dependencies**
```bash
python -m venv venv
venv\Scripts\activate   # on Windows
# source venv/bin/activate   # on Mac/Linux

pip install -r requirements.txt
```

**3. Add your API keys**

Create a `.env` file in the project root:
```
GROQ_API_KEY=your_key_here
TAVILY_API_KEY=your_key_here
```
*(Add any other keys your `tools/` or `config/` folder requires)*

**4. Run the app**
```bash
streamlit run streamlit_app.py
```

The app will open at `http://localhost:8501`.

*(Optional — if you also run the FastAPI backend separately)*
```bash
uvicorn main:app --reload --port 8000
```

## 📁 Project Structure

```
AI_Trip_Planner/
├── agent/              # LangGraph agent + workflow logic
├── config/              # Configuration settings
├── exception/            # Custom exception handling
├── logger/               # Logging setup
├── prompt_library/       # Prompt templates for the agent
├── tools/                # Agent tools (search, places, etc.)
├── utils/                # Helper utilities
├── streamlit_app.py      # Streamlit frontend
├── main.py               # FastAPI backend
└── requirements.txt       # Python dependencies
```

## ⚠️ Disclaimer

Travel plans are AI-generated. Please double-check prices, operating hours, and travel requirements before your trip.

## 📄 License

This project is open source and available under the MIT License.

---

Built with ❤️ by [Muskan](https://github.com/Muskan136)
