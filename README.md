# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-12

## X Brief — Saturday 12 Dec 2026 (window: 11 Dec 09:00 → 12 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (386 posts pulled and ranked by engagement: 98 from the accounts and 288 from the searches, each run twice, newest-first and by relevance, so 243 are unique; X now returns at most 25 posts per call, so busy searches are capped), 60 X news stories from 3 news searches, and 33 posts read in full by ID; GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) plus the GitHub API for star counts; Hugging Face trending models, datasets, Spaces and Papers; the Hacker News front page, top stories and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, The Decoder, TechCrunch, Ars Technica, Latent Space, Ben's Bites, The Rundown, Import AI, TLDR AI, OpenAI, Google, DeepMind, NVIDIA and Anthropic feeds, Artificial Analysis, Thinking Machines, Meta AI and ThePrint; Devpost (open and recently added), lablab, Unstop and HackerEarth (via listing aggregators and web search) and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **OpenAI shipped GPT-6.3 Astra: same API price as 6.2 ($8 in / $40 out per million tokens), 3x more usage on Plus, Pro and Business, native audio and video understanding, and a "persistent mode" that can work on one request for hours, sometimes more than a day.** Artificial Analysis puts it #2 overall, 1 point behind Claude Fable 5.2 at about a quarter of the cost per task, but its hallucination rate went up.
- **The fight over open weights is today's biggest argument.** A post accusing Anthropic's CEO of backing the TRACE Act (ID checks for downloading some foreign models from Hugging Face and GitHub) hit 1,858 points on Hacker News, and a new BitTorrent archive, OpenFace, went to 922 points. Meanwhile Thinking Machines released Inkling 2 Mini Base (26.4B, Apache-2.0), and Cloudflare and ACE Music released open models.
- **For you:** Agent Stack 48 (lablab, online, free) is live until **13 Dec 21:30**. **HackZ'26** (CEG Anna University, ₹1.9L in prizes, Indian UG/PG students) takes online idea submissions until **15 Dec**. Cambridge's **Digital Minds Fellowship** pays £1,000 a week, is open to students including in India, and closes **31 Jan 2027**.

### The one thing that matters most
**GPT-6.3 Astra is OpenAI's new flagship, and for a student it's mostly a better deal, not a new price tier.** In the API, `gpt-6.3-astra` costs the same as GPT-6.2 Astra ($8 input, $0.40 cached input, $40 output per million tokens) and is served 25% faster. In ChatGPT and Codex it's rolling out to Plus, Pro, Business, Edu and Enterprise, with 3x the usage of 6.2 on Plus, Pro and Business. For the first time Astra takes audio and video directly (in ChatGPT, Codex, the Responses API and the Agents API), and a new **persistent mode** in Codex and the Responses API lets it work on one request "for hours, sometimes for more than a day". OpenAI's own table has it at 67.3% on Terminal-Bench 4.1 for $4.40 a task, against 65.8% for Claude Fable 5.2 at $49.98. Artificial Analysis independently ranks it **#2 on its Intelligence Index (64, behind Claude Fable 5.2 at 65 and ahead of Gemini 4 Neon at 62) at $6.13 per task versus $26.54 for Fable**. It leads Terminal-Bench-Science (83%), but its AA-Omniscience hallucination rate rose 5 points to 64%. Persistent mode scored 63, at 3x the cost of max, and was 4 points worse than max on the science test. ([OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/) · [X post, 65,677 likes](https://x.com/OpenAI/status/2131466959531442389), 12 Dec 00:41 · [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) · [HN, 1,194 pts](https://news.ycombinator.com/item?id=50857431) · [The Decoder](https://the-decoder.com/openai-launches-gpt-6-3-astra-with-direct-audio-video-processing-and-a-day-long-persistent-mode/)). Why it matters to you: frontier-level coding and video and audio understanding at an unchanged price makes it a realistic default for weekend hackathon builds. Check the hallucination numbers before you trust it on facts, and don't assume persistent mode is always better.

### AI news

#### Labs and products
- **GPT-6.3 Astra (see above): Simon Willison's quick test found the "xhigh" setting drew a better pelican-on-a-bicycle than "max".** It's a small reminder that the most expensive setting isn't automatically the best. [X post (simonw), 182 likes](https://x.com/simonw/status/2131497608992678109) · 12 Dec 02:43
- **Thinking Machines released Inkling 2 Mini Base, the raw pretrained checkpoint behind Inkling 2 Mini, under Apache 2.0 on Hugging Face and its Tinker fine-tuning service.** It's a 26.4B looped mixture-of-experts model (3.4B active per token, 5.4B across its three passes), released for research on how post-training shapes a model's character. Fine-tune it yourself without inheriting someone else's chat persona. [Thinking Machines](https://thinkingmachines.ai/news/inkling-2-mini-base/) · [X post, 3,308 likes](https://x.com/thinkymachines/status/2131512385060155713) · 12 Dec 03:42
- **Meta introduced PSIVal, a benchmark for personal agents that runs over months of simulated time (messaging, browsers, home systems, wearables).** On its 37 scenarios even Meta's strongest model "barely passes one run in four" (Muse Wonder Full at max: 27.6%, $23 per rollout), and runs can fill the context window up to 38 times. It's a good benchmark to aim a long-horizon agent project at. [Meta AI](https://go.meta.me/psival) · [X post, 372 likes](https://x.com/AIatMeta/status/2131450635992412449) · 11 Dec 23:36
- **Google DeepMind released CANOS-PST and CANOS-Switch, physics-grounded models that reroute power around grid bottlenecks in milliseconds using hardware the grid already has.** It's a concrete "AI for infrastructure" example for energy or climate tracks. [DeepMind](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/) · [X post, 591 likes](https://x.com/GoogleDeepMind/status/2131403865073274908) · 11 Dec 20:29
- **Midjourney moved everyone to its V9 image model: longer prompts, readable paragraphs of text and simple diagrams, a "Thinking" mode, a 4K upscaler and live previews as you type.** It's useful for hackathon pitch visuals now that it can render real text. [The Decoder](https://the-decoder.com/midjourney-is-back-with-a-major-v9-update-to-its-ai-image-generator/) · 12 Dec 01:13

#### Open weights and policy
- **The TRACE Act fight took over Hacker News: a Substack post titled "Dario Amodei wants to destroy open LLMs through the TRACE Act?" drew 1,858 points and 905 comments.** The post says the bill (Reps. Gottheimer and Moolenaar) would make Hugging Face and GitHub register users of covered foreign models and their fine-tunes and quantizations, and it lists Federal Election Commission donations from Anthropic employees to both lawmakers. Latent Space read the text: uploaders would show government ID, and downloaders would give their name, country, affiliation, verified email and phone. The bill isn't law, but if you build on Qwen, DeepSeek or Kimi you should know about it. [Substack](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) · [HN](https://news.ycombinator.com/item?id=50852005) · 11 Dec 17:58 · [Latent Space](https://latent.space/p/ainews-template-substack-style-02ee96225573512b/) · 12 Dec 07:27
- **OpenFace launched as an MIT-licensed, peer-to-peer archive for open weights and datasets (SHA-256-checked BitTorrent plus HTTP web seeds), and volunteers can pledge spare disk.** [OpenFace](https://openface.co/) · [HN, 922 pts](https://news.ycombinator.com/item?id=50850418) · 11 Dec 14:27 · [X post (repo), 1,056 likes](https://x.com/openface_ai/status/2131257223095750764) · 11 Dec 10:48
- **Artificial Analysis says China's top labs now often launch flagships without open weights and use stricter licences when weights come.** MiniMax-M4, Kimi K3.1 Pro, Qwen4 Max, Step 5 and GLM-5.4 all launched closed, and DeepSeek is the exception (V4.1 Flash under MIT). "Open Chinese model" no longer means "free to use commercially", so read the licence. [X post (Artificial Analysis), 487 likes](https://x.com/ArtificialAnlys/status/2131416411432173963) · 11 Dec 21:20
- **India: a MeitY draft consultation paper on regulating AI, seen by ThePrint, proposes that an IndiaAI Safety Institute gather intelligence on AI threats and get "real-time or near-real-time" access to AI systems and their logs.** It also says firms can't escape liability by pointing to AI's "probabilistic nature", and it asks whether open-weight models, including government-funded ones, need separate rules. MeitY's secretary says a reworked version with a new chapter on AI and cryptography is due "in the next few days". [ThePrint](https://theprint.in/india/governance/draft-paper-on-ai-regulation-govt-body-may-gather-intel-firms-cant-blame-ais-probabilistic-nature/3124298/) · 11 Dec 21:09
- **Cryptography researchers published an open letter asking Anthropic and OpenAI to give the crypto research community access to frontier models under narrow safeguards, after both restricted using their models to probe widely used cryptography.** [Letter](https://cryptography-letter.ai) · [HN, 375 pts](https://news.ycombinator.com/item?id=50852427) · 11 Dec 18:43
- **Washington is getting tougher on AI hardware and labs.** Lawmakers came out of Jensen Huang's classified House Intelligence hearing unimpressed: one said he didn't know "if it's criminal activity or just incredible negligence". Separately, TechCrunch reports officials and labs are discussing what "nationalizing" frontier AI would look like, including security clearances for researchers. [TechCrunch: Huang](https://techcrunch.com/2026/12/11/jensen-huang-had-another-bad-day-in-congress/) · 11 Dec 21:29 · [TechCrunch: nationalizing AI](https://techcrunch.com/2026/12/11/sex-drugs-and-security-clearances-the-trouble-with-nationalizing-ai/) · 11 Dec 21:35

#### Money and research
- **IPO season talk: Business Insider reports OpenAI is telling insiders it wants to list in the first half of 2027, while the Wall Street Journal reports its business-product revenue was 42% under its internal goal in November.** Separately, DeepSeek reportedly plans to file for a Shanghai STAR Market listing by early February at a $250B valuation. All three come from X's news summaries, which Grok says may contain mistakes. [X news: OpenAI IPO](https://x.com/i/trending/2131557353300603351) · [X news: WSJ revenue](https://x.com/i/trending/2131565679652524039) · 12 Dec 08:55 · [X news: DeepSeek](https://x.com/i/trending/2130961353296974021) · 12 Dec 01:07
- **Karman Industries raised $320M at a $1.6B valuation for a water-free, CO₂-based data-centre cooling unit it says replaces five chillers with 10% less power.** AI's infrastructure bill is now funding hardware startups too. [TechCrunch](https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/) · 11 Dec 21:40
- **OpenAI published its first energy and water figures: the median ChatGPT or Codex request uses 0.33 Wh and 0.002 ml of cooling water, but the average is 2.9 Wh because heavy users drive the load.** On the same day, a six-author paper hosted on Anthropic's site modelled 219 scenarios, and nearly all reach AI "potentially beyond the best human experts" by late 2028 or early 2029 (Anthropic says the views are the authors' own). Both are handy numbers for debates and essays. [The Decoder: usage](https://the-decoder.com/openais-first-usage-figures-show-that-a-tiny-slice-of-heavy-users-is-driving-ais-real-resource-load/) · 11 Dec 21:49 · [The Decoder: 2029 scenarios](https://the-decoder.com/nearly-every-scenario-in-anthropics-new-paper-ends-in-an-ai-explosion-by-2029/) · 12 Dec 00:58

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| GPT-6.3 Astra | OpenAI | Not stated | Proprietary API ($8 / $40 per M tokens, unchanged) | Native audio and video input, persistent mode, #2 on the AA Intelligence Index at about ¼ of Fable 5.2's cost per task | [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/) · 12 Dec 00:30 |
| Inkling 2 Mini Base | Thinking Machines | 26.4B total, 3.4B active (looped MoE) | Apache-2.0 | A clean base checkpoint to post-train your own model or study alignment | [Thinking Machines](https://thinkingmachines.ai/news/inkling-2-mini-base/) · 12 Dec 03:42 |
| Clef-2 | Cloudflare | Qwen4-35B-A3B backbone plus a schema head | Apache-2.0 | A "decision model": give it text, JSON, images or video plus typed questions, and it returns probabilities for the allowed answers in one pass, with no free text to parse | [HF](https://huggingface.co/Cloudflare/clef-2) · [X repost (@huggingface)](https://x.com/huggingface/status/2131471348878680479) · 12 Dec 00:59 |
| ACE Music v1 Flash | ACE Music | Looped 2B language model (from Qwen3.5-2B) + 2B DiT + decoder | Weights: ACE Music v1 Flash Community License; code: Apache-2.0 | Whole songs (up to 10 minutes, 48 kHz stereo, 30 languages) on an 8 GB GPU, faster than real time | [HF](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) · [X post, 2,368 likes](https://x.com/acemusicAI/status/2131437607804391816) · 11 Dec 22:45 |
| FM-Pochi-32B | Yi-Chia Chen et al. | 32B (built on Olmo-3.1-32B-Think) | Fully open (weights, data, code, checkpoints, per the paper) | The paper says it's the first fully open model to reach an IMO-medal-equivalent score (21/42 on IMO26) | [arXiv](https://arxiv.org/abs/2612.17241) · [X post](https://x.com/anshuman1/status/2131278598216782108) · 11 Dec 12:13 |
| LoopMap | Linfei Pan et al. | 1B | Open weights (license not stated) | 3D depth from images. The authors say it beats World Labs' ~10x larger Atlas on Atlas's own 7-dataset benchmark (19.3 vs 33.8 AbsRel) | [X post, 63 likes](https://x.com/LinfeiPan/status/2131406816500134176) · 11 Dec 20:42 |
| Beam 2.0 (pre-RL checkpoint) | Reflection AI | Not stated | Not released | Artificial Analysis scored an early checkpoint 31 on its Intelligence Index, up 13 from Beam 1.0, with 36% on Terminal-Bench 4.1 (up from 3%) | [X news](https://x.com/i/trending/2131488034356949146) · 12 Dec 08:24 |

### Benchmarks and leaderboards
- **Artificial Analysis Intelligence Index: Claude Fable 5.2 65, GPT-6.3 Astra 64, Gemini 4 Neon 62.** Astra costs $6.13 per index task against $26.54 for Fable and uses about 6x fewer output tokens. Codex with Astra moves from 7th to 5th on the Coding Agent Index, which Antigravity CLI with Gemini 4 Neon (59) and Claude Code with Fable 5.2 (58) still lead. [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) · [HN, 279 pts](https://news.ycombinator.com/item?id=50859326) · 12 Dec 02:42
- **OpenAI's own table (vendor numbers): Terminal-Bench 4.1 67.3% ($4.40/task), Vals Code Migration 89.6%, Harvey Legal Agent Benchmark 17.5% against 7.2% for Fable 5.2.** [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/) · 12 Dec 00:30
- **Meta's PSIVal: the best Muse model passes 27.6% of long-horizon personal-agent runs.** Meta says the scenarios are kept entirely separate from training teams. [Meta AI](https://go.meta.me/psival) · 11 Dec 23:36
- **Tufa Labs, which won ARC-AGI-3 at ARC Prize 2026, says better reinforcement learning nearly doubled its 27B model's score on held-out games (13.8% → 26.2%), though it didn't help its competition model.** The write-up covers what did and didn't work, a useful case study in RL for reasoning. [Tufa Labs](https://tufalabs.ai/research/arc-prize-2026-post-training/) · [X post, 150 likes](https://x.com/tufalabs/status/2131339024203690177) · 11 Dec 16:13
- **A 20-year-old working solo, @kanishkpaul, shared his ARC-AGI-3 agent "Zerostar" (31.7% on the final Kaggle private leaderboard) and "0SR", a 93 KB symbolic solver with no neural network that gets 76/400 on ARC-AGI-1's public eval.** Proof that a student can compete on the hardest public benchmark without frontier-model budgets. [X post, 68 likes](https://x.com/kanishkpaul/status/2131462459169136989) · 12 Dec 00:23 · [GitHub](https://github.com/kanishkpaul/arc-agi3-world-models)
- Flagged, not verified: a post claiming GPT-6.3 Astra scores 99.9% on ARC-AGI-3 and 98% on FrontierMath Tier 4. It appears nowhere in OpenAI's or Artificial Analysis's numbers. [X post](https://x.com/0xjooky/status/2131542446936838494) · 12 Dec 05:41
- Hugging Face trending models are still dominated by Qwen4-35B-A3B and its quantizations (unsloth's GGUF has about 24 million downloads). Also on the trending lists: google/magenta-realtime-3 (on-device music accompaniment) and a "harness-leaderboard" Space.

### Trending repos and projects
I skipped repeats (LangBot, hindsight, context-mode, worldmonitor, magnitude, minimax-code, hermes-agent, ponytail, locally-uncensored, Orca, linger, ai-money-maker-handbook and others reported earlier). Stars come from the GitHub API or GitHub trending, 12 Dec morning.

1. **[openface-ai/openface](https://github.com/openface-ai/openface)** (Go, 209★, MIT). The code behind the OpenFace peer-to-peer weights archive: SHA-256-checked BitTorrent plus web seeds, with nodes that automatically "adopt" the least-mirrored models. Run a node, or build a "verify my model file's hash" tool on top. [X post, 1,056 likes](https://x.com/openface_ai/status/2131257223095750764) · 11 Dec 10:48
2. **[ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)** (Python, 391★, Apache-2.0 code). Text and lyrics to whole songs locally, with a desktop app, CLI, HTTP API and an agent skill. Give a game or video project its own generated soundtrack. [X post, 2,368 likes](https://x.com/acemusicAI/status/2131437607804391816) · 11 Dec 22:45
3. **[yetone/magpie](https://github.com/yetone/magpie)** (Go, 47,943★, +341 today on GitHub trending Go). It pools the AI plans you already pay for (Claude, ChatGPT, Copilot, Kimi Code and more) and switches to the next when one runs out. Useful for keeping a coding agent running through a 48-hour hackathon.
4. **[usemoss/moss](https://github.com/usemoss/moss)** (Python, 4,577★, +547 today). Low-latency LLM inference with retrieval built in, aimed at voice, web and long-running agents, with an OpenAI-compatible API. A fast retrieval backend for a voice agent.
5. **[charmbracelet/crush](https://github.com/charmbracelet/crush)** (Go, 29,530★) reached **v1.0**. A terminal coding agent that works with almost any model, and it can now drive a real interactive terminal while you watch, handing you the keyboard for passwords or 2FA. A model-agnostic alternative to Claude Code or Codex. [Release](https://github.com/charmbracelet/crush/releases/tag/v1.0.0) · [HN, 189 pts](https://news.ycombinator.com/item?id=50856699) · 11 Dec 23:35
6. **[Lightricks/LTX-Desktop](https://github.com/Lightricks/LTX-Desktop)** (Python, 2,443★, Apache-2.0). An open-source desktop app that makes and edits AI video on your own GPU from text, images or audio. Pair it with ACE Music for a fully local music-video generator. [X post (GithubProjects), 55 likes](https://x.com/GithubProjects/status/2131441394778825174) · 11 Dec 23:00
7. **[HelixDB/helix-foundry](https://github.com/HelixDB/helix-foundry)** (Go, 2,505★, +95 today). Connect your data, let an agent draft an ontology over it, and load it into HelixDB as one graph you can query. A quick knowledge-graph RAG base.
8. **[majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills)** (Python, 3,685★, +48 today). Agent skills for building polished, playable Three.js browser games, with optional AI-generated 3D, images and audio. A fast route to a playable game demo.
9. **[netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI)** (TypeScript, 6,566★, +112 today). A local-first desktop agent with Office editing, browser and computer use, multi-agent, MCP and scheduled tasks. A reference design for a desktop assistant.
10. **[forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills)** (Python, 1,534★, +213 today, No. 4 on GitHub Trending per @chinchoukou). Salesforce's official agent skills, plugins and sample apps. A template for writing skills for an enterprise platform. [X post (chinchoukou)](https://x.com/chinchoukou/status/2131403695661408431) · 11 Dec 20:30
11. **[KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills)** (Python, 23,503★, +178 today). A Chinese-language collection of agent skills (multi-model collaboration, storage analysis, writing) for Claude Code, Codex and 40+ agents. Mine it for skill ideas.
12. **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** (Go, 8,530★, +18 today). Persistent memory for coding agents in one Go binary (SQLite + FTS5, MCP server, HTTP API, TUI). A lightweight memory layer you can drop into any agent.
13. **[A79-ai/ampup-memory](https://github.com/A79-ai/ampup-memory)** (Rust, 37★, Apache-2.0). Agent memory that learns from successful runs, with facts that cite their sources. The authors claim +28.9 points on root-cause accuracy. Very new, so check it before relying on it. [Show HN, 11 pts](https://news.ycombinator.com/item?id=50856791) · 11 Dec 23:42
14. **[kanishkpaul/arc-agi3-world-models](https://github.com/kanishkpaul/arc-agi3-world-models)** (Python, 5★, MIT). Code and results from the solo ARC-AGI-3 entry above. Small, but a good read for a student doing benchmark research on a budget.

### Hackathons
Open, soonest deadline first (new unless noted):
1. **Agent Stack 48 (lablab), reported earlier and live now.** Online, free, two tracks (specialised agents, or tools and MCP servers for agents). lablab's listing showed 1,119 participants when I checked on 12 Dec (09:12 IST). **Submissions close 13 Dec 17:00 CET (21:30 IST).** Prizes were still "to be announced" when I last checked the event page. [lablab listing](https://lablab.build/ai-hackathons)
2. **HackZ'26 (CSEA, CEG Anna University, with MeitY's ISEA project; Temenos and IBM).** Round 1 is an online idea submission (PDF or PPT) with a security angle across six tracks (FinTech fraud, health privacy, grid security and more). For UG and PG students at Indian colleges, in teams of 2–4. **Unstop registration deadline is 14 Dec 11:30 PM EST (15 Dec 10:00 IST), and the organiser lists 15 Dec for submissions.** The top 20 go to a 24-hour offline final in Chennai on 29–30 Jan. Prizes: ₹1.83 lakh on Unstop, ₹1.9 lakh on the organiser's poster (1st ₹75,000). [Unstop](https://unstop.com/hackathons/hackz26-computer-science-and-engineering-association-csea-ceg-anna-university-1776729) · [Details (KnowAFest)](https://www.knowafest.com/event/hackz26-chennai)
3. **CSAI Research | Winter 26 (Devpost).** An online ML/AI research competition (a paper rather than an app), **students 18+ only**, $1,000 in prizes. **Deadline 31 Dec 5:00 PM PST (1 Jan 06:30 IST).** [Devpost](https://csai-research-winter-26.devpost.com/)
4. **AI in Finance: Investing & Financial Decisions (Devpost).** Online, **students 14+**, solo or team, non-cash prizes. Build AI that explains portfolios, risk or markets (no personalised investment advice). **Deadline 10 Jan 11:45 PM EST (11 Jan 10:15 IST).** [Devpost](https://ai-in-finance-investing.devpost.com/)
- Not for you: the AWS Partnerships re:Imagined agents hackathon ($40,000, due 20 Jan) is open only to employees of AWS Partner Network members. [Devpost](https://awspartnerautomation.devpost.com/)
- Not repeated because already reported: Codegeist, Open Agentic Web Challenge, Cloud9 × JetBrains, Twilio Voice AI, PICO Space Program, QNX Global (due 15 Dec), UGREEN AI NAS, SLAY HACKS, Zyrelyx, HackTheFashion, Hackstead, Arbiter Hacks, ForgeHacks, Starlight Arena red-teaming, Gradio's NeurIPS Repro Hackathon, Rogue AI (Apart), Winter Hacks and the Bengaluru Voice AI Mixer.

Winners:
- **India–Canada AI Hackathon, Toronto:** External Affairs Minister S. Jaishankar attended with Canada's foreign minister and AI minister and congratulated the winners. The theme was AI that makes medical expertise widely available. The posts don't name the winning projects. [X post (Jaishankar), 326 likes](https://x.com/DrSJaishankar/status/2131566826874352039) · 12 Dec 07:18
- **Health-a-thon 2026 (Reskilll, tagged #IITBombay):** after four months, the Diabetes Care track winners were announced. The posts describe AI-powered tools built with doctors but don't name the teams. [X post (Reskilll)](https://x.com/Reskilll/status/2131294397413343285) · 11 Dec 13:15
- **Google DeepMind × AI Tinkerers Generative UI hackathon:** @_Andresio says he won 1st place. The prize was Gemini API credits, but his account is stuck on Tier 1 (a $250 monthly cap) and credits don't count toward Tier 2, so about $3,000 may expire. Check how credit prizes can actually be spent. [X post](https://x.com/_Andresio/status/2131471259246743951) · 12 Dec 00:58
- **HRF AI Hack for Freedom:** @_austin_f's team (with activists Zhou Fengsuo and Ginger Duan) won and wrote up what they built. [X post](https://x.com/_austin_f/status/2131472189438476724) · 12 Dec 01:02
- **WeMakeDevs builders:** @ankithbuilds won the Code with Wispr track ($500) at Flip the Switch, and @Vasu__30705 says "hackops", built during end-semester exams, took track 04 at Toggle Wars. [WeMakeDevs repost of @ankithbuilds](https://x.com/WeMakeDevs/status/2131334800208167128) · 11 Dec 15:56

### Student perks and credits
- **Cambridge Digital Minds Fellowship 2027:** 12 weeks (17 May – 8 Aug 2027) researching AI consciousness, moral status, interpretability and evaluations. The stipend is £1,000 a week; remote is possible, with the last week in Cambridge. The page names graduate students, postdocs and people from industry or government among those who can apply, and @anurag_629 says students can apply and India is eligible. **Apply by 31 Jan 2027.** [Fellowship](https://digitalminds.cam/fellowship/) · [X post (@anurag_629)](https://x.com/anurag_629/status/2131282585041121453) · 11 Dec 12:29
- **WeMakeDevs Winter Hacks (with AWS Builder Center): the top 10 participants get a fast-track to Amazon interviews.** That's a new detail on a hackathon reported earlier. [X post (WeMakeDevs)](https://x.com/WeMakeDevs/status/2131452448049107359) · 11 Dec 23:43
- **ChatGPT Edu and Plus users get GPT-6.3 Astra (Plus has 3x the 6.2 usage).** Security researchers can also express interest in OpenAI's "Daybreak Blue" alpha for more capable models in security work. [OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/) · 12 Dec 00:30
- I found no new free API or GPU credit programmes for students announced in the window.

### Grok Bots
- **A curated list of the best Grok Bot resources (plugins, skills, wikis, videos, directories), alongside a thread of 11 tips collected from the team that built Grok Bot.** [X post (list), 18 likes](https://x.com/milesdeutscher/status/2131580806384767162) · 12 Dec 08:14 · [X post (11 tips), 130 likes](https://x.com/milesdeutscher/status/2131459762168775144) · 12 Dec 00:13
- **One prompt had a Grok Bot build and render a Blender scene through an MCP server, with every step visible in the console.** The post lists six open-source 3D repos to build your own (TRELLIS, Stable Fast 3D, Infinigen and others). [X post, 29 likes](https://x.com/0x_rody/status/2131431533210943581) · 11 Dec 22:20
- **A "Grok Bot office" setup: 15 bots on four floors (content, research, sales, ops), one office-manager bot, one-line status reports and approval cards.** The author says it uses about 6% of the weekly limit. [X post, 15 likes](https://x.com/mintzdev/status/2131450933972267397) · 11 Dec 23:37
- **Shared memory across tools: one memory space per project that Claude, Grok Bots and Cursor all read and write over MCP, so you can see which agent wrote a bad fact and roll it back.** [X post](https://x.com/identityonchain/status/2131380986525188472) · 11 Dec 19:00
- **Claim Keeper, a free Grok Bot template for home or auto insurance claims: it tracks the stage and what the adjuster promised, and drafts follow-ups for you to send.** [X post](https://x.com/CaliLumberJack/status/2131584849437663619) · 12 Dec 08:30
- **An audience audit: a creator had a Grok Bot team break down his last 30 days of posts and the bios of his 2,000 newest followers (about 1 in 5 are AI builders).** The four-step method is reusable for your own account. [X post](https://x.com/StickWithNate/status/2131592475039117507) · 12 Dec 09:00
- Left out: several "my Grok Bots made a month's pay overnight" trading posts, which read as promotion.

### Build idea of the day
**A "video-to-soundtrack" agent for Agent Stack 48 (online, closes 13 Dec 21:30).** Use **GPT-6.3 Astra's** new audio and video understanding through the Responses API to watch a short clip and write a mood-and-tempo brief. Then generate a matching track locally with **ACE Music v1 Flash** (8 GB GPU, HTTP API) and stitch the result with **LTX-Desktop**. Wrap the music step as an MCP server so any agent can call it, which fits Track 2 (tools for agents) and gives you a 60-second demo that's easy to judge.

### What the field is arguing about
- **Should open weights be traceable?** The TRACE Act thread (1,858 HN points), the OpenFace archive and a viral "seed every model now" post (346 likes) show developers preparing for restrictions. Artificial Analysis's data shows Chinese labs already pulling back from open launches. [X post (@sudoingX)](https://x.com/sudoingX/status/2131418736708206680) · 11 Dec 21:30 · [HN](https://news.ycombinator.com/item?id=50852005)
- **Benchmark score or cost per task?** Astra sits 1 point behind Fable 5.2 at about a quarter of the cost, and posts argue the cheaper model wins in practice. Others are tired of launch-day "look at this landing page" demos. Simon Willison asked whether the top three labs have one more release left in 2026. [X post (simonw), 165 likes](https://x.com/simonw/status/2131562604263014586) · 12 Dec 07:01
- **How much should agents refuse?** A user says Claude suspected him of removing DRM from Kindle books he owns and stopped working (371 HN points), and cryptographers want access to models the labs have restricted. [HN](https://news.ycombinator.com/item?id=50855390) · 11 Dec 22:06

### Worth reading in full
1. [Artificial Analysis on GPT-6.3 Astra](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence): an independent read of the launch, including where it got worse (hallucinations) and what persistent mode really buys you.
2. [Meta, PSIVal](https://go.meta.me/psival): the clearest design yet for evaluating agents over months instead of one task.
3. [Tufa Labs, ARC Prize 2026 post-training](https://tufalabs.ai/research/arc-prize-2026-post-training/): an honest RL post-mortem from a competition winner.
4. [Thinking Machines, Inkling 2 Mini Base](https://thinkingmachines.ai/news/inkling-2-mini-base/): a readable explainer on what base models are and why releasing one matters.
5. [ThePrint on India's draft AI regulation](https://theprint.in/india/governance/draft-paper-on-ai-regulation-govt-body-may-gather-intel-firms-cant-blame-ais-probabilistic-nature/3124298/): what Indian AI law may ask of builders, including open-weight models.

### Quiet accounts and what I couldn't open
- Quiet: @MistralAI (no posts). @karpathy posted only one repost (a Derek Thompson post on leisure). @huggingface posted 4 reposts (Inkling 2 Mini Base, Clef-2, a 99,086-photo public-domain newspaper dataset, Microduck). @OpenAI posted 7, all GPT-6.3 Astra. @AnthropicAI posted 2, launching the "Inside Anthropic" podcast (5,614 likes). @GoogleDeepMind posted once (CANOS). @AIatMeta posted 9 (the PSIVal thread and replies). @_akhaliq posted 12 (ACE Music v1 Flash and papers including Code as Pixels, A Simple World Action Model and LoopViM). @simonw posted 4 (GPT-6.3 Astra pelicans, end-of-year poll). @devpost posted 7 (QNX last call, PICO and Specs hackathon reposts). @GithubProjects posted 11 (LTX Desktop above, plus non-AI security and productivity tools and repeats). @trending_repos posted once (LangBot, already reported). @anurag_629 posted 4 (the Digital Minds Fellowship, an Anthropic code-review study and a Claude Duet note). @WeMakeDevs posted 11 (Winter Hacks, Voice AI Mixer and a recap of the Bharat Builds stop at DTU). @chinchoukou posted 24 trending explainers; all were repeats or non-AI except sf-skills.
- Release notes: llama.cpp b13159–b13171 (Vulkan support for the lightning indexer without fp16, an RPC security fix, RISC-V vector dot products), transformers v5.27.1 (fixes for Inkling 2), langgraph 1.3.3 (deprecates v3 event streaming) and LangChain partner packages (openai 1.8.9, anthropic 1.9.1, mistralai 1.2.1, fireworks 1.8.1). No new vLLM or Ollama releases in the window. Also worth knowing: Google says TensorFlow 2.22 will get only critical fixes and dependency updates from now on, and recommends other tools for new generative-AI work. [Google Developers Blog](https://developers.googleblog.com/whats-new-in-tensorflow-222/) · [HN](https://news.ycombinator.com/item?id=50860741) · 12 Dec 04:56
- Left out or flagged: the 99.9% ARC-AGI-3 claim above; two "$10,000" and "$150,000" hackathon posts by @0xjei_ that put the event link only in the comments and don't name the organiser; crypto-only hackathon winners.
- Couldn't open: Reddit (r/LocalLLaMA and r/MachineLearning returned a "Blocked" page, including the RSS feed), Product Hunt (Cloudflare check), VentureBeat (the feed returned an HTML page), the Microsoft AI blog feed (WordPress error), and most Unstop and HackerEarth event pages (they need JavaScript). I left out a HackerEarth "Hurix AI Builder Challenge" (closes 13 Dec) that I saw only on an aggregator. LinkedIn search returned only posts from before the window. Import AI, TLDR AI, the Google AI blog and NVIDIA's blog had no new items in the window. I didn't check Reuters or the xAI, Mistral, DeepSeek and Qwen blogs separately beyond their X accounts and news searches.

## Archive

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
