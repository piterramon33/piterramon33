I build AI applications that can be checked, and the Azure infrastructure they run on.

Most projects here ship with tests, an evaluation set or a CI gate, so the results are measured instead of assumed.

## Featured

**Azure infrastructure**

- [azure-lab](https://github.com/piterramon33/azure-lab): 10 Azure projects in Terraform, from high availability across 3 zones to AKS, hub-and-spoke and a landing zone. 3 deployed, 16 CI checks, real deployment problems documented.
- [rag-azure](https://github.com/piterramon33/rag-azure): RAG over your own documents on Azure, with hybrid search on Azure AI Search.

**RAG and retrieval**

- [production-rag-api](https://github.com/piterramon33/production-rag-api): RAG API with streaming answers, Redis caching, tracing and evaluation in CI.
- [rag-retrieval-lab](https://github.com/piterramon33/rag-retrieval-lab): RAG built to be measured, with BM25 and dense hybrid search.
- [graph-rag](https://github.com/piterramon33/graph-rag): question answering over a knowledge graph with Claude, with local and global search.
- [multimodal-rag](https://github.com/piterramon33/multimodal-rag): RAG for PDFs with tables, charts and images.
- [rag-evaluation-dashboard](https://github.com/piterramon33/rag-evaluation-dashboard): golden test set, LLM-judge scoring, run comparison and a CI release gate.

**Agents and evaluation**

- [agent-orchestrator](https://github.com/piterramon33/agent-orchestrator): plan, act and reflect agents on LangGraph and Claude, with typed tools, memory and human approvals.
- [langgraph-multiagent-failures](https://github.com/piterramon33/langgraph-multiagent-failures): a planner, three parallel workers and a judge, with seven scenarios that show how multi-agent runs fail.
- [eval-dataset-generator](https://github.com/piterramon33/eval-dataset-generator): production logs turned into a reviewed eval set and a regression gate.
- [text-to-sql-guardrails](https://github.com/piterramon33/text-to-sql-guardrails): natural-language questions turned into safe, read-only, auditable SQL.

**Fine-tuning**

- [lora-finetuning-pipeline](https://github.com/piterramon33/lora-finetuning-pipeline): end-to-end QLoRA pipeline, from dataset cleaning to 4-bit loading and LoRA adapters.
- [support-ticket-router](https://github.com/piterramon33/support-ticket-router): a small open model fine-tuned with LoRA to route banking support tickets.

**For small businesses** (in Spanish)

- [romaneo-erp](https://github.com/piterramon33/romaneo-erp): ERP for a meat processing plant, with till, stock by lot, traceability, cold rooms and HACCP. [Live demo](https://romaneo.pedromramon.com), 30 tests in CI.
- [invoice-guardrails](https://github.com/piterramon33/invoice-guardrails): Claude reads Argentine invoices and plain code checks every number.
- [distribuidora-mcp](https://github.com/piterramon33/distribuidora-mcp): MCP server for a fictional food distributor.
- [reorder-planner](https://github.com/piterramon33/reorder-planner): per-product demand forecasts and reorder quantities for a distributor.

## Tools

Python · TypeScript · Terraform · Azure · GitHub Actions · Claude API · LangGraph · FastAPI · React · PostgreSQL · Redis
