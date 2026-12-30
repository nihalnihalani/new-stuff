# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-30

## Daily X Brief — Wednesday, 30 Dec 2026

**Window:** 29 Dec 2026, 9:00 AM IST (from 8:58 AM IST, the last run) – 30 Dec 2026, 9:00 AM IST  
**Sources checked:** 15 X accounts (57 posts), 6 X searches (411 unique posts, ranked by engagement), GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter), Hugging Face (trending models, datasets, Spaces, daily papers), Hacker News (front page & Show HN), Product Hunt, r/LocalLLaMA & r/MachineLearning, OSS AI tool releases (llama.cpp, vLLM, Ollama, LangChain/LangGraph, transformers), AI news outlets & newsletters, lab blogs and changelogs, India AI coverage, Devpost, Unstop, MLH, lablab.ai, DoraHacks, Kaggle, and LinkedIn search.

#### TL;DR
- **Google discloses theft of Gemini 4 code:** An attacker copied code from two Gemini 4 models out of a testing environment; Google says there are no signs that customer, user or training data was accessed, and the story reopened the debate over concentrating AI in a few labs.
- **Small local models and full-duplex voice stand out:** Simeron's 2.6 GB Marlin-4B drew 465 points on HN, OpenBMB's Apache-2.0 MiniCPM-o 5.5 sees, listens and speaks while using tools, and Telegram's TinyASR is now listed on Hugging Face under Apache-2.0.
- **New hackathons for Indian students:** WeMakeDevs × AWS Health Hacks (7–10 Jan, online) includes fast-track Amazon interviews, IIT Dharwad's Aurora 3.0 closes registration on 4 Jan, and India selected 23 deep-tech startups for RDI funding, with Sarvam AI getting the largest grant.

---

### The One Thing That Matters Most

**Google confirmed that an attacker stole code from two versions of its Gemini models, and the open-source community is using the incident to argue against concentrating frontier AI in a handful of companies.** Google says the intrusion happened on 24–25 December in a standalone testing environment, through a vulnerability involving an employee credential; the attacker copied code from Gemini 4 Hydrogen and Gemini 4 Carbon, while Google found no signs of tampering or access to user data ([Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/), 1,566 points on HN). Hugging Face CEO Clement Delangue argued that concentrating capabilities makes stolen weights more dangerous, a post that Hugging Face reposted ([@huggingface](https://x.com/huggingface/status/2138002939230785748)). For a student builder, the practical lesson is to treat test environments and credentials as seriously as production: give each project its own narrowly scoped API keys, keep secrets out of repos, and keep an open-weights model available in case a hosted service changes.

---

### AI News

#### Labs and models
- **An anonymous author publishes a proposed AI-assisted proof of part of the Langlands program.** The repository reportedly contains 18 million lines of code and nearly 100 GB of data, and MIT mathematician Andrew Sutherland is independently checking it with AI without finding errors so far. Formal proof checking is becoming a realistic way to verify AI output in math and research projects. [The Decoder](https://the-decoder.com/someone-may-have-proved-part-of-the-grand-unified-theory-of-mathematics-with-ai/) · 30 Dec, 12:36 AM IST
- **Microsoft tests find coding agents do better without a central lead agent.** Microsoft researchers working on recreating FFmpeg found that agents performed better and more cheaply when any agent could recruit teammates and divide the work itself. Try a flat team design before adding a complex orchestrator to your own multi-agent project. [The Decoder](https://the-decoder.com/ai-coding-agents-work-better-and-cheaper-when-you-fire-their-boss-microsoft-tests-suggest/) · 29 Dec, 3:46 PM IST
- **Meta's chief AI officer disputes coverage of his recorded remarks.** The Verge reports that Alexandr Wang called humans "stupid" and predicted a post-AI society where people don't work; Wang says the comments were scenario explorations taken out of context. The backlash shows how strongly people react to claims about AI replacing jobs, which matters when you pitch products to users. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1063402/meta-ai-alexandr-wang-recording) · 30 Dec, 4:14 AM IST

#### Products and APIs
- **OpenAI's Codex Cloud adds live browser previews for iPhone and iPad apps.** Plus, Pro and Business subscribers can try an app interactively without opening Xcode, although building and installing the native app still requires a Mac. This shortens the loop for prototyping iOS demos, even if your final build still needs Apple hardware. [The Decoder](https://the-decoder.com/openais-codex-cloud-brings-live-previews-of-iphone-and-ipad-apps-to-your-browser/) · 29 Dec, 3:05 PM IST
- **Simon Willison 3D-prints an object by describing it aloud.** Using OpenAI's Skydive, he voice-controlled Bambu Studio on his Mac, which modeled the object and sent it to his printer. Voice-driven desktop agents are increasingly practical for combining AI with physical making. [@simonw](https://x.com/simonw/status/2138085313545457866) · 30 Dec, 7:00 AM IST

#### Funding and business
- **OpenAI puts revenue and efficiency ahead of user growth before its planned IPO.** Greg Brockman told employees that top-line revenue would be the main business metric, and OpenAI still plans to go public in the first half of 2027, according to the Financial Times. Expect less generous free usage and more pressure to monetize, so budget for paid usage in your projects. [The Decoder](https://the-decoder.com/openai-prioritizes-revenue-and-efficiency-over-user-growth-ahead-of-its-planned-ipo/) · 29 Dec, 4:30 PM IST
- **TechCrunch forecasts cheaper AI usage and more expensive AI development in 2027.** Since summer, token consumption has surged 89% while overall token spending has stayed flat, as open-weight models and more efficient inference push prices down. Building on top of models keeps getting more affordable, while training frontier models from scratch gets further out of reach. [TechCrunch](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/) · 29 Dec, 9:15 PM IST
- **Wand AI acquires financial-data firm Quantillium.** The deal gives Wand's finance agents standardized data on more than 50,000 publicly traded companies across 60 stock exchanges; terms were not disclosed. Proprietary, well-structured data is a strong moat for vertical AI agents. [Dealroom News](https://dealroom.co/news/185464-wand-acquires-financial-data-firm-quantillium-to-power-ai-finance-agents/) · 29 Dec, 8:11 PM IST

#### Policy and privacy
- **Musk, Altman and Amodei are among AI CEOs set to testify before US Congress.** The House panel set the hearing for February 9 as the incoming Democratic majority begins pursuing AI regulation. New federal rules on AI could affect how student startups collect data and deploy agents in 2027. [Reuters](https://www.reuters.com/world/us-house-panel-sets-february-hearing-with-leading-ai-executives-2026-12-29/) · 29 Dec, IST time not stated
- **Sony may have trained AI on PlayStation personal data for months.** The Verge reports that Sony's updated privacy policy took effect in September, while users were notified only last week, and it offers no clear way to opt out. Tell users clearly before using their data for training, even in a small app. [The Verge](https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training) · 29 Dec, 7:27 PM IST

#### India
- **Sarvam AI gets the largest grant in India's second round of RDI Fund support.** India selected 23 startups and committed ₹1,214.33 crore, with Sarvam receiving about $26.9 million. The funding supports domestic AI development and could lead to more research collaborations and roles in Indian AI labs. [Dealroom News](https://dealroom.co/news/185508-india-grants-sarvam-ai-26-9m-in-deep-tech-rdi-funding-round/) · 29 Dec, 9:24 PM IST
- **L&T plans a gigawatt-scale AI facility with NVIDIA backing.** The facility would run through LTN Compute, in which NVIDIA agreed to invest ₹218.6 crore for a 14.04% stake; L&T has not disclosed the location or timeline. More domestic compute could eventually make training and inference capacity easier to get for Indian developers. [Inc42](https://inc42.com/buzz/lt-sets-sights-on-gigawatt-scale-ai-facility-with-nvidia-backing/) · 29 Dec, 12:24 PM IST

---

### New Models and Weights

| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| **Marlin-4B** | Simeron Technologies | 4B (2.6 GB) | Apache-2.0 | Looped language model with recurrent KV memory and 256K context, trained on Qwen3.5-4B; runs on a laptop. | [GitHub](https://github.com/simeronAI/marlin) |
| **MiniCPM-o 5.5** | OpenBMB | 35B-A3B MoE | Apache-2.0 | Full-duplex omni-modal agent that keeps watching and listening while it speaks, reasons and calls tools. | [Hugging Face](https://huggingface.co/openbmb/MiniCPM-o-5_5) |
| **Agent-Venus-35BA3B** | Ant Group (Venus Team) | 35B-A3B MoE | Apache-2.0 | Multimodal agent fine-tuned from Qwen4-35B-A3B for tools, files, browsers and desktop apps, trained to stay within the user's request. | [Hugging Face](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B) |
| **mobius-1-flash** | vllm-sr | 7.94B | Apache-2.0 | Decision model that returns answers with confidence scores for text, images, video or PDFs. | [Hugging Face](https://huggingface.co/vllm-sr/mobius-1-flash) |
| **Kanti Tiny** | Kanti AI | 254 KB (engine included) | Open source (exact license not stated on page) | CPU-only English text-to-speech that runs on an ESP32-C3 microcontroller, though slowly (215 points on Show HN). | [Kanti AI](https://kantiai.com/) |
| **TinyASR (license change)** | Telegram | ~30–38 MiB per language | Apache-2.0 (previously GPL-3.0) | The model page now shows Apache-2.0, making this offline 75-language speech recognizer easier to ship in closed-source apps. | [X post](https://x.com/superalesha/status/2138066385674858928) |

---

### Benchmarks and Leaderboards

- **Marlin-4B scores a 66.0% six-exam average:** Its authors report 114.9 tok/s on an Apple M4 Max and say it beats Devstral Small 2 24B, Phi-4 14B and base Qwen3.5-4B. [Marlin README](https://github.com/simeronAI/marlin)
- **MiniCPM-o 5.5 on streaming and full-duplex tests:** OpenBMB reports 76.6 on Omni-StreamingEval, 86.4 on FDB v1.5 and 60.0 on FDB v3, claiming the best results among omni-modal models under 100B parameters. [@paperswithcodee](https://x.com/paperswithcodee/status/2138062849846939796)
- **Static types barely change coding-agent success in one analysis:** @pradyum1916 summarizes Evil Martians' tests across ten languages and three benchmarks, where typed and dynamic languages both solved about 65% of tasks at the same difficulty. [@pradyum1916](https://x.com/pradyum1916/status/2137771844594008152)

---

### Trending Repos and Projects

1. **[bytedance/deer-flow](https://github.com/bytedance/deer-flow)** — Open-source harness for long-running agents that research, code and create, with sandboxes, memory and sub-agents (+401 ⭐ today, 87,520 ⭐ total). You could use it as the base for a research assistant that works on a task for hours. *(Python)*
2. **[google/langextract](https://github.com/google/langextract)** — Extracts structured information from unstructured text using LLMs and traces each extraction back to its source (+103 ⭐ today, 40,118 ⭐ total). You could build a tool that pulls fields from medical forms or legal notices with verifiable citations. *(Python)*
3. **[t8y2/motty](https://github.com/t8y2/motty)** — Native Go desktop app combining SSH, SFTP, port forwarding, remote desktop, an AI assistant and MCP in one window (+151 ⭐ today, 6,028 ⭐ total). You could connect a coding agent to manage and debug a remote student-project server. *(Go)*
4. **[sherwinvishesh/bungee](https://github.com/sherwinvishesh/bungee)** — Open-source desktop agent that performs jobs you describe across your apps and can rewind its actions (710 ⭐ total). You could study its undo design to build agents that users can safely correct. *(TypeScript)*
5. **[AmaLS367/AmaFloat](https://github.com/AmaLS367/AmaFloat)** — Lossless BF16 weight compression and CUDA inference for LLMs, described by its author as running Qwen4-35B-A3B without quantization on a 4 GB laptop GPU (104 ⭐ total; Show HN). You could use it to experiment with larger models on limited student hardware. *(Rust)*
6. **[zalify/offdesk](https://github.com/zalify/offdesk)** — Self-hosted platform for running a team of AI agents on your own computers with Claude Code, Codex and Antigravity (+94 ⭐ today, 636 ⭐ total). You could set up a small team of coding agents for a group project. *(Rust)*
7. **[agterm](https://x.com/GithubProjects/status/2137814380683350465)** (via @GithubProjects) — Open-source macOS terminal that keeps each coding-agent session named, scriptable and marked as blocked or done. You could write scripts that notify you when a long-running agent needs input. *(Language not stated)*
8. **[karpathy/llm.c](https://github.com/karpathy/llm.c)** — Trains GPT-2 in plain C/CUDA without PyTorch (31,819 ⭐ total; via @GithubProjects). You could modify it to understand exactly how training works at a low level. *(CUDA)*
9. **[google/or-tools](https://github.com/google/or-tools)** — Google's fast software suite for solving combinatorial optimization problems (+2,132 ⭐ this week, 16,915 ⭐ total). You could pair it with an LLM to turn a natural-language request into a timetable or delivery schedule. *(C++)*
10. **[langfuse/langfuse](https://github.com/langfuse/langfuse)** — Open-source AI engineering platform with an AI gateway, agent observability, evals and prompt management (+43 ⭐ today, 39,201 ⭐ total). You could trace your hackathon agent to find slow, expensive or failing steps. *(TypeScript)*
11. **[runkids/skillshare](https://github.com/runkids/skillshare)** — Syncs skills, agents, MCP servers and plugins across AI CLI tools with one command (+12 ⭐ today, 3,904 ⭐ total). You could share one consistent agent setup with everyone on your team. *(Go)*
12. **[Open Yap 1K](https://huggingface.co/datasets/TheAgenticDataCompany/open-yap-1k)** (Hugging Face dataset) — A 1,000-hour corpus of natural dual-channel English conversations for commercial or research use, with an 8.92-hour sample on Hugging Face (1,001 likes). You could use the sample to test turn-taking in a voice agent. *(Dataset)*
13. **[Diffusers.js](https://huggingface.co/spaces/webgpu-kernels/diffusers.js)** (Hugging Face Space) — Generates images, video and music directly in the browser using WebGPU (107 likes on HF). You could build a generative web demo that needs no inference server. *(JavaScript)*
14. **[ed-donner/agents](https://github.com/ed-donner/agents)** — Course repository for ed-donner's Complete Agentic AI Engineering Course (+11 ⭐ today, 6,866 ⭐ total). You could work through its notebooks to prototype your first agent project. *(Jupyter Notebook)*
15. **[llama.cpp `b13808`](https://github.com/ggml-org/llama.cpp/releases/tag/b13808)** — One of 14 llama.cpp builds released in the window; this one creates server disk prompt-cache files with owner-only permissions. You could update a self-hosted local LLM server to avoid exposing cached prompts to other users on the machine. *(C++)*

---

### Hackathons

#### Open (soonest deadline first)
1. **[Asia Hackathon 2027](https://www.linkedin.com/posts/tech-team-india_asiahackathon2027-hackathon2027-codingchallenge-activity-7539291830522249216-LI6b)** (Tech Team India — LinkedIn) — ₹12,000 cash pool plus gadgets and free domains. Free national-level online event, individual entries only, open to all. **Registration deadline: 3 Jan 2027, 12:00 AM IST** (LinkedIn post).
2. **[Build with AI Hackahton](https://unstop.com/hackathons/build-with-ai-hackahton-product-space-1901533)** (Product Space — Unstop) — Listed cash prizes include ₹25,000, ₹15,000, ₹10,000 and ₹50,000. Free online hackathon to build an agentic AI product; teams of 1–2 students. **Registration closes: 3 Jan 2027, 11:59 PM IST** (Unstop).
3. **[Aurora 3.0](https://unstop.com/hackathons/aurora-30-parsec-70-iit-dharwad-1877963)** (IIT Dharwad — Unstop) — Prizes not listed. Hybrid AI/ML hackathon in Dharwad using satellite imagery and geospatial data for environmental problems; teams of 1–4 students. **Registration closes: 4 Jan 2027, 11:59 PM IST** (Unstop).
4. **[Punehacks](https://unstop.com/hackathons/punehacks-dr-d-y-patil-technical-campus-1897608)** (Dr D Y Patil Technical Campus — Unstop) — Prizes not listed. Hybrid hackathon in Talegaon Dabhade, Pune, for solutions to real-world problems; individual registration for undergraduate, engineering and postgraduate students. **Registration closes: 9 Jan 2027, 12:00 AM IST** (Unstop).
5. **[Health Hacks](https://www.wemakedevs.org/aws/health)** (WeMakeDevs × AWS Builder Center) — ₹10 lakh in prizes: fast-track Amazon interviews for the top 10 students and $1,000 in AWS credits for each of the top 10 teams. Free online event from 7–10 Jan for university students in India aged 18+, teams of 1–4. **Submission deadline: 10 Jan 2027, midnight IST.**
6. **[DevHack 8.0](https://unstop.com/hackathons/devhack-80-parsec-70-iit-dharwad-1881869)** (IIT Dharwad — Unstop) — Prizes not listed. Hybrid challenge in Dharwad to design a mobile AI image editor controlled by natural language; teams of 3–5 students. **Registration closes: 11 Jan 2027, 11:59 PM IST** (Unstop).
7. **[Hack Your Path 8.0](https://unstop.com/hackathons/hack-your-path-80-hyderabad-institute-of-technology-and-management-hitm-hyderabad-1899191)** (HITM Hyderabad — Unstop) — Listed cash prizes of ₹25,000, ₹15,000, ₹10,000 and ₹1,000. Offline 24-hour national-level hackathon near Hyderabad; teams of 2–4 undergraduates, freshers and other developers. **Registration closes: 15 Jan 2027, 4:00 PM IST** (Unstop).
8. **[DEVWARS](https://unstop.com/hackathons/devwars-google-developer-groups-sui-1899284)** (Google Developer Groups - SUI — Unstop) — ₹20,000 / ₹10,000 / ₹5,000 for the top three teams. Offline coding and startup-pitching event in Indore; teams of 1–3 students. **Registration closes: 17 Jan 2027, 11:59 PM IST** (Unstop).
9. **[Speed Demon II: Golden Gate Grand Prix](https://unstop.com/hackathons/speed-demon-ii-golden-gate-grand-prix-hackathon-raptors-1842258)** (Hackathon Raptors — Unstop) — $700 / $300 / $150 for the top three, plus $100 for the fastest single lap. Free online optimization hackathon from 29 Jan–1 Feb across 36 programming languages; open to all, teams of 1–4. **Registration closes: 30 Jan 2027, 8:30 PM IST** (Unstop).
10. **[Checkmate: The Chainguard Checks Hackathon](https://www.wemakedevs.org/hackathons/checkmate)** (WeMakeDevs) — Grand prize is a paid trip to KubeCon Barcelona or $5,000 cash; registering by 31 Dec also enters a draw for an Apple iPad. Free online event from 28–31 Jan to build reusable pull-request checks; open to anyone worldwide. **Submission deadline: 31 Jan 2027, midnight IST.**

#### Winners
- **Sardi Saathi**, built by Shreyansh Jain and Anvesha Chauhan of Team Vector, won first place and $3,000 in AWS credits at WeMakeDevs × AWS **Winter Hacks**; it coordinates blanket pickups and deliveries between collection points, volunteers and shelters ([@WeMakeDevs](https://x.com/WeMakeDevs/status/2137875024271007832)).
- Seven other **Winter Hacks** teams, placed second through eighth, each won $1,000 in AWS credits ([@WeMakeDevs](https://x.com/WeMakeDevs/status/2137860359998623996)).

---

### Student Perks and Credits

- **Fish Audio free tier:** Any free account gets 8,000 credits per month, up to 7 minutes of AI voice generation, with no credit card. Newly listed on AI Credit Radar on 29 Dec; the listing doesn't say this is a brand-new offer. **Deadline: No application deadline stated; credits are monthly.** [AI Credit Radar](https://aicreditradar.com/offers/fish-audio-free-tier/)
- **Temporal Cloud free credits:** $150 in free credits for 90 days, plus $5 usage credit every month, for running durable workflows and long-running AI agents. Also newly listed on 29 Dec rather than confirmed as a new launch. **Deadline: No application deadline stated; credits expire after 90 days.** [AI Credit Radar](https://aicreditradar.com/offers/temporal-cloud-free-credits/)
- **Amazon interview fast-track through Health Hacks:** The newly announced hackathon gives fast-track Amazon interviews for a six-month internship or full-time role to the top 10 students, and its page says you don't need to win a prize to be picked. **Deadline: 10 Jan 2027, midnight IST.** [@WeMakeDevs](https://x.com/WeMakeDevs/status/2137937874410766742)

---

### Grok Bots

- **Local kitchen voice assistant:** @Texas_Twins_Dad used Grok Bot to turn an old Echo Show into a local assistant running Whisper and Gemma at home, including a custom wake word ([@Texas_Twins_Dad](https://x.com/Texas_Twins_Dad/status/2138037999312998732)).
- **Team of 14 agents with clear limits:** @MinhTam_EBP described giving each Grok-based agent one responsibility, such as an inbox agent that can read and draft email but cannot send it ([@MinhTam_EBP](https://x.com/MinhTam_EBP/status/2137794493550137435)).
- **CEO coach built from recorded calls:** @jsawadd runs six Grok Bots, including a coach with access to 650 recorded calls ([@jsawadd](https://x.com/jsawadd/status/2137983661819437338)).
- **Portable memory across Grok Bot, Cursor and DeepSeek:** @sibylcap opened sibyl memory to everyone, letting memories link to each other across these tools ([@sibylcap](https://x.com/sibylcap/status/2137815142041854250)).

---

### Build Idea of the Day

Build **VisitReady**, a pre-appointment health assistant for **[Health Hacks](https://www.wemakedevs.org/aws/health)**, which runs online from 7–10 January. Use **[google/langextract](https://github.com/google/langextract)** to pull medications, symptoms and test values out of a patient's reports, linking every item to the original text. Add a voice intake flow with **[MiniCPM-o 5.5](https://huggingface.co/openbmb/MiniCPM-o-5_5)** so patients can speak naturally and interrupt, and use **[langfuse/langfuse](https://github.com/langfuse/langfuse)** to trace and evaluate each step. Deploy the app on AWS and demo how a doctor gets a one-page, source-backed summary without spending time on paperwork.

---

### What the Field Is Arguing About

- **Should open-weight models be banned?** A post summarizing an interview reported that Geoffrey Hinton proposed FDA-style AI regulation and a ban on open weights; a top daily post on r/LocalLLaMA strongly criticized the same interview ([@JonhernandezIA](https://x.com/JonhernandezIA/status/2137862912450376097)).
- **Delayed open-weights releases:** @MiaAI_lab questioned why labs delay releasing open weights, arguing that a model can lose relevance before it becomes available ([@MiaAI_lab](https://x.com/MiaAI_lab/status/2137810544375820419)).
- **Anthropic's valuation versus developer sentiment:** Latent Space describes the #DeClaude movement and a low point in developer sentiment toward Anthropic, even as the company trades at a very high valuation ([Latent Space](https://latent.space/p/ainews-declaude/)).

---

### Worth Reading in Full

1. **[LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](https://huggingface.co/papers/2612.44721)** (66 upvotes on HF): an open-source full-duplex speech-to-speech model built around a 7.9B MoE backbone with 1.3B active parameters.
2. **[Real-Time Computer Use Agents with Asymmetric Self-Play](https://huggingface.co/papers/2612.41976)** (23 upvotes on HF): pairs a fast 4B executor with a 27B supervisor, a useful pattern for making agents cheaper and faster.
3. **[FileMem: Remembering Personal Files at the Right Level of Detail](https://huggingface.co/papers/2612.42665)** (19 upvotes on HF): stores personal-file observations at multiple levels of detail, directly relevant to anyone building RAG over documents.
4. **[The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram](https://latent.space/p/dailygram/)** (Latent Space, 30 Dec): a conversation on voice as the main interface for computing.
5. **[A guide to Congress' big plans for Big Tech](https://www.theverge.com/policy/1062287/democrats-congress-tech-policy-ai-data-centers)** (The Verge, 29 Dec): lays out the AI and data-center policy agenda the new Congress can start on 3 January.

---

### Quiet Accounts and Gaps
- **Quiet (no posts in the window):** @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @_akhaliq, @karpathy, @devpost. @MistralAI posted only one reply, and @huggingface posted only 8 reposts.
- **Lab blogs & newsletters with no new posts found in the window:** OpenAI news and API changelog, Anthropic news and platform release notes, DeepMind, Gemini API changelog, Mistral, DeepSeek changelog, NVIDIA, Hugging Face, Import AI, and Ben's Bites. vLLM, Ollama, LangChain and transformers had no new GitHub releases in the window.
- **Couldn't open:** Reuters (401 — covered via search), VentureBeat (429 — covered via search), Ars Technica's AI page (405 — covered by its RSS feed), Meta AI via direct curl (400 — opened with WebFetch), Qwen's blog page (rendered no readable posts), Microsoft's old AI feed (410), Reddit JSON (403; covered by WebFetch and search, without scores), Product Hunt topic pages and two Devpost event pages (Cloudflare challenge; Product Hunt covered by WebFetch of its leaderboard), Kaggle via direct curl (opened with WebFetch), and two gated Hugging Face datasets. DoraHacks' listing page did not render individual events.
- **X search coverage:** The connector returned at most 25 posts per call, so the five busiest searches were sampled across several parts of the window; `ai-hackathon-winners` returned 7 posts across the full window.
- **GitHub Archive:** Archived at [nihalnihalani/new-stuff](https://github.com/nihalnihalani/new-stuff).

---

## Archive

- [2026-12-30](briefs/2026-12-30.md)
- [2026-12-29](briefs/2026-12-29.md)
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
