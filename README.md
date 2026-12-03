# NovaMart Enterprise Multi-Agent Customer Support System

[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-blue.svg)](https://www.python.org/)
[![Strands Agents SDK](https://img.shields.io/badge/Strands-Agents%20SDK-orange.svg)](https://github.com/strands-agents/sdk-python)
[![Amazon Bedrock AgentCore](https://img.shields.io/badge/AWS-Bedrock%20AgentCore-232F3E.svg)](https://aws.amazon.com/bedrock/agentcore/)
[![Evaluation Score](https://img.shields.io/badge/Automated%20Eval-120%2F120%20(100%25)-brightgreen.svg)](#verification--results)

An enterprise-grade multi-agent customer support and RAG architecture built with the **Strands Agents SDK** and deployed on **Amazon Bedrock AgentCore**. The system orchestrates specialized AI agents across DynamoDB transactional data, parallel Amazon Bedrock Knowledge Bases, Bedrock Guardrails, AgentCore Session Memory, and end-to-end AWS X-Ray distributed tracing.

---

## System Architecture

```text
                        Customer Request
                               │
                     ┌─────────▼─────────┐
                     │ OrchestratorAgent │  (Claude Haiku 4.5 — fast routing & state)
                     └─────────┬─────────┘
                               │
       ┌───────────────────────┼───────────────────────┬───────────────────────┐
       ▼                       ▼                       ▼                       ▼
┌──────────────┐      ┌─────────────────┐      ┌──────────────┐      ┌────────────────────┐
│InventoryAgent│      │   PolicyAgent   │      │ RefundAgent  │      │ CommunicationAgent │
│  (DynamoDB)  │      │(Multi-Agent RAG)│      │  (DynamoDB)  │      │ (Final Synthesis)  │
└──────────────┘      └────────┬────────┘      └──────────────┘      └────────────────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
    ReturnsRetriever  ShippingRetriever  WarrantyRetriever
     (Bedrock KB 1)     (Bedrock KB 2)     (Bedrock KB 3)
              └───── Executed in PARALLEL ──────┘
```

## Core Components

| Component | Model / Service | Responsibility |
| :--- | :--- | :--- |
| OrchestratorAgent | us.anthropic.claude-haiku-4-5-20251001-v1:0 | Routes customer intents, initializes session state, and coordinates worker handoffs |
| InventoryAgent | us.anthropic.claude-sonnet-4-5-20250929-v1:0 | Retrieves order history, delivery status, and customer tier (Standard vs. Premium) from DynamoDB |
| PolicyAgent (RAG) | us.anthropic.claude-sonnet-4-5-20250929-v1:0 | Spawns 3 sub-agents concurrently via ThreadPoolExecutor to query Returns, Shipping, and Warranty KBs |
| RefundAgent | us.anthropic.claude-sonnet-4-5-20250929-v1:0 | Evaluates tier-based return windows (30 days Standard / 60 days Premium) and issues return references |
| CommunicationAgent | us.anthropic.claude-sonnet-4-5-20250929-v1:0 | Reads complete workflow context from DynamoDB and drafts empathetic customer-facing responses |
| Shared State Store | Amazon DynamoDB (WorkflowStateTable) | Persists session context across agents using optimistic locking (version conditional updates) |
| Enterprise Safety | Amazon Bedrock Guardrails (Published v1) | Enforces content filters, PII blocking/anonymization, profanity filters, and topic denial rules |
| Conversational Memory | Amazon Bedrock AgentCore Memory | Session-scoped SESSION_SUMMARY (summaryMemoryStrategy) with 7-day event retention |
| Observability | AWS X-Ray + Amazon CloudWatch Logs | 100% trace sampling across orchestrator-to-worker subsegments and INFO-level structured logs |

## Verification & Results

### 1. Automated End-to-End Evaluation (120/120 — 100%)
<img width="1389" height="914" alt="Screenshot 2026-12-03 151056" src="https://github.com/user-attachments/assets/7654fcc7-7e06-4608-8854-839452ebaca1" />


All unit, integration, guardrail, memory, multi-KB RAG, and observability checks pass with a full score (120/120 pts):

<!-- PASTE / DRAG-AND-DROP YOUR 120/120 TEST SCORE SCREENSHOT RIGHT BELOW THIS LINE -->

### 2. AWS X-Ray Distributed Service Map
<img width="1392" height="912" alt="Screenshot 2026-12-03 145633" src="https://github.com/user-attachments/assets/4a8d82cd-3daf-4b17-bdc1-9652ae38aa7f" />


End-to-end trace visualization in Amazon CloudWatch / AWS X-Ray (us-east-1), capturing the full call chain from Client -> NovaMart-Orchestrator -> Worker Agents (InventoryAgent, PolicyAgent, RefundAgent, CommunicationAgent) and parallel Bedrock Knowledge Base retrievers:

<!-- PASTE / DRAG-AND-DROP YOUR AWS X-RAY SERVICE MAP SCREENSHOT RIGHT BELOW THIS LINE -->

## Project Structure

```text
├── config.py
├── requirements.txt
├── .env.example
├── infrastructure/
├── src/
│   ├── agent_orchestrator.py
│   ├── agent_observability.py
│   ├── agent_utils.py
│   ├── agentcore_cli.py
│   └── bedrock_kb_retrieval.py
└── tests/
    └── test_agent.py
```

## Setup & Commands

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

python src/agent_orchestrator.py deploy
python src/agent_orchestrator.py test
python src/agent_orchestrator.py chat
python src/agent_orchestrator.py invoke "What is the return policy for premium customers?"
python tests/test_agent.py all
```
# Configure Environment Variables

## Copy Template

```bash
cp .env.example .env
```
## Required Keys
```codesnippet
AWS_REGION=us-east-1
RETURNS_KB_ID=<your-returns-kb-id>
SHIPPING_KB_ID=<your-shipping-kb-id>
WARRANTY_KB_ID=<your-warranty-kb-id>
AGENTCORE_RUNTIME_ARN=<your-agentcore-runtime-arn>
GUARDRAIL_ID=<your-bedrock-guardrail-id>
GUARDRAIL_VERSION=1
```

# Deploy & Run
## Deployment & Execution Commands
```bash
# Deploy Guardrail, AgentCore Runtime, Memory, and Observability
python src/agent_orchestrator.py deploy

# Run local test scenarios with live X-Ray tracing
python src/agent_orchestrator.py test

# Start interactive multi-agent terminal chat
python src/agent_orchestrator.py chat

# Invoke the deployed AgentCore HTTP Runtime
python src/agent_orchestrator.py invoke "What is the return policy for premium customers?"

# Run the full 120-point automated evaluation suite
python tests/test_agent.py all
```

## Author
- **Abhiram Sharma Ramakoti**
- GitHub: [https://github.com/ramakotiabhi](https://github.com/ramakotiabhi)
- LinkedIn: [https://linkedin.com/in/ramakoti-sharma099](https://linkedin.com/in/ramakoti-sharma099)
- Medium: [https://medium.com/@abhiramramakoti](https://medium.com/@abhiramramakoti)
