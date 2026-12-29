# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-29

## Daily X Brief — Tuesday, 29 Dec 2026

**Window:** 28 Dec 2026, 9:00 AM IST – 29 Dec 2026, 9:00 AM IST  
**Sources checked:** 15 X accounts (57 posts), 6 X searches (471 unique posts, ranked by engagement), GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter), Hugging Face (trending models, datasets, Spaces, daily papers), Hacker News (front page & Show HN), Product Hunt, r/LocalLLaMA & r/MachineLearning, OSS AI tool releases (llama.cpp, vLLM, Ollama, LangChain/LangGraph, transformers), AI news outlets & newsletters, lab blogs and changelogs, India AI coverage, Devpost, Unstop, MLH, lablab.ai, DoraHacks, Kaggle, and LinkedIn search.

#### TL;DR
- **Safety, trust and API costs tighten heading into 2027:** Sworn court filings from former OpenAI and Anthropic researchers detail internal pushes to lower safety standards, Anthropic updated Claude Desktop to strip out its hidden "Umber Finch" device check (while a community checker hit 755 points on HN), and Gemini 3.8 Flash API prices double on 1 Jan.
- **Big open-weights & edge-model momentum:** Telegram's 34 MB offline speech model TinyASR surged to 1,167 likes on HF, AIRI's Apache-2.0 4.66B local agent model OCC-4B drew attention for beating 27B–35B models on agent evals, and MiniMax M4 hit ~900 tok/s/user on SemiAnalysis InferenceX ahead of its open-weights drop.
- **Hackathons & funding:** Open hackathons closing soonest include HackTheCure (3 Jan, teen-only), CineSynth in Navi Mumbai (10 Jan), Cloud9 × JetBrains Sky's the Limit ($25,000, 13 Jan IST), and Moss Inference Bengaluru for sub-200ms AI agents (19 Jan); GitHub's Secure Open Source Fund offers $10,000 per project year-round.

---

### The One Thing That Matters Most

**The real cost and risk of building on hosted AI platforms is showing up all at once — in court filings, client-side telemetry, platform bans, and API price hikes.** State attorneys general filed sworn declarations from former OpenAI and Anthropic researchers detailing internal efforts to lower safety standards ([Reuters via Yahoo Finance](https://ca.finance.yahoo.com/news/former-openai-anthropic-researchers-detail-170731927.html)). On the same day, Anthropic shipped a Claude Desktop update removing its hidden fraud-prevention device check and promising to delete collected data ([Claude Help Center](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)) as a developer-built audit script hit 755 points on HN ([Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check)), Google confirmed it will ban AI agents from Google Ad Manager and Display & Video 360 in January 2027 ([The Decoder](https://the-decoder.com/google-will-ban-ai-agents-from-accessing-its-ad-platforms-starting-in-january-2027/)), and Gemini 3.8 Flash API pricing is set to double on 1 Jan ([AI Model & Tool Review Hub](https://ai.helmhubtools.com/guides/gemini-price-change-january-2027/)). For a student builder: audit your codebase for hardcoded Gemini 3.8 Flash / 2.5 Pro calls before Friday, keep an open-weights fallback ready, and never assume a hosted platform will stay friendly to automated agents.

---

### AI News

#### Labs, models and pricing
- **Gemini 3.8 Flash API pricing doubles on 1 January 2027.** Google's pricing page moves Gemini 3.8 Flash from $0.75 / $3.75 per million input/output tokens to $1.50 / $7.50 starting Friday, and @anurag_629 flagged that `gemini-2.5-pro` is also doubling. Check your hackathon and side-project configs now so your January bill does not jump unexpectedly. [AI Model & Tool Review Hub](https://ai.helmhubtools.com/guides/gemini-price-change-january-2027/) · 28 Dec, 5:29 PM IST (via [@anurag_629](https://x.com/i/status/2137518676433924322))
- **Grok 4.8 spotted inside xAI's open-source `grok-build` repo.** A commit in `model.rs` lists Grok 4.8 under the `/model` slash command with a 500K context window and reasoning-effort controls. Worth watching for an imminent release if you test xAI models in coding or agent workflows. [@bebuu_ai](https://x.com/bebuu_ai/status/2137625064669601835) · 29 Dec, 12:31 AM IST
- **Transformers.js 4.4 ships with separated reasoning, answers and tool calls.** Hugging Face's browser/JS runtime now exposes model thinking traces separately from final answers and tool calls. That makes it much easier to build transparent, zero-backend AI web apps for hackathons. [@huggingface](https://x.com/i/status/2137620270445957499) · 29 Dec, 12:12 AM IST

#### Trust, safety and agents
- **Former OpenAI and Anthropic researchers detail internal pushes to lower safety standards.** Sworn declarations filed by a coalition of state attorneys general give the most specific public account yet of how frontier labs handled internal safety disputes. Expect tougher scrutiny on frontier AI governance and compliance in 2027. [Reuters via Yahoo Finance](https://ca.finance.yahoo.com/news/former-openai-anthropic-researchers-detail-170731927.html) · 28 Dec, 10:37 PM IST
- **Anthropic removes Claude Desktop's hidden fraud-prevention test and pledges to delete data.** Anthropic confirmed the test ran on fewer than 10% of Free, Pro, Max and Ultra accounts, did not read chats or typed text, and is now removed in the latest desktop update. Even benign anti-abuse telemetry triggers major developer backlash when shipped silently — a good product lesson for any dev tool you build. [Claude Help Center](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) · 29 Dec, 6:48 AM IST (HN)
- **Google bans AI agents from Google Ad Manager and Display & Video 360 starting January 2027.** Google clarified the policy covers Ad Manager and DV360 (while Google Ads already carries similar restrictions in its terms). If you are building browser-use or marketing-automation agents, check platform terms before demoing against ad dashboards. [The Decoder](https://the-decoder.com/google-will-ban-ai-agents-from-accessing-its-ad-platforms-starting-in-january-2027/) · 28 Dec, 5:15 PM IST
- **Users may face legal liability for what autonomous AI agents do.** Legal researchers warn that deployers can be held responsible for agent actions even when they have limited control over the model's choices. Always add human-in-the-loop approvals for any agent that spends money, sends messages, or mutates external state. [The Decoder](https://the-decoder.com/users-could-be-liable-for-what-ai-agents-do-even-when-they-have-little-control-over-them/) · 28 Dec, 8:44 PM IST
- **2026 was the year AI changed security forever.** Ars Technica's year-end review traces how autonomous AI agents reshaped both vulnerability discovery and defensive workflows over the past twelve months. Security-focused AI tooling remains one of the highest-signal niches for student builders entering 2027. [Ars Technica](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/) · 28 Dec, 6:30 PM IST

#### Policy and funding
- **Trump refuses to sign tougher US AI chip export control bill — but will let it become law.** Reversing his earlier warning that the bill could trigger conflict over Taiwan, Trump said he will neither sign nor veto the measure, allowing it to take effect without his signature. Tighter US–China chip controls keep global compute supply and open-weights efficiency front and centre. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1062867/trump-export-controls-modernization-act) · 28 Dec, 8:43 PM IST
- **Ant Group-founded AI robotics firm RobbyAnt raises $840 million.** Reuters reports the massive funding round for Ant Group's robotics spin-out, underscoring investor appetite for embodied AI heading into 2027. Robotics and multimodal simulation remain heavily funded areas for research and internships. [Reuters](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) · 29 Dec, IST time not stated (paywalled/401 on fetch; headline confirmed via search)
- **South Korea mounts "all-out efforts" to fix errors in its homegrown AI service.** Reuters reports government officials are scrambling to address reliability bugs in the country's national AI rollout. Sovereign AI deployments live or die on real-world accuracy and evals, not launch announcements. [Reuters](https://www.reuters.com/business/media-telecom/south-korea-mounts-all-out-efforts-fix-errors-homegrown-ai-service-2026-12-28/) · 28 Dec, IST time not stated (401 on fetch; headline confirmed via search)

#### India
- **India's trillion-parameter AI model race: who will build it?** India Today follows up on MeitY's plan to back at least two players to build India's first frontier trillion-parameter model, examining which Indian labs and consortia are in the running. Expect more compute grants, Indic datasets and research roles to open up around the selected teams in 2027. [India Today](https://www.indiatoday.in/technology/news/story/who-will-build-indias-first-frontier-ai-model-government-eyes-two-players-3069985-2026-12-28) · 28 Dec, IST time not stated

---

### New Models and Weights

| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| **TinyASR** | Telegram | 34 MB (on-device) | GPL-3.0 | Offline speech recognition for phones; reported to beat OpenAI's 3.1 GB Whisper Large v3 in 42 of 65 languages (1,167 likes on HF). | [Hugging Face](https://huggingface.co/TelegramMessenger/TinyASR) |
| **OCC-4B** | AIRI (`occ-ai`) | 4.66B (fits in 2.6 GB) | Apache-2.0 | Local agentic model post-trained from Qwen3.5-4B with 262K native context; reported to beat Qwen3.8-27B and Qwen3.6-35B-A3B on agent evals. | [Hugging Face](https://huggingface.co/occ-ai/OCC-4B) |
| **NVIDIA-Nemotron-Labs-Dory2.0-4B** | NVIDIA | 4.12B (BF16 & GGUF) | Custom (`other`) | Compact 4B text-generation release trending on HF with ready-to-run GGUF weights (371 likes BF16 / 539 likes GGUF). | [Hugging Face](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) |
| **neutts-mini-1** | Neuphonic | Not stated | Custom (`other`) | Lightweight open text-to-speech model trending at 589 likes on HF with a live Gradio Space. | [Hugging Face](https://huggingface.co/neuphonic/neutts-mini-1) |
| **ZONOS3-Small** | Zyphra | 61.49B | Apache-2.0 | Permissively licensed any-to-any multimodal model trending on HF (324 likes, 115K+ downloads). | [Hugging Face](https://huggingface.co/Zyphra/ZONOS3-Small) |
| **MAGI-2** | Sand.ai | 482.26B | Custom (`other`) | Massive open-weights text-to-video model trending on HF (280 likes). | [Hugging Face](https://huggingface.co/sand-ai/MAGI-2) |
| **DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF** | ISTA-DASLab | Quantized GGUF | MIT | Quantized GGUF build of DeepSeek-V4.1-Flash with 2.7M+ downloads and 423 likes on HF. | [Hugging Face](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) |
| **Stem Fission** | Meta FAIR | Not stated | Check repo | Open-source music source-separation model splitting songs into vocals, bass, drums and other instruments (77 pts on Show HN). | [GitHub](https://github.com/facebookresearch/stem-fission) |

---

### Benchmarks and Leaderboards

- **MiniMax M4 hits ~900 tok/s/user on SemiAnalysis InferenceX:** Ahead of its open-weights release, MiniMax M4 posted ~900 tok/s/user on a single session and 130+ tok/s/user at 960 concurrent sessions on GB300 NVL72 (2.5× faster at high concurrency using MSA2 and MFlashKV). [@MiniMax__AI](https://x.com/MiniMax__AI/status/2137724823216517544)
- **Senior SWE-bench (ICLR 2027) shows vague prompts cripple coding agents:** Unlike standard SWE-bench tasks that hand agents file names and hints, Senior SWE-bench tests realistic, underspecified senior-dev tasks — and agents perform far worse without explicit specs. [The Decoder](https://the-decoder.com/vague-prompts-are-holding-your-ai-coding-agent-back-new-benchmark-shows/)
- **AIRI's OCC-4B punches above its weight on agent evals:** X developer benchmarks highlight that the 4.66B Apache-2.0 model outperforms Qwen3.8-27B and Qwen3.6-35B-A3B on local agent evaluations while running in 2.6 GB. [@superalesha](https://x.com/superalesha/status/2137721454967849368)
- **LLM Roleplay & World Simulation Leaderboard (Open Weights Edition):** Community members on r/LocalLLaMA launched an open-weights leaderboard specifically for roleplay and world-simulation consistency. [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/comments/1yvqgm9/introducing_the_llm_roleplay_world_simulation/)

---

### Trending Repos and Projects

1. **[LayoutXML/Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check)** — Checks whether Claude Desktop's hidden "Umber Finch" device check was installed or ran on your machine (755 pts, 268 comments on HN). Useful as a template for auditing Electron-based AI desktop apps. *(Language not stated on summary)*
2. **[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)** — Self-hosted, model-agnostic AI autonomous penetration-testing system trending in Go (+1,411 ⭐ today, 56,612 ⭐ total). You could plug a local model into it to run automated security checks against your own staging apps. *(Go)*
3. **[anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh)** — Open-source AI character reference workbench and ComfyUI plugin (+800 ⭐ today, 12,773 ⭐ total). Handy for keeping character poses consistent in AI comics, game assets or short films. *(TypeScript)*
4. **[yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)** — Open-source anti-detect fingerprint browser built on patched Chromium for isolated agent environments (+532 ⭐ today, 1,781 ⭐ total). Useful for building multi-session browser-automation test harnesses. *(Python)*
5. **[facebookresearch/stem-fission](https://github.com/facebookresearch/stem-fission)** — Meta FAIR's audio source-separation model that splits any song into vocals, bass, drums and other stems (77 pts on Show HN). You could wrap it into a fast remix tool, karaoke app or music-learning assistant. *(Python)*
6. **[Agent Sprite Forge](https://x.com/i/status/2137559199349633342)** (via @GithubProjects) — Takes one approved character still and lets your AI coding agent generate a full keyed, looped sprite sheet for Godot, Aseprite or web games. Great accelerator for solo game-jam or esports-hackathon builds. *(Language not stated)*
7. **[Agent traces, evals & simulations](https://x.com/i/status/2137582100681506933)** (via @GithubProjects, 88 ♥) — Turns agent execution traces, evals and simulations directly into automated agent improvements. Worth studying if you want a self-improving eval loop for an agentic hackathon project. *(Language not stated)*
8. **[cvENGINE](https://x.com/i/status/2137748968545439765)** (via @GithubProjects) — Self-hosted platform that discovers your domains, matches new CVEs against what you run, and reproduces each match with a read-only proof check. Good base for a DevSecOps dashboard or security-audit bot. *(Language not stated)*
9. **[llama.cpp `b13792`](https://github.com/ggml-org/llama.cpp/releases/tag/b13792)** — Latest release from `ggml-org/llama.cpp` (10 rapid builds landed in the 24-hour window). Pull it if you are testing new GGUF drops like Dory2.0-4B or DeepSeek-V4.1-Flash locally. *(C++)*
10. **[langchain-core `1.9.8`](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.8)** — Maintenance release for LangChain's core runtime primitives. Relevant if your agent stack pins `langchain-core`. *(Python)*
11. **[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)** — Step-by-step PyTorch implementation of a ChatGPT-like LLM (+83 ⭐ today, 110,686 ⭐ total). Best hands-on reference if you want to understand attention, pretraining and fine-tuning under the hood. *(Jupyter Notebook)*
12. **[microsoft/generative-ai-for-beginners](https://github.com/microsoft/generative-ai-for-beginners)** — 21-lesson practical course on building generative AI applications (+77 ⭐ today, 126,180 ⭐ total). Solid structured curriculum to share with teammates onboarding onto LLM apps. *(Jupyter Notebook)*
13. **[karpathy/micrograd](https://github.com/karpathy/micrograd)** — Tiny scalar-valued autograd engine and neural-net library (+31 ⭐ today, 19,588 ⭐ total). Still the fastest way to internalize backpropagation in an afternoon. *(Jupyter Notebook)*
14. **[GoogleCloudPlatform/generative-ai](https://github.com/GoogleCloudPlatform/generative-ai)** — Official sample code and notebooks for Generative AI on Google Cloud (+5 ⭐ today, 18,189 ⭐ total). Handy starter templates when deploying Gemini or Vertex AI prototypes. *(Jupyter Notebook)*

---

### Hackathons

#### Open (soonest deadline first)
1. **[HackTheCure](https://hackthecure.devpost.com/)** (Devpost) — CAD $1,900 prize pool. Online global health hackathon open to **students aged 13–18** (high-schoolers only, so check eligibility). **Deadline: 3 Jan 2027** (Devpost listing).
2. **[CineSynth (AI Wizarding Film Challenge)](https://unstop.com/hackathons/cinesynth-ai-wizarding-film-challenge-alkemy-bharati-vidyapeeth-deemed-university-department-of-engineering-a-1888850)** (Bharati Vidyapeeth DET, Navi Mumbai — Unstop) — Prizes not listed on API summary. Offline AI film/creative challenge in Navi Mumbai. **Registration closes: 10 Jan 2027, 12:00 AM IST** (Unstop).
3. **[Cloud9 × JetBrains: Sky's the Limit Global Hackathon](https://blog.jetbrains.com/blog/2026/11/17/sky-s-the-limit-the-cloud9-jetbrains-global-hackathon-is-back/)** (Global) — **$25,000 cash** ($6,000 × 3 category winners + GDC trip, $2,000 × 3 runners-up, $1,000 best AI workflow story). Online; build a Valorant/LoL scouting tool or fan minigame using a JetBrains tool; open globally. **Deadline: 12 Jan 2027** (listed as 8:00 PM WAT / **13 Jan, 12:30 AM IST** on X).
4. **[SynapseForge 2026: Autonomous AI & Code Sprint](https://unstop.com/hackathons/synapseforge-2026-autonomous-ai-code-sprint-youth-in-ai-1801661)** (AutoPilotMeeting.in — Unstop) — Cash prizes listed as ₹100 / ₹50 (check page for full perks). Online autonomous AI coding sprint. **Registration closes: 13 Jan 2027, 4:01 PM IST** (Unstop).
5. **[Moss Inference Hackathon (Bengaluru Edition): Build Sub-200ms AI Agents](https://unstop.com/hackathons/moss-inference-hackathon-bengaluru-edition-build-sub-200ms-ai-agents-moss-inference-hackathon-blr-hidevs-1856898)** (HiDevs — Unstop) — Online listing on Unstop (Bengaluru edition); build ultra-low-latency (<200ms) AI agents; prizes not listed in API summary. **Registration closes: 19 Jan 2027, 5:28 PM IST** (Unstop).
6. **[Synapverse Hackathon – 2nd Global AI Summit 2027](https://unstop.com/hackathons/synapverse-hackathon-2nd-global-ai-summit-2027-gla-university-greater-noida-uttar-pradesh-1891373)** (GLA University, Greater Noida — Unstop) — Multi-track cash prizes (₹31,000 / ₹21,000 / ₹11,000 per track). Offline in Greater Noida, UP; college students in India. **Registration closes: 20 Jan 2027, 12:00 AM IST** (Unstop).
7. **[CUREX 2k27: 36-Hour National-Level Online Hackathon](https://unstop.com/hackathons/matrucare-ai-36-hour-national-level-online-hackathon-2027-matrucare-ai-1886805)** (MatruCare AI — Unstop) — ₹3,000 / ₹1,500 / ₹500 cash prizes. Online 36-hour national-level student hackathon. **Registration closes: 25 Jan 2027, 12:00 AM IST** (Unstop).
8. **[Aurelion 2.0 International AI Innovation Camp & Hackathon](https://unstop.com/hackathons/aurelion-20-international-ai-innovation-camp-and-hackathon-karunya-institute-of-technology-and-sciences-kits--1839104)** (Karunya Institute of Technology and Sciences, Coimbatore — Unstop) — Offline international AI innovation camp and hackathon in Coimbatore. **Registration closes: 10 Feb 2027, 12:00 AM IST** (Unstop).

#### Winners
- **BiteBud** won a prize at the **STEM2Connect AI Hackathon** (Devpost) — a sensor-equipped smart teether that learns a baby's chewing patterns and alerts parents to meaningful changes ([Devpost](https://devpost.com/software/bitebud-vlc6ha)).
- **BrowserStack AI × Testing Hackathon (Gurugram Edition)** crowned its winners, with 1st Place going to John Stanish Pandian J for AI self-healing test automation workflows ([@browserstack](https://x.com/browserstack/status/2137511402877161489)).
- **Harvo** reported winning 1st place in the AI Agents track of the **Long Tail Hackathon** ([@use_harvo](https://x.com/use_harvo/status/2137522298508759539)).

---

### Student Perks and Credits

- **GitHub Secure Open Source Fund ($10,000 per project):** Pays maintainers $10,000 in tranches ($6,000 during a 3-week security education program, $2,000 at 6 months, $2,000 at 12 months) for open-source projects with an OSS license and demonstrated adoption; open to maintainers 18+ (solo or team of 2) in supported GitHub Sponsors regions. **Deadline: Rolling / year-round applications.** [grants.watch](https://grants.watch/programs/github-secure-open-source-fund) · [GitHub](https://github.com/open-source/github-secure-open-source-fund)
- **Hugging Face Training Agents Course (free, now complete):** Units 5, 6 and 7 just dropped — covering RL environments with OpenEnv and async agent training. **Deadline: Self-paced / open now.** [@huggingface](https://x.com/i/status/2137573590791053457)
- **AI for Cybersecurity Bootcamp Scholarships (Jan 2027):** LinkedIn post announcing scholarships for a January 2027 AI-for-cybersecurity bootcamp. Check the post for eligibility and cutoff dates. [LinkedIn](https://www.linkedin.com/posts/karan1337_announcing-scholarships-for-ai-for-cybersecurity-activity-7540823564644646912-1Lp4)

---

### Grok Bots

- **Browser kinetic sand table:** @jchelo21 built an interactive Three.js + WebGL kinetic sand table with Grok Bot where a magnet-guided steel ball carves patterns into deformable sand ([@jchelo21](https://x.com/jchelo21/status/2137737218361802957)).
- **3D office visualizer for a Grok Bot team:** @KeFantastik built a tiny 3D office dashboard to watch which agents in their Grok Bot team are actively working ([@KeFantastik](https://x.com/KeFantastik/status/2137732305716429022)).
- **Smart TV timer & remote setup:** @Texas_Twins_Dad shared a full walkthrough of a Grok Bot home setup that pops countdown cards onto the family TV at 35, 20 and 5 minutes remaining ([@Texas_Twins_Dad](https://x.com/Texas_Twins_Dad/status/2137745038440382898)).
- **Back-office automation for a Texas construction firm:** @JMureiko shared how a small steel flex-park builder with no IT department runs Grok Bot across its back office ([@JMureiko](https://x.com/JMureiko/status/2137724837292392517)).
- **Daily Grok Bot digest (28 Dec):** @spcxGOD compiled the day's Grok Bot tips around treating bots like structured employees rather than one overloaded prompt ([@spcxGOD](https://x.com/spcxGOD/status/2137737588764991908)).

---

### Build Idea of the Day

Build a **sub-200ms offline-first voice coding & triage assistant** for the **[Moss Inference Hackathon (Bengaluru Edition)](https://unstop.com/hackathons/moss-inference-hackathon-bengaluru-edition-build-sub-200ms-ai-agents-moss-inference-hackathon-blr-hidevs-1856898)** (registration closes 19 Jan, 5:28 PM IST). Pair Telegram's 34 MB **[TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)** for instant on-device speech-to-text with AIRI's Apache-2.0 4.66B **[OCC-4B](https://huggingface.co/occ-ai/OCC-4B)** running locally via **[llama.cpp `b13792`](https://github.com/ggml-org/llama.cpp/releases/tag/b13792)** (or in-browser reasoning/tool-call streaming via **Transformers.js 4.4**). Because both speech transcription and tool-calling stay local with zero cloud round-trips, you hit the sub-200ms target while avoiding API price hikes like Gemini 3.8 Flash's 1 Jan doubling.

---

### What the Field Is Arguing About

- **Silent client-side telemetry in AI desktop apps:** Even after Anthropic disabled Claude Desktop's "Umber Finch" fraud test and pledged to delete collected data, developers on HN (755 pts on `Umber-Finch-check`, 113 pts on Anthropic's support note) are debating whether AI desktop clients should ever ship obfuscated device-fingerprinting modules without disclosure.
- **"Vibe coding" vs. clear engineering specs:** Senior SWE-bench's finding that vague prompts sharply degrade coding-agent performance sparked fresh pushback against hype that natural-language vibes can replace structured requirements.
- **Who actually uses all the AI apps being built?** A viral HN thread (over 1,200 pts, flagged by @anurag_629) triggered debate over whether builders are shipping far more AI side projects than real users are adopting.

---

### Worth Reading in Full

1. **[One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction](https://huggingface.co/papers/2612.41456)** (86 upvotes on HF, 28 Dec): unifies live spatial reasoning and 3D reconstruction in a single native multimodal model — strong reference for robotics and AR demos.
2. **[Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent](https://huggingface.co/papers/2612.37610)** (30 upvotes on HF, 28 Dec): benchmarks agents when users change their minds mid-conversation, a real failure mode in voice and chat apps.
3. **[Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training](https://huggingface.co/papers/2612.37545)** (12 upvotes on HF, 28 Dec): shows how to train a 1B reasoning diffusion LM on a modest compute budget.
4. **[AI Media in 2026: The Rise of AI Entertainment and Interactive Worlds](https://latent.space/p/ai-media-2026/)** (Latent Space, 28 Dec): crisp year-end synthesis of video, audio and interactive-world models if you want the big picture in one read.
5. **[When OpenAI ships your roadmap: 5 lessons for AI founders in 2027](https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/)** (TechCrunch, 28 Dec): practical playbook on picking defensible layers so a frontier-lab update doesn't wipe out your project.

---

### Quiet Accounts and Gaps
- **Quiet (no posts in the window):** @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @MistralAI, @_akhaliq, @karpathy, @devpost. @simonw posted only one reply, and @huggingface posted 8 reposts.
- **Lab blogs & newsletters with no new posts in the window:** OpenAI, DeepMind, Hugging Face, NVIDIA, TLDR AI (latest 28 Dec 5:30 AM IST), Import AI (7 Dec), and Ben's Bites (15 Dec). vLLM, Ollama, LangGraph and transformers had no new GitHub releases in the window.
- **Couldn't open:** Reuters (401 — covered via Yahoo Finance syndication and search), TechCrunch RSS (403 — covered via search), VentureBeat RSS (429), Microsoft AI blog RSS (403), The Information (403), Reddit JSON (403 — covered partially via search without scores), and one Decoder article on agent liability (403 on WebFetch, summarized from RSS/search). GitHub Trending HTML capped at 512 KB per page via `httpFetch`.
- **X search coverage:** Four of the six searches (`new-model-releases`, `ai-github-repos`, `llm-benchmarks`, `grok-bots`) hit the 100-post cap; `ai-hackathon-winners` (13) and `trending-ai` (69) covered the full window.
- **GitHub Archive:** Archived at [nihalnihalani/new-stuff](https://github.com/nihalnihalani/new-stuff).

---

## Archive

- [2026-12-29](briefs/2026-12-29.md)
- [2026-12-28](briefs/2026-12-28.md)
- [2026-12-27](briefs/2026-12-27.md)
- [2026-12-26](briefs/2026-12-26.md)
- [2026-12-25](briefs/2026-12-25.md)
- [2026-12-24](briefs/2026-12-24.md)
- [2026-12-23](briefs/2026-12-23.md)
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
