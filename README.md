<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
  <img alt="Prit Pradhan — ML Systems & Edge AI" src="assets/header-dark.svg" width="100%" />
</picture>

<br />

### Abstract

I design and benchmark practical machine learning systems at the intersection of **on-device LLM inference**, **code-mixed speech NLU**, and **tool-using agents (MCP)**. My work focuses on replacing high-latency cloud pipelines with small, quantized, fine-tuned models that run reliably under strict latency and JSON schema constraints.

---

### Selected Systems

| System | Architecture & Findings | Stack |
| :--- | :--- | :--- |
| **[Dravidian Voice-to-MCP Ordering](https://github.com/pritpradhan/Voice_based_food_odering_system)** | Hybrid edge-cloud voice pipeline for code-mixed Kannada, Tamil, Malayalam, and English. Local Whisper + 4-bit QLoRA Llama-3-8B extracts strict JSON intents routed to a FastMCP backend, reducing NLU latency from **1.6–6.8s** (cloud) to **0.5–2.0s** (edge GPU). | `Llama 3` · `Unsloth` · `Whisper` · `FastMCP` · `GGUF` |

---

### Research & Engineering Focus

* **Efficient Fine-Tuning & Quantization** — QLoRA adapters, 4-bit inference, and `Q4_K_M` GGUF compilation for edge deployment.
* **Multilingual & Code-Mixed NLU** — Synthetic dataset generation and strict structured-output extraction for South Asian languages.
* **Agentic Infrastructure** — Model Context Protocol (MCP) servers, local-first tool routing, and end-to-end latency benchmarking.

---

<sub>
  <strong>Links</strong> &nbsp;·&nbsp;
  <a href="https://github.com/pritpradhan">GitHub</a> &nbsp;·&nbsp;
  <a href="https://github.com/pritpradhan?tab=repositories">Repositories</a> &nbsp;·&nbsp;
  <em>Outside ML: concert photography, graphic design &amp; guitar</em>
</sub>
