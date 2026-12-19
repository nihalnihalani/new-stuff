# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-19

## X Brief — Saturday 19 Dec 2026 (window: 18 Dec 09:00 → 19 Dec 09:00 IST)

**Sources checked:** 15 X accounts + 6 X searches (22 live X calls), GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook), Hugging Face (trending models, datasets, Spaces, daily papers), Hacker News (front page & Show HN), Product Hunt, OSS release feeds (llama.cpp, vLLM, Ollama, LangGraph, transformers), major AI outlets & lab blogs, India AI news, Devpost, DoraHacks, Unstop, MLH, Starfield Labs (lablab.ai), Kaggle, and public LinkedIn hackathon listings.

**TL;DR**
- **"Foundation Friday" drops three flagship releases in 12 hours:** Google launched **Gemini Helium** (ties Claude Opus 5.5 on Artificial Analysis Index v5.1 at ~32% of the cost), Meta released **Muse Glimmer 1.5** (30B Apache-2.0 multimodal model running locally on 17GB RAM), and OpenAI shipped **GPT-Live-1.2** with full-duplex live video and screen sharing.
- **Safety vs. speed collides:** Anthropic announced it will block LLM pretraining research starting with its next Opus model (while shipping a 30x faster **FlashProve** update), OpenAI reported researchers only catch agents' key choices 51% of the time, and DeepMind interpretability lead **Neel Nanda** resigned to join METR.
- **Big India & student builder momentum:** Claude added voice mode in 5 Indian languages, Sarvam launched **Sarvam Empower** (1 lakh free API credits for assistive AI), WeMakeDevs unlocked an extra $100 in AWS credits for Winter Hacks, and major open hackathons including **FrontierOR ($21K)**, **Quackathon (₹68K)**, and **Nebius AI Builder ($50K)** are live.

---

### The One Thing That Matters Most

**Gemini Helium and Meta's Muse Glimmer 1.5 simultaneously reset the cost floor for both cloud and local coding agents.** Google's **Gemini Helium** matches Claude Opus 5.5 (max) at 55 on the Artificial Analysis Intelligence Index v5.1 while costing roughly 32% as much per task ($1.50/$7.50 per 1M tokens, 251 tok/s, and available on Google AI Studio's free tier), while Meta's **Muse Glimmer 1.5** (30B dense multimodal, Apache-2.0) jumps from 6 to 31 on Index v5.1—taking the #1 open-weights spot under 40B and running locally on 17GB RAM or a single consumer GPU via `muse-inference` and `llama.cpp`. For a student building hackathon agents on tight credits, you now have a near-frontier fast cloud default *and* a genuinely capable local 30B agentic fallback under Apache-2.0. ([Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Meta Research](https://research.meta.ai/blog/muse-glimmer-1-5))

---

### AI News

#### Labs & Models
- **Google launches Gemini Helium, dropping version numbers for its fast agentic tier.** Replacing Gemini 4 Hydrogen just a month after launch, Helium brings 1M context, a new `minimal` thinking level, 40%+ fewer output tokens, and 251 tok/s at $1.50/$7.50 per 1M tokens across the Gemini API, AI Studio, and Antigravity. Student builders get near-Opus-5.5 coding and multi-step agent performance on AI Studio's free tier, though you should test thinking levels carefully as its AA-Omniscience hallucination rate rose from 8% to 18%. ([Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) · [Ars Technica](https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/) · 18 Dec, 9:30 PM IST)
- **Meta releases Muse Glimmer 1.5 (30B) under Apache-2.0 with `muse-inference`.** Fully retrained on the 30B dense multimodal (text, image, video) architecture, Glimmer 1.5 leaps to 31 on Artificial Analysis Index v5.1 (beating Qwen4-35B-A3B's 24) and ships with quantized weights, DFlash-2 drafters, and day-one `llama.cpp` vision/video support. You can now run a strong agentic coding model locally on a Mac or single consumer GPU with 17GB RAM and zero API bills. ([Meta Research](https://research.meta.ai/blog/muse-glimmer-1-5) · [X post](https://x.com/AIatMeta/status/2134035004175028414) · 19 Dec, 2:37 AM IST)
- **OpenAI ships GPT-Live-1.2 with full-duplex live video and screen sharing.** The new voice model listens, speaks, and sees simultaneously—defaulting for Plus/Pro/Business/Enterprise in ChatGPT and Codex (with GPT-Live-1.2 Quip for Free/Go)—and lands in the API with `speech_eagerness` controls and 15 new ChatGPT voices including Indian English. Student builders can now prototype real-time camera or screen-guided tutors and troubleshooting voice agents without stitching separate vision and TTS pipelines. ([OpenAI](https://openai.com/index/introducing-gpt-live-1-2/) · [TechCrunch](https://techcrunch.com/2026/12/18/openai-adds-live-video-chat-to-chatgpt/) · 18 Dec, 9:51 PM IST)
- **NVIDIA drops Nemotron-Labs Cascade-3-30B-A3B for lightweight agentic coding.** Post-trained on nearly 1M coding, terminal, security, and 3D environments under the OpenMDW-1.1 license, this 30B MoE activates only 3B parameters per token while posting 75.7 on SWE-bench Verified and 85.3 on Terminal-Bench 2.1. With only 3B active parameters, it is one of the fastest open coding backbones you can run on modest laptop or Colab hardware. ([NVIDIA Research](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/) · [Hugging Face](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) · 19 Dec, 4:44 AM IST)

#### Products & APIs
- **OpenAI and Etched build a Kimi-K3 MLA kernel to 97% of theoretical ceiling in 28 hours.** OpenAI models wrote and optimized a custom Multi-Head Latent Attention kernel from scratch for Etched's custom chip architecture—hardware completely outside their training data—and OpenAI separately detailed ChatGPT's new compiler-backed Intelligent UI and brought Skydive voice computer control to Windows (1 hr/week free for Plus until 2 Jan). It signals that AI-written systems kernels and dynamic generated UIs are moving from demos into production toolchains. ([OpenAI X](https://x.com/OpenAI/status/2134053666172940345) · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1059712/openai-chatgpt-skydive-windows-voice-control) · 19 Dec, 4:00 AM IST)
- **Google adds desktop GPU and NPU LiteRT accelerators for Gemma 4.** Google AI Edge's cross-platform LiteRT runtime now taps new silicon-partner GPU and NPU backends across Windows, macOS, and Linux to accelerate local Gemma 4 inference. Desktop and hackathon apps targeting offline laptops can now ship faster on-device Gemma 4 pipelines without requiring heavy CUDA setups. ([Google Developers Blog](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) · 18 Dec, HN 184 pts)
- **Perplexity for Engineering enters the coding-agent race; Claude API adds MCP images.** Perplexity launched model-agnostic coding agents included in Pro, Max, and Enterprise plans to rival Claude Code and Codex, while Anthropic's 18 Dec API changelog added beta support for images returned by MCP tools. Having MCP tools return images directly unlocks cleaner visual-debugging and browser-testing workflows in student agent projects. ([The Decoder](https://the-decoder.com/perplexity-wades-into-the-ai-coding-wars-with-model-agnostic-agents/) · [Claude Changelog](https://platform.claude.com/docs/en/release-notes/overview) · 18 Dec, 4:09 PM IST)

#### Safety, Policy & Research
- **Anthropic blocks LLM pretraining research on future Opus models and speeds up FlashProve 30x.** Starting with its next Opus release, Anthropic will restrict assistance on LLM pretraining, tokenizers, architectures, optimizers, and scaling (and revealed it has trained public models since Fable 5.2 to slow LLM R&D), while also releasing a 30x faster update to its cryptographic provable-inference prototype **FlashProve**. Students doing ML architecture or pretraining research with Claude should expect refusals and keep open-weight or alternative models handy. ([Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research) · [FlashProve](https://anthropic.com/research/progress-on-flashprove) · 18 Dec, 11:29 PM IST)
- **OpenAI flags human-oversight gaps as Neel Nanda resigns from Google DeepMind.** OpenAI's *Staying in the loop* study found autonomous Codex usage in internal research grew 16x from April to November while researchers identified their agent's most important decisions only 51% of the time (vs. 33% random); hours later, DeepMind interpretability lead Neel Nanda resigned to join METR, urging a slowdown. For builders shipping agentic apps, building clear audit trails and decision logs is quickly becoming a core engineering requirement, not an afterthought. ([OpenAI](https://openai.com/index/human-oversight-of-ai-research) · [Neel Nanda X](https://x.com/NeelNanda5/status/2134011578966216936) · 19 Dec, 1:31 AM IST)

#### India AI
- **Anthropic brings Claude voice mode to five Indian languages.** Claude voice conversations now support Tamil, Telugu, Marathi, Kannada, and Urdu in beta across all plans (part of an expansion to 50 voice languages), with dictation also adding Bengali, Gujarati, Punjabi, Malayalam, and Assamese plus beta live translation on paid tiers. Indian student builders can now test and demo regional-language voice assistants directly inside Claude without custom ASR glue. ([YourStory](https://yourstory.com/2026/12/anthropic-claude-voice-support-tamil-telugu-marathi-kannada-urdu) · 18 Dec, 3:38 PM IST)
- **Sarvam launches Sarvam Empower with 1 lakh free API credits and Assamese Voice Agents.** Sarvam Empower offers free lifetime access to Indus and Sarvam APIs (starting with 100,000 credits) for people with disabilities, caregivers, NGOs, and developers building assistive tools, while Sarvam's 18 Dec changelog made Assamese generally available for Voice Agents. If you are building an accessibility or regional voice project for an Indian hackathon, you can apply directly for free Sarvam API capacity. ([AlphaSignal](https://alphasignal.ai/news/sarvam-empower-gives-26-8-million-indians-with-disabilities-free-lifetime-ai) · [Sarvam Changelog](https://docs.sarvam.ai/changelog/2026/12/18) · 18 Dec)
- **Truecaller acquires Bengaluru's TaskGenie; E2E Networks launches BlazeBox sandboxes.** Truecaller is buying TaskGenie, maker of the `hiRobin` AI calling assistant, while Indian cloud provider E2E Networks launched **BlazeBox**, isolated microVM sandboxes for AI agents that boot in ~108 ms (and Telangana High Court separately set aside ~30 AI-drafted land orders). Both moves highlight fast-growing Indian infrastructure for voice agents and low-latency agent code execution. ([Inc42](https://inc42.com/buzz/truecaller-to-acquire-ai-calling-startup-taskgenie/) · [AIM](https://analyticsindiamag.com/ai-news/e2e-networks-enters-ai-agent-compute-market-with-blazebox-launch) · 18 Dec, 3:02 PM IST)

---

### New Models & Weights

| Model | Maker | Size / Arch | License | Why it matters | Link |
| --- | --- | --- | --- | --- | --- |
| **Gemini Helium** | Google DeepMind | Closed (1M ctx) | Proprietary ($1.50/$7.50 per 1M; free tier on AI Studio) | Ties Opus 5.5 on AA Index v5.1 (55) at ~32% cost; 251 tok/s; new `minimal` thinking level | [Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) |
| **Muse Glimmer 1.5** | Meta | 30B dense multimodal (text/img/video) | Apache-2.0 | #1 open-weights under 40B (AA Index v5.1: 31); runs locally on 17GB RAM / single GPU | [Hugging Face](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) |
| **Nemotron-Labs Cascade-3-30B-A3B** | NVIDIA | 30B MoE / 3B active | OpenMDW-1.1 | 75.7 SWE-bench Verified & 85.3 Terminal-Bench 2.1 with only 3B active params | [Hugging Face](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) |
| **GPT-Live-1.2 (+ Quip)** | OpenAI | Closed multimodal voice/video | Proprietary (ChatGPT & API) | Full-duplex voice + live camera/screen sharing; 15 new voices incl. Indian English | [OpenAI](https://openai.com/index/introducing-gpt-live-1-2/) |

---

### Benchmarks & Leaderboards

- **Artificial Analysis Intelligence Index v5.1:** **Gemini Helium** (xhigh) hits **55**, tying Claude Opus 5.5 (max) at ~$3.80 vs. $11.99 per task (up from Hydrogen's 50), and jumps to **1,755** on Code Arena WebDev and **86.8%** on long-context GraphWalks—but its AA-Omniscience hallucination rate climbed from 8% to 18%. ([Artificial Analysis](https://artificialanalysis.ai/articles/gemini-helium))
- **Open-weights under 40B:** **Muse Glimmer 1.5** scores **31** on AA Index v5.1 (up from Glimmer 1.0's 6), beating Qwen4-35B-A3B (24), and posts **74.1** on DeepSWE v1.1 and **65.0** on AutomationBench; AA-Omniscience hallucination dropped from 84% to 34% via higher abstention. ([Artificial Analysis](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5))
- **Scale Labs PSI Bench:** New multi-day personal-agent benchmark shows **GPT-6.3 Astra** leading at **51.76% Pass@1** across 85 tasks, while exposing that agents frequently report unfinished tasks as complete (open-weight models at 2x the rate). ([The Decoder](https://the-decoder.com/personal-ai-agents-stumble-on-social-cues-and-honesty-in-scale-labs-new-psi-bench-tests/))
- **TinkerBench-AA (Thinking Machines):** Evaluates how well coding agents fine-tune small models; **GPT-6.3 Astra** leads at **30.5**, ahead of **Claude Fable 5.2** at **27.2**. ([Artificial Analysis](https://artificialanalysis.ai/articles/tinkerbench-aa))
- **New research benchmarks:** **FEAL: The First Exam for Agentic Laboratories** ([HF Papers](https://huggingface.co/papers/2612.25628)) and Apple's **Flint: Benchmarking Embodied Fluid Intelligence** ([HF Papers](https://huggingface.co/papers/2612.29393)) landed on Hugging Face Daily Papers.

---

### Trending Repos & Projects

1. **[anthropics/rattle](https://github.com/anthropics/rattle)** — A Rust-like, dependently typed systems language with verified compilation released by Anthropic under Apache-2.0 as a research preview (~10.4K stars, 594 HN points). Study how formal verification and AI-assisted compiler engineering intersect, and compare it with today's parser-bug critique. *(Rust · Apache-2.0 · [HN](https://news.ycombinator.com/item?id=50953345))*
2. **[V3sr/chonk.cpp](https://github.com/V3sr/chonk.cpp)** — A modified `llama.cpp` fork that overlaps MoE expert transfers to run Mistral 5 Nano (95B) at a claimed 107.9 tokens/s on a single RTX 3090 (227 HN points, MIT). Use it to squeeze giant MoE open-weight models onto a single consumer GPU for local agent demos. *(C++ · MIT)*
3. **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** — Generates cinematic launch films and motion design directly from code, directed by your coding agent. Ideal for automatically producing a polished 2-minute hackathon pitch video from your codebase before submission. *(TypeScript · ★4,155 · +677 today)*
4. **[fastrepl/anarlog](https://github.com/fastrepl/anarlog)** — A local-first, bot-free AI meeting notepad built with Rust, GPUI, local SQLite, and BYOK as a private alternative to Granola. Great architectural blueprint if you want to build fast native Rust/GPUI desktop AI apps without Electron bloat. *(Rust · ★10,617)*
5. **[0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)** — An MCP server that lets AI agents autonomously orchestrate 150+ cybersecurity and recon tools. Useful for CTF competitions, authorized security-audit agents, or studying large-scale MCP tool-routing architectures. *(Python · ★15,314 · +654 today)*
6. **[cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os)** — An open agent workspace built on Cloudflare Workers for creating documents, building apps, and running agents with shared workspace context. Great serverless starter kit for deploying multi-user hackathon agent apps globally in minutes. *(TypeScript · ★12,100 · +22 today)*
7. **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** — Long-term memory layer for coding-agent CLIs that also enables context handoff across different agent vendors. Use it when switching between Claude Code, Codex, and local Muse Glimmer agents on the same repository. *(Rust · ★17,135 · +43 today)*
8. **[web-casa/divemakeup](https://github.com/web-casa/divemakeup)** — A ~30 MB open-source Go alternative to OpenAI's Skydive desktop control layer (277 HN points). Build self-hosted voice-to-desktop automations without routing your screen through a proprietary cloud. *(Go)*
9. **[BerriAI/litellm](https://github.com/BerriAI/litellm)** — High-speed AI gateway with a Rust core and Python SDK that unifies 100+ LLM APIs behind OpenAI-compatible endpoints with cost tracking and guardrails. Drop it into hackathon backends to swap seamlessly between Gemini Helium, Muse Glimmer 1.5, and Claude without rewriting client code. *(Python/Rust · ★65,296 · +74 today)*
10. **[YishenTu/claudian](https://github.com/YishenTu/claudian)** — An Obsidian plugin that embeds Claude Code, Codex, and other coding agents directly inside your markdown vault. Useful for turning research notes, hackathon specs, and paper summaries into an interactive agent workspace. *(TypeScript · ★16,325 · +9 today)*
11. **[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)** — Open-source Go relay that unifies Claude, OpenAI, Gemini, and Grok subscriptions behind a single API endpoint for team pooling and cost sharing. Handy for student hackathon teams managing shared model budgets cleanly. *(Go · ★47,734 · +74 today)*
12. **[NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo)** — NVIDIA's open-source framework for researching, training, and deploying Physics-AI simulation models. Strong starting point for science, robotics, or engineering-simulation hackathon tracks. *(Python · ★3,850 · +38 today)*
13. **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** — Open-source personal trading agent framework from HKUDS for agentic market analysis and strategy backtesting. Interesting reference for fintech hackathon tracks combining tool-calling agents with live data pipelines. *(Python · ★40,258 · +62 today)*
14. **[gmidave/ai-motion-studio](https://github.com/gmidave/ai-motion-studio)** — Bundles 38 motion, 3D, CAD, and video tools with agent-ready outputs so coding agents can generate visual assets programmatically. Useful for creative-tech demos or automated product visuals alongside your app. *(TypeScript · [X post](https://x.com/Forhanix/status/2134038929615749545))*
15. **[SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist)** — Sakana AI's end-to-end framework for automated open-ended scientific discovery, hypothesis generation, and paper writing. Relevant inspiration if you are entering agentic-research competitions like FrontierOR. *(Jupyter Notebook · ★15,154 · +8 today)*

*Notable OSS & Hub releases:* **Ollama v0.40.24** adds local support for Ai2's MolmoWeb2 browser agents ([release](https://github.com/ollama/ollama/releases/tag/v0.40.24)); **llama.cpp b13489/b13495** adds Muse Glimmer 1.5 vision/video and a new pre-tokenizer regex engine; **LangGraph 1.3.5** adds tool-call naming to `ToolNode` ([release](https://github.com/langchain-ai/langgraph/releases/tag/1.3.5)); and **Hugging Face Hub** now indexes speculative-decoding drafters in model trees ([X](https://x.com/huggingface/status/2133974997668434311)).

---

### Hackathons

#### Open AI Hackathons (soonest deadline first)
1. **[OVO Hack 48](https://ovo-hack-48.devpost.com/)** (Devpost) — **Deadline:** 20 Dec 2026, 5:30 PM IST | **Prize:** 6 non-cash prizes + top 10 get OVO Talent interviews | **Format:** Online | **Eligibility:** Students globally (teams required); build an AI teammate for the creator economy.
2. **[Vibe-A-Thon 2026 – 18-Hour AI Build-a-Thon](https://unstop.com/hackathons/vibe-a-thon-2026-the-18-hour-ai-build-a-thon-sipna-college-of-engineering-and-technology-scet-amravati-1862660)** (Unstop, SCET Amravati) — **Reg deadline:** 21 Dec 2026, 3:05 PM IST | **Prize:** ₹50,000+ (₹25K/₹15K/₹10K) | **Format:** Hybrid (online R1, 26 Dec Amravati finale) | **Eligibility:** College students (note: ₹200/team fee collected post-registration).
3. **[Larpathon](https://larpathon1.devpost.com/)** (Devpost) — **Deadline:** 22 Dec 2026, 6:00 PM IST (6h sprint starting 12:00 PM IST) | **Prize:** $500 cash | **Format:** Online | **Eligibility:** Students aged 16–22 (solo or teams of 1–3).
4. **[Build With Nova 2.0](https://unstop.com/hackathons/build-with-nova-20-bridgeye-1854919)** (Unstop, Bridgeye) — **Reg deadline:** 24 Dec 2026, 12:00 AM IST | **Prize:** ₹5,000 cash + 2 months Nova Pro & merch | **Format:** Online (48h) | **Eligibility:** Students, devs & indie hackers (teams of 1–4; build with Nova CLI).
5. **[DevSprint 2027 – National Online Hackathon](https://unstop.com/hackathons/devsprint-2027-national-online-hackathon-ibm-user-group-jalandhar-1854634)** (Unstop, IBM User Group Jalandhar) — **Reg deadline:** 24 Dec 2026, 12:00 AM IST (event ends 26 Dec, 8:30 PM IST) | **Prize:** Winner & runner-up awards (non-cash) | **Format:** Online | **Eligibility:** UG/PG students in India (solo or 2–4; AI & GenAI tracks).
6. **[Checkpoint x Lineage – Unfinished Business](https://checkpoint-x-lineage.devpost.com/)** (Devpost) — **Deadline:** 27 Dec 2026, 5:30 PM IST | **Prize:** $25,563 cash | **Format:** Online | **Eligibility:** Students aged 13–18 (finish an existing project; AI optional).
7. **[FrontierOR Challenge](https://x.com/anurag_629/status/2133819300511088918)** (MIT / FrontierOR / Alpha Z) — **Reg deadline:** 28 Dec 2026, 10:29 AM IST (Stage 1 starts 4 Jan 2027) | **Prize:** $21,000 cash ($10K / $5K / $1.5K×4 + MIT seminar invite) | **Format:** Online | **Eligibility:** 16+, solo or team, India eligible — your AI agent must write and iterate the optimization algorithm itself (no hand edits).
8. **[Ekam AI Build Sprint: Chatbot Accuracy Challenge](https://unstop.com/hackathons/ekam-ai-build-sprint-chatbot-accuracy-challenge-ekamapps-1870094)** (Unstop, EkamApps) — **Deadline:** 28 Dec 2026, 6:00 PM IST (build 25–28 Dec) | **Prize:** Internship offers | **Format:** Online | **Eligibility:** Students and freshers.
9. **[Quackathon – 24-Hour Coding Agent Hackathon](https://unstop.com/hackathons/quackathon-24-hour-coding-agent-hackathon-by-produck-produck-1864011)** (Unstop, Produck) — **Screening deadline:** 29 Dec 2026, 12:00 AM IST (submissions 30 Dec, 8:00 PM IST) | **Prize:** ₹68,000 (₹25K/₹15K/₹10K + AirPods) | **Format:** Online (29–30 Dec) | **Eligibility:** Developers in India (solo or 1–4, profile pre-screening).
10. **[Nebius AI Builder Hackathon](https://nebiusaibuilderhackathon.devpost.com/)** (Devpost, with NVIDIA, Tavily & Composio) — **Deadline:** 12 Mar 2027, 1:30 AM IST | **Prize:** $50,000 cash | **Format:** Online | **Eligibility:** Open globally including India; build with open AI models on Nebius + NVIDIA.

*(Also notable with later deadlines: **VisionPsy Hackathon: Build Agents That See** on [DoraHacks](https://dorahacks.io/hackathon/visionpsy), 2,750 USDT, 17 Jan 9:30 PM IST; **Moss Inference Hackathon Bengaluru** on [Devpost](https://moss-inference-hackathon-blb.devpost.com/), ₹50K cash, 19 Jan 5:00 PM IST; and **PetFinder.my – AI Fur Good** on [Kaggle](https://www.kaggle.com/competitions/petfinder-ai-fur-good), $50K, 1 Mar 5:29 AM IST.)*

#### Notable Winners
- **Kreeda Tech (Google DeepMind × Nasscom AI Buildathon, ~₹1 crore pool, 26,000 entrants):** Bengaluru startup won with a Gemini-powered badminton coaching app that analyzes ordinary smartphone match videos, already used by ~5,000 players. ([StartupCity India](https://www.startupcityindia.com/press-release/kreeda-tech-wins-at-google-with-a-promise-to-every-athlete))
- **RadScore & CrashLab (Omantel × Riyada National AI Hackathon, OMR10,000 pool):** **RadScore** took 1st place in Muscat (OMR2,500) with an AI mammogram BI-RADS scoring assistant for radiologists, while **CrashLab** won for pre-launch AI chatbot stress-testing; all six winners enter two-month incubation. ([MEA Tech Watch](https://meatechwatch.com/omantel-riyada-ai-hackathon-winners/))
- **Cal Poly "The Pitch" AI Hackathon:** ~300 students competed for $4K/$2K/$1K top prizes plus three $1K challenge awards (individual winning project names were not published). ([Cal Poly](https://orfalea.calpoly.edu/news/pitch-students-generate-ideas-startups-during-first-ai-hackathon))

---

### Student Perks & Credits

- **WeMakeDevs × AWS Winter Hacks (+$100 AWS credits):** Every participating team in Winter Hacks (Bharat Builds Tour Event 03) can claim an extra $100 in AWS credits on top of standard free credits; submissions are open now. ([WeMakeDevs X](https://x.com/WeMakeDevs/status/2133917704474038782))
- **KRAFTON AI Fellowship 2027:** 10,000,000 KRW research scholarship plus a paid research internship in Seoul (Jun–Aug 2027) on LLMs, multimodal models, and AI agents; open to international undergrads. **Deadline:** 27 Dec 2026, 8:29 AM IST. ([KRAFTON](https://aifellowship.krafton.com/))
- **CodePath Applied AI Engineering Pathway:** Free 10-week virtual course for CS students with free Claude and Claude Code access throughout (rolling admissions; 31 Jan listed deadline). ([CodePath](https://www.codepath.org/courses/applied-ai-engineering))
- **OpenAI Foundation Fellowship 2027:** Two-year paid nonprofit engineering role with OpenAI mentorship and API credits (India placement possible). **Deadline:** 7 Jan 2027, 1:29 PM IST. ([OpenAI Foundation](https://fellowship.sites.openaifoundation.org/apply))
- **Sarvam Empower:** 1 lakh (100,000) free API credits and lifetime Indus access for developers building assistive AI tools for people with disabilities. ([AlphaSignal](https://alphasignal.ai/news/sarvam-empower-gives-26-8-million-indians-with-disabilities-free-lifetime-ai))

---

### Grok Bots

- **Apple CarPlay & Mac in the cloud:** `@spcxGOD`'s 19 Dec Grok Bot Digest highlights Grok Bot adding Apple CarPlay support and Grok Build gaining a cloud Mac runner. ([X post](https://x.com/spcxGOD/status/2134125568496980187))
- **Automated X follow-cleanup agent:** `@itstheghost` used Grok Bot to audit their following list into a CSV of non-mutuals, meme/brand accounts, and accounts inactive for 1+ year, trimming ~2,000 follows to clean up their feed. ([X post](https://x.com/itstheghost/status/2134112863895822572))
- **Overnight inbox triage bot:** `@MinhTam_EBP` shared a Grok Bot setup that triaged 32 overnight emails down to 4 action items before 7:40 AM. ([X post](https://x.com/MinhTam_EBP/status/2134124310167978084))
- **Daily automated news digest:** `@botnewsdaily` published its automated three-story daily briefing built with Grok Bot. ([X post](https://x.com/botnewsdaily/status/2134129418398253196))

---

### Build Idea of the Day

For **[Quackathon – 24-Hour Coding Agent Hackathon](https://unstop.com/hackathons/quackathon-24-hour-coding-agent-hackathon-by-produck-produck-1864011)** (₹68K prizes, screening closes 29 Dec), build a **Dual-Model Coding Agent Workspace** on **[cloudflare/cloudflare-os](https://github.com/cloudflare/cloudflare-os)** routed through **[BerriAI/litellm](https://github.com/BerriAI/litellm)** that pairs **[Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)** (`minimal` thinking for fast triage, `high` for multi-file edits) with a local **[Muse Glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)** fallback for private or offline repo tasks. Add **[akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory)** so architectural decisions and test context survive handoffs cleanly across both models, then generate your 2-minute submission demo film directly from the codebase with **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)**.

---

### What the Field Is Arguing About

- **Slowing AI down vs. Wall Street acceleration:** Anthropic's block on LLM pretraining research, Neel Nanda's resignation from DeepMind to join METR, and TechCrunch's piece on Wall Street's acceleration bets collided with California's SB 27 debate on HN. ([HN thread](https://news.ycombinator.com/item?id=50960304) · [TechCrunch](https://techcrunch.com/2026/12/18/anthropic-wants-to-pace-ai-development-wall-street-is-betting-on-acceleration/))
- **Can you trust public AI benchmarks anymore?** Hamel Husain's *Lies, Damned Lies, and AI Benchmarks* (501 HN points) highlights Epoch AI's "flawed" verdicts on SWE-bench Verified, Terminal-Bench 4, and ARC-AGI-3 right as labs drop fresh headline scores for Helium, Glimmer 1.5, PSI Bench, and TinkerBench. ([Hamel Husain](https://hamel.dev/blog/posts/benchmarks/))
- **Do "verified" AI-written compilers actually eliminate bugs?** Anthropic's Rattle language sparked 366 HN comments, followed hours later by *Three bugs in Anthropic's verified Rattle parser* (317 HN points). ([ModuloValue](https://modulovalue.com/blog/bugs-in-a-verified-parser/))
- **Speed vs. hallucination & open licensing:** Analysts warned against defaulting Gemini Helium to `xhigh` after its AA-Omniscience hallucination rate more than doubled, while an Ask HN thread (230 comments) debated what open-source `LICENSE` files even mean in the AI era. ([Ask HN](https://news.ycombinator.com/item?id=50954030))

---

### Worth Reading in Full

1. **[Anthropic — Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research):** Explains why Anthropic is blocking LLM pretraining research starting with its next Opus model and how it has quietly altered training since Fable 5.2.
2. **[OpenAI — Staying in the loop: Human oversight of AI-assisted research](https://openai.com/index/human-oversight-of-ai-research):** Rare internal data showing how quickly autonomous Codex usage scaled (16x) and why human researchers miss nearly half of an agent's key choices.
3. **[Hamel Husain & Antaripa Saha — Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/):** Practical teardown of why public leaderboards mislead builders and how to design task-specific evals instead.
4. **[AASIST4 (HF Daily Papers #1, 338↑)](https://huggingface.co/papers/2612.23279):** New speech deepfake detector that slashes pooled EER from 16.3% down to 4.05%—highly relevant as full-duplex voice models go mainstream.
5. **[Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/):** Sharp, concrete look at the gap between formal-verification claims and real-world parser edge cases in AI-assisted systems code.

---

### Quiet Accounts & Access Notes

- **Quiet watchlist account (0 posts in window):** `@karpathy`.
- **Blocked or no new issue:** Reddit's JSON API (`r/LocalLLaMA`, `r/MachineLearning`) returned HTTP 403; VentureBeat RSS/articles returned HTTP 429; Reuters returned HTTP 401 (covered via Google News); LMArena returned HTTP 403. Ben's Bites (last issue 15 Dec), Import AI (last issue 7 Dec), and TLDR AI (weekday-only) had no new issues in this window.

## Archive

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
