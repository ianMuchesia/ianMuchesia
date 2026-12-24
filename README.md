<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="msodoki-banner-dark.png">
    <img src="msodoki-banner-light.png" alt="Msodoki — Ian Muchesia, software engineer, Nairobi" width="100%">
  </picture>
</div>

<br>

**Software engineer in Nairobi, Kenya. I build self-hosted AI infrastructure, LLM serving internals, and durable backend systems.**

The model suggests; code decides. I write the test set before the code, measure everything on real hardware, and report what failed too. Full write-ups at **[ianmuchesia.me](https://ianmuchesia.me)**.

### Now working on

- **LocalMind:** self-hosted AI platform with no cloud model APIs. GPU serving (vLLM/llama.cpp), hybrid RAG, a Postgres-backed state-machine agent, and SearXNG web search with SSRF checks are built and measured; LiteLLM gateway is up locally, with FastAPI streaming and LibreChat UI next.
- **LLM serving internals:** running vLLM benchmarks on GPU and plugging my paged KV cache into the live generator.
- **Nia v2:** pushing my local banking intent router under a 20 ms p99 budget on a laptop CPU (ONNX + INT8 took p99 from 132 ms to 60 ms at 0 critical errors; distillation and calibration next).

### Selected work

| Project | What it shows | Result |
|---|---|---|
| [**LocalMind**](https://github.com/ianMuchesia/localmind) | Self-hosted AI platform with no cloud APIs: GPU serving & 4-bit quantization (vLLM, llama.cpp, GPTQ/AWQ, 2×T4), durable Postgres state-machine agent + evals, SearXNG web search with SSRF checks, hybrid RAG, LiteLLM gateway | **5.6×** T4 batching (vLLM **2.4×** llama.cpp); **44/60** fresh agent eval (LangGraph 45/60, Hermes 15/60); **8/11** SearXNG grey-zone routing; **36/38** RAG citations |
| [**LLM serving internals**](https://github.com/ianMuchesia/llm-serving-internals) | Core vLLM ideas rebuilt on my own GPT-style model: KV cache, MHA/GQA/MQA, and paged KV block tables | **11×** faster at 600 tokens; **8×** smaller cache; **84% → 2%** cache waste (simulation) |
| [**M-Pesa refund agent**](https://github.com/ianMuchesia/mpesa-refund-agent) | Durable workflow that can't pay twice. Phone numbers hidden from the model, code checks records, staff approve | **12/12** failure tests pass, including a real mid-refund crash; **0** double payouts |
| [**GroundTruth-KE**](https://github.com/ianMuchesia/groundtruth-ke) | Zindi GenAI for Good post-mortem: 600 municipal questions on one 2B open model, comparing small classifiers against the LLM | SetFit picked the right calculation **93/112** vs **79/112** for the LLM; honest breakdown of a **0.1223** score |
| [**Kenya tax assistant**](https://github.com/ianMuchesia/kenya-tax-assistant) | Hybrid search (BM25 + pgvector + section lookup) over KRA guides and Kenyan tax Acts, with citations and refusals | **70% → 88%** top-5 recall in search (**82%** shipped, reranker off); **0** made-up citations in 50 answers |
| [**Nia**](https://github.com/ianMuchesia/multilingual-ai-banking-assistant) | Multilingual intent router (English, Kiswahili, Sheng): local EmbeddingGemma + classifier + rules; every decision logged | **86.6%** right on 298 unseen messages, **0** critical errors; ONNX/INT8 p50 **106 → 29 ms** |
| [**EmbeddingGemma 2 vs Typesense**](https://github.com/ianMuchesia/EmbeddingGemma2_Evaluation) | Product search benchmark in English, Kiswahili and Sheng: 11 setups, 71 questions | **59% → 92%** right first; MiniLM got **90%** at **25×** the speed |

`Python` · `PyTorch` · `vLLM` · `Ollama` · `pgvector` · `FastAPI` · `PostgreSQL` · `SearXNG` · `LiteLLM` · `Docker` · `TypeScript` · `C# / .NET` · `Azure`

[Portfolio](https://ianmuchesia.me) · [Writing](https://msodoki.hashnode.dev) · [LinkedIn](https://linkedin.com/in/ian-Muchesia) · [X](https://x.com/ianMuchesia)
