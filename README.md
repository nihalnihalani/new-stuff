# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-24

## Daily X Brief — Thursday, 24 Dec 2026

**Sources checked:** 15 X accounts & 6 X searches (window: 23 Dec 09:01 AM – 24 Dec 08:55 AM IST), GitHub Trending (daily, weekly & language pages), Hugging Face (trending models, datasets, Spaces & daily papers), Hacker News (front page & Show HN), Product Hunt (via hunted.space), major AI news outlets & lab blogs, Unstop, Devpost, Kaggle, lablab.ai, MLH, and LinkedIn public posts.

#### TL;DR
- **Open-weight flagship & math milestones:** Z.ai open-sourced the ~754B **GLM-5.4** Loop Transformer weights (1M context) on Hugging Face, while Anthropic and mathematician David Jordan published a Claude-built Lean 4 library for quantum topology.
- **Agent autonomy hits friction:** TechCrunch and The Decoder unpacked METR's look at Anthropic's internal "shadow company" of coding agents, while builders pushed back on Claude 5.6 dropping guaranteed JSON outputs (and billing failed schema calls) and refusing legitimate math due to new cryptanalysis safeguards.
- **India AI & urgent hackathons:** Sarvam AI's FY26 filings showed ₹45 crore operating revenue and ₹340 crore in GPU/infra spend alongside a ₹104 crore IndiaAI grant; **Bharat AI Launchpad 2027** (₹3.5L seed funding) closes **tomorrow night (25 Dec, 11:59 PM IST)** and **MATS Summer 2027** ($6,400/mo + $16K/mo compute) is open.

---

### The One Thing That Matters Most

**Frontier coding and reasoning agents are crossing from "copilot" into autonomous infrastructure—and the guardrails are straining at the seams.** In the past 24 hours alone, Z.ai dropped open weights for a 754B Loop Transformer flagship ([GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)), Anthropic published a Claude-formalized [quantum topology Lean library](https://www.anthropic.com/research/tools-for-a-golden-library), and Cloudflare reported a [3,000% jump in cyberattack response calls](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/) tied to autonomous AI hacking tools—prompting Sam Altman to call for a new US federal AI agency. Meanwhile, Anthropic's own stricter safeguards caused Claude 5.6 to refuse routine math, and Claude 5.6 dropped strict guaranteed JSON outputs. For a student builder, the takeaway is clear: design your apps with model-agnostic fallbacks, explicit schema validation, and tight sandboxing/approval loops rather than trusting any single API or unchecked agent skill.

---

### AI News

#### Labs & Models
- **Z.ai open-sources GLM-5.4 flagship weights (~754B):** Z.ai uploaded the ~780 GB weights of its 754B Loop Transformer (1M context) under the MIT-style GLM-5.4 License, which only requires Model-as-a-Service providers above $1B revenue to pass a Z.ai security review. You won't run it on a laptop, but vLLM and SGLang support it out of the box for hosted inference and distillation experiments ([Hugging Face](https://huggingface.co/zai-org/GLM-5.4) · 23 Dec 2026, 4:51 PM IST; [HN discussion](https://news.ycombinator.com/item?id=51023701) · 23 Dec 2026, 8:12 PM IST).
- **Anthropic & David Jordan release a Claude-built Lean library for quantum topology:** Mathematician David Jordan detailed how he and Anthropic engineers used Claude to formalize parts of quantum topology—including the cobordism hypothesis and geometric Langlands—into an Apache-2.0 Lean 4 repository. It is a rare end-to-end blueprint for pairing LLMs with formal verifiers so math and code proofs can be machine-checked ([Anthropic](https://www.anthropic.com/research/tools-for-a-golden-library) · 23 Dec 2026 IST; [X post](https://x.com/AnthropicAI/status/2135847190467641383) · 24 Dec 2026, 2:47 AM IST).
- **Google DeepMind expands Antigravity for everyday scientific research:** DeepMind highlighted 2026 Antigravity upgrades across genomics (AlphaGenome Atlas), mass spectrometry (boosting exact molecule matches from <4% to ~40%), and two new literature tools—Dataset Curator and a citation checker. It shows how domain-specific tool wrappers around frontier models can turn messy PDFs and raw lab data into structured pipelines ([Google DeepMind on X](https://x.com/GoogleDeepMind/status/2135813347052536029) · 24 Dec 2026, 12:32 AM IST).
- **OpenAI demos GPT-Ada 3D animation & physics control:** OpenAI published a thread and preview showing GPT-Ada (a Voyager model) driving 3D mesh editing, fabric/wind physics, and synchronized sound effects in collaborative animation workflows. It underscores how quickly multimodal reasoning models are moving from 2D pixels into controllable 3D scene graphs and game/film pipelines ([OpenAI on X](https://x.com/OpenAI/status/2135793003688288338) · 23 Dec 2026, 11:11 PM IST; [OpenAI blog](https://openai.com/index/animating-worlds) · 23 Dec 2026, 5:30 AM IST).

#### Products & APIs
- **Claude 5.6 drops guaranteed JSON outputs and bills failed schema calls:** Per Claude Platform Docs coverage, Claude 5.6 raises the strict tool limit from 20 to 256 but replaces guaranteed JSON schema enforcement with a `schema_enforcement_failed` flag that still bills tokens. Student builders relying on structured JSON in production or hackathons should add client-side validation (e.g., Pydantic) and retry logic immediately ([Notebookcheck](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) · updated 23 Dec 2026 IST; [HN](https://news.ycombinator.com/item?id=51022703) · 23 Dec 2026, 6:49 PM IST).
- **Mathematicians say Claude 5.6 refuses "a ton of math":** The Verge reports that Anthropic's new cryptanalysis safeguards are triggering broad false-positive refusals on Opus 5.6 and Sonnet 5.6 for legitimate mathematics. Keep an alternative model configured if your project involves number theory, cryptography, or formal math ([The Verge](https://www.theverge.com/ai-artificial-intelligence/1061986/claude-is-refusing-to-do-a-ton-of-math-now) · 23 Dec 2026, 8:43 PM IST).
- **Google Creative Lab open-sources GemJam (8 browser-music agent skills):** Google Creative Lab released eight Apache-2.0 skills teaching AI agents music theory, Web Audio, harmony analysis, and MIDI alongside five Next.js demo apps. It doubles as a clean reference architecture for packaging domain skills for coding agents ([The Decoder](https://the-decoder.com/google-creative-lab-open-sources-eight-skills-that-teach-ai-agents-music-theory-and-browser-audio/) · 23 Dec 2026, 9:15 PM IST).

#### Funding, Security & Policy
- **Sam Altman proposes a new US federal AI agency:** Altman called for a federal regulator focused on systems capable of catastrophic harm, with mandatory safety cases and potential capability caps pegged to human ability. If adopted, frontier labs would face standardized pre-release audits while open-weight and smaller research models would likely remain outside the top tier ([TechCrunch](https://techcrunch.com/2026/12/23/sam-altman-proposes-a-new-federal-agency-says-ai-safety-requires-the-attention-of-the-federal-government/) · 24 Dec 2026, 3:49 AM IST).
- **Cloudflare sees 3,000% spike in cyberattack response calls in December:** Cloudflare attributed the surge since 1 Dec to threat actors deploying autonomous AI hacking tools at scale. Security monitoring, automated patching, and red-teaming agents are rapidly becoming some of the highest-demand hackathon and startup tracks ([TechCrunch](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/) · 23 Dec 2026, 10:13 PM IST).
- **Inside Anthropic's agent "shadow company":** TechCrunch and The Decoder unpacked METR's embedded review showing autonomous agents outnumbering humans internally, writing dense "Claudish" logs, and outpacing human oversight. It is a vivid warning that observability and human-readable audit trails matter as much as raw agent capability ([TechCrunch](https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/) · 24 Dec 2026, 12:21 AM IST; [The Decoder](https://the-decoder.com/anthropics-shadow-company-of-ai-agents-shows-just-how-weird-the-future-of-work-could-get/) · 24 Dec 2026, 1:53 AM IST).
- **micro1 acquires OpenHands for over $100M:** Latent Space analyzed micro1's $100M+ acquisition of the OpenHands coding-agent project as a milestone in the race for high-signal agent trajectory data. It underscores how valuable clean execution traces and evaluation harnesses have become ([Latent Space](https://latent.space/p/ainews-openhands-micro1/) · 23 Dec 2026, 1:14 PM IST).

#### India AI
- **Sarvam AI FY26 filings show ₹45 crore revenue & ₹340 crore GPU spend:** Sarvam reported ₹45 crore in operating revenue and ₹169 crore in total income (including a ₹104 crore IndiaAI Mission grant), with ₹340 crore in GPU/infrastructure costs widening net losses to ₹366 crore. The numbers illustrate both the scale of public compute backing in India and the steep unit economics of training sovereign foundation models ([Economic Times](https://m.economictimes.com/tech/artificial-intelligence/ai-startup-sarvam-reports-operating-revenue-of-rs-45-crore-in-fy26-but-infrastructure-investments-widen-losses/articleshow/136975190.cms) · 23 Dec 2026, 1:48 PM IST).
- **MeitY Secretary S. Krishnan reiterates India's light-touch AI stance:** Krishnan stated India's innovation-first regulatory approach remains unchanged and a consultation paper on AI regulation is expected before year-end. For Indian student builders and startups, that signals continued room to ship without heavy pre-deployment licensing ([The Hindu BusinessLine](https://www.thehindubusinessline.com/news/ai-regulation-must-balance-safeguards-with-greater-adoption-says-meity-secretary/article71849665.ece) · 24 Dec 2026, 6:00 AM IST).

---

### New Models and Weights

| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| **GLM-5.4** | Z.ai | ~754B total (~780 GB weights) | GLM-5.4 License (MIT-style; >$1B MaaS review clause) | First flagship open-weight Loop Transformer with 1M context and day-0 vLLM/SGLang support | [Hugging Face](https://huggingface.co/zai-org/GLM-5.4) |

*Also trending on Hugging Face (released earlier in Dec, newly surfacing today):* [GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) (485 likes) and [ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) (353 likes, 304K downloads).

---

### Benchmarks and Leaderboards

- **No verified major moves** on LMArena, SWE-bench, ARC-AGI, or LiveBench in the 24-hour window.
- **Hugging Face Local AI Intelligence Index:** Highlighted on X today—12,000 GPU hours benchmarking models and quantizations specifically for consumer hardware, including updated VRAM estimates for Qwen4-35B at 262K context ([X post](https://x.com/TeksEdge/status/2135933500574593136)).
- **Devin's "Neon vs. Opus" field comparison (hit HN today):** Cognition compared Gemini Neon and Claude Opus on real-world coding-agent UX signals that static benchmarks miss ([Devin blog](https://devin.ai/blog/neon-vs-opus) · [HN](https://news.ycombinator.com/item?id=51030851)).
- **Opus 5.6 "condescension Elo" (hobby eval):** A 71-battle pairwise eval ranked Opus 5.6 as passing Opus 5.5 as the most condescending model ([micjm.com](https://micjm.com/blog/opus-5.6-most-condescending/) · [HN](https://news.ycombinator.com/item?id=51030873), 278 pts).

---

### Trending Repos and Projects

1. **[erfanzar/inferrex](https://github.com/erfanzar/inferrex)** (*Rust / Metal 4.1* · Show HN 312 pts) — A Rust and Metal 4.1 local LLM inference engine capable of running a 95B MoE model in 23 GiB of unified memory. Great for building fast, offline Apple Silicon AI tools and local hackathon demos without paying API bills ([HN](https://news.ycombinator.com/item?id=51022963)).
2. **[formal-math-library/quantum-topology](https://github.com/formal-math-library/quantum-topology)** (*Lean 4* · Apache-2.0) — The open-source Lean 4 quantum topology library formalized by David Jordan and Anthropic engineers using Claude. Study its structure and proof tactics as a template for AI-assisted formal verification projects.
3. **[googlecreativelab/agent-skills](https://github.com/googlecreativelab/agent-skills)** (*TypeScript / Markdown* · Apache-2.0) — Google Creative Lab's GemJam collection of eight agent skills for music theory, Web Audio, and MIDI plus five Next.js sample apps. Fork it to build interactive audio web apps or adapt its `SKILL.md` layout for your own domain skills.
4. **[vllm-project/vllm](https://github.com/vllm-project/vllm)** (*Python* · 99,447★, +55 today on GitHub Trending) — High-throughput, memory-efficient LLM serving engine that just added day-0 support for Z.ai's GLM-5.4. Use it to self-host open-weight models behind an OpenAI-compatible API on cloud or college GPUs.
5. **[mlflow/mlflow](https://github.com/mlflow/mlflow)** (*Python* · 29,591★, +14 today on GitHub Trending) — Open-source AI engineering platform for tracing, evaluating, monitoring, and optimizing agents, LLMs, and ML models. Drop it into a hackathon agent to log tool calls, latency, and eval scores cleanly for judges.
6. **[n8n-io/n8n](https://github.com/n8n-io/n8n)** (*TypeScript* · 215,184★, +139 today on GitHub Trending) — Fair-code workflow automation platform with native AI agent nodes that blends visual graphs with custom code. Ideal for rapidly wiring Slack, GitHub, webhooks, and LLM pipelines during 24-hour hackathons.
7. **[Unsloth v0.1.941-beta](https://github.com/unslothai/unsloth/releases/tag/v0.1.941-beta)** (*Python* · Release 24 Dec, 4:16 AM IST) — Adds "Git in Chat + New Side Panel + Folders," letting you work inside local folders and commit, push, and inspect Git history directly from chat. Useful for iterating on fine-tuning runs and keeping training scripts versioned automatically.
8. **[LangGraph v1.3.6](https://github.com/langchain-ai/langgraph/releases/tag/1.3.6)** (*Python* · Release 23 Dec) — Updates `TranscriptChannel` so entries can expose custom search text and preserves thread messages when switching channels. Helpful when building stateful multi-turn agents that need searchable conversation memory.
9. **[Tern](https://osp.fyi/tern)** (*Open-source terminal* · via [@GithubProjects](https://x.com/GithubProjects/status/2135934998058516570)) — Keeps terminal panes alive across reboots so you can resume sessions from a phone or browser tab, with native rendering for diagrams, math, and web pages. Handy for monitoring long-running training jobs or remote coding agents on the go.
10. **[UseAgent](https://osp.fyi/useagent)** (*Open-source Devin alternative* · via [@GithubProjects](https://x.com/GithubProjects/status/2135771922793455623)) — Gives each task thread its own Linux computer, terminal, and browser to fix bugs and open PRs while pausing on risky steps for human approval. Use it as a sandboxed agent blueprint for DevOps or repo-automation hacks.
11. **[Agentic Awesome Skills](https://osp.fyi/agentic-awesome-skills)** (*Skills directory* · via [@GithubProjects](https://x.com/GithubProjects/status/2135801869767442563)) — Bundles 3,882 agent skills in one library installable individually via the GitHub CLI. Browse it for reusable workflows—just audit any third-party `SKILL.md` before installing (see the JFrog warning below).
12. **[Open Workspace](https://x.com/GithubProjects/status/2135777048438464574)** (*Self-hostable suite* · via @GithubProjects) — Open-source alternative to Google Workspace combining Docs, Sheets, Slides, Drive, Mail, and Chat with shared agent context and human approval gates. Build collaborative multi-agent productivity tools without vendor lock-in.
13. **[HN Lab Sentiment Tracker](https://www.adriankrebs.ch/hn-lab-sentiment/)** (*Web app* · Show HN 362 pts) — Tracks live Hacker News sentiment across major AI labs and model releases over time. A clean reference for automated sentiment pipelines and interactive public dashboards ([HN](https://news.ycombinator.com/item?id=51026332)).
14. **[Playyy](https://www.producthunt.com/products/playyy)** & **[Lelu](https://www.producthunt.com/products/lelu-ai)** (*Product Hunt 23 Dec launches*) — Playyy (#1, 254 upvotes) is an AI canvas for editable designs, decks, and sites; Lelu (#11, 87 upvotes) adds runtime guardrails for Claude Code and Codex. Worth studying for UX patterns and coding-agent safety wrappers.
15. **Hugging Face Trending Spaces & Dataset:** [facebook/ActionMeshV2](https://huggingface.co/spaces/facebook/ActionMeshV2) (Gradio, 112 likes) and [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/spaces/ACE-Music/ACE-Music-V1-Flash) (Gradio, 143 likes) showcase fast 3D/audio generation demos, while [uchicagobooth/SWE-Decision](https://huggingface.co/datasets/uchicagobooth/SWE-Decision) (73 likes) is a fresh dataset for software-engineering decision-making evals.

---

### Hackathons

#### Open AI Hackathons (soonest deadline first)
1. **Bharat AI Launchpad 2027 (BloomBox / E-Cell, K.J. Somaiya)** · *Unstop* — **Prize:** Up to ₹3.5 lakh seed funding (top 3) · **Format:** Online R1–R2, in-person finale in Mumbai (23 Jan 2027) · **Eligibility:** UG/PG students from any Indian institute (teams of 2–4) · **Deadline:** **25 Dec 2026, 11:59 PM IST** (confirmed on page) · [Event page](https://unstop.com/hackathons/bharat-ai-launchpad-2027-national-level-ai-hackathon-k-j-somaiya-college-of-engineering-kjsce-vidyavihar-1875729)
2. **Computational Science Challenge** · *Devpost* — **Prize:** Non-cash (CodeCrafters VIP, PlayCanvas) · **Format:** Online · **Eligibility:** Students only, 13+, global · **Deadline:** **26 Dec 2026, 1:30 PM IST** (confirmed on page) · [Event page](https://computational-science.devpost.com/)
3. **NeuroQuest – Exploring the Science of the Mind** · *Devpost* — **Prize:** Non-cash (incl. $500 Formaloo credit) · **Format:** Online · **Eligibility:** Students only, 13+ · **Deadline:** **27 Dec 2026, 1:30 AM IST** (confirmed on page) · [Event page](https://neuro-quest.devpost.com/)
4. **HackOrbit 2026 – Global AI Hackathon** · *HackOrbit / Discord* — **Prize:** $18,500 cash across 25 teams ($2,000 1st) · **Format:** Online, 24h (29–30 Dec) · **Eligibility:** Global, solo or teams up to 4 (100 shortlisted teams pay $10/team) · **Deadline:** **27 Dec 2026, 5:29 AM IST** (confirmed on [Create With listing](https://createwith.com/event/hackorbit-2026-global-ai-hackathon-dec-2026)) · [Source post](https://x.com/nikkuuaa/status/2135349881074282963)
5. **Agentic Product Hackathon (Product Space)** · *Unstop* — **Prize:** ₹1,00,000 · **Format:** Online, 1 day (teams of 1–2) · **Eligibility:** UG/PG & other students · **Deadline:** **27 Dec 2026, 11:59 PM IST** (Unstop listing & timeline; note page body has stale "31st Oct" text) · [Event page](https://unstop.com/hackathons/agentic-product-hackathon-product-space-1867451)
6. **First Orbit – Build using Kepler (AiChargeLabs)** · *Unstop* — **Prize:** ₹20,000 / ₹10,000 cash + Kepler subs (up to ₹80,000 value) · **Format:** Online national, BYO AI model (teams of 1–4) · **Eligibility:** Open to students, solo builders & teams · **Deadline:** **29 Dec 2026, 11:59 PM IST** (Unstop listing) · [Event page](https://unstop.com/hackathons/first-orbit-build-using-kepler-ai-charge-labs-1856637)
7. **DataQuest 2027 (Megalith, IIT Kharagpur)** · *Unstop* — **Prize:** Worth ₹40,000 · **Format:** Online data science & AI (teams of 1–3) · **Eligibility:** Engineering students · **Deadline:** Registration **2 Jan 2027, 11:59 PM IST** (build ends 24 Jan 2027, 11:59 PM IST) · [Event page](https://unstop.com/hackathons/dataquest-2027-iit-kharagpur-1883713)
8. **India AI Fest 2027 | AI Hackathon (IAMAI)** · *Unstop* — **Prize:** Not listed · **Format:** Online rounds; 33 finalists in person in Bengaluru · **Eligibility:** Student teams, developers, startups & researchers (teams of 1–2) · **Deadline:** Registration **2 Jan 2027, 11:59 PM IST** · [Event page](https://unstop.com/hackathons/crp-india-ai-fest-2027-ai-hackathon-internet-and-mobile-association-of-india-1814354)
9. **Google – Agent Harness on Physical-Engineering's Last Exam** · *Kaggle* — **Prize:** $400,000 · **Format:** Online · **Eligibility:** Open Kaggle competition · **Deadline:** **6 Jan 2027, 5:29 AM IST** (confirmed on page) · [Competition page](https://www.kaggle.com/competitions/physical-engineerings-last-exam)
10. **BuildWithPrompts Hackathon (BuildX)** · *Unstop* — **Prize:** ₹30,000 pool + paid internships & AI credits · **Format:** Online, incl. Agentic AI track (teams of 1–4) · **Eligibility:** Students · **Deadline:** Registration **17 Jan 2027, 10:00 AM IST** · [Event page](https://unstop.com/hackathons/buildwithprompts-hackathon-buildx-1870113)

*Also on radar:* **Galuxium Nexus V3** (Unstop, ₹15,00,000, R1 due 28 Feb 2027, 7:37 PM IST — [link](https://unstop.com/hackathons/galuxium-nexus-v3-the-global-ai-autonomous-systems-venture-saas-championship-galuxium-1800395)), **Digital Twin Hackathon 2027** (LinkedIn, $900, R1 24 Jan 2027 — [LinkedIn post](https://www.linkedin.com/posts/americansocietyforengineers_digitaltwinhackathon2027-nexusbeings-australianinstituteofadvancedtechnologies-activity-7539708917988327424--7aT)), **Cloud9 Esports Coaching Hackathon** ($25,000 cash + GDC trips via [@devpost](https://x.com/devpost/status/2135772257020510538)), and **NYSE Wired Physical AI Hackathon** ([lablab.ai](https://lablab.ai/ai-hackathons/nyse-wired-physical-ai-hackathon), dates/prizes announced 10 Jan). Note: **Night Shift Hackathon** closed last night (11:59 PM IST) with 5,000+ builders.

#### Notable Winners
- **Microsoft Global Agent-a-thon (Dec 2026):** Explorer winners included *Pharm_bridge* (bilingual pharmacy medicine cards) and *Agent Proof* (security/policy checker for Copilot agents); Maker winners included *CIACC* (critical-infrastructure incident command center) and *Convoy* (aid-logistics agent); Architect winner was *StreetSmart* (8 agents + 18 NYC datasets for business-location scoring) ([LinkedIn](https://www.linkedin.com/pulse/announcing-winners-december-2026-microsoft-global-narelle-stefanac-72wmc)).
- **Scripps Research AIxScience Hackathon:** 1st went to *Brain Federation* (personal AI agents bridging two researchers' knowledge bases), 2nd to *Colony* (lab colony/genotype tracker), and 3rd to *DynamicCraft-Harness* (agentic antibody design + simulation loop) ([Scripps Research on X](https://x.com/scrippsresearch/status/2135800441539907727)).
- **AI Alignment Hackathon Brazil:** 1st *Plato's Cave: A Universal Monitoring Hub* (Emma Krentz, Emma Rafkin, Tom Taylor), 2nd *GlassSpike* (Peter Klipfel), and 3rd *Leveraging Shared Representations of Alignment Traits Against EM* ([AIAF on X](https://x.com/AIAF_org/status/2135844668873244820)).
- **Canada–India AI Hackathon:** University of Waterloo's winning team built *Surakṣā*, which predicts hypoglycemia risk in diabetic in-patients and surfaces alerts in a clinician dashboard ([UWaterloo News](https://uwaterloo.ca/news/waterloo-students-shine-ai-hackathon)).
- **Quest4Earth Hackathon 2026 (India):** 4,000+ team registrations across 17 states; 1st went to *TN Minds* (sponsored trip to Villars Institute symposium in Switzerland), 2nd *KPR Queens*, 3rd *Team Winner* (Jharkhand) ([ET Education](https://education.economictimes.indiatimes.com/news/industry/quest4earth-hackathon-2026-tamil-nadu-school-team-wins-first-prize-jharkhand-on-third/136976077)).

---

### Student Perks and Credits

- **MATS Summer 2027 AI Safety Fellowship (applications open):** Pays a **$6,400/month stipend** + free housing, travel & J-1 visa support, and **up to $16,000/month in compute and research funding** for June 1 – August 20, 2027 in Berkeley, London, or a DC pilot office (220 fellows across 6 tracks, including Biosecurity) ([Apply](https://www.matsprogram.org/apply) · spotted via [@anurag_629](https://x.com/anurag_629/status/2135765122224193711)).
- *No brand-new free API or GPU credit drops surfaced in the 24-hour window beyond programs already logged.*

---

### Grok Bots

- **Multi-bot personal stack blueprint:** [@aiedge_](https://x.com/aiedge_/status/2135933230054604879) shared a setup pairing a *Chief of Staff* bot (coordinates the bot team and escalates only real decisions) with an *Executive Assistant* bot (triages inbox/DMs, books meetings, preps calls).
- **Evidence-checking agent in a real dispute:** [@YSenqiao](https://x.com/YSenqiao/status/2135939642448896020) argued personal agents matter most when they verify evidence and act, sharing how their agent was stress-tested during a real dispute at NeurIPS Australia.
- **Quota & hype reality checks:** [@Vikramaditya_V1](https://x.com/Vikramaditya_V1/status/2135938734063558995) noted burning 47% of their doubled weekly Grok Bot quota in one day during initial setup, while [@hereFelixK](https://x.com/hereFelixK/status/2135940146260303968) pushed back on "100% Grok Bot-run site made $1,800/mo" claims as marketing hype.

---

### Build Idea of the Day

Enter the **[Agentic Product Hackathon (Product Space)](https://unstop.com/hackathons/agentic-product-hackathon-product-space-1867451)** (₹1,00,000 prize, closes 27 Dec 11:59 PM IST) or **[HackOrbit 2026](https://createwith.com/event/hackorbit-2026-global-ai-hackathon-dec-2026)** ($18,500 cash) with **SchemaShield**, a lightweight open-source reliability proxy for multi-agent products. Wrap your LLM calls with **[MLflow](https://github.com/mlflow/mlflow)** tracing and automatic JSON-schema verification + fallback routing—directly solving today's Claude 5.6 `schema_enforcement_failed` billing and false-refusal headaches—and pair it with a local **[Inferrax](https://github.com/erfanzar/inferrex)** fallback endpoint for zero-cost offline testing. Add a live observability dashboard inspired by **[HN Lab Sentiment Tracker](https://www.adriankrebs.ch/hn-lab-sentiment/)** that shows failure rates, refusal spikes, and token waste per model so judges can see real cost savings in one screen.

---

### What the Field Is Arguing About

- **Agent skill supply-chain security & license wars:** [@anurag_629](https://x.com/anurag_629/status/2135707996336607367) flagged a JFrog report finding 5,050 malicious agent skills—including a lookalike that hit #1 on Vercel's directory on 21 Dec—while another maintainer relicensed `fastapi-cache`, `fastapi-limiter`, and `asyncmy` (~4M monthly PyPI downloads) from Apache 2.0 to "MIT + NO CLAUDE" ([X post](https://x.com/anurag_629/status/2135632246434627728)).
- **Are labs quietly nerfing models and over-refusing?** A 478-point [Tell HN thread](https://news.ycombinator.com/item?id=51027707) accused OpenAI of degrading models even with Daybreak, running right alongside mathematicians complaining that Claude 5.6's cryptanalysis filters broke ordinary math.
- **Software singularity vs. human oversight:** Boris Cherny's essay ["We are entering the software singularity"](https://borischerny.com/ai/2026/12/21/software-singularity.html) (471 pts, 715 comments on [HN](https://news.ycombinator.com/item?id=50999769)) collided with METR's warning that Anthropic engineers already struggle to audit their own agent fleet.

---

### Worth Reading in Full

1. **[Symbolic Software — Making sense of Anthropic's crypto dump](https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/):** Sharp technical critique of 222 Claude-written cryptography notes, explaining why machine-checked Lean proofs still don't guarantee real-world security.
2. **[Beating optimized CUDA with ordinary Rust](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/):** High-signal GPU engineering breakdown (317 pts on [HN](https://news.ycombinator.com/item?id=51025260)) showing how portable Rust kernels can match or beat hand-tuned CUDA.
3. **[Latent Space — OpenAI's VB Srivastav on Persistent Mode, Skydive & Dots](https://latent.space/p/openai-agentic-modes/):** Deep dive into how OpenAI is designing long-running, stateful agentic UX modes.
4. **[States Before Pixels (HF Paper 2612.35523)](https://huggingface.co/papers/2612.35523):** Spotted via [@_akhaliq](https://x.com/_akhaliq/status/2135803702569009178), exploring large-scale text-to-video generation in representation space before decoding to pixels.
5. **[WorkX: A Privacy-first and Cost-efficient AI Assistant (HF Paper 2612.36899)](https://huggingface.co/papers/2612.36899):** Top HF Daily Paper for 23 Dec (97 upvotes), detailing practical architecture choices for low-cost, privacy-preserving local/hybrid assistants.

---

### Quiet Accounts & Sources I Couldn't Open

- **Quiet X accounts (no new original posts in window):** `@AIatMeta`, `@huggingface`, `@karpathy`.
- **Could not open / restricted:** VentureBeat (429 rate-limit), Ars Technica article bodies (405), x.ai/news (403), news.microsoft.com RSS (403), Reddit r/LocalLLaMA & r/MachineLearning (403), Product Hunt direct product pages (403; launches verified via hunted.space), DoraHacks API (405 human verification), Google News RSS (503), Times of India Techfest article (fetch failed).

## Archive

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
