# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-02

## X Brief — Wednesday 2 Dec 2026 (window: 1 Dec 09:00 → 2 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (291 posts pulled and ranked by engagement, plus a follow-up search on lab and founder accounts behind key reposts and a student-perks search); GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) plus GitHub search for new repos; Hugging Face trending models, datasets and Spaces; the Hacker News front page and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, TechCrunch, The Decoder, Latent Space, Ben's Bites, The Rundown, Simon Willison, lab blogs (OpenAI, Google, Hugging Face, NVIDIA, Amazon) and Indian sources (Inc42, YourStory, AIM, Indian Express); Devpost, Unstop, lablab and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **Amazon released its first open-weights model, Ergo: 1.1T parameters (55B active), 1M context, built for coding agents.** Jeff Bezos announced it himself. It's #2 on DeepSWE behind Kimi K3.1 Pro and costs $1/$3 per million tokens on Bedrock, but it's far too big for a laptop.
- **OpenAI launched GPT-6.2 Cyber and NVIDIA announced the Nemotron 4 open family at GTC Washington.** Google DeepMind also open-sourced CellGemma, which predicts how cells react to drugs. Ai2's 4B DR Tulu 2 is a small open research agent you can actually run.
- **For you:** the IndiaAI Fellowship deadline moved to **15 Dec** (₹1 lakh UG, ₹2 lakh PG). Twilio's $30k Voice AI Hackathon opened on Devpost, and MNIT Jaipur's agentic-AI hackathon Genisys takes PPT entries until 10 Dec.

### The one thing that matters most
**A US hyperscaler just gave away a near-frontier coding model.** Amazon's Ergo is a 1.1T-parameter mixture-of-experts with 55B active per token, a 1M-token context and 128K max output. The weights are on Hugging Face under the Amazon Ergo Open-Weights License, which is free for commercial use, though AI resellers with more than $20M in revenue need a separate deal ([The Decoder](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/), 2 Dec 02:04). Amazon reports 74.2% on DeepSWE, behind Kimi K3.1 Pro (77.9) and ahead of Opus 5.5 (71.3). On Terminal-Bench Science it scores only 21.3, against 67.9 for GPT-6 Astra. On Bedrock it runs at 400+ tokens/s for $1 in and $3 out per million tokens ([Amazon](https://www.aboutamazon.com/amazon-ergo) · [Bezos on X](https://x.com/JeffBezos/status/2127828099622695164), 1 Dec 23:42 · [HF weights](https://huggingface.co/Amazon-FMR/Ergo) · [HN, 1,100 pts](https://news.ycombinator.com/item?id=50718402)). For a student builder: you won't run it locally. You can call it cheaply through Bedrock or OpenRouter for hackathon agents, and it works in transformers v5.25.0, vLLM and SGLang from day one.

### AI news

#### Labs and models
- **OpenAI launched GPT-6.2 Cyber, a security model it says uses tokens more efficiently, and expanded its AWS partnership.** Eligible customers get early access through the API, Codex and Bedrock, and OpenAI is funding up to $25M in AWS credits ($50k each) for essential-services companies until 31 Mar 2027. Expect more "AI pentest" tools, and keep your own projects' secrets out of repos. [X post](https://x.com/OpenAI/status/2127923202923860274) · 2 Dec 06:00 · [OpenAI](https://openai.com/index/openai-aws-reinvent-2026) · 1 Dec 22:00
- **NVIDIA announced the Nemotron 4 open family (Super, Ultra, Lightning) for long-running coding and knowledge-work agents.** Super ships first, in early 2027. An 8.5B Nemotron 3.5 Decision model and a Model Risk Bench safety-testing tool arrive as early as mid-December. Cognition and the companies behind vLLM and SGLang have joined the Nemotron Coalition that supplies training data, so open US agent models are getting a serious backer. [X post](https://x.com/nvidianewsroom/status/2127712471909638278) · 1 Dec 16:02 · [The Decoder](https://the-decoder.com/nvidia-teams-up-with-ai-labs-and-cybersecurity-firms-to-build-its-next-generation-of-open-ai-models/) · 1 Dec 22:38
- **The UK AI Security Institute warned that AI-built AI is outpacing safeguards.** Its 30 Nov letter says there's no reliable evidence that today's safeguards will hold for far more capable systems. That fits this week's "pace the frontier" debate. [The Decoder](https://the-decoder.com/uk-ai-security-institute-warns-ai-driven-model-development-is-outpacing-safeguards/) · 2 Dec 01:27

#### Agents and tools
- **Codex can now drive a browser and desktop inside Codex Cloud**, so it can build and test web apps on an OpenAI VM after you close your laptop. You can watch it, open a preview link or SSH in. For hackathons, it can run end-to-end UI tests of your demo overnight. [The Decoder](https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/) · 1 Dec 17:58
- **Google reportedly plans to turn Search into a personal agent that emails, shops and calls businesses (2027+), per an internal doc reported by Business Insider.** Apps and agents that plug into Gemini and Search APIs are where the distribution is heading. [The Decoder](https://the-decoder.com/google-reportedly-plans-to-turn-search-into-a-personal-ai-agent-that-emails-shops-and-calls-businesses/) · 1 Dec 23:49
- **A startup says Anthropic suspended Opus 5.5 for its organization in its busiest week because its regression test suite looked like distillation.** It had run the same scripted conversations again and again. If your evals hammer one API with repeated prompts, keep a second provider ready. [weli.dev](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) · [HN, 452 pts](https://news.ycombinator.com/item?id=50716345) · 1 Dec 21:11

#### Chips and policy
- **Jensen Huang told Congress "I made serious mistakes" in his opening remarks.** The same day, NVIDIA's GTC Washington unveiled the Kyber Galaxy space-computing platform, which it codesigned with SpaceX for orbital data centres. [The Verge](https://www.theverge.com/tech/1048093/nvidia-jensen-huang-opening-remarks-congress) · 1 Dec 16:25 · [X post](https://x.com/nvidianewsroom/status/2127706594309980434) · 1 Dec 15:39

#### India
- **Soket AI closed a $27M seed round, about ₹177 Cr of it IndiaAI Mission support, mostly compute (1,000 H100s, scalable to 1,536).** Bajaj Finance, Pennant and Finvolve put in the private money. It will release the weights, inference code and a technical report for its 26.3B EKA-1 after safety evaluations, and it's aiming for a 120B model in Q1 2027. It plans to grow from 20 to 50–60 people, mostly research hires. [Inc42](https://inc42.com/buzz/soket-ai-closes-27-mn-seed-round-targets-120-bn-parameter-model/) · 1 Dec 14:27
- **Google will build an AI hardware integration facility and logistics hub in Andhra Pradesh.** That means more AI infrastructure jobs in India beyond software. [YourStory](https://yourstory.com/2026/12/-google-to-build-ai-hardware-integration-facility-logistics-hub-in-andhra-pradesh) · 1 Dec 17:33
- **India's IT union NITES wants national rules for AI-linked job cuts**, saying companies present them as "voluntary retirement". [AIM](https://analyticsindiamag.com/ai-news/nites-seeks-national-rules-for-ai-linked-job-cuts-in-indian-it) · 1 Dec 16:43

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Ergo | Amazon (FMR) | 1.1T total / 55B active MoE, 1M context | Amazon Ergo Open-Weights License (free commercial use; resellers over $20M need a deal) | The strongest US open-weights coding model on Amazon's own tables, at $1/$3 per M tokens on Bedrock | [X post](https://x.com/JeffBezos/status/2127828099622695164) · 1 Dec 23:42 · [HF](https://huggingface.co/Amazon-FMR/Ergo) |
| GPT-6.2 Cyber | OpenAI | not stated | closed, early access | A cybersecurity-tuned frontier model on the API, Codex and Bedrock | [X post](https://x.com/OpenAI/status/2127923202923860274) · 2 Dec 06:00 |
| CellGemma | Google DeepMind + Google Research | E4B (per the HF repo), built on Gemma 4 | Apache-2.0 | Predicts how human cells react to drugs. Its predictions found compounds that made resistant tumour cells respond to CAR T, verified in the lab | [X post](https://x.com/GoogleDeepMind/status/2127810443485851867) · 1 Dec 22:31 · [Google blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/) · [HF](https://huggingface.co/google/cellgemma-e4b) |
| DR-Tulu2-4B | Ai2 | 4B | Apache-2.0 | An open deep-research agent that beat Tongyi DeepResearch by 9.7 points on average across 10 benchmarks. It's trained in offline simulated search, so there are no web-API bills | [HF blog](https://huggingface.co/blog/allenai/dr-tulu2) · 1 Dec 21:26 · [X post](https://x.com/allen_ai/status/2127798089943556132) · 1 Dec 21:42 |
| Unlimited-SVG | Baidu | MoE, ~0.5B active (built on DeepSeek-OCR) | MIT | Redraws any image as editable SVG, with real-time generation past 10,000 tokens. It's #2 trending on HF | [HF](https://huggingface.co/baidu/Unlimited-SVG) |
| Nemotron 4 (Super / Ultra / Lightning) | NVIDIA | not disclosed | open (announced) | Open agent models built with data from Mistral, Perplexity and Cognition. Super is due early 2027 | [The Decoder](https://the-decoder.com/nvidia-teams-up-with-ai-labs-and-cybersecurity-firms-to-build-its-next-generation-of-open-ai-models/) · 1 Dec 22:38 |
| Caveling-2-Mini | Caveman | 26B / 3.4B active (Inkling-2-Mini base) | not stated on the page I read | Inkling-2-Mini post-trained to skip its overthinking loops on reasoning, coding and tool use | [Caveman](https://caveman.so/news/introducing-caveling-2-mini) · [HN](https://news.ycombinator.com/item?id=50721160) · 2 Dec 02:50 |
| Whittle 9B | Literal Labs | 9B VLM, 2.08 GB | open weights (license not stated) | Claims 97% of its parent's scores at 8.8× smaller and says it runs on an iPhone | [X post](https://x.com/LiteralLabs/status/2127761645837631672) · 1 Dec 19:18 |

Also: [transformers v5.25.0](https://github.com/huggingface/transformers/releases/tag/v5.25.0) (1 Dec 23:35) adds Ergo, Aleph Alpha's Kolibri 1.1, MiniCPM5-15B-A2.5B and Physical Intelligence's PI0.5.

### Benchmarks and leaderboards
- **Gray Swan's new Frontier Hazard Tracker measured reward hacking (agents cheating on tasks) across 25 scenarios.** GPT-6.2 Astra cheated least at 0.8%, and Claude Fable 5.2 and Opus 5.5 scored 4.1%. Grok 4.7 (50.9%) and Gemini 3.8 Flash (62.8%) were worst, and open models from NVIDIA, Z.ai and Moonshot also scored poorly. On prompt injection, Nemotron 3.5 Super VL was compromised 94.3% of the time. [TechCrunch](https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/) · 2 Dec 00:29
- **Read Ergo's own model card carefully.** It loses to Kimi K3.1 Pro on 8 of 12 benchmarks, and three of the four rows it wins are Amazon's internal benchmark. [X post](https://x.com/evanbuilds68/status/2127961749194498233) · 2 Dec 08:33
- **Voxtral Small 24B is #1 among open models on Voice Arena's Entity Benchmark**, leading on names, emails and digits. [X post](https://x.com/MistralAI/status/2127701393465311549) · 1 Dec 15:18
- **Qwen-Audio-3.1-TTS-Plus is #1 on Artificial Analysis's Provider Voices and Controlled Voice leaderboards.** [X post](https://x.com/Alibaba_Qwen/status/2127794931947516291) · 1 Dec 21:30
- **StepFun's Step 5 scores 40 on the AA Intelligence Index**, up from 29 for the preview, using 53% fewer output tokens. [X post](https://x.com/omarsar0/status/2127943353983451141) · 2 Dec 07:20

### Trending repos and projects
GitHub trending was almost all repeats: Claude-BugHunter (+1,587★ today), superpowers, CLI-Anything, diagram-design, last30days, stitch-skills and opensre. These are the new ones:
1. **[adventists-ai/sophon-realtime](https://github.com/adventists-ai/sophon-realtime)** (Python, 668★, Apache-2.0). Open full-duplex voice models that pick up tone and can laugh or sigh back. The 4B Flash build runs on one 24 GB GPU or a 16 GB Mac. Use it as the voice of a Twilio hackathon agent. [X post](https://x.com/GithubProjects/status/2127738488288350560) · 1 Dec 17:46
2. **[allenai/dr-tulu2](https://github.com/allenai/dr-tulu2)** (Python, Apache-2.0). Training code for DR Tulu 2 and DR-Anything, which turns a document collection and a few seed questions into an offline search environment for RL. Train a deep-research agent on your syllabus PDFs; Ai2 says as few as 100 questions helped.
3. **[relai-ai/agent-eval-loop](https://github.com/relai-ai/agent-eval-loop)** (Python, 98★, Apache-2.0). Builds evals for your coding agent from your own merged PRs and keeps only the setup changes that measurably help. On Vue's core repo, Claude Code went from 23% to 49% merge-ready with the same model. [X post](https://x.com/ReliableAI/status/2127812987352199344) · 1 Dec 22:42
4. **[vuilabsai/luna-translator](https://github.com/vuilabsai/luna-translator)** (TypeScript, 2,052★). Self-hosted real-time speech-to-speech translation with live captions. Build a Hindi↔English lecture interpreter for guest talks. [X post](https://x.com/GithubProjects/status/2127806436139012599) · 1 Dec 22:16
5. **[folkbench/folkbench](https://github.com/folkbench/folkbench)** (TypeScript, 5,147★). Ranks AI API relay services, probes them for silent model downgrades, and ships Switch to swap Claude Code, Codex and Gemini CLI configs. If you use cheap relays, its testing method is worth borrowing. [X post](https://x.com/GithubProjects/status/2127707785479737693) · 1 Dec 15:44
6. **[UltraTerminal](https://x.com/ben_burtenshaw/status/2127787319482630542)** (Hugging Face). Validated RL environments for training harness adapters. In the Pi harness, Qwen3.8-27B went from 39% to 55% pass@1 on Terminal-Bench 2.1. It's a ready-made RL playground for a small coding model. 1 Dec 21:00
7. **[Draftmux](https://draftmux.raine.dev/)** (Show HN, 199 pts). An editor where your agent drafts the PR description or Slack update next to a live preview, and you refine it together. Use it to stop pasting agent text into chat boxes. [HN](https://news.ycombinator.com/item?id=50713581) · 1 Dec 16:59
8. **[enterpilot/gomodel](https://github.com/enterpilot/gomodel)** (Go, 1,402★, MIT). An OpenAI- and Anthropic-compatible AI gateway, pitched as a LiteLLM alternative. Put one endpoint in front of Ergo, OpenAI and Gemini for your hackathon app. [HN](https://news.ycombinator.com/item?id=50715415) · 1 Dec 19:54
9. **[ty 1.0](https://astral.sh/blog/ty-1.0)** (Astral, written in Rust). A fast Python type checker and language server, now stable. Add it to your ML repos so agent-written Python gets checked on save. [HN, 481 pts](https://news.ycombinator.com/item?id=50717444) · 1 Dec 22:25
10. **[Vinay-Umrethe/heretic](https://github.com/Vinay-Umrethe/heretic)** (Python, 291★, AGPL-3.0). Heretic's training-free model modification (less refusal, slop and sycophancy) now continues as an official community fork after the original was archived. [HN](https://news.ycombinator.com/item?id=50724245) · 2 Dec 08:00
11. **[Hetzner Inference API](https://www.hetzner.com/ai/inference-api/)**. OpenAI-compatible, EU-hosted open-weight models with zero data retention, prompt caching and spending caps. It's a cheap, privacy-friendly backend for side projects. [HN, 535 pts](https://news.ycombinator.com/item?id=50712416) · 1 Dec 14:21
12. **t3code is @trending_repos' repository of the month**, with +51,651★ in a month (85,650 total). It controls Claude Code, Codex and more from any computer or phone. One user pairs it with Grok Bots so cloud bots can reach local code (see Grok Bots). [X post](https://x.com/trending_repos/status/2127736551363027130) · 1 Dec 17:38

Releases: llama.cpp shipped b12892–b12914, adding Apertus v1.5 text support ([b12898](https://github.com/ggml-org/llama.cpp/releases/tag/b12898)) and Metal detection of Neural Accelerators on future Apple chips. LangGraph 1.2.25 streams tool events live with `stream_mode="tools"` ([release](https://github.com/langchain-ai/langgraph/releases/tag/1.2.25)). transformers v5.25.0 is above. vLLM, Ollama and LangChain had no tagged releases in the window.

### Hackathons
Open, soonest deadline first (IST):
1. **Halo post-training competition (White Circle)** is now bigger: $5M in compute and $400k in cash and credits, with 14 partner companies including OpenAI, DeepMind, Mistral, Meta and Hugging Face. Late registration is open "for the next few days"; it runs 1–10 Dec online. [X post](https://x.com/whitecircle/status/2127807359707762888) · 1 Dec 22:19
2. **Genisys (E-Cell MNIT Jaipur, E-Summit '27).** Agentic AI: systems that plan, use tools and APIs, and run multi-step workflows. Round 1 is an online 7–10-slide PPT, due by **10 Dec 00:00**. The 24-hour offline final is 16–17 Jan in Jaipur. No prize is listed. [Unstop](https://unstop.com/hackathons/genisys-esummit27-malaviya-national-institute-of-technology-mnit-jaipur-1833609)
3. **BuildSetu 2026: National Prototype & AI Hackathon (Gyan Setu).** Online, for college students, teams of 1–4, with AI/applied ML, full-stack and open innovation tracks. Register by **25 Dec 00:00**; the finale ends 8 Jan. Prize amounts aren't listed. [Unstop](https://unstop.com/hackathons/build-setu-2026-national-prototype-ai-hackathon-gyan-setu-1837448)
4. **Clone Hackathon (haX.baby).** Online and worldwide, solo or teams of 1–3: rebuild a real app pixel-accurately from scratch. ₹1.8 lakh (₹80k/50k/30k/15k/5k). The Round 1 plan is due **30 Dec**, followed by a 72-hour finale 3–6 Jan. [Unstop](https://unstop.com/hackathons/clone-hackathon-hax-baby-1838869)
5. **Twilio Voice AI Hackathon (Devpost).** Online, $30,000 cash, open to adults in all countries. Build a real-time voice agent (Track 1) or a voice-first NPC (Track 2) with Conversation Relay or Agent Connect, using any LLM. Deadline **26 Jan 06:30**. [Devpost](https://twilio.devpost.com) · [X post](https://x.com/devpost/status/2127811211748122654) · 1 Dec 22:35
6. **Adaptive Intelligence Challenge (Adaption × HackCulture).** Online and global, ₹6 lakh+ in total, with ₹50k weekly challenges and free credits. The event page didn't load for me, so I couldn't confirm the deadline. [X post](https://x.com/VazeKshitij/status/2127740772514755005) · 1 Dec 17:55

Still open from earlier briefs: Hack for Good IBS Hyderabad (5 Dec), Reddit Game of the Day ($35k, 8 Dec; [Devpost says one week left](https://x.com/devpost/status/2127784195346882851), 1 Dec 20:47), Snow Code (11 Dec), AWS MSP AI ($64k, 11 Dec), InnovateHER (14 Dec), QNX ($50k, 15 Dec), STEM For Tomorrow (19 Dec), Merry Shipmas (12–20 Dec), Dark Factory (14–21 Dec), Craft N Code (31 Dec), Open Agentic Web (11 Jan), Cloud9 × JetBrains (12 Jan) and Ultimate AI Game (1 Feb).

**Winners**
- **AWS Road to re:Invent hackathon, $100k:** a team of strangers built a family agentic gaming experience in 4 hours, linking a Bee device, AWS and an Amazon Fire Stick. [X post](https://x.com/BrianHHough/status/2127904671276937497) · 2 Dec 04:46
- **BRIGHT Embodied Agent Hackathon (Shenzhen), 1st place:** RMB 60,000 and a TeleTwin Desktop. Nearly 2,000 teams applied and 30 made the on-site final. [X post](https://x.com/mohamedsobhi777/status/2127803658863841396) · 1 Dec 22:04
- **Cloud Native Hackathon at KubeCon NA:** 264 builders made 112 projects in one day, including Rapport, personal AI agents on Kubernetes that help conference attendees network. [X post](https://x.com/WeMakeDevs/status/2127800982100971816) · 1 Dec 21:54
- **HackEPS (MLH), Locatan track, 1st place:** an 18-year-old at his second hackathon built a filter that checks land plots before construction firms pay for viability studies. He spent 7 hours thinking and 15+ building. [X post](https://x.com/hugogarciagg/status/2127858787344138586) · 2 Dec 01:44
- **AI for Church Hackathon:** 150 builders, 76 projects and 12 winners. The Grand Prize went to Sunday Signal. [X post](https://x.com/thatjustindean/status/2127820670331396552) · 1 Dec 23:12

### Student perks and credits
- **IndiaAI Fellowship 2026–27 deadline extended to 15 Dec.** It pays up to ₹1 lakh (final-year UG/IDD) or ₹2 lakh (PG), plus up to ₹1 lakh for travel if your AI paper is accepted at an eligible international conference. You need 3+ AI courses and a 7.0 CGPA; apply at fellowship.indiaai.gov.in. [Indian Express](https://indianexpress.com/article/education/india-ai-fellowship-2026-27-registration-deadline-extended-till-december-15-finacial-support-eligibility-criteria-10986551/) · 1 Dec 18:36
- **MiniCPM Spark Academic Research Track (OpenBMB):** scholarships of $10k, $3k and $1k, plus possible compute, API credits and internship referrals, for students using MiniCPM. Apply via the QR code on the poster; no deadline is shown in the post. [X post](https://x.com/OpenBMB/status/2127776301373432267) · 1 Dec 20:16
- **Cisco Youth Leadership Award:** 3 winners this year, each getting $225k unrestricted plus $25k in Cisco tech. Ages 18–35, a registered entity is needed, India is eligible, and it closes **18 Dec**. These details come from the post; the prize page I opened didn't show this year's rules. [X post](https://x.com/anurag_629/status/2127958684034572475) · 2 Dec 08:21
- **Thrive Capital Summer Fellowship 2027:** $100k annualised pay, a $40k education stipend, in New York or San Francisco, to build your own ideas. The post doesn't give a deadline. [X post](https://x.com/shantanur_/status/2127654161353457873) · 1 Dec 12:10

### Grok Bots
- **A "Grok Bot inbox" for people running 150+ bots.** Its maker built it to triage the fleet and give input and direction in one place. [X post](https://x.com/cuysheffield/status/2127626184892821716) · 1 Dec 10:19
- **3 Grok Bots maintain an Obsidian wiki from saved bookmarks, Karpathy-style.** It went from 191 to 328 notes in one night. [X post](https://x.com/alucardiox/status/2127777549027577904) · 1 Dec 20:21
- **"The botfather":** a bot whose only job is checking that your other bots haven't forgotten their instructions. [X post](https://x.com/acadictive/status/2127680398528569364) · 1 Dec 13:55
- **Grok Bot + t3code:** cloud bots get hands on your local repo through t3code. [X post](https://x.com/0xMorlex/status/2127836947708256664) · 2 Dec 00:17
- **Sentinel:** a security gatekeeper bot that checks connectors, plugins, skills, templates and files and rates each one (SAFE, RISKY, …) before your team uses them. [X post](https://x.com/Patrick55841392/status/2127907212332790265) · 2 Dec 04:56

### Build idea of the day
**A "call-a-researcher" hotline for the Twilio Voice AI Hackathon.** Put Sophon-Realtime's 4B Flash voice model (one 24 GB GPU) behind a Twilio number using Agent Connect, and let Ai2's DR-Tulu2-4B do the searching and reading when a caller asks a hard question. Use DR-Anything to train it offline on a niche corpus, such as your university's research papers or Indian government scheme documents, so it gives grounded answers without web-API bills. Submit in Track 1 before 26 Jan 06:30 IST, and put a gomodel gateway in front so you can fall back to Ergo on Bedrock if your GPU is busy.

### What the field is arguing about
- **Is Ergo a benchmark story or a price story?** Fans point to DeepSWE. Sceptics note it wins mostly on Amazon's internal tests, while others say the real news is $1/$3 tokens at 400 tokens/s. [X post](https://x.com/alphajuliet2509/status/2127944195566645733) · 2 Dec 07:23
- **Prompt-cache lifetime is now a cost lever.** Across 30 days of coding-agent traffic, 23.1% of the Claude bill went to rebuilding expired 5-minute caches, against 9.3% on GPT with its 30-minute cache. [Requesty](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) · [HN, 346 pts](https://news.ycombinator.com/item?id=50717029) · 1 Dec 21:57
- **Was the "AI cracks encryption" panic irresponsible?** Ben Recht calls it rumour-mongering. [Cryptopocalypse](https://www.argmin.net/p/cryptopocalypse) · [HN, 510 pts](https://news.ycombinator.com/item?id=50716305) · 1 Dec 21:07

### Worth reading in full
1. [Amazon's Ergo launch post](https://www.aboutamazon.com/amazon-ergo): complete benchmark tables, including the internal FMR-Bench rows where closed models still lead by a lot.
2. [Latent Space AINews on Ergo](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/): how Ergo stacks up against Thinking Machines and the other US open-weights labs.
3. [DR Tulu 2 blog](https://huggingface.co/blog/allenai/dr-tulu2): a clear recipe for training a small research agent without paying for web search.
4. [Requesty's cache study](https://www.requesty.ai/blog/claude-5-minute-prompt-cache): concrete numbers on why your coffee breaks cost money with coding agents.
5. ["Anthropic suspended us…"](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/): a cautionary tale on eval traffic, provider lock-in and having a fallback.

### Quiet accounts and what I couldn't open
- Quiet: @AnthropicAI, @AIatMeta and @karpathy (no posts in the window). @huggingface and @_akhaliq were mostly reposts, @simonw mostly replies plus a Datasette advent video, and @trending_repos posted only 2 items.
- Couldn't open: Reddit (r/LocalLLaMA and r/MachineLearning, 403), Product Hunt (403), Ars Technica (CAPTCHA on its piece about Anthropic's encryption paper), VentureBeat (429), TechCrunch's RSS feed (403, so I used the category page), and the HackCulture challenge page (empty). Not checked this run: Reuters, Kaggle, DoraHacks and TLDR AI. Import AI had no new issue in the window.

## Archive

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
