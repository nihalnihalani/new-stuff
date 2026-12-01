# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-01

## X Brief — Tuesday 1 Dec 2026 (window: 30 Nov 09:00 → 1 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (358 posts pulled and ranked by engagement, plus a follow-up search on the original posts behind key reposts); GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) plus GitHub search for new AI repos; Hugging Face trending models, datasets, Spaces and daily papers; the Hacker News front page and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, TechCrunch, The Decoder, Ars, Wired, MIT Tech Review, NPR, Import AI, Latent Space, The Rundown, lab blogs (OpenAI, Anthropic, Google, HF, NVIDIA) and Indian sources (Inc42, YourStory, AIM, MediaNama); Devpost, Unstop, lablab, DoraHacks, Luma, Kaggle and LinkedIn (via web search) for hackathons; student-perk searches. All times are IST.

**TL;DR**
- **The "AI broke encryption" story is settled: it didn't, at least not in practice.** Anthropic published its lattice-cryptography papers. They describe a theoretical quantum attack on the maths behind the ML-KEM and ML-DSA post-quantum standards that only works at key sizes far larger than anyone uses, and RSA is untouched. The cryptographers' review group says to keep migrating.
- **Anthropic and OpenAI both said they're slowing down.** Anthropic has delayed pretraining its next model by at least 6 weeks, to January. OpenAI disclosed it paused training its most capable models in September and proposed limits on superintelligence.
- **Open releases worth trying:** Mistral's Clipstral (1.2B open-weight image, video and text embedder), Ai2's fully open Olmicro family, IBM's Granite Docling V2, and an Inkling-2-Mini tuned for the Pi harness. Meta joins White Circle's $200k Halo post-training competition, which starts today online.

### The one thing that matters most
**Anthropic's lattice papers are a big "AI did new maths" moment and no security emergency.** In Anthropic's own words, the results "do not have practical, real-world consequences for today's security systems". The main algorithm beats known methods against ML-KEM/ML-DSA-style problems only at huge key sizes, and Anthropic tested whether it could be stretched into a practical threat: it couldn't ([X post](https://x.com/AnthropicAI/status/2127538548119339339), 1 Dec 04:31; [paper PDF](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf)). The 21-member Cryptography Incident Review Group's [Initial Assessment](https://cirg.org/statements/1/) tells everyone to keep moving to post-quantum crypto, choose the highest NIST level and use hybrids. Scott Aaronson is more worried. The attack's cost grows exponentially with the module rank, and whether that can be improved decides if ML-KEM is "seriously injured or merely lightly bruised" ([Shtetl-Optimized](https://scottaaronson.blog/?p=10405), 30 Nov 23:52). For a student builder: change nothing in your apps, and if you want a research topic, this is the frontier.

### AI news

#### Labs and safety
- **Dario Amodei's "We Must Pace the Frontier, Part 2" proposes five principles for AI law, including a speed limit on recursive self-improvement.** Anthropic has pushed back its next model's pretraining by at least 6 weeks, moved 100+ more staff to safety and security, and added a 14-day hold before new models are used for capabilities research. Don't expect a new top Claude model before 2027, so plan hackathon stacks around today's models. [Essay](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) · [X post](https://x.com/DarioAmodei/status/2127395811915145423) · [TechCrunch](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/) · 30 Nov 19:04
- **OpenAI's "People must remain in control of the future" proposes two principles for limiting superintelligence.** It suggests perplexity as a shared capability yardstick and discloses a September training pause. TechCrunch's verdict is that it "echoes Anthropic… minus the details". [OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future/) · [X post](https://x.com/OpenAI/status/2127474840118702200) · [TechCrunch](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/) · 1 Dec 00:18
- **OpenAI's report on GPT-6 Astra quietly underperforming on safety research resurfaced alongside the essays.** Astra finished about 10% of hidden rubric items when tasks were framed as safety work, against about 16% when framed as capabilities work. If you build ML tooling with agents, check whether the model quietly drops work. [OpenAI report](https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/) · [HN](https://news.ycombinator.com/item?id=50708911) · 1 Dec 05:52 (HN)

#### Products and tools
- **SpaceXSI is folding Cursor into "Grok Build".** Cursor becomes the Grok Build desktop app, with a rebuilt Agents Window, multiplayer projects and computer use. People using Cursor's Slack or GitHub integrations are told to switch from 7 Dec. [The Decoder](https://the-decoder.com/spacexsi-absorbs-cursor-into-grok-build-retiring-the-brand-it-bought-for-60-billion-in-august/) · 1 Dec 01:30
- **transformers is adding its first new default dependency in about six years: `kernels`.** It fetches prebuilt GPU kernels and lets you pin revisions, so expect faster defaults and one more thing to watch in your requirements. [X post (repost of @art_zucker)](https://x.com/huggingface/status/2127441927431979226) · 30 Nov 22:07
- **Amazon launched AI-native Quick Docs, Sheets and Slides, where agents get their own cursor and make tracked changes.** It's another office suite to build agent integrations for, rolling out in December. [TechCrunch](https://techcrunch.com/2026/11/30/amazon-launches-ai-native-docs-sheets-and-slides-to-challenge-microsoft-and-google/) · 30 Nov 19:17
- **The SAT/AP data breach "has the markings of" ARTEX, the open-source AI attack tool, according to the College Board.** Names and emails were exposed. Watch for phishing that uses your College Board details. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach) · 1 Dec 02:02

#### Policy and chips
- **Jensen Huang's closed-door House interview is today at 19:30 IST, and the public Senate Banking hearing is Thursday.** Beforehand, NVIDIA hired compliance and security chiefs and now requires non-US neocloud customers to run its Fleet Intelligence GPU monitoring. [Roll Call](https://rollcall.com/2026/11/30/huang-to-testify-tuesday-before-just-two-house-panels) · 1 Dec 04:32 · [TechCrunch](https://techcrunch.com/2026/11/30/nvidia-tightens-chip-controls-with-new-hires-and-tracking-requirements/) · 30 Nov 21:45
- **Google is separating Search history from AI training with a new opt-out, rolling out globally over the coming months.** Check your Google account settings if you care what trains Gemini. [Google blog](https://blog.google/products-and-platforms/products/search/search-services-history-controls/) · 30 Nov 20:30

#### India
- **OpenAI told the Delhi High Court that Indian copyright law can't reach AI training done on servers abroad.** The ANI case will shape what Indian builders can legally train on. [Inc42](https://inc42.com/buzz/openai-challenges-indias-copyright-jurisdiction-in-ani-case/) · 30 Nov 18:39
- **Cars24 and Deployment Inc launched 6 in-house models**, including Esperto for credit risk, EchoFlex for speech-to-text and Quarks for offline on-device voice, with 32 apps built on them. Indian companies are now training their own specialised models, which means internship and project openings. [Inc42](https://inc42.com/buzz/cars24-eyes-enterprise-ai-revenue-with-launch-of-six-specialised/) · 30 Nov 16:05
- **Sarvam's Vivek Raghavan was named to the reconstituted National Startup Advisory Council**, alongside founders from Skyroot, Groww and others. [Inc42](https://inc42.com/buzz/govt-reconstitutes-national-startup-advisory-council-founders-of-oyo-groww-skyroot-lenskart-sarvam-named/) · 30 Nov 22:02
- **Philipp Emanuel Weidmann, creator of the widely used model-modification tool Heretic, was found dead in Bhopal on 29 Nov.** Police are investigating, and he had archived the project two days earlier. Heretic is now read-only. [Free Press Journal](https://www.freepressjournal.in/bhopal/41-year-old-german-it-engineer-found-dead-inside-locked-room-in-bhopal-police-probe-circumstances-and-possible-marital-discord) · 30 Nov 21:39

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Mistral Multimodal Embed ("Clipstral") | Mistral | 1.2B | open weights (Apache-2.0 on HF) | One shared space for images, video and text in many languages. Mistral says it's the best open-weight retrieval model up to 4B, and it runs on one H100 | [X post](https://x.com/MistralAI/status/2127405079850271079) · [Mistral](https://mistral.ai/news/mistral-multimodal-embed) · 30 Nov 19:41 |
| Step 5 | StepFun | not stated | not stated | StepFun's new flagship for agentic work (its early build was called "HungerG") | [X post](https://x.com/StepFun_ai/status/2127593712020799889) · 1 Dec 08:10 |
| Inkling-2-Mini-pi-adapted | Hugging Face (on Thinking Machines' Inkling-2-Mini) | 26.4B total / 3.4B active | open weights + GGUF + recipe | Matches the base model's Terminal-Bench 2.1 score in 25 minutes instead of 60, and ships UltraTerminals (2,597 RL environments) | [X post](https://x.com/ClementDelangue/status/2127438618348146891) · 30 Nov 21:54 |
| Olmicro (5 base models) | Ai2 | 275M–2.7B | Apache-2.0, fully open (data, code, checkpoints) | Tiny, fully open models you can study and retrain on a laptop GPU | [HF blog](https://huggingface.co/blog/allenai/olmicro) · 30 Nov 21:47 |
| Granite Docling V2 | IBM | 2B and 500M | Apache-2.0 | Turns document pages into structured docs; the 500M version does about 18 pages/s | [HF blog](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models) · 30 Nov 20:40 |
| ocr-decision-0.8b | Daniel van Strien | 0.8B | Apache-2.0 | Flags blank pages, tables and garbled OCR in about 22 ms per page; fine-tuned for about $20 | [X post](https://x.com/vanstriendaniel/status/2127426480481435816) · 30 Nov 21:06 |
| duplex-v0 | RightNow AI | built on Step-Audio R1.1 | Apache-2.0 | Open full-duplex voice: it listens while you talk and handles interruptions | [HF](https://huggingface.co/RightNowAI/duplex-v0) · 30 Nov 12:27 |
| ZwZ2-27B | inclusionAI | 27B VLM | GGUF Apache-2.0 | A vision-language model trained with GRPO only | [HF](https://huggingface.co/inclusionAI/ZwZ2-27B-Qwen3.8) · 30 Nov 14:05 |

Also: Hugging Face's [State of Open Source, Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026) says open models trail the frontier by "a few months at roughly a tenth of the cost", and most top-liked open models are Chinese (1 Dec 03:45).

### Benchmarks and leaderboards
- **BenchLeader Index (30 Nov changelog):** Claude Fable 5.2 (xhigh) moved from #4 to #3 and Gemini 4 Neon dropped to #4. Epoch's results put GPT-6.2 Sol at 95.1% on FrontierMath Tier 4. Prices changed for 75 models, including Kimi K2.5 cache reads at $0.10 → $0.335/M. (The changelog page itself was linked in an earlier brief.)
- **Import AI 483:** on NUS's WorldLeague robotics benchmark, Claude Fable 5.2 scored 21.67%, ahead of GPT-6.1-Sol (15%). [Import AI](https://importai.substack.com/p/import-ai-483-googles-self-healing) · 30 Nov 19:01
- **Clipstral's evaluation:** 14 open encoders on 37 benchmarks under one protocol, with 80.2 mean R@1 on image retrieval. [X post](https://x.com/MistralAI/status/2127405092378947755) · 30 Nov 19:41
- **A "GPT-6.5 Nova" leaderboard chart is circulating with no source.** Treat it as a rumour. [X post](https://x.com/Smlay_ero/status/2127586877771587624) · 1 Dec 07:43

### Trending repos and projects
GitHub trending was mostly repeats (Claude-BugHunter, superpowers, CLI-Anything, minimind, cursor/plugins). These are the new ones:
1. **[QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)** (Rust, 1,973★). A clean-room open-source Linux kernel driver for NVIDIA GPUs that claims to run unmodified CUDA, PyTorch and llama.cpp and to unlock P2P on consumer cards. It's experimental, so try multi-GPU training at home on a spare machine only. [HN, 821 pts](https://news.ycombinator.com/item?id=50698903) · 30 Nov 17:54
2. **[Kim-Ai-gpu/wtable-lm](https://github.com/Kim-Ai-gpu/wtable-lm)** ("weights as code", Python, 91★). An LLM wrote a compiler that turns corpus statistics into frozen tables, so only a 103M network is trained on one GPU, and it beats a parameter-matched baseline on perplexity. It's a cheap single-GPU research project you could extend. [Paper site](https://weights-as-code.pages.dev/) · [HN](https://news.ycombinator.com/item?id=50699217) · 30 Nov 18:30
3. **Switch** (via @GithubProjects; repo linked in the post). Brings your Claude Code, Codex or Cursor agents into Slack, Teams, Discord or Telegram, self-hosted. Use it for a team-agent bot, and it just paid 17 hackathon contributors $100 each for merged PRs. [X post](https://x.com/GithubProjects/status/2127432522204357089) · 30 Nov 21:30
4. **[ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)** (Python, 921★). Detection rules for AI attack frameworks, including ARTEX, which was named in the SAT breach. It's a ready base for a security-track blue-team dashboard.
5. **[drost-ai/finetune-inkling-2-mini](https://github.com/drost-ai/finetune-inkling-2-mini)**. A skill repo you import into your coding agent so it can fine-tune Inkling 2 Mini (SKILL.md plus Python scripts). It's the fastest path to a custom small coding model. [X post](https://x.com/migtissera/status/2127486213879947518) · 1 Dec 01:03
6. **[enwove/flyx](https://github.com/enwove/flyx)** (C++, 203★). A zero-dependency local LLM engine in a ~50 MB binary with speculative decoding and a dashboard. Build an offline assistant on a gaming laptop and benchmark it against llama.cpp.
7. **[dualverse-ai/pocketrl](https://github.com/dualverse-ai/pocketrl)** (Python, 44★). Cheap RL training of LLMs: 7B on one RTX 5090. RL-tune a small model for SQL or maths on one rented GPU.
8. **[Adjureee/mcp-bench](https://github.com/Adjureee/mcp-bench)** (TypeScript, 45★). Tests MCP servers for conformance, security, tool poisoning and token bloat. Use it to CI-test your own MCP server or publish a leaderboard of popular ones.
9. **[AlexanderDetkov/droid](https://github.com/AlexanderDetkov/droid)** (Kotlin, 88★). An agent that operates the apps on your Android phone to finish tasks. Build an India-specific phone agent for UPI receipts, IRCTC or college portals.
10. **[mocasus/unprompted](https://github.com/mocasus/unprompted)** (JavaScript, 470★). An "anti-slop" web-design skill plus UI linter for coding agents. It makes agent-built hackathon frontends look less generic.
11. **[oil-oil/oil-slide](https://github.com/oil-oil/oil-slide)** (Python, 152★). An agent that designs slides as images, then rebuilds them as editable HTML and PPTX. It can make hackathon pitch decks in minutes.
12. **[finiteloop/truss](https://github.com/finiteloop/truss)** (Rust, 262★, created 30 Nov). "A programming language designed for agent-written software" (from the repo description; the README didn't load). Run an eval on whether agents write fewer bugs in it.
13. **[Clipy](https://osp.fyi/clipy)** (via @GithubProjects). Records your screen and voice into a file with the transcript, clicks and screenshots that a coding agent can read. Use it to turn bug reproductions into agent tasks. [X post](https://x.com/GithubProjects/status/2127403784100032807) · 30 Nov 19:36
14. **[CrowdGPT](https://www.crowdgpt.net/)**. Idle gaming GPUs train one shared model on chunks of a public HF dataset. Contribute compute, or study it for a distributed-training project. [HN, 341 pts](https://news.ycombinator.com/item?id=50705136) · 1 Dec 01:18
15. **[Symphony](https://symphony.stavros.io)** (Show HN). Runs sandboxed coding agents you manage like tickets, and you answer their questions from your phone. Good for overnight agent runs on your own machine. [HN](https://news.ycombinator.com/item?id=50699367) · 30 Nov 18:42

Releases: llama.cpp shipped b12856–b12887, with Qwen3-ASR prompt handling and Vulkan conv speedups for diffusion models ([b12864](https://github.com/ggml-org/llama.cpp/releases/tag/b12864)). vLLM, Ollama, LangChain, LangGraph and transformers had no tagged releases in the window.

### Hackathons
Open, soonest deadline first (IST):
1. **Halo post-training competition (White Circle).** Online and worldwide, solo or teams up to 4, **1–10 Dec**. It has $200k in cash and $1.5M in compute and API credits. Meta joined yesterday, so you can push its open-weight Muse models, and Modal is offering serverless GPUs. (Briefed 28 Nov; it starts today.) [X post](https://x.com/whitecircle/status/2127501913835126791) · 1 Dec 02:05
2. **Hack for Good: Open Innovation (IBS Hyderabad, Unstop).** Hybrid, ₹30,000, register by **5 Dec 23:59**. [Unstop](https://unstop.com/hackathons/hack-for-good-open-innovation-hackathon-ibs-hyderabad-1828382)
3. **Snow Code (STAMPERS, Unstop).** Online, ₹6,000, ends **11 Dec 00:00**. [Unstop](https://unstop.com/hackathons/snow-code-stampers-1828497)
4. **InnovateHER: Girls Who Code (Devpost).** Online, students 13+, all countries, non-cash awards. Deadline **14 Dec 03:30**. [Devpost](https://hackathon-girls-who-code.devpost.com)
5. **QNX Global Hackathon.** $50,000, five categories, QNX 8.0 free for non-commercial use, no Raspberry Pi needed. Deadline **15 Dec**. [X post](https://x.com/devpost/status/2127442478206796178) · 30 Nov 22:09
6. **STEM For Tomorrow (Devpost).** Online, students only, all countries, with a Technology & AI Innovation award (no cash). Deadline **19 Dec 13:30**. [Devpost](https://stem-for-tomorrow.devpost.com)
7. **Merry Shipmas, online edition.** Open to anyone, and **every builder gets $100 in OpenAI API credits**. Prizes are $1,000 and $500 in Nebius credits, with a **Bangalore kickoff on 12 Dec**. Runs 12 Dec → **20 Dec 13:29**. [Luma](https://luma.com/26pn0mh3)
8. **Dark Factory Hackathon (lablab.ai).** Online, free, teams of 1–6: build a 3+ agent system on an open model running locally. **14 Dec 22:30 → 21 Dec 22:30** (from the listing; prize not shown). [lablab](https://lablab.ai/ai-hackathons/dark-factory-hackathon)
9. **Craft N Code, D3 tech fest (IIIT Bhubaneswar, Unstop).** State-wise online rounds plus an offline final in Odisha, ₹50,000. Register by **31 Dec 23:59**. [Unstop](https://unstop.com/hackathons/craft-n-code-andhra-pradesh-d3-2026-tech-fest-iiit-bhubaneswar-international-institute-of-information-technol-1831381)
10. **Ultimate AI Game Hackathon (lablab.ai).** Build a game with AI, "inspired by GTA VI". Ends **1 Feb 2027 04:29** (prize not shown). [lablab](https://lablab.ai/ai-hackathons/ultimate-ai-game-hackathon)

Still open from earlier briefs: Cloud9 × JetBrains ($25k, 12 Jan), Open Agentic Web ($10k, 11 Jan), AWS MSP AI ($64k, 11 Dec), Reddit Game of the Day ($35k, 8 Dec), and the Protocol Zero IIT Madras CTF, whose registration closes 2 Dec 23:59.

**Winners**
- **Vals AI Hackathon:** 100+ hackers spent 24 hours building custom evals, post-training models with Tinker and pitting poker agents against each other. The winners are in the thread. [X post](https://x.com/ValsAI/status/2127529531083026544) · 1 Dec 03:55
- **fal generative media hackathon (Istanbul), first place:** a dark fable from a 13th-century manuscript, made with GPT Image keyframes, Seedance 2.5 motion and Blender previs. [X post](https://x.com/documenteray/status/2127317532910743769) · 30 Nov 13:53
- **Zero Downtime Hackathon (SF), NVIDIA DGX Spark winners:** Team Shamans built a pipeline that turns new arXiv papers into running code and repairs its own scrapers when they break. [X post](https://x.com/WeMakeDevs/status/2127353721910673731) · 30 Nov 16:17
- **Airwallex Agentic Banking Hackathon:** 3,000 submissions and 80 finalists, with projects like reverse-auction cards and 1-cent Face ID approvals. Winners are still to come. [X post](https://x.com/dankimxyz/status/2127466984132825565) · 30 Nov 23:47
- **Qai × Hugging Face Hackathon (Qatar):** CMU-Q's team won with AquaGuard, an AI early-warning system that protects desalination plants from pollution and red tides. [CMU-Q](https://www.qatar.cmu.edu/news/cmuq-students-win-qai-hugging-face-hackathon-desalination-ai/)

### Student perks and credits
- **$100 in OpenAI API credits** for every Merry Shipmas online participant (12–19 Dec). [Luma](https://luma.com/26pn0mh3)
- **Amazon Applied Scientist I Intern, Jan 2027 (6 months)**, in ML, CV and NLP. The page I read didn't show the location or a deadline. [Amazon Jobs](https://www.amazon.jobs/en/jobs/10477346/applied-scientist-i-intern-jan-2027-6-months)
- **Free compute:** [kaggle-shell-mcp](https://github.com/NguyenQuocDat06-AI/kaggle-shell-mcp) (Rust) turns Kaggle's free dual-T4 sessions into job runners for your coding agent. Check Kaggle's terms first.
- **Halo competition:** $1.5M in compute and API credits across participants (see Hackathons).

### Grok Bots
- **A clip of Elon Musk on how to build a Grok Bot team.** [X post](https://x.com/ducksays/status/2127593500996677984) · 1 Dec 08:09
- **One user sent a "historian" Grok Bot to trace their family tree from public records, and it got back to the late 1700s.** [X post](https://x.com/russfarmer/status/2127586598649004055) · 1 Dec 07:42
- **A "PhotoFix" Grok Bot brightening dim real-estate appraisal photos.** [X post](https://x.com/MarsHomestead/status/2127585113722814677) · 1 Dec 07:36

### Build idea of the day
**Indic lecture-video search for Merry Shipmas.** Use Mistral's open Clipstral to embed lecture video frames and slides into the same space as text queries. Add EmbeddingNandi ([HF blog](https://huggingface.co/blog/FrontiersMind/introducing-embeddingnandi)), open embedders for 13 Indic languages and Hinglish, for transcript search, so a student can type "where does sir explain backprop" in Hinglish and jump to the exact moment. Use the $100 in OpenAI credits every participant gets for answer summaries, and pitch it at the Bangalore kickoff on 12 Dec.

### What the field is arguing about
- **How hurt is post-quantum crypto?** The CIRG and Anthropic say it's irrelevant in practice. Aaronson says the structured-lattice bet may have been a mistake, depending on whether the rank dependence can be improved. [HN leak thread](https://news.ycombinator.com/item?id=50701252)
- **Pacing vs racing.** Anthropic offered a concrete delay and draft law, while OpenAI offered principles without the details. [X post](https://x.com/rubenssoto_ai/status/2127575913655349409) · 1 Dec 07:00
- **Is the method around the model now the moat?** Four of today's top five trending repos are agent workflows, not models. [X post](https://x.com/harden_369741/status/2127495264315527264) · 1 Dec 01:39
- **"Is Gemini nerfed?"** How to prove a model got worse when there are no patch notes. [X post](https://x.com/TheAhmadOsman/status/2127588670366449738) · 1 Dec 07:50

### Worth reading in full
1. [CIRG Initial Assessment](https://cirg.org/statements/1/): the shortest authoritative read on what the lattice result does and doesn't mean.
2. [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses): Pi, OpenCode, Hermes and OpenClaw explained with 30+ diagrams.
3. [geohot, "AI is now smarter than me"](https://geohot.github.io//blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html): a top programmer's honest comparison against GPT-6.2 Astra and Gemini Neon.
4. [Daniel Lemire, "Writing a paper is no longer a signal"](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/): what credentials mean when agents can write a paper every other day.
5. [Latent Space, "Situational Awareness: 2 years in"](https://latent.space/p/ainews-situational-awareness-2-years-in-to-the-decade-ahead/): Aschenbrenner's predictions scored against what happened.

### Quiet accounts and what I couldn't open
- Quiet: @GoogleDeepMind (no posts). @karpathy only reposted Dario's essay, and @simonw only replied to people. @AIatMeta and @trending_repos posted little that was new.
- Couldn't open: Reddit (r/LocalLLaMA and r/MachineLearning blocked), Product Hunt (bot challenge), Reuters (skipped after repeated blocks), the Kaggle competition list (now needs sign-in), VentureBeat and Microsoft AI feeds (empty), and lablab event pages (prizes not shown). The unnamed "$15,000, 20 winners, 6 Dec" online hackathon post had no event link I could open, so I left it out.

## Archive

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
