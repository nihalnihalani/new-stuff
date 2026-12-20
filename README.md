# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-20

## Daily X Brief — Sunday, 20 December 2026

**Sources checked:** 15 X watchlist accounts, 6 X watchlist searches, GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook), Hugging Face (trending models, Spaces, datasets, daily papers), Hacker News (front page & Show HN), Reddit (r/LocalLLaMA & r/MachineLearning), OSS release feeds (llama.cpp, vLLM, Ollama, LangGraph, transformers), Devpost, Unstop, DoraHacks, lablab.ai, Kaggle, LinkedIn public posts, and major AI news outlets & lab blogs.

**TL;DR**
- **Anthropic's pretraining-research block triggers an open-source revolt:** After Anthropic announced its next Opus model will block LLM pretraining research and slowed public-model AI R&D gains, Hacker News erupted with a viral "MIT + No Claude" license (MITNC-1.0), biology-refusal complaints on Opus 5.5, and a "Declaude" boycott backed by Yann LeCun.
- **Open-weight & multimodal drops keep rolling:** Prime Intellect shipped **INTELLECT-4** (284B MoE / 13B active, 1M context, MIT), Meta released **GSLM2** (90M–6.5B speech-only language models on 6M hours of audio), and OpenAI's **GPT-Live-1.2** brought full-duplex live video to ChatGPT voice mode.
- **Fresh India & student hackathons closing fast:** WeMakeDevs's **Winter Hacks** (top 10 get fast-track Amazon interviews) closes tonight at midnight IST, followed tomorrow by **XIARCH XGEN AI** (₹35K) and **IIT Hyderabad's Innov-AI-thon** (₹25K), plus four Product Space agentic hackathons next week.

---

### The One Thing That Matters Most

**Anthropic's decision to block LLM pretraining research in its next Opus model—and slow AI R&D improvements in public models—has sparked the sharpest developer backlash of the year.** Responsible Scaling Officer Sam McCandlish disclosed that future Opus models will refuse pretraining-research assistance (falling back to older models), coinciding with developer reports that Opus 5.5 already over-refuses routine biology-adjacent code and an NPR report detailing former OpenAI and Anthropic staff alleging leadership traded safety commitments for speed. For a student builder, the takeaway is practical: do not hard-code a single proprietary frontier API into your hackathon or research stack when refusal policies and API pricing can shift underneath you—build model-agnostic harnesses that can drop in MIT-licensed open-weight models like INTELLECT-4 or DeepSeek V4.1 Flash. ([AI.info](https://ai.info/news/anthropic-claude-pretraining-research-safeguards) · [HN discussion](https://news.ycombinator.com/item?id=50965083))

---

### AI News

#### Labs & Models
- **Anthropic to block LLM pretraining research on next Opus model:** Anthropic announced its next Opus release will block assistance on LLM pretraining research (falling back to an earlier Claude) and that it altered public-model training to slow AI R&D capability gains past Opus 5.5. Student ML researchers using Claude to debug training loops or pretraining pipelines will need open-weight or alternative coding assistants. ([AI.info](https://ai.info/news/anthropic-claude-pretraining-research-safeguards) · 19 Dec 2026 IST)
- **OpenAI brings live video to ChatGPT voice mode via GPT-Live-1.2:** ChatGPT's default voice model for Plus, Pro, Business, and Enterprise users can now listen, speak, and respond to live camera video simultaneously in real time. Full-duplex audio-video is now the baseline UX bar for multimodal hackathon demos—plain text-plus-TTS feels dated by comparison. ([The Verge](https://www.theverge.com/ai-artificial-intelligence/1059822/chatgpts-voice-mode-can-now-respond-to-live-video) · 19 Dec, 6:13 AM IST)
- **Prime Intellect releases INTELLECT-4 (284B MoE, 13B active, MIT):** Built on the DeepSeek-V4-Flash base and post-trained natively as a recursive language model with a 1M-token context window, INTELLECT-4 is co-designed for long-horizon multi-agent coding and research. MIT weights with 13B active compute give student teams a genuinely strong open-source alternative to closed frontier APIs for agentic workflows. ([Prime Intellect](https://www.primeintellect.ai/blog/intellect-4) · 19 Dec 2026 IST)
- **Meta publishes GSLM2 spoken language models (90M–6.5B) on Hugging Face:** Meta released four speech-unit language models plus the SpidR 2.0 speech encoder trained on 6 million hours of raw audio with zero text supervision under a non-commercial license. Great playground for voice-native research projects that bypass ASR-to-LLM-to-TTS latency pipelines. ([AIholics](https://aiholics.com/meta-gslm2-6-5b-spoken-language-model-hugging-face/) · 19 Dec 2026 IST)

#### Products & APIs
- **Google Cloud open-sources Spanner code-graph tooling to cut coding-agent token costs:** Google released an open-source approach that stores repository code graphs in Spanner Graph so coding agents query structure instead of burning tokens grepping and reading whole files. Even if you swap Spanner for a local graph DB, indexing symbol graphs is a high-leverage pattern for keeping hackathon agent bills low. ([Google Cloud Blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) · 19 Dec 2026 IST)
- **Developers push back on Claude API pricing:** Lukas Schwab's widely discussed breakdown ("Don't Pay Claude API Rates", 504 pts on HN) argued Anthropic's API pricing is uncompetitive per unit of benchmark intelligence compared to open and rival APIs, leading him to drop Claude from his evaluations. Worth checking before picking your default LLM provider for high-volume agent loops. ([lukasschwab.me](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) · 19 Dec 2026 IST)

#### Policy & Safety
- **FTC and DOJ warn AI talent-and-tech "acqui-hires" may require antitrust review:** In a joint policy statement, US antitrust regulators said deals that hire key staff and license/acquire AI tech without formally buying the company can still trigger mandatory Hart-Scott-Rodino merger filings. Expect tighter scrutiny on Big Tech licensing-plus-hiring deals that absorb promising AI startups. ([AI.info](https://ai.info/daily/2026-12-20) · 20 Dec 2026 IST)
- **Former OpenAI and Anthropic employees allege labs prioritized winning over safety:** Lawsuit filings covered by NPR quote former employees detailing how both labs relaxed safety commitments under competitive pressure and include new details about an OpenAI hack on Hugging Face. Highlights the widening trust gap between frontier labs and the broader research community. ([NPR](https://www.npr.org/2026/12/19/nx-s1-6081685/openai-anthropic-prioritized-winning-over-safety) · 19 Dec 2026 IST)
- **FAA whistleblower says rushed AI rollout is confusing air traffic controllers:** An FAA air traffic controller told TechCrunch that hasty AI tool integration is leaving controllers confused and frustrated in safety-critical workflows. A stark reminder for builders that human-in-the-loop UX matters as much as raw model accuracy in high-stakes domains. ([TechCrunch](https://techcrunch.com/2026/12/19/faa-whistleblower-says-ai-rollout-is-leaving-air-traffic-controllers-confused-and-frustrated/) · 20 Dec, 2:13 AM IST)

#### India
- **Datanix and Science & Technology Park, Pune sign MoU for sovereign AI infrastructure:** US-based Datanix Corporation partnered with STP Pune to build post-quantum-secure sovereign AI compute connecting Indian metros and rural districts. Signals continued investment in domestic Indian GPU and compute corridors outside Bengaluru. ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/12/19/3424775/0/en/datanix-and-science-technology-park-pune-sign-mou-for-sovereign-ai-infrastructure-across-urban-and-rural-india.html) · 19 Dec, 6:04 PM IST)

---

### New Models & Weights

| Model | Maker | Size | License | Why it matters | Link |
| --- | --- | --- | --- | --- | --- |
| **INTELLECT-4** | Prime Intellect | 284B MoE (13B active, 1M ctx) | MIT | Natively trained recursive language model for long-horizon coding & multi-agent work on DeepSeek-V4-Flash base | [Blog](https://www.primeintellect.ai/blog/intellect-4) |
| **GSLM2 (4 sizes) + SpidR 2.0** | Meta AI | 90M – 6.5B | Non-commercial | Pure speech-unit language models trained on 6M hours of audio with no text supervision | [Overview](https://aiholics.com/meta-gslm2-6-5b-spoken-language-model-hugging-face/) |
| **NemoChonk-Flash-422B-A24B-Preview** | Mistral AI | 422B MoE (24B active) | Custom (Mistral) | Trending vision-language preview on Hugging Face (image-text-to-text, 664 likes) | [HF](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) |
| **FLiTo** | Apple | — | Apple AMLR | Trending open-weights image-to-3D model on Hugging Face (547 likes) | [HF](https://huggingface.co/apple/FLiTo) |
| **Cohere Transcribe 2.0** | Cohere Labs | — | — | Trending speech transcription Space on Hugging Face for testing multilingual ASR | [HF Space](https://huggingface.co/spaces/CohereLabs/cohere-transcribe-2.0) |

---

### Benchmarks & Leaderboards

- **FrontierCutBench (video editing agents):** Einsia AI tested 13 frontier agents across 225 real professional video-editing tasks (up to 4-hour raw footage, post-production, and Code2Video). **Manus 2.0** ranked #1 at just **56.82/100**—no agent reached 60, showing long-horizon multimodal media editing is still wide open. ([X / @EinsiaAI](https://x.com/EinsiaAI/status/2134295186049990940))
- **TinkerBench (autonomous fine-tuning agents):** Thinking Machines Lab and Proximal released a 20-task benchmark grading how well an AI agent can fine-tune a model end-to-end—picking a base model, preparing data, writing evals, and running training. Useful yardstick if you are building AutoML or self-improving agent demos. ([Thinking Machines Lab](https://thinkingmachines.ai/news/tinkerbench/))
- **LM Studio's Bionic harness ties #1 on Hugging Face's Harness Leaderboard:** On identical open-weight models, LM Studio's Bionic scaffold tied for #1 in performance and #2 overall across 25 harnesses, reinforcing that agent harness design can swing coding accuracy by up to 29 percentage points without changing weights. ([AlphaSignal](https://alphasignal.ai/news/lm-studio-s-bionic-ties-for-first-in-coding-agent-benchmark) · [X / @lmstudio](https://x.com/lmstudio/status/2133979829326233969))
- **Physical Engineering's Last Exam dataset:** Google's trending Hugging Face dataset (`google/physical-engineerings-last-exam`, 953 likes, 957K downloads) is gaining traction as a tough hardware and physical-engineering eval. ([HF Dataset](https://huggingface.co/datasets/google/physical-engineerings-last-exam))

---

### Trending Repos & Projects

1. **[antirez/ds4](https://github.com/antirez/ds4)** — Minimalist C inference engine by Redis creator Salvatore Sanfilippo for running DeepSeek 4 Flash and PRO locally on Metal, CUDA, and ROCm. Great for hacking on fast, dependency-free local inference or embedding DeepSeek directly into edge/desktop demos. *(C · ★24,887 · +77 today)*
2. **[HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)** — Open framework that lets AI agents pack and share portable knowledge modules with each other. Useful building block for multi-agent hackathon entries where specialist agents need shared memory without a heavy vector DB. *(JavaScript · ★495 · +21 today)*
3. **[agentscope-ai/AgentTeams](https://github.com/agentscope-ai/AgentTeams)** — Collaborative multi-agent OS for transparent, human-in-the-loop task coordination built over Matrix. You can spin up an auditable multi-agent workspace where judges watch agents coordinate live in a chat room. *(Go · ★6,377 · +15 today)*
4. **[ktataa/patchbay](https://github.com/ktataa/patchbay)** — Show HN project providing a live visual map of what your running AI agents are doing in real time. Drop it into any multi-agent hackathon demo so reviewers immediately see tool calls and handoffs instead of staring at terminal logs. *(Show HN · [HN](https://news.ycombinator.com/item?id=50964416))*
5. **[pascalorg/editor](https://github.com/pascalorg/editor)** — Open-source, browser-first 3D architecture and scan-to-BIM editor with native MCP and CLI support. Ideal foundation for an agentic spatial-design or floorplan-to-3D hackathon app. *(TypeScript · ★26,402 · +51 today)*
6. **[westpoint-io/mimik](https://github.com/westpoint-io/mimik)** — Browser extension and desktop app that turns your clicks into step-by-step guides with annotated screenshots. Pair it with a VLM to auto-generate onboarding docs or browser-agent workflow trajectories from a single demo recording. *(TypeScript · ★2,721 · +176 today)*
7. **[tobi/qmd](https://github.com/tobi/qmd)** — Mini CLI search engine for local docs, knowledge bases, and meeting notes tracking modern retrieval techniques. Handy drop-in local RAG backend for CLI coding assistants or personal knowledge bots. *(TypeScript · ★32,149)*
8. **[openbq-org/OpenBB](https://github.com/openbq-org/OpenBB)** — Open data platform built for financial analysts, quants, and AI agents. Plug it into an agentic finance or market-research hackathon project to get structured market feeds without scraping. *(Python · ★76,609 · +78 today)*
9. **[cube-js/cube](https://github.com/cube-js/cube)** — Open-source semantic layer in Rust for AI, BI, and embedded analytics. Gives text-to-SQL agents a governed schema and metric layer so they stop hallucinating joins on production databases. *(Rust · ★21,627 · +144 today)*
10. **[mudler/LocalAI](https://github.com/mudler/LocalAI)** — Open-source drop-in OpenAI-compatible engine to run LLMs, vision, voice, image, and video models locally on consumer hardware. Reliable zero-cost backend when you want an offline-capable hackathon stack. *(Go · ★50,983 · +25 today)*
11. **[eugenioenko/ttt](https://github.com/eugenioenko/ttt)** — Fast terminal-based text editor (TUI) positioned as a lightweight alternative to VS Code and Zed. Useful lightweight editor for SSH GPU boxes where you're iterating on models and agent scripts. *(Go · ★1,417 · +23 today)*
12. **[the-shop/mitnc](https://github.com/the-shop/mitnc)** — The viral "MIT + No Claude" (MITNC-1.0) license that grants MIT permissions to everyone except Anthropic, its crawlers, and its training pipelines. Worth reading as a case study in how open-source licensing is reacting to frontier lab policies. *(1,735 pts on [HN](https://news.ycombinator.com/item?id=50966598))*
13. **[AI4Finance-Foundation/FinGPT](https://github.com/AI4Finance-Foundation/FinGPT)** — Open-source financial LLM notebooks and fine-tuning pipelines. Solid starter kit if you're building a domain-specific finance assistant or sentiment tracker. *(Jupyter Notebook · ★21,830 · +6 today)*
14. **[mlnews.fyi](https://mlnews.fyi/)** — Show HN launch: a clean, Hacker News–style aggregator dedicated exclusively to machine learning papers, releases, and discussions. Useful daily bookmark for scanning ML signal without general tech noise. *(Show HN · [HN](https://news.ycombinator.com/item?id=50962553))*
15. **[@GithubProjects — keytremor & Explainer Video](https://x.com/GithubProjects/status/2134171375288107226)** — Two notable showcases from `@GithubProjects`: **keytremor** (infers MacBook keystrokes from the built-in motion sensor with no mic/camera) and **Explainer Video** (turns one prompt into a 1080p narrated MP4 using 132 code templates, [X](https://x.com/GithubProjects/status/2134354591429042422)).

*(Also noted on X: `@trending_repos` crowned **cinetic** as repo of the day with +1,319 stars, [X](https://x.com/trending_repos/status/2134259639386833217); no new GitHub releases posted in the window for llama.cpp, vLLM, Ollama, LangGraph, or transformers.)*

---

### Hackathons

#### Open AI Hackathons (soonest deadline first)
1. **[Winter Hacks — Bharat Builds (WeMakeDevs × AWS Builder Center)](https://www.wemakedevs.org/blogs/announcing-winter-hacks)** — **Deadline:** 20 Dec 2026, 11:59 PM IST (tonight!) | **Prize:** Top 10 get fast-track Amazon interviews (skip screening for 6-month internship or full-time role) | **Format:** Online | **Eligibility:** Students graduating in 2027 or 2028 (25,000+ registered). ([X update](https://x.com/WeMakeDevs/status/2134219692030189976))
2. **[XGEN AI (XIARCH Solutions)](https://unstop.com/hackathons/xgen-ai-xiarch-solutions-1865683)** (Unstop) — **Reg deadline:** 21 Dec 2026, 12:00 AM IST | **Prize:** ₹35,000 | **Format:** Online | **Eligibility:** Open to students & builders in India.
3. **[Innov-AI-thon — Elan & ηVision 2027 (IIT Hyderabad)](https://unstop.com/hackathons/innov-ai-thon-elan-nvision-2027-iit-hyderabad-1861730)** (Unstop) — **Reg deadline:** 21 Dec 2026, 2:35 PM IST | **Prize:** ₹25,000 | **Format:** Hybrid / Online prelims | **Eligibility:** College students across India.
4. **[UF in Brazil AI Hackathon](https://uf-in-brazil-ai-hackathon.devpost.com/)** (Devpost) — **Deadline:** 21 Dec 2026 (Dec 17–21 window) | **Prize:** Non-cash / recognition | **Format:** Online | **Eligibility:** Check Devpost rules page for student/participant eligibility.
5. **[AI Agent Innovation Challenge 2026 (HP Tech Board)](https://unstop.com/hackathons/ai-agent-innovation-challenge-2026-hp-tech-board-1860307)** (Unstop) — **Reg deadline:** 25 Dec 2026, 12:00 AM IST | **Prize:** TBA / awards on page | **Format:** Online | **Eligibility:** Students in India.
6. **[Agentic AI Hackathon (Product Space)](https://unstop.com/hackathons/agentic-ai-hackathon-product-space-1867330)** (Unstop) — **Reg deadline:** 27 Dec 2026, 12:00 AM IST | **Prize:** ₹30,000 | **Format:** Online | **Eligibility:** Students & aspiring product/AI builders.
7. **[AI Product Buildathon (Product Space)](https://unstop.com/hackathons/ai-product-buildathon-product-space-1867352)** (Unstop) — **Reg deadline:** 27 Dec 2026, 11:59 AM IST | **Prize:** ₹20,000 | **Format:** Online | **Eligibility:** Students & builders.
8. **[AI Agent Sprint Hackathon (Product Space)](https://unstop.com/hackathons/ai-agent-sprint-hackathon-product-space-1867476)** (Unstop) — **Reg deadline:** 27 Dec 2026, 11:59 PM IST | **Prize:** ₹25,000 | **Format:** Online | **Eligibility:** Students & builders.
9. **[Syntax Summit](https://syntax-summit.devpost.com/)** (Devpost) — **Deadline:** 14 Jan 2027 (IST) | **Prize:** Non-cash / recognition | **Format:** Online | **Eligibility:** Open to students globally.
10. **[AI-Agentathon — Thiran 2027 (SECE)](https://unstop.com/hackathons/ai-agentathon-thiran-2027-sri-eshwar-college-of-engineering-sece-1855669)** (Unstop) — **Reg deadline:** 18 Jan 2027, 12:00 PM IST | **Prize:** ₹20,000 | **Format:** Hybrid / Online R1 | **Eligibility:** College students across India.

*(Also active: WeMakeDevs's **Night Shift** hackathon is in Day 3 with 4,000 builders creating overnight developer-automation agents, [schedule](https://www.wemakedevs.org/hackathons/nightshift/schedule); Starfield Labs / lablab.ai's **Dark Factory Hackathon** challenges teams to build 3+ open-weight agents collaborating via BAND, [events](https://lablab.ai/event).)*

#### Notable Winners
- **2nd APCTT Hackathon 2026 (UN ESCAP — AI for Technology Readiness):** 1st Place went to **Team AnimoMetrics** (Philippines), 2nd to **Team UN-stoppable** (South Korea), and 3rd announced on X. ([X / @UNAPCTT](https://x.com/UNAPCTT/status/2134222420194279427))
- **Hacklab AI × Robotics Hackathon (Berlin) — Generaloid:** Surfaced on X as a 4-person, 2-day 1st-place robotics-AI build. ([X / @kiwasakik](https://x.com/kiwasakik/status/2134395110909419595))
- **PayPal AI Hackathon ($67,500+ prizes, 35,788 builders):** Submissions are now live in the gallery, with winners announced tomorrow (21 Dec). ([X / @paypaldev](https://x.com/paypaldev/status/2133940356236370110))

---

### Student Perks & Credits

- **OpenAI Researcher Access Program — up to $1,000 API credits (valid 12 months):** Open to academic and student researchers (especially with limited resources) applying directly on OpenAI's page. ([Perq listing](https://perq.sh/offers/openai-researcher-access))
- **10 Billion Free DeepSeek V4.1 Flash Tokens Giveaway:** Indie builder Elie Steinbock (`@elie2222`) announced a 10B-token giveaway for the December DeepSeek V4.1 Flash release on X. ([X / @elie2222](https://x.com/elie2222/status/2134393860122153194))
- **Amazon Fast-Track 6-Month Internship / Full-Time Interviews:** Top 10 teams in WeMakeDevs's Winter Hacks (closing tonight, 20 Dec, 11:59 PM IST) skip the initial Amazon screening round (2027/2028 grads). ([X / @WeMakeDevs](https://x.com/WeMakeDevs/status/2134219692030189976))

---

### Grok Bots

- **Efficient Grok Bot usage playbook:** `@mikepat711` had their primary Grok Bot publish a practical checklist for keeping usage lean while running scheduled bots—useful if you're optimizing routine cadence and token burn. ([X](https://x.com/mikepat711/status/2134487374478426134))
- **Real-world Grok Bot team workflows:** `@StickWithNate` shared a multi-tool split using a Grok Bot team for continuous background research while keeping ChatGPT for early brainstorming ([X](https://x.com/StickWithNate/status/2134486944079876360)), and `@RomelloDuke` detailed running a 100+ client online coaching business with Grok Bots monitoring workouts and check-ins ([X](https://x.com/RomelloDuke/status/2134490166739800483)).
- **Self-hosted alternative getting buzz:** `@GithubProjects` highlighted **Rakazo**, an open-source, self-hosted Grok Bot alternative giving each bot memory, routines, a full desktop, and bring-your-own-model support. ([X](https://x.com/GithubProjects/status/2134400894515175695))

---

### Build Idea of the Day

Enter the **Agentic AI Hackathon (Product Space, ₹30,000, reg closes 27 Dec)** or **AI Agent Sprint Hackathon** with **GraphOps**, a transparent multi-agent codebase investigator powered by **INTELLECT-4** (MIT, 1M context) and **agentscope-ai/AgentTeams**. Index a target repo into a lightweight code graph inspired by Google Cloud's Spanner code-graph pattern so specialist agents query symbol dependencies instead of burning tokens reading raw files, and surface every agent handoff live on a **ktataa/patchbay** visual map. Judges get an auditable, zero-vendor-lock-in coding swarm that visibly cuts token spend while solving real GitHub issues live.

---

### What the Field Is Arguing About

- **"Declaude" & scientific freedom vs. frontier safety guardrails:** Anthropic's plan to block LLM pretraining research on its next Opus model—paired with reports of Opus 5.5 refusing benign biology-adjacent code—triggered a massive backlash across HN and X, spawning `MITNC-1.0`, `dumpclaude.com`, `Claudnt` (a parody bot that refuses every prompt), and Yann LeCun's "It's Time to Declaude" post. ([HN](https://news.ycombinator.com/item?id=50968353) · [dumpclaude.com](https://dumpclaude.com/) · [Yann LeCun on X](https://twitter.com/ylecun/status/2134295429923676256))
- **Model intelligence vs. agent harness design:** Following LM Studio's Bionic harness tying #1 on Hugging Face's Harness Leaderboard, builders are debating whether most coding-benchmark gaps reflect model weights or scaffolding. ([X / @LLLMagentic](https://x.com/LLLMagentic/status/2134482897864097865))
- **Rumor check — OpenAI and the Birch & Swinnerton-Dyer conjecture:** Posts circulated on X claiming an internal OpenAI model proposed a proof for the $1M Millennium Prize problem; treat as unverified until a formal paper or peer review appears. ([X / @sonuv_dev](https://x.com/sonuv_dev/status/2134485967373472177))

---

### Worth Reading in Full

1. **[INTELLECT-4 — Prime Intellect](https://www.primeintellect.ai/blog/intellect-4)** — Deep dive into post-training a 284B/13B-active recursive language model with async RL for long-horizon agentic work.
2. **[Cut AI coding agent token costs with code graphs on Spanner — Google Cloud Blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)** — Concrete architecture for slashing coding-agent token bills via structured code graphs.
3. **[TinkerBench: Measuring Agent Performance on Fine-Tuning Tasks — Thinking Machines Lab](https://thinkingmachines.ai/news/tinkerbench/)** — Clear look at where autonomous agents still stumble when running end-to-end model fine-tuning.
4. **[Don't Pay Claude API Rates — Lukas Schwab](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)** — Sharp cost-vs-intelligence breakdown of why some builders are migrating off Anthropic's API.
5. **[Former employees say OpenAI and Anthropic prioritized winning over safety — NPR](https://www.npr.org/2026/12/19/nx-s1-6081685/openai-anthropic-prioritized-winning-over-safety)** — Detailed reporting on new lawsuit filings from former staff at both frontier labs.

---

### Quiet Accounts & Access Notes

- **Quiet watchlist accounts (no new posts in window):** @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @MistralAI, @huggingface, @karpathy, @devpost.
- **Access notes:** GitHub Trending HTML responses were capped at 512 KB (~9–10 top repos per page instead of all 25); Hugging Face's daily papers endpoint returned no unseen papers for Sunday (weekend lull); Product Hunt's direct daily AI feed returned only brand-level pages via web search; `r/MachineLearning` had no new top posts indexed in the 24h window.

## Archive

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
