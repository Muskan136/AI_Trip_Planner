# 🌍 AI Trip Planner

### Agentic AI Travel Assistant for Personalized Trip Planning

AI Trip Planner is an agentic AI application that generates personalized travel itineraries from natural-language requests. It uses **LangGraph, LangChain, Groq, and real-time web tools** to research travel information and construct structured, day-by-day trip plans.

---

## 🚀 Live Demo

**Streamlit Application:**
https://5dd7gcwjk5i87zrxyl2b5s.streamlit.app/

---

## 📖 Overview

AI Trip Planner allows users to plan trips using a simple natural-language request.

For example:

> "Plan a 5-day trip to Goa with a moderate budget."

The application processes the request using an **agentic workflow**. The agent determines what information is required, selects appropriate tools, retrieves relevant travel information, and generates a structured itinerary.

Unlike a static itinerary generator, the system can use external tools to gather information before producing the final travel plan.

---

## ✨ Key Features

* 🌍 Natural-language travel planning
* 🤖 Agentic AI workflow
* 🧠 LangGraph-based reasoning
* 🔎 Real-time web search
* 📍 Place and attraction discovery
* 📅 Day-by-day itinerary generation
* 💰 Budget-aware planning
* ⚡ Groq-powered LLM inference
* 🖥️ Streamlit interface
* 🔌 FastAPI backend
* 🧩 Modular tool-based architecture

---

## 🧠 How It Works

The application uses a **ReAct-style agent workflow** built with LangGraph.

```text
                    User Request
                         │
                         ▼
                  LangGraph Agent
                         │
                         ▼
                Understand Request
                         │
                         ▼
                Select Required Tools
                         │
              ┌──────────┼──────────┐
              │          │          │
              ▼          ▼          ▼
           Tavily    Google Places  Other
           Search       Tools       Tools
              │          │          │
              └──────────┼──────────┘
                         │
                         ▼
                 Gather Information
                         │
                         ▼
                    Groq LLM
                         │
                         ▼
                Generate Itinerary
                         │
                         ▼
                Streamlit Interface
```

### Workflow

1. The user submits a travel request.
2. The request is passed to the LangGraph agent.
3. The agent determines which tools are required.
4. External tools retrieve relevant travel information.
5. The agent processes and synthesizes the retrieved information.
6. The LLM generates a structured itinerary.
7. The final itinerary is displayed through Streamlit.

---

## 🏗️ Architecture

The project consists of two primary application layers:

### Streamlit Frontend

The Streamlit interface handles:

* User input
* Travel preferences
* Agent interaction
* Itinerary display

### FastAPI Backend

The FastAPI application provides a backend interface for the agent workflow and can be run independently when required.

### Agent Layer

The LangGraph workflow manages:

* Request interpretation
* Tool selection
* Tool execution
* Information synthesis
* Final response generation

---

## 🛠️ Tech Stack

| Layer           | Technology                      |
| --------------- | ------------------------------- |
| Language        | Python                          |
| UI              | Streamlit                       |
| Agent Framework | LangGraph                       |
| LLM Framework   | LangChain                       |
| LLM             | Groq                            |
| Backend         | FastAPI                         |
| Web Search      | Tavily Search                   |
| Places          | Google Places / Community Tools |

---

## 📂 Project Structure

```text
AI_Trip_Planner/
│
├── agent/
│   └── LangGraph agent and workflow logic
│
├── config/
│   └── Configuration settings
│
├── exception/
│   └── Custom exception handling
│
├── logger/
│   └── Logging configuration
│
├── prompt_library/
│   └── Prompt templates
│
├── tools/
│   └── Search and places tools
│
├── utils/
│   └── Helper utilities
│
├── streamlit_app.py
│   └── Streamlit frontend
│
├── main.py
│   └── FastAPI backend
│
└── requirements.txt
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Muskan136/AI_Trip_Planner.git
cd AI_Trip_Planner
```

### 2. Create a Virtual Environment

#### Windows

```bash
python -m venv venv
```

Activate:

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then:

```powershell
.\venv\Scripts\Activate.ps1
```

#### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔐 Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Depending on the tools configured in the project, additional API keys may be required.

**Do not commit API keys or `.env` files to GitHub.**

For deployment, configure API credentials through the hosting platform's secret-management system.

---

## ▶️ Run Locally

Start the Streamlit application:

```bash
streamlit run streamlit_app.py
```

The application will be available at:

```text
http://localhost:8501
```

### Optional FastAPI Backend

If you want to run the backend separately:

```bash
uvicorn main:app --reload --port 8000
```

The FastAPI server will be available at:

```text
http://localhost:8000
```

---

## 💡 Example Requests

```text
Plan a 5-day trip to Goa.
```

```text
Plan a budget-friendly 4-day trip to Manali.
```

```text
Create a weekend itinerary for Jaipur.
```

```text
Plan a family trip with sightseeing and local attractions.
```

The agent determines the information and tools required to generate the itinerary.

---

## 📌 Applications

AI Trip Planner can be used for:

* Personal travel planning
* Vacation itinerary generation
* Destination research
* Attraction discovery
* Budget-oriented trip planning
* Travel recommendations
* AI-powered travel assistance

---

## 📸 Project Preview

Add screenshots of the application here:

```text
screenshots/
├── home.png
├── planning.png
└── itinerary.png
```

Example:

```html
<p align="center">
  <img src="screenshots/home.png" width="90%">
</p>
```

---

## 🚀 Deployment

The application is deployed using **Streamlit Community Cloud**.

**Live Application:**
https://5dd7gcwjk5i87zrxyl2b5s.streamlit.app/

**Streamlit Entry Point:**

```text
streamlit_app.py
```

---

## ⚠️ Disclaimer

Travel information generated by AI may change over time.

Before making travel decisions, verify:

* Prices
* Hotel availability
* Attraction timings
* Transportation schedules
* Weather conditions
* Entry requirements
* Travel and visa requirements

---

## 🔮 Future Enhancements

* Interactive maps
* Hotel search and booking integration
* Flight search integration
* Weather-aware itinerary planning
* Real-time travel alerts
* Expense tracking
* Trip history
* User authentication
* Persistent travel preferences
* PDF itinerary export
* Calendar integration
* Multi-destination trip planning

---

## 📈 Project Highlights

* Agentic AI architecture
* LangGraph-based workflow
* Tool-using AI agent
* Natural-language travel planning
* Real-time information retrieval
* Groq LLM integration
* FastAPI backend
* Streamlit frontend
* Modular Python architecture
* Deployed AI application

---

## 👩‍💻 Author

### Muskan Sondhiya

**B.Tech — Computer Science (Data Science)**

**Areas of Interest:**
Artificial Intelligence · Machine Learning · Generative AI · NLP · Data Science

**GitHub:**
https://github.com/Muskan136

**LinkedIn:**
https://www.linkedin.com/in/muskan-sondh iya-2924a527a/


---

<p align="center">
  <strong>AI Trip Planner</strong><br>
  Agentic AI for Personalized Travel Planning
</p>
