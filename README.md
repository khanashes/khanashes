<p align="center">
  <img src="./observatory.svg" width="100%" alt="Hamza Khan — Engineering the layer beneath intelligence. Backend architecture, AI infrastructure and reliability." />
</p>

<p align="center">
  <strong>Senior Backend Engineer &nbsp;·&nbsp; AI Infrastructure &nbsp;·&nbsp; Open-source Contributor</strong>
</p>
<p align="center">
  <a href="#engineering-in-numbers">Impact</a> &nbsp; / &nbsp;
  <a href="#selected-work">Work</a> &nbsp; / &nbsp;
  <a href="#experience">Experience</a> &nbsp; / &nbsp;
  <a href="#research--writing">Research</a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/hamza-khan-b589b5139">LinkedIn</a> &nbsp; / &nbsp;
  <a href="mailto:hamzaashes@gmail.com">Email</a>
</p>

> I am interested less in what happens when a system works, and more in what happens when it doesn't. A timeout, a partial failure, a lost message, a model that runs out of memory — these are architecture problems long before they become incidents.

For over six years, I've built backend systems in production, primarily with Python. My focus is now the infrastructure that makes AI useful beyond a demo: efficient retrieval, isolated execution, recoverable workflows and systems people can actually operate.

## Engineering in numbers

<table width="100%">
<tr>
<td align="center" width="33%"><h2>80–90%</h2><strong>Fewer context tokens</strong><br/><sub>Local code-retrieval experiments</sub></td>
<td align="center" width="33%"><h2>650 → 114 MB</h2><strong>Model footprint</strong><br/><sub>Voice identification optimization</sub></td>
<td align="center" width="34%"><h2>16 → 7 s</h2><strong>Repeat inference</strong><br/><sub>Voice identification optimization</sub></td>
</tr>
</table>

<sub>Figures are from my own project measurements and are specific to the tested workloads, not independent or universal benchmarks.</sub>

## Open source: from contribution to recognition

<table width="100%">
<tr>
<td align="center" width="32%"><a href="https://oss.imagine.art/cert/IA-2026-T50-28EAF255"><img src="https://oss.imagine.art/badge/khanashes.svg" alt="ImagineArt Top 50 Certified" /></a></td>
<td><h3>ImagineArt · Top 50 Certified · #47</h3><p>My first open-source milestone: contributing edge-case fixes to <a href="https://github.com/imagine-art/CreativeWorkshop-for-Agents">CreativeWorkshop for Agents</a>, an open-source creative toolkit for AI agents.</p><a href="https://oss.imagine.art/cert/IA-2026-T50-28EAF255">Verify certificate</a> &nbsp; · &nbsp; December 2026</td>
</tr>
</table>

| Merged contribution | What changed |
| :--- | :--- |
| [#1142 — ImageHash](https://github.com/imagine-art/CreativeWorkshop-for-Agents/pull/1142) | Reject multi-frame photo-mosaic targets rather than silently misprocessing them. |
| [#1137 — Scikit-image](https://github.com/imagine-art/CreativeWorkshop-for-Agents/pull/1137) | Validate multi-frame inputs before image processing begins. |

## Selected work

### AI systems laboratory

<table width="100%">
<tr><td width="50%" valign="top"><h3>Local code intelligence</h3><p>A retrieval layer for coding agents that indexes repositories locally, combines semantic and lexical search, reranks matches and gives the model a smaller, more relevant context.</p><code>RAG</code> <code>BM25</code> <code>Embeddings</code> <code>Cross-encoder</code></td><td width="50%" valign="top"><h3>Resumable agent execution</h3><p>Exploring Firecracker microVMs as isolated agent runtimes, using snapshots to pause and resume execution instead of starting every task cold.</p><code>Firecracker</code> <code>MicroVMs</code> <code>Snapshots</code></td></tr>
<tr><td valign="top"><h3>Voice identification</h3><p>Reducing the cost of speaker inference by optimizing model size, worker memory, container footprint and repeat-inference latency.</p><code>Python</code> <code>PyTorch</code> <code>Inference</code></td><td valign="top"><h3>FlowMesh</h3><p>A unified event fabric exploring cache, work queues and event streams behind a shared interface, with infrastructure and debugging as first-class concerns.</p><a href="https://github.com/khanashes/flowmesh">Explore the repository</a></td></tr>
</table>

<details>
<summary><strong>Inside the code-retrieval architecture</strong> — click to expand</summary>

```mermaid
flowchart LR
    A[Repository] --> B[Local index]
    B --> C[Semantic retrieval]
    B --> D[BM25 retrieval]
    Q[Agent query] --> C
    Q --> D
    C --> E[Cross-encoder reranker]
    D --> E
    E --> F[Relevant code context]
    F --> G[Coding agent]
```

The objective is not to feed an agent everything. It is to give it the smallest useful context, with the right evidence, at the right time.

</details>

### Production systems

| Domain | Engineering focus |
| :--- | :--- |
| **Telehealth analytics** | Multi-tenant APIs, asynchronous data ingestion, PostgreSQL and ClickHouse analytics, sensitive-data handling and reliable background processing. |
| **Clinical workflows** | Clinical intake, registration and insurance flows, tenant isolation, permission boundaries and integration with downstream healthcare systems. |
| **Clinic platform** | Architecture spanning patient and doctor applications, staff portals, APIs and data-access controls. |

## Experience

| Period | Role & scope |
| :--- | :--- |
| **2022 — Present** | **IgnisHealth · Software Engineer**<br/>Backend architecture for US telehealth and clinical products; healthcare integrations, workflow reliability, tenant-aware data systems and LLM workflows. |
| **2020 — 2022** | **InvoZone · Software Engineer**<br/>Backend engineering, Python services, API development and production delivery. |
| **2020** | **Taleemabad · Engineering Intern**<br/>Beginning of my professional software engineering journey. |
| **2020** | **BS Software Engineering** |

## Research & writing

#### When AI writes the code, who understands the system?

My writing explores the hidden costs of AI-assisted development: conventional technical debt, declining shared understanding, and lost architectural intent. I'm particularly interested in turning these concepts into actionable code-review and engineering tools.

[Read my article on the Triple Debt Model and scanner](https://www.linkedin.com/pulse/your-codebase-accumulating-three-debts-simultaneously-hamza-khan-ld4kf)

<details>
<summary><strong>What I'm investigating next</strong></summary>

- Retrieval systems that preserve relevant context while reducing inference overhead.
- Recoverable, sandboxed agent runtimes with explicit state and lifecycle management.
- Engineering workflows that guard against cognitive and intent debt, not merely code defects.
- Reliability patterns for AI agents: retries, isolation, idempotency, timeouts and reproducibility.

</details>

## The stack, by responsibility

| Layer | Technologies |
| :--- | :--- |
| **Application** | Python · Django · DRF · FastAPI · Flask · Celery |
| **Data & events** | PostgreSQL · ClickHouse · Redis · MySQL · Kafka |
| **Cloud & runtime** | Docker · Kubernetes · AWS · GCP · GitHub Actions · Nginx |
| **AI infrastructure** | RAG · PyTorch · Semantic search · BM25 · Firecracker · MCP |
| **Product integration** | TypeScript · React · Angular · Next.js · React Native |

## Let's build something worth maintaining.

I enjoy hard backend problems, ambiguous architecture decisions, and products that need to become more reliable as they grow. Outside engineering, you'll usually find me reading about physics, philosophy, or the things we haven't figured out yet.

<p align="center"><a href="https://www.linkedin.com/in/hamza-khan-b589b5139"><strong>Connect on LinkedIn</strong></a> &nbsp; · &nbsp; <a href="mailto:hamzaashes@gmail.com"><strong>Send an email</strong></a> &nbsp; · &nbsp; <a href="https://github.com/khanashes?tab=repositories"><strong>Explore my repositories</strong></a></p>

<p align="center"><sub>Built deliberately. Maintained with curiosity.</sub></p>
