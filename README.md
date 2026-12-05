# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-05

## X Brief — Saturday 5 Dec 2026 (window: 4 Dec 09:00 → 5 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (212 posts pulled and ranked by engagement: 73 from the accounts, 139 from the searches), plus 232 more from 11 follow-up searches on lab accounts, today's model and math news, ARC Prize, hackathons, India AI and student perks; GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook); Hugging Face trending models, datasets, Spaces and Papers; the Hacker News front page and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, TechCrunch, The Decoder, Ars Technica, Latent Space, The Rundown, Simon Willison, lab blogs (OpenAI, Anthropic, Google, Hugging Face, NVIDIA, Mistral, DeepMind) and Indian sources (Inc42, Analytics India Magazine, YourStory, ThePrint, Google News India); Devpost, Unstop, Edvinci and LinkedIn (via web search) for hackathons. All times are IST.

**TL;DR**
- **The ARC-AGI-2 Grand Prize has finally been won: Yi-Chia Chen (Fields Model) scored 91.25% on the private set, up from last year's winning 24.03%.** Four teams cleared 85% under Kaggle's compute limits with no internet, and every winning solution is open source. Tufa Labs won ARC-AGI-3 with 72.56%, and a 76M-parameter looped model trained from scratch took a $20k paper prize.
- **OpenAI posted six preprints (with a Lean proof) from an unnamed internal model that claim to disprove the smooth 4D Poincaré conjecture by building exotic four-spheres. None of it is peer-reviewed yet.** Anthropic published its own pretraining-loss curve and argued that loss alone is a weak brake on the frontier. Black Forest Labs released Flung 8B, a text model that drafts 128 tokens at once.
- **For you:** the **IndiaAI Fellowship** (₹1–2 lakh for final-year UG and PG AI projects) closes **15 Dec**. **Edvinci's AI Hackathon** (solo, online, ₹58,000 in prizes, 11–13 Dec) closes registration **10 Dec 23:59**, and **Grok for Builders** is now taking applications (Ultra included).

### The one thing that matters most
**The best ARC-AGI-2 solutions are now open code you can run yourself.** ARC Prize said it would keep the Grand Prize running until someone passed 85% and released a solution anyone could run. That happened this year: four teams passed 85% on the private evaluation under Kaggle's compute limits with no internet. Yi-Chia Chen @ Fields Model won with 91.25% ($427,500 for the ARC-AGI-2 win), ahead of Tufa Labs (90.00%) and "I have an overfitting problem" (87.22%). The top two teams swapped places on ARC-AGI-3, where Tufa won with 72.56% and the $700k ARC-AGI-3 Grand Prize is still unclaimed ([ARC Prize analysis](https://arcprize.org/blog/arc-prize-2026-results-analysis), 4 Dec · [ARC Prize on X](https://x.com/arcprize/status/2128934871607214359), 5 Dec 01:00 · [1st-place notebook and write-up](https://x.com/arcprize/status/2128934874346103089), 5 Dec 01:00). The analysis credits "symbolic modeling": agents that write small programs or languages to describe a task, then test and revise them. That is a pattern you can copy in any agent project. The ideas are within student reach. Mithil Vakde won 2nd in the paper track with a 76M-parameter looped transformer trained from scratch that scored 35.69% on the public set ([ARC Prize on X](https://x.com/arcprize/status/2128934884865421515), 5 Dec 01:00). One team won a Kaggle silver (55.14 on the private leaderboard, 63rd) with a Qwen3.8 Flash-Next coding agent that writes, checks and repairs Python programs ([X post](https://x.com/VaibhavGandotr1/status/2128976014101602512), 5 Dec 03:43). ARC-AGI-4, which targets open-ended invention, is planned for Q1 2027.

### AI news

#### Labs and research
- **OpenAI's math repo added "family 381": six manuscripts on exotic four-spheres that claim the smooth four-dimensional Poincaré conjecture is false. They use two independent routes, Khovanov homology and nonabelian monopoles.** The accompanying Lean proof establishes a smooth four-manifold that is homeomorphic but not diffeomorphic to the standard four-sphere. The repo itself says its results are at "different stages of verification" and should be read as raw research data. Treat it as a claim until topologists weigh in. [Changelog](https://github.com/openai/math/blob/main/history.md) · [Preprint](https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026) · [HN](https://news.ycombinator.com/item?id=50769076) · 5 Dec 06:38
- **Anthropic's chief science officer, Jared Kaplan, published Anthropic's pretraining-loss curve in reply to OpenAI's.** He argues that loss misses RL-driven gains, is easy to game, and would push labs toward more RL if it were the only limit. He also says most Claude models released this year were trained with under 1e26 FLOPs. [Anthropic on X](https://x.com/AnthropicAI/status/2128932614069444731) · 5 Dec 00:51 · [Anthropic](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) · [HN](https://news.ycombinator.com/item?id=50765700)
- **Hugging Face added "containers", a new repo type that holds OCI and Docker images next to your models, datasets and Spaces.** They share the same permissions and tokens and are deduplicated at the chunk level through Xet. You can ship a demo's model and its inference image from one place. [X post](https://x.com/huggingface/status/2128879369602867696) · 4 Dec 21:19
- **A ChatGPT "Dot" (OpenAI's always-on background agent) that one researcher had left watching some problems found, unprompted, a 633-word constant-weight code for A(32,12,15). That is three words above the best entry in Brouwer's table.** It's a concrete example of a background agent producing something new. [Blog](https://echo.ls/dots-cwc/) · [HN, 268 pts](https://news.ycombinator.com/item?id=50768834) · 5 Dec 06:02

#### Security and encryption
- **According to the Financial Times, confidential research from OpenAI and Anthropic triggered this week's US warnings to move to post-quantum cryptography.** RSA-2048 isn't affected, but other algorithms in use are. The Verge's round-up shows how far the rumours have run ahead of the facts. [The Decoder](https://the-decoder.com/confidential-anthropic-and-openai-research-prompted-the-call-to-move-to-post-quantum-cryptography/) · 4 Dec 16:57 · [The Verge](https://www.theverge.com/ai-artificial-intelligence/1049852/encryption-ai-cracked-rumors) · 5 Dec 03:39
- **From 15 March 2027, Chrome will stop trusting certificate chains with ECDSA P-256 keys in a root or intermediate certificate.** Affected sites will show a full-page warning unless they move to a new chain. Google recommends hybrid ML-KEM key exchange. If you deploy anything with your own certificates, this is your migration note. [The Decoder](https://the-decoder.com/google-is-forcing-websites-to-upgrade-their-encryption-by-march-2027-or-face-full-screen-chrome-warnings/) · 4 Dec 17:51
- **Apollo Research, one of OpenAI's hand-picked independent evaluators, says OpenAI narrowed its access to "one part of one model's training". OpenAI's Mark Chen called that a mischaracterisation.** It's an early test of whether lab-hosted third-party safety checks can be trusted. [TechCrunch](https://techcrunch.com/2026/12/04/openai-is-restricting-its-independent-evaluators-apollo-research-exec-says/) · 5 Dec 02:32

#### Money and chips
- **The WSJ reports that OpenAI's annualized revenue was about $50B at the end of November, roughly flat for two months and short of its projections.** A GPT-6.2 billing bug had discounted Astra and Sol usage until it was fixed. Expect tighter limits and pricing on top models. [TechCrunch](https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/) · 5 Dec 05:44
- **Cognition (the company behind Devin) raised more than $3B at a $78B valuation, and its revenue run-rate passed $1.4B, up from about $900M in September.** "Devin Bots" is its fastest-growing product. Agentic coding is where the money is going. [Analytics India Magazine](https://analyticsindiamag.com/ai-news/cognition-raises-3-bn-at-78-bn-valuation-as-revenue-run-rate-crosses-14-bn) · 4 Dec 11:21
- **Nvidia missed its 10-Q deadline. In the late-filing notice, it says it is still investigating Jensen Huang's relationship with an alleged Chinese spy linked to a chip-smuggling probe.** GPU supply and export politics both run through this. [TechCrunch](https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/) · 5 Dec 06:59

#### India
- **The Centre has reportedly put Aadhaar and NPCI on cybersecurity alert over AI and quantum threats, and is considering bringing forward its 2030 deadline for post-quantum cryptography.** It is engaging with Anthropic and OpenAI, and MeitY has tasked CERT-In, CCA and STQC with the transition. PQC skills just became relevant to Indian public infrastructure. [Inc42](https://inc42.com/buzz/govt-puts-aadhaar-npci-on-cybersecurity-alert-pushes-for-pqc-adoption/) · 4 Dec 17:48
- **Sarvam AI is building an Indian counterpart to Anthropic's cybersecurity-focused Mythos model, co-founder Vivek Raghavan told Firstpost.** Separately, Sarvam's voice cloning (from a 12-second read, across Indian languages) is now in Content Studio and the API. [X post](https://x.com/chandrarsrikant/status/2128741226065318384) · 4 Dec 12:10 · [Sarvam on X](https://x.com/SarvamAI/status/2128770604476371279) · 4 Dec 14:07
- **HSBC expects AI-led price cuts to hit up to 75% of Indian IT services business by the end of FY27, with growth recovering to mid-single digits only from FY29.** Coding and maintenance are hit first, so plan your skills accordingly. [Analytics India Magazine](https://analyticsindiamag.com/ai-news/ai-deflation-to-weigh-on-indian-it-growth-until-fy29-hsbc) · 4 Dec 16:06

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Flung 8B | Black Forest Labs | 7.9B (9.0B with embeddings) | CC BY-NC 4.0 (research only) | BFL's first language model, a flow model that drafts 128 tokens as noise and refines them in parallel, averaging 4.8 tokens per forward pass. Trained on ~1T tokens of open data, runs on one GPU | [HF](https://huggingface.co/black-forest-labs/flung-8b) · 4 Dec 14:47 |
| Ash-DROID / Ash-LIBERO | Multiverse Computing | ~60% smaller than π0.5 (3.62B) | "other" on HF | π0.5 robot model (VLA) compressed to fit an off-the-shelf edge computer. Multiverse says it runs in 40–50% less time with half the memory and scores higher on public benchmarks | [HF blog](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model) · 4 Dec 21:00 |
| GLM-5.4 | Z.ai | ~750B (per posts) | Closed weights, API only | Adds image and video input. Artificial Analysis scores it 42, up 10 points from GLM-5.3 at nearly the same cost per task | [Artificial Analysis on X](https://x.com/ArtificialAnlys/status/2128925339179221033) · 5 Dec 00:22 |

### Benchmarks and leaderboards
- **ARC-AGI-3: Tufa Labs won the top-score prize with 72.56%, using an agent that writes its own emulator and tests a plan before spending a move.** Yi-Chia Chen was 2nd with 71.16%. Across both competitions, 3,543 teams entered ARC-AGI-2 and 4,923 entered ARC-AGI-3. [ARC Prize analysis](https://arcprize.org/blog/arc-prize-2026-results-analysis)
- **MiniMax M4 scores 47 on the Artificial Analysis Intelligence Index, matching Kimi K3.1 Pro at less than half the cost per task.** [X post](https://x.com/ArtificialAnlys/status/2128949346867843393) · 5 Dec 01:57
- **GitHub Copilot's Copilot Fusion, which routes across model families, leads the Artificial Analysis Coding Agent Index with 60, at a third of the cost per task of Claude Opus 5.5 in Claude Code.** [X post](https://x.com/ArtificialAnlys/status/2128897423720202341) · 4 Dec 22:31
- **On-device LLMs: across 33 small models in llama.cpp, the iPhone 18 Pro generates tokens a median ~50% faster than the iPhone 17 Pro, with the same 12 GB of RAM.** [X post](https://x.com/ArtificialAnlys/status/2129013124951118239) · 5 Dec 06:10
- **Amazon's Ergo 1.0 has the highest Pass@1 among US open-weight models on Mercor's APEX-Agents (57.2%), although its confidence interval overlaps with Inkling 2 Mini, Beam and Inkling 2 Small.** [X post](https://x.com/mercor/status/2128990270062522648) · 5 Dec 04:40

### Trending repos and projects
GitHub trending was mostly repeats. @chinchoukou's 17 explainers in the window covered Claude-BugHunter, superpowers, CLI-Anything, minimind, cursor/plugins, firecrawl, openvino, last30days, stitch-skills and OpenSRE ([X post](https://x.com/chinchoukou/status/2128957570815795219), 5 Dec 02:30), and @trending_repos named mattpocock/skills (+743★ in 24h, 338,943 total) ([X post](https://x.com/trending_repos/status/2128823699214422133), 4 Dec 17:38). These are the new ones:
1. **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)** (Rust, 9,736★, Apache-2.0, +152★ today on GitHub trending). An inference engine that spreads a model across GPU, RAM and SSD so large open models run on ordinary Macs and PCs. Use it to demo a big model on a laptop with no API bill. [X post](https://x.com/HenryPengu/status/2128715956255920308) · 4 Dec 10:30
2. **[yc-software/qm](https://github.com/yc-software/qm)** (TypeScript, 16,283★, MIT, +440★ this week). A "multiplayer agent harness" for teams. Try it when your hackathon team wants to share agents instead of passing prompts around.
3. **[dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes)** (Rust, 5,244★, MIT, +481★ today). Renders video from code, one SVG tree per frame, and claims over 30x the speed of Remotion. Let an agent generate your demo video from code. [X post](https://x.com/GithubProjects/status/2128889070541799623) · 4 Dec 21:58
4. **[openfilm/openfilm](https://github.com/openfilm/openfilm)** (10,331★, MIT). Turns any coding agent into a video agent, with editors to change anything it makes. Pair it with fframes for launch videos. [X post](https://x.com/sotaintelligent/status/2128823161416208582) · 4 Dec 17:36
5. **[weave-os/router](https://github.com/weave-os/router)** (Go, 5,703★, Apache-2.0). A model router that sends each prompt to the right model in under 50 ms and claims 40–70% cost cuts after only an endpoint change. Useful when your hackathon credits are tight.
6. **[scaleapi/agentenv-framework](https://github.com/scaleapi/agentenv-framework)** (462★, Apache-2.0). Scale AI's framework for building RL environments for agents (such as Slack or Gmail clones) from versioned blocks. A way into the RL-environment work ARC Prize says a whole industry is now built around. [X post](https://x.com/issootia/status/2128900124503908766) · 4 Dec 22:41
7. **[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)** (Python, 7,245★, Apache-2.0). An autonomous red-team hacking agent. Point it only at systems you own, such as your own app before demo day.
8. **[intuit/NightFalcon](https://github.com/intuit/NightFalcon)** (17★, Apache-2.0). Agentic security review for Claude Code, Codex and Cursor. It traces flows across services and uses a second agent to challenge each finding. A post claims 87% of its flags were real bugs, which I couldn't verify. [X post](https://x.com/zyvre_ic/status/2128806681253388441) · 4 Dec 16:30
9. **[orbi-build/orbi](https://github.com/orbi-build/orbi)** (263★, AGPL-3.0). Label a GitHub issue "ai-ready" and AI writes, reviews and merges the code. Free and self-hosted. A post says it has merged 1,017 PRs on its own repo. [X post](https://x.com/RRweb3/status/2128908200208728442) · 4 Dec 23:14
10. **[evanbacon/serve-sim](https://github.com/evanbacon/serve-sim)** (2,970★, Apache-2.0). Streams a booted iOS Simulator to a browser tab at 60 FPS, so agents like Cursor or Codex can see and drive it. Handy for testing mobile apps with an agent. [X post](https://x.com/GithubProjects/status/2128956529508536735) · 5 Dec 02:26
11. **[Hao0321/Editkin](https://github.com/Hao0321/Editkin)** (TypeScript, 771★, GPL-3.0, +133★ today) and **[flyhero/antumi](https://github.com/flyhero/antumi)** (TypeScript, 900★, Apache-2.0, +151★ today). The first is a local-first video editor driven by structured AI commands. The second is a multi-agent workbench for Claude Code, Codex and Cursor that shows your quota and keeps working when it runs out.
12. **Releases:** [llama.cpp v1.1.1](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) (4 Dec 13:57) adds Qwen4-35B-A3B, Amazon Ergo and MiniCPM5 MoE, plus background tasks for the built-in shell tool in llama-server. [langchain-anthropic 1.9.0](https://github.com/langchain-ai/langchain/releases/tag/langchain-anthropic%3D%3D1.9.0) (5 Dec 02:45) adds a `stream_chunk_timeout`.

### Hackathons
Open, soonest deadline first (IST):
1. **TryHackingMe Hackathon (BuildX, on Unstop).** Free and online, for UG and PG students in teams of 1–4, with Agentic AI and Full-Stack tracks. The top 3 teams share ₹30,000 and get paid internship offers, and every participant gets $100 in Inkloom AI credits and $500 in Adaption credits. Round 1 (proposal PDF) runs **8 Dec 10:00 → 9 Dec 18:00**, and the build round closes **13 Dec 10:00**. [Unstop](https://unstop.com/hackathons/tryhackingme-hackathon-buildx-1826567)
2. **Edvinci AI Hackathon 2026.** Online and solo, for students and graduates, with problem statements revealed at kickoff (11 Dec 21:00). Prizes total ₹58,000, with ₹10,000 plus a scholarship for the winner. Register by **10 Dec 23:59**, and submissions close **13 Dec 21:00**. [Edvinci](https://www.edvinci.com/hackathons/edvinci-ai-hackathon-2026)
3. **Surakshit Bharat Innovation Challenge 2026 (BPRD).** A 36-hour, in-person AI hackathon on digital evidence analysis at Amity University, Noida, on 22–23 Dec, with prizes up to ₹1,00,000. Register by **10 Dec** (no time given; I didn't open the form). [X post](https://x.com/CDTIGHAZIABAD/status/2128708063893082328) · 4 Dec 09:58
4. **Winter Hacks (WeMakeDevs × AWS Builder Center).** Fully online across India, solo or in teams of up to 4, on a winter theme, as long as the project runs on AWS. ₹10 lakh in AWS credits across the top 8 teams, fast-track Amazon interviews for the top 10 students, and certificates for every team that submits. Runs **17–20 Dec**. [X post](https://x.com/WeMakeDevs/status/2128737413430431816) · 4 Dec 11:55
5. **ForgeHacks December 2026.** A free, week-long online AI hackathon for students 13+ worldwide, in teams of 1–4, with tracks in AI + Education, Social Good, Cybersecurity and Open Innovation. The listing says "$11,808" in prizes, but the cash portion is $0: it's all credits and memberships. Register by **19 Dec**, and submissions close **27 Dec 22:30**. [Devpost](https://forgehacks-december-2026.devpost.com/)
6. **FRONTIER//26 (LovHack).** Online and student-only, with a SPARK ideathon track and a SHIP buildathon track. No cash prize is listed. Deadline **25 Dec 10:15**. [Devpost](https://frontier26.devpost.com/)
7. **HSIL Hackathon 2027 (Harvard): "Building high-value health systems with AI".** Free, run through local hubs, solo or in teams. Apply by **30 Jan 2027** (per the post; I didn't open the hub list). [X post](https://x.com/bridge_portal/status/2128929572703867168) · 5 Dec 00:38
8. **AGENTRA 2K26.** An online, global hackathon on agentic AI and multi-agent systems, open to individuals over the age of majority (companies excluded) and organised by Innovation Hacks Global Ecosystem Pvt. Ltd. No prize amount is listed. Deadline **12 Feb 2027 23:00**. [Devpost](https://agentra-2k26.devpost.com/)

Still open from earlier briefs: Reddit Game of the Day ($35k, 8 Dec), Rack It Up (register by 9 Dec), Anna University Gemini AI Hackathon (10 Dec 09:19), Built for ChatGPT (SF, 10 Dec), lablab Agent Stack 48 (11–13 Dec, now with Wellknown, Sandcovery and Human Tech Week as partners and a new challenge, per [lablab on X](https://x.com/lablabai/status/2128804108379271412), 4 Dec 16:20), Apart Agent Attribution (submissions close 14 Dec 17:29), Merry Shipmas (12 Dec), Codegeist (22 Dec), Cloud9 × JetBrains (13 Jan), Twilio Voice AI ($30k, 26 Jan) and PICO (1 Feb).

**Winners**
- **ARC Prize 2026.** Yi-Chia Chen @ Fields Model took the ARC-AGI-2 Grand Prize (91.25%), and Tufa Labs won ARC-AGI-3 (72.56%). Further down the lists: Ravi Teja Chilakala (8th on ARC-AGI-2, 83.19%) and an honourable-mention paper from the "Null Hypothesis Enthusiasts" team on why open LLM agents fail in new environments. [ARC Prize analysis](https://arcprize.org/blog/arc-prize-2026-results-analysis)
- **H Company's London computer-use agents hackathon (with Encode Club):** 806 people applied for 80 spots, and 83 builders made 42 projects. Agent Bug Protocol won, ahead of Promise Check and Glance. [X post](https://x.com/encodeclub/status/2128892381525377134) · 4 Dec 22:11
- **SYNC, an AI-powered security workforce platform built by Algoma University students, won 1st at the Brampton AI Innovator Hackathon.** [X post](https://x.com/AlgomaU/status/2128882630594555919) · 4 Dec 21:32
- **Infraspec's hackathon winners, Venkidesh Venu and Hemant Singh, built an RCA (root-cause analysis) agent and keep "one big secret" from it.** The video and blog explain why. [X post](https://x.com/infraspecdev/status/2128776133990879621) · 4 Dec 14:29

### Student perks and credits
- **IndiaAI Fellowship 2026–27:** ₹1 lakh for UG and ₹2 lakh for PG students doing AI research projects, plus ₹1 lakh for international conferences. UG applicants must be in their final year with three AI courses done. Apply at fellowship.indiaai.gov.in by **15 Dec**. [IndiaAI on LinkedIn](https://www.linkedin.com/posts/indiaai_indiaai-aifellowship-futureskills-activity-7533093288170467329-FJiR)
- **Grok for Builders:** a program for builders, developers and open-source maintainers. Members get an Ultra subscription (Grok Build, the Grok API, Grok and Grok Bot on one usage pool), early access and a direct line to the team. Applying requires sign-in, and no deadline is stated. [Program page](https://grok.com/builders) · [Launch post](https://x.com/ericzakariasson/status/2128904992685973913) · 4 Dec 23:01
- **IBM Research Software Intern (India):** a hybrid role in Gurgaon or Bangalore, May–Aug 2027, for 2027-batch engineering and science students, working on quantum, AI agents and data systems. These details come from a post; I didn't open IBM's job page. [X post](https://x.com/gouravbht/status/2128874467451392505) · 4 Dec 21:00
- **Funded research abroad:** ETH Zurich summer research (CHF 4,000, apply by 16 Dec), a KAUST master's fellowship (tuition plus $20K a year, apply by 3 Jan) and KAUST research internships ($1,000 a month, rolling), per one round-up post. [X post](https://x.com/Trail_Builders/status/2128852081536831957) · 4 Dec 19:31
- **Hackathon freebies:** every TryHackingMe participant gets $100 in Inkloom AI credits and $500 in Adaption credits, and every ForgeHacks registrant gets 3 months of Linear Business (new customers). Both are listed above.

### Grok Bots
- **Grok for Builders is open:** tokens, early access and a direct line to the Grok team, for people building with Grok, including Grok Bot. [X post](https://x.com/ericzakariasson/status/2128904992685973913) · 4 Dec 23:01
- **"grok-bot.directory" lists 2,500 Grok Bots and 10,000 apps you can connect to them, free, built by a Grok Bot team member (per the post).** [X post](https://x.com/AnatoliKopadze/status/2128923769561571658) · 5 Dec 00:15
- **Latent Space's deep dive on Grok Bot 1.0 with Lauren Tan and Matt Palmer** covers how a team runs bots as coworkers. The most-shared line from the talk: "You can't spawn a hundred agents when you don't even trust the output of one." [Latent Space](https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/) · 4 Dec 09:46 · [X post](https://x.com/son1cat/status/2128993206608269677) · 5 Dec 04:51
- **Usage & billing now shows your usage split by Grok Bot,** which helps you find the bot that's burning through your plan. [X post](https://x.com/CarolinaDill/status/2128884243229032670) · 4 Dec 21:38
- **Grok Bot 1.7.0: a routine on your own (unshared) bot can now fill in your saved logins on the sites they're saved for, without changing what's saved.** [X post](https://x.com/superficialSI/status/2128827829940801651) · 4 Dec 17:54

### Build idea of the day
**A "post-quantum readiness" agent for ForgeHacks' AI + Cybersecurity track (submissions close 27 Dec 22:30).** Feed it a list of Indian college or public-service sites. It checks each certificate chain for the ECDSA P-256 roots and intermediates that Chrome will stop trusting on 15 March 2027, and writes a plain-language fix-it report. That's timely now that Aadhaar and NPCI are on alert and India may bring its PQC deadline forward. Run the model locally with magnitude so no site data leaves your laptop, and use weave-os/router to send routine summaries to a small model and only hard cases to a big one. Borrow NightFalcon's pattern of a second agent that argues with every finding before it goes in the report.

### What the field is arguing about
- **Is pretraining loss a useful brake on AI progress?** Kaplan says loss misses RL-driven gains and is easy to game, and that limiting it alone would push labs into riskier RL. Latent Space reads the joint OpenAI, Anthropic and MAI curve-sharing as the start of a shared pacing metric. [Latent Space](https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/) · 5 Dec 08:23
- **Who checks AI-made mathematics?** "Verification is the new bottleneck," one reader wrote of OpenAI's 175-page Poincaré preprint. Another account says OpenAI did not run the Lean check itself, which I couldn't confirm from the repo. [X post](https://x.com/Sametheus/status/2129044093376364943) · 5 Dec 08:14 · [X post](https://x.com/VibeMathLab/status/2129045772612309052) · 5 Dec 08:20
- **Was ARC-AGI-2 "really" solved?** Some are disappointed that it fell to an adapted large LLM. ARC's own analysis credits symbolic modeling and test-time program search instead. [X post](https://x.com/subcivic/status/2128981462708097147) · 5 Dec 04:05
- **Open weights, closed numbers.** Amazon says Ergo outputs 400 tokens a second, and one post cites an independent measurement of 164. Another notes Ergo still trails China's Kimi K3.1 Pro on DeepSWE (74.2 vs 77.9) on Amazon's own chart. [X post](https://x.com/In69dex/status/2128831518068154786) · 4 Dec 18:09 · [X post](https://x.com/okwps123/status/2128921593606975636) · 5 Dec 00:07

### Worth reading in full
1. [ARC Prize, "2026 Results & Analysis"](https://arcprize.org/blog/arc-prize-2026-results-analysis): the clearest account of how agents learned to adapt this year, with links to every open winning notebook.
2. [Jared Kaplan, "Measuring model capabilities for pacing the frontier"](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier): rare real data on how frontier labs track progress, and why compute counts mislead.
3. ["Did AI rediscover a cryptographic attack NSA had known since 2015?"](https://an.dywa.ng/ecc.html): one engineer's theory about the elliptic-curve advisory, useful context for the PQC scramble. ([HN, 804 pts](https://news.ycombinator.com/item?id=50762585), 4 Dec 21:30)
4. ["My OpenAI Dot made a discovery without me asking"](https://echo.ls/dots-cwc/): a short, concrete case study of an always-on agent doing real research.
5. [Noema, "Intellectual Debt After Generative AI"](https://www.noemamag.com/intellectual-debt-after-generative-ai/): what we lose when we ship working code we don't understand. ([HN, 505 pts](https://news.ycombinator.com/item?id=50757517), 4 Dec 12:54)

### Quiet accounts and what I couldn't open
- Quiet: @OpenAI, @AIatMeta and @karpathy (no posts in the window). @AnthropicAI and @GoogleDeepMind posted once each (the loss curve; DeepMind's NeurIPS schedule). @MistralAI posted two originals (Clipstral aerial search and a Crashtral demo, both already covered) plus replies. @huggingface posted one original (containers) and reposts. @_akhaliq posted two paper links (NVIDIA's AnyFlow 2.0 and USDCraft v2), @simonw three (Datasette Lite, Advent day 4), @trending_repos one and @devpost two (Deck the Pixels closes Monday). @anurag_629 posted twice; the useful one says `gemini-2.5-pro` calls now route to `gemini-3.8-flash` (per Google's changelog), so log `modelVersion`. @WeMakeDevs posted three times, all about Winter Hacks. @GithubProjects' 10 posts were mostly non-AI tools (VisiData, WSM, Maily, IKEA 3D models). No @xai, @claudeai or @deepseek_ai posts turned up in the window, and the hackathon-winners search was thin and crypto-heavy (14 matches), so I ran broader hackathon and India searches.
- Couldn't open: Reddit (r/LocalLLaMA and r/MachineLearning returned 403) and Product Hunt (403). Reuters' and Anthropic's RSS feeds returned 404. VentureBeat, Ars Technica, TLDR AI, Ben's Bites and Import AI had nothing new in the window. MLH and DoraHacks are JavaScript-only, and I didn't check Kaggle's listings. The GitHub API was rate-limited, so repo stats come from public repo pages and trending pages. I read only the README, changelog and abstract of OpenAI's Poincaré manuscripts, not the papers. I didn't open the Surakshit Bharat registration form, the HSIL hub list or IBM's job page, and the Grok for Builders application needs a sign-in.

## Archive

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
