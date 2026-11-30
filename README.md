<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Taha Tanvir, AI Application Engineer" width="900">
</picture>

<sub>MPhil Artificial Intelligence, PUCIT (University of the Punjab) · Lahore, Pakistan</sub>

[![Portfolio](https://img.shields.io/badge/Portfolio-tahatanvir--dev.vercel.app-7C3AED?style=flat-square&logo=vercel&logoColor=white)](https://tahatanvir-dev.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-tahatanvir-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/tahatanvir)
[![Email](https://img.shields.io/badge/Email-tahatanvir605%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:tahatanvir605@gmail.com)
[![Open to work](https://img.shields.io/badge/Open_to-AI_%26_Full--Stack_roles-00B386?style=flat-square)](mailto:tahatanvir605@gmail.com)

</div>

---

## `> whoami`

I build AI features that survive contact with real users: retrieval pipelines that are **measured, not guessed**, and full-stack products around them. My strongest area is RAG and its evaluation. I also ship the product layer (React, Next.js, Node, FastAPI) and fine-tune generative models when a project needs it.

```text
now        : MPhil thesis + leveling up on cloud, agents and production AI
focus      : RAG reliability · LLM evaluation · agentic workflows · full-stack delivery
experience : Web Developer Intern (Full-Stack & AI), CodeCelix, remote, Jul-Oct 2026
available  : AI Application Engineer / Full-Stack roles, remote or Lahore
```

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats-light.svg" alt="Key numbers: 0.91 faithfulness, +47% CLIP-I fidelity, 3 team projects, MPhil in AI" width="900">
</picture>
</div>

---

## `> ls flagship/`

### RAG Reliability Case Study

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.svg">
  <img src="assets/pipeline-light.svg" alt="RAG pipeline: query, hybrid retrieval, rerank, generate, evaluate" width="900">
</picture>

Hybrid retrieval (Pinecone dense + BM25 sparse) with Cohere reranking and Groq generation, deployed with FastAPI and Docker. I evaluated it with a Ragas harness that uses an **independent judge model**, to remove self-grading bias, and then diagnosed the failure modes.

```text
faithfulness  0.91   (20-question benchmark, independent judge)
```

`Python` `LangChain` `Pinecone` `BM25` `Cohere` `Groq` `Ragas` `FastAPI` `Docker`
[View repo](https://github.com/TahaUser5/rag-reliability-case-study)

### Production work at CodeCelix (remote internship, Jul-Oct 2026)

Owned feature modules across three team projects, shipped through GitHub pull requests.

- **Healthcare platform (live on Vercel):** lab-test booking, a geolocation hospital finder (Overpass and Leaflet), and an AI support chatbot (Groq Llama 3.3-70B, FAQ fallback, safety disclaimers). Stack: React, Node/Express, MongoDB.
- **VendorHub AI (B2B marketplace):** AI Negotiation Assistant, messaging, risk analysis, an analytics dashboard, plus Stripe payments and maps integrations. Stack: Next.js, FastAPI, PostgreSQL.
- **Document collaboration platform:** sharing and permissions (access control), global search and notifications.

### DreamBooth LoRA on SDXL

Few-shot, subject-driven image generation: SDXL (6.6B parameters) fine-tuned with LoRA (rank 32) on a single 15 GB T4 using gradient checkpointing, 8-bit Adam and FP16 mixed precision.

```text
CLIP-I fidelity   70.88%   vs   48.20% (SD 1.5 baseline)   =   +47% relative
```

`PyTorch` `Diffusers` `SDXL` `LoRA` `CLIP`
[View repo](https://github.com/TahaUser5/dreambooth-lora-sdxl)

---

<details>
<summary><b>More projects</b> (click to expand)</summary>

<br>

**VocaTwin: AI voice cloning app (final year project)**
Cross-platform Flutter app with Firebase auth and storage, pre-trained zero-shot TTS (Coqui YourTTS) served behind a Flask REST API, and a DeepSeek R1 chatbot.
`Flutter` `Flask` `Firebase` `TTS` · [Repo](https://github.com/TahaUser5/voca-twin)

**CIFAR-100 architecture benchmark**
ResNet50 vs ViT-B/16 vs Swin Tiny with ImageNet pre-trained weights; compared convergence speed, memory and generalization.
`ResNet50 82.22%` · `ViT-B/16 87.73%` · `Swin Tiny 87.23%` · [Repo](https://github.com/TahaUser5/cifar100-architecture-benchmark)

**Multimodal human activity recognition (research)**
Early vs late fusion CNN-LSTM for 12-class activity recognition across smartphone, smartwatch and smart-glasses streams, validated subject-independently (LOSO) on CogAge. Late fusion reached 55.18%.
[Repo](https://github.com/TahaUser5/self-attention-evolution-har)
<!-- TODO: if the paper is published, add its title, venue and link here, e.g. "Published in <venue>: <link>" -->

**Image captioning on Flickr30K**
InceptionV3 + LSTM baseline compared with CLIP + GPT-2 and BLIP, evaluated with BLEU.
[Repo](https://github.com/TahaUser5/image-captioning-flickr30k)

**Job board**
Python scraper + Node/Express REST API + React frontend with structured error handling and environment-based config.
[Repo](https://github.com/TahaUser5/Job_Board)

</details>

---

## `> tech_stack`

| | |
|---|---|
| **AI / LLM** | `LLM APIs` `RAG` `hybrid retrieval` `reranking` `Ragas evals` `LangChain` `Pinecone` `FAISS` `BM25` |
| **ML** | `PyTorch` `Hugging Face` `Diffusers` `LoRA` `scikit-learn` `CLIP` |
| **Backend** | `Python` `FastAPI` `Flask` `Node.js` `Express` `PostgreSQL` `MongoDB` `Firebase` `Docker` |
| **Frontend** | `React` `Next.js` `TypeScript` `Tailwind CSS` `Flutter` |
| **Leveling up (2026-27)** | `AWS` `CI/CD` `LangGraph` `MCP` `Langfuse` `system design` |

---

## `> up_next`

Building these over the coming months, each with public code, numbers and a write-up:

- **Bilingual (Urdu + English) RAG benchmark:** a released evaluation set and retrieval comparison across embedding models.
- **Safe data-analyst agent:** text-to-SQL with LangGraph and my own read-only MCP server, scored on execution accuracy.
- **Multi-tenant RAG platform with a built-in quality dashboard:** deployed on AWS with real users.

---

<!--
  After the "Metrics" GitHub Action has run once and committed github-metrics.svg,
  delete this comment wrapper to show the stats image:

<div align="center">
  <img src="./github-metrics.svg" alt="GitHub activity and stats" />
</div>

---
-->

<div align="center">

**Open to AI Application Engineer and Full-Stack roles (remote or Lahore).**

[Portfolio](https://tahatanvir-dev.vercel.app) · [LinkedIn](https://linkedin.com/in/tahatanvir) · [Email](mailto:tahatanvir605@gmail.com)

</div>
