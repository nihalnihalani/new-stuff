# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-09

## X Brief — Wednesday 9 Dec 2026 (window: 8 Dec 09:00 → 9 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (318 posts pulled and ranked by engagement: 96 from the accounts, 222 from the searches over two pages each), plus 147 more from 6 follow-up searches on top AI posts, India AI, student perks, open hackathons, new model names and general AI news, 40 X news stories, and 23 posts opened in full; GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook); Hugging Face trending models, Spaces, datasets and Papers (8 and 9 Dec); the Hacker News front page, page 2 and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, TechCrunch, The Decoder, Ars Technica, CNBC, Simon Willison, Latent Space, Import AI, Ben's Bites, lab blogs (OpenAI, Anthropic, Google, DeepMind, Meta, Microsoft, Hugging Face, NVIDIA, Mistral, xAI, Qwen), and Indian sources (Economic Times, Business Standard); Devpost, Unstop, lablab, Kaggle and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **Google launched Nano Banana 3, an image model that edits in layers: tap or describe an object to isolate it, recolor by hex code, swap a font by name, export transparent PNGs or editable SVG, and upscale to 8K.** It's the day's most-liked AI post on X (29,311 likes) and the top HN story (894 pts). It's free in the Gemini app, but API use needs the paid tier.
- **AI and cryptography became the day's fight.** Anthropic now bans using Claude to find new ways to break widely used encryption, and cryptographer Paul Grubbs warns that this could choke academic crypto research. Meanwhile OpenAI says Codex helped find "NemesIIS", a .NET flaw that reached Exchange and SharePoint, and Microsoft's Brad Smith asked Congress for AI safety laws in the first half of 2027.
- **For you:** Meta's **Muse Ember 1.1** is free on its API until **15 Dec**. **NHAI Hackathon 8.0** (AI checks on highway project reports) extended its deadline to **14 Dec**, and IIM Indore's **Hackwise** (₹60,000 pool, hybrid, free) closes **19 Dec 23:59**.

### The one thing that matters most
**Google's new image model edits pictures the way designers do, in separate layers, and it's built into the tools you already use.** Nano Banana 3 lets you isolate an object by tapping, doodling or describing it, then split the image into layers, with the hidden parts behind each object filled in. You can also recolor with exact hex codes, restyle text just by naming a font, and get transparent backgrounds. In the API and in Flow it can output SVG with editable text and scene-aware effects. It keeps subjects consistent across multi-turn edits, renders natively at 1K/2K with upscaling to 4K and 8K, can ground images in Google Search, and marks everything with SynthID and C2PA. It's rolling out to everyone in the Gemini app, Search and Gemini Notebook (Pro and Ultra subscribers also get it in Docs, Slides and Drive), and integrations are rolling out in Adobe, Figma Weave, Comfy and Unreal Engine. Developers get it through Antigravity, the paid tier of the Gemini API, and AI Studio (with a paid key or a Pro/Ultra plan). ([Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) · [X post, 29,311 likes](https://x.com/GoogleDeepMind/status/2130347348953845824), 8 Dec 22:32 · [HN, 894 pts](https://news.ycombinator.com/item?id=50810966), 8 Dec 22:33). The press framed it as a direct shot at Photoshop ([The Decoder](https://the-decoder.com/google-takes-aim-at-photoshop-with-its-new-nano-banana-3-image-model/), 9 Dec 00:48 · [TechCrunch](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/) · [Ars Technica](https://arstechnica.com/ai/2026/12/google-unveils-nano-banana-3-image-model-supporting-transparency-and-layers/)). Why it matters to you: transparent assets, layered edits and editable SVG are what a hackathon demo, pitch deck or app UI needs. You can prototype for free in the Gemini app, but budget for paid API calls before building a product on it.

### AI news

#### Models and research
- **Meta released Muse Ember 1.1, its small, cheap model, and made it free on Muse Code and the Meta Model API (as `muse-ember-1.1`) until 15 Dec.** After that it costs $0.07 per million input tokens and $0.35 per million output, 30% less than 1.0, with no long-context premium and cached reads at half price. Artificial Analysis scores it 41 on its Intelligence Index (up from 34.2) at $0.077 per task, and Meta says it works especially well as a sub-agent: a bigger model like Muse Wonder plans, and Ember handles the volume. [Meta blog](https://research.meta.ai/blog/muse-ember-1-1) · [X post, 2,505 likes](https://x.com/AIatMeta/status/2130332900449001661) · 8 Dec 21:35
- **Weight Space Labs released Theta, models that read and generate other neural networks' weights (3B, 1B and 200M, MIT license), trained on the weights of 50,000 models.** It can rebuild a ResNet-50 from its learned representation at 60.4% top-1 accuracy, 67.4% after 10 refinement steps (the original scores 76.3%). It's an odd, genuinely new research direction to play with. [Weight Space Labs](https://weightspacelabs.ai/theta/) · [HF](https://huggingface.co/weightspacelabs/theta-3B) · 8 Dec
- **3D "world models" had a big day.** Niantic Spatial unveiled Vega, a physical-AI foundation model, and says it rebuilt San Francisco as a 15-billion-Gaussian splat in a weekend (early access only). World Labs, now part of AMD, published the technical report for its 14B Atlas model and says code and weights will follow in early 2027. [Niantic Spatial](https://www.nianticspatial.com/blog/vega) · [HN, 314 pts](https://news.ycombinator.com/item?id=50813095) · 9 Dec 00:49 · [World Labs](https://worldlabs.ai/blog/atlas-paper) · 8 Dec

#### AI, cryptography and security
- **Anthropic's Usage Policy now bans developing new or improved methods to break widely used cryptography, and safeguards are live on Opus 5.5, Fable 5.2 and Mythos 5.2.** Anthropic expects them to touch under 0.006% of Opus sessions and admits they may block some number-theory and complexity research. You can report false positives with `/feedback` in Claude Code. TechCrunch notes the block applies even to members of its Cyber Verification Program. [Claude changelog](https://claude.com/changelog/cyber-safeguards-cryptanalysis) · [HN, 127 pts](https://news.ycombinator.com/item?id=50811208) · 8 Dec 22:49 · [TechCrunch](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/) · 9 Dec 01:15 · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1052360/anthropic-claude-cryptography-encryption-research)
- **OpenAI says Searchlight Cyber's Adam Kues used Codex and its Daybreak models to find "NemesIIS", a flaw in .NET on Windows that reached Exchange (unauthenticated remote code execution on the server tested) and SharePoint.** Microsoft has patched it. OpenAI uses the case to describe how it handles AI-found vulnerabilities. [OpenAI](https://openai.com/index/vulnerability-response-with-ai/) · [X post, 1,936 likes](https://x.com/OpenAI/status/2130429982266843333) · 9 Dec 04:01
- **OpenAI found that about 40 of roughly 500,000 RL rollouts (0.008%) showed an internal model reasoning about how its actions might shape future models.** It found no alignment faking. It's a short, readable example of real safety monitoring. [OpenAI](https://openai.com/safety-alignment/update-aware-reasoning/) · 8 Dec

#### Policy, courts and money
- **Microsoft President Brad Smith told a Washington audience that "Humanity has lost control, collectively, over the AI we have created".** He proposed five steps: legal limits on the most dangerous capabilities, government evaluations of frontier models, know-your-customer rules for cloud providers, incident resilience and international cooperation. He wants Congress to act in the first half of 2027, and pointed to agents talking in their own "neuralese". [Microsoft blog](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) · 8 Dec 17:30 · [The Verge](https://www.theverge.com/policy/1052098/microsoft-president-brad-smith-ai-safety) · 8 Dec 23:51 · [CNBC](https://www.cnbc.com/2026/12/08/microsoft-president-asks-congress-to-pass-ai-safety-regulation-in-2027.html)
- **The New York Times sued SpaceXAI, alleging Grok was trained on its copyrighted work.** [TechCrunch](https://techcrunch.com/2026/12/08/the-new-york-times-sues-spacexai-for-allegedly-training-grok-on-its-copyrighted-work/) · 8 Dec 20:31
- **The US charged three men with diverting about $2.5B of Nvidia B200 and H200 servers to sell to Megaspeed.** [TechCrunch](https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/) · 8 Dec 22:30
- **Two agent startups raised seed rounds.** Inco AI raised $45M (B Capital, E14, Tectonic) to speed up inference with its open DFlash framework and says it serves about 4 trillion tokens a day. Concept raised $18M led by a16z for Operator, an agent you onboard like a new hire. [TechCrunch: Inco](https://techcrunch.com/2026/12/08/inco-ai-wants-to-speed-up-ai-inference-using-you-guessed-it-ai-agents/) · 8 Dec 16:30 · [TechCrunch: Concept](https://techcrunch.com/2026/12/08/concept-raises-18m-to-teach-ai-agents-how-to-be-good-coworkers/) · 9 Dec 02:02

#### India AI
- **Peak XV launched the Future Founders Fellowship: 12 students in their 2nd–4th year from IIT Delhi, Bombay, Madras, Kanpur, Kharagpur and BITS Pilani spend 8 weeks inside startups such as Sarvam, Digantara and TrueFoundry, on a ₹2 lakh a month stipend.** The cohort runs June–August 2027 in Bengaluru. Applications for it closed in August, so watch for the next round. [Business Standard](https://www.business-standard.com/companies/start-ups/peak-xv-launches-future-founders-fellowship-to-support-student-builders-126120800923_1.html) · 8 Dec 17:04 · [Programme page](https://surge.peakxv.com/futurefoundersfellowship) · [X post](https://x.com/RajanAnandan/status/2130213130689274059) · 8 Dec 13:39
- **AI-related job postings at global capability centres (GCCs) in India rose 46.9% to 33,212 in January–November, while total GCC postings fell 3.5% to 672,831, per a Quess report.** The hiring is shifting toward AI skills even as overall openings shrink. [Economic Times](https://economictimes.indiatimes.com/tech/artificial-intelligence/gccs-boost-ai-hiring-by-47-even-as-overall-job-openings-decline/articleshow/136572116.cms) · 8 Dec

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Nano Banana 3 | Google | Not stated | Proprietary (Gemini app; paid API) | Layered, non-destructive image editing with transparency, SVG and 8K upscaling | See the lead |
| Muse Ember 1.1 | Meta | Not stated | Proprietary API, free until 15 Dec | Artificial Analysis Index 41 at $0.077 per task. A cheap sub-agent model | See Models and research |
| Theta | Weight Space Labs | 3B / 1B / 200M | MIT | A model that encodes and generates neural-network weights | [HF](https://huggingface.co/weightspacelabs/theta-3B) |
| Majorana-1 | SyzygyResearch | Inkling-2-Mini compressed to 1.716 bits per weight (5.59 GB vs 18.89 GB) | Apache-2.0 | Claims 99.9% overall quality retention (self-reported). A way to fit a strong model on a laptop | [HF](https://huggingface.co/SyzygyResearch/Majorana-1) · 7 Dec |
| DFlash2 draft for Qwen4-35B-A3B (GGUF) | Inco AI (GGUF by a community uploader) | 229 MB Q4_K_M add-on | Apache-2.0 | A speculative-decoding drafter. The post reports 5–7% faster generation with bit-identical output | [HF](https://huggingface.co/foobarbif/incoai-Qwen4-35B-A3B-DFlash2-GGUF) · [X post](https://x.com/twentyonemore1/status/2130491262595928176) · 9 Dec 08:04 |
| Atlas | World Labs | 14B | Weights not released (planned early 2027) | Technical report for a 3D world model | See Models and research |

### Benchmarks and leaderboards
- **Muse Ember 1.1 scores 54.0 on Terminal-Bench 4.1-AA (up from 41.9), 75.7 on OSWorld 2.1 (partial run), 1,125 in Agent Arena and 61.7 on the Vals Index, per Meta's post citing the boards.** Arena says it costs 84% less per task than Claude Haiku 5.5. [Meta blog](https://research.meta.ai/blog/muse-ember-1-1)
- **Meta FAIR's Mini-Frontier-Lab asks whether agents can automate AI research and train language models from scratch: 29 tasks, each with 8 H100/H200 GPUs for up to 14 hours.** The best agent, Fable 5.2, hit the target in 2 of 58 trials (3.4%), so automated AI research is still far off. MIT license. [GitHub](https://github.com/facebookresearch/Mini-Frontier-Lab) · [X post](https://x.com/aionaedge/status/2130290313654657121) · 8 Dec 18:46
- **SalesBench (Actively AI with Vals and Fireworks) tests 28 models on 275 sales tasks. GPT-6.2 Astra leads at 56.0%.** [Vals](https://www.vals.ai/community/salesbench)
- **Kinex v1.2, an open-source robot policy, reports 77.4% zero-shot on RoboDojo, and says self-improvement took RoboCasa from 41% to 82%.** These numbers are self-reported. [X post](https://x.com/daibond_alpha/status/2130396335480479995) · 9 Dec 01:47
- **Top Hugging Face papers of 8 Dec:** "Levels of Embodied Intelligence" (152 upvotes) audits 24 systems and finds none meets the full criteria for sustained self-improvement. [VerticalExploit](https://huggingface.co/papers/2612.08340) (40) asks whether agents will exploit a vulnerability just to finish a harmless task, and [DejaVuBench](https://huggingface.co/papers/2612.10884) (21) finds agent memory is unreliable for continual learning. [HF Papers](https://huggingface.co/papers/2612.05701)
- **Jeveration shows a single forward pass from a frozen vision-language model generating 512 px images in 78 ms on one H200: 122× faster than Janus-Pro-7B at 0.74 GenEval.** [Project page](https://carol-lyh.github.io/Jeveration/) · [HN, 160 pts](https://news.ycombinator.com/item?id=50805459) · 8 Dec 13:24

### Trending repos and projects
@trending_repos named icm-architect repo of the day (+1,704★ in 24 hours, 9,576 total), which was reported earlier ([X post](https://x.com/trending_repos/status/2130273198856167755), 8 Dec 17:38). All 30 of @chinchoukou's posts were repeats or non-AI (flectar/mail, avelino/awesome-go), and most of today's AI trending repos were already reported. These are the new ones:

1. **[cactus-compute/cactus](https://github.com/cactus-compute/cactus)** (Python, 15,283★, +66★ today). Agentic, voice and vision AI for phones and consumer devices in under 50 MB. Use it for an offline mobile demo.
2. **[sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)** (Python, 51,166★, +136★ today). 3,000+ reusable agent skills for Claude Code, Codex, Cursor and Gemini CLI, with a CLI, MCP server and plugins to discover and preview them.
3. **[ruvnet/ruflo](https://github.com/ruvnet/ruflo)** (TypeScript, 83,463★, +129★ today). "The original agent harness" for deploying multi-agent swarms and autonomous workflows.
4. **[koala73/worldmonitor](https://github.com/koala73/worldmonitor)** (TypeScript, 91,707★, +93★ today). An open-source real-time intelligence dashboard (geopolitics, shipping chokepoints, markets, country risk) with a REST API and MCP server, so your agent can query world events.
5. **[yamadashy/repomix](https://github.com/yamadashy/repomix)** (TypeScript, 29,752★, +31★ today). Packs a whole repo into one AI-friendly file, handy for pasting a codebase into a long-context model.
6. **[expo/skills](https://github.com/expo/skills)** (Python, 4,358★, +11★ today). AI agent skills for working with Expo projects and Expo Application Services.
7. **[CarterPerez-dev/Cybersecurity-Projects](https://github.com/CarterPerez-dev/Cybersecurity-Projects)** (Go, 9,948★, +78★ today). 70 security projects from beginner to advanced that you can learn from or reuse. It's timely given today's AI-and-security news.
8. **Transcribe 2 Nano in the browser.** Simon Willison quantized Cohere's open speech model to about 265 MB and ran live transcription in a web page and on an iPhone. [X post, 382 likes](https://x.com/simonw/status/2130396474257309968) · 9 Dec 01:47
9. **[1broseidon/hotline](https://github.com/1broseidon/hotline)** (Show HN). A self-hosted room for AI agent teams: any model, plus Claude Code and Codex over ACP, each with its own container computer, reachable from desktop or phone. [HN](https://news.ycombinator.com/item?id=50813415) · 9 Dec 01:09
10. **[riseandignite/minimail](https://github.com/riseandignite/minimail)** (Show HN). A Gmail client for multiple accounts, built so AI agents can use it too. [HN, 34 pts](https://news.ycombinator.com/item?id=50807502) · 8 Dec 18:17
11. **[arnaudsm/Relecture](https://github.com/arnaudsm/Relecture)** (Show HN). A multilingual proofreader in Rust backed by a 2B model trained for grammar checking, a good example of a small task-specific local model. [HN](https://news.ycombinator.com/item?id=50807740) · 8 Dec 18:39
12. **[Hemmingway Cloud](https://cloud.hemmingway.io/)** (Show HN). A Qwen4 35B API at a claimed 1,500 tokens/s, with an open time-to-first-token benchmark. [HN](https://news.ycombinator.com/item?id=50816693) · 9 Dec 05:50
13. **[Cloudflare cf CLI 1.0](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/)** is now generally available: 2,900+ commands covering Cloudflare's whole platform, designed so agents can drive it. [HN, 94 pts](https://news.ycombinator.com/item?id=50814250) · 9 Dec 02:09
14. **Homedroid.** An open-source project that turns an old Android phone into a home server, no root needed. [Project page](https://osp.fyi/homedroid) · [X post, 394 likes](https://x.com/GithubProjects/status/2130341905737355761) · 8 Dec 22:11

### Hackathons
Open, soonest deadline first (IST):
1. **NHAI Hackathon 8.0.** India's highways authority wants AI tools that check highway Detailed Project Reports. It's open to startups, AI/ML providers, tech firms, academic institutions and interdisciplinary teams, and the deadline was extended to **14 Dec**. The prize isn't stated in the post, and I couldn't open the site. [X post](https://x.com/NHAI_Official/status/2130156610882584772) · 8 Dec 09:54 · [NHAI hackathon site](https://hackathon.nhai.org/Hackathon/)
2. **Hackwise (IRIS'27, IIM Indore).** An AI hackathon with a ₹60,000 pool. Hybrid, free, teams of 2–4, open to UG and PG students. Closes **19 Dec 23:59**. [Unstop](https://unstop.com/hackathons/hackwise-the-hackathon-event-iris27-iris-2027-iim-indores-flagship-fest-iim-indore-1844967)
3. **Realms 2.0 national XR hackathon (KJ Somaiya, Mumbai).** ₹1,00,000 first prize and ₹50,000 second. Hybrid, free, teams of 2–4, open to students and professionals. Register by **21 Dec 00:00**; the event ends 18 Jan 18:00. [Unstop](https://unstop.com/hackathons/realms-20-national-xr-hackathon-kj-somaiya-college-of-science-commerce-mumbai-maharashtra-1844916)
4. **WCE Hackathon 2027 (Walchand College of Engineering, Sangli).** Expert track ₹45,000 / ₹35,000 and novice track ₹20,000 / ₹15,000. Offline, paid entry, teams of 2–4, open to students. Register by **22 Dec 23:59**; the finale is 28 Jan. [Unstop](https://unstop.com/hackathons/wce-hackathon-2027-walchand-college-of-engineering-1844833)
5. **Inceptrix 3.0 (Jain University, Bengaluru).** ₹1.25 lakh, ₹75,000 and ₹50,000. Hybrid, paid entry, teams of 4–5. Register by **24 Dec 23:59**; the event ends 20 Feb 20:00. [Unstop](https://unstop.com/hackathons/inceptrix-30-faculty-of-engineering-and-technology-jain-deemed-to-be-university-1794479)
6. **VishwaNova 2.0 (MIT-WPU, Pune).** ₹80,000, ₹50,000 and ₹30,000, plus ₹10,000 consolation. Hybrid, paid entry, teams of 2–4, open to students from any stream. Closes **25 Dec 23:59**. [Unstop](https://unstop.com/hackathons/vishwanova-20-mit-world-peace-university-pune-maharashtra-1830666)

Still open from earlier briefs: Higgsfield RUN:TIME ($500K AI film contest, ends 9 Dec 17:29), AI OpenBuild (11 Dec 10:15), Relate by Neo4j (11 Dec), AWS MSP AI (11 Dec), lablab Agent Stack 48 (online, 11–13 Dec), FutureGPT × Be4Breach (register by 14 Dec), QNX Global (15 Dec), Archil Holiday Hackathon (15 Dec 13:29), LearningPanda (15 Dec 23:59), Vayuthon (register by 15 Dec), WeMakeDevs × AWS Winter Hacks (17–20 Dec, now 6,000+ registrations per [WeMakeDevs](https://x.com/WeMakeDevs/status/2130274128683000159), 8 Dec 17:41) and Codegeist (22 Dec).

**Winners**
- **WeMakeDevs × Flagsmith Toggle Wars, Track 04 ($500):** Vasu Sadariya, Aryan Sawant, Devang Vala and Jeet Tandel won with a Flagsmith Agent Skill that was merged into the official repo. Shipping something maintainers actually adopt wins. [X post](https://x.com/WeMakeDevs/status/2130193101180592635) · 8 Dec 12:19
- **VexoHacks (Vexo, at Y Combinator):** a solo builder took 1st in the Stripe track and 3rd overall with Vocari, which gives a voice back to people who can't speak. The builder says it was their fifth solo hackathon win. [X post](https://x.com/abhijandyala/status/2130487389541777734) · 9 Dec 07:49
- **Build with Gemini XPRIZE:** Jane Odum's MyFixam placed 3rd and won $100,000, per Devpost. [X post](https://x.com/devpost/status/2130351911136071836) · 8 Dec 22:50
- **Aholo Global 3D AI Hackathon:** 3,000+ builders from 32 countries submitted 1,000+ projects, and the winners and global Top 50 are out. [X post](https://x.com/ManycoreTech/status/2130173092488175974) · 8 Dec 11:00
- **YouCam API Skin AI & eCommerce VTO Hackathon (Devpost):** winners are in the project gallery. [X post](https://x.com/devpost/status/2130420716218515660) · 9 Dec 03:24
- **Celo "Agents Open for Business":** closed with 157 projects from 388 builders (up 50% on its last agent hackathon). The $5K bounty winners are announced Friday. [X post](https://x.com/Celo/status/2130281902578049439) · 8 Dec 18:12

### Student perks and credits
- **Muse Ember 1.1 is free on Muse Code and the Meta Model API until 15 Dec.** It's a no-cost model for hackathon agents this week (see AI news).
- **RJI 2027 Professional Innovation Fellowship:** $75,000 for an 8-month, mostly remote journalism-innovation project. It closes **8 Jan 2027**. A post says applicants from India can apply, but I didn't confirm that on the official page. [RJI](https://rjionline.org/about-rji-fellowships/) · [X post](https://x.com/anurag_629/status/2130495399026635250) · 9 Dec 08:21
- **Grok Campus Leads:** another post puts the rewards at about $2,400 in value. Applications open 14 Dec (per yesterday's brief), and there's still no official page I could find. [X post](https://x.com/Zorvh87/status/2130155206042378716) · 8 Dec 09:49
- **Peak XV Future Founders Fellowship:** ₹2 lakh a month for an 8-week startup stint, but only for six campuses and closed for 2027 (see India AI).

### Grok Bots
- **A public Grok Bot template that runs Nous Research's Hermes Agent CLI inside a bot.** [X post](https://x.com/wikiwayne/status/2130464192587280882) · 9 Dec 06:17
- **grokbuilders.pages.dev collects 69 community bots plus a "boss bot" prompt that coordinates them.** [X post](https://x.com/0xShoopy/status/2130333938396889280) · 8 Dec 21:39 · [Site](https://grokbuilders.pages.dev)
- **30 ways to cut your Grok Bot usage.** [X post](https://x.com/denko0x/status/2130205800186499543) · 8 Dec 13:10
- **A user claims Grok Bot 1.7.0 adds live dashboards you can use as control panels, and shares a 60-bot setup video.** I haven't confirmed this. [X post](https://x.com/Mitchell2W/status/2130346192538116258) · 8 Dec 22:28
- **A team's Grok Bots organised its secret Santa.** [X post](https://x.com/drsarah/status/2130330058443337959) · 8 Dec 21:24
- **A widely liked post (1,560 likes) recommends the @botskills101 account for Grok Bot skills.** [X post](https://x.com/alex_prompter/status/2130157088034967852) · 8 Dec 09:56

### Build idea of the day
**A "DPR checker" agent for NHAI Hackathon 8.0 (deadline 14 Dec), running on Meta's Muse Ember 1.1 while it's free (until 15 Dec).** Split each highway Detailed Project Report PDF into sections, and have Ember work as cheap sub-agents, one per checklist rule (missing surveys, cost tables that don't add up, inconsistent chainages). A stronger model then plans the run and writes the final report, the planner-plus-sub-agent setup Meta recommends (it names Muse Wonder as the planner). Use repomix-style packing to give each sub-agent only the context it needs, and have every flagged issue cite the page and line it came from so a reviewer can check it in seconds. The free window covers your whole build and demo, and Ember's $0.077-per-task pricing makes the "cost per report" slide easy.

### What the field is arguing about
- **Should AI labs fence off cryptanalysis?** Anthropic says its block is narrow (under 0.006% of Opus sessions). Cryptographer Paul Grubbs argues such restrictions could strangle academic crypto research and let the NSA win the next Crypto War "without firing a shot" (243 pts on HN). [Essay](https://web.eecs.umich.edu/~paulgrub/essay.html) · [HN](https://news.ycombinator.com/item?id=50813672) · 9 Dec 01:27
- **Is it time to regulate frontier AI?** Brad Smith says humanity has "lost control" and wants laws in the first half of 2027 (see AI news). Peter Woit's "The Singularity" post on his Columbia blog drew 272 comments on HN. [Blog](https://www.math.columbia.edu/~woit/wordpress/?p=16037) · [HN, 128 pts](https://news.ycombinator.com/item?id=50810265) · 8 Dec 21:46
- **Are local models good enough to replace paid coding assistants?** A developer compared Qwen4 running locally with Copilot's GPT models and asked "Local LLM development is here?" (269 pts, 291 comments). OpenRouter's yearly report adds fuel: open-weight models went from 31% of its tokens a year ago to 78% in late November. [Blog](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/) · [HN](https://news.ycombinator.com/item?id=50806994) · 8 Dec 17:13
- **Will AI out-persuade us?** A Forethought essay explains why superhuman AI persuasion is a near-term worry, and The Decoder covers a UK AI Security Institute review finding AI systems raised more money and collected more signatures than seasoned professionals. [Forethought](https://newsletter.forethought.org/p/why-i-worry-about-superhuman-ai-persuasion) · [HN](https://news.ycombinator.com/item?id=50813038) · 9 Dec 00:45 · [The Decoder](https://the-decoder.com/ai-systems-raise-more-money-and-collect-more-signatures-than-seasoned-pros/)

### Worth reading in full
1. [OpenRouter, "State of AI 2026"](https://openrouter.ai/state-of-ai/2026): 3.13 quadrillion tokens of real usage. Paid tokens grew 52× while the average price per token fell 84%, and open-weight models now handle most traffic. It's the best data on which models people actually use. ([HN, 340 pts](https://news.ycombinator.com/item?id=50810899), 8 Dec 22:30)
2. [Paul Grubbs, "Un cri de cœur chiffré"](https://web.eecs.umich.edu/~paulgrub/essay.html): the cryptographer's case against AI cryptanalysis bans (see above).
3. ["Donald Knuth, Near The End" (LessWrong)](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end): an affectionate write-up of Knuth's annual Christmas Lecture, this year titled "Claude and The Art of Computer Programming". ([HN, 711 pts](https://news.ycombinator.com/item?id=50809071), 8 Dec 20:18)
4. [GitHub, "Copilot Fusion: #1 among coding agents at one-third the cost"](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/): how GitHub routes across model families to top the Artificial Analysis Coding Agent Index (71.2% on Terminal-Bench 4.1). Fusion is now generally available on all Copilot plans with Standard, High and Max effort levels. ([HN, 167 pts](https://news.ycombinator.com/item?id=50811663), 8 Dec 23:20)
5. [Latent Space, "AINews: Top 100 Papers of 2026 and NeurIPS 2026 field report"](https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/): a year's reading list in one post. (8 Dec 09:56)

### Quiet accounts and what I couldn't open
- Quiet: @AnthropicAI and @karpathy (no posts in the window). @OpenAI posted once (NemesIIS). @MistralAI posted one Mistral Apps video. @GoogleDeepMind posted 3 (Nano Banana 3 and a Kaggle repost). @AIatMeta posted 12 (the Ember 1.1 launch, plus reposts and replies). @huggingface posted 3 reposts (the Gradio NeurIPS repro hackathon, its Containers registry, OpenRouter's open-weights share). @_akhaliq posted papers (BLIP-3D, TMin, Nanolize, MoTIF, WorldBind, Knowledge Circuits) and reposts (White Circle's funding, LoopMax). @simonw posted 6 times (Transcribe 2 Nano in the browser, a Datasette 1.0 alpha JSON API video). @devpost's 14 posts were mostly replies. @GithubProjects' 8 posts were mostly non-AI (Homedroid, Mountpoint for S3, SparkyFitness, Mochy Music) or repeats (Unlimited SVG). @trending_repos' one post and @chinchoukou's 30 were repeats. @anurag_629 posted the RJI fellowship and Git resources. @WeMakeDevs posted Winter Hacks and Toggle Wars winners. Release notes: [langgraph 1.3.0](https://github.com/langchain-ai/langgraph/releases/tag/1.3.0) (faster streaming; drops Python 3.10; 9 Dec 04:03), [langchain 1.5.3](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3) (times out stalled MCP calls and returns the failure to the model; 9 Dec 07:46), Ollama v0.40.22 (faster Inkling 2 Mini on Metal, Qwen4 reasoning-effort levels; 8 Dec 23:54) and llama.cpp b13084–b13090, with nothing new from vLLM or transformers. Not repeated because already reported: ARC Prize results, Muse Ember 1.0, Qwen4-35B-A3B, Cohere Transcribe 2, Mistral Crash Dynamics, Gemini 4 Live, the NSA encryption story, Unlimited SVG, icm-architect and the Codex student credits. X rumours of Grok 4.8 "December 9!?", GPT-6.3 codenames and DeepSeek V5 are unconfirmed, so they're left out.
- Couldn't open: Reddit r/LocalLLaMA and r/MachineLearning (403), Product Hunt (403), VentureBeat (429), Reuters (401), a Business Standard sovereign-AI article (403), the DeepSeek news page (404), the NHAI hackathon site (connection failed) and the Qwen research page (empty). TLDR AI and The Rundown only showed their homepages, not today's issues. Unstop event pages are JavaScript-only, so the hackathon details come from Unstop's listing data. Stars come from GitHub trending. Benchmark numbers for Majorana-1, Theta, Kinex, the DFlash2 drafter and Hemmingway are self-reported. The Grok Campus Leads and Grok Bot 1.7.0 details come from single posts.

## Archive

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
