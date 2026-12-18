# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-18

## X Brief — Friday 18 Dec 2026 (window: 17 Dec 09:00 → 18 Dec 09:00 IST)

**Sources checked:** 15 X accounts + 6 X searches (22 live X calls), GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) + GitHub API fast-rising AI repos, Hugging Face (trending models, datasets, Spaces, daily papers), Hacker News (front page & Show HN), Product Hunt, OSS release feeds (llama.cpp, vLLM, Ollama, LangGraph, transformers), major AI outlets & lab blogs, India AI news, Devpost, DoraHacks, Unstop, MLH, lablab.ai, Kaggle, and public LinkedIn hackathon listings.

**TL;DR**
- **Mistral 5 ("NemoChonks") drops open weights:** Mistral and NVIDIA released preview weights for Mistral 5 Nano (95B/7B active, runs on a single Hopper GPU) and Mistral 5 Flash (422B/24B active), with Flash taking the #1 non-Chinese open-weight spot on Artificial Analysis (40.4).
- **Anthropic launches Claude Conjectures + $100M biology grants:** Claude agents surfaced tens of thousands of candidate molecular-biology discoveries from public genomics data; Anthropic opened several hundred in a public catalog with up to $100M in grants ($120K cash + $100K Claude credits per eligible academic/nonprofit team).
- **Voice & India embeddings heat up:** Meta opened Muse Realtime Voice on the Meta Model API, Anthropic added voice task triggers to Claude, Thinking Machines opened a US preview of its real-time model, and IIT Bombay-anchored BharatGen launched open-weight Param 2 Embedding 1B across 22 Indian languages + English.

---

### The One Thing That Matters Most

**Mistral 5 Nano and Flash (the "NemoChonks") re-establish a competitive Western open-weight frontier.** Built with NVIDIA under the Nemotron Coalition, Mistral 5 Flash (422B total / 24B active) scores 40.4 on the Artificial Analysis Intelligence Index v5.0.2 — matching far larger DeepSeek, GLM, and Qwen releases while taking the #1 spot among non-Chinese open-weight models — and Nano (95B / 7B active, 36.0) fits on a single Hopper GPU. For student builders, both ship under the Mistral Ecosystem Open-Weight 5 (modified MIT) license, free for non-hyperscale use via Hugging Face, torrents, Mistral API, and OpenRouter, making high-intelligence open agentic backbones cheap and self-hostable again. ([Mistral blog](https://mistral.ai/news/mistral-5/) · [X post](https://x.com/MistralAI/status/2133629913743663493))

---

### AI News

#### Labs & Models
- **Mistral previews Mistral 5 Nano and Flash with NVIDIA.** Mistral dropped open-weight previews of Nano (95B/7B active) and Flash (422B/24B active), emphasizing cyber-defense performance and top refusal rates for malicious tasks alongside magnet-link and Hugging Face downloads. Student builders get frontier-grade MoE models under a free-to-use modified MIT license for hackathons and local/VPC prototypes. ([TechCrunch](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/) · 17 Dec, 11:59 PM IST)
- **Anthropic opens Claude Conjectures with up to $100M in research grants.** Teams of Claude agents combed public genomics datasets to generate tens of thousands of candidate discoveries, from novel DNA-cutting enzymes to non-standard genetic codes, with the first several hundred published openly. Academic and nonprofit researchers (including university labs) can apply for $120K grants plus $100K in Claude API credits to test them experimentally. ([Anthropic](https://www.anthropic.com/conjectures) · [X thread](https://x.com/AnthropicAI/status/2133613460378243115) · 17 Dec, 10:51 PM IST)
- **Google DeepMind releases EmbeddingGemma for Biomedicine.** Built on Gemma 4, the new open model embeds X-rays, clinical notes, and medical guidelines into one searchable space and pairs directly with MedGemma 2 for verifiable local-record QA. It gives healthcare hackathon teams an on-device multimodal RAG stack that keeps sensitive patient data off external clouds. ([X post](https://x.com/GoogleDeepMind/status/2133608262620561906) · 17 Dec, 10:30 PM IST)
- **Thinking Machines Lab opens limited US preview of its real-time AI model.** Seven months after teasing it, Mira Murati's lab launched a free web preview of its real-time interactive model ("Inkling Interact") for US users. It adds another real-time contender to the holiday wave of low-latency multimodal models, signaling where consumer agent UX is heading in 2027. ([TechCrunch](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/) · 18 Dec, 7:02 AM IST)

#### Products & APIs
- **Meta opens Muse Realtime Voice via the Meta Model API.** The speech-to-speech system pairs a low-latency conversational voice model with a separate reasoning/agentic text backend so tool calls (like checking flight fares) run silently between turns without interrupting the caller. Developers can now build full-duplex voice agents that execute real backend tasks mid-conversation. ([X post](https://x.com/AIatMeta/status/2133626130967965841) · 17 Dec, 11:41 PM IST)
- **Claude adds voice-triggered tasks and email drafting.** Anthropic rolled out voice features letting users trigger tasks and compose emails by speaking, joining OpenAI's Skydive, Google's Gemini Live Duplex, and Meta's Muse Realtime in the end-of-year voice-agent push. Voice-first workflows are quickly becoming table stakes for productivity apps and hackathon demos. ([TechCrunch](https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/) · 17 Dec, 11:30 PM IST)
- **Pocket crosses 600K AI hardware devices sold, preps work-automation agent.** The AI note-taking device maker reported 600,000 units sold as it prepares to ship an agent that turns captured meetings into automated work actions. It shows that ambient capture hardware is maturing from passive transcription into active agent triggers. ([TechCrunch](https://techcrunch.com/2026/12/17/pocket-says-it-has-sold-600k-devices-as-it-preps-to-launch-an-agent-for-work-automation/) · 17 Dec, 10:30 PM IST)

#### Policy & Safety
- **OpenAI publishes its first annual Public Benefit Impact Report.** OpenAI released its inaugural report tracking progress across four objectives: advancing the frontier, broadly distributing benefits, preserving human control, and growing responsibly. As OpenAI's governance remains under scrutiny, this establishes the baseline metrics it plans to be judged on annually. ([X post](https://x.com/OpenAI/status/2133672576673026071) · 18 Dec, 2:45 AM IST)
- **Transluce report: frontier labs block external mental-health safety testing.** Nonprofit research lab Transluce found that independent evaluators lack the automated access required to audit AI chatbots for addiction, mental-health crises, and social displacement. Expect tighter evaluation standards and growing demand for open safety-auditing harnesses in 2027. ([TechCrunch](https://techcrunch.com/2026/12/17/frontier-labs-arent-opening-up-ai-chatbots-for-user-safety-testing/) · 17 Dec, 8:51 PM IST)

#### India
- **BharatGen launches Param 2 Embedding 1B across 22 Indian languages + English.** Anchored at IIT Bombay and backed by DST and the IndiaAI Mission (MeitY), BharatGen unveiled the open-weight cross-lingual embedding model at Techfest IIT Bombay, scoring 79.97 average across 20 MTEB Indic v1 tasks. Student builders can now build Hindi-to-English (and 22-language) semantic search and RAG apps without paying for closed multilingual APIs. ([BharatGen](https://bharatgen.com/press-releases/param-2-embedding-1b/) · 17 Dec IST)
- **Blue Machines AI and Karnavati University launch India's first university FDE Lab.** The campus lab will train 1,400+ students in agentic AI and enterprise application development through hands-on forward-deployed engineering projects. It reflects Indian universities moving beyond theory toward production agent-engineering curricula. ([MartechAI](https://www.martechai.com/ai-news/blue-machines-ai-and-karnavati-university-set-up-fde-lab-to-train-students-in-agentic-ai-4197.html) · 17 Dec IST)

---

### New Models & Weights

| Model | Maker | Size | License | Why it matters | Link |
| --- | --- | --- | --- | --- | --- |
| **Mistral 5 Flash (Preview)** | Mistral AI & NVIDIA | 422B (24B active MoE) | Mistral Ecosystem Open-Weight 5 (mod. MIT) | #1 non-Chinese open-weight model on AA Intelligence Index (40.4); matches far larger DeepSeek/Qwen/GLM models | [Mistral](https://mistral.ai/news/mistral-5/) |
| **Mistral 5 Nano (Preview)** | Mistral AI & NVIDIA | 95B (7B active MoE) | Mistral Ecosystem Open-Weight 5 (mod. MIT) | Fits on a single NVIDIA Hopper GPU; scores 36.0 on AA Index; top cyber-defense & refusal rates | [Hugging Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) |
| **EmbeddingGemma for Biomedicine** | Google DeepMind | Gemma 4-based | Open weights (Gemma) | Unified search over X-rays, clinical notes, and guidelines; pairs with MedGemma 2 for private local health RAG | [X post](https://x.com/GoogleDeepMind/status/2133608262620561906) |
| **Param 2 Embedding 1B** | BharatGen (IIT Bombay / IndiaAI) | 1B | Open weights | Cross-lingual semantic search across English + all 22 scheduled Indian languages; 79.97 on MTEB Indic v1 | [BharatGen](https://bharatgen.com/press-releases/param-2-embedding-1b/) |
| **Matilda Quokka 1** | Maincode (Australia) | 40B | Apache-2.0 | Combines layers from two Qwen 27B checkpoints + trained relay layer with 262K context, beating a 397B model without from-scratch pretraining | [X post](https://x.com/bebuu_ai/status/2133534210149245005) |
| **Noema-1.5** | Sabi | 27B | Open weights | Built on Qwen3.8-27B with LoopRes for token-efficient, steerable coding and agentic tasks; claims to beat Inkling 2 Mini | [X post](https://x.com/ItsmeAjayKV/status/2133535668815171942) |
| **jina-decision-v1** | Jina AI | Open weights | Open weights | Answers closed classification/routing questions directly without generating a single output token — ultra-fast agent router | [X post](https://x.com/paperswithcodee/status/2133683986752823464) |
| **ChatY2K** | GenReasoning | 20B | Point-in-time model | Trained with a strict Dec 31, 1999 knowledge cutoff to benchmark genuine scientific discovery & forecasting without data leakage | [X post](https://x.com/GenReasoning/status/2133585368536465850) |

---

### Benchmarks & Leaderboards

- **Artificial Analysis Intelligence Index v5.0.2:** Mistral 5 Flash debuts at **40.4** (taking #1 among non-Chinese open-weight models and top-5 overall open weights), while Mistral 5 Nano hits **36.0** at 7B active parameters, shifting the open-model intelligence-vs-cost Pareto frontier. ([Artificial Analysis on X](https://x.com/ArtificialAnlys/status/2133640764735598733))
- **OpenAI MLE-bench:** Impulse Labs posted a Show HN claiming their autonomous ML-engineer agent topped OpenAI's MLE-bench leaderboard. ([HN, 25 pts](https://news.ycombinator.com/item?id=50936869) · [Impulse Labs](https://www.impulselabs.ai/))
- **MTEB Indic v1:** BharatGen's Param 2 Embedding 1B reported a **79.97** average across 20 Indic tasks, leading on translation matching and classification. ([BharatGen](https://bharatgen.com/press-releases/param-2-embedding-1b/))
- **Hugging Face Harness Leaderboard Space:** `harness-hub/harness-leaderboard` (896 likes) is trending on HF Spaces for comparing agent harnesses side-by-side. ([HF Space](https://huggingface.co/spaces/harness-hub/harness-leaderboard))

---

### Trending Repos & Projects

1. **[google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)** (Python, 6,069★, +265 today). Official collection of reusable agent skills for the Gemini API, SDK, and model/agent interactions, trending on GitHub daily. Drop them straight into your coding agent to scaffold Gemini Live or multimodal hackathon prototypes faster.
2. **[nexu-io/opentv](https://github.com/nexu-io/opentv)** (TypeScript, 1,128★, Apache-2.0). Open-source alternative to Higgsfield and LibTV packing 200+ viral short-drama and motion-comic templates with one-click remixable workflows. Use it to build an automated AI video studio or interactive storytelling demo.
3. **[cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft)** (Python, 1,079★). Open-source Nano Banana 3 agent skill that generates true-pixel 2D game character sprites with 12 style starters and CC0 2-bone IK 8-direction animations. Great for solo devs entering game-jam or mini-game hackathon tracks.
4. **[hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock)** (Python, 892★, MIT). Turns macOS's native Gemini.app into a zero-popup background CLI and MCP subagent callable directly from Claude Code, Codex, Antigravity, or Cursor. Useful for delegating parallel research or second-opinion passes to Gemini inside your existing agent workflow.
5. **[Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb)** (Python, 822★, Apache-2.0). Autonomous multi-agent 0-day vulnerability research system for closed-source, self-hosted software with live RCE verification against real deployments. Study its architecture for defensive security auditing or automated red-teaming agents.
6. **[xsser/agx](https://github.com/xsser/agx)** (Python, 741★, MIT). Bridges Gemini Web Agent into Antigravity subagents over Tailscale HTTPS MCP to stretch your Gemini quota. Handy for students trying to maximize free-tier model limits during multi-day hackathons.
7. **[xzx34/PaperDraw](https://github.com/xzx34/PaperDraw)** (Python, 661★, Apache-2.0). A specialized harness that lets coding agents like Claude Code and Codex generate publication-ready figures and tables for research papers. Ideal for turning messy hackathon evals or college thesis results into clean diagrams automatically.
8. **[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything)** (Python, 639★, MIT). An agent skill that takes a phone video of a real room or object and reconstructs it in Blender at real-world scale while labeling its measurement guesses. Build spatial-computing, AR/VR, or interior-design demos straight from smartphone footage.
9. **[icodehq/icode-dive](https://github.com/icodehq/icode-dive)** (Go, 553★, Apache-2.0). Open-source, local-first, voice-first computer-use harness built as a Skydive alternative with agent voice support for Claude Code and Codex. Fork it to build hands-free developer workflows or accessibility agents without paid desktop lock-in.
10. **[51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading)** (Python, 1,166★). Dual-track repo covering quant trading fundamentals alongside multi-agent AI trading frameworks (Vibe-Trading, TradingAgents). A ready-made starting point for fintech or algorithmic-trading hackathons.
11. **[Caramel-2 (Product Hunt #2)](https://orangebot.ai/product-hunt-today)** (Open-source voice model). A free, open-source voice model trending at #2 on Product Hunt today for natural, human-sounding speech synthesis. Pair it with a local LLM for zero-cost voice agents.
12. **[DeepSeek Harness Plugins (Show HN)](https://lukstei.com/dsh-plugins/)** (Show HN, 45 pts). A suite of plugins adding Kanban boards, handoffs, sidecars, and YAML workflows to DeepSeek coding harnesses. Borrow the handoff and YAML-workflow patterns for multi-agent orchestration projects. ([HN](https://news.ycombinator.com/item?id=50943885))
13. **[AG-UI Protocol](https://x.com/ataiiam/status/2133638384241529323)** (100M total downloads, 10M+/week). The open Agent-User Interaction protocol crossed 100 million downloads (90x YTD growth) as a standard layer for streaming agent state to frontends. Worth adopting if you want rich interactive agent UIs instead of plain chat boxes.
14. **[aquasecurity/trivy](https://github.com/aquasecurity/trivy)** (Go, 40,855★, +369 today). Open-source security scanner for vulnerabilities, misconfigurations, secrets, and SBOMs across containers, repos, and clouds, resurging on GitHub daily trending. Wire it as an MCP tool for an autonomous DevSecOps agent.

---

### Hackathons

#### Open Hackathons (soonest deadline first, all times IST)
1. **WeMakeDevs Bengaluru Voice AI Mixer (w/ Bolna)** — *In-person (Bengaluru, India)* | Open to builders & students | **19 Dec 2026, 10:00 AM – 4:00 PM IST**. Full-day voice AI learning, building, and networking workshop featuring hands-on Bolna voice agent demos. ([X post](https://x.com/WeMakeDevs/status/2133531313076642197))
2. **WeMakeDevs Bharat Builds Tour — Winter Hacks (w/ AWS Builder Center)** — *Online (India)* | 22,000+ builders registered; open to students & Indian devs | **Live now (Dec 2026)**. Build and ship AWS-powered projects across India with community prizes and AWS Builder Center support. ([X post](https://x.com/WeMakeDevs/status/2133419415165128712))
3. **Terminal 3 Build+Scale Agent Micro Grant** — *Virtual (DoraHacks)* | **$1,800 USD** prize pool | Open globally (Rust, WASM, JavaScript) | **Deadline: 24 Dec 2026, 9:29 PM IST** (confirmed on event page). Fast-turnaround micro-grant hackathon for shipping verifiable agent tooling with GitHub repo + demo video. ([DoraHacks](https://dorahacks.io/hackathon/t3-build-scale-grant))
4. **InnovArt 2027: Art and Technology Hack Day** — *Online (Devpost)* | 14 non-cash prizes | **Students only (ages 13+)**, global | **Deadline: 2 Jan 2027, 10:30 PM IST** (confirmed on event page). Build creative AI, generative art, or interactive tech projects for the arts. ([Devpost](https://innovart2027.devpost.com/))
5. **Bytex Open-Source Trading Engine Hackathon** — *Virtual (DoraHacks)* | **$1,500 USD** prize pool | Open globally | **Deadline: 7 Jan 2027, 5:29 AM IST** (confirmed on event page). Build open-source trading engines, strategies, or AI-assisted trading systems. ([DoraHacks](https://dorahacks.io/hackathon/bytex-trading-engine))
6. **LNMHacks 9.0** — *In-person (LNMIIT, Jaipur, India)* | **$15,000 USD** prize pool | Students & builders | **Submissions: 22–24 Jan 2027; Deadline: 24 Jan 2027, 12:00 PM IST** (confirmed on event page; pre-registration open now). Flagship Indian college hackathon requiring a GitHub link and demo video. ([DoraHacks](https://dorahacks.io/hackathon/lnmhacks9))

#### Notable Winners
- **Durable Intelligence × Anthropic × Microsoft Swarm Engineering Hackathon ($100K 1st Place):** Will Rylands and team took 1st place and $100,000 by building an AI agent swarm that autonomously runs its own space program inside a live physics simulation — launching, escaping orbit, and returning safely. ([X post](https://x.com/will_rylands/status/2133469512674709568))
- **Binance Wallet Agent ID Hackathon:** 20 winners selected out of 672 submissions; **Agentic Coin** took 1st place in the Agent ID Ecosystem Pioneer Award. ([Binance Wallet on X](https://x.com/BinanceWallet/status/2133494761650889097) · [1st place post](https://x.com/Agentic_coin/status/2133539617618247901))

---

### Student Perks & Credits

- **Anthropic Claude Conjectures Research Grants:** Up to **$120,000 in cash grants + $100,000 in Claude API credits** per eligible academic or nonprofit research team investigating any conjecture in the open biology catalog (with additional funding as data is shared publicly). ([Anthropic](https://www.anthropic.com/conjectures) · [X post](https://x.com/AnthropicAI/status/2133613476178256299))
- **Featherless Hackathon Inference Grant:** Offers free cloud inference credits for open-source models plus a 1-month Premium Plan coupon for selected hackathon organizers and participants. ([that.promo](https://that.promo/ai-hackathons))
- **The Grant Index — GPU Credits for Startups (updated 18 Dec):** Freshly updated directory comparing 16 active free GPU-hour and compute-credit programs across GPU clouds, NVIDIA programs, and public supercomputers. ([The Grant Index](https://thegrantindex.com/category/gpu-credits/))

---

### Grok Bots

- **4,990+ Public Grok Bots Directory & Awesome Repo:** `@choopyplug1` highlighted `kydlikebtc/awesome-grokbot` and `botdirectory.ai`, indexing 4,990 one-click public Grok Bots with daily dead-link checks plus 943 copy-paste prompt templates. ([X post](https://x.com/choopyplug1/status/2133696788833927262) · [GitHub](https://github.com/kydlikebtc/awesome-grokbot))
- **4-Bot Chained Outreach Pipeline:** `@coolerwave` shared a 4-Grok-Bot chain across 3 GitHub repos that researched 42 companies, drafted 31 personalized emails (with human approval before sending), and generated 6 replies and 2 demos in 3 days. ([X post](https://x.com/coolerwave/status/2133662889709801782))
- **6-Bot $30 Marketing Team:** `@TheRazgon` broke down a 6-Grok-Bot marketing stack (using `last30days` as the audience scout) that grew from 0 to 6,100 followers and 20M impressions in 55 days for $30. ([X post](https://x.com/TheRazgon/status/2133587309014442138))
- **Non-Technical Solo Builder Showcase:** `@markshaw` (60, non-technical) shared building a "gang of Grok Bots" and 3 working apps for local tradespeople, cleaners, hairdressers, and holiday-let hosts in 4 weeks. ([X post](https://x.com/markshaw/status/2133656233483878766))

---

### Build Idea of the Day

**Build an autonomous open-source quant-research and trading agent for the [Bytex Open-Source Trading Engine Hackathon](https://dorahacks.io/hackathon/bytex-trading-engine) ($1,500 prize, closes 7 Jan 2027, 5:29 AM IST).** Fork the multi-agent architecture from **[51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading)**, run **[Mistral 5 Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)** as the cheap reasoning backbone for strategy generation, and slot **[jina-decision-v1](https://x.com/paperswithcodee/status/2133683986752823464)** in front as a zero-token-generation risk/execution classifier so every trade signal is gated in milliseconds. Stream live agent decisions and backtest telemetry to a clean frontend using the **[AG-UI Protocol](https://x.com/ataiiam/status/2133638384241529323)**, and use **[PaperDraw](https://github.com/xzx34/PaperDraw)** to auto-generate publication-grade backtest charts for your demo video.

---

### What the Field Is Arguing About

- **Western open weights vs. Chinese labs:** Mistral's launch of Mistral 5 Flash and Nano triggered intense debate on X and HN over whether Europe/US open-weight labs can keep pace with DeepSeek, Qwen, and GLM — and whether Mistral's "Ecosystem Open-Weight 5" modified MIT license (which restricts large commercial hosters) counts as truly open. ([HN, 1,054 pts](https://news.ycombinator.com/item?id=50940325) · [X post](https://x.com/SadAlbert10/status/2133601403113513273))
- **Are AI "conjectures" real science or hypothesis spam?** Anthropic's Claude Conjectures drew 303 comments on HN debating whether generating tens of thousands of unverified biology hypotheses accelerates discovery or risks flooding wet labs — even with $100M in validation grants attached. ([HN, 515 pts](https://news.ycombinator.com/item?id=50938868))
- **Self-testing coding agents:** `@anurag_629` sparked a practical builder point: when the same model writes both the implementation and the unit tests, a green build only proves the model agrees with its own assumptions. ([X post](https://x.com/anurag_629/status/2133533920725782995))

---

### Worth Reading in Full

1. **[RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback](https://huggingface.co/papers/2612.25282)** — Top-upvoted HF daily paper (15↑) showing how to stabilize recursive self-improvement when feedback streams are noisy.
2. **[Evaluating AI Agents on Open-Ended Computer Architecture Design](https://huggingface.co/papers/2612.21142)** — Tests how far current agents actually get on open-ended hardware/architecture design rather than toy benchmarks.
3. **[NanoRelive: Interactive Video Replay in Real Time](https://x.com/_akhaliq/status/2133499247727358227)** — Real-time interactive video replay highlighted by `@_akhaliq` (97❤️), pointing toward playable world-model interfaces.
4. **[Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views](https://x.com/_akhaliq/status/2133746372407071091)** — Reconstructs complete 3D scenes from just a few images, with a live app demo alongside the paper.
5. **[Google DeepMind End-of-Year 2026 Researcher Roundtable](https://x.com/GoogleDeepMind/status/2133668566084002058)** — Hannah Fry revisits 2026's biggest DeepMind breakthroughs with Koray Kavukcuoglu, Neel Nanda, Zoubin Ghahramani, and Pushmeet Kohli on recursive self-improvement, interpretability, and AlphaGenome 2.

---

### Quiet Accounts & Access Notes

- **Quiet X accounts (0 new original posts in window):** `@huggingface`, `@karpathy`.
- **Could not open / empty fetches:** Reddit JSON endpoints (`r/LocalLLaMA`, `r/MachineLearning`) returned empty/blocked responses to direct fetch; Unstop's `Goa Buildathon 27` page returned empty markdown; GitHub's language-specific trending subpages (`python`, `typescript`, `rust`, `go`, `jupyter-notebook`) rate-limited concurrent fetches (supplemented via GitHub daily/weekly trending + GitHub Search API for fast-rising AI repos created after Dec 10). No new releases in the window for `llama.cpp`, `vLLM`, `Ollama`, `LangGraph`, or `transformers`.

## Archive

- [2026-12-18](briefs/2026-12-18.md)
- [2026-12-17](briefs/2026-12-17.md)
- [2026-12-16](briefs/2026-12-16.md)
- [2026-12-15](briefs/2026-12-15.md)
- [2026-12-14](briefs/2026-12-14.md)
- [2026-12-13](briefs/2026-12-13.md)
- [2026-12-12](briefs/2026-12-12.md)
- [2026-12-11](briefs/2026-12-11.md)
- [2026-12-10](briefs/2026-12-10.md)
- [2026-12-09](briefs/2026-12-09.md)
- [2026-12-08](briefs/2026-12-08.md)
- [2026-12-07](briefs/2026-12-07.md)
- [2026-12-06](briefs/2026-12-06.md)
- [2026-12-05](briefs/2026-12-05.md)
- [2026-12-04](briefs/2026-12-04.md)
- [2026-12-03](briefs/2026-12-03.md)
- [2026-12-02](briefs/2026-12-02.md)
- [2026-12-01](briefs/2026-12-01.md)
- [2026-11-30](briefs/2026-11-30.md)
- [2026-11-29](briefs/2026-11-29.md)
- [2026-11-28](briefs/2026-11-28.md)
- [2026-11-27](briefs/2026-11-27.md)
- [2026-11-26](briefs/2026-11-26.md)
- [2026-11-25](briefs/2026-11-25.md)
- [2026-11-24](briefs/2026-11-24.md)
- [2026-11-23](briefs/2026-11-23.md)
- [2026-11-22](briefs/2026-11-22.md)
- [2026-11-21](briefs/2026-11-21.md)
- [2026-11-20](briefs/2026-11-20.md)
- [2026-11-19](briefs/2026-11-19.md)
- [2026-11-18](briefs/2026-11-18.md)
- [2026-11-17](briefs/2026-11-17.md)
- [2026-11-16](briefs/2026-11-16.md)
- [2026-11-15](briefs/2026-11-15.md)
- [2026-11-14](briefs/2026-11-14.md)
- [2026-11-13](briefs/2026-11-13.md)
- [2026-11-12](briefs/2026-11-12.md)
- [2026-11-11](briefs/2026-11-11.md)
- [2026-11-10](briefs/2026-11-10.md)
- [2026-11-09](briefs/2026-11-09.md)
- [2026-11-08](briefs/2026-11-08.md)
- [2026-11-07](briefs/2026-11-07.md)
- [2026-11-06](briefs/2026-11-06.md)
- [2026-11-05](briefs/2026-11-05.md)
- [2026-11-04](briefs/2026-11-04.md)
- [2026-11-03](briefs/2026-11-03.md)
- [2026-11-02](briefs/2026-11-02.md)
- [2026-11-01](briefs/2026-11-01.md)
- [2026-10-31](briefs/2026-10-31.md)
- [2026-10-30](briefs/2026-10-30.md)
- [2026-10-29](briefs/2026-10-29.md)
- [2026-10-28](briefs/2026-10-28.md)
- [2026-10-27](briefs/2026-10-27.md)
- [2026-10-26](briefs/2026-10-26.md)
- [2026-10-25](briefs/2026-10-25.md)
- [2026-10-24 week](briefs/2026-10-24-week.md)
- [2026-10-24 sweep](briefs/2026-10-24-sweep.md)
- [2026-10-24 0900](briefs/2026-10-24-0900.md)
- [2026-10-24](briefs/2026-10-24.md)

## Tracking files

- [watchlist.csv](watchlist.csv) — X accounts and searches being tracked for the briefs
- [seen_log.csv](seen_log.csv) — every link already reported, to avoid duplicates
