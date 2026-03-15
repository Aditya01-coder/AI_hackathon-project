LendSynthetix — Loan War Room
An AI-powered credit committee simulation that evaluates commercial loan applications using a multi-agent debate framework. Multiple specialized agents argue, rebut, and vote on loan decisions — just like a real bank credit committee.
---
How it works
A loan document (PDF) is ingested and indexed. When a credit question is submitted, a panel of AI agents retrieves relevant context and debates the decision:
```
PDF Ingestion → RAG Retrieval → Financial Analysis → Agent Debate → Risk Scoring → Stress Testing → Final Decision
```
Agent	Role
Relationship Manager	Argues in favour of the loan (Sales)
Credit Underwriter	Identifies risks and sets conditions (Risk)
Compliance Officer	Checks KYC, AML, and documentation — has veto power
Moderator	Synthesizes all memos and issues the final verdict
---
Tech stack
LangGraph — multi-agent orchestration and state graph
LlamaIndex — PDF parsing, chunking, and RAG retrieval
Qdrant — local vector store for document embeddings
FastEmbed — lightweight ONNX-based embeddings (no PyTorch required)
Groq — LLM inference (llama3, OpenAI-compatible API)
XGBoost — loan grade prediction (A–G) and risk scoring
httpx — direct LLM API calls
---
Project structure
```
src/
├── agents/
│   ├── financial_analyst.py   # Extracts key financial metrics
│   ├── sales_agent.py         # Argues for loan approval
│   ├── risk_agent.py          # Identifies risks and conditions
│   ├── sales_rebuttal.py      # Sales responds to risk concerns
│   ├── compliance_agent.py    # KYC / AML / sanctions check
│   ├── moderator.py           # Final decision maker
│   ├── llm.py                 # Shared LLM client (httpx)
│   └── json_llm.py            # JSON parsing and retry logic
├── war_room_graph.py          # LangGraph state machine
├── war_room_test.py           # Run the war room and export results
├── war_room_ui.html           # Browser-based results dashboard
├── pipeline.py                # PDF ingestion pipeline
├── embedder.py                # FastEmbed embedding model
├── parser.py                  # PDF parser
├── chunker.py                 # Document chunker
├── qdrant_store.py            # Qdrant vector store client
├── query_engine.py            # RAG query engine
├── risk_scoring.py            # Rule-based risk scoring
├── stress_testing.py          # Stress scenario engine
├── case_memory.py             # Similar case retrieval
├── config.py                  # Settings from .env
└── main.py                    # CLI entrypoint for PDF ingestion
```
---
Setup
1. Clone the repository
```bash
git clone https://github.com/your-org/lendsynthetix.git
cd lendsynthetix
```
2. Create and activate a virtual environment
```bash
# Create
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate.bat

# Activate (Mac/Linux)
source .venv/bin/activate
```
3. Install dependencies
```bash
pip install -r requirements.txt
```
4. Configure environment variables
Copy the example file and fill in your keys:
```bash
cp .env.example .env
```
---
Environment variables
Create a `.env` file in the project root with the following:
```env
# LLM — Groq (free tier available at https://console.groq.com)
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_API_KEY=your_groq_api_key_here
LLM_MODEL=llama3-8b-8192

# Embeddings
EMBEDDING_MODEL_NAME=BAAI/bge-small-en-v1.5

# Qdrant (local — no server needed)
QDRANT_COLLECTION_NAME=loan_documents
```
---
Running the application
Step 1: Ingest a loan PDF
```bash
python src/main.py --pdf path/to/loan_document.pdf
```
Optional — specify a collection name:
```bash
python src/main.py --pdf path/to/loan_document.pdf --collection my_collection
```
Step 2: Run the war room
```bash
python src/war_room_test.py
```
This runs the full multi-agent debate and saves the results to `war_room_output.json`.
Step 3: View the UI dashboard
Start a local server from the `src` folder:
```bash
cd src
python -m http.server 8000
```
Open in your browser:
```
http://localhost:8000/war_room_ui.html
```
Hit Refresh in the UI after each run to load the latest results.
---
UI dashboard
The browser dashboard displays:
Final verdict (Approve / Reject / Conditional Approval)
Key financial metrics (DSCR, revenue growth, loan amount, interest rate)
Full memos from all four agents
Risk score and scoring drivers
Approval conditions (if any)
Stress test results across 6 scenarios (Base Case, Revenue -20%, Revenue -40%, Interest Rate +3%, Income -30%, Recession)
