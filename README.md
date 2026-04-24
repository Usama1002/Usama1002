<!--
  GitHub profile README · Muhammad Usama (Usama1002)
  Typeset in the spirit of 紙 · kami · warm parchment, ink-blue accent, serif-led hierarchy.
  No emoji noise. Data over adjectives. One accent. Editorial rhythm.
-->

<div align="center">

# Muhammad Usama

*From robotic navigation to signal integrity to 70B-parameter LLMs.*
*Nine years of trying to ship research, and research what I ship.*

<a href="https://usama1002.github.io">usama1002.github.io</a>
&nbsp;·&nbsp;
<a href="https://scholar.google.com/citations?user=OyBykQQAAAAJ">Google&nbsp;Scholar</a>
&nbsp;·&nbsp;
<a href="https://huggingface.co/usama10">Hugging&nbsp;Face</a>
&nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/usama-muhammad-62424125b">LinkedIn</a>
&nbsp;·&nbsp;
<a href="mailto:usama@kaist.ac.kr">usama@kaist.ac.kr</a>

</div>

---

## About

I'm a Ph.D. candidate at **KAIST**, closing a long arc through robotics, reinforcement learning, and foundation-model efficiency. My day splits three ways:

- **Research.** Publishing with a thesis that actually fits on one line: *representations teach more than rewards, adaptive rank beats fixed rank, and custom ASR beats a big generic model when the phoneme distribution shifts far enough.*
- **Industry partnerships.** Collaborations where the ML has to survive a semiconductor engineer reading the plots, or a doctor reading the confusion matrix.
- **Production.** Voice agents, multi-agent systems, and medical pipelines running on AWS, GCP, and Azure for real end users every day.

The pieces talk to each other more than they look like they would. A representation that cleans up a DRAM eye diagram is cousin to one that steadies a long-context LLM. A custom ASR trained for a rare clinical accent is cousin to a robust vision model that transfers across fundus cameras without retraining. One idea, five surfaces.

---

## What I work on

| Pillar | Sketch |
|---|---|
| **Foundation-model efficiency** | LoRA, **ARD-LoRA**, DoRA, memory-augmented long context, multi-agent orchestration on 70B-class LLMs. |
| **Voice AI & speech** | Custom ASR from scratch for low-resource and pathological speech, Whisper fine-tuning, Fish Audio cloning on low-GPU, Deepgram real-time STT, Aura TTS, Gemini Live speech-to-speech with VAD and barge-in. |
| **RL & signal integrity** | PPO, DDPG, distributional and multi-agent RL, information-bottleneck representations, latent anomaly detection for high-speed signals; GA, PSO, and neural-surrogate DFE optimization. |
| **Computer vision & medical AI** | Cross-domain fundus screening, time-aware transformers for longitudinal disease progression, frequency-aware CNNs for deepfake detection, wearable fNIRS signal processing. |
| **Production & full-stack** | FastAPI, LangGraph, Docker microservices, CI/CD for ML, on-prem low-GPU deployment; React, Next.js, TypeScript, Node.js, GraphQL for AI-facing UIs. |

---

## By the numbers

| Metric | Value |
|---|---|
| AI/ML research | **9 years** |
| Peer-reviewed papers | **17+**, first author on 14 |
| Filed patents | **2** (RL equalizer optimization; multi-biosignal monitor) |
| ARD-LoRA on LLAMA-3.1-70B | **99.3%** of full-fine-tune at **0.32%** trainable params |
| Multimodal adaptation memory | **−41%** vs. DoRA baseline |
| Longitudinal medical prognosis | **−45.6%** prediction error |
| KAIST academic ranking | Top **3.7%** |
| Korean proficiency | **TOPIK Level 2** and climbing |

---

## Now

<sub>*A window into what I'm actively doing. This section gets edited, not appended.*</sub>

- Finishing the KAIST thesis on **latent representation learning for DRAM anomaly detection and signal-integrity enhancement.**
- Five first-author IEEE Transactions manuscripts in parallel review (T-CAD, T-AI, T-Affective Computing) and one ICML 2026 submission on frequency-aware deepfake detection.
- Shipping real-time medical voice pipelines with a **custom Korean ASR** trained from scratch, a domain where off-the-shelf models quietly fail.
- Building multi-agent research and coaching bots on LangGraph + Gemini ADK, with cross-channel memory so a voice call continues seamlessly over SMS.
- Reading Korean technical papers at a still-embarrassing pace, and loving it.

---

## Selected writing

A curated slice. The full list lives on [Google Scholar](https://scholar.google.com/citations?user=OyBykQQAAAAJ).

- **[ARD-LoRA](https://doi.org/10.1109/TAI.2025.3605569).** Dynamic rank allocation for parameter-efficient fine-tuning. *IEEE T-AI, 2025.*
- **[DistRL-IB](https://doi.org/10.1109/TCPMT.2026.3674506).** Distributional RL with information bottleneck for DRAM equalization. *IEEE T-CPMT, 2026.*
- **[DRL DFE](https://doi.org/10.1109/TCPMT.2025.3648009).** Deep-RL DFE structure optimization for high-speed DRAM. *IEEE T-CPMT, 2025.*
- **[Fair Representations](https://doi.org/10.1109/ACCESS.2022.3207747).** Learning flexible and fair data representations. *IEEE Access, 2022.*
- **[Cross-domain fundus](https://doi.org/10.1007/s40123-026-01353-w).** Desktop-to-handheld diabetic-retinopathy transfer, 92.3% sensitivity / 94.2% specificity. *Ophthalmology & Therapy, 2026.*
- **[SR-Retina](https://doi.org/10.3389/fmed.2025.1730678).** Dual-transformer residual super-resolution for retinal fundus images. *Frontiers in Medicine, 2025.*

---

## Stack

```text
Languages        Python · C/C++ · TypeScript · JavaScript · MATLAB · LabVIEW · LaTeX
ML & DL          PyTorch · TensorFlow · HuggingFace Transformers · scikit-learn
LLM / Agents     LangGraph · LangChain · Gemini ADK · MCP · RAG · NL2SQL
                 OpenAI GPT-4o · Anthropic Claude · Gemini 2.5 Pro/Flash · Qwen · Mistral
Voice AI         Deepgram · Aura TTS · Gemini Live · Whisper · Fish Audio · custom ASR
Vision & medical EfficientNet-B4 · ConvNeXt · time-aware transformers · fNIRS signal DSP
Full-stack web   React · Next.js · FastAPI · Flask · Django · Node.js · GraphQL
                 Gradio · Streamlit · Jupyter
Data & vectors   PostgreSQL · MongoDB · Redis · SQLite · Qdrant · Pinecone
Cloud & ops      AWS · GCP · Azure · Docker · Linux · CI/CD for ML · on-prem GPU
Hardware         NVIDIA Jetson · Raspberry Pi · PLC / HMI / SCADA · LabVIEW (Certified)
Human languages  English (fluent) · Urdu (native) · Korean (TOPIK L2)
```

---

## Principles I try to write by

> **"Research that doesn't ship, shipping that isn't research. I try to avoid both."**

> Representations teach you more than rewards.

> A well-picked baseline is worth three new architectures.

> If the off-the-shelf model fails on your distribution, train your own. The fix is closer than you think.

> Ship research. Research what ships. Keep closing the loop.

---

## Say hi

If any of this rhymes with what you're building (signal-integrity ML, parameter-efficient training, voice agents that have to work in a clinic, medical vision that has to transfer across devices, or multi-agent systems that have to survive a real user), I'd enjoy talking.

- **20 minutes in your timezone** · [calendar.app.google/GG5hkPBtD9usD3x28](https://calendar.app.google/GG5hkPBtD9usD3x28)
- **Work email** · [usama@kaist.ac.kr](mailto:usama@kaist.ac.kr)
- **Personal email** · [usama1002@proton.me](mailto:usama1002@proton.me)
- **Portfolio** · [usama1002.github.io](https://usama1002.github.io)
- **Hugging Face** · [huggingface.co/usama10](https://huggingface.co/usama10)
- **LinkedIn** · [in/usama-muhammad-62424125b](https://www.linkedin.com/in/usama-muhammad-62424125b)

---
