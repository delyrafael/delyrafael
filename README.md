# Dely Rafael Sefriansya

**AI Engineer.** I build LLM agents, RAG systems and computer-vision pipelines, and the
platform plumbing that puts them in production: gateways, auth, usage metering and deployment.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white)](https://linkedin.com/in/dely-rafael-sefriansya)

## What I work on

- **AI platform (work, closed source).** A platform of 50+ AI modules behind a single API
  gateway: LLM services, RAG question answering, object segmentation and background removal
  (SAM 3), media analysis, scheduling and dynamic pricing. I work across the stack: module
  design, Kong gateway and per-tenant API keys, usage metering, Docker deployment and QC.
- **LLM agents.** Multi-step agents with LangGraph: parallel reviewers, a grounding step that
  rejects claims the input does not support, and a human approval gate before any action.
- **Computer vision.** Real-time people counting from CCTV for digital billboards: detection,
  tracking, ReID-based de-duplication, attention and demographics.
- **Developer tooling.** Claude Code skills and plugins that automate real workflows,
  from feature specs to QC-verified code, and video-editing analysis.

## Selected projects

| Project | What it is | Stack |
|---|---|---|
| [stock-research-agent](https://github.com/delyrafael/stock-research-agent) | Multi-agent stock and crypto research: a supervisor and four parallel specialists on the Claude Agent SDK via OpenRouter, numbers computed in code, validated tool submissions, compliance filter; about 25 s and USD 0.02-0.05 per report | Claude Agent SDK, OpenRouter, Pydantic |
| [pr-review-agent](https://github.com/delyrafael/pr-review-agent) | LangGraph agent that reviews GitHub pull requests: parallel correctness, security and maintainability reviewers, a grounding step, a skeptical second pass and human approval before posting | LangGraph, Python |
| [regulasi-rag](https://github.com/delyrafael/regulasi-rag) | RAG over Indonesian consumer and data protection law with a labelled retrieval evaluation (BM25 vs dense vs hybrid vs reranker), per-claim article citations and a case study of the production RAG assistant it is modelled on | Python, e5 embeddings, BM25, OpenRouter |
| [idx-mcp](https://github.com/delyrafael/idx-mcp) | MCP server for Indonesia Stock Exchange data: quotes, history, technical indicators, fundamentals, IHSG and LQ45 as seven read-only tools | Python, MCP, httpx |
| [v-rea](https://github.com/delyrafael/v-rea) | Reverse-engineers a video's editing style into a style guide, timestamped breakdown and editing blueprint (Claude Code skill) | Python, ffmpeg, LLM |
| [supplier-risk-assessment](https://github.com/delyrafael/supplier-risk-assessment) | NLP risk scoring of suppliers from global news | Python, Transformers, Streamlit |
| [semiconductor-forecasting](https://github.com/delyrafael/semiconductor-forecasting) | Multivariate demand and price forecasting for GPU, RAM and SSD | XGBoost, Prophet, MLflow, Streamlit |
| [extract-all-file](https://github.com/delyrafael/extract-all-file) | Metadata extraction from images, video, audio and documents: faces, scenes, speech-to-text, moderation, summaries | Python, Gradio, multimodal models |

## Tools I use

**AI / ML:** LangGraph, LLM APIs (OpenRouter, OpenAI, Anthropic), RAG, Hugging Face
Transformers, SAM, YOLO, XGBoost, scikit-learn, MLflow

**Backend and infra:** Python, FastAPI, PostgreSQL, Docker, Kong, MinIO, Nginx, Linux

**Data and apps:** pandas, NumPy, Streamlit, Gradio
