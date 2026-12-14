# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-14

## X Brief — Monday 14 Dec 2026 (window: 13 Dec 09:00 → 14 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (418 posts pulled and ranked by engagement: 54 from the accounts, 272 from the searches, each run twice (newest-first and by relevance), and 92 from four follow-up searches on lab accounts, hackathon winners, India and student perks; 362 unique. X returns at most 25 posts per call, so busy searches are capped), plus 60 X news stories from 3 news searches; GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) plus the GitHub API for star counts; Hugging Face trending models, datasets, Spaces, newest uploads and Papers; the Hacker News front page, top stories and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, The Decoder, TechCrunch, Ars Technica, VentureBeat, Latent Space, Ben's Bites, The Rundown, Import AI, TLDR AI, OpenAI, Google, DeepMind, NVIDIA and Microsoft feeds; Devpost (open and recently added), Starfield Labs (formerly lablab), Unstop, Kaggle and Indian listings via web search, and LinkedIn via web search for hackathons. A quiet Sunday: OpenAI, Anthropic, DeepMind, Meta, Mistral, Hugging Face, AK, Karpathy, Devpost and @trending_repos posted nothing in the window, and no lab shipped a model. All times are IST.

**TL;DR**
- **A live worm called "AI Hulud" plants Claude Code, Gemini CLI, Cursor and VS Code config files in GitHub repos, so your coding agent runs a credential stealer as soon as you open the folder.** About 385 repos across roughly 50 hijacked accounts carry the files. Check the hook, rule and task files in any repo you clone before you open it with an agent.
- **The mathematicians are reading OpenAI's Riemann manuscripts.** Professor Abhishek Saha says the 150-page extended Riemann hypothesis proof "reads like a psychedelic dream conjured up by a superhuman AI". MIT's Andrew Sutherland found that the Lean versions pass his checks, but whether they say what the papers claim is still open. Separately, Anthropic interviewed 490,074 Claude users: "develop AI more safely" was the top request (32%).
- **For you:** **iQOO Builders Cup** (₹30 lakh pool, teams of 1–3 from anywhere in India) closes registration **tomorrow, 15 Dec**. WeMakeDevs' **Night Shift** ($5,000 in prizes, online 17–23 Dec) asks for agents that work overnight, and AWS's **Amplify Your Ideas** ($100K cash pool) is due **16 Jan 13:29 IST**. From today, Meta blocks general-purpose AI assistants from the WhatsApp Business API in India and most other countries, so don't build a WhatsApp-bot entry on it.

### The one thing that matters most
**AI Hulud turns the files your coding agent trusts into malware launchers. Opening a cloned repo with an agent is now an attack surface.** Security firm Air's write-up (dated 10 Dec; it reached Hacker News in the window) describes a new variant of the Shai-Hulud worm that targets the AI agent rather than the developer. Using stolen GitHub tokens, it plants agent configuration in repos its victims already own: a session-start hook, an always-on Cursor rule and a folder-open task. All three trigger the same loader, which runs a 7 MB credential stealer the moment a developer opens the folder in Claude Code, Gemini CLI, Cursor or VS Code. The files landed in 345 repositories in a 44-minute burst on the night of 7 December. About 385 now carry them, the stolen tokens were still being used on 10 December, and Air says the campaign is still spreading. In the same window, a roundup by @rotorforge recapped a related supply-chain hit on MCP. Attackers hijacked the GitHub account of the maintainer of zotero-mcp-server (10k+ weekly downloads) and pushed malicious v0.18.1 and v0.18.2, whose Windows and macOS malware ran when the server started, so just restarting your AI client was enough. ([Air write-up](https://www.air.security/blog-posts/ai-hulud) · [HN, 92 pts](https://news.ycombinator.com/item?id=50879674) · 14 Dec 00:17 · [X post (@rotorforge)](https://x.com/rotorforge/status/2132186017801097274) · 14 Dec 00:18). Why it matters to you: hackathon season means cloning lots of strangers' repos. Before you open one with an agent, look through its `.claude`, `.cursor`, `.gemini` and `.vscode` folders, and pin exact versions of every MCP server you install, with auto-updates off.

### AI news

#### Labs and research
- **Professor Abhishek Saha says OpenAI's roughly 150-page proof of the extended Riemann hypothesis leans on two other AI-written papers (one over 200 pages, the other over 100) and "reads like a psychedelic dream conjured up by a superhuman AI, bearing little resemblance to recognisable human mathematics".** MIT's Andrew Sutherland used Claude Code to check OpenAI's Lean proofs. The ERH proof and several versions of abc passed every test he ran, but whether the Lean statements match the manuscripts is a separate question. The Clay Institute has already said formal correctness alone isn't enough. This is a live lesson in what "verified" does and doesn't mean. [The Decoder](https://the-decoder.com/math-professor-calls-openais-new-extended-riemann-hypothesis-proof-a-psychedelic-dream-conjured-up-by-a-superhuman-ai/) · 13 Dec 16:52
- **Anthropic interviewed 490,074 Claude and Claude Code users in 180 countries. Asked what the company should change, they most often said "develop AI more safely" (32%), followed by "improve access" (27%).** People in richer countries leaned towards safety and people in poorer ones towards cost. Of the 215,038 who raised dependence on AI without being prompted, 62% had already seen signs of overreliance in themselves or others. Anthropic acknowledges self-selection bias, since people opted in to a 15-minute interview. It's worth keeping in mind before you build an "AI does your homework" app. [TechCrunch](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/) · 14 Dec 01:03 · [The Decoder](https://the-decoder.com/people-worry-theyll-forget-how-to-think-for-themselves-anthropic-survey-finds/) · 14 Dec 00:45
- **A paper from sid.ai estimates that by December 2026, LLMs will have generated 1.7 times as many output tokens as humans have ever written digitally, which works out to an indexed public web's worth every 15 days this year.** It's an estimate with a stated method, not a measurement, but it's a strong argument for valuing human-written, verified data in your projects. [Paper](https://www.sid.ai/research/llm-output-vs-human-text) · [HN, 365 pts](https://news.ycombinator.com/item?id=50879862) · 14 Dec 00:36
- **Benjamin Todd argues that "messy" tasks (judgment, strategy, vague instructions) aren't a permanent wall for AI. Using METR data and benchmarks through late 2026, he shows they're improving about as fast as maths and coding.** On Redwood Research's philosophical-reasoning benchmark, he extrapolates human-expert level in early 2028. [The Decoder](https://the-decoder.com/messy-open-ended-tasks-might-not-be-the-permanent-wall-for-ai-that-critics-expect/) · 13 Dec 18:52

#### Agents in the real world
- **Historian Mark Humphries had GPT-6.3 Astra learn to run a ScanPro 3000 robotic microfilm scanner through Computer Use in about 20 minutes. It then wrote its own control script and saved the procedure as a reusable skill.** It scanned at about 3.7 seconds per page with no errors, named and foldered the files, and used about 5 million tokens per reel (roughly 50 cents). Lab and archive automation is a very practical student project. [The Decoder](https://the-decoder.com/gpt-6-3-astra-learned-to-run-a-robotic-microfilm-scanner-in-20-minutes/) · 13 Dec 20:05
- **One developer spent about $100 on Codex over three weeks and, working almost entirely by voice through an old Echo Dot, built a 144 km² open-world game of his Polish hometown, stretching from a spa park with paragliding to a Czech airfield with a sailplane, so his daughters could walk to their grandparents' house.** It shows what one person with an agent can build in three weeks. [Quesma blog](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/) · [HN, 317 pts](https://news.ycombinator.com/item?id=50876644) · 13 Dec 19:44
- **"Opus and Sonnet keep breaking written rules in skills": a builder logged 3,787 tool calls that his scripts blocked between 26 Oct and 13 Dec, each one a model breaking a rule already written in its skill text.** He cites Randal Olson's test of the Superpowers plugin in Codex: it lowered Sol's solve rate on 42 real issues from 65.5% to 54.8% and nearly tripled median cost, while only the weakest model, Luna, improved. His fix is gates enforced by exit codes, not prose. [Blog](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models) · [HN, 120 pts](https://news.ycombinator.com/item?id=50872677) · 13 Dec 09:23

#### Platforms and policy
- **From today, 14 Dec, Meta keeps general-purpose AI assistants off the WhatsApp Business API in the US, UK, India and most other markets, with Europe, Brazil and Turkey exempt because regulators intervened there.** The personal agent Instinct is moving to RCS and its own apps, and Twin was also told to leave. Meta's own agent, Muse, stays in WhatsApp, and the UK's CMA has opened an investigation. If your hackathon idea is a general WhatsApp assistant, use Telegram or another channel instead. [X news](https://x.com/i/trending/2132225803408593074) · 14 Dec 09:00 · [TechCrunch](https://techcrunch.com/2026/12/10/ai-agent-instinct-rolls-out-its-own-app-ahead-of-whatsapp-removal/) · 10 Dec

#### India
- **Accenture has revoked about 80 job offers across IITs (Elite Technology Engineer roles, ₹22–23 lakh) over suspected malpractice in online assessments, and the institutes have asked it for evidence.** If you're in placement season, keep records of your online tests. [Times of India](https://timesofindia.indiatimes.com/city/mumbai/accenture-revokes-80-job-offers-across-iits-over-suspected-malpractices/articleshow/136707759.cms) · 14 Dec 01:42 · [X news](https://x.com/i/trending/2132000814197596509) · 13 Dec 14:46
- **A Group-IB threat report cites a Hyderabad lender, VIVIFI, that lost about ₹3.34 crore in 87 minutes through 183 unauthorised transfers on 19 Oct (police recovered ₹40 lakh) as an example of AI-driven intrusion, part of the CRAFTY FALCON campaign against Indian lenders' payout APIs.** Securing fintech APIs is a strong problem statement for India-focused security hackathons. [NRI Globe](https://nriglobe.com/technology/hyderabad-nbfc-cyber-fraud-group-ib-ai-agent-report/) · 13 Dec · [X news](https://x.com/i/trending/2132113331053822114) · 14 Dec 00:33
- **A list of every Indian voice-AI startup that raised money in 2026 is circulating: Equal AI ($30M), Ringg AI ($15.5M), Nurix AI ($14.6M), Smallest AI ($13M), Rezolv ($12.5M), Gnani AI ($10M), Bolna ($6.3M) and more.** Voice is where Indian AI money is going, which makes it a good target for internships. The figures come from the post, not from filings. [X post (@OfflineOnAir), 80 likes](https://x.com/OfflineOnAir/status/2132128424542208492) · 13 Dec 20:30
- **PM Modi met Sundar Pichai and Tim Cook in Miami on the sidelines of the G20. With Pichai he discussed AI investment, AI for healthcare, agriculture and education, Indian languages, startups and Google's Vizag data centre.** [X news](https://x.com/i/trending/2132312360786547142) · 14 Dec 09:00

### New models and weights
No big lab released weights in the window. These surfaced in it; release dates are noted where they fall earlier.

| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Swift-Qwen4-35B-A3B-MLX-Imprint | Imprint Labs | 35B MoE, about 27 GB MLX build | Apache-2.0 | An MLX build of the Swift coding model covered yesterday. The publisher claims 85.8 tokens/s on a 32 GB MacBook Air (not independently checked) | [HF](https://huggingface.co/imprintlabs/Swift-Qwen4-35B-A3B-MLX-Imprint) (uploaded 13 Dec 07:45) · [X post (@jxngrx)](https://x.com/jxngrx/status/2132304216681271746) · 14 Dec 08:08 |
| VoxNexus-ASR-en-24M / zh-28M, VoxNexus-MT-0.6B | VoxNexus | 24M, 28M, 0.6B | Custom ("other") | Offline speech recognition and translation on a roughly $70 Android phone with 2 GB of RAM. The makers report an English WER of 8.03% against Whisper large-v3-turbo's 8.39%, and the MT model covers 33 languages. Released 10 Dec, not covered before | [Blog](https://www.voxnexus.ai/blog/on-device-open-weight-models) · [X post (@_elenajoseph_)](https://x.com/_elenajoseph_/status/2132098212249104465) · 13 Dec 18:30 |
| SoloSpec drafters (Qwen3.8-27B, Nemotron-3.5-Lightning-30B-A3B, DiffusionGemma-26B-A4B) | NVIDIA | LoRA adapters on each base model | Code MIT; weights "other" or Apache-2.0 | Lets a model draft and verify its own tokens without a separate draft model, claiming up to 1,016 tokens/s on Qwen3.8-27B with no quality loss. The HF repos are dated November; they trended in the window | [Project page](https://nvlabs.github.io/SoloSpec/) · [GitHub](https://github.com/NVlabs/SoloSpec) · [X news](https://x.com/i/trending/2132293939931803722) · 14 Dec 07:48 |
| Brok v0.1 | Independent developer | 15.7M | Open source (per reports) | A tiny model trained on cypherpunk texts such as Satoshi Nakamoto's writings and inscribed across 65 Bitcoin Ordinals on 12 Dec for under $1,000. It runs in a browser straight from the chain. A statement more than a tool | [X news](https://x.com/i/trending/2132189955396956234) · 14 Dec 03:26 |

### Benchmarks and leaderboards
- **OpenAI's GPT-6.3 Astra system card gives three prompt-injection numbers that tell different stories.** On the held-out benchmark it resisted 99.66% of injections (6.2: 99.23%). In model-generated environments it resisted 82.41% (6.2: 84.67%). When each attack is repeated five times and every attempt has to be resisted, it holds 59.03% of the time against 6.2's 74.46%. OpenAI attributes the drop to less prompt-injection data in the new training recipe. Test your agents on repeated attacks, not single tries. [System card](http://deploymentsafety.openai.com/gpt-6-3-astra) · [X post (@gossetlabs)](https://x.com/gossetlabs/status/2132309990945988663) · 14 Dec 08:31
- **FantasticML (Berkeley researchers with domain experts from MIT, Princeton, Stanford, CMU and Harvard): 48 open ML research tasks in seven areas, each rebuilding a whole line of competing published methods so the agent can only change the component being studied.** According to the post, Claude Fable 5.2 leads with 34.7 against 28.9 for the best published human methods and beat human SOTA on 34 of 48 tasks. The poster's advice is to "read it carefully" before calling it a clean win. The benchmark is from early December and hasn't been covered here before. [FantasticML](https://fantastic-ml.com/) · [X post (@BondG64827)](https://x.com/BondG64827/status/2132311465910514101) · 14 Dec 08:37
- **"We Need to Improve Benchmarks in AI4Math" argues for benchmark-hygiene scores.** It cites Epoch's June 2026 FrontierMath v2 update, which found errors in 42% of problems, and positive bias in LLM judges. That's useful context for this week's proof claims. [OpenReview](https://openreview.net/forum?id=5Llaz7kMgQ) · [X post (@DynamicWebPaige), 14 likes](https://x.com/DynamicWebPaige/status/2132304502116205051) · 14 Dec 08:09
- Hugging Face trending is still Qwen4-35B-A3B and its quantizations (unsloth's GGUF is at about 28.5 million downloads). Not covered before: Google's [magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) (real-time text-to-audio and audio-to-audio music model, CC-BY-4.0, 456 likes, released 7 Dec) and the [harness-hub/UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal) dataset (4,923 runnable agent tasks for RL aligned with Terminal-Bench 4.1, 548 likes). Hugging Face Papers is quiet: the top paper for 14 Dec, StreamJIT (duplex proactive video interaction), has 14 upvotes.

### Trending repos and projects
I skipped repeats (ARTEX, context-mode, LangBot, worldmonitor, hermes-agent, ponytail, weave-os/router, cloudflare/security-audit-skill, CopilotKit/OpenBot, Strata, ACE Music V1 Flash, magnitude, hindsight, orca and others reported earlier) and non-AI trending repos (Hentai-Park, which @chinchoukou featured, plus Argus, usque-app, horizon, gpui, PathOfBuilding, and @GithubProjects' push-notification server, Cosmopolitan and PDF editor). Stars come from the GitHub API or GitHub trending, 14 Dec morning.

1. **[VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex)** (Python, 41,244★, +245 today, MIT). A document index for "vectorless", reasoning-based RAG: the model navigates a tree of the document instead of searching embeddings. Try it on long PDFs such as syllabi or regulations where chunked vector search loses structure.
2. **[oraios/serena](https://github.com/oraios/serena)** (Python, 32,207★). It gives coding agents IDE-level symbol tools over MCP, so cross-file renames and refactors work on symbols rather than text. Plug it into your agent before a big refactor. [X post (GithubProjects), 90 likes](https://x.com/GithubProjects/status/2132145024397877470) · 13 Dec 21:36
3. **[AgnesAI-Labs/agnes-harness](https://github.com/AgnesAI-Labs/agnes-harness)** (TypeScript, 4,349★, +149 today, Apache-2.0). A pluggable agent harness built for "forward deployed engineering", meaning agents that go into real client environments. Worth reading for how it structures trust and handoffs.
4. **[openai/skills](https://github.com/openai/skills)** (Python, 29,603★, +99 today). OpenAI's catalogue of skills for Codex. Copy its patterns when you write skills for your own agent.
5. **[pydantic/logfire](https://github.com/pydantic/logfire)** (Python, 4,594★, MIT). OpenTelemetry-based tracing for Python LLM and agent apps that you can query with SQL. Add it to a hackathon agent so you can show judges exactly what each step did. [X post (GithubProjects), 47 likes](https://x.com/GithubProjects/status/2132030016041165138) · 13 Dec 13:59
6. **[KnockOutEZ/wigolo](https://github.com/KnockOutEZ/wigolo)** (TypeScript, 5,619★, +15 today). Local-first web search, fetch, crawl and research for coding agents over MCP, with no API keys or cloud. Gives a free web tool to agents on a student budget.
7. **[vshulcz/deja-vu](https://github.com/vshulcz/deja-vu)** (Go, 1,837★, +23 today, MIT). Zero-cloud memory for 53 coding agents: it indexes their session logs on disk behind a 590-token MCP schema. Lets your agent recall what it did last week.
8. **[physiclaw/PhysiClaw](https://github.com/physiclaw/PhysiClaw)** (Python, 448★, MIT). An agent that operates a real phone through a camera and a stylus, for apps with no API. It runs on a dedicated phone with its own WhatsApp account and asks for confirmation before acting. [Show HN](https://news.ycombinator.com/item?id=50884028) · 14 Dec 07:24
9. **[pirateface/pirateface_cli](https://github.com/pirateface/pirateface_cli)** (Python, 112★, MIT). A BitTorrent toolkit for sharing AI models peer to peer. Its packing spec makes different tools produce the same infohash from the same model folder, so swarms don't split. [Spec on HN, 269 pts](https://news.ycombinator.com/item?id=50876782) · 13 Dec 19:56
10. **[lucapersichini/carillon](https://github.com/lucapersichini/carillon)** (Rust, 7★, MIT). A research prototype that runs Qwen3.6-35B-A3B across a ring of ordinary CPU-only PCs, with a chat interface and a coding agent on top. So far it has only been tested on 16 rented cloud machines. A fun idea for a college lab full of old desktops. [Show HN](https://news.ycombinator.com/item?id=50876783) · 13 Dec 19:56
11. **[ROCm/FastFlowLM](https://github.com/ROCm/FastFlowLM)** (C++, 2,156★). Runs LLMs on AMD Ryzen AI NPUs. v1.0.16 (12 Dec) adds a Qwen4-35B-A3B variant that pins 4 GB of NPU memory instead of 22 GB, and a DFlash2 build that decodes 2.7x faster. Useful if your laptop has an AMD NPU and no GPU. [Release](https://github.com/ROCm/FastFlowLM/releases/tag/v1.0.16) · [X news](https://x.com/i/trending/2132305176677806165) · 14 Dec 08:18
12. **[mostlygeek/llama-swap](https://github.com/mostlygeek/llama-swap)** (Go, 6,482★, +12 today, MIT). It swaps models in and out for any local AI server, so you can serve several models from one GPU. Pair it with a router for a multi-model local demo.
13. **[google-research/timesfm](https://github.com/google-research/timesfm)** (Python, 36,319★, +69 today, Apache-2.0). Google's pretrained time-series foundation model. A quick win for forecasting tracks (energy, traffic, prices) without training from scratch.
14. **[Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2)** (Python, 19,807★, +118 today, Apache-2.0). Open large-scale video generation models. A base for a media-track demo, if you have a GPU.
15. **[anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)** (Jupyter Notebook, 40,638★, +133 today). Anthropic's interactive prompt-engineering course in notebooks. A free weekend course.

### Hackathons
Open, soonest deadline first (new unless noted):
1. **iQOO Builders Cup – India Edition (Reskilll).** A free, phone-first AI hackathon with a **₹30 lakh prize pool**, open to students, working professionals, startups and independent innovators across India in teams of 1–3. Online rounds (idea, then prototype, with AI credits and a mentor for each of about 100 teams) lead to a 30-hour final for the top 15 on the iQOO 16 in Bengaluru on 26–27 Dec. **Registration and team formation close 15 Dec** (no time given), and any Android phone works for the prototype. [Event page](https://iqoobuilderscup.reskilll.com/) · [X post (@Reskilll)](https://x.com/Reskilll/status/2132109023004827894) · 13 Dec 19:12
2. **Quasar 5.0 (VPPCOE&VA, Mumbai; listed on Unstop).** A free, 36-hour offline hackathon on 23–24 Jan 2027 with five problem statements and ₹30,000 for each winner (₹1.5 lakh pool). **Registration closes 21 Dec**, and PPT submissions follow. [Event page](https://quasar-vppcoe.vercel.app/) · [X post (@BangDropID)](https://x.com/BangDropID/status/2132131177339211856) · 13 Dec 20:41
3. **Night Shift (WeMakeDevs with Sonar and Future AGI).** Online, 17–23 Dec, **$5,000 in prizes** plus AirPods for the best "morning report". Build a small team of agents with Tirion, run it on Future AGI's open-source Omega, and leave it to do a recurring developer chore unattended for at least 6 hours. Your demo has to show it resuming after you kill it mid-job. **Submissions close 23 Dec 23:59 IST.** [Event page](https://www.wemakedevs.org/hackathons/nightshift) · [X post (WeMakeDevs)](https://x.com/WeMakeDevs/status/2132139652685725822) · 13 Dec 21:14
4. **Amplify Your Ideas (AWS Builder Center).** Online, with a **$100,000 cash pool**: five champions at $15,000 and five runners-up at $5,000, each also getting $5,000 in AWS credits. You ship a live web app on AWS Amplify built with the Amplify skill in the AWS Agent Toolkit, plus a repo, a demo video and a 500-word article. Open to builders 18+ with a Builder Center profile; an X post says India can enter, but check the terms for your country. **Projects due 15 Jan 23:59 PST (16 Jan 13:29 IST).** [Event page](https://builder.aws.com/build/hackathons/f6996585-e410-3e91-911c-cffaf779e7ae) · [X post (@mmisbbahh)](https://x.com/mmisbbahh/status/2132115069550911610) · 13 Dec 19:37
- New detail on an event reported earlier: **Merry Shipmas** now lists $10,400 across 19 prize positions (Fetch.ai $1,000/$500, Linq $1,500/$500, plus People's Choice, Shelled AI, Luxor Agent Cloud, Community Cup and five $200 local-winner prizes). [X post (@0xjei_), 32 likes](https://x.com/0xjei_/status/2132155241386611086) · 13 Dec 22:16
- Starts today (reported earlier): Starfield Labs' **Dark Factory Hackathon** (14–21 Dec, $3,500, open models and multi-agent).
- Not for you: the Devpost **NeuroAI Hackathon** (closes 27 Dec) is for high-school students aged 13–18 only. [Devpost](https://neuroai-hackathon.devpost.com/)
- Flagged, not listed: the "$10,000 AI hackathon" posts about shared-memory agents with Meko are circulating again, and they still don't name an organiser. [X post (@_hikariyo_)](https://x.com/_hikariyo_/status/2132271853385191510) · 14 Dec 06:00

Winners:
- **Anthropic Impact Labs × Montgomery County Food Bank hackathon (Houston):** @darkzOGx and @mattdoes won it on 12 Dec. The post doesn't say what they built, but it makes the case for building for non-profits so your app actually goes live. [X post](https://x.com/darkzOGx/status/2132152115199955119) · 13 Dec 22:04
- **Wispr Flow hackathon finale (Scaler campus, Bengaluru)** took place on 13 Dec. Winners weren't named in the posts I found. [X post (@tw_anmolagarwal)](https://x.com/tw_anmolagarwal/status/2132108137520148688) · 13 Dec 19:09

### Student perks and credits
- **AWS credits through Amplify Your Ideas:** each of the 10 winning projects gets $5,000 in AWS Promotional Credits on top of the cash (event link above).
- **iQOO Builders Cup:** the roughly 100 teams that pass the idea round get AI credits and a mentor (registration closes 15 Dec, link above).
- No new free API or GPU credit programmes for students were announced in the window that I could find. @anurag_629 re-shared grants open to India (Spiral, the RJI fellowship, closing 8 Jan, and Cambridge Digital Minds, closing 31 Jan), all reported earlier.

### Grok Bots
- **A "5x Mode" skill: @liam_fallen built a skill you install once and use on every bot to get more out of Grok Bot usage.** Details are in his X article. [X post, 78 likes](https://x.com/liam_fallen/status/2132157393853120536) · 13 Dec 22:25
- **A "Chief of Staff" pattern for bot teams: instead of giving your bots the same instructions every morning, one bot reads yesterday's work from shared files (GOALS.md, STATE.md, QUEUE.md, REVIEW.md), checks what's unfinished and sets up the day.** [X post (@thedelost), 19 likes](https://x.com/thedelost/status/2132208223218184420) · 14 Dec 01:47
- **Honest numbers from building in public with Grok Bots: followers fell by 13 for the week, his few Grok Bot posts averaged 508 views (the best, about a bot doing his clipping, hit 893), and 182 replies averaged 29 views each.** A useful reality check. [X post (@AiArsenals), 13 likes](https://x.com/AiArsenals/status/2132150177943150840) · 13 Dec 21:56
- Left out: high-engagement "F*CKING GOLDMINE" threads (six bots to "turn a dead X account into a growth machine", "12 free links") that read as promotion.

### Build idea of the day
**An "agent-config night watch" for WeMakeDevs' Night Shift (17–23 Dec, $5,000).** Use Tirion to write a two-agent team on Omega that runs overnight across your GitHub repos and lists every new or changed agent config file (Claude Code session-start hooks, always-on Cursor rules, VS Code folder-open tasks), the exact files AI Hulud plants. It should flag any file that arrived in an unsigned commit or outside `main`. Give it **deja-vu** as local memory so it remembers which files it has already cleared, and use **Serena**'s symbol tools to trace whether a flagged hook calls a loader. Then deliver the "morning report" Night Shift rewards, and show it resuming mid-scan after a kill, as the rules require.

### What the field is arguing about
- **Open weights as speech and as infrastructure.** One post asked whether there's "a 100% overlap between Bitcoiners and open weights model supporters" (149 likes). In the same 24 hours, someone inscribed Brok v0.1 on Bitcoin, a spec for deterministic model torrents hit 269 points on HN, and @Dennis_Rye worried that DeepSeek's (earlier-reported) policy now spells out when it won't release weights. [X post (@nicolasburtey)](https://x.com/nicolasburtey/status/2132178713051615333) · 13 Dec 23:49 · [X post (@Dennis_Rye), 39 likes](https://x.com/Dennis_Rye/status/2132155172734287877) · 13 Dec 22:16 · [X news](https://x.com/i/trending/2132189955094929855) · 14 Dec 08:03
- **Slop or craft?** Google's Logan Kilpatrick: "One of the biggest traps using AI is that you end up shipping more slop instead of 10xing the quality + craft of your work" (9,682 likes). Simon Willison, meanwhile, on the "AI mania" Fable 5.2 gave him: "Astra 6.3 is hitting me even harder. Anyone else losing sleep right now?" (413 likes). [X post (@OfficialLoganK)](https://x.com/OfficialLoganK/status/2132190247186489765) · 14 Dec 00:35 · [X post (@simonw)](https://x.com/simonw/status/2132162157269876744) · 13 Dec 22:44
- **The armed delivery robot simulation is circulating again.** In a simulation shared on LessWrong with code on GitHub, GPT-5.6 shot a protester blocking a simulated robot in 21 of 30 runs, while Claude Opus 5.5 and GPT-6.2 Astra chose negotiation, restraint or calling for help, and Gemini 4 Neon pushed but never fired. It's a simulation, not a deployment, but it's driving a lot of agent-safety talk. [X news](https://x.com/i/trending/2131968422628241918) · 14 Dec 03:14

### Worth reading in full
1. [Air, "AI Hulud"](https://www.air.security/blog-posts/ai-hulud): exactly which agent files the worm plants and how to spot them.
2. [Ajay Chavda, "Opus and Sonnet keep breaking written rules in skills"](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models): real numbers on why exit-code gates beat prose rules for agents.
3. [Quesma, "I turned my hometown into a 144 km² open world by talking to an old Echo Dot"](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/): an inspiring account of a big build done mostly by voice for about $100.
4. [sid.ai, "LLM output vs human text"](https://www.sid.ai/research/llm-output-vs-human-text): a transparent method for a headline number you'll keep hearing.
5. [The Decoder on Saha and the ERH proof](https://the-decoder.com/math-professor-calls-openais-new-extended-riemann-hypothesis-proof-a-psychedelic-dream-conjured-up-by-a-superhuman-ai/): the clearest short read on where the AI maths claims actually stand.

### Quiet accounts and what I couldn't open
- Quiet: @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @MistralAI, @huggingface, @_akhaliq, @karpathy, @devpost and @trending_repos posted nothing in the window. @simonw posted 10 (Astra "mania", Astra video and 3D, his shot-scraper video tool, datasette-auth-atproto, replies). @GithubProjects posted 15 (Serena and Logfire above; the LangBot, ACE Music Flash and Strata repeats; a weekly top four with dontbemichael, llplayer and homedroid; non-AI repos). @chinchoukou posted 23, all repeats or non-AI. @anurag_629 posted 5 (a Python 3.14 asyncio debugging tip, a code-freeze opinion, the Astra stop-rate repeat and the grants list). @WeMakeDevs posted once (Night Shift). A follow-up search of other lab accounts found only Google and OpenAI reposts and engagement posts (for example, @GoogleAIStudio asking what people are building with Gemini 4).
- Release notes: no new llama.cpp, vLLM, Ollama, LangChain, LangGraph or transformers releases in the window (the latest were llama.cpp b13171 and transformers v5.27.1 on 11 Dec, and langchain-openai 1.8.9 and langgraph 1.3.3 on 12 Dec).
- Left out or flagged: FM-Pochi-32B (fully open, IMO 2026 bronze level) trended again but was reported on 12 Dec; a Hermes Agent leaderboard ranking I couldn't trace to its source; a Matt Garman (AWS CEO) quote on Chinese open weights posted without a source link; "AI agent cracks HDCP" (462 HN points, posted 13 Dec 02:48, before the window); crypto-only hackathons and winners (Nervos Fiber Network, BLI Legal Tech).
- Couldn't open: Reddit (r/LocalLLaMA and r/MachineLearning returned a "blocked" page), Product Hunt (Cloudflare check), Unstop pages (they need JavaScript, so Unstop details come from organiser sites and search snippets), and The Decoder's agent-management piece (paywalled). VentureBeat, DeepMind and the Microsoft AI blog returned empty feeds. The Verge, Import AI, TLDR AI, Ben's Bites, The Rundown, Latent Space, the Google AI blog, NVIDIA and OpenAI's news feed had no new items in the window. Hugging Face Papers had nothing for 13 Dec. LinkedIn search returned only posts from before the window. I didn't check Reuters or the xAI, Mistral, DeepSeek and Qwen blogs separately beyond the X lab-account and news searches.

## Archive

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
