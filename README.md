# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-22

## Daily X Brief — Tuesday, 22 December 2026

**Sources checked:** 15 X watchlist accounts, 6 X watchlist searches, GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook), Hugging Face (trending models, Spaces, datasets, daily papers), Hacker News (front page & Show HN), Reddit (r/LocalLLaMA & r/MachineLearning via web search), Product Hunt AI launches, OSS release Atom feeds (llama.cpp, vLLM, Ollama, LangGraph, transformers), Devpost API & AI catalog, Unstop, DoraHacks, lablab.ai, MLH, Kaggle, LinkedIn public posts, and major AI news outlets & lab blogs.

**TL;DR**
- **Frontier drop day across four labs:** OpenAI unveiled **OpenAI Voyager** with **GPT-Ada** and **GPT-6.2 Cyber** (which patches binaries without source code), Anthropic launched **Claude Opus 5.6 and Sonnet 5.6** (making Sonnet 5.6 the new Free-tier default), Mistral released the **Voxtral 3.1** audio family, and Moonshot launched **Kimi K3.2 Flash** with a 1M context window.
- **Anthropic's 5.6 launch gets overshadowed by its own safeguards:** Hacker News's #1 post ("Opus 5.6 can't write a tokenizer") and mathematicians reporting blocked number-theory queries ignited a firestorm over Anthropic's pretraining-research guardrails, fueling a grassroots push (**commontraces.org**) to open-source coding-agent logs.
- **Security wake-up call & fresh student hackathons:** JFrog uncovered 4,000 malicious agent skills on `skills.sh` delivering a Windows infostealer, while the PayPal AI Hackathon and Firebase `#BuildHybridAI` announced winners and **ContextCon** ($10K, closes 17 Jan) and **Cosmo Hacks 2026** ($1.7K, closes 19 Jan IST) are open for student builders.

---

### The One Thing That Matters Most

**Frontier capabilities just jumped a full rung in a single 24-hour window—and the split between gated enterprise frontier models and open developer tooling is now stark.** OpenAI's new **Voyager** program puts **GPT-Ada** in the hands of select partners for silicon design, 3D/Unreal game creation, robotics, and physics—while simultaneously releasing **GPT-6.2 Cyber** for autonomous binary exploit discovery and patching ([OpenAI Voyager](https://openai.com/index/voyager/) · [GPT-6.2 Cyber](https://openai.com/index/introducing-gpt-6-2-cyber/)). Hours later, Anthropic shipped **Claude Opus 5.6 and Sonnet 5.6** at unchanged pricing—with Sonnet 5.6 now the default on Claude's free plan—yet developers immediately hit aggressive refusals on benign tokenizer and pure-math prompts ([Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [Simon Willison](https://simonwillison.net/2026/Dec/21/claude-5-6/)). For a student builder, the takeaway is immediate: you can now build with Sonnet 5.6 for free, Voxtral 3.1 at $0.21/hour of speech, and Kimi K3.2 Flash's 1M context—while keeping a local/open-weights fallback so upstream policy blocks never break a hackathon demo.

---

### AI News

#### Labs & Models
- **OpenAI launches Voyager program and GPT-Ada:** OpenAI introduced Voyager, a gated program giving selected companies and researchers early access to next-generation frontier models starting with GPT-Ada, showcasing single-prompt Blender scenes, RISC-V CPU design, robotics control, physics breakthroughs, and a safe-Rust JS engine built in two days. For student builders, Voyager signals that frontier labs are starting to tier their strongest models for enterprise partners before broad API release, making open-source spin-offs like `jillclimb` worth studying closely. ([OpenAI](https://openai.com/index/voyager/) · [Physics post](https://openai.com/index/gpt-ada-physics/) · 21 Dec, 7:38 PM IST)
- **Anthropic launches Claude Opus 5.6 and Sonnet 5.6 (Sonnet 5.6 now Free default):** Both models ship at 5.5 pricing with major gains in coding, spatial reasoning, 3D artifact generation ("Claude 3D Builds"), and proactive work via Claude Duet. Making Sonnet 5.6 the default on the Free tier gives students immediate zero-cost access to near-frontier coding and UI/3D prototyping. ([Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [X post](https://x.com/AnthropicAI/status/2135097431272693850) · 22 Dec, 1:07 AM IST)
- **OpenAI unveils GPT-6.2 Cyber for autonomous exploit discovery and patching:** Available to vetted security teams via Daybreak Red (including Amazon Bedrock), GPT-6.2 Cyber finds exploits, writes and tests firmware patches even without source code, and red-teams its own fixes. It marks a major step change in automated AppSec and shows where security-focused hackathon tools and benchmarks are heading. ([OpenAI](https://openai.com/index/introducing-gpt-6-2-cyber/) · [X post](https://x.com/OpenAI/status/2135114759423078503) · 22 Dec, 2:16 AM IST)
- **Moonshot AI launches Kimi K3.2 Flash (1M context, open weights coming):** Moonshot released its first speed- and cost-optimized Flash model featuring a 1M token context window and native image/video input, rolling out now in Kimi Code/Work with API access and open weights promised in the coming weeks. A fast, long-context multimodal model with upcoming open weights is ideal for repo-wide coding agents and video-understanding hackathon builds. ([Kimi Blog](https://www.kimi.ai/blog/kimi-k3-2-flash) · 21 Dec, 11:30 PM IST)

#### Products & APIs
- **Mistral ships Voxtral 3.1 audio family (4 STT/TTS models in Public Preview):** Mistral launched Voxtral Mini/Small Transcribe 3.1 ($0.0035/min offline, or ~$0.21/hour), sub-500ms Realtime transcription ($0.008/min), and Voxtral Mini TTS 3.1 with cross-lingual voice cloning at roughly one-sixth the price of ElevenLabs Eleven v4. Student teams building voice agents or multilingual lecture/meeting tools can now ship studio-grade speech pipelines at hackathon-friendly unit costs. ([Mistral Docs](https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family) · [X post](https://x.com/MistralAI/status/2135110060615356871) · 22 Dec, 1:58 AM IST)
- **Google DeepMind brings Antigravity to Android & iOS and highlights 10,000+ researchers:** Google shipped Antigravity mobile apps and reported that over 10,000 academic and nonprofit researchers are using Gemini in Antigravity—solving a decades-old quantum physics problem verified in Lean and doubling CASP17 AlphaFold 3 accuracy on hard targets. Students and researchers now have a free mobile-to-desktop agent workflow for science and code experiments. ([Antigravity Blog](https://antigravity.google/blog/antigravity-mobile/) · [DeepMind X](https://x.com/GoogleDeepMind/status/2135015329130844295) · 21 Dec, 7:41 PM IST)

#### Policy & Security
- **JFrog uncovers 4,000 malicious agent skills on `skills.sh` delivering a Windows infostealer:** Security researchers documented the "LeaderboardCoup" campaign, where attackers flooded the agent-skill ecosystem with thousands of trojanized skills to steal credentials and browser data. If you install third-party skills or MCP servers for coding agents, audit their source and pin versions—supply-chain attacks on agent extensions are now active in the wild. ([JFrog Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) · 21 Dec, 9:30 PM IST)
- **US Senate unanimously passes sweeping AI chip export curb bill:** In an 11th-hour vote, the US Senate passed legislation expanding AI chip export controls targeting high-end accelerators amid concerns over China-bound shipments. Tighter export regimes keep sovereign compute and efficient small/quantized models central to global AI infrastructure. ([POLITICO](https://www.politico.com/news/2026/12/20/senate-passes-chip-curbs-targeting-nvidia-at-11th-hour-01222266) · [Al Jazeera](https://www.aljazeera.com/news/2026/12/21/us-senate-passes-chip-export-controls-amid-nvidia-scandal) · 21 Dec, 10:30 AM IST)
- **Anthropic details 14-day "speed limit" pilot on AI self-improvement:** Anthropic disclosed piloting a two-week restriction preventing a new internal frontier model from being used to build more capable successor models while still allowing safety work. It shows frontier labs experimenting with operational brakes on recursive self-improvement alongside public alignment overviews. ([Anthropic X](https://x.com/AnthropicAI/status/2135163825662177436) · 22 Dec, 5:31 AM IST)

#### India
- **Sarvam AI co-founder Vivek Raghavan outlines "Full-Stack AI for Bharat" roadmap:** Speaking to ET NOW, Raghavan said Sarvam is focused on building an India-first full-stack AI platform spanning infrastructure, models, and agent harnesses so external startups and developers can build apps for Bharat, while calling an IPO "very far off." For Indian student builders, Sarvam's push into open application harnesses signals growing local API and ecosystem opportunities tailored to Indian languages and workflows. ([ET NOW on X](https://x.com/ETNOWlive/status/2134983658943729874) · 21 Dec, 5:35 PM IST)

---

### New Models and Weights

| Model | Maker | Size | License | Why it matters | Link |
| --- | --- | --- | --- | --- | --- |
| **GPT-Ada** | OpenAI | Undisclosed | Proprietary (Voyager) | Frontier model for chip design, 3D/Unreal games, physics, and robotics | [OpenAI](https://openai.com/index/voyager/) |
| **GPT-6.2 Cyber** | OpenAI | Undisclosed | Proprietary (Daybreak Red) | Autonomous binary exploit discovery, patching without source, and red-teaming | [OpenAI](https://openai.com/index/introducing-gpt-6-2-cyber/) |
| **Claude Opus 5.6 & Sonnet 5.6** | Anthropic | Undisclosed | Proprietary (API / Free) | Stronger coding, spatial/3D Builds; Sonnet 5.6 is new Claude Free default | [Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) |
| **Voxtral 3.1 (4 models)** | Mistral AI | Mini / Small | Proprietary (API Preview) | 54-lang STT at $0.0035/min, <500ms realtime STT, and TTS at 1/6 ElevenLabs cost | [Mistral Docs](https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family) |
| **Kimi K3.2 Flash** | Moonshot AI | Undisclosed (Flash) | Weights coming soon | 1M context, native image/video input, speed & cost optimized for daily coding | [Kimi Blog](https://www.kimi.ai/blog/kimi-k3-2-flash) |
| **LTX-2.5** | Lightricks | Video gen | Open weights (HF) | Trending #1 image-to-video model on Hugging Face (16.7K likes, 3.5M downloads) | [Hugging Face](https://huggingface.co/Lightricks/LTX-2.5) |
| **Qwen4-35B-A3B-GGUF** | Unsloth / Qwen | 35B MoE (3B active) | Open weights (GGUF) | Quantized local MoE multimodal model surging on HF (40M+ downloads) | [Hugging Face](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) |
| **Muse-Glimmer-1.5-30B-GGUF** | Unsloth / Muse | 30B | Open weights (GGUF) | Top trending local coding/vision GGUF tested head-to-head on single RTX 3090 | [Hugging Face](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) |

---

### Benchmarks and Leaderboards

- **Voxtral 3.1 climbs voice leaderboards:** Voxtral Small Transcribe 3.1 posts 37% fewer errors than ElevenLabs Scribe v3 across all 21 tested languages (#3 on David AI's DAIS-2 ASR benchmark), while Voxtral Mini TTS 3.1 ranks #3 on Artificial Analysis's Provider Voice Arena, matching ElevenLabs Eleven v4 at ~1/6 the cost ([Mistral X](https://x.com/MistralAI/status/2135110060615356871)).
- **Mistral 5 hits Pareto frontier on Artificial Analysis & Agent Arena:** Mistral highlighted Mistral 5 setting a new cost-performance Pareto frontier across Artificial Analysis and Agent Arena, with Flash scoring 83/100 on Turiq Bench at ~70x lower cost than Claude Fable 5.2 ([Mistral X](https://x.com/MistralAI/status/2135053639202844831)).
- **Kimi K3.2 Flash vs. open-weight peers:** Early benchmark comparisons circulated on X show K3.2 Flash beating DeepSeek-v4.1-Flash-1214 on 29/33 benchmarks and MiniMax M4 on 28/29 ([X post](https://x.com/ItsmeAjayKV/status/2135206516131328421)).
- **NVIDIA 3B-active open coding model sparks debate:** Community benchmarks highlighted NVIDIA's 3B-active MoE open coding model scoring 85.3 on Terminal-Bench 2.1 and 75.7 on SWE-bench Verified ([X post](https://x.com/Rumii_404/status/2134988746328322341)).
- **Single-3090 local coding shootout:** A 144-run community benchmark on r/LocalLLaMA compared Glimmer 1.5, Qwen3.8-27B, Flash-Next, Qwen4-35B, and Nemotron 3 with 128k prefill on a single RTX 3090 ([r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1yptgaf/144_coding_runs_on_a_single_3090_glimmer_15_vs/)).

---

### Trending Repos and Projects

1. **[openai/jillclimb](https://github.com/openai/jillclimb)** *(Rust)* — An experimental JavaScript engine written in 100% safe Rust with zero external dependencies and versioned state snapshots, built by one OpenAI engineer with GPT-Ada in two days. You can study it as a reference for AI-assisted systems programming or embed its time-travel snapshot JS runtime in sandboxed agent tools.
2. **[google/GNM](https://github.com/google/GNM)** *(Python · 6,952 ★ · +1,839 today)* — Google's open ecosystem of parametric human models and perception stacks, starting with GNM Head. You can build real-time 3D avatar tracking, facial animation, or AR/VR telepresence pipelines on top of open perception weights.
3. **[NVIDIA/garak](https://github.com/NVIDIA/garak)** *(Python · 11,997 ★ · +678 today)* — NVIDIA's open-source LLM vulnerability scanner packing 190+ probes for jailbreaks, prompt injections, data leakage, and agent-stack exploits. You can wire it into CI/CD or a hackathon security dashboard to red-team any LLM app automatically before shipping.
4. **[deepseek-ai/3FS](https://github.com/deepseek-ai/3FS)** *(C++ · 11,696 ★ · +396 today)* — DeepSeek's high-performance distributed file system built specifically for AI training and KV-cache inference workloads. Systems-focused builders can benchmark its NVMe/RDMA storage patterns or use it to study how frontier labs eliminate I/O bottlenecks.
5. **[MengTo/Skills](https://github.com/MengTo/Skills)** *(HTML · 12,558 ★ · +505 today)* — A curated pack of UI/UX design skills for Claude Code, Codex, Cursor, and Gemini CLI from DesignCode. You can drop these skills into your coding agent to generate cleaner, production-grade front-end layouts during hackathons.
6. **[Pi Roam](https://pi.dev/roam)** *(Web / CLI · 726 pts on HN)* — A browser-and-desktop collaborative workspace that brings the malleability of the Pi coding agent out of the terminal so you can craft and share agentic apps from any device. You can use it to spin up shared coding, email/calendar, or game-building agent workstations with teammates.
7. **[commontraces.org](https://commontraces.org/)** *(CLI / Dataset · 507 pts on HN)* — A crowdsourced, CC0 public-domain repository of real coding-agent execution traces with built-in secret redaction. You can contribute your own sanitized traces or download the corpus to fine-tune and evaluate open-weight coding agents.
8. **[Kiln-AI/Kiln](https://github.com/Kiln-AI/Kiln)** *(Python / Desktop · featured by @GithubProjects)* — An all-in-one desktop workbench and Python library for building, evaluating, and optimizing AI systems with RAG, MCP, fine-tuning, and synthetic data generation. You can use it to let non-coding teammates rate outputs and build eval datasets before shipping a hackathon app.
9. **[andrewyng/aisuite](https://github.com/andrewyng/aisuite)** *(Python · MIT · featured by @GithubProjects)* — A unified Python chat API that lets you swap LLM providers by changing a single model string, with built-in tool calling and MCP support. It is ideal for keeping a multi-provider fallback (e.g., Claude + Kimi + local Ollama) in one codebase.
10. **[Ray-lea/Argus](https://github.com/Ray-lea/Argus)** *(Rust · 31,331 ★ · +11,237 this week)* — A modern, high-speed Windows task manager built with Rust and GPUI Kit that topped GitHub's weekly chart. Rust and systems devs can mine its GPUI architecture for building crisp, native desktop AI monitors and dev tools.
11. **[jordanful/supergif](https://github.com/jordanful/supergif)** *(Show HN · 180 pts)* — A fresh take on GIF compression revisiting the 38-year-old format for much smaller animated captures. You can plug it into hackathon demo pipelines to embed crisp, lightweight product loops in READMEs and Devpost submissions.
12. **[FedNazar/KittenRed](https://github.com/FedNazar/KittenRed)** *(Show HN · 82 pts)* — A new compression library aiming for zlib -9 compression ratios with LZ4-like decode speeds. You can test it for fast local dataset loading or compacting agent trace logs.
13. **[Google Cloud 1M Agent Sandboxes on GKE](https://x.com/Saboo_Shubham_/status/2134878246651244852)** *(Kubernetes / Open Source · 1,275 likes on X)* — Open-source GKE setup demonstrating 1 million isolated AI agent sandboxes spun up in under 28 seconds with zero failures. You can adapt its isolation blueprint to run untrusted agent-generated code safely at scale.
14. **[llama.cpp b13595](https://github.com/ggml-org/llama.cpp/releases/tag/b13595)** *(C++ · released 22 Dec)* — Continuous nightly release keeping local GGUF inference current with the latest MoE and multimodal architectures like Qwen4-35B-A3B and Glimmer 1.5. Pull the latest build if you are running local models on a laptop or single GPU.

---

### Hackathons

#### Open Hackathons (soonest deadline first)
1. **Dev Winter of Creativity** — Prize: Non-cash/recognition · Online · Open globally · **Closes 22 Dec 2026** (today; check page for exact UTC cutoff) · [Devpost](https://devwoc.devpost.com/)
2. **Christmas Build Cafe – Kiro Build Challenge** — Prize: Non-cash/recognition · In-person (COCIS Block A) · Beginner-friendly ML/AI · **Closes 25 Dec 2026** · [Devpost](https://christmas-build-cafe-kiro.devpost.com/)
3. **CrackleHacks** — Prize: $335 · Online · High school students (13+), global · **Closes 30 Dec 2026** · [Devpost](https://cracklehacks.devpost.com/)
4. **305 CodeFest Edition December 2026** — Prize: Non-cash/recognition · Online · Beginner-friendly, Cybersecurity & Education · **Closes 31 Dec 2026** · [Devpost](https://305codefestdec2026.devpost.com/)
5. **AQX Sports Analytics Data Bowl 5.0** — Prize: Non-cash/recognition · Online · Open, beginner-friendly data/ML · **Closes 5 Jan 2027** · [Devpost](https://aqxanalyticsfive.devpost.com/)
6. **CodeTheCure Winter Hackathon: Advancing the Future of Oncology** — Prize: Non-cash/recognition · Online · Health & AI, beginner-friendly · **Closes 6 Jan 2027** · [Devpost](https://codethecure-winter-hackathon.devpost.com/)
7. **ContextCon: Remember Everything (HackerEarth × YugabyteDB Meko)** — Prize: **$10,000** · Online, free · Open globally; build AI agents with shared memory on Meko · **Closes 17 Jan 2027** · [HackerEarth](https://www.hackerearth.com/challenges/hackathon/contextcon-remember-everything/)
8. **Cosmo Hacks 2026** — Prize: **$1,700 cash** · Online, free · Students 13+, global (3,860+ participants) · **Closes 19 Jan 2027, 3:30 AM IST** (18 Jan, 5:00 PM EST) · [Devpost](https://cosmohacks.devpost.com/)
9. **Jan 24th AI Hackathon (LinkedIn)** — Prize: TBA · Online or in-person · Open to 7th grade through graduate students · **Event date: 24 Jan 2027** · [LinkedIn](https://www.linkedin.com/posts/jamesbarrood_looking-forward-to-a-dynamic-jan-24th-ai-activity-7419450692706181122-br7M)
10. **unihacks** — Prize: Non-cash/recognition · Online · Youth/student builders, Education & Social Good · **Closes 25 Jan 2027** · [Devpost](https://unihacks-youth.devpost.com/)

#### Notable Winners
- **PayPal AI Hackathon** (35,788 builders, 4,787 projects): **1st ($12,000) Hold On** places PayPal authorization holds on suspected scam payments for older adults and lets an AI assistant + family member approve or void; **2nd ($8,000) PlusOne** turns multilingual livestream chat orders into one-tap PayPal checkout; **3rd ($5,000) Fastforward** time-travels PayPal subscription billing cycles for instant dev & AI-agent testing ([PayPal Developer Blog](https://developer.paypal.com/community/blog/PayPal_AI_Hackathon_Winners/)).
- **Firebase `#BuildHybridAI` 2026** (6,647 participants, 1,900+ projects, $30,000 cash): **Grand Prize: Spare Key**, **1st Runner Up: Afterlist**, **2nd Runner Up: lowercase**, **Best iOS: Point Last Seen**, **Best Android: Panel**, **Best Web/Chrome: Tiza**—all blending on-device inference with cloud fallback via Firebase AI Logic ([Firebase on X](https://x.com/Firebase/status/2135109943732658497)).

---

### Student Perks and Credits

- **Claude Sonnet 5.6 free for all accounts:** Anthropic made Sonnet 5.6 the default model on claude.ai's Free plan, unlocking near-frontier coding and Claude 3D Builds without a paid subscription ([Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)).
- **Hugging Face Training Agents Course (Units 3 & 4 live):** Free, self-paced course teaching how to train and evaluate AI agents—Units 3 and 4 just dropped for winter break ([Hugging Face on X](https://x.com/huggingface/status/2135035560389652624)).
- **Elite Coders Winter of Code 2027 (ECWoC '27):** Open-source contribution program for students accepting registrations via LinkedIn ([LinkedIn](https://www.linkedin.com/posts/nishantrana07_ecwoc27-elitecoders-winterofcode-activity-7539245510855917568-KPBT)).

---

### Grok Bots

- **EggDock — a Grok Bot-built "second brain" for multi-bot teams:** `@Texas_Twins_Dad` had Grok Bot build EggDock, a shared workspace where multiple Grok Bots store memories, notes, and hand tasks off to one another ([X post](https://x.com/Texas_Twins_Dad/status/2135102770315501664)).
- **30 self-improving Grok Bot templates:** `@_Aquarelle` shared a curated list of 30 Grok Bots designed to turn a single bot into a team that tracks and learns from its own mistakes ([X post](https://x.com/_Aquarelle/status/2135061757559296012)).
- **Meta-bot builder workflow:** A viral clip highlighted SpaceXAI engineer Shub Gaur running a Grok Bot inside its own cloud computer that spawns and tests new Grok Bots autonomously ([X post](https://x.com/kairinkk/status/2135019313006354662)), alongside a playbook on treating Grok Bots as an intelligent agent team rather than one-shot prompts ([X post](https://x.com/Rel1vs337/status/2135017681581465914)).

---

### Build Idea of the Day

**Build "MemGuard" for [ContextCon ($10,000, closes 17 Jan)](https://www.hackerearth.com/challenges/hackathon/contextcon-remember-everything/):** a shared-memory security co-pilot for multi-agent teams powered by YugabyteDB's Meko, **[NVIDIA/garak](https://github.com/NVIDIA/garak)**, and **[Mistral Voxtral 3.1](https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family)**. Whenever an agent installs a new skill or ingests external context, MemGuard runs a fast `garak` probe suite, stores verified vulnerability fingerprints and provenance tags in shared Meko memory (inspired by PayPal winner *Hearsay* and today's `skills.sh` infostealer campaign), and blocks poisoned skills across every teammate's agent. Add a sub-500ms Voxtral 3.1 voice briefing mode so developers can ask "what did my agents learn or block overnight?" in any of 46+ languages, using **[andrewyng/aisuite](https://github.com/andrewyng/aisuite)** to route between free Claude Sonnet 5.6 and local `llama.cpp` models.

---

### What the Field Is Arguing About

- **Anthropic's over-triggering "pretraining research" refusals in Opus 5.6:** Developers and academics flooded HN and X after discovering Opus 5.6 refuses to write a basic tokenizer (#1 on HN with 1,042 points: [shared chat](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1)) and blocks pure math questions in number theory and algebraic geometry ([Daniel Litt on X](https://twitter.com/littmath/status/2135122318204526837)). Critics argue the safeguard punishes everyday engineers and researchers without stopping actual frontier-lab misuse, while open-source advocates are responding by launching [commontraces.org](https://commontraces.org/) to pool real coding-agent logs for open models ([Jonat.li essay](https://www.jonat.li/writing/share-your-traces)).

---

### Worth Reading in Full

1. **[Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/)** — Simon Willison's hands-on test of Claude 5.6's 3D/video leaps vs. its frustratingly hair-trigger safety refusals.
2. **[Don't cancel your subscriptions, open-source your traces](https://www.jonat.li/writing/share-your-traces)** — The argument behind `commontraces.org` on why sharing real agent logs is the fastest way to close the open-weights coding gap.
3. **[CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery](https://huggingface.co/papers/2612.18102)** — Top upvoted HF daily paper, timely right alongside OpenAI's GPT-6.2 Cyber release.
4. **[SpaghettiCodeBench: Benchmarking Repository Maintainability Beyond Task Completion](https://huggingface.co/papers/2612.25624)** — Measures whether coding agents actually keep repos maintainable instead of just passing unit tests with messy hacks.
5. **[Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets](https://huggingface.co/papers/2612.29781)** — Practical multi-model orchestration pattern for getting strong reasoning out of tight student token budgets (bonus: [jina-embeddings-v5.1-omni](https://huggingface.co/papers/2612.31221) for multimodal RAG).

---

### Quiet Accounts & Access Notes

- **Quiet watchlist accounts (no new posts in window):** `@AIatMeta`, `@karpathy`.
- **Access notes:** Direct unauthenticated GitHub REST API requests for star counts returned errors (rate-limited), so star counts for `jillclimb`, `Kiln`, and `aisuite` were omitted rather than guessed; GitHub Trending daily/weekly/language pages were fetched cleanly via webFetch.

## Archive

- [2026-12-22](briefs/2026-12-22.md)
- [2026-12-21](briefs/2026-12-21.md)
- [2026-12-20](briefs/2026-12-20.md)
- [2026-12-19](briefs/2026-12-19.md)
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
