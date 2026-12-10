# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-10

## X Brief — Thursday 10 Dec 2026 (window: 9 Dec 09:00 → 10 Dec 08:56 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (285 posts pulled and ranked by engagement: 102 from the accounts, 183 from the searches), 74 X news stories from 9 news searches, and 15 posts opened in full; GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook); Hugging Face trending models, Spaces, datasets and Papers (9 and 10 Dec); the Hacker News front page, page 2 and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; TechCrunch, The Verge, The Decoder, Economic Times, Inc42, TorrentFreak, lab blogs and changelogs (OpenAI, Anthropic/Claude, Google, NVIDIA, Mistral, xAI, Qwen); Devpost, Unstop, Apart Research and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **OpenAI published real numbers on what a ChatGPT or Codex query costs the planet: a typical (median) query uses 0.33 watt-hours and 0.002 ml of data-centre water.** The average is much higher (2.9 Wh) because a few long agent jobs use a lot. It's the day's most-liked AI post (16,616 likes) and lands the same day Senator Hawley proposed a one-year pause on new data centres.
- **Open models keep closing in.** The UK AI Security Institute says Moonshot's open-weight Kimi K3.1 Pro now matches Claude Mythos 5 on its new hacking ranges, the first open model to get there. Ideogram released a 9B open image-editing model, and Upstage's Solar Mini 4.5 (34B total, 3B active) runs on one A100.
- **For you:** Apart Research's free online **Rogue AI hackathon** runs **11–13 Dec** ($10K prizes, $500 credits for everyone who joins). **Solar Mini 4.5** is 90% off until **15 Dec (UTC)**. **HackTheFashion Global'26** ($5,000, students only) is a good fit for today's image models and closes **1 Jan 03:30**.

### The one thing that matters most
**OpenAI measured how much electricity and water ChatGPT and Codex queries actually used in July 2026, from real requests and data-centre records.** A median query used 0.33 Wh (about 15 seconds of TV) and 0.002 ml of water at the data centre (a sesame-seed-sized drop). Counting the water used to make the electricity at US sites, the median is 0.91 ml, and emissions are 0.15 g CO₂e. Averages are much higher (2.9 Wh, 0.97 ml at the data centre, 11 ml including power generation, 1.5 g CO₂e) because a small share of long, demanding jobs like multi-step Codex runs pull the mean up. OpenAI says it's the first industry study to report both the water used at data centres and the water used to generate their power. ([OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use/) · [X post, 16,616 likes](https://x.com/OpenAI/status/2130769873542205743), 10 Dec 02:31 · [HN, 201 pts, 236 comments](https://news.ycombinator.com/item?id=50828791), 10 Dec 02:32). Why it matters to you: it gives you real per-query numbers for a sustainability slide or a "cost per task" metric, and the median-versus-average gap is a lesson in itself: agent-heavy apps cost far more than chat apps.

### AI news

#### Labs and models
- **OpenAI and Mazda had Astra agents design car parts inside Mazda's own tools (Siemens NX, HyperMesh, OpenFOAM).** Four teams of four agents working on the whole CX-5 found a design that a longer OpenFOAM simulation estimated at 9.3% lower drag. A crash-can design absorbed nearly twice the energy of the starting shape at the same peak force, all in simulation. It's a clear template for "agent + simulator" hackathon projects. [OpenAI](https://openai.com/index/mazda-openai-automotive-design-astra/) · [X post, 5,653 likes](https://x.com/OpenAI/status/2130698932653363576) · 9 Dec 21:49
- **Meta FAIR open-sourced the Universal Brain Model: one model that reads EEG, MEG, intracranial EEG, fMRI and fNIRS, pretrained on 113,000 hours of recordings.** The repo benchmarks it on NeuralBench's 74 tasks against other models and ships weights, tutorials and a demo. If you have access to a cheap EEG headset, this is a ready-made backbone for a brain-computer-interface hack. [GitHub](https://github.com/facebookresearch/universal-brain) · [HN](https://news.ycombinator.com/item?id=50832741) · 10 Dec 08:09

#### Products and APIs
- **Claude's async tools are now generally available on the Messages API: your app can answer a tool call with "status": "running" and send the result later, so Claude keeps working instead of waiting.** Add the wait_20261101 tool so Claude can pause when it has nothing else to do. It's in public beta on Claude Managed Agents and needs Opus 4.8 or newer. [Claude changelog](https://claude.com/changelog/async-tools-keep-claude-working) · 9 Dec
- **Anthropic also launched Explore (beta), a page where teams share Claude artifacts like dashboards and calculators, and anyone can browse a public one.** You can "Make your own" copy and tell Claude what to change. The public page isn't available in the EU or UK. [Claude](https://claude.com/resources/articles/explore-artifacts) · [TechCrunch](https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/) · [HN](https://news.ycombinator.com/item?id=50829443) · 10 Dec 03:20
- **Google is taking its Gemini agent for work global, with "minis": sub-agents that run under your own credentials across Workspace apps.** The same day, Meta brought its Muse agent to Messenger and Facebook. Every big lab now ships a mascot-style personal agent. [TechCrunch: Gemini minis](https://techcrunch.com/2026/12/09/google-launches-gemini-minis-cute-assistants-like-dots-and-muse-meant-to-help-you-with-work/) · 9 Dec 20:00 · [TechCrunch: Muse in Messenger](https://techcrunch.com/2026/12/09/as-google-launches-its-ai-agent-minis-metas-muse-comes-to-messenger/)

#### Funding and business
- **Exa, the search engine built for AI agents, raised a $500M Series D at a $7B valuation, led by Menlo Ventures.** That's three times its valuation of seven months ago, and it says it has passed $100M in annual revenue. It now also offers agents APIs for flight status, financial filings, transit data and business directories. [TechCrunch](https://techcrunch.com/2026/12/09/ai-search-startup-exa-raises-500m-at-7b-valuation-a-3x-bump-in-7-months/) · 10 Dec 00:41
- **Agent startups kept raising money.** Hercules (from the founder who sold Fig to Amazon) raised $41M to vibe-code internal business software. AgentPhone raised $4.5M to give agents phone numbers for SMS, iMessage, WhatsApp and calls, and says agents already make over a million calls and texts a day through it. World Mechanics raised $30M for interpretability research on robot AI. [TechCrunch: Hercules](https://techcrunch.com/2026/12/09/founder-who-sold-fig-to-amazon-raises-41m-to-bring-vibe-coding-to-businesses/) · 9 Dec 22:30 · [TechCrunch: AgentPhone](https://techcrunch.com/2026/12/09/agentphone-raises-4-5m-to-give-ai-agents-their-own-phone-numbers/) · 9 Dec 20:55 · [TechCrunch: World Mechanics](https://techcrunch.com/2026/12/09/world-mechanics-launches-with-30-million-to-peer-inside-the-ai-that-powers-robots/) · 10 Dec 02:47
- **Nvidia's delayed quarterly filing lists 11 risk factors (up from 3) and repeats that its internal financial controls "should no longer be relied upon".** [TechCrunch](https://techcrunch.com/2026/12/09/nvidia-just-issued-a-slew-of-new-warnings-about-problems-with-its-business/) · 10 Dec 06:08

#### Policy and courts
- **Music publishers' amended complaint says Dario Amodei admitted, in discovery, that he "approved obtaining LibGen by torrenting".** The publishers are trying to revive a direct infringement claim against him that a judge dismissed in November. [TorrentFreak](https://torrentfreak.com/anthropic-ceo-admitted-approving-libgen-torrenting-music-publishers-say/) · [HN, 720 pts](https://news.ycombinator.com/item?id=50826766) · 10 Dec 00:13
- **Senator Josh Hawley introduced the Moratorium on AI Data Centers Act: a one-year pause on new data centres and upgrades unless they meet five conditions, such as covering all utility costs.** It's the first such bill from a Republican. [TechCrunch](https://techcrunch.com/2026/12/09/senator-hawley-introduces-a-data-center-moratorium-bill-the-first-from-a-republican/) · 10 Dec 02:23
- **California opened its session with two frontier-AI bills: AB 1, the ASSURE Act, and SB 27.** They would put independent safety evaluators inside big labs, speed up incident reporting and give the state emergency powers to halt training. [Bauer-Kahan press release](https://bauer-kahan.asmdc.org/press-releases/20261207-assemblymember-bauer-kahan-introduces-ab-1-ai-safety-standards-uniform) · 7 Dec · [X news](https://x.com/i/trending/2130014639261941815) · 10 Dec 00:38

#### India
- **Kerala MLAs are using ChatGPT and Gemini to go through bills, and filed record numbers of amendments: 1,674 for the anti-ragging bill and 2,800 for the Private Universities Bill.** Sessions ran longer while officials reviewed them, and some AI-assisted changes were accepted. "AI for legislative review" is a ready-made civic-tech hackathon theme. [X news](https://x.com/i/trending/2130562183008567486) · 9 Dec 16:09
- **An RBI panel submitted a report on making India's financial sector quantum-safe.** It's the Indian side of this week's post-quantum push. [Inc42](https://inc42.com/buzz/rbi-panel-submits-report-to-make-indias-financial-sector-quantum-safe/) · time not shown

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Ideogram 4.6 Dev | Ideogram | 9B diffusion | Open weights. Free for non-commercial use and for companies under $1M annual revenue (gated on HF) | Step-by-step image edits that change only what you ask for: recolor, swap materials, fix lettering | [HF](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) · [X post](https://x.com/ideogram_ai/status/2130708995627507861) · 9 Dec 22:29 |
| Solar Mini 4.5 | Upstage | 34B total, 3B active | API (Upstage Console, OpenRouter). Self-hosting by arrangement | Runs on one A100 80GB in FP8. Upstage says it ranked first among models up to 100B on the Artificial Analysis Index (preview). 90% off until 15 Dec (UTC) | [Upstage](https://upstage.ai/blog/en/solar-mini-4-5) · [X news](https://x.com/i/trending/2130530144460902617) · 9 Dec 10:58 |
| Nanbeige4.3-3B | Nanbeige | 3B non-embedding (looped transformer) | Apache-2.0 | Scores 15 on the Artificial Analysis Index, the highest for any open model under 20B. A coding agent for an old laptop | [HF](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) · [X news](https://x.com/i/trending/2130620172893622361) · 10 Dec 01:55 |
| Universal Brain Model | Meta FAIR | Not stated | MIT (repo) | One model for five kinds of brain recording | [GitHub](https://github.com/facebookresearch/universal-brain) |
| Srota-Turn | Posted by @SurajPrasad527 | Not stated | Open weights (license not stated) | Turn-taking for voice agents: it judges whether a pause means "your turn", decides every 80 ms and runs on CPU. Reported cut-offs: 32% of pauses vs 74% for a silence timer | [X post](https://x.com/SurajPrasad527/status/2130789803218403668) · 10 Dec 03:50 |

### Benchmarks and leaderboards
- **AISI: Kimi K3.1 Pro performs comparably to Claude Mythos 5 on three new cyber ranges, the first open-weight model at that level.** Neither model finished the hardest range. AISI had estimated in July that open models trail the closed frontier by 4–7 months on offensive cyber tasks, and says that gap has broadly held while the capability level of open models has risen. [AISI](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) · [HN, 354 pts](https://news.ycombinator.com/item?id=50826435) · 9 Dec 23:54
- **Nanbeige4.3-3B's own model card says it beats every model up to 4B on all 41 of its benchmarks and leads larger 9B–15B models overall, across Claude Code and other harnesses.** One post quotes 67.85 on SWE-bench Pro. These are self-reported numbers. [X post](https://x.com/chasers24k/status/2130676558381879793) · 9 Dec 20:20
- **Arena published an interactive 2026 recap of its text, coding, image and video leaderboards.** It shows Gemini 4 Carbon at 1527 on text and Claude Fable 5.2 leading agent tasks. [X news](https://x.com/i/trending/2130752727168716802) · 10 Dec 04:41
- **Top Hugging Face papers of 9 Dec were about self-improving AI.** [RSI-Exam 1.0](https://huggingface.co/papers/2612.12838) (73 upvotes) tests whether agents can improve their working methods so the gains carry over to hidden inputs, and finds current agents mostly can't. [Armil](https://huggingface.co/papers/2612.11567) (74) independently verifies a model's optimizations to its own execution stack before adopting them. [ZGCM-1.5-27B](https://huggingface.co/papers/2612.09708) (74) is a fully open study of how far "benchmaxxing" in post-training gets you.
- **Samuel Colvin (Pydantic) built an independent registry of models with their performance, cost and speed.** [X post, 143 likes](https://x.com/samuelcolvin/status/2130597252359963107) · 9 Dec 15:05

### Trending repos and projects
@trending_repos picked magnitude (+1,585★ in 24 hours, 13,995 total), which was reported earlier ([X post](https://x.com/trending_repos/status/2130635635426038087), 9 Dec 17:38). All 18 of @chinchoukou's trending explainers were repeats (chrome-devtools-mcp, ruflo, openui, unsloth, basalt, Decepticon) or non-AI (helm, prettier, rancher). These are the new ones:

1. **[hindsightai/hindsight](https://github.com/hindsightai/hindsight)** (Python, 68,515★, +1,573★ today). Agent memory that learns: retain, recall and reflect, with 60+ integrations and an MIT license. Give a hackathon agent long-term memory of each user.
2. **[google-research/harness2](https://github.com/google-research/harness2)** (Python). Harness² runs your task several times with different prompts, memory, tools and skills, compares the runs, and keeps what helped, without changing model weights. Wrap your Codex or OpenCode agent in it and show it getting better over a demo. [X post, 343 likes](https://x.com/dr_cintas/status/2130516220386435552) · 9 Dec 09:43
3. **[MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)** (TypeScript, with TS and Python SDKs). MiniMax open-sourced its coding agent: a terminal agent, headless CLI, ACP server and the "Bunny" multi-agent coordinator, and it works with OpenAI, Anthropic and Gemini APIs. MiniMax's report claims it matched Claude Code's quality with 57% fewer tokens on the same M4 model. [X post](https://x.com/vishalsingh2972/status/2130510615852777929) · 9 Dec 09:21
4. **[anthropics/formal-math](https://github.com/anthropics/formal-math)** (Lean, 2,388★, +750★ this week). Machine-checked Lean 4 proofs that Anthropic published, including results on Riemann zeta zeros and faster 3SUM/APSP algorithms. Good reading if you want to try AI-plus-proof-assistant projects.
5. **[google/anneal](https://github.com/google/anneal)** (Rust). A formal verifier for Rust in Lean 4 that covers unsafe Rust and correctness properties beyond memory safety, given your program, a spec and a proof. Pair it with a coding agent that writes the proofs. [HN, 752 pts](https://news.ycombinator.com/item?id=50818064) · 9 Dec 09:00
6. **[monid-ai/monid](https://github.com/monid-ai/monid)** (TypeScript, 6,887★, +341★ today). "OpenRouter for agent tools": one key gives an agent 2,000+ tools from 72+ providers (search, scraping, enrichment, media generation). A shortcut for wiring many tools into a demo.
7. **[genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)** (TypeScript, 13,802★, +260★ today). A free, open-source office suite (Docs, Sheets, Slides, PDF) with a built-in AI agent. Fork it as the base for an AI productivity app.
8. **[ahmedkhaleel2004/gitdiagram](https://github.com/ahmedkhaleel2004/gitdiagram)** (TypeScript, 19,588★, +244★ today). Swap "hub" for "diagram" in any GitHub URL to get an interactive architecture diagram. Handy for understanding a repo fast before a hackathon.
9. **[BytePioneer-AI/codex-host](https://github.com/BytePioneer-AI/codex-host)** (TypeScript, 3,929★, +54★ today). A GUI for multi-agent coding with cross-harness delegation, multi-agent group chats and collaboration across machines.
10. **[CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP)** (Python, 12,701★, +47★ today). An MCP server that lets an agent operate a Windows computer.
11. **[maximhq/bifrost](https://github.com/maximhq/bifrost)** (Go, 10,324★, +18★ today). An open-source LLM, MCP and agent gateway with one OpenAI-compatible API for many models.
12. **[AienTech/dossier](https://github.com/AienTech/dossier)** (TypeScript, 5,731★, +18★ today). A self-hosted job-search app that writes tailored resumes and cover letters from your profile. Useful for internship season.
13. **Repo2RLEnv: 13,000+ verifiable RL environments for coding agents, built by 24 pipelines that turn PRs and repos into tasks.** [Hugging Face repost](https://x.com/huggingface/status/2130701435033542775) · 9 Dec 21:59
14. **TalkToFigma: an open-source MCP server that lets Cursor or Claude Code read and edit your Figma designs over a WebSocket.** [X post](https://x.com/GithubProjects/status/2130569656549425571) · 9 Dec 13:16
15. **AmphionLive, an open-source full-duplex voice agent (it can listen and talk at the same time).** [Paper](https://huggingface.co/papers/2612.13684) · [X post, 110 likes](https://x.com/_akhaliq/status/2130568982336061723) · 9 Dec 13:13

### Hackathons
Open, soonest deadline first (all new this brief):
1. **Rogue AI: Early Warning & Attribution Hackathon (Apart Research).** Tell rogue AI agents apart from human-steered ones, in three tracks: collect, simulate and attribute. **Online, free, 11–13 Dec.** A post says there's $10K in cash prizes, $500 in Adaption credits for everyone who joins, and a path into the Apart Fellowship for winners. I couldn't confirm the exact submission time on the page. [Event](https://apartresearch.com/r/8qnhzwvt/agent-attribution-2026) · [X post](https://x.com/BangDropID/status/2130709976729751708) · 9 Dec 22:33
2. **Klymb AI Hackathon 2026.** Online (Unstop). No cash prize is listed in Unstop's data. **Registration closes 18 Dec 17:00.** [Unstop](https://unstop.com/hackathons/klymb-ai-hackathon-2026-one-hackathon-two-ways-to-build-klymb-ai-1851398)
3. **Hackstead: Winterfest.** Online, $2,930 in prizes, Machine Learning/AI track. **Only students aged 13 to 18 can enter.** **Deadline 21 Dec 03:30** (20 Dec 4:00pm CST). [Devpost](https://hackstead.devpost.com/)
4. **ConstructEd 2026.** Online edtech hackathon, $500, open to any student, builder or entrepreneur, and AI coding agents are allowed. **Deadline 29 Dec 11:15** (28 Dec 11:45pm CST). [Devpost](https://constructed-2026.devpost.com/)
5. **Ingenium PRAGYAN'27 Hardware Hackathon (NIT Tiruchirappalli).** ₹1.5 lakh prize pool. Unstop lists it as online. **Registration closes 31 Dec 23:59.** [Unstop](https://unstop.com/hackathons/ingenium-pragyan27-hardware-hackathon-national-institute-of-technology-nit-tiruchirappalli-1847928)
6. **HackTheFashion Global'26.** Online, $5,000. Build on the sponsor's virtual try-on API: stylists, capsule wardrobes, "wear what you already own" tools. **Students only, above the age of majority. Deadline 1 Jan 03:30** (confirmed on the page). [Devpost](https://hackthefashion-global-26.devpost.com/)
7. **30-Day AI Agent Challenge (Ofpeople Foundation).** Online. Build a working AI agent and get it verified. No cash prize is listed. **Closes 7 Jan 00:00.** [Unstop](https://unstop.com/hackathons/30-day-ai-agent-challenge-build-a-working-ai-agent-get-it-verified-ofed-professionals-ofpeople-foundation-1850452)
8. **Interloop AI Hackathon.** In person, ₹1.8 lakh prize pool. **Closes 10 Jan 00:00.** [Unstop](https://unstop.com/hackathons/interloop-ai-hackathon-interloop-consulting-1842005)
- Also in Bengaluru: **WeMakeDevs × Bolna Voice AI Mixer**, a hands-on meetup where teams build voice agents with Bolna. [X post](https://x.com/WeMakeDevs/status/2130520314589192267) · 9 Dec 10:00

Winners:
- **Qodo Software Factory Hackathon (801 submissions from 17 countries):** 1st place went to "heap" by Joanne Binith, 2nd to "Agent PFP" by @camduncalfe and 3rd to "Commet" by Caden Cheong. [X post](https://x.com/QodoAI/status/2130675353114841514) · 9 Dec 20:16
- **HackIterate AI Research Hackathon:** a solo winner says they got an open-source world model to beat Google DeepMind's Genie 3 on the PlayWorld benchmark without changing any weights or training. [X thread](https://x.com/SquaredCubeRBX/status/2130612039827812378) · 9 Dec 16:04

### Student perks and credits
- **Solar Mini 4.5 is 90% off on Upstage Console and OpenRouter until 15 Dec (UTC).** It's a cheap long-document and coding model for a hackathon backend. [Upstage](https://upstage.ai/blog/en/solar-mini-4-5)
- **Everyone who joins the Rogue AI hackathon gets $500 in Adaption credits, according to the post** (see Hackathons).
- **PyCon US 2027's call for talk proposals closes 19 Dec.** A talk about a hackathon project is a strong line on a student CV. [PyCon blog](https://pycon.blogspot.com/2026/11/pycon-us-2027-call-for-proposals-now.html) · [X post](https://x.com/simonw/status/2130668383368818898) · 9 Dec 19:48
- **Google's Ultra pilot (9 Dec–9 Jan) gives Ultra subscribers a separate monthly allowance of Gemini 4 models in Amp, Hermes Agent, OpenCode and other third-party coding tools.** It's useful only if you already pay for Ultra. [X news](https://x.com/i/trending/2130785433642741762) · 10 Dec 07:07
- I found no new student-only credit programmes, fellowships or AI internships announced in the window.

### Grok Bots
- **A post says Tesla's 2026 holiday update lets you talk to your Grok Bots from the car, see each bot's status and have Grok send texts.** It's described as "rolling out soon" alongside FSD v15. I haven't confirmed it against Tesla's release notes. [X post](https://x.com/twinedon0/status/2130714093715697845) · 9 Dec 22:50
- **A 7-day system for using Grok Bot as more than a chatbot, as an X article.** [X post, 78 likes](https://x.com/0xRicker/status/2130665546152554659) · 9 Dec 19:37
- **Posts claim xAI published a set of free Grok Bot playbooks by department (sales, marketing, engineering).** I couldn't find the official page. [X post](https://x.com/mintzdev/status/2130607705425375388) · 9 Dec 15:47
- **A useful failure story: a paper-trading Grok Bot made zero trades for two days because its schedule was set one day at a time and nobody set Monday or Tuesday.** Check your routine schedules. [X post](https://x.com/omot57/status/2130819296704237615) · 10 Dec 05:48
- **One user runs Claude on a Mac mini as the orchestrator, with Grok Bots doing the work.** [X post](https://x.com/WorldlyReviewer/status/2130799905140858949) · 10 Dec 04:31

### Build idea of the day
**A "wear what you already own" stylist for HackTheFashion Global'26 (students only, closes 1 Jan 03:30).** Photograph your wardrobe once, then use **Ideogram 4.6 Dev** to make precise, step-by-step edits (recolor a shirt, swap a material, try a new colourway) that leave everything else untouched, and use the hackathon's virtual try-on API to show the outfit on you. Give the agent long-term memory with **Hindsight**, so it learns which suggestions you liked and stops repeating the ones you skipped. Ideogram's weights are free for non-commercial use and companies under $1M revenue, so a student demo costs nothing but GPU time.

### What the field is arguing about
- **Who gets to pick the internet's new locks?** Christopher Soghoian argues the post-quantum transition is urgent but shouldn't be steered by the NSA (822 pts on HN). It follows last week's Anthropic and OpenAI cryptography statements, and a new arXiv paper on quantum attacks against the elliptic-curve cryptography used by most cryptocurrencies drew 152 pts. [Essay](https://soghoian.net/blog/internet-needs-new-locks/) · [HN](https://news.ycombinator.com/item?id=50826306) · 9 Dec 23:46 · [Paper](https://arxiv.org/abs/2612.13694)
- **Should we take AI executives seriously?** An Ask HN thread drew 752 points and 706 comments, on the same day as the Amodei LibGen filing. [HN](https://news.ycombinator.com/item?id=50822944) · 9 Dec 19:53
- **Is AI's energy use a real problem?** OpenAI's small per-query numbers came out the same day as Hawley's moratorium bill, and TechCrunch asks whether AI's Jevons paradox is losing steam. [TechCrunch](https://techcrunch.com/2026/12/09/ais-jevons-paradox-may-be-losing-steam/)
- **Will the intelligence explosion come in 2027?** A LessWrong timelines update says it now looks that way (97 pts, 115 comments). [LessWrong](https://www.lesswrong.com/posts/f9PajMLmBYzmWzyDv/q3-5-timelines-update-looks-like-the-intelligence-explosion) · [HN](https://news.ycombinator.com/item?id=50822139) · 9 Dec 18:38

### Worth reading in full
1. [OpenAI, "How much water and electricity does AI use?"](https://openai.com/index/how-much-water-and-electricity-does-ai-use/): the first per-query numbers from a lab's own data centres, with a full technical report.
2. [AISI, "Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges"](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges): the best public measure of how far open models trail the frontier.
3. [Soghoian, "The internet needs new locks. Don't let NSA pick them"](https://soghoian.net/blog/internet-needs-new-locks/): a plain-language guide to the post-quantum fight.
4. [Anthropic, "Pretraining data can play a large role in misalignment"](https://alignment.anthropic.com/2026/pretraining-misalignment/): new alignment research on how pretraining data shapes model behaviour. ([HN](https://news.ycombinator.com/item?id=50830014), 10 Dec 03:58)
5. [RSI-Exam 1.0](https://huggingface.co/papers/2612.12838): a concrete benchmark for "can agents improve themselves?", useful context for Harness² above.

### Quiet accounts and what I couldn't open
- Quiet: @AnthropicAI and @karpathy (no posts in the window). @GoogleDeepMind posted once (Nano Banana 3 SVG output, already reported). @OpenAI posted 6 (the Mazda thread and the energy report). @MistralAI posted 2 replies. @AIatMeta posted 9 (Muse Ember 1.1 reposts and replies). @huggingface posted 13 reposts (Ideogram 4.6 Dev, Repo2RLEnv, a voice-agent release, post-quantum SSH on the Hub, a Qwen4-35B-A3B harness adapter). @_akhaliq posted 4 papers (WearAct, DreamLite2, AmphionLive, WorldRender) and a repost. @simonw posted 5 times (PyCon CFP, the PSF fundraiser, Datasette Agent running on local Qwen models). @devpost posted 4 (a JetBrains Air livestream, a QNX reminder, a repost and a reply). @GithubProjects posted 15, mostly non-AI (LarpCity, Flyoobe), a sponsored Dreamina/Hi3D thread, and repeats (icm-architect, Magnitude, Basalt). @trending_repos posted once (magnitude, a repeat). @chinchoukou posted 36 (18 explainers plus links, all repeats or non-AI). @anurag_629 posted 2 (database transactions, Anthropic's agent-building playbook). @WeMakeDevs posted 3 (Voice AI Mixer, two Winter Hacks reminders). Release notes: llama.cpp b13111–b13133 (Inkling 2 CUDA fusion, Vulkan MoE speedups, a Qwen4exp QKV fix), langchain-core 1.9.3 (raises IncompleteStreamError when a stream ends without a finish signal) and langgraph 1.3.1 (message-write performance). There were no new Ollama, vLLM or transformers releases in the window. Not repeated because already reported: Nano Banana 3, Muse Ember 1.1, Theta, Ergo, MFlashKV, Concept, SalesBench, Decepticon, magnitude, openui, chrome-devtools-mcp, Winter Hacks, QNX, Archil and the Codex student credits. Unconfirmed X rumours (GPT-6.3 Astra in Codex, Grok 4.8 "today", Claude Opus 5.6, a report that OpenAI is looking to replace Sam Altman) are left out.
- Couldn't open: Reddit (r/LocalLLaMA returned nothing, r/MachineLearning returned a non-JSON page), VentureBeat (429), Ars Technica (405), the Meta AI blog (400), the DeepSeek news page (404). Google's AI blog and the AI Studio changelog came back empty. Kaggle and DoraHacks are JavaScript-only. I didn't check Product Hunt or Reuters this run. TLDR AI, The Rundown and Ben's Bites only showed their archive pages. Hackathon prizes and deadlines for Unstop come from Unstop's listing data. Stars come from GitHub trending. Benchmark claims for Nanbeige4.3-3B, Solar Mini 4.5, Srota-Turn and MiniMax Code are self-reported.

## Archive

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
