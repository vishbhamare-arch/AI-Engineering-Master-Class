# AI Engineering Masterclass Roadmap

## Curriculum

| Module | Focus | Status |
|---|---|---|
| M01 AI Fundamentals | LLM inference, tokens, attention, embeddings, prompting and model selection | In progress |
| M02 Advanced RAG | Ingestion, hybrid retrieval, reranking, citations, multi-hop and multimodal retrieval | Not started |
| M03 Model Adaptation | Instruction tuning, LoRA, QLoRA, dataset design and evaluation | Not started |
| M04 AI Agents | Tools, structured outputs, state, workflows and human approval | Not started |
| M05 Production Architecture | Harnesses, APIs, authorization, observability, reliability and deployment | Not started |
| M06 AI Evaluation | Ground truth, retrieval metrics, answer quality, regression and monitoring | Not started |
| M07 Domain-Specific AI | Legal, healthcare and fintech constraints and failure modes | Not started |
| Portfolio and interviews | Integrated systems and design reviews throughout | Not started |

## Learning path

```text
M01 Foundations
  └─ M02 Retrieval ── M03 Adaptation
          └────────── M04 Agents
                          └─ M05 Production
M06 Evaluation applies throughout
  └─ M07 Domain constraints → Integrated portfolio
```

## M01 lesson sequence

1. M01-L01 How Large Language Models Actually Work (completed)
2. M01-L02 Tokenization and context windows (completed)
3. M01-L03 Attention and transformers
4. M01-L04 Embeddings and vector search
5. M01-L05 Prompting and decoding
6. M01-L06 Model selection and API integration

## Recommended stack

Start with Python, its standard library, virtual environments, pytest and Git. Add FastAPI and Pydantic for service boundaries, PostgreSQL with pgvector for retrieval, and Docker for reproducible deployment when projects need them. Use a model provider SDK only when needed; keep credentials in environment variables. Consider PyTorch and Hugging Face PEFT for adaptation, and LangGraph for complex stateful workflows after a plain Python workflow becomes insufficient. Measure latency, quality and cost before adding infrastructure.

## Project strategy

Build incrementally using synthetic data. Start with document intelligence and an enterprise knowledge assistant, then add a domain adaptation experiment, a research assistant, legal contract analysis, agentic RAG, multimodal retrieval and an agent harness with a tool registry and state manager. Finish with an integrated domain-specific system. Each project gets requirements, an architecture diagram, runnable code, representative evaluation data, tests, metrics, deployment guidance and a README. Reuse components where useful and add techniques only when evaluation supports them.
