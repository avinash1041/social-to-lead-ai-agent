# 🤖 Social-to-Lead AI Agent (Conversational RAG System)

An AI-powered conversational agent designed to convert user interactions into qualified leads.
Built using **LangGraph**, **Gemini LLM**, and a **RAG-based knowledge system**, this agent simulates real-world SaaS product conversations and captures leads intelligently.

---

## 🚀 Overview

This system acts as a **smart conversational assistant** for a fictional SaaS platform (AutoStream), capable of:

* Answering product-related queries using RAG
* Understanding user intent dynamically
* Engaging in multi-turn conversations
* Capturing leads only when user intent is high

The agent ensures that lead capture is **context-driven**, not forced — similar to real production AI assistants.

---

## 🧠 Core Capabilities

### 🔍 Intent Classification (LLM + Embeddings)

* Classifies user messages into:

  * `greeting`
  * `product_qa`
  * `high_intent`
* Uses **embedding similarity + LLM reasoning**

---

### 📚 Product Q&A (RAG Pipeline)

* Loads knowledge from a local JSON knowledge base
* Retrieves relevant context using embeddings
* Generates accurate answers using LLM

---

### 🧾 Lead Capture System

* Collects:

  * Name
  * Email
  * Platform (YouTube, Instagram, etc.)
* Triggered **only when all fields are collected**
* Calls internal `mock_lead_capture()` function

---

### 🔁 Multi-Turn Memory

* Maintains full conversation history
* Tracks:

  * Current intent
  * Collected fields
  * Pending information
* Ensures context-aware responses across multiple turns

---

## 🏗️ Architecture

### 🔹 Agent Flow (LangGraph)

```
User Message
     ↓
Intent Classification
     ↓
-----------------------------
|        Routing             |
|---------------------------|
| greeting      → respond   |
| product_qa    → RAG       |
| high_intent   → lead flow |
-----------------------------
     ↓
Response Generation
     ↓
State Update (memory)
     ↓
Final Output
```

---

### 🔹 State Management

The system uses a centralized **AgentState** object:

* `messages` → full conversation history
* `current_intent` → detected user intent
* `lead_name`, `lead_email`, `lead_platform` → captured fields
* `awaiting_field` → next required input
* `lead_captured` → final submission flag

LangGraph automatically merges state updates after each step.

---

## 🔁 End-to-End Flow

```
User Input
    ↓
Embedding + Intent Detection
    ↓
Route to Appropriate Flow
    ↓
(RAG OR Lead Collection)
    ↓
LLM Response
    ↓
Update State
    ↓
Return Response
```

---

## 📦 Knowledge Base

* Stored in: `knowledge_base/autostream_kb.json`
* Loaded dynamically at runtime
* Used for semantic retrieval in RAG pipeline

---

## 📲 WhatsApp Integration (Webhook-Based)

This system supports real-time WhatsApp conversations using **Meta WhatsApp Cloud API**.

### Flow:

```
User sends WhatsApp message
        ↓
Meta Webhook (POST request)
        ↓
FastAPI Server
        ↓
Load user-specific state
        ↓
Run LangGraph agent
        ↓
Send response via Meta API
```

### Key Points:

* Each user is tracked via **phone number**
* Separate conversation state per user
* Supports multiple concurrent users

---

## 🛠️ Tech Stack

* **Backend:** Python, FastAPI
* **LLM:** Gemini (gemini-2.5-flash)
* **Embeddings:** gemini-embedding-001
* **Orchestration:** LangGraph
* **Architecture:** RAG + Multi-Agent Flow
* **Integration:** WhatsApp Cloud API
* **Deployment:** Railway / Local (ngrok)

---

## 📂 Project Structure

```
main.py
rag.py
knowledge_base/
    autostream_kb.json
```

---

## ⚙️ Setup Instructions

### 1. Clone Repository

```bash
git clone <your-repo-url>
cd project
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

```
GOOGLE_API_KEY=your_api_key
```

### 5. Run Application

```bash
python main.py
```

---

## 🧪 Example Use Cases

* SaaS chatbot for lead generation
* Product assistant for startups
* WhatsApp-based AI support agent
* Conversational marketing automation

---

## 💡 Design Highlights

* Context-aware lead capture (not rule-based)
* Combines **RAG + intent classification**
* Stateful conversations using LangGraph
* Easily extendable for real SaaS products

---

## 🚀 Future Enhancements

* CRM integration (HubSpot, Salesforce)
* Persistent database (PostgreSQL / Redis)
* Admin dashboard for leads
* Multi-channel support (Web, Slack, Telegram)
* Advanced analytics & tracking

---

## 👨‍💻 Author

**Avinash Jadhav**
Senior Python Backend Developer
Specialized in FastAPI, Microservices, and AI Systems


