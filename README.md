# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-07

## X Brief — Monday 7 Dec 2026 (window: 6 Dec 09:00 → 7 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (208 posts pulled and ranked by engagement: 64 from the accounts, 144 from the searches), plus 136 more from 7 follow-up searches on the NSA cryptography report, lab accounts, India AI, student perks, hackathons, product launches and ChatGPT Dots, and 17 posts opened in full; GitHub trending; Hugging Face trending models and Papers; the Hacker News front page and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, TechCrunch, The Decoder, Ars Technica, Reuters (via a syndicated copy), Simon Willison, Latent Space, TLDR AI, Ben's Bites, Import AI, The Rundown, lab blogs (OpenAI, Google, Hugging Face, NVIDIA, DeepMind, Mistral, Microsoft AI) and Indian sources (Inc42, Hindustan Times); Devpost, Unstop and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **Reuters reports the NSA is weighing the toughest US limits on cryptography research since the 1990s, aimed at AI labs.** The ideas include security clearances for AI staff doing sensitive crypto work and an NSA "first look" at major code-breaking findings. Google, OpenAI and Anthropic have reportedly already paused that research at the agency's request.
- **India's Soket AI released EKA-1 under Apache-2.0: 26.3B parameters, 3.6B active, built for Indian languages with IndiaAI Mission funding.** Microsoft's MAI Transcribe 2.5 (65 languages, $0.10 per hour of audio) was big on Hacker News, and MeitY delayed its AI consultation paper again so it can cover advanced models and post-quantum encryption.
- **For you:** **VYTRON'26** (online, ₹1,00,000 pool) closes registration **tonight at 00:00 (8 Dec)**. **HackTheFuture** (free, Agentic AI track, ₹30,000 plus internships and $600 in AI credits for every participant) is open until **23 Dec 13:00**.

### The one thing that matters most
**After last week's news that AI had found weak spots in encryption, the US government now wants a say in who does that research and who sees the results first.** Reuters (Raphael Satter, citing sources) reports that the NSA is weighing sweeping restrictions on AI-powered cryptography research. The proposals include US government security clearances for people in the AI industry doing sensitive cryptography work, limits on commercial AI users finding weaknesses in algorithms, and an NSA "first look" at significant AI code-breaking findings. Google, OpenAI and Anthropic have already paused this research at the NSA's request: Google stopped in November and Anthropic has been on hold since October, which per one source has cost it nearly two months. Reuters couldn't determine whether the rules would be formal or how they'd be enforced. It would be the strictest US restriction on cryptography since the 1990s. Christopher Soghoian told Reuters "There is no way to maintain a monopoly over math", and Sam Altman said the government is "going to have strong opinions" ([Reuters](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) · [syndicated copy](https://www.aol.com/articles/exclusive-us-nsa-weighing-restrictions-200234000.html) · [HN, 191 pts](https://news.ycombinator.com/item?id=50787397), 7 Dec 01:59). Why it matters to you: if you planned a security project that points an LLM at real cryptographic algorithms, expect providers to refuse more of those requests. Projects that help people *migrate* to post-quantum crypto are still fair game and timely.

### AI news

#### The encryption fallout
- **OpenSSH added composite ML-DSA-87 / ECDSA P-384 keys, pairing a post-quantum signature with a classic one.** It was the weekend's most-discussed security commit (412 points on HN). [OpenSSH commit](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94) · [HN](https://news.ycombinator.com/item?id=50781297) · 6 Dec 11:07
- **ecdlp.live is a daily "speedrun" and live canary that tracks how fast elliptic curves can actually be broken, with an open-source Rust CLI.** It lets you check the claims about curves against real numbers rather than rumours. [ecdlp.live](https://ecdlp.live/) · [GitHub](https://github.com/grittygrease/ecdlp.live) · [HN, 238 pts](https://news.ycombinator.com/item?id=50785772) · 6 Dec 23:14

#### Models, APIs and research
- **Microsoft's MAI Transcribe 2.5 covers 65 languages, transcribes an hour of audio in under 6 seconds, takes up to 10,000 bias keywords and costs $0.10 per hour of audio.** Posts cite 23% lower WER and 66% lower diarization error than MAI Transcribe 2. Cheap transcription with your own glossary is the base layer for any lecture-notes or meeting-agent project. [Microsoft AI](https://microsoft.ai/news/mai-transcribe-2-5/) · [HN, 411 pts](https://news.ycombinator.com/item?id=50780836) · 6 Dec 09:33
- **Tencent's HyMath tested models on 140 unsolved maths problems and says its open model Hy4 solved Hammer's 1961 X-ray problem.** Hy4 honestly said it couldn't solve it in 7 of 8 attempts, gave a complete proof on the 8th, and with HyProver resolved the problem in all dimensions. GPT-6.1 Sol led on pass@1 at $1.55 a run. Tencent is releasing all the raw chain-of-thought traces. It was the day's top HN story (817 points). [Tencent Hy](https://hy.tencent.ai/research/hymath?langVersion=en) · [Results repo](https://github.com/Tencent-Hunyuan/Hyra-results) · [HN](https://news.ycombinator.com/item?id=50784883) · 6 Dec 21:34
- **The Clay Mathematics Institute called the formally verified Riemann proof by Anthropic mathematician Levent Alpöge "a moment of enormous historic significance", but won't pay the $1M prize until humans understand it and it gains broad acceptance.** [The Decoder](https://the-decoder.com/clay-mathematics-institute-calls-the-riemann-proof-a-moment-of-enormous-historic-significance-but-wont-pay-until-humans-understand-it/) · 6 Dec 18:30

#### Startups and platforms
- **Vibe-coding startup Anything is shutting down its app builder a year after a $100M valuation.** The editor goes off on 11 Dec, hosting ends on 4 Jan 2027 and you can export until 4 Mar. It recommends Replit. If your hackathon project lives on a hosted builder, keep an exported copy of the code. [TechCrunch](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/) · 7 Dec 03:12
- **Bloomberg's Mark Gurman says Apple could bundle apps with their own AI agents that Siri hooks into.** He calls it a "legacy approach". If it happens, an agent for your app becomes a new thing to build for iOS. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store) · 7 Dec 00:41
- **Pangram's CEO says its AI-writing detector shouldn't be treated as infallible.** Mixed human-and-AI text is its weakest spot. Worth knowing if a professor flags your assignment. [TechCrunch](https://techcrunch.com/2026/12/06/pangram-ceo-says-we-should-not-pretend-its-ai-detector-is-infallible/) · 6 Dec 22:02

#### India AI
- **Soket AI released EKA-1's open weights and technical report: a 26.3B-parameter hybrid of Mamba-2, latent MoE and MLA (52 layers) with 3.6B active per token, a 64K context and a 256K Indic-tuned tokenizer.** It was trained on a 13T-token corpus covering 39 languages, funded by the IndiaAI Mission, and has had SFT only, no RL. It's ungated. See the models table. [Hugging Face](https://huggingface.co/soketlabs/EKA-1) · [Technical report](https://soket.ai/reports/eka-1-technical-report.pdf) · [X post](https://x.com/The_Tradesman1/status/2129486167058067814) · 6 Dec 13:30
- **MeitY has delayed its AI consultation paper so it can cover advanced models and post-quantum encryption, and has given no new date.** Minister Vaishnaw had promised it "within a month" on 8 Oct. The approach will be sector by sector. [Hindustan Times](https://www.hindustantimes.com/india-news/meity-cites-developments-in-advanced-ai-models-as-consultation-paper-delayed-101796550934485.html) · 6 Dec 15:39
- **Inc42 on Rocket's crash: the Indian vibe-coding platform backed by Accel, Together Fund and Salesforce Ventures was raising $60M at a $500M valuation when due diligence reportedly flagged discrepancies.** It is now winding down by 31 Dec. Rocket denies wrongdoing, and Deloitte is reportedly in talks to acquihire about 50 staff. Together with Anything, that's two vibe-coding shutdowns in one weekend. [Inc42](https://inc42.com/features/rocket-crash-reality-check-for-indias-ai-dream/) · 6 Dec 11:00

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| EKA-1 | Soket AI (IndiaAI Mission) | 26.3B total, 3.6B active, 64K context | Apache-2.0 | An Indian open model. Its tokenizer uses 5% fewer tokens than Sarvam-105B's and 69% fewer than Qwen3's on Indic text, so Hindi or Tamil prompts cost less. Self-reported HumanEval 95.1 vs Qwen3.8-27B's 85.4 | See India AI above · card updated 6 Dec 15:30 |
| Qwen4-35B-A3B GSQ-RCO GGUF | IST Austria DASLab | Quants at 2.75–3.5 bits per weight | Apache-2.0 | Non-uniform quants, trending on HF with 569 likes. A way to run Qwen4-35B-A3B on a smaller GPU with llama.cpp | [HF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) · 5 Dec 23:57 |
| MAI Transcribe 2.5 | Microsoft AI | Not disclosed | Paid API ($0.10 per hour of audio) | 65-language speech-to-text with 10,000-keyword biasing and better diarization | See Models, APIs and research above |
| Nemotron Decision models | NVIDIA | Not stated | Not stated | Teased as "coming later this month" (1,301 likes) | [X post](https://x.com/NVIDIAAI/status/2129634598934151597) · 6 Dec 23:20 |

### Benchmarks and leaderboards
- **Check the column before you quote an ARC-AGI-3 score.** On ARC Prize's leaderboard, GPT-6.2 Astra scores 70.3% on the standard setup but 100.0% with its provider adapter ($29.5K). Fable 5.2 scores 81.2% standard and 97.7% with its adapter ($21.9K). Posts quoting "100%" were reading the adapter column. [ARC Prize leaderboard](https://arcprize.org/leaderboard) · [X post](https://x.com/Matt_Fitzpat/status/2129729725849329760) · 7 Dec 05:38
- **Yi-Chia Chen, who won the ARC-AGI-2 Grand Prize and placed 2nd on ARC-AGI-3, posted both solutions as open code.** Read them to see what a winning harness looks like. [X post](https://x.com/YiChiaChentw/status/2129701428361150517) · 7 Dec 03:46 · [ARC-Forge on GitHub](https://github.com/fieldsmodelorg/ARC-Forge) (Python, MIT-0)
- **PEAR is an ARC solver with no LLM, trained for under $20 on one GPU.** Its author reports 26.9% pass@2 on a 50-task evaluation (self-reported). It's a weekend-sized research project. [X post](https://x.com/0xPouare/status/2129620990837608524) · 6 Dec 22:26
- **Tencent's HYM140 benchmark is made of 140 open (unsolved) maths problems, so it can't be contaminated by training data.** GPT-6.1 Sol leads pass@1 (see AI news for the link).
- **On Hugging Face's 7 Dec Papers list, "MobileWorld-Safety" tests phone-using agents on 180 interactive tasks, covering app rules and whether agents ask for authorization only when needed.** The top paper, "Inverse VFX" (13 upvotes), recovers editable effect trees for Unreal Engine, Unity or Godot from text and video. [MobileWorld-Safety](https://huggingface.co/papers/2612.07271) · [Inverse VFX](https://huggingface.co/papers/2612.03822)

### Trending repos and projects
@trending_repos named RinDig/icm-architect repo of the day, with 2,810★ in 24 hours ([X post](https://x.com/trending_repos/status/2129548415017370035), 6 Dec 17:38). Most of @chinchoukou's trending explainers were repeats (Infisical, omlx, mattpocock/skills, Strata, llama.cpp, cursor/plugins, OpenUI, free-claude-code, chrome-devtools-mcp, awesome-design-md). These are the new ones:

1. **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)** (Python, 7,468★, +2,723★ today, #1 on Python trending). An agent skill that designs a process as an "ICM workspace", where the folder structure is the agent's architecture. Use it to lay out a multi-step hackathon agent your coding agent can follow.
2. **[unslothai/unsloth](https://github.com/unslothai/unsloth)** (Python, 81,731★, +476★ today). A local UI to run and train LLMs and diffusion models, supporting GGUF, MLX, Qwen4, DeepSeek-V4.1, Gemma 4 and FLUX. Fine-tune a small model on your own data on one GPU. [X post](https://x.com/chinchoukou/status/2129546485360673017) · 6 Dec 17:30
3. **[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** (Python, 159,991★, +606★ today). An AI design skill for your coding agent. Pair it with the "LLM UI smells" gist below so your demo doesn't look like every other AI app.
4. **[jesdga95/basalt](https://github.com/jesdga95/basalt)** (C++, 3,507★, +304★ today). A local inference engine for NVIDIA Blackwell GPUs. Worth testing if your lab or cloud credits give you Blackwell cards.
5. **[Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI)** (Go, 3,441★, +35★ today, AGPL-3.0). A swarm of recon, exploit and report agents that checks its findings with non-LLM verification oracles. Run it against your own project (only) before demo day.
6. **[krillinai/OpenCreator](https://github.com/krillinai/OpenCreator)** (TypeScript, 14,918★, +97★ today). Video translation and dubbing in 120+ languages inside an AI creator workspace. A ready base for an Indian-languages dubbing project.
7. **[CodebuffAI/freebuff](https://github.com/CodebuffAI/freebuff)** (TypeScript, 14,518★, +42★ today). "The free coding agent". Keep it in mind for when your paid coding-agent limits run out mid-hackathon.
8. **[umlx5h/LLPlayer](https://github.com/umlx5h/LLPlayer)** (C#, 4,859★, GPL-3.0). A language-learning video player with dual subtitles, AI-generated subtitles and live translation. You could fork it into a lecture player that subtitles in your own language. [X post](https://x.com/GithubProjects/status/2129646573076586907) · 7 Dec 00:08
9. **[Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist)** (C, 1,780★, MIT). Turns an Echo Dot into a local Home Assistant voice satellite. A cheap hardware front end for a local voice agent. [X post](https://x.com/GithubProjects/status/2129492042128699587) · 6 Dec 13:54
10. **[mozilla-ai/otari](https://github.com/mozilla-ai/otari)** (Apache 2.0, per the post). A self-hosted gateway for 40+ model providers, with budgets, guardrails, fallbacks and tracing, and it doesn't store prompts. Put it in front of your team's API keys so one runaway agent can't burn the budget. [X post](https://x.com/WasimShips/status/2129506889130184822) · 6 Dec 14:53
11. **[Google-Health/medgemma](https://github.com/Google-Health/medgemma)** (Jupyter Notebook, 1,697★). Google's MedGemma repo. A popular guide shows a fully offline family medical companion on Apple Silicon with MedGemma 2 that reads lab PDFs and maps results to LOINC and FHIR. [Guide](https://ashutoshai.com/showcase/guides/local-family-medical-companion) · [HN](https://news.ycombinator.com/item?id=50787943) · 7 Dec 02:56
12. **[ashishpatel26/500-AI-Agents-Projects](https://github.com/ashishpatel26/500-AI-Agents-Projects)** (Python, 41,144★, +77★ today). A curated collection of AI-agent use cases. Skim it when you need a problem statement fast.
13. **[Datasette Apps](https://simonwillison.net/2026/Dec/6/datasette-apps/)** (Simon Willison, day 6 of Datasette Advent). HTML+JS apps that run in a sandbox inside Datasette and query your data. A quick way to put a custom dashboard on a SQLite dataset. [X post](https://x.com/simonw/status/2129697003789779187) · 7 Dec 03:28

### Hackathons
Open, soonest deadline first (IST):
1. **VYTRON'26 (Droidecks, on Unstop).** An online hackathon for UG and PG students in teams of 2–4. The pool is ₹1,00,000 (₹50,000 to the winner). Registration closes **8 Dec 00:00** (tonight). Unstop lists it as free, but the details mention ₹79 per member. [Unstop](https://unstop.com/hackathons/vytron26-hackathon-droidecks-1786652)
2. **TechArenaX Vibe Coding Challenge, Season 01.** Build a web app with AI coding tools, solo or in pairs, for students, with $50 in prizes. Submissions run **7–10 Dec** (Bangladesh time, UTC+6). [Devpost](https://techarenax-vcc-s01.devpost.com/)
3. **BUILD 4 ALL (CS4ALL).** An online student hackathon, teams of up to 4, with free credits through its Discord. No cash prize is listed. It runs **5–12 Dec**. [Devpost](https://build4all.devpost.com/)
4. **Protocol-03 (Code Variant).** Online open innovation, teams of 1–4, all streams welcome. Prize amounts aren't listed. Register by **12 Dec 23:59**, and it ends 19 Dec. [Unstop](https://unstop.com/hackathons/protocol-03-code-variant-1836910)
5. **Cosmothon (Cosmino).** An astronomy-themed hackathon, free and open to everyone, solo or teams of up to 4, with ₹30,000 in prizes (₹15k/₹10k/₹5k). Register by **12 Dec 23:59**. [Unstop](https://unstop.com/hackathons/cosmothon-cosmino-1843777)
6. **TechFiesta'27 (PICT Pune).** For UG engineering students in teams of 1–6, with ₹3,50,000 in prizes. Register by **15 Dec 00:00**; it runs until 21 Feb. [Unstop](https://unstop.com/hackathons/techfiesta27-pune-institute-of-computer-technology-pict-pune-1842625)
7. **HackTheFuture (BuildX).** Free and online, teams of 1–4, with Agentic AI and Full-Stack tracks. Prizes are ₹30,000 plus paid internships, and every participant gets $100 in Inkloom and $500 in Adaption credits. Register by **23 Dec 13:00**. The hackathon runs **25 Dec → 4 Jan**. [Unstop](https://unstop.com/hackathons/hackthefuture-hackathon-buildx-1839918)
8. **CodeOfDuty (WeCodeCoders).** An Agentic AI track with the same ₹30,000, internships and credits package. Register by **26 Dec 04:30**. It runs **27 Dec → 6 Jan**. [Unstop](https://unstop.com/hackathons/codeofduty-hackathon-wecodecoders-1845013)
9. **DataForge (IIT Roorkee E-Summit'27).** Hybrid: a quiz, then a proposal, then a 24-hour on-ground finale, with ₹80,000 shared by the top 3. Register by **26 Dec 23:59**. [Unstop](https://unstop.com/hackathons/dataforge-e-summit-27-e-summit27-iit-roorkee-indian-institute-of-technology-roorkee-1832285)
10. **Kalpa 2026 Deep Tech Hackathon (Kairos Creative).** Free, online and 36 hours long, with a ₹1.5 lakh grand prize, three ₹75,000 track prizes, and up to ₹5 lakh through its Venture Lab. Register by **7 Jan 23:59**. [Unstop](https://unstop.com/hackathons/kalpa-2026-deep-tech-hackathon-kairos-creative-1829531)

Still open from earlier briefs: Reddit Game of the Day ($35k, 8 Dec), TryHackingMe BuildX, Rack It Up (register by 9 Dec 23:59), Edvinci (10 Dec), Surakshit Bharat (10 Dec), MLH Open Source Week (10 Dec 23:30), Gemini AI Hackathon at Anna University (10 Dec), Genisys MNIT (10 Dec), AWS MSP AI ($64k, 11 Dec), Hackday Dec (11 Dec 23:59), lablab Agent Stack 48 (11–13 Dec), Dark Factory (14–21 Dec), VAYUTHON (15 Dec), QNX (15 Dec), Women in Data (15–18 Dec), OfEd Agent Engineering (16 Dec), CodeWarriors (17 Dec 23:59), ForgeHacks (19 Dec), Codegeist (22 Dec), FRONTIER//26 (24/25 Dec), HyperLearningTech (25 Dec), AI for Humanity (27 Dec), Clone Hackathon (30 Dec), Interloop (31 Dec), Winter Data Science (3 Jan), Cloud9 × JetBrains (12/13 Jan), Twilio Voice AI ($30k, 25/26 Jan), HSIL Harvard (30 Jan), Ultimate AI Game (31 Jan), PICO (1 Feb) and AGENTRA (12 Feb). Winter Hacks with AWS (17–20 Dec) has now posted its prizes: ₹10 lakh in total, with $3,000 for first place and $1,000 each for seven more teams in AWS credits. The top 10 students skip screening for Amazon internship or full-time interviews. Solo or teams of up to 4, online ([WeMakeDevs on X](https://x.com/WeMakeDevs/status/2129533164087574878), 6 Dec 16:37). Further out: Beyond Limits 2027 (free, worldwide, ₹4.5 lakh in prizes, register by 1 Feb) ([Unstop](https://unstop.com/hackathons/beyond-limits-2027-beunwrapd-1844080)).

**Winners**
- **Cornell Frontier AI Evals Hackathon:** 200+ students built evals targeting where models still fail, across 7 tracks, with sponsors including OpenAI and Cognition. Building evals is a smart niche that few hackathon teams pick. [X post](https://x.com/hu_intheworld/status/2129721041362784583) · 7 Dec 05:03
- **Sapiens hackathon:** povwiki won 1st in the Taste Track plus an interview with Entrepreneur First. [X post](https://x.com/kimixero/status/2129439173782520216) · 6 Dec 10:23 · [Project](https://povwiki-v7.vercel.app)
- **Higgsfield Talent Contest:** "ANTHROPY" by kasheev won $200,000, from 3,000+ films, with $1M shared across 20 winners. [X post](https://x.com/romeaifest/status/2129548791942418692) · 6 Dec 17:39

### Student perks and credits
- **OpenAI Foundation Fellowship:** full-time for two years, with pay set by the host organisation. It needs 2+ years of experience, and India is one of 20 placement countries (no visa sponsorship). Applications close **6 Jan 2027**. It suits recent grads more than current students. I couldn't open the application page (403). [X post](https://x.com/anurag_629/status/2129769872028500106) · 7 Dec 08:18
- **Student credits roundup:** a post lists GitHub Copilot for students and Kiro's 1,000 credits a month for students. Check your eligibility before you count on them. [X post](https://x.com/WuRichard_/status/2129641198717378560) · 6 Dec 23:46
- **Zycus AI internship:** a 6-month hybrid AI internship in Mumbai. [X post](https://x.com/rozgarjobsdotin/status/2129453321488630180) · 6 Dec 11:20
- **Research deadlines:** a roundup of ML PhD and fellowship deadlines. The Cambridge ML PhD closes **8 Dec**. [X post](https://x.com/MLScientistcom/status/2129742749603692594) · 7 Dec 06:30
- **US-focused, for reference:** the Kleiner Perkins fellowship has software, design and physical-AI tracks, with rolling review until 31 Jan. [X post](https://x.com/nikhilchhajar/status/2129503981319889231) · 6 Dec 14:41

### Grok Bots
- **A quality-gate "Checker" bot that reviews the other bots' work before anything ships.** [X post](https://x.com/its_dad_io/status/2129737728321261665) · 7 Dec 06:10
- **A free directory of 165 Grok Bots in 23 categories.** [X post](https://x.com/imxhoaib/status/2129652501460750421) · 7 Dec 00:31 · [Directory](https://mxhoaib.github.io/grok-bots/)
- **dr eggbot v2 interviews you and then builds a single-job bot.** "One bot, one job" is a good starting pattern if you're new. [X post](https://x.com/raulcazacincu/status/2129576597543936430) · 6 Dec 19:30
- **A pastor and coffee roaster runs 7 bots plus their own apps.** It's a real-world look at a non-developer's setup. [X post](https://x.com/isaias_truth/status/2129728331645890847) · 7 Dec 05:32

### Build idea of the day
**A multilingual lab-report explainer for HackTheFuture's Agentic AI track (register by 23 Dec 13:00).** Follow the local MedGemma 2 guide to parse a family member's lab-report PDF offline. Then have Soket's EKA-1, with its Indic-tuned tokenizer, explain each result in plain Hindi, Tamil or Bengali, fine-tuned with Unsloth on a few dozen example explanations. Lay out the agent's steps as an icm-architect workspace, run Pentest-Swarm-AI against your own web UI before you submit, and say clearly on screen that it explains reports and doesn't diagnose.

### What the field is arguing about
- **Are local models good enough now?** A post with that title drew 538 points and 428 comments, the weekend's longest thread. I couldn't load the article itself (it renders with JavaScript). [HN](https://news.ycombinator.com/item?id=50783316) · 6 Dec 18:02
- **Is Claude Code spending your tokens on its own feedback?** A post claims Claude Code now drafts feedback to Anthropic by default, using the user's own tokens. It reached 198 points on HN. I haven't verified the claim. [X post](https://x.com/game00dev/status/2129709935953076495) · 7 Dec 04:19 · [HN](https://news.ycombinator.com/item?id=50788769) · 7 Dec 04:23
- **"Self-Sustaining Agents":** Mustafa Suleyman's post on agents that keep themselves running drew 2,495 likes. [X post](https://x.com/mustafasuleyman/status/2129423138874401075) · 6 Dec 09:20
- **Can a ChatGPT dot pay for itself?** Sam Altman suggested asking your dot to save you money (18,155 likes). Replies joked that the first thing it would cancel is Plus. [X post](https://x.com/sama/status/2129644484980085159) · 6 Dec 23:59
- **How far should we trust AI forecasts?** The Decoder shows that Hinton's prediction about radiologists rested on one former student. [The Decoder](https://the-decoder.com/why-you-shouldnt-blindly-trust-ai-predictions-from-silicon-valley/) · 6 Dec 23:04

### Worth reading in full
1. ["LLM UI Smells"](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb): a catalogue of the patterns that make AI-built UIs look generic, and how to avoid them. ([HN, 800 pts](https://news.ycombinator.com/item?id=50783703), 6 Dec 19:06)
2. [Vectoral, "LLM honeypot network"](https://vectoral.com/blog/llm-honeypot-network): 426,832 requests from 11,312 IPs in 4 weeks, the first malicious request within 5 hours, and 7.5% of requests hunting for secrets. Read it before you expose a model server. ([HN](https://news.ycombinator.com/item?id=50787125), 7 Dec 01:32)
3. [Latent Space, "The Case for AI Systems Engineering"](https://latent.space/p/aisys/): an argument for treating AI engineering as systems engineering. (7 Dec 03:22)
4. [Latent Space, alphaXiv's Top 100 papers of 2026](https://latent.space/p/neurips_2026_preview_alphaxiv_s_top_100_papers_of_2026/): a ready-made reading list for the winter break. (6 Dec 11:07)

### Quiet accounts and what I couldn't open
- Quiet: @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @MistralAI, @_akhaliq, @karpathy and @devpost (no posts in the window). @huggingface posted one repost (coding agents with HF Jobs and Container Repos). @simonw posted 7 times, mostly about Datasette Apps. @trending_repos posted once (icm-architect). @GithubProjects' 24 posts were mostly non-AI (PeerTube, Nginx bot blocker, Laravel tenancy, doory, tubehaus, phonebox, apkstart) or repeats (Strata, OpenUI, It's a Plan, ArtexPot, happier, nightshift, opengame, luna-translator). @chinchoukou posted 27 times, almost all repeats, plus wacrm and bitcoin, which aren't AI. @anurag_629 posted the fellowship above and an SQL card. @WeMakeDevs posted Winter Hacks and a re-share of Precedent Graph (reported 7 Nov). Release notes: llama.cpp b13032–b13042, vLLM v0.35.0rc2 and langchain-core 1.9.2, with nothing from Ollama, LangGraph or transformers. Not repeated because already reported: ARC Prize results, Amazon Ergo, the Qwen4-35B-A3B base model, MiniMax M4, ChatGPT Dots on Plus, and the grok-bot.directory and NewCore bot posts.
- Couldn't open: Reuters directly (401, so I used a syndicated copy), Reddit r/LocalLLaMA and r/MachineLearning (403), Product Hunt (403), VentureBeat (429), the Anthropic RSS feed (404), the IAS page on the Lean resolution-of-singularities proof (403), the OpenAI Foundation fellowship page (403) and the "Local models are good enough now" article (JavaScript-only). lablab, MLH and Kaggle listings are JavaScript-only. Ars Technica, TLDR AI, Ben's Bites, Import AI, The Rundown and the OpenAI, Google, Hugging Face, NVIDIA, DeepMind and Mistral blogs had nothing new in the window. Stars come from GitHub trending and GitHub search because the GitHub API was rate-limited. debpalash/VoiceStudio didn't resolve on GitHub, so I left it out. EKA-1's and PEAR's benchmark numbers are self-reported.

## Archive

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
