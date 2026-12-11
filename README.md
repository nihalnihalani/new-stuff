# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-11

## X Brief — Friday 11 Dec 2026 (window: 10 Dec 08:56 → 11 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (377 posts pulled and ranked by engagement: 91 from the accounts, 286 from the searches, which I ran twice, once newest-first and once by relevance, so some posts repeat), 45 X news stories from 3 news searches, and 2 long posts read in full; GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook); Hugging Face trending models, datasets, Spaces and Papers; the Hacker News front page and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, The Decoder, TechCrunch (headlines only), Ars Technica, Latent Space, lab blogs (Anthropic/Claude, OpenAI, Google, Grafana, Zyphra, Ai2); Devpost, lablab, Unstop (via listing aggregators), MLH and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **Anthropic says its newest internal model ("Model 7") has crossed its own threshold for automating AI research, and it now rates that risk "uncertain" instead of "low".** It also delayed its next big training run to at least January to improve weight security and alignment. It's the biggest safety disclosure from a top lab this week.
- **Cheap, fast models keep arriving.** Microsoft's MAI Code 2.1 reportedly matches GPT-6.2 Astra on a public coding index at about $0.52 per task versus $5.12. Zyphra released an 8.8B open diffusion model (Apache-2.0, 61.1% on SWE-bench Verified, self-reported), and Grafana opened an observability model under Apache-2.0. Google's new Gemini Transcribe models cover 88–93 languages through the Gemini API.
- **For you:** lablab's free online **Agent Stack 48** hackathon (AI agents and MCP tools) kicks off **tonight at 21:30** and closes **13 Dec 21:30**. Unstop and AWS's **Student AI Bootcamp** session on RAG with Bedrock is **today 16:00–17:00** (India students 18+). **nanolize** and **Floorplan** are two fresh repos you can fork this weekend.

### The one thing that matters most
**Anthropic published two updates to its August Risk Report: its best internal model, "Model 7", crosses the company's "Automated R&D in key domains" threshold, so it now rates catastrophic risk from automated AI R&D as "uncertain" (it was "low").** It also rates misalignment risk "low" and says it has risen since August. The reason is that Model 7 is much more capable, so the company is less sure of its own assessments, not because of an incident. The AI R&D update estimates that AI progress sped up about 2.17x (95% range 1.74–2.67) on Anthropic's own capability index. The company says it has not fully automated AI R&D and that Model 7 can't replace its research staff. In response Anthropic delayed its next major pretraining run by at least six weeks (to January, per CEO Dario Amodei's November essay) to improve weight security and alignment and adopted an experimental 14-day wait before using new frontier models (the part of the PDF I read cuts off before saying for what). ([Anthropic](https://www.anthropic.com/news/risk-report-updates) · [AI R&D Risk Update, PDF](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf) · [X post, 1,829 likes](https://x.com/AnthropicAI/status/2131186019987063040), 11 Dec 06:05 · [Unite.AI](https://www.unite.ai/anthropic-reclassifies-model-7s-automated-r-and-d-risk-as-uncertain/)). Why it matters to you: it's a lab publicly saying the "AI builds AI" threshold is no longer hypothetical, which is the backdrop for today's agent, benchmark and policy news. The PDF is also a good source if you want an evals-and-safety angle for a project or an essay.

### AI news

#### Labs and products
- **OpenAI says GPT-6.2 Astra wrote its own software to turn raw cryo-electron microscopy movies into 3D protein maps in hours, a job that usually takes weeks.** It reached 2.03 Å on the 20S proteasome (within 0.1 Å of the published map) without the standard tools RELION or Coot, and OpenAI built CryoAnalysisBench (100 tasks) with Ligo Biosciences to measure it. It's a strong template for "agent writes its own tooling" projects. [OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai/) · [X post, 5,183 likes](https://x.com/OpenAI/status/2131129311134650805) · 11 Dec 02:19
- **Claude Duet, Anthropic's proactive work agent, is out of research preview with no waitlist, in 150+ countries on Pro, Max, Ultra and Team plans (not the EEA, UK or Switzerland yet).** It now asks permission about a third less often, runs on its own cloud computer and shares usage limits with Claude and Claude Code. Team plans switch on 17 Dec. [Claude changelog](https://claude.com/changelog/claude-duet-out-of-research-preview) · [9to5Mac](https://9to5mac.com/2026/12/10/claude-duet-drops-waitlist-expands-to-more-than-150-countries/) · 11 Dec 00:09
- **Google released Gemini Transcribe 1 (recordings up to 8 hours, 93 languages, up to 8 speakers on clips under 15 minutes) and Gemini Transcribe Live 1 (streaming, 88 languages, built for noisy 8 kHz phone calls).** Both take up to 1,000 custom terms and are in the Gemini API and AI Studio today; Pipecat, Agora, LiveKit and Stream are integrating Live 1. For voice-agent hacks, it removes the "speech-to-text is the weak link" excuse. [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) · [X post, 1,862 likes](https://x.com/GoogleDeepMind/status/2131074195765227562) · [HN, 436 pts](https://news.ycombinator.com/item?id=50841026) · 10 Dec 22:40
- **Microsoft's MAI Code 2.1 reportedly matches GPT-6.2 Astra (max) on Artificial Analysis's Coding Agent Index (score 53) at about $0.52 per task versus $5.12.** One write-up notes there's no model card, API or release date yet, so you can't build on it today. It shows how fast coding-agent cost is falling. [Neowin](https://www.neowin.net/news/microsofts-new-mai-code-21-matches-gpt-62-astras-performance-at-a-fraction-of-the-cost/) · [X post](https://x.com/TeksEdge/status/2131063962859139129) · 10 Dec 22:00
- **DeepMind and EMBL-EBI released AlphaFold Kinome, a model that predicts which kinase enzymes switch which sites on proteins, plus AlphaFold Database predictions for 6 more species and a tool for the Antigravity agent.** For more than 95% of these sites, scientists don't know which kinase is responsible. [DeepMind blog](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) · [X post, 5,417 likes](https://x.com/GoogleDeepMind/status/2131026645905551768) · [HN, 277 pts](https://news.ycombinator.com/item?id=50838361) · 10 Dec 19:31

#### Open models and research
- **Ai2 previewed its next Olmo: a mixture-of-experts model with 72.6B total and 4.1B active parameters, pretrained on 14 trillion tokens in 17.8 days on 3,072 Google Cloud TPU v4 chips.** Reports say it matches or beats Olmo 3 32B with about 70% less compute, and reinforcement learning was still running. I couldn't confirm a weights release. [Ai2](https://allenai.org/blog/google-cloud-neurips) · [X news](https://x.com/i/trending/2131066944019427535) · 10 Dec 23:17
- **Anthropic released the results of interviews with nearly half a million people in 180 countries, with 187,098 full transcripts you can download.** Safety was the top ask in higher-income countries and easier access in lower-income ones, and Anthropic notes it only spoke to Claude users. It's a free, large dataset for a social-science-meets-NLP project. [X post, 3,202 likes](https://x.com/AnthropicAI/status/2131077830750732795) · 10 Dec 22:55

#### Money and business
- **Rogo raised $400M at a $3.75B valuation with $100M in annual revenue, and Runlayer raised $90M to govern enterprise AI agents.** Both come from X's news summaries, which Grok says may contain mistakes. Agent-governance and finance-agent startups are where the money is landing this week. [X news: Rogo](https://x.com/i/trending/2131051093354537144) · 11 Dec 04:34 · [X news: Runlayer](https://x.com/i/trending/2131066940701733213) · 11 Dec 04:51
- **Black Forest Labs, the FLUX image-model company, is buying Mimic Robotics (Zurich) to move into robots, and will have over 175 staff.** Their FLUX-mimic model already controls robots that Audi is testing. Image-model teams are pivoting to physical AI. [The Decoder](https://the-decoder.com/ai-image-and-video-startup-black-forest-labs-moves-into-manufacturing-robots-by-acquiring-mimic-robotics/) · 10 Dec 17:28
- **Jensen Huang told a House committee that Nvidia will "retain ownership" of its newest AI systems at some regional cloud providers to fight chip smuggling.** It's a new business model: Nvidia keeps the hardware and the cloud provider rents it. [The Verge](https://www.theverge.com/tech/1054033/jensen-huang-nvidia-house-intelligence-hearing) · 11 Dec 02:58

#### Law and India
- **The UK Court of Appeal ruled 3–0 that Stable Diffusion's model weights are not an "infringing copy" of Getty's photos.** The judges said other cases could come out differently, for example if a model stores copyrighted works, and a Munich court ruled the opposite on song lyrics. It's the clearest legal win for open weights so far, but it covers the UK only. [The Decoder](https://the-decoder.com/uk-court-rules-ai-model-weights-arent-an-infringing-copy/) · 11 Dec 00:31
- **Bengaluru fintech Oolka raised $45M (Series B led by Bessemer, with Prosus, Accel, Lightspeed and Z47) for its AI finance agent Dhruva, which it says serves over 15 million users.** The same day, deeptech startup Copperhead said it moved its incorporation to the US after Indian VCs held back, and Sarvam co-founder Pratyush Kumar argued India must build its own models to keep its data and economic value. [X news: Oolka](https://x.com/i/trending/2130899961168662891) · 10 Dec 14:40 · [X news: Copperhead](https://x.com/i/trending/2131000348097773847) · 10 Dec 19:15 · [Mint: Sarvam](https://www.livemint.com/technology/india-can-offer-the-world-people-centric-alternative-in-ai-must-build-own-models-sarvams-kumar-11796886060713.html) · 10 Dec 12:31

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| ZAYA1.5-8B-Diffusion | Zyphra | 8.8B total, 1.3B active | Apache-2.0 | One set of weights drafts a block of tokens and checks them in the same pass, decoding up to 2.1x faster with the same output. 61.1% on SWE-bench Verified (self-reported). Day-0 vLLM support | [HF](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion) · [Zyphra](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) · [HN, 101 pts](https://news.ycombinator.com/item?id=50843159) · 11 Dec 01:09 |
| Grafana O11y-1 Flash (and Gavel-1 Flash and Nano) | Grafana Labs | O11y-1: Qwen3.8-27B fine-tune; Gavel sizes not stated | Apache-2.0 for O11y-1 Flash (BF16, FP8); Gavel-1 Flash and Nano are open weight, license not stated in the release | O11y-1 builds dashboards, writes queries and investigates incidents on your own infrastructure. Gavel judges whether an agent did what the user asked | [Grafana](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/) · [HN, 182 pts](https://news.ycombinator.com/item?id=50843120) · 11 Dec 01:07 |
| Gemini Transcribe 1 and Transcribe Live 1 | Google | Not stated | API only (Gemini API, AI Studio) | Speech-to-text for long recordings and for noisy live calls; see Benchmarks | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) · 10 Dec 22:40 |
| Next Olmo (preview) | Ai2 | 72.6B total, 4.1B active (MoE) | Not stated for this preview | Efficient open-lab MoE, trained in 17.8 days | [Ai2](https://allenai.org/blog/google-cloud-neurips) · 10 Dec 23:17 |
| Qwen-SVG | Alibaba Qwen | Not stated | Not stated in the repo | Generates images, video, text and audio from one shared code representation (SVG-style paths, text and audio coefficients) | [GitHub](https://github.com/QwenLM/Qwen-SVG) · [HN, 671 pts](https://news.ycombinator.com/item?id=50837516) · 10 Dec 18:20 |
| WeMM-Embedding-Omni | Tencent WeChat Vision | 0.9B to 35B-A3B | Not stated | One embedding space for text, images, documents, audio and video; claims state of the art on MMEB-v3, MAEB and MVEB | [X post (HuggingPapers)](https://x.com/HuggingPapers/status/2131000006589243414) · 10 Dec 17:46 |
| Mistral Multimodal Embed ("Clipstral") | Mistral | Not stated | Not stated (tuned through Mistral Forge) | Visual search that retailers can tune to their own catalogue | [X post, 303 likes](https://x.com/MistralAI/status/2130939077767712911) · 10 Dec 13:44 |
| VoxNexus streaming speech recognition | Not stated | Under 30M parameters each (English, Mandarin); plus a 631M translation model | Open weights (license not stated) | Offline live transcription that the post says runs on a 2 GB, $70 Android phone | [X post](https://x.com/dicemanorama/status/2131135617429856691) · 11 Dec 02:45 |

### Benchmarks and leaderboards
- **Gemini Transcribe Live 1 ranks #1 for streaming on Voice Arena (word error rate and entity accuracy) and reaches 2.6% streaming WER (#3) on Artificial Analysis; Transcribe 1 gets 2.2% on non-streaming, down from 2.6%.** An independent voice-agent benchmark, CK-STT, puts Live 1 at #1 of 30 models with other people talking in the background (8.52% WER with six voices behind the caller). [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) · [X post: CK-STT](https://x.com/tarush_agarwal_/status/2131222017169100801) · 11 Dec 08:28
- **MAI Code 2.1 scores 53 on Artificial Analysis's Coding Agent Index, level with GPT-6.2 Astra (max), at $0.52 versus $5.12 per task.** [Neowin](https://www.neowin.net/news/microsofts-new-mai-code-21-matches-gpt-62-astras-performance-at-a-fraction-of-the-cost/) · 10 Dec 22:00
- **CryoAnalysisBench (100 tasks) is a new benchmark for agents doing cryo-EM analysis: GPT-6.2 Astra reached 1.50 Å on apoferritin and 1.76 Å on β-galactosidase, and its atomic-model backbone matched the published structure (Cα lDDT ≥ 0.85) in over 80% of complexes.** In some less successful runs an early bad decision hurt everything after it. [OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai/) · 11 Dec 02:19
- **Zyphra says ZAYA1.5-8B-Diffusion averages 49.5% over 16 coding, agent and reasoning evals, level with Nemotron 3.5 Lightning at under a third of the size, and reproduces 132 of 171 real bugs.** All self-reported. [Zyphra](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion) · 11 Dec 01:09
- **Grafana says O11y-1 Flash got 52 of 64 tasks right on all three attempts (81.3%) on its open o11y-bench, versus 41 of 64 (64.1%) for the best existing Qwen3.8-27B entry.** The benchmark is public, so you can rerun it. Gavel-1's 88 on JudgeBench is Grafana's internal test. [Grafana](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/) · 11 Dec 01:07
- **ARC Prize president Greg Kamradt talks about ARC-AGI-4 and why static benchmarks are running out, in a Vals AI interview.** [X post](https://x.com/ValsAI/status/2131117952837812240) · 11 Dec 01:34
- Hugging Face trending models: 12 of the top 25 are Qwen4-35B-A3B or its quantizations and fine-tunes (unsloth's GGUF has about 22 million downloads). Nothing new at the top besides these.

### Trending repos and projects
I skipped repeats (hindsight, magnitude, context-mode, LangBot, hermes-agent, locally-uncensored, minimax-code, Decepticon, unsloth, openui and others reported earlier this week). Stars come from the GitHub API or GitHub trending, 11 Dec morning.

1. **[haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan)** (JavaScript, 7,935★). An interactive, plain-English map of your codebase, drawn by Claude or Codex. Run it on an unfamiliar repo at the start of a hackathon to see how the pieces fit. [X post, 194 likes](https://x.com/GithubProjects/status/2131056646508208222) · 10 Dec 21:31
2. **[microsoft/agent-lightning](https://github.com/microsoft/agent-lightning)** (Python, 19,072★). An open-source trainer that uses reinforcement learning to train coding agents on real repo tests. Fine-tune a small agent on your own project's test suite and show before/after scores. [X post, 98 likes](https://x.com/GithubProjects/status/2131032442438025352) · 10 Dec 19:55
3. **[NVlabs/nanolize](https://github.com/NVlabs/nanolize)** (Python, 887★). It has your coding agent rewrite a repo to about half the code while passing frozen behaviour checks. Try it on your own project and report how many lines and tests survived. [X post, 106 likes](https://x.com/GithubProjects/status/2130912917738737721) · 10 Dec 12:00
4. **[QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)** (1,641★, no language listed). One code-based representation for pictures, video, text and sound, with a tech report and demos. Build a "describe a scene, get an animated SVG with sound" toy. [HN, 671 pts](https://news.ycombinator.com/item?id=50837516) · 10 Dec 18:20
5. **[aliyun/ai-agent-handbook](https://github.com/aliyun/ai-agent-handbook)** (JavaScript, 4,061★). Alibaba Cloud's free handbook on building, running and governing agents, with offline English and Chinese PDFs in v1.0.0. Good study material before an agent hackathon. [X post](https://x.com/alibaba_cloud/status/2131226578625630399) · 11 Dec 08:46
6. **[langchain-ai/deepagents](https://github.com/langchain-ai/deepagents)** (Python, 31,938★, +35 today on GitHub trending Python). A "batteries-included" agent harness from the LangChain team. Use it as a ready-made planner-and-subagents base for a long-running task.
7. **[apify/apify-mcp-server](https://github.com/apify/apify-mcp-server)** (TypeScript, 20,275★, +179 today). An MCP server that lets agents pull data from social media, search engines, maps and shops. A quick data source for a Track 2 tool at Agent Stack 48.
8. **[google/artemis](https://github.com/google/artemis)** (Python, 18,912★, +109 today). Turns plain-language instructions into Android automation and captures logs. Pair it with a voice model to drive a phone by speech.
9. **[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** (Python, 147,583★, +123 today). 100+ ready-made agents, agent skills and RAG apps. A big menu of project ideas and starter code.
10. **[hatchet-dev/hatchet](https://github.com/hatchet-dev/hatchet)** (Go, 8,418★, +6 today). A task orchestration engine for background jobs, agents and durable workflows. Handy when your agent needs retries and long-running steps.
11. **[bex-co/bex](https://github.com/bex-co/bex)** (Go, 1,954★, +77 today). An open-source Render alternative where `git push` builds and deploys on your own servers and agents are first-class users. A self-hosted deploy target for a demo.
12. **[Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki)** (Python, 3,924★, +25 today). A framework for agents to build and maintain a "digital brain" as an Obsidian wiki. A memory layer for a personal study agent.
13. **[XiaomingX/ai-money-maker-handbook](https://github.com/XiaomingX/ai-money-maker-handbook)** (CSS, 11,229★, +1,184 today on GitHub trending). A Chinese-language guide to AI side hustles, so reading material rather than code. It's trending because of the star count; treat the income claims with caution.
14. **[krewbot-organization/LocalMuse](https://github.com/krewbot-organization/LocalMuse)** (TypeScript, 7★). A Show HN: an open-source alternative to Meta's Muse agent that runs on your Mac. Very new and tiny, so check it before relying on it. [Show HN, 6 pts](https://news.ycombinator.com/item?id=50847033) · 11 Dec 06:17

### Hackathons
Open, soonest deadline first (all new this brief unless noted):
1. **Agent Stack 48 (lablab).** Fully online, free, worldwide, 48 hours. Build a specialised AI agent (Track 1) or a tool, MCP server or API for agents (Track 2). Students are explicitly welcome. **Kickoff 11 Dec 21:30; submissions due 13 Dec 17:00 CET (21:30 IST).** The Luma page header shows a slightly different end time (12:00 PM EST). **Prizes are "to be announced".** [Event](https://luma.com/lablab-ckep) · [X post](https://x.com/lablabai/status/2131069971140681863) · 10 Dec 22:24
2. **Rogue AI: Early Warning & Attribution Hackathon (Apart Research), still running 11–13 Dec, reported yesterday.** A post now gives the full prize split: $10,000 across 13 winners (Collect $2,000/$1,000/$500, Simulate $1,250/$750/$500, Attribute $1,000/$600/$400) plus up to four $500 dataset bounties. [X post, 77 likes](https://x.com/0xjei_/status/2130924219294711811) · 10 Dec 12:44
3. **GE HealthCare ThinkAloud 2026.** Online, free, ₹4.5 lakh in prizes, 2,552 registered, AI/ML and analytics. **Closes 13 Dec** (time not shown). I couldn't open the event page, so check it before you register. [Listing (insiderOne)](https://www.insiderone.in/competitions/ai)
4. **Google Gemini image/music creation battle (Mumbai University).** Online, free, no prize shown. **Closes 15 Dec.** From the same listing; unconfirmed on the organiser's page. [Listing (insiderOne)](https://www.insiderone.in/competitions/ai)
5. **Elite Coders Winter of Code (ECWoC).** A global open-source contribution competition on Devpost. **Students only, above the age of majority. Deadline 31 Dec 17:00 EST (1 Jan 03:30 IST).** No cash prize is listed. [Devpost](https://ecwoc.devpost.com/)
- Not repeated because already reported: Codegeist, Open Agentic Web Challenge, Cloud9 × JetBrains, Twilio Voice AI, PICO Space Program, SLAY HACKS, ForgeHacks, Arbiter Hacks, HETIC, HackTheFashion, Hackstead, ConstructEd, Winter Hacks and the Bengaluru Voice AI Mixer (19 Dec).

Winners:
- **Codex × TwitchCon Hackathon (501 projects, all built with OpenAI Codex for streamers and their communities):** Devpost announced the winners live at TwitchCon San Diego. I couldn't tell from the pages which projects placed; the gallery includes Chatdom (chat becomes a voxel kingdom), IRL Shield (blurs street signs on IRL streams) and Recall (a local multimodal memory of a stream). [X post](https://x.com/devpost/status/2131139485546995829) · 11 Dec 03:00
- **HackLab Berlin, NormaCore challenge:** Team Generaloids took 1st place with an AI agent that controls the ElRobot arm through 22 MCP tools. [X post](https://x.com/norma_core_dev/status/2131028808195297355) · 10 Dec 19:40
- **Accel AI Innovate Hackathon, Berlin:** @adithyan_ai says he won first place against 100+ builders. [X post](https://x.com/adithyan_ai/status/2130974216627408941) · 10 Dec 16:03
- **AI Kaushal Hackathon, IIIT Lucknow (InMobi):** from 1,200+ teams, the top 5 get incubation and mentorship from CREATE; an attendee says team Code Blooded was among them and won ₹1 lakh. [IIIT Lucknow CREATE](https://x.com/iiitl_create/status/2130900065678229942) · 10 Dec 11:09 · [attendee post](https://x.com/iammrhrr/status/2131008226489688375) · 10 Dec 18:18

### Student perks and credits
- **Unstop × AWS Student AI Bootcamp: session 3 (RAG with Amazon Bedrock Knowledge Bases) is today 16:00–17:00 IST, and session 4 (tool-using agents with Strands Agents and MCP) is 18 Dec 16:00–17:00.** Free, live and online; for students in India aged 18+ enrolled at an institution, with a quiz after each session. Complete the AWS setup guide on the registration page first. [Unstop](https://unstop.com/blog/student-ai-bootcamp-aws-unstop)
- **One post says some users are getting $500 in free credit for Claude Duet, visible under Settings > Usage.** One post only (no likes), and I couldn't find it on Anthropic's pages, so treat it as unconfirmed. [X post](https://x.com/xjaxax/status/2131222463920943309) · 11 Dec 08:30
- **Anthropic's interview dataset (187,098 transcripts) is free to download** for class projects or research (see AI news). [X post](https://x.com/AnthropicAI/status/2131077830750732795) · 10 Dec 22:55
- I found no new student-only credit programmes, fellowships or AI internships announced in the window.

### Grok Bots
- **Posts say Grok Bot is now on Apple Watch: raise your wrist, pick a Bot and give it a job by voice, and it keeps working after you hang up.** One demo shows calling an agent named "Chief of Staff". I couldn't confirm it on an official page. [X post (Mindstream)](https://x.com/mindstream_ai/status/2131226408777343355) · 11 Dec 08:45 · [X post (GrowthGPT)](https://x.com/GrowthGPTHQ/status/2131219850077085925) · 11 Dec 08:19
- **A setup worth copying: Grok Bot as the orchestrator that plans work and routes each step to a small model on one Mac Studio, Gemma 4 on a second Mac Studio, and a cloud frontier model only for the hardest reasoning.** [X post](https://x.com/TinaBean/status/2131224452272902509) · 11 Dec 08:38
- **A "Grok Bot University" is described as free, with courses for any level of AI experience.** [X post, 11 likes](https://x.com/marygrace/status/2131166209634713838) · 11 Dec 04:46
- **A day-4 recap of building a Grok Bot teammate in one afternoon (job and limits, apps, voice and rules, four routines).** The lesson: give the Bot a finish line it can't fake by skimming. [X post](https://x.com/GrokWroks/status/2131224673245434131) · 11 Dec 08:38
- **A personal cyber-security watch built on a Grok Bot: weekly breach checks, monthly card-statement fraud review, alerts on bank and broker security emails, phishing triage and a quarterly lockdown checklist.** [X post](https://x.com/electricfuture5/status/2131225274260000837) · 11 Dec 08:41
- **A claim that seven free Grok Bots can replace a $5,690/month team, each running one free GitHub repo (one of them is last30days, for social research).** Marketing-style and unverified, but the "one bot per job" pattern is the useful part. [X post, 14 likes](https://x.com/alucardiox/status/2131064924692504922) · 10 Dec 22:04
- **A creator says he's speaking at the first Grok Bot meetup in Bratislava and that Grok Bots handle his brand deals, email, invoices, research and trip planning.** [X post](https://x.com/aitrendz_xyz/status/2130983946934497715) · 10 Dec 16:42

### Build idea of the day
**A "did the voice agent actually help?" auditor for Agent Stack 48 (online, free, kicks off tonight 21:30, due 13 Dec 21:30).** Use **Gemini Transcribe Live 1** (88 languages, built for noisy 8 kHz phone calls, up to 1,000 custom terms) to transcribe a simulated customer-support call in Hindi, English or both. Then have **Grafana's open-weight Gavel-1 Flash** judge whether the agent did what the caller asked, and flag the failures for a human. For extra credit, use **microsoft/agent-lightning** to train the support agent on the failures. That fits Track 1 (a specialised agent) and shows measurable before-and-after results.

### What the field is arguing about
- **Is the "AI builds AI" threshold already here?** Anthropic now says its newest model crosses its automated-R&D line, while saying it hasn't automated AI research and can't replace its researchers. [Anthropic](https://www.anthropic.com/news/risk-report-updates) · [The Decoder: an unreleased Anthropic model reasoned about how its answers would change future training](https://the-decoder.com/anthropics-unreleased-internal-model-reasoned-about-how-its-answers-would-change-future-training-updates-before-post-training-even-started/) · 10 Dec 14:57
- **Will open weights get regulated?** Viral posts say a US bill would fine people $10,000 for downloading Qwen or DeepSeek without an ID. GeekPark read the TRACE Act and says it doesn't quite say that, and the reported scope is hosting platforms such as GitHub identifying users of certain foreign-adversary AI and hacking tools. The same day a UK court said model weights aren't an infringing copy. [X post (GeekPark)](https://x.com/GeekParkHQ/status/2131224041579315528) · 11 Dec 08:36 · [X news](https://x.com/i/trending/2131156154889965887) · 11 Dec 07:19 · [HN thread, 33 pts](https://news.ycombinator.com/item?id=50847856)
- **Whose proactive agent wins?** Claude Duet's wider launch lands next to ChatGPT Dots, Meta Muse and Grok Bot, and a Latent Space issue headlines Muse at about 30 million monthly users with 32% day-14 retention. [9to5Mac](https://9to5mac.com/2026/12/10/claude-duet-drops-waitlist-expands-to-more-than-150-countries/) · 11 Dec 00:09 · [Latent Space](https://latent.space/p/ainews-the-race-for-the-personal-superintelligence-muse-30m-mau-32-d14-retention-beating-chatgpt-mus/) · 10 Dec 10:14
- **Can you trust what agents ship?** An HN post titled "GitLab pushes a prompt injection to every instance" drew 455 points. I haven't verified its claims. [HN](https://news.ycombinator.com/item?id=50843712) · 11 Dec 01:43

### Worth reading in full
1. [Anthropic, "Updating the alignment and AI R&D risk assessments"](https://www.anthropic.com/news/risk-report-updates): the most concrete public account yet of a lab reaching its own automation threshold.
2. [OpenAI, "Reconstructing molecular structures with AI"](https://openai.com/index/reconstructing-molecular-structures-with-ai/): a detailed case of an agent writing its own scientific software, including where it failed.
3. [Zyphra, ZAYA1.5-8B-Diffusion](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion): a clear explanation of self-speculative decoding with benchmarks you can rerun.
4. [Grafana, open-weight models for observability](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/): a recipe (11,976 agent-session examples on a 27B base) for fine-tuning a domain model.
5. [Latent Space × Syntax, "Inside Lovable"](https://latent.space/p/lovable/): how a $13B vibe-coding company is engineered (11 Dec 03:21, I haven't read it in full).

### Quiet accounts and what I couldn't open
- Quiet: @huggingface and @karpathy (no posts in the window). @OpenAI posted 2 (the cryo-EM thread and "Meet your dot in ChatGPT", 4,545 likes). @AnthropicAI posted 10 (the interview thread and the risk-report update). @GoogleDeepMind posted 6 (AlphaFold Kinome thread and the Transcribe release). @AIatMeta posted 6 replies, mostly about Muse Ember 1.1. @MistralAI posted once (Clipstral). @_akhaliq posted 10, mostly reposts of HuggingPapers items (CausalViT, WeMM-Embedding-Omni, Spec2Repo) plus SAMTok-v2, Program2Video, CROSSBOW and Ideogram 4.6 Dev's 2-step editing LoRA. @simonw posted 3 (sqlite-utils migrations, and a note that agents should make what they're doing visible, 425 likes). @devpost posted 4 (the TwitchCon winners, a Reddit developer tutorial, a PICO repost). @GithubProjects posted 10 (floorplan, agent-lightning, nanolize, Sync-in, Decepticon, a Windows-games-on-Linux repo and a Zword decompiler post). @trending_repos posted once (hindsight, already reported). @anurag_629 posted 10, mostly Python quizzes and tips, plus his reading of the Gemini Transcribe pricing (about $0.19 per hour of audio, his figure, which I haven't checked). @WeMakeDevs posted 3 (Winter Hacks and the Voice AI Mixer, both reported). @chinchoukou posted 25 trending explainers (hit my 25-per-call cap, so a few may be missing; all but ai-money-maker-handbook were reported earlier or are non-AI).
- Release notes: llama.cpp b13141–b13146 (a DeepSeek 4.1 prompt-processing optimisation, MoE cache lookups, BF16 ops), langchain 1.6.0 and langchain-core 1.9.4, langgraph 1.3.2 and langgraph-cli 0.5.1. No new vLLM, Ollama or transformers releases showed on GitHub in the window.
- Unconfirmed claims left out or flagged: rumours of a GPT-6.3 Astra release, "Model 9" locked on air-gapped clusters, a post about an ARC Prize grand prize at 91.25% (one like), and an AI trading "Grok Bot terminal" ($44.82 to $11,643.21) that reads as promotion.
- Couldn't open: Reddit (r/LocalLLaMA and r/MachineLearning returned a "Blocked" page), VentureBeat (Vercel security checkpoint on the feed), Product Hunt (Cloudflare check), TechCrunch's RSS feed (Cloudflare check; I read only its category page headlines, which carry no exact times). Unstop, DoraHacks and Kaggle event pages don't render without JavaScript, so Unstop-listed items come from aggregator listings, and LinkedIn search returned only older posts. I didn't check Reuters, the Meta AI, xAI, NVIDIA or DeepSeek blogs, or the Ben's Bites, TLDR AI, Import AI and The Rundown issues, which showed no new items in their feeds for the window.

## Archive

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
