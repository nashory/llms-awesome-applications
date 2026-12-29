<div align="center">

# llms-awesome-applications

**A curated list of awesome LLM applications, systems, papers, and products.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
![Last Commit](https://img.shields.io/github/last-commit/nashory/llms-awesome-applications)
![Stars](https://img.shields.io/github/stars/nashory/llms-awesome-applications?style=social)

</div>

> **Only awesome is awesome. This is a curation, not a collection.**
>
> This list is about what LLMs are *used for*: assistants, agents, coding tools, RAG systems,
> research workflows, domain applications, and production platforms. Model-only releases,
> benchmark-only papers, prompt dumps, and thin wrappers are out of scope unless they changed how
> people build or use LLM applications.

Last reviewed: **2026-06**.

🏷 **Legend:** 📄 paper · 💻 code · 🌐 product/demo · 🧪 eval/benchmark · 📝 blog/docs

🤝 Contributions welcome — see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

-----

## The landmark papers that I respect

These are not all "applications", but they created the application patterns that matter.

| Work | Venue | Year | Why it matters | Links |
|:--|:--:|:--:|:--|:--|
| Attention Is All You Need | NeurIPS | 2017 | The transformer substrate under modern LLM applications. | [📄](https://arxiv.org/abs/1706.03762) |
| Language Models are Few-Shot Learners (GPT-3) | NeurIPS | 2020 | Made general-purpose promptable applications plausible. | [📄](https://arxiv.org/abs/2005.14165) |
| Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | NeurIPS | 2020 | The canonical RAG paper; still the default pattern for grounded apps. | [📄](https://arxiv.org/abs/2005.11401) |
| Low-Rank Adaptation of Large Language Models (LoRA) | ICLR | 2022 | Made application-specific adaptation cheaper and widely reproducible. | [📄](https://arxiv.org/abs/2106.09685) [💻](https://github.com/microsoft/LoRA) |
| Training Language Models to Follow Instructions with Human Feedback | NeurIPS | 2022 | Instruction following turned LLMs into usable products. | [📄](https://arxiv.org/abs/2203.02155) |
| Chain-of-Thought Prompting Elicits Reasoning in Large Language Models | NeurIPS | 2022 | Popularized reasoning traces as an application interface. | [📄](https://arxiv.org/abs/2201.11903) |
| ReAct: Synergizing Reasoning and Acting in Language Models | ICLR | 2023 | The cleanest early recipe for tool-using agents. | [📄](https://arxiv.org/abs/2210.03629) [💻](https://github.com/ysymyth/ReAct) |
| Toolformer: Language Models Can Teach Themselves to Use Tools | NeurIPS | 2023 | A landmark for API/tool-augmented LLM behavior. | [📄](https://arxiv.org/abs/2302.04761) |
| Tree of Thoughts: Deliberate Problem Solving with Large Language Models | NeurIPS | 2023 | Brought search over reasoning paths into LLM application design. | [📄](https://arxiv.org/abs/2305.10601) [💻](https://github.com/princeton-nlp/tree-of-thought-llm) |
| Generative Agents: Interactive Simulacra of Human Behavior | UIST | 2023 | A landmark application of LLMs to believable agent societies. | [📄](https://arxiv.org/abs/2304.03442) [🌐](https://reverie.herokuapp.com/arXiv_Demo/) |
| Reflexion: Language Agents with Verbal Reinforcement Learning | NeurIPS | 2023 | Popularized self-reflection loops for agents. | [📄](https://arxiv.org/abs/2303.11366) [💻](https://github.com/noahshinn/reflexion) |

<sub><a href="#contents">↑ back to Contents</a></sub>

-----

## Contents

<details>
<summary><b>Click to expand the table of contents</b> — or press <kbd>command</kbd>/<kbd>ctrl</kbd> + <kbd>F</kbd>.</summary>

+ [Product-defining assistants and answer engines](#product-defining-assistants-and-answer-engines)
+ [Companions, voice, and conversational AI](#companions-voice-and-conversational-ai)
+ [Agent frameworks and autonomous workflows](#agent-frameworks-and-autonomous-workflows)
+ [Coding and software engineering](#coding-and-software-engineering)
+ [Retrieval, knowledge work, and RAG](#retrieval-knowledge-work-and-rag)
+ [Enterprise search, customer support, and vertical SaaS](#enterprise-search-customer-support-and-vertical-saas)
+ [Data analysis, notebooks, and finance](#data-analysis-notebooks-and-finance)
+ [Research, science, and medicine](#research-science-and-medicine)
+ [Education and tutoring](#education-and-tutoring)
+ [Legal, policy, and document review](#legal-policy-and-document-review)
+ [Creative work, UI generation, and media](#creative-work-ui-generation-and-media)
+ [Browser use, web automation, and web data](#browser-use-web-automation-and-web-data)
+ [Agent and application benchmarks](#agent-and-application-benchmarks)
+ [Local, private, and self-hosted LLM apps](#local-private-and-self-hosted-llm-apps)
+ [Production platforms, evals, and guardrails](#production-platforms-evals-and-guardrails)
+ [High-signal references](#high-signal-references)

</details>

-----

## Product-defining assistants and answer engines

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| ChatGPT | Product | 2022 | The product that made LLM applications mainstream. | [🌐](https://openai.com/index/chatgpt/) |
| Claude | Product | 2023 | Strong long-context, writing, coding, and computer-use centered assistant experience. | [🌐](https://claude.ai/) |
| Gemini | Product | 2023 | Google-scale assistant spanning search, Workspace, mobile, and multimodal use. | [🌐](https://gemini.google.com/) |
| Perplexity | Product | 2022 | One of the clearest answer-engine products: search + citations + conversational follow-up. | [🌐](https://www.perplexity.ai/) |
| NotebookLM | Product | 2023 | Source-grounded research notebook with unusually strong UX for personal corpora. | [🌐](https://notebooklm.google/) |
| Microsoft Copilot | Product | 2023 | A large-scale enterprise assistant embedded across Windows, Edge, and Microsoft 365. | [🌐](https://copilot.microsoft.com/) |
| Poe | Product | 2023 | A polished multi-model consumer interface and bot marketplace. | [🌐](https://poe.com/) |
| WebGPT | Paper | 2021 | Early, influential demonstration of browsing-assisted question answering with citations. | [📄](https://arxiv.org/abs/2112.09332) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Companions, voice, and conversational AI

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Character.AI | Product | 2022 | The breakout consumer product for character-driven LLM conversations. | [🌐](https://character.ai/) |
| Pi | Product | 2023 | A defining early example of a warm, voice-friendly personal AI companion. | [🌐](https://pi.ai/) |
| ElevenLabs Conversational AI | Product | 2024 | Strong production voice-agent stack from a leading AI audio company. | [🌐](https://elevenlabs.io/conversational-ai) |
| Hume AI EVI | Product | 2024 | Emotion-aware voice interface pushing beyond text-first assistant UX. | [🌐](https://www.hume.ai/) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Agent frameworks and autonomous workflows

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| LangChain | Framework | 2022 | The most influential general-purpose LLM app and agent framework. | [💻](https://github.com/langchain-ai/langchain) [📝](https://python.langchain.com/) |
| LangGraph | Framework | 2024 | A practical graph/state-machine layer for reliable long-running agents. | [💻](https://github.com/langchain-ai/langgraph) [📝](https://langchain-ai.github.io/langgraph/) |
| Semantic Kernel | Framework | 2023 | Microsoft's durable orchestration framework for enterprise agentic apps. | [💻](https://github.com/microsoft/semantic-kernel) |
| Pydantic AI | Framework | 2024 | Typed, Pythonic agent framework with production-grade ergonomics. | [💻](https://github.com/pydantic/pydantic-ai) |
| AutoGen | Framework | 2023 | Microsoft Research's influential multi-agent conversation framework. | [📄](https://arxiv.org/abs/2308.08155) [💻](https://github.com/microsoft/autogen) |
| CrewAI | Framework | 2023 | Popular role-based agent orchestration with approachable production ergonomics. | [💻](https://github.com/crewAIInc/crewAI) |
| AutoGPT | Project | 2023 | The viral project that made autonomous GPT agents a mainstream builder category. | [💻](https://github.com/Significant-Gravitas/AutoGPT) |
| BabyAGI | Project | 2023 | Historical minimal task-creation/task-execution loop that shaped early agent experiments. | [💻](https://github.com/yoheinakajima/babyagi) |
| MetaGPT | Framework | 2023 | Multi-agent "software company" framing with structured roles and SOPs. | [📄](https://arxiv.org/abs/2308.00352) [💻](https://github.com/FoundationAgents/MetaGPT) |
| CAMEL | Framework | 2023 | Influential communicative-agent framework for role-playing and agent societies. | [📄](https://arxiv.org/abs/2303.17760) [💻](https://github.com/camel-ai/camel) |
| ChatDev | Project | 2023 | Memorable end-to-end multi-agent software development demo. | [📄](https://arxiv.org/abs/2307.07924) [💻](https://github.com/OpenBMB/ChatDev) |
| OpenAI Swarm | Educational framework | 2024 | Lightweight handoff/orchestration examples from OpenAI's solutions team. | [💻](https://github.com/openai/swarm) |
| Voyager | Paper/project | 2023 | A standout lifelong-learning agent in Minecraft using skill libraries and self-improvement. | [📄](https://arxiv.org/abs/2305.16291) [💻](https://github.com/MineDojo/Voyager) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Coding and software engineering

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| GitHub Copilot | Product | 2021 | The first massively adopted LLM developer tool. | [🌐](https://github.com/features/copilot) |
| Evaluating Large Language Models Trained on Code (Codex) | Paper | 2021 | The paper behind the first wave of production code copilots. | [📄](https://arxiv.org/abs/2107.03374) |
| Cursor | Product | 2023 | The canonical AI-native IDE experience for many developers. | [🌐](https://cursor.com/) |
| Claude Code | Product | 2025 | Strong terminal-native coding agent integrated with modern agent workflows. | [📝](https://docs.anthropic.com/en/docs/claude-code/overview) |
| Devin | Product | 2024 | The product that made autonomous software engineering agents concrete for industry. | [🌐](https://devin.ai/) |
| Replit Agent | Product | 2024 | End-to-end app creation and deployment inside a browser IDE. | [🌐](https://replit.com/ai) |
| Windsurf | Product | 2024 | Popular agentic IDE experience built around multi-file codebase edits. | [🌐](https://windsurf.com/) |
| Aider | Project | 2023 | Excellent terminal pair-programmer with git-aware editing loops. | [💻](https://github.com/Aider-AI/aider) |
| Continue | Project | 2023 | Open-source, model-flexible coding assistant for IDEs and CI checks. | [💻](https://github.com/continuedev/continue) |
| Tabby | Project | 2023 | Self-hosted AI coding assistant for teams that need private deployment. | [💻](https://github.com/TabbyML/tabby) |
| OpenHands | Project | 2024 | Open-source autonomous software engineering agent with a full developer workspace. | [💻](https://github.com/OpenHands/OpenHands) |
| SWE-agent | Paper/project | 2024 | Strong open baseline for issue-to-patch software engineering agents. | [📄](https://arxiv.org/abs/2405.15793) [💻](https://github.com/SWE-agent/SWE-agent) |
| SWE-bench | Benchmark | 2023 | The benchmark that made real GitHub issue resolution the target. | [📄](https://arxiv.org/abs/2310.06770) [💻](https://github.com/swe-bench/SWE-bench) |
| GPT Engineer | Project | 2023 | Historical precursor to natural-language-to-codebase app builders. | [💻](https://github.com/AntonOsika/gpt-engineer) |
| AlphaCode | Paper | 2022 | Landmark competitive-programming system using large-scale generation and filtering. | [📄](https://arxiv.org/abs/2203.07814) [📝](https://deepmind.google/discover/blog/competitive-programming-with-alphacode/) |
| AlphaCode 2 | Report | 2023 | A later high-performing competitive-programming agent built on Gemini. | [📄](https://storage.googleapis.com/deepmind-media/AlphaCode2/AlphaCode2_Tech_Report.pdf) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Retrieval, knowledge work, and RAG

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| LlamaIndex | Framework | 2022 | The leading data framework for document agents, indexes, and RAG apps. | [💻](https://github.com/run-llama/llama_index) |
| Haystack | Framework | 2019 | Mature production-oriented pipelines for search, RAG, and question answering. | [💻](https://github.com/deepset-ai/haystack) |
| GraphRAG | Project | 2024 | Popularized graph-based RAG for corpora where relationships matter. | [💻](https://github.com/microsoft/graphrag) [📝](https://microsoft.github.io/graphrag/) |
| DSPy | Framework | 2023 | Treats prompts and pipelines as optimizable programs, not static strings. | [📄](https://arxiv.org/abs/2310.03714) [💻](https://github.com/stanfordnlp/dspy) |
| DocsGPT | Project | 2023 | Practical private document assistant and enterprise-search app. | [💻](https://github.com/arc53/DocsGPT) |
| Quivr | Project | 2023 | A popular opinionated RAG product template for private knowledge bases. | [💻](https://github.com/QuivrHQ/quivr) |
| Unstructured | Project | 2022 | Core document ETL infrastructure for turning messy files into LLM-ready chunks. | [💻](https://github.com/Unstructured-IO/unstructured) |
| MarkItDown | Project | 2024 | Extremely useful file-to-Markdown converter for LLM ingestion. | [💻](https://github.com/microsoft/markitdown) |
| Jina Reader | Project | 2024 | Dead-simple URL-to-LLM-readable-text service. | [💻](https://github.com/jina-ai/reader) [🌐](https://r.jina.ai/) |
| Sec Insights | App example | 2024 | A real full-stack LlamaIndex app for security filings and financial research. | [💻](https://github.com/run-llama/sec-insights) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Enterprise search, customer support, and vertical SaaS

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Glean | Product | 2019 | The clearest enterprise-search-to-AI-assistant success story. | [🌐](https://glean.com/) |
| Hebbia | Product | 2020 | High-signal vertical AI product for knowledge work over complex documents. | [🌐](https://www.hebbia.ai/) |
| Intercom Fin | Product | 2023 | One of the strongest real-world customer-support LLM deployments. | [🌐](https://www.intercom.com/fin) |
| Sierra | Product | 2024 | High-profile customer-service agent platform focused on action, not just chat. | [🌐](https://sierra.ai/) |
| Decagon | Product | 2023 | Customer-support AI agent platform with strong enterprise adoption signal. | [🌐](https://decagon.ai/) |
| Notion AI | Product | 2023 | Mainstream productivity app embedding LLM writing and knowledge workflows. | [🌐](https://www.notion.com/product/ai) |
| Salesforce Agentforce | Product | 2024 | Major enterprise CRM platform shift toward deployable AI agents. | [🌐](https://www.salesforce.com/agentforce/) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Data analysis, notebooks, and finance

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| ChatGPT Advanced Data Analysis | Product | 2023 | Made code-executing data analysis accessible to non-programmers. | [🌐](https://openai.com/index/chatgpt/) |
| Open Interpreter | Project | 2023 | Natural-language interface for local computer tasks and code execution. | [💻](https://github.com/openinterpreter/open-interpreter) |
| Jupyter AI | Project | 2023 | Brings chat, generation, and notebook-aware assistance into JupyterLab. | [💻](https://github.com/jupyterlab/jupyter-ai) |
| OpenBB | Project | 2021 | Open financial data terminal increasingly useful as an agent/data substrate. | [💻](https://github.com/OpenBB-finance/OpenBB) |
| PandasAI | Project | 2023 | Natural-language analysis layer over pandas/dataframes. | [💻](https://github.com/Sinaptik-AI/pandas-ai) |
| Data Formulator | Project | 2023 | Microsoft Research system for AI-assisted data visualization authoring. | [💻](https://github.com/microsoft/data-formulator) [📄](https://arxiv.org/abs/2309.10094) |
| Sheet Copilot | Paper | 2023 | A representative spreadsheet agent that manipulates tables through natural language. | [📄](https://arxiv.org/abs/2305.19308) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Research, science, and medicine

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Elicit | Product | 2022 | One of the strongest research-assistant products for literature review workflows. | [🌐](https://elicit.com/) |
| Consensus | Product | 2022 | Search and synthesis interface specialized for scientific claims. | [🌐](https://consensus.app/) |
| SciSpace | Product | 2022 | Practical paper reading, explanation, and literature-workflow assistant. | [🌐](https://typeset.io/) |
| PaperQA / PaperQA2 | Project | 2023 | Strong open-source RAG agent for answering questions over scientific papers. | [📄](https://arxiv.org/abs/2312.07559) [💻](https://github.com/Future-House/paper-qa) |
| ChemCrow | Paper/project | 2023 | A chemistry agent that combines LLM reasoning with expert tools. | [📄](https://arxiv.org/abs/2304.05376) [💻](https://github.com/ur-whitelab/chemcrow-public) |
| Med-PaLM | Paper | 2022 | Landmark medical QA/instruction-tuned LLM work. | [📄](https://arxiv.org/abs/2212.13138) |
| AMIE | Paper | 2024 | Research-grade diagnostic dialogue system evaluated against clinicians. | [📄](https://arxiv.org/abs/2401.05654) |
| GeneGPT | Paper/project | 2023 | Shows LLMs using biomedical tools like NCBI Web APIs for genomics tasks. | [📄](https://arxiv.org/abs/2304.09667) [💻](https://github.com/ncbi/GeneGPT) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Education and tutoring

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Khanmigo | Product | 2023 | The most visible LLM tutoring product with a pedagogy-first design. | [🌐](https://www.khanmigo.ai/) |
| Duolingo Max | Product | 2023 | A polished example of LLM-powered language practice and explanations. | [🌐](https://blog.duolingo.com/duolingo-max/) |
| ChatGPT Edu | Product | 2024 | Institution-focused deployment pattern for learning, teaching, and campus workflows. | [🌐](https://openai.com/index/introducing-chatgpt-edu/) |
| Generative AI for Beginners | Course/project | 2023 | A widely used practical curriculum for building LLM applications. | [💻](https://github.com/microsoft/generative-ai-for-beginners) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Legal, policy, and document review

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Harvey | Product | 2022 | The breakout vertical LLM application for legal work. | [🌐](https://www.harvey.ai/) |
| CoCounsel | Product | 2023 | Legal AI assistant for document review, research, and drafting workflows. | [🌐](https://legal.thomsonreuters.com/en/c/cocounsel) |
| Lexis+ AI | Product | 2023 | Major legal-research platform integrating answer generation and drafting. | [🌐](https://www.lexisnexis.com/en-us/products/lexis-plus-ai.page) |
| LegalBench | Benchmark | 2023 | The most cited benchmark suite for legal reasoning tasks. | [📄](https://arxiv.org/abs/2308.11462) [💻](https://github.com/HazyResearch/legalbench) |
| Contract Understanding Atticus Dataset (CUAD) | Dataset/benchmark | 2021 | Important foundation for contract review automation. | [📄](https://arxiv.org/abs/2103.06268) [💻](https://github.com/TheAtticusProject/cuad) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Creative work, UI generation, and media

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| v0 by Vercel | Product | 2023 | A polished prompt-to-UI product with real developer adoption. | [🌐](https://v0.dev/) |
| Lovable | Product | 2023 | One of the strongest prompt-to-app builder experiences. | [🌐](https://lovable.dev/) |
| Bolt.new | Product | 2024 | Browser-based full-stack app generation with a live development environment. | [🌐](https://bolt.new/) |
| Screenshot-to-Code | Project | 2023 | Simple, viral, useful UI reconstruction from screenshots. | [💻](https://github.com/abi/screenshot-to-code) |
| Galileo AI | Product | 2022 | Early productized UI generation from natural language. | [🌐](https://www.usegalileo.ai/) |
| Sudowrite | Product | 2021 | Durable LLM-native creative writing assistant. | [🌐](https://www.sudowrite.com/) |
| Jasper | Product | 2021 | One of the first scaled LLM copywriting and marketing-workflow products. | [🌐](https://www.jasper.ai/) |
| Runway Gen-3 / Gen-4 | Product | 2024 | Strong example of language-guided creative video generation in production. | [🌐](https://runwayml.com/) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Browser use, web automation, and web data

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Browser Use | Project | 2024 | The most popular open-source layer for web automation by AI agents. | [💻](https://github.com/browser-use/browser-use) |
| Skyvern | Project | 2023 | Practical browser workflow automation using LLMs and vision. | [💻](https://github.com/Skyvern-AI/skyvern) |
| Firecrawl | Project | 2024 | Clean API for turning websites into LLM-ready data at scale. | [💻](https://github.com/firecrawl/firecrawl) |
| Crawl4AI | Project | 2024 | Open-source crawler/scraper designed around LLM ingestion. | [💻](https://github.com/unclecode/crawl4ai) |
| OpenAI Operator | Product | 2025 | A mainstream browser-using agent product for completing tasks on the web. | [🌐](https://openai.com/index/introducing-operator/) |
| Anthropic Computer Use | Product/API | 2024 | Landmark commercial API for computer-control agents. | [📝](https://www.anthropic.com/news/3-5-models-and-computer-use) |
| WebVoyager | Paper/project | 2024 | Strong benchmark and agent baseline for real-world web navigation. | [📄](https://arxiv.org/abs/2401.13919) [💻](https://github.com/MinorJerry/WebVoyager) |
| Mind2Web | Dataset/benchmark | 2023 | Influential web-agent dataset for generalist task execution. | [📄](https://arxiv.org/abs/2306.06070) [💻](https://github.com/OSU-NLP-Group/Mind2Web) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Agent and application benchmarks

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| GAIA | Benchmark | 2023 | Strong benchmark for general AI assistants that need tools and multi-step reasoning. | [📄](https://arxiv.org/abs/2311.12983) |
| AgentBench | Benchmark | 2023 | Early broad benchmark for evaluating LLMs as agents across environments. | [📄](https://arxiv.org/abs/2308.03688) |
| WebArena | Benchmark | 2023 | Realistic web environment for autonomous agents. | [📄](https://arxiv.org/abs/2307.13854) [💻](https://github.com/web-arena-x/webarena) |
| BrowserGym | Benchmark/toolkit | 2024 | Practical Gym-style environment for web-agent evaluation. | [💻](https://github.com/ServiceNow/BrowserGym) |
| tau-bench | Benchmark | 2024 | Evaluates tool-agent-user interaction in realistic domain workflows. | [📄](https://arxiv.org/abs/2406.12045) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Local, private, and self-hosted LLM apps

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Ollama | Project | 2023 | The default local-model UX for many developers. | [💻](https://github.com/ollama/ollama) |
| llama.cpp | Project | 2023 | The crucial local inference engine that brought LLMs to consumer hardware. | [💻](https://github.com/ggml-org/llama.cpp) |
| vLLM | Project | 2023 | High-throughput open serving engine for production LLM inference. | [📄](https://arxiv.org/abs/2309.06180) [💻](https://github.com/vllm-project/vllm) |
| Open WebUI | Project | 2023 | The most popular self-hosted chat UI for Ollama/OpenAI-compatible APIs. | [💻](https://github.com/open-webui/open-webui) |
| AnythingLLM | Project | 2023 | Polished local-first agent and document-chat workspace. | [💻](https://github.com/Mintplex-Labs/anything-llm) |
| LibreChat | Project | 2023 | Mature self-hosted multi-model ChatGPT-style app with agents and enterprise features. | [💻](https://github.com/danny-avila/LibreChat) |
| LobeChat / LobeHub | Project | 2023 | Polished open-source multi-model chat and agent interface. | [💻](https://github.com/lobehub/lobehub) |
| NextChat | Project | 2023 | Lightweight cross-platform AI assistant UI. | [💻](https://github.com/ChatGPTNextWeb/NextChat) |
| text-generation-webui | Project | 2023 | A long-running local LLM desktop/web playground. | [💻](https://github.com/oobabooga/textgen) |
| GPT4All | Project | 2023 | Early and accessible local chatbot ecosystem for non-specialists. | [💻](https://github.com/nomic-ai/gpt4all) |
| Jan | Project | 2023 | Local-first ChatGPT-style desktop app. | [💻](https://github.com/menloresearch/jan) |
| LM Studio | Product | 2023 | Polished local LLM desktop product with a broad user base. | [🌐](https://lmstudio.ai/) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## Production platforms, evals, and guardrails

| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Dify | Platform | 2023 | Production-ready workflow/agent/RAG platform with strong adoption. | [💻](https://github.com/langgenius/dify) |
| Flowise | Platform | 2023 | Popular visual builder for LLM workflows and agents. | [💻](https://github.com/FlowiseAI/Flowise) |
| LiteLLM | Infrastructure | 2023 | Practical gateway for routing, budgeting, logging, and provider abstraction. | [💻](https://github.com/BerriAI/litellm) |
| Portkey | Infrastructure | 2023 | Open AI gateway with routing, guardrails, and observability. | [💻](https://github.com/Portkey-AI/gateway) [🌐](https://portkey.ai/) |
| Prompt Flow | Platform | 2023 | Microsoft framework for prototyping, evaluating, and deploying LLM apps. | [💻](https://github.com/microsoft/promptflow) |
| n8n | Platform | 2019 | Workflow automation platform with increasingly strong AI-agent integration. | [💻](https://github.com/n8n-io/n8n) |
| Composio | Infrastructure | 2024 | Tool integrations, auth, and managed action layer for agents. | [💻](https://github.com/ComposioHQ/composio) |
| OpenAI Cookbook | Examples | 2020 | Still one of the highest-signal practical references for API-based apps. | [💻](https://github.com/openai/openai-cookbook) |
| OpenAI Evals | Evaluation | 2023 | Early open framework for evaluating LLM systems. | [💻](https://github.com/openai/evals) |
| Ragas | Evaluation | 2023 | Focused evaluation toolkit for RAG quality. | [💻](https://github.com/vibrantlabsai/ragas) |
| DeepEval | Evaluation | 2023 | Developer-friendly LLM evaluation framework. | [💻](https://github.com/confident-ai/deepeval) |
| Phoenix | Observability | 2023 | Strong open-source observability/evaluation stack for LLM apps. | [💻](https://github.com/Arize-ai/phoenix) |
| TruLens | Evaluation | 2022 | Useful tracing and evaluation framework for LLM experiments. | [💻](https://github.com/truera/trulens) |
| Giskard | Evaluation | 2021 | Testing and evaluation library for LLM agents and ML systems. | [💻](https://github.com/Giskard-AI/giskard-oss) |
| Guardrails | Guardrails | 2023 | Structured validation and guardrails for LLM outputs. | [💻](https://github.com/guardrails-ai/guardrails) |
| Langfuse | Observability | 2023 | Popular open-source tracing, prompt management, and evaluation platform. | [💻](https://github.com/langfuse/langfuse) |
| Helicone | Observability | 2023 | Lightweight open-source LLM observability and experimentation platform. | [💻](https://github.com/Helicone/helicone) [🌐](https://www.helicone.ai/) |
| LangSmith | Observability | 2023 | Widely used tracing, evaluation, and monitoring product for LangChain-style apps. | [🌐](https://www.langchain.com/langsmith) |
| MLflow | Platform | 2018 | Broad AI engineering platform now covering agents, LLM evals, and deployment. | [💻](https://github.com/mlflow/mlflow) |
| NeoMundi Agentic Metrology | Evaluation tool | 2026 | Compare recorded model observations between repeated n8n missions using a versioned local example. | [💻](https://github.com/neomundi-io/n8n-nodes-neomundi) |

<sub><a href="#contents">↑ back to Contents</a></sub>

## High-signal references

| Reference | Why it is useful | Links |
|:--|:--|:--|
| Lilian Weng: LLM Powered Autonomous Agents | Still one of the best conceptual maps for agent systems. | [📝](https://lilianweng.github.io/posts/2023-06-23-agent/) |
| Anthropic: Building Effective Agents | Practical, clear advice on when to use workflows vs agents. | [📝](https://www.anthropic.com/engineering/building-effective-agents) |
| OpenAI Cookbook | Concrete implementation recipes, not just API snippets. | [💻](https://github.com/openai/openai-cookbook) |
| Full Stack Deep Learning: LLM Bootcamp | Strong application-focused learning material. | [📝](https://fullstackdeeplearning.com/llm-bootcamp/) |
| Chip Huyen: Designing Machine Learning Systems / AI Engineering posts | Practical production perspective for AI apps. | [📝](https://huyenchip.com/blog/) |
| Latent Space | High-signal industry writing and interviews around AI engineering. | [📝](https://www.latent.space/) |

<sub><a href="#contents">↑ back to Contents</a></sub>

-----

## Curation notes

This list intentionally leaves out many famous models and many fine projects. A work belongs here
only if it shaped an application category, is genuinely useful to builders, or is a standout example
of LLMs solving real tasks in a domain.
