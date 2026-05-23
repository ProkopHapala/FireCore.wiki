## AI model Comparisons / Leaderboards

* [lmarena.ai](https://lmarena.ai/)
* [LLM Leaderboard by artificialanalysis.ai ](https://artificialanalysis.ai/)
* [SWE-bench](https://www.swebench.com/) 
* [Aider LLM Leaderboards](https://aider.chat/docs/leaderboards/)
    [Architect](https://aider.chat/2024/09/26/architect.html)

## Free API providers

* MetaCentrum 
   * https://metavo.metacentrum.cz/export/sites/meta/cs/seminars/Seminar2025/UzivatelskySeminar-AI-2025-Hejtmanek.pdf
   * https://metavo.metacentrum.cz/cs/news/vypadek_2026_0003.html
   * https://docs.cerit-sc.cz/en/docs/ai-as-a-service/introduction
   * https://docs.cerit-sc.cz/en/docs/ai-as-a-service/llm-integration
 

## Good Local Models
* [Science: Intern-S2-Preview](https://huggingface.co/internlm/Intern-S2-Preview)
  * [Intern-S2-Preview Chat](https://chat-staging.intern-ai.org.cn/)
  * https://github.com/InternLM/Intern-S1

## Cost Effective Models

## AI Coding Rules / Workglow
* [Andrej Karphathy CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md)
* [How Claude Code works in large codebases: Best practices and where to start](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start)

## To Do

* Make hierarchical `AGENTS.md` in sub-folder
* Use OpenCode with local LLM (LMstudi) to build documentation
* User Hermes with local LLM to build documentation





## Coding Tools / Agents

  * [OpenCode](https://opencode.ai/docs/)
  * [CodeBuff](https://www.codebuff.com/)
  * [Zed](https://zed.dev/)
  * [NanoClaw](https://nanoclaw.dev/)
  * [Hermes Agent](https://hermes-agent.nousresearch.com/) 

## Context Building

* [aider: Building a better repository map with tree sitter](https://aider.chat/2023/10/22/repomap.html)
* [Tree-sitter](https://github.com/tree-sitter/py-tree-sitter) 
  * [Python Bindings for Tree Sitter with All Languages](https://github.com/grantjenks/py-tree-sitter-languages)


## Chat platforms

* [ChatGPT/OpenAI](https://openai.com/index/chatgpt/)
* [Claude/Anthropic](https://openai.com/index/chatgpt/)
* [Gemini/Google](https://gemini.google.com/app)
* [Grok/xAI](https://grok.com/)

* [Qwen](https://chat.qwen.ai/)
* [GLM/Z.ai]()
* [Kimi/]()
* [DeepSeek](https://chat.deepseek.com/)
* [Mistral](https://chat.mistral.ai/chat)

* [Cerebras](https://inference.cerebras.ai/)
* [sambanova](https://cloud.sambanova.ai/playground)
* [Groq](https://chat.groq.com/)
 

## RAG for Coding

* [Mistral RAG docs](https://docs.mistral.ai/guides/rag/)
* [ generative-ai/code_rag.ipynb : Code RAG - Reuse your already created codebase to generate more code](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/gemini/use-cases/retrieval-augmented-generation/code_rag.ipynb)
* [Improving Retrieval Performance in RAG Pipelines with Hybrid Search](https://towardsdatascience.com/improving-retrieval-performance-in-rag-pipelines-with-hybrid-search-c75203c2f2f5)
* [Implementing RAG in Refact.ai AI Coding Assistant](https://medium.com/@refact_ai/implementing-rag-in-refact-ai-ai-coding-assistant-79e98b359a83)
* [Hybrid search: RAG for real-life production-grade applications](https://medium.com/etoai/hybrid-search-rag-for-real-life-production-grade-applications-e1e727b3965a)
* [CodeRAG-Bench: Can Retrieval Augment Code Generation?](https://code-rag-bench.github.io/)
   * [github : CodeRAG-Bench](https://github.com/code-rag-bench/code-rag-bench)
* [Exploring the Combination of Full-Text Index with Cohere’s Reranker for RAG over a Knowledge Graph.](https://medium.com/@m.maguga-darbinian/exploring-the-combination-of-full-text-index-with-coheres-reranker-for-rag-over-a-knowledge-graph-e0a54e89a177)
* [Code Generation using Retrieval Augmented Generation + LangChain](https://medium.com/@rubenszimbres/code-generation-using-retrieval-augmented-generation-langchain-861e3c1a1a53)
* [Building Hybrid Search Platforms: Combining Vector and Full-Text Search in RAG Pipelines](https://vectorize.io/building-hybrid-search-platforms-combining-vector-and-full-text-search-in-rag-pipelines/)
* [https://python.langchain.com/docs/tutorials/local_rag/](https://python.langchain.com/docs/tutorials/local_rag/)
* [Advanced RAG techniques part 2: Querying and testing](https://www.elastic.co/search-labs/blog/advanced-rag-techniques-part-2)
* [youtube : RAG for Code Generation, an AI Hacker Cup example](https://www.youtube.com/watch?v=cObBj2UpWK8&list=TLGGa50WdZ_j2wIwOTExMjAyNA)
* [youtube : Local GraphRAG with LLaMa 3.1 - LangChain, Ollama & Neo4j](https://www.youtube.com/watch?v=nkbyD4joa0A&t=106s)

## PDF to Text
* [Docling](https://github.com/DS4SD/docling) 
  * [Fahd Mirza : Docling - IBM Library to Make Documents AI Ready - Install and Test Locally](https://www.youtube.com/watch?v=9gDJ6PhvVck&t=530s)
  * [perplexity:docling](https://www.perplexity.ai/search/there-should-be-some-pdf-to-te-3HeTRNs0TyidfP3Edki.aA)
  * [Kimi2: How to use docling](https://www.kimi.com/share/d2lce12nae7967c34edg)
install
```
pip install "docling[vlm]" # pulls the Nougat weights
```
run
```
docling --pipeline vlm --enrich-formula --to md --image-export-mode referenced   Vivace_paralel_triangular_matrix_GPU_nvr-2011-001.pdf
```


## AI Literature research
* [Ai2 OpenScholar: Scientific literature synthesis with retrieval-augmented language models](https://allenai.org/blog/openscholar)
  * [](https://openscholar.allen.ai/)

## AI Agents and scrapers
* [autogen / magentic-one ](https://github.com/microsoft/autogen/tree/main/python/packages/autogen-magentic-one)
   * [AICodeKing: Microsoft's Magentic One: This FREE AI AGENT can CONTROL BROWSER, DO CODING & MORE!](https://www.youtube.com/watch?v=w7MLNN8MH0o)


