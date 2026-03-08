<div align="center">

# 🎓 College Confusion AI

### JTBD-Based Career Advisor for Indian Undergrads

**Surfaces hidden assumptions about success before recommending anything.**

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.31+-red.svg)](https://streamlit.io)
[![JTBD](https://img.shields.io/badge/JTBD-Framework-green.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 🧠 Why I Built This

> **Surfaces hidden assumptions about success before recommending anything.**

Every career chatbot asks: "What are your interests?" This one asks: "What are you actually trying to accomplish?"

College Confusion AI uses Jobs-To-Be-Done under the hood to surface hidden assumptions about success — family expectations, status pressure, financial anxiety — before recommending anything.

Built for Indian students who are not confused about careers but about identity. The confusion isn't "Should I do CS or MBA?" — it's "Am I choosing this because I want it, or because my parents will finally be proud?"

The AI doesn't judge. It clarifies. And once the real job-to-be-done is visible, the career recommendation becomes obvious.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎯 **JTBD Framework** | Uncovers the real job-to-be-done behind career choices |
| 🇮🇳 **India-Context Aware** | Understands family expectations, status pressure, financial anxiety |
| 🗣️ **Conversational Intake** | No forms — a natural conversation that reveals assumptions |
| 🔍 **Assumption Surfacing** | Explicitly names the hidden beliefs driving career decisions |
| 🎮 **Demo Mode** | Works without API keys — realistic conversation flow |
| 🔌 **Multi-LLM Backend** | OpenAI, Gemini, Ollama support |

---

## 🚀 Quick Start

```bash
git clone https://github.com/tekigowtham2204/college-confusion-ai.git
cd college-confusion-ai
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

---

## 🎮 How It Works

1. **Start a conversation about your career situation**
2. **The AI asks JTBD-style questions to surface hidden assumptions**
3. **Family expectations, status pressure, and financial anxiety are mapped**
4. **Your real job-to-be-done is identified and named explicitly**
5. **Career recommendations aligned to your actual goals, not assumed ones**

---

## 📁 Project Structure

```
college-confusion-ai/
├── app.py                          # Streamlit entry point
├── src/
│   ├── core/
│   │   ├── jtbd_engine.py         # JTBD analysis and assumption surfacing engine
│   │   └── advisor.py             # Career recommendation engine based on clarified goals
│   └── llm/
│       └── base.py                 # LLM abstraction layer
├── requirements.txt
├── .env.example
├── .gitignore
└── LICENSE
```

---

## 🛠️ Stack

JTBD Framework · Conversational AI · Prompt Engineering · Streamlit

---

## 👤 Author

**Gowtham Bhaskar Teki**
- GitHub: [@tekigowtham2204](https://github.com/tekigowtham2204)
- LinkedIn: [gowthambhaskar](https://linkedin.com/in/gowthambhaskar)

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
