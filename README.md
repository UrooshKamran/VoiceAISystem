# 🛒 FreshMart Conversational AI System
**CS 4063 – Natural Language Processing | Assignment 2**

FreshMart is a fully local, production-style conversational AI system built around **Shabo** — a virtual grocery assistant that helps customers browse products, manage their cart, apply promotions, and get store policy information. The system runs entirely on CPU using a quantized open-weight LLM served via Ollama, with a FastAPI WebSocket backend and a ChatGPT-style web interface.

---

## 📁 Project Structure

```
Assignment 2/
├── system_prompt.py          # FreshMart persona, catalog, policies
├── cart_manager.py           # Cart state tracking and promotion logic
├── memory_manager.py         # Rolling window + summarization
├── intent_parser.py          # Keyword-based cart intent detection
├── conversation_manager.py   # Core orchestration + Ollama integration
├── main.py                   # FastAPI + WebSocket backend
├── index.html                # ChatGPT-style web frontend
├── benchmark.py              # Inference latency benchmarking script
├── test_dialogues.py         # Multi-turn scripted dialogue tests
├── requirements.txt          # Python dependencies
├── Dockerfile                # Container definition
└── freshmart.postman_collection.json  # API test collection
```

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                         │
│                                                             │
│   index.html  (ChatGPT-style Web UI)                        │
│   - Real-time streaming via WebSocket                       │
│   - Live cart sidebar                                       │
│   - Session management                                      │
└────────────────────────┬────────────────────────────────────┘
                         │  WebSocket ws://localhost:8000/ws/chat/{id}
                         │  REST       http://localhost:8000
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                       BACKEND LAYER                         │
│                                                             │
│   main.py  (FastAPI + Uvicorn)                              │
│   - WebSocket endpoint  /ws/chat/{session_id}               │
│   - REST endpoints      /health, /session/*                 │
│   - Async + threaded streaming                              │
│   - Concurrent session management                           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   CONVERSATION MANAGER                      │
│                                                             │
│  ┌─────────────────┐  ┌──────────────────┐                  │
│  │  MemoryManager  │  │   CartManager    │                  │
│  │  Rolling window │  │  Item tracking   │                  │
│  │  (6 msg limit)  │  │  Promo logic     │                  │
│  │  Summary block  │  │  Total calc      │                  │
│  └────────┬────────┘  └────────┬─────────┘                  │
│           │                   │                             │
│  ┌────────▼───────────────────▼─────────┐                   │
│  │         IntentParser                 │                   │
│  │  Keyword-based add/remove detection  │                   │
│  └────────────────┬─────────────────────┘                   │
│                   │                                         │
│  ┌────────────────▼─────────────────────┐                   │
│  │         SystemPrompt                 │                   │
│  │  Persona + Catalog + Policies        │                   │
│  └──────────────────────────────────────┘                   │
└────────────────────────┬────────────────────────────────────┘
                         │  HTTP REST  http://localhost:11434
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                       LLM ENGINE                            │
│                                                             │
│   Ollama  (running on host machine)                         │
│   Model: qwen2.5:1.5b  (quantized Q4_K_M)                  │
│   CPU-only inference · Streaming enabled                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 📸 UI Screenshots

### Welcome Screen
The landing screen shown when a new session starts. Includes quick-start suggestion chips for common queries.

![Welcome Screen](screenshots/ui_welcome.png)

---

### Product Listing
Shabo lists all available product categories with bullet points when asked about available products.

![Product Listing](screenshots/ui_products.png)

---

### Cart Management
Adding 2kg of apples automatically applies the 10% fruit discount. The sidebar cart updates in real time.

![Cart Management](screenshots/ui_cart.png)

---

### Checkout Flow
Shabo confirms the order, shows payment options, and provides delivery slot information.

![Checkout](screenshots/ui_checkout.png)

---

## 🧪 Test Cases

### Test Case 1 — Product Browsing
**Input:** `What products do you have?`  
**Expected:** Shabo lists all 6 categories with items in bullet format  
**Result:** ✅ Pass — categories listed clearly, no markdown symbols

### Test Case 2 — Add to Cart + Auto Promotion
**Input:** `Can you add 2kgs of apples to the cart?`  
**Expected:** Apple added, 10% fruit discount auto-applied, correct total  
**Result:** ✅ Pass — Apple x2 @ $2.50, subtotal $5.00, discount -$0.25, total $7.75

### Test Case 3 — Checkout and Payment
**Input:** `No, just proceed with the payment`  
**Expected:** Order confirmed, payment methods listed, delivery slots shown  
**Result:** ✅ Pass — $7.75 total confirmed, PayPal/Credit/Cash on Delivery listed

### Test Case 4 — Delivery Policy Inquiry
**Input:** `What are the delivery slots?`  
**Expected:** Morning 9am-12pm, Afternoon 1pm-5pm, Evening 6pm-9pm  
**Result:** ✅ Pass — all slots correctly listed

### Test Case 5 — Session Reset
**Action:** Click New Conversation button  
**Expected:** Cart clears, welcome screen reappears, new session ID assigned  
**Result:** ✅ Pass — full reset confirmed with empty cart

---

## ⚙️ Setup Instructions

### Prerequisites
- Python 3.11+
- [Ollama](https://ollama.com) installed and running
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- Node.js (for wscat testing, optional)

### Step 1 — Pull the model
```bash
ollama pull qwen2.5:1.5b
ollama serve
```

### Step 2 — Run with Docker
```bash
# Build the image
docker build -t freshmart-api .

# Run the container
docker run -p 8000:8000 --add-host=host.docker.internal:host-gateway freshmart-api
```

### Step 3 — Open the Web UI
Simply open `index.html` in your browser. The status bar at the bottom left should show **"Connected · Shabo is ready"**.

### Step 4 — Verify the API
Open `http://localhost:8000/health` in your browser. You should see:
```json
{"status": "ok", "service": "FreshMart Conversational AI", "active_sessions": 0}
```

### Step 5 — Run without Docker (local dev)
```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

---

## 🤖 Model Selection

| Property | Value |
|---|---|
| Model | Qwen2.5 1.5B Instruct |
| Served via | Ollama |
| Quantization | Q4_K_M (4-bit) |
| Inference | CPU-only |
| Context window | 32,768 tokens |
| Model identifier | `qwen2.5:1.5b` |

**Why Qwen2.5 1.5B?**
- Small enough to run on CPU without GPU acceleration
- Instruction-tuned out of the box — follows system prompts reliably
- Quantized via Ollama to reduce memory footprint by ~4x
- Produces coherent, contextually relevant responses for the grocery domain
- Native Ollama support with streaming REST API

---

## 📊 Performance Benchmarks

Benchmarks were run using `benchmark.py` with 5 runs per context length on CPU (no GPU). Model served via Ollama locally.

| Context | Avg TTFT (s) | Avg Total (s) | Avg TPS | Avg Tokens |
|---|---|---|---|---|
| Short  (1 turn)  | 2.219 | 6.569 | 11.9 | 82 |
| Medium (3 turns) | 2.470 | 4.351 | 9.2  | 40 |
| Long   (7 turns) | 2.788 | 5.214 | 10.2 | 52 |

**Metrics:**
- **TTFT** — Time to First Token: how long before the user sees anything
- **TPS** — Tokens per second: generation throughput
- **Total Time** — Full response generation duration

**Notes:**
- First request after cold start can take up to 60s (model loading)
- Subsequent requests stabilize at 5–20s per turn on CPU
- TPS of 9–12 is within expected range for a 1.5B quantized model on CPU

---

## 🧠 Context Memory Management

The system uses a **rolling window + summary** strategy to manage context:

| Component | Strategy |
|---|---|
| Active window | Last 6 messages (3 user + 3 assistant) |
| Overflow | Oldest 2 messages compressed into summary block |
| Cart state | Always injected fresh into every prompt |
| System prompt | Static, prepended once per request |
| Session reset | Full history cleared on disconnect or new session |

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/session/new` | Create new session |
| GET | `/session/{id}/state` | Get session state + cart |
| POST | `/session/reset/{id}` | Reset session history |
| DELETE | `/session/{id}` | Delete session |
| WS | `/ws/chat/{id}` | Streaming WebSocket chat |

### WebSocket Message Format

**Client → Server:**
```json
{"message": "Add 2 apples to my cart"}
```

**Server → Client (streaming):**
```json
{"type": "token", "data": "Sure"}
{"type": "token", "data": "!"}
{"type": "done",  "data": "", "cart": {...}, "turn": 1, "session_active": true}
```

---

## ✅ System Features

- Fully local inference — no cloud APIs used
- Instruction-tuned conversational responses
- Context tracking across turns
- CPU-optimized quantized inference
- Real-time token streaming
- Concurrent session support
- Live cart tracking with automatic promotion application
- Keyword-based intent parsing for cart management
- ChatGPT-style web interface with session reset

---

## ⚠️ Known Limitations

| Limitation | Description |
|---|---|
| Cold start latency | First request after startup can take up to 60s while Ollama loads the model into memory |
| CPU-only speed | Average 9–12 TPS on CPU. A GPU would achieve 80–120+ TPS |
| Intent parser accuracy | Cart updates rely on keyword matching. Complex phrasing like "I'd quite like perhaps 3 mangoes" may not be detected |
| Single item per sentence | Intent parser splits on "and" — deeply nested requests may partially parse |
| LLM math errors | Small 1.5B model occasionally makes arithmetic mistakes on totals. Authoritative totals always come from CartManager, not the LLM |
| No persistent storage | Sessions are in-memory only. Restarting the server clears all sessions and carts |
| No authentication | API has no auth layer — suitable for local/demo use only |
| LaTeX notation | Model occasionally outputs math notation despite prompt instructions. More common on complex calculation queries |
| Context window | Rolling window caps at 6 messages. Very long sessions lose early context beyond the summary block |

---

## 🧪 Testing

### Run multi-turn dialogue tests
```bash
cd Assignment\ 2
python test_dialogues.py          # all 4 dialogues
python test_dialogues.py 1        # dialogue 1 only
```

### Run benchmarks
```bash
python benchmark.py
```

### Run Postman API tests
Import `freshmart.postman_collection.json` into Postman and run the collection. All 6 REST endpoint tests should pass (11 assertions total).

### Test WebSocket manually
```bash
npm install -g wscat
wscat -c ws://localhost:8000/ws/chat/test-session
> {"message": "Hi! What products do you have?"}
```

---

## 📦 Dependencies

```
fastapi==0.115.0
uvicorn[standard]==0.30.6
websockets==12.0
requests==2.32.3
psutil==6.0.0
python-multipart==0.0.12
```

---
## 🌐 Deployment

### Frontend (Vercel): https://super-market-conversational-ai-syst.vercel.app/
**Important:** The frontend is deployed on Vercel but requires the backend to be running locally to function. The LLM runs entirely on-device via Ollama and cannot be hosted on Vercel.
To run the full system:
```
Install and start Ollama with the model:
bashollama pull qwen2.5:1.5b
ollama serve
```
```
Build and run the Docker container:
bashdocker build -t freshmart-api .
docker run -p 8000:8000 --add-host=host.docker.internal:host-gateway freshmart-api
```
### Open the Vercel link: https://super-market-conversational-ai-syst.vercel.app/
The status bar should show **"Connected · Shabo is ready"**

---
## 👥 Honor Policy

All code, prompts, and documentation in this repository are original work of the group. Generative tools were used to assist with implementation. All generated code has been reviewed, understood, and tested by the group members.
