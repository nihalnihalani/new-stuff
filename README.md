# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-11-30

## X Brief — Monday 30 Nov 2026 (window: 29 Nov 09:00 → 30 Nov 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (391 post results pulled, ranked by engagement); GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) plus GitHub search for new AI repos; Hugging Face trending models, datasets, Spaces and daily papers; the Hacker News front page and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, TechCrunch, VentureBeat, Ars Technica, The Decoder, CyberScoop, Simon Willison, Import AI, Latent Space, Ben's Bites, The Rundown, lab blogs (OpenAI, Anthropic, Google, NVIDIA, Microsoft, Hugging Face) and Indian sources (Inc42, ThePrint); Devpost, Unstop, Kaggle, MLH, DoraHacks, lablab and LinkedIn (via web search) for hackathons; student-perk searches. It was the end of a US holiday weekend, so no major lab shipped a model. All times are IST.

**TL;DR**
- **The "an AI lab broke cryptography" rumour peaked, and none of it is verified.** 21 cryptographers set up a review group whose statement hasn't been published yet, and Elon Musk claimed an RSA-2048 break without evidence. Scott Aaronson says the expected result is theoretical and won't endanger deployed systems.
- **If you use Google Antigravity's free quota, watch out.** Since agy 1.5.17, running a custom agent uses 4× the Gemini quota, and a maintainer says that's on purpose. The workaround is to put your instructions in AGENTS.md or skills.
- **New hackathons to enter:** the online Sovereign AI Hackathon (offline, on-device models) opens registration today and closes 5 Dec. The Cloud9 × JetBrains esports-tools hackathon has $25,000 in cash. Entrepreneurs First's India AI-infra programme closes its first round on 14 Dec.

### The one thing that matters most
**Wait for primary sources before you believe the AI-crypto story.** A 21-member Cryptography Incident Review Group, including Dan Boneh, Matthew Green and Vinod Vaikuntanathan, posted a "forthcoming statement". An Anthropic engineer shared it, then said it was independent and "not an announcement" ([The Decoder](https://the-decoder.com/a-21-member-cryptography-panel-is-preparing-a-statement-as-signs-mount-that-ai-labs-cracked-a-theoretical-barrier/), 30 Nov 00:34). An MIT workshop also quietly renamed its "Understanding the Anthropic results" panel to "Discussion" ([commit](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3)). Musk's RSA-2048 claim comes with no factored keys or method ([Ticker](https://tickernews.co/elon-musks-rumours-about-ai-lab-cracking-rsa-2048-remain-unproven/)). For a builder there's nothing to change yet. Keep using standard libraries, and read the statement itself when it comes out rather than the threads about it.

### AI news

#### Labs and models
- **A new legal benchmark shows no model can reliably do real corporate legal work.** GPT-6.2 Astra fully passed only 1.7% of tasks. Gemini 4 Neon leads on partial credit (41.3%), and GPT-6.2 Sol beats Claude Fable 5.2 at a small fraction of the cost per task. Picking a cheaper model can be the better trade for legal or document-heavy hackathon tracks. [X post](https://x.com/aitoolboxguy/status/2127192146604364087) · 30 Nov 05:35
- **GPT-6.2 Astra identified the artist of an anonymous 1808 sketchbook in 22 minutes.** A historian confirmed it with a travel diary, though historians are split on what it means for their field. Archive search and research agents look like a strong project area. [The Decoder](https://the-decoder.com/ais-22-minute-archive-find-has-historians-wondering-whether-their-math-moment-has-arrived/) · 29 Nov 15:44
- **Mistral's Managed Agents are in public preview, with a walkthrough video.** It covers what an agent is made of, building one with the Agents SDK, and a Mistral Large 4 agent fixing a critical security flaw. It's a free tutorial if you want a non-US agent stack. [X post](https://x.com/MistralAI/status/2126964391413252367) · 29 Nov 14:30
- **Perplexity's and Cloudflare's small "decision models" inherit China bias from Qwen, according to Hirundo.** Hirundo released patched versions of 17 models. If you build routers or guard models on Qwen bases, test them for this. [Hirundo](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias) · 29 Nov 21:08

#### Products, tools and security
- **Google Antigravity charges 4× quota for custom agents.** The issue was closed as intended behaviour. Running without `--agent` and putting instructions in AGENTS.md or GEMINI.md avoids the multiplier. [GitHub issue](https://github.com/google-antigravity/antigravity-cli/issues/1890) · [HN, 617 pts](https://news.ycombinator.com/item?id=50686688) · 29 Nov 16:16
- **The "Google account banned for Gemini use" scare turned out to be fraud signals.** The poster's update blames a dormant account plus an activated trial gift, not Antigravity use. Keep a backup of anything important that lives in one Google account anyway. [HN, 561 pts](https://news.ycombinator.com/item?id=50687973) · 29 Nov 19:31
- **TrojanMaxxing: Claude agents backdoored vision-language models by editing weights directly, with no training.** An invisible visual trigger activates the backdoor. It's one more reason to download weights only from sources you trust. [arXiv](https://arxiv.org/abs/2611.27425) · [HN](https://news.ycombinator.com/item?id=50689903) · 29 Nov 22:42
- **Black Friday was the biggest day yet for AI shopping agents, according to Stripe.** Agent transaction volume was 36% above the previous record, and some single purchases went past $10,000. Agentic commerce is now a real hackathon theme. [The Decoder](https://the-decoder.com/some-shoppers-let-ai-agents-spend-more-than-10000-on-black-friday-stripe-data-shows/) · 29 Nov 16:42

#### Business and policy
- **Jensen Huang testifies before Congress this week.** There's a closed House session on Tuesday and a public Senate Banking hearing on Thursday, covering chip smuggling and spy allegations. Separately, four DOJ cases trace $974M of Nvidia chips to China ([AI Lately](https://ailately.com/articles/chip-smuggling-route-to-china)). [The Verge](https://www.theverge.com/ai-artificial-intelligence/1046023/jensen-huang-scheduled-to-testify-before-congress-this-week) · 29 Nov 22:13
- **Authors allege NVIDIA seeded pirated books over BitTorrent and shared them with Adobe.** The claim is in an amended class-action complaint. Where training data comes from is still a legal minefield. [TorrentFreak](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) · 29 Nov 21:54

#### India
- **Rocket, a Gujarat-based rival to Lovable and Replit (formerly DhiWise), shuts down on 31 Dec.** Investors cancelled a round, and revenue discrepancies were reported in due diligence. If you built anything on Rocket, export your code and data now. [TechCrunch](https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/) · 29 Nov 21:06
- **Inc42's Sunday roundup covers agentic commerce and the week's Indian funding.** I could only read the headline, not the body. [Inc42](https://inc42.com/buzz/the-agentic-commerce-catch-22-weekly-funding-rundown-more/) · 30 Nov 08:00

### New models and weights
No big-lab release in the window. Small open releases:

| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Verre-26B-A3B-Preview-1129 | Moeru AI | 26.4B total / 3.4B active, 1M context, vision | open weights (full, GGUF, LoRA) | Personality-focused post-train that drops in for Inkling-2-Mini | [blog](https://blog.moeru.ai/introducing-verre/) |
| KLM-1.6-Chat | MinimaLabs | 99M | Apache-2.0 | Tiny hybrid (Gated DeltaNet-2 + attention) with tool calling and 32K context, plus a browser demo | [HF](https://huggingface.co/MinimaLabs/KLM-1.6-Chat) |
| Inkling-2-Mini-3D-Coder | ccore | LoRA on 26.4B | Apache-2.0 | Writes standalone Three.js scenes with 34.7% fewer output tokens; trained on Thinking Machines' free Tinker | [HF](https://huggingface.co/ccore/Inkling-2-Mini-3D-Coder) |

Also: llama.cpp b12847 adds MiniCPM5 MoE support, and b12853–b12855 apply `--json-schema` through the chat template and return timings on the Anthropic-style endpoint. [release](https://github.com/ggml-org/llama.cpp/releases/tag/b12847)

### Benchmarks and leaderboards
- The legal-work benchmark above is the main new result: GPT-6.2 Astra fully passed 1.7% of tasks, and Gemini 4 Neon leads on partial credit. [X post](https://x.com/aitoolboxguy/status/2127192146604364087)
- No verified leaderboard move otherwise. BenchLeader's changelog lists Gemini 4 Neon at 98.0 on GameBench 2 (xhigh), with no date. [BenchLeader](https://www.benchleader.com/changelog)

### Trending repos and projects
GitHub's trending pages were nearly all repeats of repos already briefed (Claude-BugHunter, superpowers, CLI-Anything, last30days and others). These are new AI repos from 13–28 Nov that are gaining stars. Star counts are totals. One warning: a wave of copy-paste "Free Windows X" repos with about 1.5k stars each looks star-farmed and possibly malicious, so skip them.

1. **[mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)** (Python, 2,853★). Runs 20 Claude Code "testers" in parallel on iOS simulators and Android emulators on GitHub's free runners, looking for broken flows and layout or accessibility bugs. You could add free AI QA to your hackathon app as a CI job.
2. **[agy-fast](https://github.com/INK-Q/agy-fast)** (TypeScript, 2,755★). An MCP accelerator plugin for Google Antigravity that claims 34% fewer LLM turns and 31% less quota. It's timely given today's quota change, so measure the claim yourself.
3. **[safe-anything](https://github.com/erkamyaman/safe-anything)** (Rust, 883★). A security reviewer for your code and your agent: 110 rules, 9 languages, shipped as an MCP server, Claude Code plugin and GitHub Action. You could add a security gate to any repo in minutes.
4. **[open-artifact](https://github.com/JimLiu/open-artifact)** (TypeScript, 801★). Model-agnostic "artifacts" (slides, UI designs, whiteboards, sheets, dashboards) saved locally as plain files. You could build a Claude-artifacts-style workspace on any model.
5. **[PiBot](https://github.com/w01fb0ss/PiBot)** (TypeScript, 748★). A local-first desktop "agent team" with group chats, computer use, browser, MCP, routines and approvals, on macOS, Windows, Linux and Android. It's a base for a personal ops agent with approval gates.
6. **[agent-sim](https://github.com/Developing-Gamer/agent-sim)** (Rust, 645★). Runs iOS simulators for AI agents on Linux. You could test iOS apps with agents without owning a Mac.
7. **[tinybrain](https://github.com/logitcai/tinybrain)** (Python, 559★). A small LM built from scratch in PyTorch: open 60B-token dataset, tokenizer, MoE model, and every stage from pretraining through RL. It could be a template for a from-scratch Indic small model.
8. **[Nexus](https://github.com/ysunyang4/Nexus)** (TypeScript, 518★). A local execution layer for web AI, local LLMs and MCP agents: 332 capabilities through 3 meta-tools, with memory and rollback. You could give a web chatbot safe local tools.
9. **[shrink-anything](https://github.com/EL4CTEO/shrink-anything)** (Rust, 452★). An agent deletes dead code, dependencies and assets, and keeps each cut only if your tests still pass. Run it on an old project before a demo.
10. **[agent-desktop-fleet](https://github.com/CodeGeek04/agent-desktop-fleet)** (Go, 211★). Runs many lightweight sandboxed Linux desktops (microVMs) for agents on your own machine, with MCP tools and a live console. You could run parallel computer-use agents on a laptop.
11. **[Persistent-Agent](https://github.com/langchain-samples/Persistent-Agent)** (Python, 189★). An official LangChain sample of an always-on, goal-driven agent with memory, browser use and playbooks it runs on its own. It's a ready starting point for "always-on assistant" tracks.
12. **[open-robotics-plugin](https://github.com/eust-w/open-robotics-plugin)** (Python, 156★). Robotics agent skills (MuJoCo, perception, planning, sim2real) for Claude Code, Codex, Gemini CLI and Cursor. You could do sim-first robotics projects with a coding agent.
13. **[lumreels](https://github.com/lumtekvn/lumreels)** (Python, 138★). Text to vertical video in 100+ styles: the AI codes each scene in HTML, SVG or WebGL and renders a 9:16 MP4 with music and voice. It exposes MCP, CLI and REST, so you could auto-generate launch reels for a project.
14. **OpenBitFun** (via @GithubProjects). An open-source desktop app for running agent tasks on your own computer and checking on them from your phone, on Windows, macOS or Linux. You could build a remote "agent monitor" for long jobs. [X post](https://x.com/GithubProjects/status/2127077903653568713)
15. **Front-End Checklist** (via @GithubProjects). 386 frontend rules that an MCP-capable agent can check a component or live URL against, covering accessibility, performance, SEO and security. Use it as a pre-submission audit for a web project. [X post](https://x.com/GithubProjects/status/2127013976466927843)

### Hackathons
**Open, soonest deadline first**
1. **[LaunchPad Hacks](https://launchpad-hacks.devpost.com)**: online and beginner-friendly, open to students in all countries. $300 cash, the rest in-kind. Deadline **5 Dec, 03:30**.
2. **Sovereign AI Hackathon (InferenceEx × Nion)**: online and open to anyone. Build small models that work with no network, on a phone, including models for African languages. Registration runs **30 Nov to 5 Dec**, results come 10 Dec, and prizes are certificates, credits and startup perks. [X post](https://x.com/ayakthechad/status/2126962359465869372)
3. **[SafeSpace Hacks](https://safespace-hacks.devpost.com)**: online, safety and security theme, students in all countries, $280. Deadline **10 Dec, 03:30**.
4. **[Taskforge](https://taskforge.devpost.com)**: online, accessible productivity tools, students in all countries. Deadline **11 Dec, 03:30**.
5. **[AI Agent Development & Enhancement Hackathon (Proton Solutions)](https://unstop.com/hackathons/ai-agent-development-enhancement-hackathon-proton-solutions-1829674)**: on Unstop, online, no cash listed, 229 registered. Ends **14 Dec, 00:00**, per Unstop's listing; I didn't open the event page.
6. **[Kaggle: Enveda CASMI 2026, molecule ID from mass spectra](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra)**: online ML for chemistry. Deadline **15 Dec, 05:29**.
7. **[InteractUp Nexus National Hackathon](https://unstop.com/hackathons/interactup-nexus-national-hackathon-interactup-1828645)**: on Unstop, online, India, ₹50,000. Ends **31 Dec, 00:00**, per the listing.
8. **[NOC Zero: Learn. Build. Fix. (IIT Madras)](https://unstop.com/hackathons/noc-zero-learn-build-fix-iitm-1834785)**: on Unstop, in person in Chennai. Registration closes 1 Jan and the event ends 4 Jan, per the listing.
9. **Cloud9 × JetBrains Hackathon**: $25,000 cash. Build esports scouting or draft tools for VALORANT and League of Legends, or a fan mini-game, in any JetBrains IDE with official GRID data. Each category pays $6,000 to the winner and $2,000 to the runner-up, with a $1,000 bonus for the best AI-workflow story. Deadline **13 Jan, 00:30** (12 Jan, 11:00 AM PT). [X post](https://x.com/HackListHQ/status/2127070082362708012)
10. **[Kaggle: Generalist Gaming Agent](https://www.kaggle.com/competitions/generalist-gaming-agent)**: build an agent that plays games it hasn't seen before. Kernel-only submissions, 5 prizes, 718 teams. Deadline **2 Mar 2027, 05:29**. The details come from Kaggle's list API because the page was rate-limited.

Also open: [HACKRISE'26](https://hackrise-26.devpost.com) (college teams, ₹1,000, 31 Jan, 17:00) and [AI CodeStorm 2026](https://unstop.com/hackathons/ai-codestorm-2026-proton-solutions-1826401) (Unstop, ends 31 Jan).

**Winners**
- **Vietnam's first National Youth AI Innovation Competition**: 359 teams and a 6-hour hackathon final. First prizes went to AI4Youth (a high-school team from Da Nang) and Vika (Foreign Trade University). [vietnam.vn](https://www.vietnam.vn/en/lan-dau-tien-t-u-doan-to-chuc-cuoc-thi-sang-tao-tre-quoc-gia-ve-ai)
- **A team won its Dash0 track at a 24-hour hackathon in Munich** with a 200-rule tool that translated 516 monitoring dashboards between providers in about 3 seconds, using agents that shared a central system. [X post](https://x.com/Henryxli2007/status/2126994580457329150)
- **Global AI Hackathon 2026 (Geek Room, sponsored by Bifrost and Tavily) wrapped up**: 3,000+ participants from 60+ countries and 450+ projects. The winners weren't named in the post. [X post](https://x.com/geek__room_/status/2126971182037844430)

### Student perks and credits
- **Entrepreneurs First, Bangalore**: ₹3.6 lakh to start an AI-infra company, then up to $250,000 in investment. No co-founder needed if you've built a compiler, database or kernel. Full time and in person from Feb 2027. The first round closes **14 Dec**. [X post](https://x.com/anurag_629/status/2127230639199887733)
- **Def-Space Advanced Gen AI Internship, Batch 2 (BSERC)**: a training internship on Gen AI and agents, with 4 live sessions from 5 to 20 Dec. Register by **3 Dec**. [ai.bserc.org](https://ai.bserc.org/ai-internship)
- **IndiaAI AIKosh notebooks**: free A100 GPU notebooks, 5 GB for up to 4 hours on demand, or 20 GB for up to 22 hours with approval. The post is from October but hasn't been in a brief before. [LinkedIn](https://www.linkedin.com/posts/indiaai_aikosh-testimonies-activity-7512740745099866112-YUuu)
- **Thinking Machines' Tinker**: free LoRA fine-tuning for Inkling 2 Mini, according to the 3D-Coder model card linked in the models table.

### Grok Bots
- @AlexFinn put "Grok Bot" on his list of things to master in 2027, next to agent swarms and running local AI. [X post](https://x.com/AlexFinn/status/2127218587203141975)
- @ConnorTalksAI is polling followers on the best 24/7 AI agent: Grok Bot, Meta Muse, ChatGPT Dots or Claude Duet. [X post](https://x.com/ConnorTalksAI/status/2127217713403527663)
- Skipped: crypto-trading "GrokBot made me $4,000" posts and copy-paste Elon hype threads.

### Build idea of the day
**An offline field assistant for the Sovereign AI Hackathon.** Start from MinimaLabs' KLM-1.6-Chat, a 99M-parameter model with tool calling and 32K context that already runs in a browser demo. Wrap it as an offline, phone-first helper that calls a few local tools (a unit converter, a notes store, a form filler) with no network. Add a small "it still works in airplane mode" eval to show the judges. Registration opens today and closes 5 Dec, and you can submit as many times as you like before then.

### What the field is arguing about
- **Is the AI-crypto break real?** Hacker News and cryptographers mostly say "theoretical, wait for the paper". Rumours on X ran far ahead of the evidence. [HN, 288 pts](https://news.ycombinator.com/item?id=50691466)
- **AI-generated bug reports are swamping maintainers.** Donald Knuth has paused new error reports on his books because LLM-assisted reports arrive faster than he can read them, and most are repeats. [X post](https://x.com/anurag_629/status/2127060530779091071)
- **Is "coding solved"?** Simon Willison told Lenny's Podcast the skill that's fading is typing code, while judgement, trade-offs and security still matter. [blog](https://simonwillison.net/2026/Nov/29/lennys-podcast/) · [X post](https://x.com/simonw/status/2127200261739618540)
- **GitHub trending is turning into software for agents rather than people.** Over half of today's list is tools for AI agents. [X post](https://x.com/jawestenberg/status/2126959170704588951)

### Worth reading in full
1. [TrojanMaxxing (arXiv)](https://arxiv.org/abs/2611.27425): agents edit model weights directly to plant backdoors, which matters for anyone downloading open weights.
2. [Stable Gated DeltaNet-2](https://huggingface.co/papers/2611.34051): why long-context training of a popular linear-attention architecture blows up, and the fix. It's the architecture KLM-1.6 uses.
3. [The Decoder on the cryptography review group](https://the-decoder.com/a-21-member-cryptography-panel-is-preparing-a-statement-as-signs-mount-that-ai-labs-cracked-a-theoretical-barrier/): the most careful summary of the rumour so far.
4. ["Claude and I found a dwarf planet candidate"](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate): a hands-on account of AI-assisted science, including the bug the model caught.
5. [Self-hosted software development factory](https://kudmitry.com/articles/self-hosted-software-development-factory/): how one developer runs agents around the clock on a home box.

### Quiet accounts, and what I couldn't open
- **Quiet (no posts in the window):** @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @huggingface, @_akhaliq, @karpathy, @devpost. @chinchoukou (32 posts) and @trending_repos covered only repos already briefed. @WeMakeDevs posted only the Toggle Wars final-day reminder, which was covered yesterday.
- **Skipped as old or repeats:** NVIDIA's Qwen3.8-27B-NVFP4-QAD (on Hugging Face since 4 Nov), the Qwen3.8-27B super adapter, ERNIE-5.5-Flash and Claude-BugHunter.
- **Couldn't open:** Reddit (r/LocalLLaMA, r/MachineLearning), Product Hunt (Cloudflare challenge), Reuters, the DoraHacks API, Kaggle competition pages (rate-limited), and the Inc42 article body. lablab listed no current events, and TLDR AI had no issue for 29 or 30 Nov.

## Archive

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
