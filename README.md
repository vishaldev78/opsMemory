# 🧠 OpsMemory AI — Persistent Operational Memory for AI SRE Agents

> **"Remember every incident. Resolve the next one faster."**
> 
> *Built for the CockroachDB × AWS Hackathon — Build with Agentic Memory*

---

## 🚀 One-Line Pitch

**OpsMemory** is an AI Site Reliability Engineering (SRE) agent that remembers how previous production incidents were investigated and resolved, retrieves relevant historical memories using **CockroachDB Distributed Vector Indexing** and **Managed MCP Server**, and safely executes verified remediations through **AWS Lambda** and **Amazon Bedrock**.

---

## ⚡ The Problem: Amnesic AI Assistants

Production DevOps and SRE teams repeatedly face similar infrastructure failures (connection pool leaks, Redis failovers, canary crashes, memory exhaustion). Today's LLM chatbots start from zero on every incident:
1. They analyze current symptoms in isolation without historical context.
2. They offer generic, unverified recommendations.
3. They retain **zero memory** after the incident session closes.
4. Teams repeat the exact same debugging mistakes.

---

## 💡 The Solution: Persistent Operational Memory

OpsMemory transforms incident response into a self-improving operational flywheel:

```
Incident Occurs (e.g. Payment API latency 2.8s)
       ↓
[01. OBSERVE] Ingest alert telemetry & symptoms
       ↓
[02. REMEMBER] Generate 384-dim semantic embedding
       ↓
[03. RETRIEVE] Query CockroachDB ivfflat vector index (Find 94% similar #INC-1042)
       ↓
[04. REASON] Amazon Bedrock (Claude 3.5) cross-references past root cause
       ↓
[05. APPROVE] Agent requests human engineer approval signature
       ↓
[06. ACT] AWS Lambda executes safe remediation (scale_pool 50 → 100)
       ↓
[07. VERIFY] Automated health check confirms latency drop (48ms)
       ↓
[08. LEARN] CockroachDB memory updated with verified outcome & new weights
```

**The key is that memory changes the agent's future behavior.**

---

## 🏆 Hackathon Requirement Mapping

| Required Category | Technologies Implemented | Architectural Purpose |
| :--- | :--- | :--- |
| **CockroachDB #1** | **Distributed Vector Indexing** (`ivfflat`, `vector_cosine_ops`) | Sub-millisecond approximate nearest neighbor (ANN) cosine similarity search over 384-dimensional incident embeddings. |
| **CockroachDB #2** | **Managed MCP Server** (Model Context Protocol) | Secure, least-privilege tool execution gateway (`search_operational_memory`, `store_incident_resolution`, `record_action_audit`) avoiding raw database credentials. |
| **AWS #1** | **Amazon Bedrock** (Claude 3.5 Sonnet / Titan) | Core agent reasoning orchestrator that compares live telemetry against retrieved historical memories. |
| **AWS #2** | **AWS Lambda** (Action Groups & Safety Sandbox) | Containerized remediation functions (`scale_pool`, `restart_worker`, `rollback_deployment`, `health_check`) strictly gated behind human approval. |

---

## 📐 System Architecture Diagram

```
                         ┌────────────────────────┐
                         │       USER / SRE       │
                         └───────────┬────────────┘
                                     │
                                     ▼
                    ┌──────────────────────────────────┐
                    │    React + Vite Web Frontend     │
                    │   OpsMemory AI SRE Console UI    │
                    └────────────────┬─────────────────┘
                                     │
                                     ▼
                    ┌──────────────────────────────────┐
                    │     Node.js / Express API        │
                    │    Full-Stack Agent Runtime      │
                    └────────────┬─────────────┬───────┘
                                 │             │
                    ┌────────────┘             └─────────────┐
                    ▼                                        ▼
        ┌───────────────────────┐               ┌─────────────────────────┐
        │    Amazon Bedrock     │               │      CockroachDB        │
        │   Claude 3.5 Sonnet   │               │   Persistent Memory     │
        │    Reasoning Core     │               └────────────┬────────────┘
        └───────────┬───────────┘                            │
                    │                          ┌─────────────┴─────────────┐
                    │                          ▼                           ▼
                    │                 Structured Memory              Vector Search
                    │               (incidents, runbooks)          (ivfflat cosine)
                    │                          │                           │
                    │                          └─────────────┬─────────────┘
                    │                                        │
                    │                                        ▼
                    │                          ┌───────────────────────────┐
                    │                          │   CockroachDB Managed     │
                    │                          │       MCP Server          │
                    │                          └─────────────┬─────────────┘
                    │                                        │
                    └────────────────────┬───────────────────┘
                                         │
                                         ▼
                               ┌──────────────────┐
                               │    AWS Lambda    │
                               │  Safe Remediation│
                               └─────────┬────────┘
                                         │
                                         ▼
                               ┌──────────────────┐
                               │ Monitored Target │
                               │  Infrastructure  │
                               └──────────────────┘
```

---

## 🛠️ CockroachDB Schema & Vector Indexing

Located at `/server/cockroach/schema.sql`:

```sql
-- 1. Enable vector extension on CockroachDB cluster
CREATE EXTENSION IF NOT EXISTS vector;

-- 2. CockroachDB Vector Memory Table
CREATE TABLE IF NOT EXISTS memories (
    id VARCHAR(64) PRIMARY KEY,
    incident_id VARCHAR(64) REFERENCES incidents(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    service VARCHAR(64) NOT NULL,
    memory_type VARCHAR(32) NOT NULL, -- ROOT_CAUSE, RESOLUTION, RUNBOOK, PATTERN
    root_cause TEXT NOT NULL,
    resolution TEXT NOT NULL,
    outcome TEXT NOT NULL,
    tags STRING[],
    importance INT NOT NULL DEFAULT 5,
    hit_count INT NOT NULL DEFAULT 0,
    embedding VECTOR(384), -- Distributed dense vector embedding
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. CockroachDB Distributed Vector Cosine Index
CREATE INDEX IF NOT EXISTS memories_embedding_cosine_idx 
ON memories USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);
```

---

## 🔒 Security & Least Privilege Design

OpsMemory enforces strict enterprise safety principles:
1. **No Direct Unrestricted Database Access:** The agent interacts exclusively through vetted tools defined on the **CockroachDB Managed MCP Server**.
2. **Mandatory Human-in-the-Loop Approval:** No destructive or infrastructure change is executed automatically. The agent proposes the exact action and parameters, awaiting a cryptographic SRE signature.
3. **Immutable Audit Trails:** Every proposed action, human approval, and AWS Lambda execution log is appended to CockroachDB table `agent_actions`.
4. **Server-Side Secret Management:** Database connection strings and AWS API keys are isolated server-side.

---

## 🎬 3-Minute Demo Walkthrough Script

*Use this flow for recording your hackathon submission video:*

1. **Scene 1 — Problem (0:00 - 0:30):**
   - Open Landing Page. Highlight: *"AI agents can reason, but they forget."*
2. **Scene 2 — First Incident Investigation (0:30 - 1:15):**
   - In the AI Operations Center, submit: `"Payment API latency increased to 2.8 seconds."`
   - Observe agent timeline: embedding generation → CockroachDB vector search → **3 memories retrieved** with **94% similarity match** (#INC-1042).
3. **Scene 3 — Evidence & Human Approval (1:15 - 2:00):**
   - Inspect the historical root cause (*Connection pool exhaustion*) and previous resolution (*Scale pool 50 → 100*).
   - Click **[Approve Remediation]**.
4. **Scene 4 — AWS Lambda Execution & Verification (2:00 - 2:30):**
   - Watch real-time AWS Lambda execution logs.
   - Observe P95 latency recovering from **2800ms to 48ms**.
5. **Scene 5 — Operational Memory Learning (2:30 - 3:00):**
   - Show notification: **"🧠 CockroachDB Memory Updated"**.
   - Explain how future similar incidents will now have even higher confidence.

---

## ⚙️ Local Development & Quickstart

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation
```bash
# Clone repository
git clone https://github.com/example/ops-memory-ai.git
cd ops-memory-ai

# Install dependencies
npm install

# Start full-stack development server (binds to http://localhost:3000)
npm run dev
```

### Environment Variables (`.env`)
```env
COCKROACH_DATABASE_URL=postgresql://user:password@cluster-name.cockroachlabs.cloud:26257/opsmemory?sslmode=verify-full
COCKROACH_MCP_URL=https://mcp.cockroachdb.cloud/v1/servers/opsmemory
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0
LAMBDA_FUNCTION_NAME=ops-memory-remediation
OPSMEMORY_MODE=demo
```

---

## 🚢 Deployment Guide (Deploy Anywhere)

### Option 1: Deploy to Vercel (Recommended for Serverless)
This repository is configured with `vercel.json` and a serverless Express `/api` handler.

1. Push this project to GitHub/GitLab.
2. Go to [Vercel Dashboard](https://vercel.com/new) and click **"Add New..." → "Project"**.
3. Import your repository.
4. Set the Framework Preset to **Vite** (Build Command: `npm run build`, Output Directory: `dist`).
5. (Optional) Add your environment variables in the Vercel Project Settings.
6. Click **Deploy**.

Alternatively, via the **Vercel CLI**:
```bash
npm i -g vercel
vercel
```

---

### Option 2: Deploy to Railway / Render / Fly.io (Recommended for Full-Stack Containers)
Because this app contains both the React frontend and the Express backend bundled in `dist/server.cjs`:

#### **Railway**:
1. Connect your GitHub repo to [Railway.app](https://railway.app).
2. Railway will automatically detect the `Dockerfile` or `package.json`.
3. Set `PORT=3000` (or leave default).
4. Click **Deploy**.

#### **Render**:
1. Go to [Render Dashboard](https://dashboard.render.com) and choose **"New Web Service"**.
2. Select your repository.
3. Choose **Node** environment:
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm start`
4. Click **Create Web Service**.

---

### Option 3: Deploy with Docker
You can run the multi-stage production Docker container anywhere:

```bash
# Build the Docker image
docker build -t opsmemory-ai .

# Run container on port 3000
docker run -p 3000:3000 opsmemory-ai
```

---

### Option 4: Deploy to Google Cloud Run
```bash
gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/opsmemory-ai
gcloud run deploy opsmemory-ai --image gcr.io/YOUR_PROJECT_ID/opsmemory-ai --platform managed --port 3000 --allow-unauthenticated
```

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](./LICENSE) file for details.
#   o p s M e m o r y  
 