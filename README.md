<picture>
  <source media="(max-width: 650px)" srcset="assets/workshop-small.svg">
  <img src="assets/workshop.svg" width="100%" alt="Jogesh Kumar Ghadai, Technical Lead in Bengaluru, India. Python backends and agentic AI.">
</picture>

I’m a **Technical Lead at InfoVision** with **8+ years** in software engineering. I build Python APIs, AI agents and data pipelines. I’ve led teams of **3–4 engineers** and mentored developers through code reviews and design discussions.

[Portfolio](https://jogeshghadai.pages.dev/) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/jogesh-kumar-ghadai/) &nbsp; · &nbsp; [All repositories](https://github.com/Jogesh6895?tab=repositories)

## <img src="assets/section0.svg" alt="" width="22" height="22"> &nbsp;What I’ve shipped

- **Workflow automation** · I co-developed an OpenRouter node for n8n and built an agent that migrated **about 340 workflows** to it.
- **Customer support** · I built FastMCP tools for a RAG system so support agents could query database tables, policy documents and FAQs in natural language.
- **Incident research** · I deployed a multi-agent system with Google ADK and LangChain that grounded answers in Confluence incident reports and external search results.
- **AI usage reporting** · I helped consolidate Apache Airflow tasks to track how teams across the organization used AI tools.
- **Cloud costs** · I cut costs by **80%** for the Kubernetes workloads I scaled with KEDA. I tracked queue depth and pod health in Grafana.
- **Data migration** · I led a live migration from Redis to Apache Doris with **zero downtime**.

## <img src="assets/section1.svg" alt="" width="22" height="22"> &nbsp;Inside my projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Jogesh6895/ai-user-research-assistant"><picture><source media="(max-width: 760px)" srcset="assets/interviews-small.svg"><img width="100%" src="assets/interviews.svg" alt="LangGraph runs simulated interviews with generated personas and summarizes the findings."></picture></a>
<h3><a href="https://github.com/Jogesh6895/ai-user-research-assistant">Simulated interviews</a></h3>
<p>The <a href="https://github.com/Jogesh6895/ai-user-research-assistant/blob/1413fef119aa2a9aec7ecbc14a02552142aa8f26/src/workflow.py#L138-L151">LangGraph router</a> decides when to stop interviewing simulated users and summarize the findings.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Jogesh6895/rag-document-assistant"><picture><source media="(max-width: 760px)" srcset="assets/retrieval-small.svg"><img width="100%" src="assets/retrieval.svg" alt="A follow-up question triggers retrieval and a local answer with FAISS and Ollama."></picture></a>
<h3><a href="https://github.com/Jogesh6895/rag-document-assistant">Local RAG</a></h3>
<p>The <a href="https://github.com/Jogesh6895/rag-document-assistant/blob/bc471385642e0fcf5686bd2cc3e7ffd5bad497d5/src/retrieval/rag_chain.py#L110-L124">retrieval chain</a> uses chat history to clarify follow-up questions before searching local documents.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Jogesh6895/mcp-rss-feed-searcher"><picture><source media="(max-width: 760px)" srcset="assets/feeds-small.svg"><img width="100%" src="assets/feeds.svg" alt="A FastMCP server searches RSS feeds and returns grouped results."></picture></a>
<h3><a href="https://github.com/Jogesh6895/mcp-rss-feed-searcher">RSS search with MCP</a></h3>
<p>One <a href="https://github.com/Jogesh6895/mcp-rss-feed-searcher/blob/main/src/mcp_server.py#L169-L215">FastMCP tool</a> searches all registered RSS feeds and groups matches by source.</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Jogesh6895/argo-workflow-load-consume-monitor"><picture><source media="(max-width: 760px)" srcset="assets/queue-small.svg"><img width="100%" src="assets/queue.svg" alt="An Argo producer enqueues jobs in Redis and a worker removes them."></picture></a>
<h3><a href="https://github.com/Jogesh6895/argo-workflow-load-consume-monitor">Redis job queues</a></h3>
<p>Argo runs producers and <a href="https://github.com/Jogesh6895/argo-workflow-load-consume-monitor/blob/624bce6b1b8f92acc0c124e6ed41de0c1089b80b/workflows/redis_job_consumer_workflow/redis_job_consumer.py#L22-L40">workers</a> on separate schedules. A monitor checks completion in Redis.</p>
</td>
</tr>
</table>

## <img src="assets/section2.svg" alt="" width="22" height="22"> &nbsp;More code to explore

- **Parallel agents** · [Three Google ADK agents](https://github.com/Jogesh6895/agentic-design-pattern-projects/blob/c6baf9d3880a8910b5587997c0beb9e288125f31/3_2_parallelization_google_adk.py#L62-L129) run at once. A fourth combines their findings.
- **Voice handoffs** · A [LiveKit sales agent](https://github.com/Jogesh6895/ai-voice-sales-assistant/blob/c19cd15512d9b3ed41e9909bd6c7e4fee0ec3845/src/agents.py#L109-L137) transfers a call to pricing or technical support.
- **Cached retrieval** · [Checking Redis first](https://github.com/Jogesh6895/chromadb-rag-system-python/blob/7ff076bb2b8e05b77c7a9a72d003de96dd0c525c/src/query/engine.py#L78-L97) lets a repeated query skip the ChromaDB search.
- **API deployment** · Follow a [FastAPI endpoint](https://github.com/Jogesh6895/host-api-kubernetes/blob/f2690a1f9a7022d646fed39aeda38b889d9bde08/main.py#L18-L30) into its [Kubernetes deployment](https://github.com/Jogesh6895/host-api-kubernetes/blob/f2690a1f9a7022d646fed39aeda38b889d9bde08/kubectl_deployment/deployment.yaml).

## Certifications and recognition

- [Claude Certified Architect – Professional](https://www.credly.com/badges/d9a1140b-f0d6-4b98-917a-8c15a8663ea1/public_url) · Anthropic · December 2026
- [Generative AI Leader](https://www.credly.com/badges/d3137388-cb41-4b17-8c02-1143806581e3/public_url) · Google Cloud · March 2026
- [MTA: Introduction to Programming Using Python](https://www.credly.com/badges/ec3db476-0f24-464b-a3dd-009514c90caa) · Microsoft · February 2019
- **Budding Star** · InfoVision · November 2026
- **Best Troubleshooter** · Mindfire Digital LLP · Awarded twice (December 2023 and January 2025) for resolving critical production incidents.
