## I build LLM agents and train video VLMs

AI software engineer intern with **four VLM, LLM, and vision systems in production** (video review, product matching, CCTV audit, real-time alerting). M.S. student at National Taiwan University, graduating Jul 2027; my thesis trains a video VLM for driving-risk understanding.

**Seeking a 2027 R&D Substitute Services (RDSS, 研發替代役) role** in LLM agents or multimodal AI.

### Selected projects

- **[SARRA: Self-Adaptive Return & Refund Agent](https://github.com/michael3abc/2026ShopeeHackathonteam27)** · **Top 5 Finalist**, Sea × OpenAI Regional Codex Hackathon (Taiwan). I designed the adaptive memory of our team's LangGraph refund agent (lessons from closed cases are reused only after approval) and implemented its agent nodes and resumable handoffs. Synthetic cases, simulated refunds. [98-second demo](https://github.com/michael3abc/2026ShopeeHackathonteam27#demo) · [Architecture explorer](https://michael3abc.github.io/2026ShopeeHackathonteam27/)
- **[Autonomous multi-agent platform](https://github.com/michael3abc/paperclip)** · self-hosted fork of Paperclip that I run across several VMs and **10+ projects**. Each project's main agent plans the work, delegates to Claude/Codex/Gemini workers, and verifies the results, replacing manual steering of coding-agent sessions. I plan the fork's changes, direct coding agents to implement them, and review and maintain it. [83-second demo](https://github.com/michael3abc/paperclip/releases/tag/demo-v5)
- **[Driving-XSAM](https://driving-xsam-preview.michael3abc.chatgpt.site/)** · M.S. thesis, public research preview. A video VLM that describes driving risks, suggests driving actions, and localizes the referenced risk object. I implemented and trained a hybrid architecture that adds dense-perception features to the VLM's visual tokens. CIDEr **3.99** on the DRAMA test set, **2nd of 12** listed methods (paper-aligned comparison; test-informed model selection).
- **[LLM red-teaming prompt rewriter](https://github.com/michael3abc/llm_adversarial_rewriters)** · final challenge, Applied Deep Learning, NTU. Qwen2.5-14B rewriter for defensive red-teaming: prompting + RAG raised challenge-weighted accuracy from 0.085 to **0.516**; QLoRA SFT + DPO reached **0.578**, and the write-up reports the trade-off (DPO lowered guard-rated safety versus SFT).

**Stack:** Python, PyTorch, Hugging Face, LangGraph, MCP, RAG, LoRA/QLoRA, SFT, DPO, multi-GPU training, Docker, Kubernetes, GCP
