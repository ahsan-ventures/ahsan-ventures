### Hi, I'm Ahsan Rehman

**Applied AI Scientist & Forward-Deployed Tech Lead** turning enterprise AI agents from Friday demos into reliable Monday production systems.

I write **[Demo to Prod](https://ahsanrehman.substack.com)** (`ahsanrehman.substack.com`), a technical newsletter covering control planes, multi-turn evals, adversarial RAG, production guardrails, and live multi-cloud benchmarks.

---

#### Core Rule: *The agent reasons. Code decides.*

- **Control Planes Over Prompt Tweaks:** Silent routers, typed server-side state across mid-task digressions, and deterministic `before_tool_gate` write locks.
- **3-Layer Agent Evals:** Every regression checks tool traces, reply text, **and** post-run database state rather than vibes or text-only LLM-as-judge scores.
- **Multi-Cloud Agent Architecture:** Live end-to-end reference builds and benchmarks across **Salesforce Agentforce**, **AWS (Bedrock + Strands + Guardrails + DynamoDB + CDK)**, **Google Cloud (ADK + FastMCP + Cloud Run + Firestore + OTel + Terraform)**, and **Microsoft Azure (Azure OpenAI + Content Safety Prompt Shields + Cosmos DB Serverless + Bicep)**.
- **Production Scale:** 10+ years in enterprise AI & data science across regulated banking, telecom, and voice AI (scaled from 500 to 1M+ users, 1,000+ release-gating evals, 3 peer-reviewed IEEE/ACM papers).

---

#### Featured Open-Source Pattern
- **[before-tool-gate](https://github.com/ahsan-ventures/before-tool-gate):** Zero-dependency Python implementation of the 15-line deterministic write gate (identity injection, `prepare -> confirm` locks, hard-bound arguments, turn-boundary guards) with drop-in adapters for OpenAI/Azure, AWS Strands, Google ADK, and LangGraph.

#### Live Field Notes on *Demo to Prod*
- **Issue #1:** [A Newer Frontier Model Blocked a Customer's Card Without a "Yes"](https://ahsanrehman.substack.com/p/a-newer-frontier-model-blocked-a) (Why prompt tweaks regressed `25/30 -> 24/30` and the 15-line gate that hit `55/55`.)
- **Issue #2:** [Upgrading Our RAG Chunker Hit 100% Accuracy. Then Stale Fee Leaks Went Up.](https://ahsanrehman.substack.com/p/upgrading-our-rag-chunker-hit-100) (Why table chunking amplified a retired 2025 fee schedule and how four lifecycle gates hit `0` stale leaks and `0.92 MRR`.)
- **Issue #3:** [One Banking Agent, Four Clouds: What Actually Broke on Agentforce, AWS, Google Cloud, and Azure](https://ahsanrehman.substack.com/p/one-banking-agent-four-clouds-what) (6 live models, AWS Bedrock Guardrails vs. Azure Prompt Shields, 4 live atomic DB locks, and a 24x model cost gap.)
- **Issue #4:** [Turning On Guardrails Broke 4 of Our 55 Tests in 106 Milliseconds](https://ahsanrehman.substack.com/p/turning-on-guardrails-broke-4-of) (Live AWS Bedrock Guardrails vs. Azure Prompt Shields across 108 banking turns + HTTP 400 session recovery.)
- **Issue #5:** [When a $0.0026 Model Beats a $0.061 Model (And Why LLM Confidence Scores Lie)](https://ahsanrehman.substack.com/p/when-a-00026-model-beats-a-0061-model) (24x model routing economics, UI interrupts vs. voice/WhatsApp channels, and strict JSON enum classifiers.)

#### Live 4-Cloud Verification Snapshot (Same 55-Case Banking Suite)

| Cloud | Atomic Write Lock (Live) | Live Guardrail / Telemetry | Models Benchmarked (8 High-Stakes Cases) |
| --- | --- | --- | --- |
| **Salesforce** | Apex `FOR UPDATE` row lock | Einstein Trust Layer + Agent Script | GPT-4.1 vs. GPT-5.6 Luna (`44/46` vs. `36/46` without code gate) |
| **AWS (`us-east-1`)** | DynamoDB `ConditionExpression` | Bedrock Guardrails (`55/55`, `300ms` med) | Claude Sonnet 4.6 (`8/8`, `$0.0417`) · Nova Pro (`7/8`, `$0.0082`) |
| **Google Cloud (`us-central1` + `global`)** | Firestore `@transactional` `PESSIMISTIC` (`337ms`) | OTel `conversation_id` -> Cloud Trace | Gemini 3.8 Flash (`8/8`, `$0.0106`) · Gemini 4 Neon (`8/8`, `$0.0614`) |
| **Microsoft Azure (`eastus2`)** | Cosmos DB Serverless ETag HTTP `412` (`257ms`) | Prompt Shields F0 (`55/55` Run 1, `104ms` med) | GPT-4.1-mini (`8/8`, `$0.00256`) · GPT-4.1 Regional (`7/8`, `$0.0124`) |

#### Connect
[Substack (Demo to Prod)](https://ahsanrehman.substack.com) · [LinkedIn](https://www.linkedin.com/in/ahsanrehmans) · [Medium](https://medium.com/@ahsanrehman) · [X](https://x.com/s_ahsanrehman)
