# Multi-Agent Deep Research Assistant

A Python-based research assistant that uses specialized LLM agents to discover scientific literature, assess retrieved evidence, identify knowledge gaps, and generate an annotated reading list through iterative search.

## Motivation

Literature discovery often requires multiple rounds of searching, reviewing sources, and refining questions. This project explores how an agentic workflow can automate parts of that process while keeping intermediate decisions observable and sources available for human review. It was developed while exploring multi-agent research systems and has supported my medical LLM reliability research.

## Architecture

```mermaid
flowchart TD
    Q[Research question] --> P[Planner agent]
    P --> S[Search agent: Jina Search]
    S --> R[Reviewer agent]
    R --> M[Accumulated findings and knowledge gaps]
    M --> D{More search needed and rounds remaining?}
    D -->|Yes| P
    D -->|No| W[Writer agent]
    W --> O[Annotated reading list]
```

| Component | Responsibility |
| --- | --- |
| Planner | Generates up to five search queries per round using the question and previous findings. |
| Search | Executes queries against Jina Search and collects retrieved text. |
| Reviewer | Extracts structured findings, source metadata, relevance, confidence and remaining gaps. |
| Writer | Synthesizes accumulated findings into a Markdown reading list. |
| Orchestrator | Maintains research state, controls iteration and terminates the workflow. |

The current implementation uses explicit Python orchestration and Gemini 2.5 Flash for the planner, reviewer and writer. The search component executes HTTP requests rather than making independent LLM decisions.

## Engineering features

- **Iterative retrieval:** previous findings and gaps inform subsequent query generation.
- **Bounded execution:** the reviewer can request another round, subject to a configurable maximum (three by default).
- **Structured intermediate outputs:** reviewer responses are parsed as JSON and passed between stages.
- **Failure handling:** individual search failures are captured without aborting the entire search batch; malformed reviewer JSON produces a fallback result.
- **Observability:** Langfuse decorators trace workflow stages, with OpenInference instrumentation for Google GenAI calls.
- **Evidence-oriented synthesis:** prompts instruct agents to use retrieved sources, retain URLs and report confidence and relevance.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Python | Workflow orchestration and application logic |
| Google GenAI / Gemini 2.5 Flash | Planning, evidence review and synthesis |
| Jina Search API | External information retrieval |
| Langfuse | LLM workflow tracing |
| OpenInference | Google GenAI instrumentation |
| Requests | HTTP integration |
| python-dotenv | Environment configuration |

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/ashamatthews/deep-research-demo.git
cd deep-research-demo
python -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`.

### 2. Install dependencies

```bash
python -m pip install google-genai requests python-dotenv langfuse openinference-instrumentation-google-genai
```

### 3. Configure environment variables

Create a local `.env` file with your own credentials:

```dotenv
GOOGLE_API_KEY=your_google_api_key
JINA_API_KEY=your_jina_api_key
LANGFUSE_PUBLIC_KEY=your_langfuse_public_key
LANGFUSE_SECRET_KEY=your_langfuse_secret_key
LANGFUSE_BASE_URL=https://cloud.langfuse.com
```

Use the Langfuse endpoint appropriate to your account. Never commit real credentials or the local virtual environment.

### 4. Run the application

```bash
python multi_agent_app.py
```

The script contains an example research question in its main block. Modify that question to explore another topic. Alternatively, call the workflow from Python:

```python
from multi_agent_app import deep_research

report = deep_research(
    question="What approaches support iterative multi-agent scientific literature discovery?",
    max_rounds=3,
)
print(report)
```

The report is printed and saved to `annotated_reading_list.md` in the working directory (overwriting the previous report).

## Output

The generated reading list contains source titles, authors and publication years when available, URLs, summaries, relevance to the research question and model-assigned confidence levels. See [an example output](annotated_reading_list.md).

## Repository structure

```text
deep-research-demo/
├── multi_agent_app.py          # Agents, tools and orchestration
├── annotated_reading_list.md   # Example generated report
└── README.md                  # Project documentation
```

## Reliability and limitations

This is a research prototype, not a validated scientific or clinical decision-support system. Source-grounding instructions and confidence labels do not guarantee factual accuracy. Retrieved references and claims require independent human verification. The reviewer uses JSON parsing rather than strict schema validation; search is sequential, results may be duplicated, and the current workflow does not implement systematic citation traversal. The prompts currently emphasize multi-agent research literature and should be generalized for other domains. External API availability, costs and retrieval quality affect results.

## Future directions

- Generalize prompts and introduce configurable research domains.
- Add schema validation, source deduplication and citation verification.
- Introduce parallel retrieval, retries and rate-limit handling.
- Evaluate retrieval relevance, citation accuracy, coverage, latency and cost against a single-pass baseline.
- Add automated tests, dependency pinning and reproducible execution environments.

## References

- [PaSa: An LLM Agent for Comprehensive Academic Paper Search](https://arxiv.org/abs/2501.10120) — inspiration for iterative academic discovery.
- [Jina Search](https://jina.ai/) — retrieval service.
- [Google GenAI SDK](https://github.com/googleapis/python-genai) — model integration.
- [Langfuse](https://langfuse.com/) — tracing and observability.
- [OpenInference](https://github.com/Arize-ai/openinference) — instrumentation.

## Author

[Asha Matthews](https://github.com/ashamatthews) — software engineering, applied AI and trustworthy medical AI research.
