<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="msodoki-banner-dark.png">
    <img src="msodoki-banner-light.png" alt="Msodoki — Ian Muchesia, software engineer, Nairobi" width="100%">
  </picture>
</div>

<br>

**Software engineer in Nairobi, Kenya. I build AI systems that are safe to act and fast enough to run inline:** guardrails, evaluation and small models, for English, Kiswahili and Sheng.

The model suggests; code decides. I write the test set before the code, and I report the numbers that went wrong too.

### Now working on

- **Nia v2:** fine-tuning, quantising and distilling my banking intent router so it runs inline on a CPU, with before-and-after accuracy and latency.
- **A tool-call guardrail:** allow, confirm or block for every tool an AI agent calls, with a red-team set that includes Kiswahili and Sheng attacks.

### Selected work

| Project | What it shows | Result |
|---|---|---|
| [**Nia**](https://github.com/ianMuchesia/multilingual-ai-banking-assistant) | Banking intent router for English, Kiswahili and Sheng. Local EmbeddingGemma + classifier + rules; money always needs confirmation; every decision explained and logged | **86.6%** right on 298 unseen messages, **0** critical errors on money or fraud |
| [**M-Pesa refund agent**](https://github.com/ianMuchesia/mpesa-refund-agent) | An agent that can't pay twice. The model never sees real phone numbers, never approves money, and can't be talked into a refund | **12/12** failure tests pass, including a crash in the middle of a refund |
| [**Qwen agent playground**](https://github.com/ianMuchesia/qwen-agent-playground) | Five agents on one local 3B model. Schema-checked output, tool-argument validation, human approval for sensitive tools | Golden-set evals that fail the build |
| [**EmbeddingGemma 2 vs Typesense**](https://github.com/ianMuchesia/EmbeddingGemma2_Evaluation) | Product search benchmark in English, Kiswahili and Sheng: 11 setups, 71 questions | **59% → 92%** right first; a tiny model got 90% at about 25× the speed |
| [**LoRA from the paper**](https://github.com/ianMuchesia/lora-from-paper) | LoRA implemented from scratch and injected into GPT-2 | **48×** fewer trainable parameters at rank 8; accuracy saturates by rank 4 |
| [**Swahili mini-LLM**](https://github.com/ianMuchesia/mini-llm-api) | A character-level GPT trained on Swahili Wikipedia, served with a streaming API | Built and trained from scratch, sampling methods included |

`Python` · `PyTorch` · `sentence-transformers` · `FastAPI` · `PostgreSQL` · `Docker` · `TypeScript` · `C# / .NET` · `Azure`

[Writing](https://msodoki.hashnode.dev) · [LinkedIn](https://linkedin.com/in/ian-Muchesia) · [X](https://x.com/ianMuchesia)
