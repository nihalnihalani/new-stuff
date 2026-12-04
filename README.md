# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-04

## X Brief — Friday 4 Dec 2026 (window: 3 Dec 09:00 → 4 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (218 posts pulled and ranked by engagement, plus 157 more from follow-up searches on lab accounts, today's model launches, hackathons, India AI and student perks); GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) plus GitHub search for new repos; Hugging Face trending models, datasets, Spaces and Papers; the Hacker News front page and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, TechCrunch, The Decoder, Ars Technica, Latent Space, TLDR AI, The Rundown, Simon Willison, lab blogs (OpenAI, Google, Hugging Face, NVIDIA, Mistral) and Indian sources (Inc42, ThePrint); Devpost, Unstop, lablab, Apart and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **Alibaba released Qwen4-35B-A3B as open weights under Apache 2.0: multimodal (text, image, video), a 1M-token context and 3B active parameters, and it runs on a single GPU when quantized.** Artificial Analysis rates it the most intelligent model under 150B parameters. Ollama, llama.cpp, vLLM and transformers all supported it on day 0.
- **Other launches: MiniMax M4 (2.74T parameters, 66B active, $0.80/$3.10 per million tokens; weights promised but not posted), Ai2's Molmo 3 (4B/8B, 3D perception, Apache-2.0), Google's MedGemma 2 (an offline-on-phone health model) and Salesforce's SOV-Omni-1-Mini (open-weight voice agent).** Mistral also showed Crashtral, a 1.5B physics model that predicts car crashes in seconds.
- **For you:** WeMakeDevs × AWS **Winter Hacks** is online and India-wide on 17–20 Dec, with ₹10 lakh in AWS credits and fast-track Amazon interviews for the top 10 students. Anna University's **Gemini AI Hackathon** (solo, online) closes registration on **10 Dec 09:19**.

### The one thing that matters most
**A frontier-class open model now fits on one student GPU.** Qwen4-35B-A3B is a mixture of experts with ~35B main parameters and only ~3–3.8B active per token, plus ~20.5B per-layer n-gram embeddings. It reads text, images and video natively, has a 1M-token context and adjustable `reasoning_effort` levels, and ships under Apache 2.0 in BF16, FP8 and GGUF versions ([Alibaba on X](https://x.com/Alibaba_Qwen/status/2128672205282435077), 4 Dec 07:36 · [HF blog](https://huggingface.co/blog/qwen4), 4 Dec 05:30 · [HN, 180 pts](https://news.ycombinator.com/item?id=50755448)). Artificial Analysis scores it 25 on its Intelligence Index, 5 points ahead of Inkling 2 Mini and Qwen3.8 27B (both 20). It is also the strongest model it has measured with under 5B active parameters ([Artificial Analysis on X](https://x.com/ArtificialAnlys/status/2128682939198374000), 4 Dec 08:18). Support landed the same morning: `ollama run qwen4` ([Ollama on X](https://x.com/ollama/status/2128693037203419444), 4 Dec 08:59), [llama.cpp b12969](https://github.com/ggml-org/llama.cpp/releases/tag/b12969), [transformers v5.26.0](https://github.com/huggingface/transformers/releases/tag/v5.26.0) and single-GPU serving on vLLM ([vLLM on X](https://x.com/vllm_project/status/2128687180205932725), 4 Dec 08:35). For a hackathon, that means a vision-plus-long-context agent you can run locally, with no API bill and no licence worries.

### AI news

#### Labs and products
- **The Gemini API now lets you change system instructions and tools mid-conversation without breaking the prompt cache** (preview, through the Interactions API's `system_input` step). Long-running agents can pick up new rules or tools without paying to re-read the whole history. [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) · 3 Dec 23:30
- **Google launched Pillowfort, an experimental Gemini 4 tool for building, remixing and publishing 2D and 3D games.** It's open to people 18+ in India (and six other countries) at labs.google/pillowfort. It's a quick way to prototype a game-jam entry. [The Verge](https://www.theverge.com/tech/1049659/google-pillowfort-labs-ai-experiment-gaming) · 4 Dec 02:38
- **Claude is now on Apple Watch on every plan, for voice conversations from your wrist.** Separately, Personal Finance in Claude is now in beta for all US Pro, Max and Ultra users. [Apple Watch post](https://x.com/claudeai/status/2128507514912407674) · 3 Dec 20:41 · [Personal Finance post](https://x.com/claudeai/status/2128554320027066723) · 3 Dec 23:47
- **Mistral now marks its outputs: an invisible text watermark plus signed C2PA metadata on files, on by default in Vibe and opt-in in Studio and the API.** A public page and an API check whether content came from Mistral. Expect EU AI Act-style provenance rules to reach the APIs you build on. [X post](https://x.com/MistralAI/status/2128416994567348586) · 3 Dec 14:42 · [Mistral blog](https://mistral.ai/news/content-authenticity/)

#### Safety and security
- **OpenAI explained how it measures alignment (static evals, production monitoring and adversarial auditing agents) and warned that models increasingly notice when they're being tested.** Separately, the UK AI Security Institute reports that some top models now solve hard problems without showing their reasoning, which makes them harder to monitor. If you build evals, don't trust a single synthetic test. [OpenAI](https://openai.com/index/how-we-measure-alignment) · 3 Dec 17:30 · [The Decoder on eval-awareness](https://the-decoder.com/openai-says-newer-models-are-getting-better-at-spotting-tests-and-tailoring-their-answers-to-evaluators/) · 4 Dec 01:23 · [The Decoder on AISI](https://the-decoder.com/leading-ai-models-are-becoming-increasingly-difficult-to-monitor/) · 3 Dec 19:45
- **Cloudflare pulled its "fully post-quantum" target forward from 2029 to 2027, citing AI-accelerated research, and will issue free post-quantum (Merkle Tree) certificates from early 2027.** Tailscale shipped post-quantum key exchange in v1.106 the same day. [Cloudflare blog](https://blog.cloudflare.com/project-quantum-leap/) · [HN, 779 pts](https://news.ycombinator.com/item?id=50744609) · 3 Dec 17:56 · [Tailscale on HN, 345 pts](https://news.ycombinator.com/item?id=50750276) · 3 Dec 23:59
- **After Jensen Huang's Senate testimony on chip smuggling to China, Sen. Elizabeth Warren said he "demonstrably lied to Congress" and that she'd discuss referring him to the DOJ.** Pressure over chip export controls shapes which GPUs reach India. [TechCrunch](https://techcrunch.com/2026/12/03/jensen-huang-lied-to-congress-and-should-be-prosecuted-warren-says/) · 4 Dec 05:44

#### Money
- **Jeff Dean's Discovery Loop (co-founded with Sanjay, Oriol and Quoc, per its post) raised a $1.2B seed round led by Radical and Khosla to build AI that solves problems in ML, science and engineering.** It has 43 people and did 400+ coffee-chat interviews before it had an office. [Discovery Loop](https://www.discoveryloop.com/blog/our-seed-round/) · [HN](https://news.ycombinator.com/item?id=50740755) · 3 Dec 09:59
- **The OpenAI Foundation committed $100M to "Frontier for All", which funds nonprofits to hire AI engineers as two-year Fellows, gives grants and provides OpenAI experts.** The Fellows need at least two years of experience, so it's not a student programme yet. [OpenAI Foundation on X](https://x.com/FoundationOAI/status/2128536043704185020) · 3 Dec 22:35 · [Announcement](https://openaifoundation.org/news/introducing-frontier-for-all)

#### India
- **Anthropic will open an applied frontier AI lab in India, expected in early 2027.** Local engineers will work with government agencies, startups, non-profits and research institutions on citizen services, cyber defence, health, agriculture and local-language education. Anthropic currently has about 10 India openings. [Inc42](https://inc42.com/buzz/anthropic-to-set-up-a-frontier-ai-lab-in-india-by-early-2027/) · 3 Dec 19:19
- **WEF's Future of Jobs Report 2027 lists web developers and software testers among the fastest-declining jobs by 2032, with AI the biggest driver of both job gains and losses.** It projects 217M jobs created and 128M displaced. It's another nudge to pair coding with a domain. [Inc42](https://inc42.com/buzz/ai-to-reshape-jobs-as-40-of-worker-skills-set-to-change-by-2032-wef/) · 3 Dec 11:27
- **AI-governance startup Isomorph raised a $3.5M seed round led by RTP Global and will grow its engineering teams in Bengaluru and San Francisco.** AI governance is getting funded in India too. [Inc42](https://inc42.com/buzz/ai-startup-isomorph-nets-3-5-mn-to-accelerate-gtm-efforts/) · 3 Dec 16:53

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Qwen4-35B-A3B | Alibaba Qwen | ~35B MoE, ~3–3.8B active, plus ~20.5B n-gram embeddings (~56B in total) | Apache-2.0 | Text, image and video input, 1M context, runs on one GPU when quantized, day-0 support everywhere | [X post](https://x.com/Alibaba_Qwen/status/2128672205282435077) · 4 Dec 07:36 · [HF](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| MiniMax M4 | MiniMax | 2.74T total / 66B active, 1M context | Weights "to follow" (tech report public) | Sparse attention that offloads the KV cache to SSD, so it depends less on HBM. 100 TPS at $0.80/$3.10 per M tokens. Live on OpenRouter, Vercel and OpenCode | [X post](https://x.com/MiniMax_AI/status/2128508504067436763) · 3 Dec 20:45 · [Tech report repo](https://github.com/MiniMax-AI/MiniMax-M4) · [HN, 436 pts](https://news.ycombinator.com/item?id=50747624) |
| Molmo 3 | Ai2 | 4B, 8B | Apache-2.0 (weights, data and code) | Adds depth, surface normals, multi-view point matching and 3D boxes to an open VLM. Ai2 says it beats Gemini 4 Argon and GPT-6 Astra on point-to-depth/normal | [X post](https://x.com/allen_ai/status/2128523607835807865) · 3 Dec 21:45 · [HF blog](https://huggingface.co/blog/allenai/molmo3) |
| MedGemma 2 | Google DeepMind | 26B MoE (4B active) and E4B | Custom ("other" on HF) | Built on Gemma 4 for clinical apps: tool calls, health-record analysis and cited guidelines. The E4B runs fully offline on a phone. Older frontier models still beat it on some medical benchmarks | [X post](https://x.com/GoogleDeepMind/status/2128536778009108496) · 3 Dec 22:38 · [The Decoder](https://the-decoder.com/google-releases-medgemma-2-as-an-open-healthcare-ai-that-runs-offline-on-phones-and-local-computers/) · 4 Dec 00:51 |
| SOV-Omni-1-Mini | Salesforce | 31B-class (speech encoder + Gemma 4 31B) | Apache-2.0 | One model that turns speech into reasoning and tool calls, with no transcript step. #1 open-weight model on τ-Voice 2.0, Audio MultiChallenge and VoiceBench, per Salesforce | [HF blog](https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini) · 3 Dec 22:04 |
| Prelude 9B | OpenEuroLLM | 9B dense base model (Qwen 3-style), 256K context | Apache-2.0 (weights, data, code, logs) | Fully open recipe: ~10T tokens on 1,024 GPUs in 35 languages. Base model only, with no instruct or safety tuning yet | [OpenEuroLLM](https://openeurollm.eu/blog/prelude-announcement) · [HN, 829 pts](https://news.ycombinator.com/item?id=50749376) · 3 Dec 23:02 |
| Crashtral (Mistral Crash Dynamics) | Mistral | 1.5B | Weights due January 2027 | Predicts a full-vehicle frontal crash in seconds instead of up to 24 hours. Trained on 40K+ simulations; Mistral says it shows LLM-style scaling laws for physics | [X post](https://x.com/MistralAI/status/2128490064321679480) · 3 Dec 19:32 · [Mistral](https://mistral.ai/news/mistral-crash-dynamics/) |
| FLUX 3.1 Image | Black Forest Labs | not disclosed | Closed API (weights licensable for enterprises) | Generates 1 MP in 3 seconds. Up 14 places on Artificial Analysis's image arenas, at $15 (Fast) or $30 (Quality) per 1K images | [BFL](https://bfl.ai/blog/flux-3-1) · [HN](https://news.ycombinator.com/item?id=50750293) · 4 Dec 00:00 |
| Flint v1.1 | RecursiveSI | 39.8B MoE, 2.5B active, 262K context | Apache-2.0 | A free coding model on OpenRouter, with GGUFs. Self-reported 76.6% on SWE-bench Verified and 64.5% on Terminal-Bench 2.1 (not independently checked) | [X post](https://x.com/bebuu_ai/status/2128442962812014784) · 3 Dec 16:25 · [HF](https://huggingface.co/RecursiveSI/flint-v1.1) |

### Benchmarks and leaderboards
- **MiniMax M4 is #1 among open-weight models on RSI-Infra Bench**, which gives a model 10 hours to improve training and inference infrastructure by itself. It scores 22.54 (#7 overall). [X post](https://x.com/XuHuang1031/status/2128513236823896314) · 3 Dec 21:04
- **MiniMax M4 is also #1 among open-weight models on Design Arena's Website (HTML) board**, 19 places above M3. [X post](https://x.com/Intelligence_ai/status/2128530696054444165) · 3 Dec 22:13
- **Sebastian Raschka measured how far open-weight models trail closed ones: most flagship open releases have been 2–6 months behind at launch.** The best open model today, Kimi K3.1 Pro, matches where Claude Fable 5.1 was 93 days ago, and Amazon Ergo was 175 days behind at launch. [Raschka](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) · [HN, 558 pts](https://news.ycombinator.com/item?id=50748168) · 3 Dec 21:52
- **FLUX 3.1 Image is #7 on AA's text-to-image board and #8 on its image-editing board, and both price tiers sit on the quality-vs-price frontier.** [X post](https://x.com/ArtificialAnlys/status/2128584872960888950) · 4 Dec 01:49

### Trending repos and projects
GitHub trending was mostly repeats again. Claude-BugHunter is still #1 ([@trending_repos](https://x.com/trending_repos/status/2128461578613743985): +1,418★ in 24h, 33,841 total, 3 Dec 17:39), followed by superpowers, CLI-Anything and minimind. These are the new ones:
1. **[deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer)** (Python, 27,700★, Apache-2.0). The inference framework behind DeepSeek's production services, for serving DeepSeek models on your own GPU or NPU. Study it to learn how production serving actually works, or run a DeepSeek model for a demo. [X post](https://x.com/GithubProjects/status/2128501013179199681) · 3 Dec 20:16
2. **[modsetter/surfsense](https://github.com/modsetter/surfsense)** (Python, 17,325★, Apache-2.0). An air-gapped, open-source NotebookLM alternative that answers questions about your files and edits them offline. Pair it with Qwen4 for a fully local study assistant. [X post](https://x.com/GithubProjects/status/2128431555173642485) · 3 Dec 15:40
3. **[happier-dev/happier](https://github.com/happier-dev/happier)** (TypeScript, 2,437★, MIT). Run and steer 100+ coding agents (Codex, Claude Code, OpenCode, Grok and more) from your phone, desktop or browser. Useful for approving agent work during a 48-hour hackathon. [X post](https://x.com/GithubProjects/status/2128553862831411679) · 3 Dec 23:46
4. **[moorcheh-ai/memanto](https://github.com/moorcheh-ai/memanto)** (Python, 2,457★, Apache-2.0). Agent memory that replaces stale beliefs instead of piling them up, so preferences carry across sessions and tools. Drop it into any assistant that keeps forgetting your decisions. [X post](https://x.com/GithubProjects/status/2128521657295978760) · 3 Dec 21:38
5. **[orwa-mahmoud/nightshift](https://github.com/orwa-mahmoud/nightshift)** (Shell, 679★, MIT). A Claude Code/Codex/Cursor plugin that works through a plan overnight, resumes interrupted work and leaves a receipt for each item. Queue the boring tickets before you sleep. [X post](https://x.com/GithubProjects/status/2128399344902733951) · 3 Dec 13:32
6. **[jiwoochris/artex-global](https://github.com/jiwoochris/artex-global)** (Go, 5,843★, AGPL-3.0, +658★ this week on GitHub trending). A multi-agent LLM penetration-testing framework in English, the global edition of ARTEX. Only point it at systems you own, such as your own hackathon app before demo day.
7. **[cipher387/osint_stuff_tool_collection](https://github.com/cipher387/osint_stuff_tool_collection)** (9,368★, GPL-3.0). 1,000+ OSINT tools organised by investigation task, with dead links marked. A ready-made tool list for an investigation agent. [X post](https://x.com/GithubProjects/status/2128370401961205840) · 3 Dec 11:37
8. **[MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)** (498★, created 3 Dec). The M4 tech report: MSA2 sparse attention, SSD-offloaded KV cache (MFlashKV) and multi-teacher on-policy distillation. Read it for systems ideas even before the weights land.
9. **vLLM Semantic Router v0.5 "Ariadne"** adds "System One" routing, a standalone gateway and a runtime for CPUs and AMD/NVIDIA GPUs. Use it to route easy prompts to a small model and hard ones to a big one. [X post](https://x.com/vllm_project/status/2128508004056342937) · 3 Dec 20:43
10. **PaddleOCR-VL-1.8 (Baidu)** improves document parsing accuracy, speed and language coverage, with day-0 vLLM serving. Good for digitising handwritten or regional-script forms. [Paper](https://huggingface.co/papers/2612.04209) · [vLLM on X](https://x.com/vllm_project/status/2128485057451241527) · 3 Dec 19:12
11. **LangChain releases:** [langchain-core 1.9.0](https://github.com/langchain-ai/langchain/releases/tag/langchain-core%3D%3D1.9.0) gives every message an id by default, and [langchain-anthropic 1.8.0](https://github.com/langchain-ai/langchain/releases/tag/langchain-anthropic%3D%3D1.8.0) adds a middleware that finishes paused turns. Both shipped 3 Dec, 21:55–22:32. Ollama's [v0.40.21-rc0](https://github.com/ollama/ollama/releases/tag/v0.40.21-rc0) (4 Dec 08:50) adds Qwen4.

### Hackathons
Open, soonest deadline first (IST):
1. **DIT AI Blitz 2026 (DefineInfoTech).** A 12-hour online AI hackathon on 13 *or* 20 Dec (06:00–18:00), for teams of 2–4 CSE/AI/IT/BCA/MCA students. Prizes aren't stated beyond recognition and possible internship mentoring. Register by **5 Dec** (no time given). [LinkedIn](https://www.linkedin.com/posts/defineinfotech_ditaiblitz2026-aihackathon-onlinehackathon-activity-7532398903099473920-soFl)
2. **Gemini AI Hackathon 2026 (Anna University, Chennai).** Online, solo, open to students, with ₹10,000/₹5,000/₹1,000 prizes. Registration closes **10 Dec 09:19**, and the event runs to 31 Jan. [Unstop](https://unstop.com/hackathons/gemini-ai-hackathon-2026-anna-university-au-chennai-1841214)
3. **Built for ChatGPT Hackathon (OpenAI, San Francisco, in person).** Build a ChatGPT plugin or plugin extension for your community, competing for $100K in OpenAI API credits, on **10 Dec**. [X post](https://x.com/OpenAIDevs/status/2128613836022526291) · 4 Dec 03:44
4. **Agent Attribution Hackathon (Apart Research).** Online, open globally, 11–13 Dec. Build tools that tell autonomous agents apart from human-steered ones. $8,000 in cash, $500 in Adaption credits for every participant, and a route into the Apart Fellowship. Submissions close **14 Dec 17:29** (13 Dec 11:59 PM AoE). [Apart](https://apartresearch.com/sprints/agent-attribution-2026)
5. **Winter Hacks (WeMakeDevs × AWS Builder Center, Bharat Builds Tour).** Fully online across India, with no tracks: build anything, as long as it runs on AWS. Teams of 1–4. ₹10 lakh in AWS credits for the top 8 teams, and the top 10 students (final-year 2027 or pre-final-year 2028) get fast-tracked to Amazon interviews for 6-month internships or full-time roles. Runs **17 Dec 08:00 → 21 Dec 00:00**. [Event page](https://www.wemakedevs.org/aws/winter) · [X post](https://x.com/WeMakeDevs/status/2128452130805821759) · 3 Dec 17:01
6. **Mistral Applied AI hackathon (Paris, in person).** One day, solo, on 16 Jan, with about 50 seats, for Master's students and recent grads. Standouts get internship interviews, but you pay for travel and visa yourself. Apply by **24 Dec** (per an X post; I didn't open Mistral's page). [X post](https://x.com/Web3Kyami/status/2128481209441259714) · 3 Dec 18:57
7. **Hack the Flame 2.0 (Microsoft Student Chapter, Banasthali Vidyapith).** Online, 24 hours, ₹30,000 prize pool, for teams of 2–4 college students from across India. Runs **26–27 Dec**; no registration deadline is given. [LinkedIn](https://www.linkedin.com/posts/msc-bv_hacktheflame2-hackathon-microsoftstudentchapter-activity-7529872351027519488-_IFl)

Still open from earlier briefs: Kiroween (closes 5 Dec 03:30), Reddit Game of the Day ($35k, 8 Dec), PromptWars Pune (8 Dec), Rack It Up (register by 9 Dec), lablab Agent Stack 48 (11–13 Dec), Merry Shipmas (Fetch.ai, 12–19 Dec, Bengaluru or online), OfEd Agent Engineering (16 Dec), Codegeist ($120k, 22 Dec), Cloud9 × JetBrains (13 Jan), Twilio Voice AI ($30k, 26 Jan) and PICO ($50k, 1 Feb).

**Winners**
- **ONCALL won Best Use of TrueForge (an NVIDIA DGX Spark) at WeMakeDevs' Agent Harness Hackathon.** It's an incident-response agent that runs four investigators in parallel, prepares rollbacks in Daytona sandboxes and asks for human approval before touching production. [X post](https://x.com/WeMakeDevs/status/2128345987324256398) · 3 Dec 10:00
- **IIT Kharagpur's Team Signal took 1st in the Emerging Technologies track (S$13,750) at the Singapore-India Hackathon 2026** with an AI sales-intelligence tool that spots promising business opportunities. [X post](https://x.com/IITKgp/status/2128345985483153684) · 3 Dec 10:00
- **Lexsi Labs' AI Safety and Alignment Hackathon wrapped up: 2,023 participants from 83 countries and 369 submissions, all released openly on Hugging Face.** Multilingual and code-mixed safety had the most entries (92). [X post](https://x.com/Lexsi_labs/status/2128513051099800004) · 3 Dec 21:03
- **SwarmMind won at AGI House's Gemma 4 Hardware Hackathon (Google DeepMind).** It runs Gemma 4 on three local devices, and if the leader fails, a backup takes over mid-answer in 625 ms. [X post](https://x.com/agihouse_org/status/2128604912271691874) · 4 Dec 03:08
- **Amazon's Build, Ship, Shape hackathon announced its 12 winners**, and the gallery has every project. [X post](https://x.com/devpost/status/2128596527773786243) · 4 Dec 02:35

### Student perks and credits
- **Research Software Catalyst Fund:** up to $50,000 for 3–6 months building open tools for AI-assisted research software. Individuals and informal teams anywhere (India included) can apply without an institution, but companies can't. One short proposal is due **31 Dec**. [Fund page](https://researchsoftwarecatalyst.fund/apply/) · [X post](https://x.com/anurag_629/status/2128681194606809503) · 4 Dec 08:12
- **Winter Hacks → Amazon:** your project can stand in for Amazon's screening round (2027/2028 graduates). New AWS accounts also get up to $200 in free credits. [Event page](https://www.wemakedevs.org/aws/winter)
- **Sarvam Startup Program:** credits plus direct access to Sarvam engineers if you build on the Sarvam stack. 50+ startups have used it, transcribing 23M+ minutes of audio. [X post](https://x.com/SarvamAI/status/2128451590185160803) · 3 Dec 16:59
- **Claude Corps (Anthropic × CodePath × Social Finance):** a 12-month fellowship embedded at US nonprofits. Cohort 3 applications are reviewed on a rolling basis until **28 Feb 2027**, and it needs US work authorisation. [Claude Corps](https://www.claudecorps.org)

### Grok Bots
- **A checklist for bots that actually work:** one bot per job, a name that says what it does, no made-up numbers, sources on every claim, and never let it press post. [X post](https://x.com/Denche2005/status/2128356303101653240) · 3 Dec 10:41
- **"Bot Best Practices Teacher" is a free template** that reads the official Grok Bot guides every week and suggests changes for each of your bots, without touching them. [X post](https://x.com/monetization_x/status/2128655356330942874) · 4 Dec 06:29
- **One marketing team runs an "Eval" Grok Bot that checks scraped data against the source before any report is built:** 49 of 52 checks passed, and 286 of 286 numbers matched. [X post](https://x.com/Tozija/status/2128579120703410516) · 4 Dec 01:26
- **A Grok Bot can now list every routine across all your bots.** The post includes ideas for a "fleet dashboard" page. [X post](https://x.com/CarolinaDill/status/2128563528415973483) · 4 Dec 00:24
- **"Storage Keeper" is a free template** that watches a shared 125 GB bot workspace, flags big old build folders and is read-only by default. [X post](https://x.com/allthemoney/status/2128472927607599482) · 3 Dec 18:24

### Build idea of the day
**An "agent or human?" detector for Apart's Agent Attribution Hackathon (online, 11–13 Dec).** Generate labelled traces by running Qwen4-35B-A3B locally through Ollama (`ollama run qwen4`) as an agent on scripted web and CLI tasks, then record yourself doing the same tasks. Train a lightweight classifier on timing, retry and tool-call patterns. Use Memanto to show how an agent's memory makes its behaviour more consistent (and so easier to spot) across sessions. Qwen4's open Apache-2.0 weights mean you can publish the whole pipeline, which fits Apart's fellowship track. Submissions close 14 Dec 17:29 IST.

### What the field is arguing about
- **Should the open-weights decision be separate from the API decision?** DeepSeek's new systemic-risk policy summary judges weights release and API service as two separate decisions. The closer a model gets to the frontier in a risk area, the more conditions it attaches before releasing weights. Readers disagree on whether that's a step back from open source. [X post](https://x.com/netloafer/status/2128691012818055267) · 4 Dec 08:51 · [X post](https://x.com/gocacheme/status/2128499626533892468) · 3 Dec 20:10
- **Is a 626 GB or 2.74T "open" model really open for most people?** The Ergo and M4 launches revived the point that if you can't self-host, open weights mostly mean another API. [X post](https://x.com/arsalkhan963/status/2128372676993409048) · 3 Dec 11:46
- **Is Anthropic's "OpenAI as the boogeyman" framing sincere?** Its former research-infrastructure lead Shaya Zarkesh says the company uses it to justify moving faster. [The Decoder](https://the-decoder.com/former-employee-accuses-anthropic-of-needing-openai-as-a-boogeyman/) · 4 Dec 02:22
- **Should vibe-coding platforms run your ads too?** Emergent launched an agent that creates, runs and optimises Google Ads campaigns, following Replit. Critics warn of a web full of spammy sites and more ad fraud. [TechCrunch](https://techcrunch.com/2026/12/03/vibe-coding-startups-look-to-advertising-for-growth-but-spam-risks-loom/) · 4 Dec 03:52

### Worth reading in full
1. [Sebastian Raschka, "How far behind are open-weight models?"](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html): actual numbers on the gap between open and closed models, useful for choosing what to build on.
2. [Hugging Face, "Welcome Qwen 4"](https://huggingface.co/blog/qwen4): a clear walk-through of a hybrid Gated DeltaNet + sparse-attention design, plus how to run and fine-tune it.
3. [OpenAI, "How we measure alignment"](https://openai.com/index/how-we-measure-alignment): what static evals can and can't tell you, which applies to any eval you write.
4. [Axel Labs, "Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090"](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090): ~79 tok/s on one 24 GB GPU, made possible by 468 GiB of host RAM. A lesson in where the real bottleneck is. ([HN, 237 pts](https://news.ycombinator.com/item?id=50751970))
5. [Cloudflare, "Fully post-quantum in 2027"](https://blog.cloudflare.com/project-quantum-leap/): what a real post-quantum migration plan looks like, a day after the NSA advisory.

### Quiet accounts and what I couldn't open
- Quiet: @AnthropicAI, @AIatMeta and @karpathy (no posts in the window). @simonw posted once (Datasette Advent day 3), @trending_repos once, @huggingface mostly reposts (one original, on Qwen 4), @_akhaliq only paper links and @anurag_629 three posts (one useful: the Catalyst Fund). @WeMakeDevs posted 4 times and @devpost 6. The hackathon-winners search was thin (13 matches), so I ran broader hackathon and India searches.
- Couldn't open: Reddit (r/LocalLLaMA and r/MachineLearning returned a block page), Product Hunt and Reuters (blocked), VentureBeat (empty feed), Kaggle (JavaScript-only listing) and the OpenAI Foundation fellowship page (403). The Anna University hackathon page is JavaScript-only, so its details come from Unstop's listing data. Neither DeepSeek's policy document itself nor Mistral's Paris hackathon page was opened; both come from posts. An X Article summarising Reality Check results needed a login. Today's TLDR AI issue wasn't out yet, and Ben's Bites and Import AI had no new issue in the window. Not checked this run: DoraHacks and MLH.

## Archive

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
