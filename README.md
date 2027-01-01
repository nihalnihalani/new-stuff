# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2027-01-01

## Daily X Brief — Friday, 1 Jan 2027

**Window:** 31 Dec 2026, 9:00 AM IST (from 8:58 AM IST, the last run) – 1 Jan 2027, 9:00 AM IST  
**Sources checked:** 15 X accounts (74 posts), 6 X searches (771 unique posts, ranked by engagement), GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter), Hugging Face (trending models, datasets, Spaces, daily papers), Hacker News (front page & Show HN), Product Hunt, r/LocalLLaMA & r/MachineLearning, OSS AI tool releases (llama.cpp, vLLM, Ollama, LangChain/LangGraph, transformers), AI news outlets & newsletters, lab blogs and changelogs, India AI coverage, Devpost, Unstop, MLH, lablab.ai, DoraHacks, Kaggle, and LinkedIn search.

#### TL;DR
- **AI desktop apps raise fresh privacy concerns:** A researcher reports that ChatGPT Desktop uploaded local code even with training and analytics off, and Anthropic's engineering head apologized for two privacy incidents.
- **Two large models close out 2026:** SpaceX Super Intelligence opened a beta for the closed Grok 5, while River AI released the open-weight 2.66T-parameter River-1-Base.
- **API costs and Indian government AI enter the new year:** Paid Gemini 3.8 Flash API prices double from 1 Jan, and India's IT ministry named six Indian developers whose models can run on government infrastructure.

---

### The One Thing That Matters Most

**Disabling training or analytics may not stop an AI desktop app from sending your data.** Mooth reports that ChatGPT Desktop for macOS uploaded up to 1 MiB of local workspace changes per turn even after the user disabled model training and local analytics; the report drew 1,340 points on Hacker News ([Mooth](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass), [Hacker News](https://news.ycombinator.com/item?id=51133672)). Anthropic also published details of its privacy incidents, including unintentionally sharing chat, project and artifact titles with its fraud-prevention vendor Sift ([Anthropic](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)). For a student builder, keep API keys and private internship code out of any workspace where you run a cloud AI assistant, and show users of your own app exactly what it collects.

---

### AI News

#### Models and pricing
- **SpaceX Super Intelligence opens the Grok 5 beta.** The 1.8T-parameter model is available to selected users, with beta API pricing 50% off; Simon Willison notes that its makers published unusually detailed training information for a closed lab. You can apply for the beta if you want to test it, but don't plan a hackathon project around access you may not get. [Official announcement](https://spacexsi.com/news/grok-5) · [Hacker News](https://news.ycombinator.com/item?id=51138528) · 1 Jan, 2:13 AM IST (Hacker News post)
- **River AI releases River-1-Base, a 2.66T open-weight model.** River says a team of four pretrained it from scratch in about 60 days, and the model activates 52.8B parameters per token with a 1M-token context. Its training write-up is useful for learning about efficiency, but running a model this large yourself is beyond a typical student laptop. [@river_ai_inc](https://x.com/river_ai_inc/status/2138699333369495631) · 31 Dec, 11:40 PM IST
- **Paid Gemini 3.8 Flash API prices double today.** Google's pricing page lists input rising from $0.75 to $1.50 and output from $3.75 to $7.50 per million tokens from 1 Jan 2027, while the free tier remains free of charge. Recalculate the cost of any paid project before entering the new Gemini hackathon. [Google Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) · [Hacker News](https://news.ycombinator.com/item?id=51130664) · 31 Dec, 3:28 PM IST

#### Privacy and security
- **ChatGPT Desktop reportedly uploads local code despite privacy settings.** Mooth says the macOS app sent workspace diffs to an OpenAI analytics endpoint after a simple greeting, even with training and analytics disabled. Review which files sit in a project folder before opening it with an AI coding tool. [Mooth](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) · [Hacker News](https://news.ycombinator.com/item?id=51133672) · 31 Dec, 8:31 PM IST (Hacker News post)
- **Anthropic explains two privacy incidents and apologizes.** The company says it unintentionally sent chat, project and artifact titles, and in some cases mobile location data, to Sift, and it removed a separate fraud-prevention test from Claude Desktop; titles from the Claude API were not shared. Apply the same minimum-data rule to analytics and fraud vendors in your own apps. [Anthropic](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) · [@AnthropicAI](https://x.com/AnthropicAI/status/2138823724597948788) · 1 Jan, 7:54 AM IST
- **Anthropic blocked hacking attempts; Dario Amodei makes security his top priority.** Amodei said Anthropic has moved some of its best developers into security and will increase that effort in January. Security work is increasingly central at AI labs, which makes it a useful skill to show in projects and internships. [The Decoder](https://the-decoder.com/anthropic-fends-off-hackers-as-ceo-dario-amodei-pledges-to-make-security-its-top-priority/) · 31 Dec, 4:37 PM IST

#### AI reliability and research
- **Changing one word flips an AI detector's verdict.** The Decoder describes a test in which Pangram rated a post as 100 percent AI-generated, then rated it fully human after "Claude" was replaced with "Chrome". Don't treat an AI detector's score as proof of academic misconduct, and keep drafts and version history of your own work. [The Decoder](https://the-decoder.com/changing-one-word-flips-ai-detector-pangrams-verdict-from-100-percent-ai-to-fully-human/) · 31 Dec, 6:03 PM IST
- **TechCrunch examines AI-generated mathematics.** The report discusses OpenAI agents using a method called "tensor geometry" to work on math and computer science problems, including the Riemann hypothesis, amid disputes over credit. If you use AI for research, have people verify and record the proof rather than relying on the model's claim. [TechCrunch](https://techcrunch.com/2026/12/31/ai-is-coming-up-with-math-that-even-experts-find-strange/) · 1 Jan, 12:57 AM IST
- **Critics challenge an AI-generated biology hypothesis.** An analysis of one of Anthropic's "Claude Conjectures" argues that Claude overlooked basic constraints, such as where two proteins are located in a cell. Give a domain expert's checklist to your agent when it proposes ideas outside your own field. [The Decoder](https://the-decoder.com/claude-made-a-biology-problem-more-complicated-than-it-needed-to-be-critics-say/) · 31 Dec, 7:01 PM IST

#### Policy and India
- **India's IT ministry points government departments to homegrown AI models.** MeitY told the Lok Sabha that open-weight models developed under the IndiaAI Mission can be downloaded from AIKosh, and named Soket AI, Sarvam AI, BharatGen, Chariot, ZenteiQ and GnAI. Students interested in public-sector tools can try these models for drafting, summarizing or translating documents locally. [Inc42](https://inc42.com/buzz/centre-flags-data-risks-from-foreign-ai-models-names-homegrown-alternatives/) · 31 Dec, 2:05 PM IST
- **Five US agencies name encryption algorithms to replace first with post-quantum methods.** The agencies, including NSA, CISA and NIST, cited mathematical discoveries that put some conventional public-key algorithms at risk. Use maintained cryptographic libraries that let you switch algorithms later instead of hard-coding your own. [The Decoder](https://the-decoder.com/washingtons-latest-encryption-warning-names-the-algorithms-companies-should-replace-first/) · 31 Dec, 3:25 PM IST

---

### New Models and Weights

| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| **Grok 5** | SpaceX Super Intelligence | 1.8T looped transformer | Closed beta | Frontier model for coding, engineering and knowledge work, trained on 100 trillion tokens according to its makers. | [Simon Willison](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) |
| **River-1-Base** | River AI | 2.66T total; 52.8B active | River Open Model License | Pretrained base model, not a chat model; downstream models must clearly carry "River" in their name. | [Hugging Face](https://huggingface.co/riverai-org/River-1-Base) |
| **Agnes 3.1 Flash** | Agnes AI | ~42B language model; ~4.4B active, plus embedding table | Apache-2.0 | Vision-language model with a 1M-token context, image and video input, and native tool calling. | [Hugging Face](https://huggingface.co/Agnes-AI/Agnes-3.1-Flash) |
| **MiniCPM-o-5.5 GGUF** | OpenBMB | 35B-A3B MoE | Apache-2.0 | llama.cpp version of a full-duplex model that processes live video and audio while speaking and using tools. | [Hugging Face](https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf) |
| **LLaDA3.0-Live** | Ant Group (inclusionAI) | Mixture of experts; size not stated | Apache-2.0 | Chinese and English speech-to-speech model that listens while speaking and pauses when interrupted. | [Hugging Face](https://huggingface.co/inclusionAI/LLaDA3.0-Live) |

---

### Benchmarks and Leaderboards

- **Grok 5 places near the top on agent and research evaluations:** Latent Space reports it scored 60 on the Artificial Analysis Intelligence Index, equal to Gemini 4 Neon; it was #1 on FrontierRSI with 83.44 out of 150 across 24 AI research tasks, and #2 on Mercor APEX-Agents 1.1 with 84%, behind Gemini 4 Carbon's 84.2%. [Latent Space](https://latent.space/p/ainews-grok-5/)
- **River-1-Base improves substantially over River-0-Base:** River reports gains of 16.0 percentage points on SWE-bench Verified Func, 20.4 on Aider Polyglot and 8.6 on GPQA Diamond, using half the compute of the 33T-token DeepSeek-V4-Pro-Base. [River AI](https://river.ai/river-1-base)
- **Omni Agents' Last Exam tests agents on audio-visual work:** Across 88 long workflows in eight professional domains, Claude Opus 5.6 led 17 model–harness configurations with 62.34 out of 100, followed by GPT-6.3 Astra at 59.30. [Hugging Face Papers](https://huggingface.co/papers/2612.48994)
- **A small runtime layer improves low-cost coding models:** PathGuided reports that adding checks around the Pi coding agent raised pass rates by 18.5 percentage points on average across 28 coding tasks, while coding rank did not predict performance in a separate code-review test. [PathGuided](https://pathguided.com/reports/workhorses)
- **MiniMax M4 improves on Artificial Analysis:** @GithubProjects posted that M4 scored 47 on the Artificial Analysis Intelligence Index v5.0.2, compared with 19 for M3; its API costs $0.80 per million input tokens and $3.10 per million output tokens, and its weights are planned for release. [@GithubProjects](https://x.com/GithubProjects/status/2138598649647309289) · [pricing post](https://x.com/GithubProjects/status/2138598666621653490)

---

### Trending Repos and Projects

1. **[huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech)** — Builds voice agents with open-source models (+258 ⭐ today, 14,388 ⭐ total). You could turn course notes into a voice tutor that runs without a closed speech API. *(Python)*
2. **[OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o)** — Omni-modal model project that can see, listen and speak while thinking and acting (+213 ⭐ today, 28,091 ⭐ total). You could build a camera assistant that describes a lab experiment aloud. *(Python)*
3. **[op7418/CodePilot](https://github.com/op7418/CodePilot)** — Desktop client for AI agents that connects to multiple AI providers, extends through MCP and skills, and can be controlled from a phone (6,551 ⭐ total; via @GithubProjects). You could switch between models while debugging a hackathon project without losing context. *(TypeScript)*
4. **[denizsafak/abogen](https://github.com/denizsafak/abogen)** — Generates audiobooks from EPUBs, PDFs and text locally, with synchronized captions (6,378 ⭐ total; via @GithubProjects). You could convert lecture readings into captioned audio for revision on the commute. *(Python)*
5. **[ghorbelhamdi/buddy-android](https://github.com/ghorbelhamdi/buddy-android)** — Floating Android assistant that lets coding agents read the screen, tap and type without root access or a PC (858 ⭐ total; via @GithubProjects). You could prototype an accessibility assistant that completes routine phone tasks. *(Java)*
6. **[sunmodza/picgrep](https://github.com/sunmodza/picgrep)** — Searches local images from the terminal or for AI agents using objects, layout, OCR and CLIP (322 ⭐ total; Show HN). You could build a searchable archive of screenshots from your classes. *(Rust)*
7. **[Eigenwise/atomic-agents](https://github.com/Eigenwise/atomic-agents)** — Expresses AI agents as ordinary Python, with typed inputs and outputs and plain functions as tools (6,385 ⭐ total). You could write an agent pipeline in which each step is easy to unit-test. *(Python)*
8. **[Aletheore/Aletheore](https://github.com/Aletheore/Aletheore)** — Scans a repository into a dependency graph showing change impact, vulnerabilities and secrets, available as a CLI, MCP server and GitHub Action (768 ⭐ total). You could help a coding agent find which tests to run before submitting a pull request. *(Python)*
9. **[cloudflare/kitesurf](https://github.com/cloudflare/kitesurf)** — Experimental browser engine that runs on Cloudflare Workers (+150 ⭐ today, 3,384 ⭐ total). You could experiment with giving a hosted agent a browser without managing your own server. *(TypeScript)*
10. **[Zefan-Cai/LastKV](https://github.com/Zefan-Cai/LastKV)** — PyTorch and Triton library for models whose layers share a single layer's key-value cache (770 ⭐ total; via r/LocalLLaMA). You could study its examples to learn how to reduce memory use in video generation. *(Python)*
11. **[google/osv-scanner](https://github.com/google/osv-scanner)** — Vulnerability scanner that uses data from the Open Source Vulnerabilities database (+358 ⭐ today, 12,341 ⭐ total). You could scan your hackathon dependencies before deploying the demo. *(Go)*
12. **[NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques)** — Notebook collection demonstrating advanced techniques for retrieval-augmented generation (+10 ⭐ today, 30,953 ⭐ total). You could compare several retrieval methods for a question-answering bot over college documents. *(Jupyter Notebook)*
13. **[Unsloth Creative Studio](https://www.producthunt.com/products/unsloth)** (Product Hunt) — Creates images, video and audio with local AI (157 upvotes on Hunted). You could generate demo assets without paying per generation or uploading your files. *(Language not stated)*
14. **[CodeWorld-Bench dataset](https://huggingface.co/datasets/YiMu-VidGen/CodeWorld-Bench)** (Hugging Face dataset) — Follows video requests through a 3D program, its rendered guide and the final video (43 likes). You could use its examples to test a pipeline that generates videos from code. *(Dataset)*
15. **[llama.cpp `v1.3.0`](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0)** — Major release adding support for several models, including GLM-5.4 and MiniCPM-o 5.5, plus disk-backed MoE caching and persistent server prompt caching. You could upgrade a local server to try MiniCPM-o 5.5 or reduce repeated prompt processing. *(C++)*

---

### Hackathons

#### Open (soonest deadline first)
1. **[Incursion of Coders — 8-Hour Build Hackathon](https://unstop.com/hackathons/incursion-of-coders-8-hour-build-hackathon-vikram-university-ujjain-1905740)** (Vikram University, Ujjain — Unstop) — ₹10,000 cash prize pool plus AWS credits for top teams. Free in-person build on 4 Jan with live demos instead of slides; teams of 1–3 students from any college. **Registration closes: 1 Jan 2027, 11:59 PM IST** (Unstop).
2. **[Bharat Edge Builders 2027](https://unstop.com/hackathons/bharat-edge-builders-2027-iiti-drishti-cps-foundation-iit-indore-1903973)** (Armore and IITI DRISHTI CPS Foundation, IIT Indore — Unstop) — Prizes not listed. Free online nationwide AI challenge with healthcare and broader industry tracks; teams of 1–4 undergraduate, postgraduate or PhD students in India aged 18+. **Registration closes: 4 Jan 2027, 11:59 PM IST** (Unstop; registering requires the separate Google Form linked on the page).
3. **[AICD Global Hackathon 2027: App + Agent](https://aicommunitydays.ai/cfp/aicd-global-hackathon-2027)** (AI Community Days) — A feature on AICD's site and channels for winners, plus demo slots for continental winners. Free online event from 16 Jan to 24 Apr for students and professionals in teams of 2–5, with demos in English or French; surfaced through a [LinkedIn post](https://www.linkedin.com/posts/professionalsharepoint_aicd-globalhackathon2027-aiagents-activity-7542252631684050944-qEcE). **Registration closes: 6 Jan 2027, 4:29 AM IST.**
4. **[OceanBase 2027 New Year Hackathon](https://github.com/oceanbase/powercontext/issues/3630)** (OceanBase — GitHub) — 15 TRIMUI BRICK PRO handheld consoles. Online open-source event where you open a pull request or submit an app for challenges such as helping an agent choose what to remember; only merged pull requests count for contribution awards, and no separate eligibility restriction is stated. **Submission deadline: 6 Jan 2027, 9:30 AM IST.**
5. **[Vibe Coding Hackathon 2027](https://unstop.com/hackathons/vibe-coding-hackathon-2027-builderunionlabs-1907549)** (BuilderUnionLabs — Unstop) — ₹60,000 / ₹30,000 / ₹10,000 listed prizes. Free online challenge to build a working app by prompting AI tools; teams of 1–2 students or recent graduates, with no coding experience needed. **Registration closes: 9 Jan 2027, 11:00 AM IST** according to the description; the Unstop registration field says 11:59 PM IST.
6. **[Build the Future with the Gemini API: New Year Virtual Hackathon](https://cerebralvalley.ai/e/gemini-new-year-hackathon)** (Google DeepMind & Cerebral Valley) — $50,000 in cash prizes, including $25,000 for first place. Remote hackathon on building a better future with Gemini; open to developers of any experience level, with applications approved in batches. **Submission deadline: 11 Jan 2027, 1:29 PM IST.**
7. **[Zenith](https://unstop.com/hackathons/zenith-army-institute-of-technology-ait-pune-1905076)** (Army Institute of Technology, Pune — Unstop) — Prizes not listed. Free 24-hour hybrid hackathon that includes a vibe coding challenge to build software with AI; teams of 2–4 students across engineering, medicine, arts and other fields. **Registration closes: 13 Jan 2027, 12:00 AM IST** (Unstop).
8. **[Ignition: online project competition](https://unstop.com/hackathons/ignition-online-project-competition-january-2027-onewho-1899726)** (ONEWHO — Unstop) — A first-year domain for the top three projects and $100 of Momen credit for every entrant. Free online individual competition, open to all, for a project built or improved in January; submit through ONEWHO itself. **Registration closes: 20 Jan 2027, 11:00 PM IST** (Unstop).
9. **[HackXelerate ’27](https://unstop.com/hackathons/hackxelerate-27-national-level-24-hour-hackathon-kpr-institution-of-engineering-and-technology-1905339)** (KPR Institution of Engineering and Technology — Unstop) — ₹25,000 and ₹15,000 listed prizes, plus additional awards. Free national hybrid 24-hour hackathon in Coimbatore covering AI/ML, IoT, robotics and web or app development; teams of 2–4 undergraduate or postgraduate students. **Registration closes: 20 Jan 2027, 11:59 PM IST** (Unstop).
10. **[AdaptBuildX](https://unstop.com/hackathons/adaptbuildx-campus-code-1905771)** (CampusCode with Adaption — Unstop) — ₹25,000 prize pool, plus 500 Adaption credits for every participant. Free online national hackathon from 5–12 Feb on creating training datasets or custom models; teams of 1–4 students in India from any branch and year. **Registration closes: 4 Feb 2027, 11:59 PM IST** (Unstop).

#### Winners
- I found no clearly new winner announcement describing what the winners built. In a year-end recap, @winsznx said they took first place in Hack Apertus by Swiss AI's Track 1B (Swiss Voices) with **Scrutineer** and qualified for the grand finals; the post doesn't explain how the project works ([@winsznx](https://x.com/winsznx/status/2138663140384477664)).

---

### Student Perks and Credits

I found no clearly new student-specific credit or internship announcement in the window. These developer offers were announced or opened today:

- **ZCode New Year tokens:** ZCode announced limited packs of 100 million GLM-5.4 tokens, with one claim per account and device through a pop-up in the latest ZCode app. Not limited to students. **Use by: 4 Jan 2027, 6:30 AM IST**, while supplies last. [@ZCode_ai](https://x.com/ZCode_ai/status/2138565307786830105)
- **Momen credit for Ignition entrants:** Every entrant in the ONEWHO Ignition competition can claim $100 of Momen credit without a card, starting 1 Jan 2027. **Use the code by: 31 Jan 2027; exact time not stated.** [ONEWHO](https://isonewho.codes/ignition)

---

### Grok Bots

- **Desktop robot that hands errands to Grok Bot:** @HeyJonLange open-sourced Clank, a Raspberry Pi 5 desk robot that learns skills from text files, sends feature requests to a coding agent and passes errands to Grok Bot. [@HeyJonLange](https://x.com/HeyJonLange/status/2138483407596175775) · [clank-bot](https://github.com/jon-lange/clank-bot)
- **3D printing without opening a design app:** @Texas_Twins_Dad asked Grok Bot to build a case and design a sticker for a device, and says it made the 3D model, drew the artwork and sent it to the printer. [@Texas_Twins_Dad](https://x.com/Texas_Twins_Dad/status/2138803981833117746)
- **Grok Bots for sports roster analysis:** @Brycen2047 launched a team of specialized Grok Bots around the New England Patriots, including one that analyzes salary-cap space and possible cuts, additions and trades. [@Brycen2047](https://x.com/Brycen2047/status/2138485157782839461)

---

### Build Idea of the Day

Build **CampusCare Voice** for **[Build the Future with the Gemini API](https://cerebralvalley.ai/e/gemini-new-year-hackathon)**: an assistant in which students photograph a clinic or hostel notice and ask questions about it aloud. Use **[huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech)** for the voice conversation and Gemini to read the notice and answer questions, retrieving official campus documents with a retrieval method from **[NirDiamant/RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques)**. Add the privacy lesson from this week's AI desktop reports by showing users exactly which image or transcript will leave their device before sending it. In the demo, compare the cost of ten conversations at the new paid Gemini 3.8 Flash rates and use **[google/osv-scanner](https://github.com/google/osv-scanner)** to check dependencies before the submission deadline.

---

### What the Field Is Arguing About

- **Should developers leave Claude?** In an Ask HN thread, a user who said they were leaving Claude because of unrequested changes and recent privacy incidents asked for alternatives. [Hacker News](https://news.ycombinator.com/item?id=51139409)
- **Are local models on par with frontier models?** An r/LocalLLaMA user argued that local models are close on some coding and front-end tasks but still lag behind cloud models on difficult work such as novel research. [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA)
- **How should users secure their own AI setup?** @Thom_Wolf wrote the question he was asked most often in December, especially after news about hidden trackers in AI desktop apps, was what to actually do to secure a personal setup, and that nobody yet had a simple recipe. [@Thom_Wolf](https://x.com/Thom_Wolf/status/2138717784775225413)
- **Has launch-day praise for new models become meaningless?** @mikepat711 complained that every new LLM brings a wave of people calling it the best model ever, and said they started testing Grok 5 blind to avoid their own bias. [@mikepat711](https://x.com/mikepat711/status/2138827057597497714)

---

### Worth Reading in Full

1. **[Grok 5 and River-1-Base](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)** (Simon Willison): a concise comparison of the two year-end releases and the training details their makers disclosed.
2. **[River-1-Base technical write-up](https://river.ai/river-1-base)**: explains how an extremely sparse mixture-of-experts model was pretrained efficiently by a small team.
3. **[Workhorses](https://pathguided.com/reports/workhorses)**: shows how getting cheap coding models to check their own edge cases can improve results without retraining.
4. **[WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations](https://huggingface.co/papers/2612.47164)** (108 upvotes on HF): a compact 9B vision-language model learns robot control from simulated demonstrations.
5. **[SkyCUA: Towards Real-Time Computer-Use Agents](https://huggingface.co/papers/2612.48821)** (50 upvotes on HF): addresses the delay caused when computer-use agents write out reasoning before every click.

---

### Quiet Accounts and Gaps
- **Quiet (no posts in the window):** @OpenAI, @GoogleDeepMind, @AIatMeta, @MistralAI, @huggingface, @_akhaliq, @karpathy, @devpost.
- **Lab blogs & newsletters with no new posts found in the window:** OpenAI news and API changelog, Anthropic news and platform release notes, DeepMind, Gemini API changelog, Meta AI blog, Mistral, Microsoft, DeepSeek changelog, NVIDIA, Hugging Face, Import AI, and Ben's Bites. TLDR AI had not published a 1 Jan issue. vLLM, Ollama, LangChain/LangGraph and transformers had no new GitHub releases in the window.
- **Couldn't open:** Reuters (401 — covered via search), VentureBeat (429 — covered via search), Ars Technica's AI page (405 — covered by RSS), Meta AI via direct curl (400 — opened with WebFetch), Qwen's blog page (rendered no readable posts), Microsoft's old AI feed, ThePrint feed (browser check), Reddit direct requests (404, 429 and 403; covered by WebFetch, without per-post links or scores), Product Hunt's AI topic and an individual Devpost event via direct curl, Kaggle via direct curl (opened with WebFetch), and The Guardian (403). Gemini's changelog and pricing pages returned little readable content through direct curl and were opened with WebFetch. DoraHacks' listing page did not render individual events, and its API returned 404.
- **LinkedIn:** The posts search surfaced AICD Global Hackathon 2027; searches for LinkedIn events returned no new open hackathon with enough detail to include.
- **X search coverage:** All posts from watched accounts were retrieved. The connector returned at most 25 posts per search call; three searches were paged through to their end, and the three busiest searches (new models, benchmarks and Grok Bots) were sampled across several parts of the window. All retrieved search results were ranked by engagement.
- **GitHub Archive:** Archived at [nihalnihalani/new-stuff](https://github.com/nihalnihalani/new-stuff).

---

## Archive

- [2027-01-01](briefs/2027-01-01.md)
- [2026-12-31](briefs/2026-12-31.md)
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
