

## Update June 2025

 * Continue-dev because not updated (3rd party models not up-to-date) => uninstall 
 * Cody has free Claude 4 sonet
 *   



## AI model Comparisons / Leaderboards

* [lmarena.ai](https://lmarena.ai/)
* [LLM Leaderboard by artificialanalysis.ai ](https://artificialanalysis.ai/)
* [SWE-bench](https://www.swebench.com/) 
* [Aider LLM Leaderboards](https://aider.chat/docs/leaderboards/)
    [Architect](https://aider.chat/2024/09/26/architect.html)

![Screenshot_2025-01-27_20-16-41](https://github.com/user-attachments/assets/529ffa71-7cd9-46f5-a527-a715d0ee72dc)
![Screenshot_2025-01-27_20-15-43](https://github.com/user-attachments/assets/f25c3f15-264c-4803-84ea-2c6d2509861c)

## Chat platforms

* [Qwen](https://chat.qwen.ai/)
* [Mistral](https://chat.mistral.ai/chat)
* [ChatGPT](https://openai.com/index/chatgpt/)
* [Gemini](https://gemini.google.com/app)
* [Cerebras](https://inference.cerebras.ai/)
* [DeepSeek](https://chat.deepseek.com/)
* [Grok](https://grok.com/)
* [sambanova](https://cloud.sambanova.ai/playground)
* [Groq](https://chat.groq.com/)
   
## Free API providers

 * [Google Vertex](https://cloud.google.com/vertex-ai?hl=en) 
     * 300$ free credit for 3 month (150$ without credit card)
 * [Google Studio](https://aistudio.google.com/prompts/new_chat)
   * Gemini 1.5_002 Pro / Flash with generous [limits](https://ai.google.dev/pricing#1_5flash). Flash is super fast, Pro is quite good. Super big context window (1M tok)
     * Gemini 1.5_002 Pro   :   2 Req/min, 50 Req/day, 32,000 T/min
     * Gemini 1.5_002 Flash :  15 RPM, 1,500 Req/day,  1 million TPM
 * [Mistral](https://console.mistral.ai/) 
   * [AICodeKing: Mistral FREE API : This is the BEST FREE WAY to do AI CODING](https://www.youtube.com/watch?v=igE0X25bHcE)
   * Codestral API (unlimited rate limit)
   * Mistral 2 Large free api key (very generous rate limits) 
      * mistral-large-2407  1 Request/s,  500,000 T/minute,  1,000,000,000  T/month
* [GitHub marketplace](https://github.com/marketplace/models) 
  * GPT-4o and GPT-4o-mini seems to be free at the moment
    * [Developer Rate Limits](https://docs.github.com/en/github-models/prototyping-with-ai-models#rate-limits)
    * [AICodeKing: Github Models FREE API : AI Coding with GPT-4O for FULLY FREE](https://www.youtube.com/watch?v=Y4UuCmZFJZo)
* [hyperbolic](https://app.hyperbolic.xyz/models)
  * 10$ free creadit 
* [cerebras](https://cloud.cerebras.ai/)
    * Llama3.1-8B  ( 2204 T/s )
    * Llama3.1-70B ( 2525 T/s )
* [sambanova](https://cloud.sambanova.ai/)
   * Llama-3.1-8B   ( 1111.59 T/s )
   * Llama-3.1-70B  (  531.56 T/s )
   * Llama-3.1-405B (  124.95 T/s )
   * Llama-3.2-90B-Vision ( 606.06 T/s )
* [groq](https://console.groq.com/playground?model=llama-3.1-70b-versatile)
  * deepseek-r1-distill-llama-70b ( 279 T/s )
  * llama3-groq-70b-8192-tool-use-preview ( 313 T/s )
  * llama-3.1-70B-versatile ( 250 T/s )
  * llama-3.2-90b-vision-preview ( 202 T/s )

## Good Local Models

* [Codestral 25](https://mistral.ai/news/codestral-2501/) 
   * [good in Fill-in-middle](https://docs.mistral.ai/capabilities/code_generation/)
* [Phi-4 14B](https://techcommunity.microsoft.com/blog/aiplatformblog/introducing-phi-4-microsoft%E2%80%99s-newest-small-language-model-specializing-in-comple/4357090)
* [qwq 32B](https://qwenlm.github.io/blog/qwq-32b-preview/) 
* [qwen2.5-coder (0.5B, 1.5B, 3B, 7B, 14B, 32B)](https://qwenlm.github.io/blog/qwen2.5-coder-family/)
  * [ollama/qwen2.5-coder](https://ollama.com/library/qwen2.5-coder)
  * [aider leaderboards : ](https://aider.chat/docs/leaderboards/#contributing-benchmark-results) `Qwen2.5-Coder-32B-Instruct` beats `gpt-4o-2024-05-13` and `DeepSeek V2.5`, just behind `claude-3.5-sonnet&Haiku`
* [OpenCoder](https://github.com/OpenCoder-llm/OpenCoder-llm) - Best 8B coding model (November 2024)

### ollama

* [Dolphin3.0-R1-Mistral-24B](https://ollama.com/aia/Dolphin3.0-R1-Mistral-24B)
* [deepseek-r1](https://ollama.com/library/deepseek-r1)
   * 8b, 14b, 32b, 70b
* [phi4](https://ollama.com/library/phi4)
* [qwq](https://ollama.com/library/qwq)
* [deepscaler](https://ollama.com/library/deepscaler) - A fine-tuned version of Deepseek-R1-Distilled-Qwen-1.5B that surpasses the performance of OpenAI’s o1-preview with just 1.5B parameters on popular math evaluations.

## Cost Effective Models

* [qwen-2.5-coder-32b-instruct](https://openrouter.ai/qwen/qwen-2.5-coder-32b-instruct)
   * `DeepInfra  32,768 0.18/0.18 [$/Mtok I/O]  62.91 [tok/s] Latency 0.42s` 
* [DeepSeek-2.5-236b](https://openrouter.ai/deepseek/deepseek-chat) 
    * `DeepSeek  8,192  0.14/0.28 [$/Mtok I/O] 15.49 [tok/s]  Latency  1.10s`
    * [DeepSeek thinking model (like OpenAI's o1)](https://api-docs.deepseek.com/news/news1120) 
* [MiniMax-Text-01](https://www.minimaxi.com/en/news/minimax-01-series-2)
  * [AICodeKing:MiniMax-01: This OPENSOURCE Model HAS LONGEST 4M CONTEXT & BEATS OTHERS!]
(https://www.youtube.com/watch?v=NKnRPykTIJs)
  * MiniMax-Text-01 is a powerful language model with 456 billion total parameters, of which 45.9 billion are activated per token. To better unlock the long context capabilities of the model, MiniMax-Text-01 adopts a hybrid architecture that combines Lightning Attention, Softmax Attention and Mixture-of-Experts (MoE). 

## Coding Tools / Agents

* [Aider: blog](https://aider.chat/blog/)
* VS Code Extensions
  * [AI Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  * [Cody](https://sourcegraph.com/docs/cody/clients/install-vscode)
  * [https://www.continue.dev/](https://www.continue.dev/)
  * [Cline (Claude-dev)](https://github.com/cline/cline) 
  * [SuperMaven](https://supermaven.com/download#vscode) - code completion
* Editors
  * [PearAI](https://trypear.ai/)
  * [Zed](https://zed.dev/)
  * [AIDE](https://aide.dev/)
     * [youtube: FREE: AIDE Open Source AI IDE Cursor & Windsurf Alternative! ](https://www.youtube.com/watch?v=uLxxicS7dJ0)
  * [ codeium.com : windsurf ](https://codeium.com/windsurf)

### Aider Architect (more)

* [Aider.chat](https://aider.chat/)
* Reasonable Architect settings
   * Architect 
     * o1-preview  ( best scientific reasoning, good coding )
     * Claude-3.5-Sonet  ( good scientific reasoning, best coding, stic to format )
     * Gemini 1.5 Pro  ( Good scientific reasoning, Good Context window )
   * Coder - [Aider-coder : google-doc](https://docs.google.com/spreadsheets/d/1xuQ7ts29InEenQAXQRNmNu96Yv4JME1Safq7p1BP4xc/edit?usp=sharing)
     * GPT-4o via GitHub(Azure) - Fast, Good reasoning and coding (almost as Sonet)
     * GPT-4o-mini
     * DeepSeek ( good coding, but slow 16 T/s :-(  )
     * Gemini 1.5 Flash ( Fast, Decent coding )
     * Mistral Large ( decent coding and reasoning, almost free at low rate )
     * Grok beta ( 25$ free )
* Free Model Options
     * Fully Free (but with limits)
        * `aider --model github/gpt-4o`
        * `aider --model gemini/gemini-1.5-pro-002 --map-tokens 2048`
        * `aider --model gemini/gemini-1.5-flash-002 --map-tokens 2048`
        * `aider --model mistral/mistral-large-latest --map-tokens 2048`
        * `aider --model codestral/codestral-latest --map-tokens 2048`
        * `aider --model cerebras/llama3.1-70b`
     * cheap (but not fully free)
        * `aider --model openrouter/qwen/qwen-2.5-coder-32b-instruct`
        * `aider --model deepseek/deepseek-coder`
* [Aider: usage](https://aider.chat/docs/usage.html)
     * Architect Model Options
        * [Separating code reasoning and editing](https://aider.chat/2024/09/26/architect.html)
        * Claude 3.5 sonet
          * `aider --architect --sonnet  --editor-model deepseek/deepseek-coder`
          * `aider --architect --sonnet  --editor-model openrouter/qwen/qwen-2.5-coder-32b-instruct`
          * `aider --architect --sonnet  --editor-model github/gpt-4o`
          * `aider --architect --sonnet  --editor-model github/gpt-4o-mini`
          * `aider --architect --sonnet  --editor-model mistral/mistral-large-latest` 
          * `aider --architect --sonnet  --editor-model codestral/codestral-latest` 
          * `aider --architect --sonnet  --editor-model gemini/gemini-1.5-flash-002` 
        * GPT-4o
           * `aider --architect --model github/gpt-4o  --editor-model github/gpt-4o-mini` 
           * `aider --architect --model github/gpt-4o  --editor-model mistral/mistral-large-latest`
           * `aider --architect --model github/gpt-4o  --editor-model openrouter/qwen/qwen-2.5-coder-32b-instruct`
           * `aider --architect --model github/gpt-4o  --editor-model deepseek/deepseek-coder`
           * `aider --architect --model github/gpt-4o  --editor-model gemini/gemini-1.5-flash-002`
           * `aider --architect --model github/gpt-4o  --editor-model cerebras/llama3.1-70b`
        * Gemini 1.5-pro-002
           * `aider --architect --model gemini/gemini-1.5-pro-002  --editor-model gemini/gemini-1.5-flash-002`
           * `aider --architect --model gemini/gemini-1.5-pro-002  --editor-model github/gpt-4o-mini`  
           * `aider --architect --model gemini/gemini-1.5-pro-002  --editor-model openrouter/qwen/qwen-2.5-coder-32b-instruct`
           * `aider --architect --model gemini/gemini-1.5-pro-002  --editor-model deepseek/deepseek-coder`
           * `aider --architect --model gemini/gemini-1.5-pro-002  --editor-model mistral/mistral-large-latest`
           * `aider --architect --model gemini/gemini-1.5-pro-002  --editor-model codestral/codestral-latest`
           * `aider --architect --model gemini/gemini-1.5-pro-002  --editor-model cerebras/llama3.1-70b`
        * Gemini exp-1206
           * `aider --model gemini/gemini-exp-1206`
           * `aider --architect --model gemini/gemini-exp-1206 --editor-model github/gpt-4o-mini`
           * `aider --architect --model gemini/gemini-exp-1206 --editor-model openrouter/qwen/qwen-2.5-coder-32b-instruct` 
        * Gemini 2.0 flash
           * `aider --model gemini/gemini-2.0-flash-exp`        
        * Qwen QwQ 
           * `aider --model openrouter/qwen/qwq-32b-preview --editor-model openrouter/qwen/qwen-2.5-coder-32b-instruct --editor-edit-format editor-whole` 

           
## Youtube
 * [AICodeKing: 21 FREE AI Coding Tools THAT I USE](https://www.youtube.com/watch?v=3_NedlX1hKg)
 * [AICodeKing: Mistral FREE API : This is the BEST FREE WAY to do AI CODING](https://www.youtube.com/watch?v=igE0X25bHcE)
 * [AICodeKing: Github Models FREE API : AI Coding with GPT-4O for FULLY FREE](https://www.youtube.com/watch?v=Y4UuCmZFJZo)

## Context Building

* [aider: Building a better repository map with tree sitter](https://aider.chat/2023/10/22/repomap.html)
* [Tree-sitter](https://github.com/tree-sitter/py-tree-sitter) 
  * [Python Bindings for Tree Sitter with All Languages](https://github.com/grantjenks/py-tree-sitter-languages)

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


