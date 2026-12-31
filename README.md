# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-31

## Daily X Brief — Thursday, 31 Dec 2026

**Window:** 30 Dec 2026, 9:00 AM IST (from 8:58 AM IST, the last run) – 31 Dec 2026, 9:00 AM IST  
**Sources checked:** 15 X accounts (49 posts), 6 X searches (367 unique posts, ranked by engagement), GitHub Trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter), Hugging Face (trending models, datasets, Spaces, daily papers), Hacker News (front page & Show HN), Product Hunt, r/LocalLLaMA & r/MachineLearning, OSS AI tool releases (llama.cpp, vLLM, Ollama, LangChain/LangGraph, transformers), AI news outlets & newsletters, lab blogs and changelogs, India AI coverage, Devpost, Unstop, MLH, lablab.ai, DoraHacks, Kaggle, and LinkedIn search.

#### TL;DR
- **Where do lab training data and user prompts go?** The New York Times reports that SpaceX used Anthropic's models to train Grok, while Anthropic now keeps Claude Opus 5.6 prompts and responses for 30 days by default, including for businesses with Zero Data Retention agreements.
- **New models for images, worlds and audio:** Alibaba released Qwen-Image-3.5 for consistent multi-step image editing, ByteDance introduced the SeedWorld programmable world model, and Ant Group's inclusionAI published the MIT-licensed LLaDA3.0-Air-Preview vision-language model.
- **India AI funding closes the year strongly:** Indian AI startups raised $2.19 billion in 2026, nearly matching fintech, and Bengaluru's Dvar AI is raising a $6 million pre-seed round for tools that deploy AI models in enterprises.

---

### The One Thing That Matters Most

**Trust in how AI labs obtain training data and store users' prompts became a central issue again just before the new year.** The New York Times reports, based on more than a dozen current and former SpaceX employees and internal memos, that SpaceX spent more than a year comparing Grok's answers with Anthropic's models and sometimes used Claude's responses to train Grok, which Anthropic's terms prohibit; the story drew 468 points on Hacker News ([The Decoder](https://the-decoder.com/elon-musks-spacexsi-reportedly-trained-grok-on-claudes-answers/), [Hacker News](https://news.ycombinator.com/item?id=51121955)). Separately, Anthropic extended its default 30-day retention of prompts and responses to Claude Opus 5.6, citing security analysis across multiple requests ([The Decoder](https://the-decoder.com/anthropic-limits-zero-data-retention-for-businesses-using-claude-opus-5-6/)). For a student builder, check a provider's terms before using its outputs as training or fine-tuning data, and check its retention policy before sending users' personal information through an API.

---

### AI News

#### Models and products
- **Alibaba releases Qwen-Image-3.5 for repeated image editing.** The model generates and edits images through QwenCloud and Alibaba Cloud Model Studio, starting at $0.012 per 1K image for international API customers; Alibaba has not released its weights. Low per-image pricing makes it affordable to prototype editing tools, but you can't self-host this version. [The Decoder](https://the-decoder.com/alibaba-says-qwen-image-3-5-can-preserve-image-details-through-hundreds-of-edits/) · 30 Dec, 6:56 PM IST
- **ByteDance launches SeedWorld, a programmable world model.** Users can arrange 3D scenes with physics and sound, set cameras and define event triggers; the preview is invite-only for corporate partners, with a public waitlist. Joining the waitlist could give you access to controllable simulations for games or robotics experiments. [The Decoder](https://the-decoder.com/bytedance-launches-seedworld-a-programmable-world-model-for-creating-interactive-4d-worlds/) · 30 Dec, 8:16 PM IST

#### Security, privacy and training data
- **Alphabet calls the Gemini code theft "material."** Alphabet used that description in an SEC filing, and the FBI is reportedly investigating; it remains unclear whether model weights were also stolen. The follow-up shows why a test environment still needs strong security even when it is separate from production. [The Decoder](https://the-decoder.com/alphabet-calls-the-gemini-code-theft-material-but-wont-say-whether-model-weights-were-stolen-too/) · 30 Dec, 3:38 PM IST
- **FastAPI's MCP tools don't inherit existing API login dependencies.** @anurag_629 tested FastAPI 0.170.3 and found that a function protected by a global login dependency still answered through MCP without credentials, as FastAPI's docs warn; adding authentication to the MCP setup fixed it. Before publishing an AI-accessible API, call each tool without credentials and confirm it rejects you. [@anurag_629](https://x.com/anurag_629/status/2138168961628057763) · 30 Dec, 12:33 PM IST
- **NEJM AI makes AI checks a standard part of peer review.** Starting in 2027, the journal will require at least one outside reviewer instead of two and use licensed enterprise AI tools to look for statistical errors and other problems. Researchers submitting papers should expect automated checks, and the journal's use of tools barred from storing or training on manuscripts is a useful example for handling unpublished work. [The Decoder](https://the-decoder.com/medical-journal-nejm-ai-makes-ai-checks-a-standard-part-of-peer-review/) · 30 Dec, 11:47 PM IST
- **South Korea lets government employees hang up on AI agents.** New emergency guidelines cover agents that call repeatedly, take too long, insult staff or don't identify themselves as AI; one personal-agent app, Pickle, reached about 1.17 million weekly users by early December. If you build a voice agent, make it identify itself as AI and limit retries. [The Decoder](https://the-decoder.com/when-ai-agents-call-south-korea-says-its-ok-to-hang-up/) · 30 Dec, 10:08 PM IST
- **Microsoft's AI chief predicts a serious loss-of-control incident in 2027.** Mustafa Suleyman also predicted major medical breakthroughs and urged labs and governments to put safety first. Give any autonomous agent you build limited permissions and a clear way to stop it. [Reuters](https://www.reuters.com/legal/litigation/microsoft-ai-chief-predicts-major-rogue-ai-incident-medical-breakthroughs-2027-2026-12-30/) · 30 Dec, IST time not stated

#### Funding and India
- **London engineering AI lab Vertical emerges with $15 million.** Founders Fund and Creandum co-led the round for its autonomous AI teammate for engineers; Vertical already has five customers in the US and Europe. Domain-specific engineering tools remain an active opportunity beyond general coding assistants. [AI Insider](https://theaiinsider.tech/2026/12/30/vertical-secures-15m-to-build-autonomous-ai-teammate-for-engineers/) · 30 Dec, 3:50 PM IST
- **Nvidia's support for GPU cloud providers looks less certain.** The Verge reports that neoclouds such as CoreWeave face a difficult 2027 as debt mounts and Nvidia changes how it rents and sells chips. If your project rents GPUs, keep your deployment portable across providers. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1063028/nvidia-neocloud-coreweave-financing) · 30 Dec, 6:30 PM IST
- **Indian AI startups raised $2.19 billion across 153 rounds in 2026.** That was only $49 million behind fintech, and the two sectors together accounted for nearly 40% of India's startup funding for the year. The number of AI rounds suggests there are many Indian AI employers and early customers for student builders. [Inc42](https://inc42.com/startups/fintech-ai-corner-nearly-40-of-indias-startup-funding-in-2026/) · 30 Dec, 9:00 PM IST
- **Bengaluru's Dvar AI is raising $6 million in a pre-seed round.** General Catalyst and Picus Capital are co-leading the round at a reported $25 million post-money valuation; Dvar helps enterprises evaluate, fine-tune and deploy models through one API. Investors are still funding infrastructure that makes several models easier to compare and manage. [Dealroom News](https://dealroom.co/news/185863-dvar-ai-raises-6m-pre-seed-to-build-ai-deployment-tools/) · 30 Dec, 10:34 PM IST
- **India debates who is liable when an AI system causes harm.** Inc42 reports that an Indian AI consultation paper asks how responsibility should be divided among developers, providers and businesses, while experts call for clearer rules and ways for affected users to appeal. Add human approval and an appeal process when an agent can change orders, payments or accounts. [Inc42](https://inc42.com/features/can-india-make-ai-companies-answer-for-their-systems-mistakes/) · 30 Dec, 8:38 PM IST

---

### New Models and Weights

| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| **LLaDA3.0-Air-Preview** | Ant Group (inclusionAI) | 124B-A5.5B base MoE | MIT | Vision-language model that drafts tokens with block diffusion and verifies them itself, without a separate draft model; 262,144-token native context. | [Hugging Face](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview) |
| **Stem Fission** | Meta (facebook) | 1,034M default; 444M small | MIT | Separates songs into vocals, bass, drums and other instruments; the small version needs 4 GB of vRAM at bf16. | [Hugging Face](https://huggingface.co/facebook/stem-fission) |
| **Muse-Glimmer-1.5-30B-Ora-GGUF** | Ora Computing | 30B; 10.7 GB at 3.1 bpw | Apache-2.0 | Compressed llama.cpp version of Muse Glimmer 1.5 that its makers say matches the original's accuracy on average at 3.1 bits per weight. | [Hugging Face](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF) |
| **NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF** | ISTA-DASLab | 95B-A7B MoE | Mistral 5 ecosystem open-weight license | Mixed-precision compressed versions of Mistral's image-capable model; featured in Hugging Face's repost of Local LLM Leaderboard updates. | [Hugging Face](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) |
| **Qwen-Image-3.5** | Alibaba ATH | Not stated | Hosted API; weights not released | Generates and edits images and, according to Alibaba, preserves details through more than 100 successive edits. | [The Decoder](https://the-decoder.com/alibaba-says-qwen-image-3-5-can-preserve-image-details-through-hundreds-of-edits/) |

---

### Benchmarks and Leaderboards

- **ARC-AGI-2 results change when puzzles are rotated or mirrored:** @latentone_ tested a fine-tuned Inkling 2 Mini on rotated, mirrored and recolored versions of 100 puzzles; only 7 of the 26 puzzles it solved held up in all four versions. [@latentone_](https://x.com/latentone_/status/2138261168578072867)
- **LLaDA3.0-Air-Preview speeds up its own decoding:** inclusionAI reports end-to-end speedups of 3.27× on general tasks and 2.44× per model step on agentic tasks compared with autoregressive decoding on the same model, plus 93.33 on AIME 2026 and 73.03 on Terminal-Bench 2.1. [Model card](https://huggingface.co/inclusionAI/LLaDA3.0-Air-Preview)
- **Compressed local models climb the Local LLM Leaderboard:** Hugging Face reposted Niels Rogge's update placing Ora's 10.7 GB Muse Glimmer 1.5 quant at #7 on the Local AI Intelligence Index (75.65) and ISTA-DASLab's IQ2_XS NemoChonk-Nano quant at #11. [@huggingface](https://x.com/huggingface/status/2138303365839012106)
- **A popular turn-detection model's multilingual scores used mostly synthetic audio:** A top daily post on r/MachineLearning says 25,664 of 31,527 clips in Smart Turn v3.2's test set are text-to-speech, and all clips for German, French, Dutch, Italian, Portuguese, Polish and Danish are synthetic. [r/MachineLearning](https://www.reddit.com/r/MachineLearning/comments/1yxexmr/the_96_german_accuracy_for_a_popular_open/)
- **CodeWorld-Bench evaluates code-to-video pipelines:** Across its tests, giving video generators simple scenes built by coding agents raised the mean task score by 25.17 points out of 100, although the generators also reproduced errors in those plans. [Hugging Face Papers](https://huggingface.co/papers/2612.45348)

---

### Trending Repos and Projects

1. **[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea)** — Open-source IDE with a workspace for running coding agents in parallel, plus a debugger, Git and database tools (+270 ⭐ today, 18,183 ⭐ total). You could manage several agents working on different features of a hackathon project. *(TypeScript)*
2. **[vercel-labs/skills](https://github.com/vercel-labs/skills)** — Open tool for working with agent skills through the `npx skills` command (+127 ⭐ today, 45,837 ⭐ total). You could package your project's coding conventions as a reusable skill for your team. *(TypeScript)*
3. **[vincentsch/explainroo](https://github.com/vincentsch/explainroo)** — Turns a script into a narrated MP4 using a local Kokoro voice, Whisper timing and a canvas renderer (1,772 ⭐ total). You could generate a demo video for a hackathon submission without recording your voice. *(JavaScript)*
4. **[Bennettxai/FounderOS](https://github.com/Bennettxai/FounderOS)** — Open-source command center that runs a one-person company through AI-assisted departments (+168 ⭐ today, 3,134 ⭐ total). You could adapt its setup to organize research, communication and tasks for a student startup. *(TypeScript)*
5. **[skyhook-io/radar](https://github.com/skyhook-io/radar)** — Open-source Kubernetes UI distributed as a single Go binary, with a built-in MCP server for AI agents (+15 ⭐ today, 4,602 ⭐ total). You could connect an agent to diagnose why a deployed student project is failing. *(Go)*
6. **[ai-dynamo/dynamo](https://github.com/ai-dynamo/dynamo)** — Distributed inference serving framework designed for data-center scale (+10 ⭐ today, 8,801 ⭐ total). You could study it to learn how hosted models serve many requests across GPUs. *(Rust)*
7. **[pimalaya/himalaya](https://github.com/pimalaya/himalaya)** — Command-line email client whose JSON output is useful for scripts and agents (7,979 ⭐ total; via @GithubProjects). You could build a read-only assistant that summarizes internship emails from your terminal. *(Rust)*
8. **[mishafyi/OpenDesign-MCP](https://github.com/mishafyi/OpenDesign-MCP)** — Lets a coding agent choose from 200,000 indexed UI components instead of writing its own (20 ⭐ total; Show HN). You could use it to assemble a polished frontend more quickly during a short hackathon. *(TypeScript)*
9. **[crystal-inc/crystal](https://github.com/crystal-inc/crystal)** — Open-source design editor with editable layers that works with Claude Code, Codex and other agents over MCP (253 ⭐ total). You could have a coding agent refine a landing page while you keep editing individual elements. *(TypeScript)*
10. **[HandsOnLLM/Hands-On-Large-Language-Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models)** — Official code repository for the O'Reilly book Hands-On Large Language Models (+10 ⭐ today, 30,818 ⭐ total). You could work through its notebooks to learn embeddings, retrieval and model adaptation. *(Jupyter Notebook)*
11. **[Harness Adapter Run Radar](https://huggingface.co/spaces/harness-hub/harness-adapter-run-radar)** (Hugging Face Space) — Shows the public training settings behind harness adapters, including LoRA settings, and marks details that a recipe leaves out. You could compare recipes before training your own adapter for a coding agent. *(Space)*
12. **[SimReady GLB](https://huggingface.co/datasets/codepawl/simready-glb)** (Hugging Face dataset) — Web-ready copies of 2,595 NVIDIA SimReady 3D models under CC BY 4.0 (270 likes). You could load them into a Three.js scene for a browser-based robotics or game demo. *(Dataset)*
13. **[YODAS v3.1](https://huggingface.co/datasets/espnet/yodas3.1)** (Hugging Face dataset) — Multilingual audio dataset from the YODAS v3 collection, which contains over 1.1 million hours of audio in more than 100 languages (374 likes). You could use a small subset to evaluate or fine-tune a speech recognition model. *(Dataset)*
14. **[workflou](https://www.producthunt.com/products/workflou)** (Product Hunt) — Reads an application's code and explains in plain English what happens during flows such as signing up or paying. You could use it to understand an AI-generated codebase before presenting it to judges. *(Language not stated)*
15. **[llama.cpp `b13844`](https://github.com/ggml-org/llama.cpp/releases/tag/b13844)** — One of at least 15 llama.cpp builds released in the window; this one adds the first part of core support for IBM's Granite Docling V2 2B document model. You could build this version to follow how llama.cpp is adding support for document models. *(C++)*

---

### Hackathons

#### Open (soonest deadline first)
1. **[Prompt to Prototype Hackathon](https://unstop.com/hackathons/prompt-to-prototype-hackathon-product-space-1901539)** (Product Space — Unstop) — Cash prizes mentioned, amounts not listed. Free online agentic AI event to turn an idea into a working prototype in three days; teams of 1–2 students. **Registration closes: 3 Jan 2027, 11:59 PM IST** (Unstop).
2. **[Skillinf Open Challenge 2027](https://unstop.com/hackathons/skillinf-open-challenge-2027-skillinf-1902420)** (Skillinf — Unstop) — ₹10,000 plus a Skillinf internship for the first listed prize, then ₹5,000 and ₹2,000. Free online individual competition to propose solutions to real-world problems; open to anyone in India, with no coding experience required. **Registration closes: 5 Jan 2027, 12:00 AM IST** (Unstop).
3. **[Easwari AAKAM Hackfest '27](https://unstop.com/hackathons/easwari-aakam-hackfest-27-srm-easwari-engineering-college-srmeec-ramapuram-1890458)** (SRM Easwari Engineering College — Unstop) — ₹25,000 listed prize (subject to change) and up to ₹20 lakh in incubation support. Hybrid event with a free online idea round and a 24-hour finale in Chennai on 20–21 Jan; teams of 2–4 students from across India. **Registration closes: 10 Jan 2027, 11:59 PM IST** (Unstop).
4. **[Singularity 2.0](https://unstop.com/hackathons/singularity-20-parsec-70-iit-dharwad-1877801)** (IIT Dharwad — Unstop) — Prizes not listed. Hybrid AI challenge to build trustworthy systems that explain why things happened in customer conversations, starting online and ending in a 12-hour onsite hackathon; teams of 1–4 students. **Registration closes: 11 Jan 2027, 11:59 PM IST** (Unstop).
5. **[HackSync 2027](https://unstop.com/hackathons/hacksync-2027-24-hour-hackathon-thadomal-sahani-engineering-college-1899209)** (Thadomal Shahani Engineering College — Unstop) — Prizes not listed. Free national-level hybrid 24-hour hackathon on web/apps, AI/ML and social causes; teams of 2–4 students from the same college. **Registration closes: 15 Jan 2027, 12:00 AM IST** (Unstop).
6. **[Beyond the Prompt 2027](https://www.fundexglobal.vc/hackathon)** (Fund'ex) — Up to A$500,000 in prizes and partner perks. Free 48-hour online AI hackathon from 23–25 Jan, open to anyone aged 18+ worldwide; prize-winning teams need at least one member in Australia, and the organizers offer team matching. **Registration closes: 20 Jan 2027, 5:30 PM IST.**
7. **[DataVerse 2.0](https://unstop.com/hackathons/dataverse-20-kiet-deemed-to-univeristy-1875905)** (KIET — Unstop) — Prizes not listed. Free national-level hybrid hackathon on data science, AI and machine learning in Ghaziabad; teams of 3–4 engineering, undergraduate or postgraduate students. **Registration closes: 24 Jan 2027, 12:00 AM IST** (Unstop).
8. **[DRONICS — Drone Hackathon](https://unstop.com/hackathons/dronics-drone-hackathon-national-forensic-science-university-goa-1881319)** (National Forensic Sciences University, Goa — Unstop) — ₹30,000 / ₹15,000 / ₹7,500 listed prizes. Hybrid 24-hour hackathon on drones, digital forensics and cybersecurity; teams of 4 students; Unstop marks registration as paid. **Registration closes: 25 Jan 2027, 11:59 PM IST** (Unstop).
9. **[HACKAXIOS 2K27](https://unstop.com/hackathons/hackaxios-2k27-indian-institute-of-information-technology-iiit-bhopal-1898100)** (IIIT Bhopal — Unstop) — ₹25,000 in total cash prizes, plus sponsor subscriptions. Free week-long online hackathon covering AI, machine learning and web development; open to all, teams of 1–6. **Registration closes: 30 Jan 2027, 11:59 PM IST** (Unstop).
10. **[HackOut! 2027](https://hackout-branchout.devpost.com/)** (BranchOut! Veritas Education Leaders — Devpost) — $3,000 in cash. Free online Technology for Good hackathon during January; high school students only, teams of 2–4 from eligible countries. **Submission deadline: 1 Feb 2027, 10:30 AM IST.**

#### Winners
- Out of 800+ teams at **Night Shift**, Srikar Duvvuri won **Best Use of Both Tools** ($1,500) with **DAGshift**, which migrates Airflow DAGs with Tirion and saves progress with Omega; Team HackX won **Best Use of Tirion** ($1,000) with **Nightwatch AI**, which turns SonarCloud findings into small fixes; and @SCasteless won **Best Use of Omega** ($1,000) with **NST Night Shift**, an agent crew that monitors clusters overnight and resumes from saved steps ([@WeMakeDevs](https://x.com/WeMakeDevs/status/2138267194706559153)).
- Manas Sehgal and Gaurish Sethia of Team Apokalypse won Night Shift's award for the best morning report with **Casefile**, which reproduces bug reports against real repositories before asking an agent for a fix ([@WeMakeDevs](https://x.com/WeMakeDevs/status/2138229415041782067)).

---

### Student Perks and Credits

I found no clearly new student credit or internship announcement in the window. These current opportunities were mentioned or found today:

- **Checkmate iPad draw:** Registering by 31 Dec for WeMakeDevs' free online Checkmate hackathon with Chainguard enters you into a random draw for an Apple iPad, with the winner picked on 1 Jan. The hackathon itself was reported previously. **Deadline: 31 Dec 2026 (today); exact time not stated.** [@WeMakeDevs](https://x.com/WeMakeDevs/status/2138130460874252790)
- **Google DeepMind pre-doctoral researcher in Bengaluru:** A 24-month research role with DeepMind India for people with a STEM bachelor's degree or equivalent experience and some ML research, including open-source work; shared today by @anurag_629, and not a newly announced position. **Deadline: 31 Jan 2027, according to the post; the Google Careers page doesn't show a deadline.** [@anurag_629](https://x.com/anurag_629/status/2138301837522469282) · [Google Careers](https://www.google.com/about/careers/applications/jobs/results/131764895048704710-predoctoral-researcher-university-graduate-2027-starts-fixedterm-contract)

---

### Grok Bots

- **Turn written rules into automated checks:** @ola_onlinee runs every draft from their Grok Bot team through a script that catches fixed, yes-or-no errors, leaving judgment calls to another bot and to human approval ([@ola_onlinee](https://x.com/ola_onlinee/status/2138176762991530430)).
- **Backyard weather station as a YouTube channel:** @GregDuewall, who says they aren't a coder, used a small team of Grok Bots to turn a Texas weather station into a 24/7 YouTube channel ([@GregDuewall](https://x.com/GregDuewall/status/2138371362481652067)).
- **Shared template for cleaning up followers:** @jopawo published a reusable Grok Bot template that helps find fake and inactive followers and check where followers are based ([@jopawo](https://x.com/jopawo/status/2138322114121711964)).
- **Free official Grok courses:** @Texas_Twins_Dad recommended Grok University's free courses on Grok Bot and Grok Build for beginners ([@Texas_Twins_Dad](https://x.com/Texas_Twins_Dad/status/2138315484764278876)).

---

### Build Idea of the Day

Build **WhyLine**, a private customer-conversation analyst for **[Singularity 2.0](https://unstop.com/hackathons/singularity-20-parsec-70-iit-dharwad-1877801)** at IIT Dharwad. Run **[Muse-Glimmer-1.5-30B-Ora-GGUF](https://huggingface.co/oracomputing/Muse-Glimmer-1.5-30B-Ora-GGUF)** locally to group support conversations into recurring problems and cite the exact messages behind each explanation. Use **[vincentsch/explainroo](https://github.com/vincentsch/explainroo)** to turn the findings into a short narrated video for a product team, and build the dashboard with components found through **[mishafyi/OpenDesign-MCP](https://github.com/mishafyi/OpenDesign-MCP)**. Demo a side-by-side view where every conclusion links back to the original conversation, showing judges why the answer can be trusted.

---

### What the Field Is Arguing About

- **Is distillation acceptable when Western labs do it?** The report about SpaceX training Grok on Claude's answers drew attention on Hacker News, and The Decoder notes that Western companies frequently accuse Chinese labs of the same practice ([Hacker News](https://news.ycombinator.com/item?id=51121955)).
- **Did Google also lose Gemini model weights?** Simon Willison quoted Helen Toner arguing that if the weights were not stolen, Google should say so immediately and clearly, because the current announcement leaves the question open ([Simon Willison](https://simonwillison.net/2026/Dec/30/helen-toner/)).
- **Does the public want the AI future labs are promising?** Nate Silver argues that few people outside the AI industry want that future, even if everything goes right, and predicts a major backlash in 2027 ([Nate Silver](https://www.natesilver.net/p/nobody-asked-for-this-ai-future)).
- **How concentrated is power in AI?** Hugging Face reposted Clement Delangue's New Year message calling for making open-source AI win in 2027, and @gordic_aleksa separately argued that democratizing AI is an important stabilizing force ([@huggingface](https://x.com/huggingface/status/2138352334581510323), [@gordic_aleksa](https://x.com/gordic_aleksa/status/2138401278955003982)).

---

### Worth Reading in Full

1. **[GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction](https://huggingface.co/papers/2612.45408)** (205 upvotes on HF): combines an agent planner with real-time audiovisual rendering while keeping a persistent world state.
2. **[When Agents Can Rewrite Model Weights](https://huggingface.co/papers/2612.44245)** (89 upvotes on HF): finds that coding agents can directly edit weights to fix training faults and control output formats, though improving reasoning this way remains difficult.
3. **[Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement](https://huggingface.co/papers/2612.43788)** (48 upvotes on HF): reduces evaluation tokens by 35% by stopping unpromising agent comparisons early.
4. **[MemGist: Towards Autonomous Hybrid Memory for Large Language Models](https://huggingface.co/papers/2612.45943)** (15 upvotes on HF): combines compressed memory with retrieval of exact text, a useful design for long-running assistants.
5. **[How LLMs work, an intuitive and visual guide](https://www.jonathanlhuang.com/llms/)** (797 points on HN): a visual explanation suitable for refreshing the fundamentals or sharing with teammates new to AI.

---

### Quiet Accounts and Gaps
- **Quiet (no posts in the window):** @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @MistralAI, @_akhaliq, @karpathy, @devpost. @huggingface posted only 5 reposts, and @simonw posted only one reply.
- **Lab blogs & newsletters with no new posts found in the window:** OpenAI news and API changelog, Anthropic news and platform release notes, DeepMind, Gemini API changelog, Mistral, DeepSeek changelog, NVIDIA, Hugging Face, Import AI, and Ben's Bites. vLLM, Ollama, LangChain/LangGraph and transformers had no new GitHub releases in the window.
- **Couldn't open:** Reuters (401 — covered via search), VentureBeat (429 — covered via search), Ars Technica's AI page (405 — covered by RSS), Meta AI via direct curl (400 — opened with WebFetch), Qwen's blog page (rendered no readable posts), Microsoft's old AI feed, Reddit JSON (403; covered by WebFetch and search, without scores), individual Product Hunt pages via direct curl (403; covered by WebFetch of its leaderboard and Hunted), Kaggle via direct curl (opened with WebFetch), and the gated Ideogram 4.6 model card. DoraHacks' listing page did not render individual events, and its API returned 404; some lablab.ai event links showed the general listing instead.
- **LinkedIn:** The LinkedIn searches surfaced no new open hackathon with enough detail to include.
- **X search coverage:** All 49 posts from watched accounts were retrieved. The connector returned at most 25 posts per search call, so the five busiest searches were sampled across several parts of the window and ranked by engagement.
- **GitHub Archive:** Archived at [nihalnihalani/new-stuff](https://github.com/nihalnihalani/new-stuff).

---

## Archive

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
