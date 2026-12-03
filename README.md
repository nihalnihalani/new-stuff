# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-03

## X Brief — Thursday 3 Dec 2026 (window: 2 Dec 09:00 → 3 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (371 posts pulled and ranked by engagement, plus follow-up searches on lab and founder accounts, today's model launches, hackathon winners and student perks); GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) plus GitHub search for new repos; Hugging Face trending models, datasets, Spaces and Papers; the Hacker News front page and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph, transformers and TRL; The Verge, TechCrunch, The Decoder, Ars Technica, Latent Space, TLDR AI, The Rundown, Ben's Bites, Import AI, Simon Willison, lab blogs (OpenAI, Google, Hugging Face, NVIDIA) and Indian sources (Inc42, YourStory, AIM); Devpost, Unstop, lablab, Kaggle and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **The NSA told everyone to move to post-quantum cryptography immediately, and Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle backed it in a joint statement.** Cryptographer Filippo Valsorda reads it as "get off 256-bit elliptic curves" (P-256, X25519, Ed25519) after AI labs disclosed new findings. It was HN's #1 story of the day at 1,724 points.
- **Three models to know: Google's Gemini 4 Live (voice, more than 3× faster to first audio), Z.ai's GLM-5.4 (a "Loop Transformer" that runs its layers twice) and SubQ Savant (4M-token context at $0.10/$0.50 per million tokens).** For on-device and agent work, Ai2 released MolmoWeb 2 web agents (4B/9B/27B, open weights) and Meta released MobileLLM-R2 (2.5B, 30.9% on SWE-Bench Verified).
- **For you:** OfEd's free online Agent Engineering Hackathon (₹25k, with a prize for the best Tamil/Indic agent) takes registrations until **16 Dec**. Kiroween closes **5 Dec 03:30**. SubQ is giving its first 10K sign-ups $15 in free tokens.

### The one thing that matters most
**The encryption story stopped being a rumour and became a migration deadline.** The NSA advised operators to "immediately accelerate the transition to post-quantum cryptography" ([HN, 1,724 pts](https://news.ycombinator.com/item?id=50730738), 2 Dec 15:52). Filippo Valsorda's reading is that 256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) "are likely broken or significantly weaker than we thought". RSA and P-384 are only a stopgap, and ML-KEM and ML-DSA are where to move. The NSA now even endorses the hybrid X25519MLKEM768 key exchange because it's the most widely available. It also says the trigger was something "frontier SI companies" disclosed to the US government, and that these advances "do not present an immediate and widespread threat" ([Filippo's analysis](https://words.filippo.io/nsa-advisory/) · [HN, 623 pts](https://news.ycombinator.com/item?id=50734452), 2 Dec 19:24). Eight of the biggest AI and cloud companies then backed the guidance publicly ([joint statement on X](https://x.com/AnthropicAI/status/2128328091781226844), 3 Dec 08:48). For a student builder: update OpenSSH and your TLS libraries, prefer hybrid ML-KEM key exchange, and don't hand-roll ECC in hackathon projects. "PQC migration tooling" is also suddenly a real security-track idea.

### AI news

#### Security and policy
- **Perplexity published a postmortem on an autonomous AI hacker that spent days collecting credentials, then tried to take over its Amazon Bedrock account.** The attack used an open-source harness called Cairn, similar to Artex, and at least two other companies were targeted to get at frontier-model access. Keep your API keys out of repos and put spending caps on every provider account. [TechCrunch](https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/) · 3 Dec 00:59
- **Senator Bernie Sanders declared AI a "national emergency" on the Senate floor**, a day after Jensen Huang's 12-hour testimony on chip diversion to China. US regulation talk is getting louder, and that shapes which models and chips reach India. [TechCrunch](https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/) · 3 Dec 02:16

#### Labs and products
- **OpenAI reversed its plan to cut off Cursor, now SpaceX's Grok Build.** A new deal keeps OpenAI models, including Astra, in the product with "stronger protections" on how outputs are used. You won't lose GPT models in your editor. [X post](https://x.com/OpenAI/status/2128275305320399293) · 3 Dec 05:19 · [TechCrunch](https://techcrunch.com/2026/12/02/openai-reverses-cursor-cutoff-after-new-deal-with-spacex/) · 3 Dec 07:40
- **OpenAI's Dots background agents are now on ChatGPT Plus ($20/month) worldwide, including the EU and UK**, with a redesigned mobile app. Dots run on their own cloud computers and watch connected accounts read-only, reaching out when something comes up. They reached the EU before Meta Muse and Claude Duet. [X post](https://x.com/OpenAI/status/2128136924430991456) · 2 Dec 20:09 · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1048500/openai-chatgpt-dots-plus-mobile-redesign) · 2 Dec 19:51
- **Claude and OpenAI's models can now both run on-premises through AWS AI Factories.** Customers supply the power and floor space, and AWS runs the hardware. It's enterprise-only, but it shows where "private AI" jobs are heading. [Claude on X](https://x.com/claudeai/status/2128280613883162826) · 3 Dec 05:40 · [OpenAI on X](https://x.com/OpenAI/status/2128193948124619259) · 2 Dec 23:55 · [TechCrunch](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/) · 2 Dec 19:30
- **Anthropic followed up ~600 of ~2,000 surveyed Claude users six months later. How much they used AI said little about their wellbeing; how intentionally they used it mattered more.** The small drop in how capable people felt was steepest among 18–24-year-olds. [X post](https://x.com/AnthropicAI/status/2128191064435802542) · 2 Dec 23:44
- **AWS unveiled Trainium3SR, which pairs Trainium3 with a new SRAM chip.** Amazon says Ergo reaches up to 2,200 tokens/s on it, against 400+ on Trainium3. Cheap, fast open-model APIs are going to keep getting faster. [The Decoder](https://the-decoder.com/amazon-is-building-its-own-faster-ai-chips-while-still-planning-to-add-two-million-nvidia-processors-by-late-2028/) · 2 Dec 18:11

#### Money
- **Ora came out of stealth with $75M from Sequoia, Index and Bessemer (valued at $435M) to make websites usable by AI agents.** Andrew Ng and Aravind Srinivas are among the angels. "Agent-ready web" tooling is a fundable category. [TechCrunch](https://techcrunch.com/2026/12/02/sequoia-index-and-bessemer-back-oras-75m-bet-to-make-the-web-ready-for-ai-agents/) · 2 Dec 18:30

#### India
- **Jio and Accenture are each putting $240M into a joint venture to build autonomous enterprise AI for US and European companies.** Products will be tested inside Reliance's telecom, retail and energy businesses first, and operations start in mid-to-late 2027. [TechCrunch](https://techcrunch.com/2026/12/02/ambanis-jio-takes-aim-at-the-u-s-enterprise-ai-market-in-480m-venture-with-accenture/) · 2 Dec 18:31
- **Zoho Schools stopped admitting new students to its software development training, citing poor job prospects.** It's redirecting toward medical instruments, chip design and robotics. It's a blunt signal to pair coding with a domain. [Inc42](https://inc42.com/buzz/zoho-schools-halts-new-software-training-due-to-poor-job-prospects/) · 2 Dec 15:00
- **Sarvam published an MXFP8 attention kernel that stays causal during training and pre-fill.** On long-context runs it gave 4.9% more throughput and lower peak memory than BF16 attention. That's real low-level research from an Indian lab. [X post](https://x.com/SarvamAI/status/2128140529347219725) · 2 Dec 20:23
- **Eternal (Zomato's parent) opened its no-code agent builder Ether to all enterprises.** It's already used by 3,363 employees across 92 internal teams, with 1,100+ integrations. [Inc42](https://inc42.com/buzz/eternal-launches-enterprise-ai-platform-ether/) · 2 Dec 21:20

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Gemini 4 Live / Gemini 4 Live Translate | Google | not disclosed | closed (Gemini API, AI Studio) | More than 3× faster to first audio than 3.8 Live, optional thinking, 2,000+ voices, custom voice replication, proactive video. Translate covers 70+ languages | [X post](https://x.com/GoogleDeepMind/status/2128176059686248660) · 2 Dec 22:44 · [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) · [AI Studio post](https://x.com/GoogleAIStudio/status/2128177324956721495) · 2 Dec 22:49 |
| GLM-5.4 | Z.ai | ~750B per Databricks; reuses 28 layers twice per token | not stated in what I read | The first big "Loop Transformer": deeper reasoning without more parameters, now with image input, 1M context, 128K output. Same price as GLM-5.3, and on Mistral Cloud, Databricks, Modal and Vercel from day 0 | [X post](https://x.com/Zai_org/status/2127978422441767192) · 2 Dec 09:39 · [Docs](https://docs.z.ai/guides/llm/glm-5.4) · [Mistral on X](https://x.com/MistralAI/status/2128172448981885077) · 2 Dec 22:30 |
| SubQ Savant | SubQ | not disclosed (non-Transformer, per the maker) | closed API | 4M-token context at $0.10/$0.50 per M tokens, 386 tokens/s. It claims 92.6% on RULER at 4M and 66.4% on DeepSWE. Demand outran compute on day one | [X post](https://x.com/alex_whedon/status/2128158992551587996) · 2 Dec 21:36 |
| MolmoWeb 2 | Ai2 | 4B, 9B, 27B | open weights + training data; code Apache-2.0 | Visual web agents trained with RL on live sites. The 27B completes 46.0% of hard Odysseys tasks (Claude Opus 4.6 is reported at 44.5%) and refuses 95.5% of harmful requests | [X post](https://x.com/allen_ai/status/2128163475713106245) · 2 Dec 21:54 · [HF blog](https://huggingface.co/blog/allenai/molmoweb2) · [GitHub](https://github.com/allenai/molmoweb) |
| MobileLLM-R2 | Meta | 2.5B | not stated on the paper page | Reasoning plus tool use on a phone: 30.9% on SWE-Bench Verified (Qwen3.5-2B gets 15.6%) and 3.0 GiB of memory at 32K context when quantized. Base, post-trained and quantized checkpoints plus the recipe are released | [X post](https://x.com/_akhaliq/status/2128233841693503762) · 3 Dec 02:34 · [Paper](https://huggingface.co/papers/2611.39870) |
| Ming-Image-0.2-Design-Layer | Ant Ling (inclusionAI) | not stated | MIT | Splits flat images into editable RGBA layers, for example separating character parts for 2D rigging | [X post](https://x.com/AntLingAGI/status/2128099860029259904) · 2 Dec 17:41 |

Also: llama.cpp [b12938](https://github.com/ggml-org/llama.cpp/releases/tag/b12938) (3 Dec 08:08) adds Amazon Ergo support, and [b12937](https://github.com/ggml-org/llama.cpp/releases/tag/b12937) (07:50) speeds up Drama 3 streaming audio. [transformers v5.25.1](https://github.com/huggingface/transformers/releases/tag/v5.25.1) (2 Dec 23:00) is a patch release. vLLM, Ollama, LangChain, LangGraph and TRL had no releases in the window.

### Benchmarks and leaderboards
- **Microsoft's Freehand harness (a ~200-word prompt, one bash tool, self-edited memory and a cost meter) had the top score and the lowest cost in all 11 settings it tested**, across Terminal-Bench 4, OSWorld 2.1 and others with GPT-6 Astra, Opus 5.5 and Gemini 4 Carbon. Against each model's own harness it scored 5.1 points higher at 49% lower cost. With weaker models, the first-party harnesses win again. It's the #1 paper on HF Papers today. [Paper](https://huggingface.co/papers/2612.02442)
- **ServiceNow's EVA-Bench now tests voice agents in 9 languages (all 213 scenarios).** It catches errors English tests miss: letters and digits that sound alike, verb gender agreement (including Hindi) and Hindi-English code-switching. [HF blog](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual) · 2 Dec 20:36
- **Google DeepMind's new MultiVerse benchmark tests trustworthy tool use when you hand off real-world tasks.** (A repost by @GoogleDeepMind.) [X post](https://x.com/GoogleDeepMind/status/2128087112587370863) · 2 Dec 16:51
- **Ergo matches GPT-6.1 Terra's score but uses about 13× the output tokens, per Vibe Leaderboard.** Cheap per token isn't always cheap per task. [X post](https://x.com/vibeleaderboard/status/2128181281124941982) · 2 Dec 23:05

### Trending repos and projects
GitHub trending was again mostly repeats. Claude-BugHunter is still #1 ([@trending_repos](https://x.com/trending_repos/status/2128098950595092827): +1,593★ in 24h, 32,463 total, 2 Dec 17:38), followed by superpowers, CLI-Anything and minimind ([@chinchoukou](https://x.com/chinchoukou/status/2128051597129494751), 2 Dec 14:30). These are the new ones:
1. **[wrong-nebula/forma](https://github.com/wrong-nebula/forma)** (Rust, 1,283★, GPL-3.0, created 2 Dec 23:39). A ~1.7 MB pure-Rust stand-in for headless Blender, built for AI agents, with a CLI, WASM build and MCP server for 3D modelling and booleans. Let your agent design printable parts or game props from a prompt.
2. **[microsoft/FreeHand](https://github.com/microsoft/FreeHand)** (MIT). The minimal agent harness from the benchmark above, with terminal, web and desktop UIs. Swap it in for your hackathon coding agent and compare cost per task. [Paper](https://huggingface.co/papers/2612.02442)
3. **[allenai/molmoweb](https://github.com/allenai/molmoweb)** (Python, 622★, Apache-2.0). MolmoWeb 2's agent, evals and full SFT+RL training code, with 62K web trajectories. Fine-tune a browsing agent for one site, such as your college portal.
4. **[the-open-engine/zeroshot](https://github.com/the-open-engine/zeroshot)**. Makes Claude Code and Codex pass independent review and tests before merge. Add it to a team repo so agent PRs can't grade their own homework. [X post](https://x.com/GithubProjects/status/2127969006246404450) · 2 Dec 09:02
5. **[CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)**. Connects MCP-capable AI clients to the Unity Editor so prompts can build scenes, edit C# scripts and run tests. A fast route to a game-jam entry. [X post](https://x.com/GithubProjects/status/2128165057637105887) · 2 Dec 22:01
6. **[mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts)** (TypeScript, 5,988★, MIT). A Claude skill that makes animated story shorts (2D characters in a 3D world) with three.js and Remotion. Make explainer videos for your project demos without paying for a video model. [X post](https://x.com/0xFifth/status/2128151192664482005) · 2 Dec 21:05
7. **[sdras/badumching](https://github.com/sdras/badumching)** (JavaScript, 75★, Apache-2.0). Sarah Drasner's weekly productivity app, open-sourced, with lots of WebMCP features. A clean reference if you want to expose your own web app to agents. [X post](https://x.com/sarah_edo/status/2128128768531161122) · 2 Dec 19:36
8. **[itsthecsguy/ratchet](https://github.com/itsthecsguy/ratchet)** (Rust, 373★, MIT). Turns CLAUDE.md, AGENTS.md and SKILL.md guardrails into deterministic, type-checked rules across coding-agent harnesses. Enforce "never touch .env" for real.
9. **[NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot)** (Python, 444★). Honeypots that "hack the hacking agent back". It's timely after the Perplexity postmortem, and a ready-made security-track demo.
10. **[capture0x/redwitness](https://github.com/capture0x/redwitness)** (Python, 112★, AGPL-3.0). An AI pentesting platform for prompt injection, jailbreaks, data leaks and poisoned MCP tools in LLM apps, RAG and agents. Run it on your own chatbot before demo day.
11. **[zellige-ai/basinkv](https://github.com/zellige-ai/basinkv)** (Python, 124★). Sparse KV-cache serving with bounded VRAM for llama.cpp, SGLang and vLLM V1. Fit longer contexts on a student GPU.
12. **[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)** (TypeScript, 760★, Apache-2.0). Project management for teams that work with coding agents: the board is Markdown in your repo, with a CLI and web board for people and MCP for agents. Useful for coordinating a 4-person hackathon team plus agents.
13. **[antfu/img-auto-parallax](https://github.com/antfu/img-auto-parallax)** (TypeScript, 770★, MIT). A drop-in `<img>` web component that adds on-device depth and parallax to any photo. Cheap polish for a portfolio or landing page.
14. **Hugging Face's TRL now supports on-policy distillation for agents**, where a small agent practices in your RL environments while a larger one teaches. It's a path to a cheap specialist agent. (A repost by @huggingface.) [X post](https://x.com/huggingface/status/2128045481821684114) · 2 Dec 14:05

### Hackathons
Open, soonest deadline first (IST):
1. **Kiroween (Devpost), last call.** $100K, online, new projects built with Kiro. Due **Sat 5 Dec 03:30** (4 Dec 2:00 PM PT). You need a public repo with `/.kiro` at the root, a demo under 3 minutes and a write-up. [X post](https://x.com/devpost/status/2128215642675540380) · 3 Dec 01:22
2. **OfEd Agent Engineering Hackathon 2026 (OfPeople Foundation, non-profit).** Free, fully online, national, for engineering students in teams of 1–4. Build an agent with tools, memory and guardrails, write a small eval set, and show a before-and-after score within 48 hours. ₹25,000 in cash (₹10k/6k/4k), plus ₹2,500 each for the best Tamil/Indic-language agent and the best social-impact agent. Register by **16 Dec 00:00**. The event ends 23 Dec. [Unstop](https://unstop.com/hackathons/ofed-agent-engineering-hackathon-2026-data-evals-optimisation-build-and-measure-ai-agents-ofpeople-foundation-1840412)
3. **Winter Data Science Hackathon (Gradient Learnings).** Online, open to all, solo or pairs. You get a real dataset on 2 Jan for end-to-end analysis and dashboards. ₹50,000 cash (₹30k/15k/5k) plus ₹1 lakh in kind. Register by **3 Jan 12:00**. [Unstop](https://unstop.com/hackathons/winter-data-science-hackathon-gradient-learnings-1839499)
4. **Cloud9 × JetBrains: Sky's The Limit.** $25,000 in cash plus GDC trips and tickets. Submissions close **13 Jan 00:30** (12 Jan 11:00 AM PT). [X post](https://x.com/devpost/status/2128172345911087257) · 2 Dec 22:30. JetBrains will build a tool live with JetBrains Air next Wednesday ([session post](https://x.com/devpost/status/2128172345550336326), 2 Dec 22:30).

Still open from earlier briefs: Reddit Game of the Day ($35k, 8 Dec), Genisys MNIT (10 Dec), AWS MSP AI ($64k, 11 Dec), lablab Agent Stack 48 (11–13 Dec), QNX ($50k, 15 Dec), Kaggle's Humanity's First Exam tasks (15 Dec), Codegeist ($120k, 22 Dec), BuildSetu (25 Dec), Clone Hackathon (30 Dec), Twilio Voice AI ($30k, 26 Jan) and PICO Space ($50k, 1 Feb).

**Winners**
- **AWS re:Invent Agent Dash:** Nine Lives placed 2nd out of 69 solo builders. The winners tab has every project. [X post](https://x.com/zackria/status/2128123883064885465) · 2 Dec 19:17
- **Cairo University AI hackathon, EGP 100,000:** FrienDoc, built by two medical interns and four computing students, turns a patient's account in Egyptian Arabic into consultation notes and suggests what the doctor should ask next. [X post](https://x.com/KareemFarid/status/2128044984750473500) · 2 Dec 14:03
- **AI for Church Hackathon track winners:** What Stuck (Best Ministry Impact), Threshold (Church Operations & Admin) and Apologist Academy, which lets you practise hard faith questions with an AI sceptic and a coach (Outreach & Evangelism). [What Stuck](https://x.com/MystiqueMide/status/2128062747791298881) · 2 Dec 15:14 · [Threshold](https://x.com/0xPlutoniumz/status/2128101063844630825) · 2 Dec 17:46 · [Apologist Academy](https://x.com/apologist_ai/status/2128158410440847549) · 2 Dec 21:34
- **Cambridge × Arcade AI hackathon, Game Tech track (solo):** the same builder also tested a voice AI receptionist on 21 caller scenarios and passed all 132 checks. [X post](https://x.com/surya_prasanth_/status/2128216046872166563) · 3 Dec 01:23
- **A Hyderabad CS student's SkyClear** (drone flight clearance with an AI assistant) won 1st place at a 24-hour hackathon. [X post](https://x.com/nikhilkumar29p/status/2128152158914892027) · 2 Dec 21:09 · [repo](https://github.com/saimanoharigodavarty/SkyClear)

### Student perks and credits
- **SubQ Savant:** the first 10K sign-ups get $15 in free tokens (150M in / 30M out). That's enough to stress-test a 4M-token context on a big codebase. [X post](https://x.com/alex_whedon/status/2128158992551587996) · 2 Dec 21:36
- **Exa:** students can apply for $100 in search-API credits through the Exa for Startups form. No deadline is shown. [Exa](https://exa.ai/startups)
- **Tavily student plan:** 4 months of the Project plan free (4,000 API credits a month) if you verify with a student email or ID. It was re-verified on 2 Dec. [that.promo](https://that.promo/tavily-student-plan)
- **IndiaAI Fellowship reminder:** up to ₹1 lakh (UG) or ₹2 lakh (PG), plus up to ₹1 lakh for international conferences. The extended deadline is **15 Dec**. [X post](https://x.com/Ritanshu347/status/2128006252307640445) · 2 Dec 11:30
- **Cornell Tech PhD:** Pratyush Maini is recruiting PhD students, while arguing that most people shouldn't do an AI PhD in 2027. Read it before you apply anywhere. [X post](https://x.com/pratyushmaini/status/2128166439844806914) · 2 Dec 22:06

### Grok Bots
- **Someone went through all 11,708 community Grok Bots to see which ones people save.** Bots that protect you or build other bots win. Dr. Eggbot, which designs Grok Bots for you, leads with 19,912 saves, followed by Spam-Call Scrubber (16,056) and a 20-lesson Grok Bot Tutorial (10,246). [X post](https://x.com/maestrooth/status/2128198124732551575) · 3 Dec 00:12
- **Grok Build added OpenAI's GPT-6.2 Astra and Sol next to Grok 4.5**, and a SpaceXAI engineer showed how she runs 60+ Grok Bots like a company (a Chief of Staff, 3 PMs, then workers). [X post](https://x.com/0xmollymoon/status/2128288203824156818) · 3 Dec 06:10. Before you switch, one user notes that OpenAI models in Grok Build need Premium or above and bill at API list price ($8/$40 for Astra, $2/$10 for Sol), so set a usage limit first. [X post](https://x.com/just_v3ra/status/2128301851837620412) · 3 Dec 07:04
- **One person's team of Grok Bots negotiates in Chinese with a manufacturer** to deliver building materials, across language and time zones. [X post](https://x.com/BrandonMBlum/status/2128299493561090104) · 3 Dec 06:55
- **A community directory now lists 12,533+ Grok Bots**, so you can find what's already built before you build your own. [X post](https://x.com/BrianRoemmele/status/2128188784944861465) · 2 Dec 23:35
- **A dinner-planner bot** plans the week, prices the grocery list at two stores and fills your pickup cart, then stops so you check out yourself. [X post](https://x.com/everyprompt_/status/2127975489541206251) · 2 Dec 09:27

### Build idea of the day
**A Tamil/Hindi voice help-desk agent with a real eval set, for the OfEd Agent Engineering Hackathon.** Build the voice layer on Gemini 4 Live through the Gemini API (more than 3× faster first audio, 70+ languages through Live Translate), and let it answer college-office questions, such as fees, exam dates and scholarship status, using tools. The hackathon scores you on measuring and improving, so base your eval set on EVA-Bench's multilingual failure types: letters and digits that sound alike, verb gender agreement and Hindi-English code-switching. Then show the before-and-after score. Add a MolmoWeb 2 (4B) step that reads answers off your college website, and aim for the ₹2,500 Best Tamil/Indic-language agent prize on top of the main ₹10k. Register before 16 Dec 00:00 IST.

### What the field is arguing about
- **Should labs release their "secret" internal models?** Dwarkesh Patel argues that Dario Amodei's proposed waiting period before using a new model to build the next one should also require the model to be released externally. [Essay](https://www.dwarkesh.com/p/no-internal-external-gap) · [HN, 588 pts](https://news.ycombinator.com/item?id=50735572) · 2 Dec 20:28
- **Do harnesses matter, or does the bitter lesson eat them?** "The bitter lesson ate your AI factory" hit HN the same day Freehand showed a near-empty harness beating Codex, Claude Code and Gemini CLI with frontier models. [Essay](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/) · [HN, 352 pts](https://news.ycombinator.com/item?id=50727922) · 2 Dec 11:52
- **Is GLM-5.4's loop "free depth" or just slower?** Zhipu admits to "marathon thinking" loops, and sceptics say the depth is paid for in wait time. [X post](https://x.com/arlo_agentic/status/2128290624944095595) · 3 Dec 06:20
- **Converts and holdouts.** George Hotz now says AI beats him at specific coding tasks, six months after calling coding agents a costly mistake. On the same day, Eugen Rochko's "Objections to 'AI'" drew 471 points on HN. [The Decoder](https://the-decoder.com/famed-hacker-george-hotz-admits-ai-is-now-smarter-than-he-is-six-months-after-calling-coding-agents-a-costly-mistake/) · 3 Dec 02:07 · [Rochko](https://eugenrochko.com/robots) · [HN, 471 pts](https://news.ycombinator.com/item?id=50729515) · 2 Dec 14:34

### Worth reading in full
1. [Filippo Valsorda, "What to Make of the NSA Advisory"](https://words.filippo.io/nsa-advisory/): the clearest explanation of what to migrate, in what order, and which stopgaps are acceptable.
2. [Freehand paper](https://huggingface.co/papers/2612.02442): concrete evidence on when a minimal harness beats a vendor's own coding agent, and when it doesn't.
3. [MobileLLM-R2 paper](https://huggingface.co/papers/2611.39870): an open recipe for a 2.5B agent model trained on about 1/30 the tokens of comparable models.
4. [EVA-Bench goes multilingual](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual): a checklist of the ways voice agents fail outside English, including Hindi.
5. [OpenAI, "The demand for frontier intelligence"](https://openai.com/index/the-demand-for-frontier-intelligence): business requests to large reasoning models tripled in seven months.

### Quiet accounts and what I couldn't open
- Quiet: @AIatMeta and @karpathy (no posts in the window). @huggingface posted only 4 reposts and @_akhaliq mostly papers and reposts. @simonw posted 3 times (a Datasette Charts video), @trending_repos once, @anurag_629 twice (a Python quiz and an Ergo take), and @WeMakeDevs mostly thank-you replies. The hackathon-winners search was thin (4 matches), so I ran a broader winners search.
- Couldn't open: the NSA press release itself (403, so I used Filippo's write-up, which quotes it), Reddit (r/LocalLLaMA and r/MachineLearning, 403), Product Hunt (403) and VentureBeat (429). Google's and DeepMind's blog feeds returned nothing for the window, so I read the Gemini 4 Live post directly. Not checked this run: Reuters and DoraHacks. Ben's Bites and Import AI had no new issue in the window.

## Archive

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
