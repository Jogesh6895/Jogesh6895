![Jogesh Kumar Ghadai, Technical Lead. Python, agentic AI and cloud platforms. The sales agent routes calls to technical support or pricing.](assets/voice-routing.svg)

I'm **Jogesh Kumar Ghadai**, a technical lead in Bengaluru with **8+ years** in software engineering. I build Python services and AI agents. I've led teams of **3–4 engineers** through design reviews, implementation and deployment.

[LinkedIn](https://www.linkedin.com/in/jogesh-kumar-ghadai/) · [All repositories](https://github.com/Jogesh6895?tab=repositories)

## What I've shipped

- **AI automation** · I co-developed a custom OpenRouter node for n8n and an agent that migrated **about 340 workflows** to it.
- **Cloud infrastructure** · I used KEDA autoscaling to cut cloud costs by **80%** for the Kubernetes workloads I worked on.
- **Data platforms** · I led a live migration from Redis to Apache Doris **without downtime**. I also built Airflow pipelines that load data into BigQuery.

## Explore my projects

| Project | A good place to start |
| --- | --- |
| [Voice sales assistant](https://github.com/Jogesh6895/ai-voice-sales-assistant) | See how a LiveKit sales agent [hands off a call](https://github.com/Jogesh6895/ai-voice-sales-assistant/blob/c19cd15512d9b3ed41e9909bd6c7e4fee0ec3845/src/agents.py#L109-L137) to pricing or technical support. |
| [AI user research assistant](https://github.com/Jogesh6895/ai-user-research-assistant) | Follow the [LangGraph workflow](https://github.com/Jogesh6895/ai-user-research-assistant/blob/1413fef119aa2a9aec7ecbc14a02552142aa8f26/src/workflow.py#L34-L55) from generated personas through simulated interviews to a summary of findings. |
| [RAG document assistant](https://github.com/Jogesh6895/rag-document-assistant) | Explore local search with FAISS and Ollama. See how the [retrieval chain](https://github.com/Jogesh6895/rag-document-assistant/blob/bc471385642e0fcf5686bd2cc3e7ffd5bad497d5/src/retrieval/rag_chain.py#L110-L124) uses chat history to rephrase a follow-up question. |
| [Flight booking with MCP](https://github.com/Jogesh6895/mcp-server-client-examples) | Inspect [async booking tools](https://github.com/Jogesh6895/mcp-server-client-examples/blob/8bd57f4558f6742618d89cce03c01c0b4b856b31/src/server/tools/booking_tools.py#L18-L137) that search sample flights and manage reservations in memory. |
| [FastAPI on Kubernetes](https://github.com/Jogesh6895/host-api-kubernetes) | Trace an [HTML endpoint](https://github.com/Jogesh6895/host-api-kubernetes/blob/f2690a1f9a7022d646fed39aeda38b889d9bde08/main.py#L18-L30) from Python to its [Kubernetes deployment](https://github.com/Jogesh6895/host-api-kubernetes/blob/f2690a1f9a7022d646fed39aeda38b889d9bde08/kubectl_deployment/deployment.yaml). |
| [Argo job processing](https://github.com/Jogesh6895/argo-workflow-load-consume-monitor) | See how independently scheduled workflows [consume Redis jobs](https://github.com/Jogesh6895/argo-workflow-load-consume-monitor/blob/624bce6b1b8f92acc0c124e6ed41de0c1089b80b/workflows/redis_job_consumer_workflow/redis_job_consumer.py#L22-L40) and check weekly status keys. |

## Two engineering decisions

**When can a search skip the vector database?** My [ChromaDB example](https://github.com/Jogesh6895/chromadb-rag-system-python/blob/7ff076bb2b8e05b77c7a9a72d003de96dd0c525c/src/query/engine.py#L78-L97) checks Redis first. A cache hit returns the saved results before the vector search runs.

**Which agents can work in parallel?** In my [Google ADK example](https://github.com/Jogesh6895/agentic-design-pattern-projects/blob/c6baf9d3880a8910b5587997c0beb9e288125f31/3_2_parallelization_google_adk.py#L62-L129), three researchers work independently. A final agent combines their findings once all three finish.

**Certifications** : 
- Claude Certified Architect – Professional
- Google Cloud Generative AI Leader
