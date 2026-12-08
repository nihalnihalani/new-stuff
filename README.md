# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-08

## X Brief — Tuesday 8 Dec 2026 (window: 7 Dec 09:00 → 8 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (211 posts pulled and ranked by engagement: 69 from the accounts, 142 from the searches), plus 100 more from 4 follow-up searches on top AI posts, India AI, student perks and open hackathons, and 12 posts opened in full; GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook); Hugging Face trending models, Spaces, datasets and Papers; the Hacker News front page, page 2 and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, TechCrunch, The Decoder, Ars Technica, Simon Willison, Latent Space, Import AI, Ben's Bites, lab blogs (OpenAI, Anthropic, Google, Hugging Face, NVIDIA, DeepMind, Mistral, xAI, Qwen), Epoch AI, Reflection, and Indian sources (Inc42, Economic Times, PTI); Devpost, Unstop and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **Cohere released Transcribe 2 (2B) and Transcribe 2 Nano (450M) as open weights under Apache-2.0, and says the 2B is now the most accurate open model on Hugging Face's Open ASR Leaderboard (4.39% English WER).** It adds word-level timestamps, automatic language detection and a "clean" mode, and transformers v5.27.0 already supports it. It was the day's most-liked AI launch on X (6,057 likes).
- **Anthropic mathematician Levent Alpöge says he and an anonymous colleague, "heavily heavily using Claude", have results on abc, Vojta, effective Mordell and more.** No proof is out yet: the released files are 41 Lean statements with `sorry` placeholders. Separately, TechCrunch says a non-public Nvidia–Beijing deal over Mellanox networking helped DeepSeek work around US chip limits, and OpenAI, Microsoft, Nvidia and Notion committed to "Interoperable Context" standards for agents.
- **For you:** **Higgsfield RUN:TIME** (48-hour AI film contest, $500K pool) ends **9 Dec 17:29**. **FutureGPT × Be4Breach** (free, online, AI + cybersecurity, ₹10,000) takes registrations until **14 Dec**, and the **Archil Holiday Hackathon** ($100 credit for every entrant) closes **15 Dec 13:29**.

### The one thing that matters most
**A free, commercially usable speech-to-text model that beats paid APIs now runs on your laptop.** Cohere's Transcribe 2 family is two open-weight models: a 2B-parameter conformer encoder-decoder and a 450M "Nano" built for the edge, both trained from scratch on 14 languages (English, major European languages, Mandarin, Japanese, Korean, Vietnamese and Arabic). Cohere reports 4.39% WER across the seven English sets on the Open ASR Leaderboard (1.87 points better than its March model and 3.45 points better than Whisper large-v3), 2.55% across six European languages, and 5.22% for Nano, which it says beats ElevenLabs Scribe v3 and Mistral's Voxtral Mini Transcribe 3 on English. It also reports results on Monsoon en-IN, a conversational Indian-English set, and claims the 2B runs at over 8,700× real time. New features: word-level timestamps, automatic language detection, and verbatim or cleaned-up transcripts. The weights are on Hugging Face, there's a free rate-limited API key, and dictation apps like Superwhisper and Handy already support it ([Cohere blog](https://cohere.com/blog/transcribe-2) · [X post, 6,057 likes](https://x.com/cohere/status/2129946885452615697) · [HN, 280 pts](https://news.ycombinator.com/item?id=50799662), 7 Dec 20:01). Simon Willison ran both on his Mac the same day and had Claude build a web app that adds live transcription ([X post](https://x.com/simonw/status/2130056958887780487), 8 Dec 03:18). Why it matters to you: meeting-notes, lecture-search and voice-agent projects no longer need a paid transcription API. One catch for India: Hindi and other Indian languages aren't among the 14, so it's best for English (including Indian English) audio.

### AI news

#### Models, tools and research
- **Ant Group's inclusionAI put Ling-3.2-flash's weights on Hugging Face under MIT: 560B parameters, 25B active, native text, image and video input, 1M-token context.** The card reports 72.1% on DeepSWE and 92.1 on OmniDocBench 1.5 (self-reported). The FP8 checkpoint is about 575 GB, so it needs a server node, not a laptop, but you can still use it through hosted APIs. [Hugging Face](https://huggingface.co/inclusionAI/Ling-3.2-flash) · [OrcaRouter write-up](https://www.orcarouter.ai/blog/ling-3-2-flash-open-weights) · 7 Dec
- **Hugging Face added a native "Containers" repo type: an OCI registry next to your models that only re-pushes the chunks that changed, with pulls "typically 4x+ faster than other registries".** vLLM and PyTorch beta-tested it in CI. Ship your hackathon demo's Docker image next to its model. [X post](https://x.com/Thom_Wolf/status/2129985173005492675) · 7 Dec 22:33
- **Hugging Face released a ~$10 recipe for training a "harness adapter": a LoRA that teaches a frozen local model your coding agent's tool loop, cutting wasted reasoning tokens by up to 38–59%.** Adapters ship for 6 harnesses on Inkling 2 Mini and Qwen4-35B-A3B and export to GGUF. [HF blog](https://huggingface.co/blog/harness-adapters-for-all) · [X post](https://x.com/ben_burtenshaw/status/2129964790738981033) · 7 Dec 21:12
- **Reflection finished pretraining Beam 2, an 839B-parameter MoE (39B active) trained on 30.7T tokens, and says it beats every other open-weight base model it tested on held-out perplexity.** There are no weights yet: midtraining and post-training are still under way. Reflection also calls for an independent standard for perplexity comparisons. [Reflection blog](https://reflection.ai/blog/pretraining-beam2) · [X post](https://x.com/saiitoshii/status/2130067199817658373) · 8 Dec 03:59

#### AI and maths
- **Levent Alpöge (Anthropic) says that a couple of days after his GRH result, he and an "anonymous-for-now colleague" obtained abc over number fields, effective Roth, effective Mordell, Vojta and more, "heavily heavily using Claude".** He says it "will be out soon". For now there's only a statements archive: alphaXiv's summary notes it contains 41 Lean statement files with `sorry` placeholders and no proofs. Treat it as a claim until a proof appears. [X post, 9,576 likes](https://x.com/__alpoge__/status/2130080183470411888) · [alphaXiv summary](https://www.alphaxiv.org/abs/2612.abc-vojta-announced-results) · [HN](https://news.ycombinator.com/item?id=50802204) · 8 Dec 04:51
- **Kim Morrison (Lean) writes that the smooth 4D Poincaré conjecture "has apparently just succumbed to the AIs" and is false.** One of the two proofs has a Lean proof and one doesn't yet, so he started a blueprint repo and invites people to point their AIs at it. If you know some Lean, this is real open-source maths you can contribute to. [Blog](https://kim-em.github.io/blog/2026-12-5-the-smooth-4d-poincar-conjecture-is-apparently-false/) · [HN, 148 pts](https://news.ycombinator.com/item?id=50794140) · 7 Dec 17:23

#### Chips, policy and platforms
- **TechCrunch reports that Nvidia's non-public 2020 agreement with China's market regulator, a condition of buying Mellanox, kept Mellanox's networking tech out of the US and helped DeepSeek link export-approved H800s with InfiniBand to train V3.** CBS News first reported the link, and Nvidia didn't comment. It's background for the export-control fight below. [TechCrunch](https://techcrunch.com/2026/12/07/nvidias-secret-deal-with-beijing-regulators-helped-chinese-ai-labs-catch-up/) · [CBS News](https://www.cbsnews.com/news/nvidia-secret-agreement-china-jensen-huang/) · 8 Dec 02:53
- **OpenAI, Nvidia, Microsoft and Notion committed to "Interoperable Context" standards, so an agent's skills, plugins and instructions can move between platforms.** They'll adopt and extend MCP, AGENTS.md, Agent Skills and Agent Plugins, and write new standards where none exist. Building on those formats now is a safe bet. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect) · 7 Dec 23:56
- **Dario Amodei says an investor made "mafia-style" threats in 2024 to push Anthropic to oppose SB 1047 outright.** He listed five measures Anthropic will back and wrote that neither Anthropic nor the US industry should pause unilaterally, though he'd back a verifiable global pause that included China. [The Decoder](https://the-decoder.com/anthropic-ceo-amodei-says-an-investor-used-mafia-style-threats-to-fight-state-safety-rules/) · [X post, 2,528 likes](https://x.com/DarioAmodei/status/2129780817027379486) · 7 Dec 09:01
- **Tesla and SpaceX, which owns the Grok maker, called off their merger talks over valuation.** [HN, 324 pts](https://news.ycombinator.com/item?id=50794287) · 7 Dec 17:42

#### India AI
- **Indian AI startups raised $1.6B from January to September 2026, up 96% from $822M, per Tracxn, even as the number of rounds fell 42%.** One post notes that's still only about 0.4% of the $383.5B raised for AI worldwide in the same period. Fewer, bigger cheques means it's harder for a student startup to raise a first round, so revenue and real users count for more. [PTI](https://www.ptinews.com/story/business/india-ai-funding-nearly-doubles-to-usd-1-6-billion-in-jan-sept-2026-tracxn/4286403) · [X post](https://x.com/pankajkumar68/status/2130127727470821800) · 7 Dec
- **HCLTech is in talks to set up a $500M (about ₹4,650 crore) fund for AI, semiconductor and deeptech startups, ET reports.** [Economic Times](https://economictimes.indiatimes.com/tech/artificial-intelligence/exclusive-hcltech-plans-to-set-up-500-million-fund-for-ai-deeptech-startups-sources/articleshow/136504075.cms) · 7 Dec
- **TCG's Cortex Datacenters signed an MoU with Maharashtra to invest over ₹60,000 crore in AI data-centre campuses in the Mumbai region and Pune: 510+ MW, with phase one due by September 2028.** [Inc42](https://inc42.com/buzz/cortex-to-invest-%E2%82%B960000-cr-to-build-ai-data-centres-in-maharashtra/) · 8 Dec

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Transcribe 2 / Transcribe 2 Nano | Cohere | 2B / 450M | Apache-2.0 | #1 open model on the Open ASR Leaderboard (self-reported 4.39% English WER), with word timestamps and auto language detection. Supported in transformers v5.27.0 | [HF](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) · [Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) · 7 Dec |
| Ling-3.2-flash | inclusionAI (Ant Group) | 560B total, 25B active, 1M context | MIT | An MIT-licensed frontier-scale multimodal MoE. Too big to self-host on student hardware | See Models, tools and research above |
| Beam 2 Base | Reflection | 839B total, 39B active | Not released yet | Pretraining done. Weights come after post-training | See Models, tools and research above |
| BIT-1 (Brain Intent Transformer) | Setu Labs | 1.72M | Not stated | An EEG foundation model small enough to run on the device that records the signal. Setu Labs says it ranks #1 (blended) on 20 NeuralBench tasks | [X post](https://x.com/joshidivyaratna/status/2129998914283786719) · 7 Dec 23:28 |

### Benchmarks and leaderboards
- **Epoch AI: Gemini 4 Carbon, Gemini 4 Neon and Claude Fable 5.2 are the first models to learn substantially from practice on EBR-bench, its board-game benchmark.** After eight practice games, Carbon went from 11.2 to 18.4 objectives, about 80% of the median human's gain. Epoch warns the benchmark is close to saturating, since top models already score 15–18 out of 21 without practice. [Epoch AI](https://epoch.ai/data-insights/ebr-bench-learning-from-practice) · 7 Dec
- **Cohere's Transcribe 2 tops the Open ASR Leaderboard for open models (English and multilingual) and the Far-Field ASR Leaderboard, per Cohere.** Its CHiME-6 WER (13.26%) is 38% lower than ElevenLabs Scribe v3's. All of these numbers are Cohere's own (see the lead).
- **ORGWorld tests whether an agent can do a full nine-hour simulated workday: 56 company environments, each with nine business systems, a handbook and 15 simulated colleagues.** It's one of the top papers on Hugging Face this week (85 upvotes). [HF Papers](https://huggingface.co/papers/2612.04464)
- **AppliedResearch-bench gives coding agents up to 12 hours, no internet and no correctness feedback on 34 synthetic science and engineering tasks.** A post cites GPT-6.2 Astra at 38.9%, nearly double Claude Fable 5.2's 21.5%. [Zavo](https://zavo.ai/appliedresearch-bench) · [X post](https://x.com/saiitoshii/status/2130035650657169885) · 8 Dec 01:54
- **Today's top Hugging Face paper is Vidu S3 (87 upvotes): real-time 1080p character, editing and code-driven game models on consumer GPUs.** The authors say weights roll out from 7 December. [HF Papers](https://huggingface.co/papers/2612.05429)

### Trending repos and projects
@trending_repos named Niko1221/Strata repo of the day (2,847★ in 24 hours) and stablyai/orca repo of the week (15,240★ in a week). Both were reported earlier ([X post](https://x.com/trending_repos/status/2129925895544565941), 7 Dec 18:38 · [X post](https://x.com/trending_repos/status/2129910807488020705), 7 Dec 17:38). All 12 of @chinchoukou's explainers were repeats (Strata, bitcoin, OpenWorker, oMLX, basalt, Infisical, chrome-devtools-mcp, icm-architect, Unsloth, OpenUI, wacrm, Decepticon), as were magnitude (+1,026★ today) and Decepticon (+684★). These are the new ones:

1. **[tt-a1i/archify](https://github.com/tt-a1i/archify)** (JavaScript, 105,635★, +712★ today). An agent skill for Claude Code, Cursor and Codex that turns an idea, plan or codebase into an interactive diagram: 10 diagram types, architecture diagnosis, story videos and PR walkthroughs. Use it to make the architecture slide for your hackathon pitch.
2. **[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)** (JavaScript, 32,297★, +124★ today). Turns any website into a CLI that an AI agent can drive through your logged-in browser. Useful for automating a portal that has no API (only for your own accounts).
3. **[jaredpalmer/kev](https://github.com/jaredpalmer/kev)** (Python, 10,484★, +184★ today). A family of small "decision models" built on Qwen3.5/3.8 that you can train and run yourself. It fits the "cheap decision model" idea in Satya Nadella's essay (below): fine-tune one to route or classify inside your agent instead of calling a frontier model.
4. **[agentvivekkumar/dontbemichael](https://github.com/agentvivekkumar/dontbemichael)** ("Don't Be Michael"). An open-source desktop app where an AI office manager routes your email and admin work to a small office of specialist Claude Code agents, no code needed. A template for a multi-agent "personal ops" demo. [X post, 502 likes](https://x.com/GithubProjects/status/2129907278086344845) · 7 Dec 17:24
5. **[mnfst/llm-gateway](https://github.com/mnfst/llm-gateway)** (Manifest LLM Gateway). One OpenAI-compatible endpoint for your API keys, subscriptions and local models, routing each query to the right model with fallback. Put free and local models behind one URL for your project. [X post](https://x.com/GithubProjects/status/2129949307541610760) · 7 Dec 20:11
6. **[ffroliva/gflow-cli](https://github.com/ffroliva/gflow-cli)** (Python, 1,705★, +111★ today). An MCP server and CLI for Google Flow, so Claude Code, Cursor or VS Code can generate Veo 3.1 videos and Nano Banana or Imagen images. Handy for demo videos, or for the Higgsfield-style film contests.
7. **[langbot-app/LangBot](https://github.com/langbot-app/LangBot)** (Python, 19,887★, +338★ today). A production-grade platform for agentic chat bots across messaging apps, with knowledge bases and plugins. A fast way to put your agent in a chat app.
8. **[google-labs-code/design.md](https://github.com/google-labs-code/design.md)** (TypeScript, 29,721★, +60★ today). A spec for describing a visual identity to coding agents in one DESIGN.md file. Pair it with yesterday's "LLM UI smells" so your UI doesn't look generic.
9. **[datawhalechina/hello-agents](https://github.com/datawhalechina/hello-agents)** (Python, 89,272★, +309★ today). A tutorial (in Chinese) on building agents from first principles. Browser translation works well enough to follow the code.
10. **[atharhive/niti](https://github.com/atharhive/niti)** (Niti, नीति). A fully local AI agent for Indian CA firms that drafts tax computations from Form 16s and bank statements, with the CA approving everything. The builders want CAs to test it, so it's a good India-specific project to contribute to. [X post](https://x.com/AlakaDass/status/2129960197095616814) · 7 Dec 20:54
11. **[relithlab/appkin](https://github.com/relithlab/appkin)**. A self-hosted AI Android app builder: describe an idea, and it researches competing apps, designs screens, writes the code and hands you an APK (549★ this week, per the post). [X post](https://x.com/HenryPengu/status/2129927179375182262) · 7 Dec 18:43
12. **[FrickHazard/typescript-riemann-hypothesis](https://github.com/FrickHazard/typescript-riemann-hypothesis)**. A theorem prover written entirely in TypeScript's type system. A fun way to learn how proof checkers work. [HN](https://news.ycombinator.com/item?id=50802686) · 8 Dec 06:00
13. **[speakrail/speakrail](https://github.com/speakrail/speakrail)** (Show HN). Turns Qwen into an interactive voice agent. Swap in Transcribe 2 for the listening side. [HN](https://news.ycombinator.com/item?id=50797080) · 7 Dec 21:54
14. **[Hugging Face training agents course](https://huggingface.co/learn/training-agents-course)**. A new free course on how models are post-trained to work as agents, with hands-on exercises. Units 1–3 are live. [X post, 553 likes](https://x.com/SergioPaniego/status/2130013975836553621) · 8 Dec 00:28

### Hackathons
Open, soonest deadline first (IST):
1. **Higgsfield RUN:TIME.** A 48-hour AI filmmaking contest with a $500,000 pool: 5 winners get $50,000 each and 50 more get $5,000. It runs 7 Dec 17:30 → **9 Dec 17:29**, online, with no entry fee. [X post](https://x.com/heymhk/status/2129812370776363505) · [Guide](https://socialscion.ai/higgsfield-runtime-hackathon-guide/)
2. **FutureGPT × Be4Breach Online Hackathon (AI + Cybersecurity).** Free and online. You register with your approach (1–14 Dec), the top 100 are picked on 15 Dec, they build on 16–17 Dec, and the top 10 pitch on 20 Dec. One winner takes ₹10,000. Pre-trained models and free APIs are fine. Register by **14 Dec**. [LinkedIn](https://www.linkedin.com/posts/futuregptmeetup_futuregpt-be4breach-aihackathon-activity-7533836776960925696-Houk)
3. **Archil Holiday Hackathon.** Build any agent that runs on Archil, online. Everyone who enters gets $100 in credit (code HOLIDAYHACK). Nine winners share a Mac mini, headphones and five $2,000 credit grants. You need a public repo, a YouTube demo and an X post tagging @archildata. It closes **15 Dec 13:29**. [Archil](https://archil.com/holiday-hackathon) · [X post](https://x.com/heokonn/status/2130084943875174653)
4. **PromptWars X AITH Kanpur (on Unstop and Hack2Skill).** Offline in Kanpur, solo, open to all streams, with ₹10,000 for the top 3. You must register on both Unstop and Hack2Skill. Register by **26 Dec 17:30**. [Unstop](https://unstop.com/hackathons/promptwars-x-aith-dr-ambedkar-institute-of-technology-for-divyangjan-1807596)
5. **Zyrelyx Global AI Hackathon (deadline moved).** Submissions now close **31 Dec 20:45** (it was 7 Dec), and winners are due 9 Jan. It's students only, with $15,000 cash to one winner. [X post](https://x.com/buildsoon/status/2129950558714724425) · 7 Dec 20:16
6. **CODEATHON '27 (Sri Eshwar College of Engineering).** For college engineering students in teams of 4–6, with AI, blockchain/cybersecurity, sustainability and open themes. The online round runs 2–6 Jan, then the top teams do an 8-hour offline final at SECE on 28 Jan. Prizes total ₹35,000 (₹20k/₹10k/₹5k). Submit by **6 Jan 23:45**. [Devpost](https://codeathon-27.devpost.com/)
7. **CGCU AgentForge 2027 (CGC University, Mohali).** A project showcase for AI agents, multi-agent and enterprise AI systems. It's open to UG, PG and research students, solo or teams of up to 5. Prizes are ₹1,00,000 and ₹50,000 in the Indian category, plus $5,000 and $3,000 in the international one. Register by **15 Jan**, and the display is 18–22 Apr 2027 in Mohali. [Unstop](https://unstop.com/hackathons/cgcu-agentforge-2027-building-the-future-of-enterprise-ai-autonomous-systems-cgc-university-mohali-1847292)

Still open from earlier briefs: Surakshit Bharat Innovation Challenge (36-hour AI digital-evidence hackathon at Amity Noida on 22–23 Dec, register by 10 Dec), AI OpenBuild ($150, 11 Dec 10:15), Relate by Neo4j (11 Dec), AWS MSP AI ($64k, 11 Dec), QNX Global ($50k, 15 Dec), WeMakeDevs × AWS Winter Hacks (₹10 lakh, top 10 students get fast-track Amazon interviews, 17–20 Dec, "10 days left" per [WeMakeDevs](https://x.com/WeMakeDevs/status/2129859844786299099)), Codegeist ($120k, 22 Dec), HackTheFuture (register by 23 Dec 13:00) and Interloop AI Hackathon (31 Dec).

**Winners**
- **WeMakeDevs × Flagsmith "Toggle Wars":** @dezloperr won $2,000 with "Mr Smith" (improving agents' experience), and @MdFaizan711 won $1,000 in the AI Agents and Feature Flags track with "Flag Guardian". [X post](https://x.com/WeMakeDevs/status/2129941118901170516) · 7 Dec 19:38
- **AMD Developer Hackathon: ACT III (lablab.ai):** 6,083 participants and 1,369 teams, with winners across industrial automation, healthcare, business agents and creative apps. [X post](https://x.com/lablabai/status/2129885689852432445) · 7 Dec 15:58
- **Rox × Cornell Revenue Bench:** 18 of 58 teams built evals for revenue agents. The winners added scarcity to score every move. It's another sign that building evals is a winnable niche. [X post](https://x.com/rox_ai/status/2130064632526278764) · 8 Dec 03:49
- **From hackathon win to 50 customers:** the team behind Hiresyncly, a "company where every worker is an AI agent", won first place at a hackathon and kept going. [X post](https://x.com/neromtoobad/status/2129911779333394788) · 7 Dec 17:41
- **Symfony AI & MCP Hackathon:** results and winners are out. [X post](https://x.com/symfony/status/2129836310252736556) · 7 Dec 12:42

### Student perks and credits
- **Google × Kaggle 5-Day AI Evaluation Intensive:** free, 25–29 Jan 2027, on building evals for an agent you've shipped (a whitepaper, podcast, codelab and livestream each day). Registration is open. [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/kaggle-ai-evaluation-intensive-course-january-2027/) · 7 Dec 23:30
- **Grok University:** a free learning site with 21 courses, articles and recorded webinars on Grok Bot and Grok Build. [learn.grok.com](https://learn.grok.com) · [X post, 3,465 likes](https://x.com/XFreeze/status/2129889788975296530) · 7 Dec 16:14
- **Grok Campus Leads:** a post says selected university students get a year of X Ultra, a trip to SpaceXSI's San Francisco office, event funding and one hackathon reimbursement. Applications open **14 Dec** and close **5 Jan 2027** (about 5 hours a week). I haven't seen an official page. [X post](https://x.com/Lyelac_/status/2129807974281408693) · 7 Dec 10:49
- **Claude Corps Cohort 3 (Anthropic × CodePath):** a 12-month paid fellowship ($85,000 plus benefits) building AI tools for nonprofits. Applications close 28 Feb 2027. It needs US work authorization, so it's for reference only from India. [CodePath](https://www.codepath.org/claude-corps) · [X post](https://x.com/shantanur_/status/2129829237779751022) · 7 Dec 12:13
- **Archil:** $100 in free credits for every Holiday Hackathon entrant (see Hackathons).

### Grok Bots
- **Grok University's "Introduction to Grok Bot" and "Grok Bot Best Practices" are where one heavy user says to start.** [X post](https://x.com/johnp_creates/status/2129944644569993586) · 7 Dec 19:52
- **A free "People Ops" system of 6 Grok Bots for founders, from a new hire's first day to stay interviews.** [X post](https://x.com/lizcarter22/status/2130018528749027372) · 8 Dec 00:46
- **Buck, a robot duck that takes small coding jobs and has a team of Grok Bots do the build, built in public.** [X post](https://x.com/qingfengWang/status/2129889610180276569) · 7 Dec 16:13 · [GitHub](https://github.com/websfield/quackish)
- **A recruiting firm in Buenos Aires runs on 38 Grok Bots, with an ATS already in production.** It's a real look at how far a non-engineering team can take it. [X post](https://x.com/marianoobli/status/2129946328503374172) · 7 Dec 19:59

### Build idea of the day
**An offline evidence-transcript tool for the Surakshit Bharat Innovation Challenge (36-hour AI digital-evidence hackathon at Amity Noida, 22–23 Dec; register by 10 Dec).** Run Cohere's Apache-2.0 Transcribe 2 Nano locally so audio evidence never leaves the machine, and use its word-level timestamps and automatic language detection to make every sentence searchable and clickable back to the exact second. Start from Simon Willison's live-transcription web app pattern, and add a SHA-256 hash of each source file and transcript to show the chain of custody. Be upfront that Hindi isn't supported yet, and pitch it for English and Indian-English recordings first.

### What the field is arguing about
- **Should your AI refuse to quote your own documents?** Gergely Orosz says Claude refused, on copyright grounds, to transcribe a 1989 scanned PDF he wanted to read (7,685 likes). Simon Willison added that Claude often won't give direct quotes to back up claims about a document, "the best defense against hallucination" (898 likes). [X post](https://x.com/GergelyOrosz/status/2129991534615404559) · 7 Dec 22:58 · [Simon's reply](https://x.com/simonw/status/2130008832923570687) · 8 Dec 00:07
- **How much export control is enough?** Clement Delangue argues the US already has an estimated 72% of world compute, and that Anthropic alone has as much as all of China (841 likes). Amodei argues export controls and anti-distillation measures could buy democracies "an extra year or two". [X post](https://x.com/ClementDelangue/status/2129963530786861244) · 7 Dec 21:07
- **Is learning a waste of time if AI can clone your app?** A developer who spent about 3 years and ~3.1k hours on a time tracker, then watched a Redditor claim to clone it with AI in 25 minutes, asked HN, and it became the day's biggest discussion (415 points, 386 comments). A related thread asked whether "AI skill" even exists (208 points). [Ask HN](https://news.ycombinator.com/item?id=50797973) · 7 Dec 23:07 · [Ask HN: AI skill](https://news.ycombinator.com/item?id=50796504) · 7 Dec 21:09
- **Should a task get a frontier model or a cheap one?** Satya Nadella's essay (11,282 likes, posted 6 Dec 21:09) argues for evals on business outcomes and "the cheapest thing that hits the eval". NVIDIA then teased Nemotron Decision Models for later this month. [X post](https://x.com/satyanadella/status/2129601701812592963)

### Worth reading in full
1. [fig.blue, "They are vibecoding in the field"](https://fig.blue/posts/they-are-vibecoding-in-the-field/): reef scientists with no coding background are building their own software with agents. The lesson is to go to your users and to have a good API. ([HN, 471 pts](https://news.ycombinator.com/item?id=50797510), 7 Dec 22:30)
2. [Vitalik Buterin, "What AI math is like"](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html): a hands-on look at working on a hard algorithm with AI. ([HN, 242 pts](https://news.ycombinator.com/item?id=50792109), 7 Dec 12:38)
3. [David Bessis, "Beyond the Theorem Economy"](https://davidbessis.substack.com/p/beyond-the-theorem-economy): what maths is for once machines can produce theorems, timely given the Alpöge news. ([HN](https://news.ycombinator.com/item?id=50802424), 8 Dec 05:26)
4. [Mat Duggan, "So all software is free as in money now?"](https://matduggan.com/so-all-software-is-free-as-in-money-now/): what happens to software as a business, and to your career plans, when anyone can generate an app. ([HN, 515 pts](https://news.ycombinator.com/item?id=50792816), 7 Dec 14:13)
5. [Import AI 484](https://importai.substack.com/p/import-ai-484-semi-autonomous-ai): Jack Clark on semi-autonomous AI research and Google's cell LLM. (7 Dec 19:32)

### Quiet accounts and what I couldn't open
- Quiet: @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta and @karpathy (no posts in the window). @devpost posted one support reply. @MistralAI posted a Clipstral (Mistral Multimodal Embed) crop-disease search demo and a NeurIPS Paris booth repost. @huggingface posted 9 reposts (Containers, the training agents course, harness adapters, Nemotron Decision teaser, the Qwen4 35B MTP update, hugging-3d, Clem's export-control post, an NVIDIA interview). @_akhaliq posted 5 papers (MiniMax Sparse Attention 2, PokéWorld, GTM, CoRe, "The True Teacher Is Data") and reposted EmboAI's 35B Cortex humanoid brain. @simonw posted 8 times (Cohere Transcribe 2, the LLM CLI video, the Claude quote refusals). @GithubProjects' 8 posts were mostly non-AI (Aegis, HedgeDoc, V) or repeats (cloudflare/security-audit-skill). @chinchoukou's 24 posts and @trending_repos' 2 were all repeats. @anurag_629 posted a rate-limiter build card and a take on the Anything shutdown. @WeMakeDevs posted Toggle Wars winners, Winter Hacks and a Flip the Switch project spotlight (Dibs). Release notes: vLLM v0.35.0 final (7 Dec 12:59), transformers [v5.27.0](https://github.com/huggingface/transformers/releases/tag/v5.27.0) adding Cohere ASR v2 (7 Dec 22:35), langgraph-cli 0.5.0, langchain-openai 1.8.8 and llama.cpp b13051–b13057, with nothing new from Ollama. Not repeated because already reported: ARC Prize results, Amazon Ergo, Qwen4-35B-A3B, MiniMax M4, Recursive Flint 1.1, Xing4.1-Preview, Sarvam-105B-1711, the Anthropic India lab, the IndiaAI Fellowship (now closing 15 Dec) and the NSA cryptography story.
- Couldn't open: Reddit r/LocalLLaMA and r/MachineLearning (403), Product Hunt (403), VentureBeat (403), TLDR AI (403), The Rundown (403), Reuters (401) and the DeepSeek news page (404). TechCrunch's feed blocks direct fetches, so I found its article links via search. The GitHub API was rate-limited, so stars come from GitHub trending and the posts. Benchmark numbers for Transcribe 2, Ling-3.2-flash, Beam 2 and BIT-1 are self-reported. The Grok Campus Leads details come from one post, not an official page. Alpöge's results aren't verified (no proofs yet).

## Archive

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
