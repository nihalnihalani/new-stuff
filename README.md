# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-28

## Daily X Brief — Monday, 28 Dec 2026

**Window:** 27 Dec 2026, 9:10 AM IST – 28 Dec 2026, 9:00 AM IST  
**Sources checked:** 15 X accounts (50 posts), 6 X searches (456 unique posts, ranked by engagement), GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter), Hugging Face (trending models, datasets, Spaces, daily papers), Hacker News (front page & Show HN), Product Hunt, r/LocalLLaMA & r/MachineLearning, OSS AI tool releases (llama.cpp, vLLM, Ollama, LangChain/LangGraph, transformers), AI news outlets & newsletters, lab blogs and changelogs, India AI coverage, Devpost, Unstop, MLH, lablab.ai, DoraHacks, Kaggle, Internshala, and LinkedIn search.

#### TL;DR
- **Labs are tightening what you can do with their models:** Google DeepMind added safeguards that stop Gemini from helping break cryptography, Anthropic switched off a hidden device check in Claude Desktop after developers found it, and an essay saying labs are "pulling up the ladder" hit 1,150 points on HN.
- **India moves on AI rules and big models:** MeitY's consultation paper asks whether frontier models should pass mandatory safety checks before launching in India, and MeitY says it will back at least two players to build a one-trillion-parameter model.
- **Trending builds:** MinerU (PDF → LLM-ready Markdown, +963 ⭐ today) and linkedin-skills (+675 ⭐) led the new trending AI repos. Open hackathons closing soonest: UrbanForge (29 Dec, 1:30 AM IST) and Hack The New Year 2027 with Nebius credits (29 Dec, 11:59 PM IST).

---

### The One Thing That Matters Most

**The rules for building on top of frontier models are getting tighter, and often without warning.** Google DeepMind started rolling out safeguards that stop Gemini from helping break widely used cryptography, and admits there may be "occasional" refusals that weren't needed ([Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)). Developers found an encrypted module in Claude Desktop that could read hardware IDs, network details and keystroke counts; Anthropic's Addy Osmani said it was a test to catch account farms, did not read chats, and has been turned off ([CASRAI](https://casrai.org/news/claude-desktop-device-check-umber-finch-turned-off-2026)). Josh Strange's essay arguing that Anthropic and OpenAI use "safety" to stop people building competing tools reached 1,150 points on HN ([essay](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/)). For a student builder: design hackathon projects so the model is swappable (an open-weights fallback or a router), and test any security-flavoured prompts before demo day.

---

### AI News

#### Labs and models
- **OpenAI says its AI proved the stronger form of the Birch and Swinnerton-Dyer conjecture.** Days after proposing a proof of the weaker form, OpenAI posted results it says prove the stronger version of this Millennium Prize Problem; both claims still need independent review. It's a strong AI-for-math signal, but wait for verification before repeating it. [The Decoder](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) · 27 Dec, 4:15 PM IST
- **Tencent's Hy World 3 turns text, images or panoramas into editable 3D worlds.** A coding agent turns objects in generated scenes into models you can move, swap or extend. Useful to watch for game, VR and robot-simulation demos (the article doesn't say whether weights are open). [The Decoder](https://the-decoder.com/tencents-hy-world-3-turns-text-or-images-into-editable-3d-worlds/) · 27 Dec, 3:24 PM IST
- **"Poisonless poisoning" plants backdoors with harmless prompt tweaks.** Researchers made a model give risky answers by adding a harmless word like "hey" to selected training questions, with every answer left unchanged. If you fine-tune on community data, check the prompts as closely as the responses. [The Decoder](https://the-decoder.com/poisonless-poisoning-lets-researchers-plant-backdoors-in-ai-models-with-tiny-tweaks-to-training-prompts/) · 27 Dec, 7:49 PM IST

#### Products, trust and security
- **Google DeepMind adds cryptanalysis safeguards to Gemini.** Defensive security, post-quantum migration and math proofs stay allowed, and the usage policy is being updated. Test crypto-related prompts before you rely on them. [TechCrunch](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/) · 28 Dec, 1:02 AM IST
- **Mistral tells some Vibe users that an intruder got into their cloud sandboxes on 3–4 Nov.** Source code, uploaded files, chat histories and stored credentials may have been exposed, and affected users are told to rotate credentials. Keep only test or least-privilege secrets in agent sandboxes. [CASRAI](https://casrai.org/news/mistral-vibe-sandbox-intrusion-source-code-november-2026) · 27 Dec, IST time not stated
- **Pangram's AI-text detector is less reliable than claimed.** XDA's testing found verdicts flip with quotation marks, paste method or detector version, and voice-dictated text came back 100% AI. Don't grade or moderate on detector scores alone. [The Decoder](https://the-decoder.com/pangrams-ai-detector-isnt-nearly-as-trustworthy-as-some-people-think-new-testing-shows/) · 27 Dec, 3:20 PM IST
- **Mercor study: expert judges preferred New Yorker finalists' captions over GPT-6.2 Astra's 74% of the time.** AI judges preferred AI captions and saw progress that human judges didn't. That's a warning for anyone who uses an LLM as the judge to evaluate writing. [The Decoder](https://the-decoder.com/ai-models-think-gpt-6-2-astra-is-hilarious-humans-dont/) · 27 Dec, 8:39 PM IST

#### Policy
- **China's draft AI law gets its first reading.** The draft has 81 articles, regulates AI by class and tier, and sets special rules for "key AI"; a first reading is not yet law. It's another major market moving toward a dedicated AI statute. [CGTN](https://news.cgtn.com/news/2026-12-28/China-s-top-legislature-mulls-draft-AI-law-1TeK8UwMjHa/p.html) · 28 Dec, ~8:35 AM IST
- **Trump warns that the chip export bill would make an attack on Taiwan "inevitable".** That reverses his statement last Thursday that he would sign it; both chambers passed it unanimously, and it becomes law unless he vetoes it before year-end. It matters for global AI compute supply. [TechCrunch](https://techcrunch.com/2026/12/27/trump-warns-republicans-that-chip-export-bill-would-make-attack-on-taiwan-inevitable/) · 28 Dec, 3:45 AM IST

#### India
- **MeitY weighs mandatory pre-launch safety checks for advanced AI models.** Its consultation paper also asks about statutory powers for the India AI Safety Institute, Indian representatives for foreign AI firms, and rules for agents (verifiable identity, revocable permissions, human approval); search results say comments are due 31 Jan 2027. If you build agents, read the agent and liability sections. [Storyboard18](https://www.storyboard18.com/digital/india-considers-mandatory-safety-checks-for-advanced-ai-models-ws-l-117582.htm) · 28 Dec, 8:01 AM IST
- **MeitY plans to back at least two players to build a one-trillion-parameter model.** The Secretary said nine start-ups have launched 15 foundation models under the IndiaAI Mission, and BharatGen said open weights are central to its 2027 plans. Open Indian models are ready-made bases for Indic-language projects. [The Hindu BusinessLine](https://www.thehindubusinessline.com/info-tech/we-are-working-to-support-at-least-two-players-to-build-one-trillion-parameter-ai-models-meity-secretary/article71861711.ece) · 27 Dec, 4:24 PM IST

---

### New Models and Weights

No major-lab base model came out in the window. These are the notable new releases on Hugging Face:

| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| ATD-Nano | anandh8x | 8.59M | Apache-2.0 | Turn-detection model for voice agents. It runs on one CPU core and decides every 320 ms whether the user interrupted or is just saying "mm-hm" | [HF](https://huggingface.co/anandh8x/ATD-Nano) |
| Vani Ultra Realtime | VaniAgent | 4B | CC BY-NC 4.0 | Full-duplex Hindi/Hinglish speech-to-speech for phone calls on one 24 GB GPU (research preview; its card says it mishears about 1 word in 3 on real calls) | [HF](https://huggingface.co/VaniAgent/Vani-Ultra-Realtime) |
| H3 Vanish Anything | subash | LoRA on MiniMax H3 | MiniMax H3 Community (gated; excludes EU, UK, KR, US) | Removes whatever you name from a video in one sentence, with no mask (48 likes) | [HF](https://huggingface.co/subash/H3-Vanish-Anything) |
| H3Depth | Rowan3D | LoRA + depth head on MiniMax H3 | MiniMax H3 Community | Consistent video depth in one sampling step on a 16 GB GPU, with a ComfyUI app for 3D video | [HF](https://huggingface.co/Rowan3D/H3Depth) |
| Pascal Mini Base | Aspas Labs | ~1.1B (267.6M active) | Not stated | Recurrent MoE base model pretrained from scratch on 15B tokens of Portuguese and English | [HF](https://huggingface.co/aspaslabs/pascal-mini-base) |

---

### Benchmarks and Leaderboards
- **DeepSeek V4.1 Flash 1214 tops DeepSWE at 80.0%, at $0.16 per task**, against GPT-6.3 Astra's 77.8% at $6.98, per [@nicolechirps](https://x.com/nicolechirps/status/2137356381112139950) (not checked against the leaderboard). A single-GB10 inference write-up for the same model is on HN: [Runtime Notes](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/).
- **Local LLM Leaderboard update:** @NielsRogge says Muse Glimmer 1.5 Ora's 3.1bpw quant (10.7 GB) is at #7 ([repost by @_akhaliq](https://x.com/_akhaliq/status/2137136710932902235)).
- **BenchLeader weekly (21–27 Dec):** Claude Opus 5.6 leads its index at 87.2 but fell 3.3 points, partly because of a 26 Dec change in how results are filed; Kimi K3.2 Flash entered at #28 of 401. [BenchLeader](https://www.benchleader.com/blog/week-2026-12-27)
- **Qwen4-35B at 160 tok/s on a 12 GB RTX 3060:** a developer's modified Strata hit 160.8 tok/s at 32K context and 91.7 tok/s at 256K, per [@crazyMLguy](https://x.com/crazyMLguy/status/2137377320885506236).
- No LMArena or SWE-bench change was reported by a primary source in the window.

---

### Trending Repos and Projects
1. **[opendatalab/MinerU](https://github.com/opendatalab/MinerU)** — Python — +963 ⭐ today, 87,372 total. Converts PDFs, Office documents and images into LLM-ready Markdown or JSON. Build a RAG tutor over your lecture notes or scanned textbooks. (Also #14 on [@chinchoukou](https://x.com/chinchoukou/status/2137368012579901667).)
2. **[sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills)** — Python — +675 ⭐ today, 8,176 total. Twelve Claude Code/Codex skills that write LinkedIn posts and comments, strip AI tells, and wait for your approval. Reuse the skill format for a "post my hackathon project" agent ([@chinchoukou](https://x.com/chinchoukou/status/2137322691925545098)).
3. **[thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)** — Rust — +1,183 ⭐ today, 2,512 total. A WeChat client with desktop, CLI and API access, built for AI agents. Shows how to give an agent a real messaging channel.
4. **Inferrax** ([@GithubProjects](https://x.com/GithubProjects/status/2137100182429028641), [link](https://osp.fyi/inferrax)) — Rust + Metal. An alternative to llama.cpp for Macs that hosts 95B-A7B MoE models in about 23 GiB and serves them through OpenAI- or Anthropic-compatible APIs. Run a big open model locally behind your hackathon app.
5. **[huggingface/funes](https://github.com/huggingface/funes)** — Rust — +287 ⭐ today, 1,694 total. Durable, searchable memory of your past agent sessions. Give a coding agent recall of earlier debugging sessions.
6. **Atticus** ([@GithubProjects](https://x.com/GithubProjects/status/2137257226570260808), [link](https://osp.fyi/atticus-mac)) — language not stated. A free macOS voice assistant that needs no API key: hold Control-Option-Space, speak, and it moves windows, finds files or reads your screen. A good base for an accessibility or voice-agent demo.
7. **[lusor-ai/lusor](https://github.com/lusor-ai/lusor)** — TypeScript — +58 ⭐ today, 1,882 total. Runs agents on real iPhones and Android devices in the cloud. Test a mobile UI-automation agent without owning the phones.
8. **[NVIDIA/warp](https://github.com/NVIDIA/warp)** — Python — +230 ⭐ today, 8,158 total. A Python framework for GPU-accelerated simulation, robotics and ML. Power a physics or robot-learning demo.
9. **[openai/whisper](https://github.com/openai/whisper)** — Python — +204 ⭐ today, 116,404 total. OpenAI's speech-recognition model, trending again. The classic block for a lecture captioner or voice-note tool.
10. **[microsoft/OmniParser](https://github.com/microsoft/OmniParser)** — Jupyter Notebook — 25,718 total. Screen parsing for vision-only GUI agents. Build a computer-use agent that works from screenshots.
11. **[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric)** — Go — 45,037 total. A crowdsourced library of prompts you can run from the command line. Script a personal summarise-and-extract pipeline.
12. **[gastownhall/gascity](https://github.com/gastownhall/gascity)** — Go — 1,720 total. An SDK for orchestrating multi-agent coding workflows. Coordinate several coding agents on one hackathon codebase.
13. **[vllm-project/aibrix](https://github.com/vllm-project/aibrix)** — Go — 5,277 total. Pluggable, cost-efficient infrastructure for serving GenAI inference. Put an open model behind a scalable endpoint.
14. **[yannabadie/agentrules-mcp-guard](https://github.com/yannabadie/agentrules-mcp-guard)** — Show HN ([HN](https://news.ycombinator.com/item?id=51078585)). Flags hidden Unicode in agent rule files and unpinned `npx` packages in MCP setups. Run it on your own agent configs, since ~10,000 malicious agent skills were reported this week (see the debates section).
15. **[T3 Code](https://www.producthunt.com/products/t3-code)** — Product Hunt, 196 points. An open-source app that runs all your coding agents from one place.

**Also:** llama.cpp shipped 13 builds in the window, including opt-in BF16 activations ([b13733](https://github.com/ggml-org/llama.cpp/releases/tag/b13733)) and faster top-k sampling ([b13735](https://github.com/ggml-org/llama.cpp/releases/tag/b13735)). vLLM, Ollama, LangChain/LangGraph and transformers had no releases in the window. Agent-Reach (+1,925 ⭐ in 24h, per [@trending_repos](https://x.com/trending_repos/status/2137156988572197079)), Horizon, DSH Go, Decepticon, pi-web and Astryx are still trending but were covered in earlier briefs.

---

### Hackathons

#### Open (soonest deadline first)
1. **[UrbanForge: Engineering Tomorrow's Cities](https://urbanforge.devpost.com/)** (Devpost) — Non-cash prizes and credits; every registrant gets 250 ProjectAAL credits. Online, with an AI & Automation track. Students 13+, all countries. **Deadline: 29 Dec, 1:30 AM IST** (confirmed on Devpost).
2. **[Hack The New Year 2027](https://unstop.com/hackathons/hack-the-new-year-2027-lgtm-1887611)** (LGTM with Nebius & Tavily, Unstop) — 5,000+ Nebius AI credits for winners. Online, 30 Dec – 1 Jan, teams of 1–5, free. **Registration closes 29 Dec, 11:59 PM IST** (Unstop listing).
3. **WeMakeDevs Checkmate** ([@WeMakeDevs](https://x.com/WeMakeDevs/status/2137195241912533145)) — $10,000 in cash and prizes, including a paid trip to Barcelona. Free, and registering by **31 Dec** enters you into an iPad draw, with the winner announced 1 Jan. The hackathon's own deadline wasn't checked this run.
4. **[KitBreeze All-India AI & Tech Hackathon 2027](https://internshala.com/competitions/kitbreeze-all-india-ai-tech-hackathon-2027/)** (Internshala) — ₹1,00,000 / ₹35,000 / ₹15,000 plus internship offers. Online, with a 48-hour build on 17–19 Jan; college students in India; ₹149 fee. **Internshala lists 31 Dec 2026** (not confirmed that this is when registration closes).
5. **[Neural Vault: Black-Box ML Challenge](https://unstop.com/hackathons/neural-vault-the-black-box-ml-challenge-neural-nexus27-neural-nexus27-the-ai-bootcamp-dy-patil-ramrao-adik-in-1880095)** (D.Y. Patil RAIT) — ₹8,000 / ₹4,000 / ₹3,000. Hybrid 3-hour modelling contest scored on F1; teams of 1–2. **Registration closes 1 Jan, 12:00 AM IST** (listing).
6. **[SYNAPSE'27 – Legal AI & Red-Teaming Hackathon](https://www.lawctopus.com/synapse27-the-legal-ai-red-teaming-hackathon-at-christ-university-bengaluru/)** (CHRIST University, Bengaluru) — ₹84,000 pool. Offline on 6–8 Jan; red-team simulated enterprise AI deployments; undergraduates across India. **Register by 1 Jan** (time not stated).
7. **[UEC BuildFest](https://uec-buildfest.devpost.com/)** (GDG UEC, Devpost) — Prizes to be announced. Online MVP build from 28 Dec to 3 Jan; ages 18–24, teams of 2–4; whether India is eligible is unconfirmed (the rules page returned 403). **Deadline: 3 Jan, 11:45 PM IST** (confirmed).
8. **[VentureForge: Winter Break Startup Challenge](https://ventureforge.devpost.com/)** (Devpost) — Up to $2,000 in Momen credit per winner, and $110 for every eligible participant. Online; students 13+. **Deadline: 4 Jan, 6:30 AM IST** (confirmed).
9. **[WEFARO AI Creator Challenge 2027](https://unstop.com/hackathons/wefaro-ai-creator-challenge-2027-win-a-custom-website-brand-identity-wefaro-1870723)** (Unstop) — The winner gets a custom website, brand identity, and a year of domain and hosting. Online, 7 days: turn a recurring manual task into an Agent Skill, MCP server or n8n workflow; individuals only, free. **Registration closes 4 Jan, 12:00 AM IST** (listing).
10. **[NSM – AI for Science Hackathon 2027](https://nsmindia.in/human-resource-development-nsm-ai-for-science-hackathon-2027/)** (National Supercomputing Mission) — ₹50,000 plus a "special surprise", and shortlisted teams get C-DAC HPC access. Proposal round, then online from 15 Jan; students and research scholars, teams of 2–5. **Proposals due 4 Jan, 11:59 PM IST, or when 600 submissions arrive** (confirmed on the organiser's page).

*Later deadlines:* [Agentic AI Hackathon, Ignisia '27](https://unstop.com/hackathons/agentic-ai-hackathon-ignisia27-mit-wpu-international-tech-fest-ignisia-international-tech-fest-mit-world-peac-1882169) (MIT-WPU, closes 4 Jan, 11:59 PM IST), [Data Blitz 2026](https://unstop.com/hackathons/data-blitz-2026-opencode-indian-institute-of-information-technology-iiit-allahabad-1865172) (IIIT Allahabad, 10 Jan), [NUS FinTech Summit 2027](https://nus-fintech-summit-2027.devpost.com/) (12 Jan, 9:30 PM IST), [QuantAI](https://unstop.com/hackathons/quantai-hackathon-lnm-institute-of-information-technology-lnmiit-jaipur-1884813) (LNMIIT, 21 Jan), [CodeOrCope](https://unstop.com/hackathons/codeorcope-hackathon-justcode-1887116) (24 Jan), [ML Open](https://unstop.com/hackathons/ml-open-enyugma-27-iiit-bhagalpur-enyugma-27-indian-institute-of-information-technology-iiit-bhagalpur-1874965) (IIIT Bhagalpur, ₹35,000 first prize, 2 Feb).

#### Winners
- **Cornell team wins 1st at the Dell x NVIDIA AI Hackathon** with RescueBase, a disaster-response system that uses local AI to analyse drone footage, thermal scans and responders' voice reports without internet, inspired by floods in Nepal. [@yaminmushtaqr](https://x.com/yaminmushtaqr/status/2137201839829295279)
- No other notable AI hackathon winners were announced in the window.

---

### Student Perks and Credits
- No new free API or GPU credits, student programs, fellowships or AI internships were announced in the window.
- Credits that come with this week's hackathons: Nebius AI credits (Hack The New Year), Momen credit (VentureForge), ProjectAAL credits (UrbanForge), and $500 in Adaption credits plus a free domain for every CodeOrCope participant.
- Practical tip from [@anurag_629](https://x.com/anurag_629/status/2137213164165148700): an OpenAI project's $50 monthly limit doesn't stop spending unless "Enforce a hard limit" is switched on (Project settings → Limits). Worth checking before an overnight hackathon run.

---

### Grok Bots
- [@TyoshiXSI](https://x.com/TyoshiXSI/status/2137365548665094415) had their Grok Bot build a flashy quant-trading dashboard from made-up numbers in minutes, to show why AI trading videos on X shouldn't be trusted.
- [@Tappnbrd](https://x.com/Tappnbrd/status/2137349603372470526) made a "true 3D" video of an original film character with Grok Bot.
- [@ocodista](https://x.com/ocodista/status/2137358034036756970) lists GrokBot alongside Orca, Conductor, OpenClaw, Hermes and Pi as agent setups that "all work pretty well", some with isolated VMs and browser profiles per bot.
- [@luisbarragan](https://x.com/luisbarragan/status/2137357506544341016) asked "What have you built with Grok Bot so far?" Read the replies for live examples.

---

### Build Idea of the Day
Enter the **WEFARO AI Creator Challenge** (an Agent Skill, MCP server or n8n workflow; registration closes 4 Jan, 12:00 AM IST) with a "lecture-to-revision" MCP server. It wraps **MinerU** to turn slide decks and scanned PDFs into Markdown, then generates flashcards and a quiz per chapter. Add **whisper** so recorded lectures go into the same notes, and run **agentrules-mcp-guard** over the server config before you submit. If you want voice, **ATD-Nano** can handle turn-taking for a spoken quiz mode.

---

### What the Field Is Arguing About
- **Are labs "pulling up the ladder"?** Josh Strange argues that Anthropic and OpenAI use safety to block people from building competing models and tools, and it was the top HN discussion ([HN](https://news.ycombinator.com/item?id=51074546)).
- **Trojan or telemetry?** HN argued over where the Claude Desktop device check crossed the line, with the encrypted, server-gated binary drawing the most objection ([HN](https://news.ycombinator.com/item?id=51080837)).
- **Agent skills as a malware channel:** about 10,000 malicious agent skills were reported on a skills marketplace; some reached #1 trending and dropped stealers that target Claude Code, Codex and Gemini CLI credentials ([@gejianxin](https://x.com/gejianxin/status/2137141692956569677)). NVIDIA also published a paper showing that a poisoned model checkpoint can make an agent follow an attacker's remote instructions ([@rohanpaul_ai](https://x.com/rohanpaul_ai/status/2137382851045970384)).
- **Benchmarks as the scoreboard:** a thread on Satya Nadella's essay argues that leaderboards are the wrong way to pick AI winners ([@2xnmore](https://x.com/2xnmore/status/2137372467853160519)). The Mercor caption study adds that AI judges overrate AI output.

---

### Worth Reading in Full
1. [Pulling Up the Ladder, Locking Down the Future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/): the argument behind this week's biggest builder debate.
2. [3DGameAgentBench](https://huggingface.co/papers/2612.41291) (233 upvotes, 25 Dec): tests coding agents building 3D games while users keep changing the requirements, which is very close to how a hackathon goes.
3. [SteerGen](https://huggingface.co/papers/2612.39241): a temporal policy language that keeps LLM agents compliant mid-task, useful if you build agents that need guardrails.
4. [Google DeepMind's cryptanalysis safeguards post](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/): exactly what Gemini will now refuse and what it still allows.
5. [Obs2Act](https://huggingface.co/papers/2612.40783): agents co-evolve reusable tools and task memory from execution feedback, with no weight updates, a pattern you can copy in small projects.

---

### Quiet Accounts and Gaps
- **Quiet (no posts in the window):** @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @MistralAI, @huggingface, @karpathy, @devpost. @_akhaliq posted only one repost and @simonw only one reply.
- **Lab blogs with no new posts in the window:** OpenAI, Anthropic, Mistral, NVIDIA, Microsoft, Qwen, xAI, the Google AI blog and the HF blog. The newsletter feeds were stale: TLDR AI stops at 25 Dec, The Rundown at 18 Dec, Ben's Bites at 15 Dec.
- **Couldn't open:** VentureBeat (429), Meta AI blog RSS (400), Google News RSS (503), Kaggle (reCAPTCHA), DoraHacks listings (human check), Product Hunt pages (403, so standings came from a third-party tracker), Reddit JSON and RSS (403/429, so Reddit coverage is partial and has no scores), and the Devpost rules pages for UEC BuildFest and NUS FinTech (403). Hugging Face had only 3 daily papers for 28 Dec and none for 26–27 Dec.
- **GitHub Archive:** Archived at [nihalnihalani/new-stuff](https://github.com/nihalnihalani/new-stuff).
- **X search coverage:** four of the six searches hit the 100-post cap, so they mostly cover 6–9 AM IST today; the hackathon-winners and trending searches cover the full window.

## Archive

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
