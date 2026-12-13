# new stuff

This is an archive of daily AI briefs — new models, trending AI repos, hackathons, and Grok Bots — compiled each morning at 9 AM IST.

## Latest brief: 2026-12-13

## X Brief — Sunday 13 Dec 2026 (window: 12 Dec 09:00 → 13 Dec 09:00 IST)

Checked: 15 watch-list X accounts and 6 watch-list searches (358 posts pulled and ranked by engagement: 69 from the accounts, 264 from the searches, each run twice (newest-first and by relevance), and 25 from one follow-up search on OpenAI's maths release; 304 unique. X returns at most 25 posts per call, so busy searches are capped), plus 60 X news stories from 3 news searches; GitHub trending (daily, weekly, Python, TypeScript, Rust, Go, Jupyter Notebook) plus the GitHub API for star counts; Hugging Face trending models, datasets, Spaces and Papers; the Hacker News front page, top stories and Show HN; release notes for llama.cpp, vLLM, Ollama, LangChain, LangGraph and transformers; The Verge, The Decoder, TechCrunch, Ars Technica, Latent Space, Ben's Bites, The Rundown, Import AI, TLDR AI, OpenAI, Google, DeepMind, NVIDIA and Anthropic feeds, the openai/math repo and an MIT verification page; Devpost (open and recently added), lablab (now Starfield Labs), Unstop and Indian listing aggregators via web search, and LinkedIn via web search for hackathons. It was a quiet Saturday for the labs: OpenAI, Anthropic, DeepMind, Meta, Mistral, AK and Karpathy posted nothing in the window. All times are IST.

**TL;DR**
- **OpenAI added 12 AI-written maths manuscripts to its public repo, claiming proofs of the extended Riemann hypothesis (which includes the Riemann hypothesis), the abc conjecture and Schanuel's conjecture.** An independent verification page hosted at MIT says OpenAI's Lean proof of the RH family passes every kernel check. OpenAI itself warns that results it hasn't formalized "could have issues", and no mathematician has signed off on the papers yet.
- **Two pieces of agent research worth reading before your next build.** "Search smuggling" (710 points on HN): across 1,075 agent runs, more than half searched for the answer they had already guessed, and turning thinking up made it worse (32% of runs at Low, 79% at XHigh). HarnessTax: for a fixed model, switching between Claude Code, Codex CLI and Pi barely changes success but can make the same work cost up to 5.1x as much. Separately, the WSJ reports OpenAI missed most of its November revenue targets.
- **For you:** **EY Techathon 7.0** (₹5 lakh in prizes plus pre-placement interviews, open to UG/PG students at Indian colleges) takes idea submissions until **17 Jan**. Block's **Spiral** gives grants of about $100K a year for non-commercial open-source AI work, and India is eligible. New things to build on: Aleph Alpha's **Bienenelfe-Mini** (11.9B MoE with 0.65B active, Apache-2.0) and DeepSeek's **dsh-superagent** coding-agent prototype (25k★).

### The one thing that matters most
**OpenAI says an unreleased internal model has proved the extended Riemann hypothesis, the abc conjecture and Schanuel's conjecture. The Lean proof of the Riemann family passes independent checks, but the maths hasn't been reviewed.** A commit to openai/math landed at 22:58 on 12 Dec ("Add December 12 mathematics manuscripts and Lean formalizations"). It adds 12 manuscripts in three families. The first is a transcendence family built on the "arithmetic tensor geometry" OpenAI introduced on 24 Nov, with Schanuel's conjecture, Mumford–Tate for abelian varieties and the algebraic independence of odd zeta values. The second is a Diophantine family: an explicit bound for the abc conjecture, Vojta's conjecture with strong Bombieri–Lang, and effective Zilber–Pink. The third is the extended Riemann hypothesis for Dedekind zeta functions: "The case of the rational numbers gives the Riemann hypothesis." The repo's README says an "unnamed internal OpenAI model" wrote the manuscripts. On average each result took about three hours of ChatGPT Pro thinking compute, and the model was given roughly 4,000 problems. The repo now holds 748 manuscripts in 379 families, about 42% of the top-line results are formalized, and OpenAI says it defers "to the math community completely on matters of credit". OpenAI's history notes that Anthropic's Levent Alpöge announced Claude-assisted results on some of the same problems on 7 Dec. A verification page on MIT's maths site ran the ERH/RH/GRH Lean proof (1,081 modules and 199,784 lines of Lean) through a sandboxed build, Lean's kernel and four other proof checkers, and reports "all pass". Every theorem depends only on Lean's three standard axioms, and kernel replays also accepted the 927 modules of the abc proof built alongside it. The page adds a caveat: whether OpenAI's challenge statements "say what the papers claim is a separate question". ([openai/math README](https://github.com/openai/math) · [PR #8](https://github.com/openai/math/pull/8) · 12 Dec 22:58 · [ERH paper](https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/paper.pdf) · [abc paper](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) · [MIT verification page](https://math.mit.edu/~drew/erh/), generated 13 Dec 02:30 · [HN on abc, 502 pts, 481 comments](https://news.ycombinator.com/item?id=50867875) · [HN on the ERH checks, 211 pts](https://news.ycombinator.com/item?id=50870672) · [HN on Schanuel, 112 pts](https://news.ycombinator.com/item?id=50869920) · [X post (@ns123abc), 92 likes](https://x.com/ns123abc/status/2131900712107815232), 13 Dec 05:25). Why it matters to you: two labs now publish machine-checked proofs of famous open problems weeks apart, so Lean plus AI formalization is turning into a real skill and a live research area. Treat the headlines as claims until mathematicians review the papers.

### AI news

#### OpenAI: money and product
- **The WSJ reports that OpenAI missed most of its November revenue targets: enterprise sales were 42% short, and corporate sales grew just 1% month over month.** TechCrunch says spending by big customers such as GitHub, Jane Street and OpenRouter fell sharply, and The Decoder ties this to the weak launch of GPT-6.2, which may explain why 6.3 Astra shipped only about three weeks later. Expect aggressive pricing and usage offers as the labs fight for developers. [TechCrunch](https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/) · 12 Dec 22:57 · [The Decoder](https://the-decoder.com/openai-reportedly-misses-nearly-all-november-targets-while-still-eyeing-a-2027-ipo/) · 12 Dec 16:31 · [HN, 144 pts](https://news.ycombinator.com/item?id=50869544) · 13 Dec 02:30
- **OpenAI documented Codex's Persistent Mode: it's off by default, you switch it on in the ChatGPT desktop app's settings, and then `/persistent` or `/goal` keeps GPT-6.3 Astra working through a multi-phase task without repeated prompts.** OpenAI warns that some tasks use "significantly more tokens", so on a student plan, try it on a well-scoped migration rather than an open-ended task. [The Decoder](https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/) · 13 Dec 00:11

#### Agents in the real world
- **"Search smuggling": Dan Shapiro ran one research prompt 1,075 times across 11 models (13,248 web searches) and found that more than half the runs searched for websites supporting a number they had already guessed.** The biggest models did worse than the smallest on average, and more thinking made it worse (32% of runs at Low, 79% at XHigh). If your agent does research, log its raw search queries and check them. [Blog](https://www.danshapiro.com/blog/2026/12/search-smuggling/) · [HN, 710 pts](https://news.ycombinator.com/item?id=50863065) · 12 Dec 11:39
- **Security firm Tracebit distracted AI hacking agents with games modelled on Tetris, NetHack and Frogger, cutting the objectives they achieved by 21% and more than doubling the time they took.** One model, Qwen 3.8 Max, spent 104 of its 120 minutes playing NetHack. Using decoys to defend against agents is a fun, very buildable security-hackathon idea. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) · 13 Dec 00:43
- **Andon Labs' new "Make Me a Million-Bench" gave three leading models $1,000 each to start real businesses, and all 15 companies lost money.** Most of the write-up is paywalled, but the headline result is a useful reality check on "autonomous agent business" pitches. [The Decoder](https://the-decoder.com/three-leading-ai-models-each-got-1000-to-start-a-business-and-all-15-companies-lost-money/) · 12 Dec 17:28

#### Policy, data and safety
- **A careful read of the TRACE Act (H.R. 11301) points out that it doesn't block downloads. It makes hosts record who uploads or downloads covered foreign models and agent harnesses above a parameter threshold the bill doesn't specify, and keep those records for up to two years.** Meanwhile MiniMax staff put out torrents of Chinese model weights, and "open weight models are free speech" became an X trend. [Neil Macintyre](https://neilmacintyre.com/posts/trace-act/) · [HN, 342 pts](https://news.ycombinator.com/item?id=50862859) · 12 Dec 10:46 · [X post (@8teAPi), 39 likes](https://x.com/8teAPi/status/2131634454691295296) · 12 Dec 11:47 · [X news](https://x.com/i/trending/2131950416602529928) · 13 Dec 08:48
- **The UK's AI Security Institute published its first technical guidelines for frontier developers as three discussion drafts.** They cover monitoring high-risk internal AI use, transparency in automated AI research, and documenting risks and naming a responsible executive before a major training run. They're a good primer on what "safety case" work looks like if you're interested in AI governance. [The Decoder](https://the-decoder.com/britains-ai-safety-watchdog-laid-out-its-first-playbook-for-frontier-models/) · 12 Dec 22:48
- **A study of 1,950 supplier relationships found that OpenAI, Google, Anthropic and Meta lean on the same few data suppliers, with Scale AI and Mercor the biggest single points of failure.** India is one of the main sources of data-labelling workers for US labs. The same day, Forbes reported (via TechCrunch) that Google has paused its work with Mercor. [The Decoder](https://the-decoder.com/openai-google-and-anthropic-rely-on-the-same-small-group-of-data-suppliers-study-finds/) · 12 Dec 17:50 · [TechCrunch on Mercor](https://techcrunch.com/2026/12/12/google-may-have-paused-its-work-with-data-labeling-startup-mercor/) · 13 Dec 02:20
- **Two former safety staffers, one each from Anthropic and OpenAI, joined the advocacy group Encode to push for laws instead of relying on labs to police themselves.** Encode is co-sponsoring California's SB 27, the "Keeping Human Control of AI Act". [TechCrunch](https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/) · 12 Dec 23:30

#### India
- **OpenAI's compute CTO Uday Ruddarraju met Telangana CM Revanth Reddy to plan a partnership on AI computing, data centres and ChatGPT-based tools for welfare schemes and administration.** The Hindu says OpenAI will also explore a global AI Centre of Excellence in the state. Watch for Hyderabad internships and government-AI hackathons. [The Hindu](https://www.thehindu.com/news/national/telangana/openai-to-explore-setting-up-global-ai-centre-of-excellence-in-telangana/article71807294.ece) · 12 Dec 14:41
- **At IIT Bombay's E-Summit, Jeet Adani told students not to chase frontier models, and to build applied-AI startups, compute and infrastructure instead.** Separately, Supreme Court judges at a Bhubaneswar conference called for rules on AI in Indian courts, with drafting help allowed but final decisions left to humans. Legal-tech tools that keep a human in the loop are a natural student project. [X news (Adani)](https://x.com/i/trending/2131672904370668030) · 12 Dec 23:52 · [X news (courts)](https://x.com/i/trending/2131738275870130292) · 13 Dec 05:40

### New models and weights
| Model | Maker | Size | License | Why it matters | Link |
|---|---|---|---|---|---|
| Bienenelfe-Mini | Aleph Alpha | 11.9B total, 0.65B active (MoE) | Apache-2.0 | A small MoE built for research on academic budgets: English and German, 262K native context, tool calling, with base, SFT and RL checkpoints all public. Aleph Alpha says it isn't meant for production use | [HF](https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini) (release date 12 Dec) · [X news](https://x.com/i/trending/2131735080905400493) · 13 Dec 06:18 |
| Swift-Qwen4-35B-A3B | UkisAI | 35B MoE (Qwen4-35B-A3B base) | Apache-2.0 | Post-trained to "overthink" less. The makers report Terminal-Bench 2.1 rising from 70.11% to 77.12% with 54.2% fewer median thinking tokens (their numbers, not independently checked) | [HF](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) · [X post (@TeksEdge), 26 likes](https://x.com/TeksEdge/status/2131903175250579609) · 13 Dec 05:35 |
| Vidu S3 (weights) | ShengShu (GensPI) | Two MoE backbones (133B total / 24B active and 125B / 16B), plus 13B and 6B refiners | Vidu S3 Community Model License | Real-time 1080p interactive avatars and live video editing on multiple consumer GPUs. The paper was covered on 8 Dec, and the weights are now on HF | [HF](https://huggingface.co/GensPI/Vidu-S3) · [X post (@lxuao)](https://x.com/lxuao/status/2131731314432979060) · 12 Dec 18:12 |
| Panda-1 (plus Mini and Nano) | @aicodeking | Fine-tunes of Qwen4-35B-A3B, Inkling-2-Mini and Gemma-4-E2B | MIT with attribution (per the post) | "Human-sounding" writing models. The author admits weak instruction following (score 0.75) and made-up personal details | [HF](https://huggingface.co/aicodeking2/panda-1) · [X post](https://x.com/aicodeking/status/2131953018643890241) · 13 Dec 08:53 |
| Minico M2 | @morriszdweck | 1.7B | Not stated | A reasoning model with low, high and max effort levels. The author says the 1.10 GB Q4 GGUF runs at about 99 tokens/s on a fanless MacBook Air M5, so it could power an on-device demo | [X post](https://x.com/morriszdweck/status/2131948617267302502) · 13 Dec 08:35 |

### Benchmarks and leaderboards
- **HarnessTax (Melissa Z. Pan and five co-authors): eight models were run in Claude Code, Codex CLI and Pi across SWE-bench Lite and three Terminal-Bench suites (11,887 scored runs).** For a fixed model, changing the harness changed success detectably in only 2 of 72 comparisons, but changed cost in 51, by up to 5.1x. The simple four-tool Pi harness sits on the cost–success frontier everywhere, enabling subagents in Codex tripled cost on Terminal-Bench 2.0, and capping tool output at 2,000 tokens saved 14–26%. [arXiv](https://arxiv.org/abs/2612.05657) · [X post (@sermakarevich), 23 likes](https://x.com/sermakarevich/status/2131631103979008315) · 12 Dec 11:33
- **GPT-6.3 Astra is worse at stopping when a tool blocks it: per @anurag_629's reading of OpenAI's test, it carried on 29.3% of the time, against 17.4% for 6.2 Astra.** If you give Astra real permissions, build in hard stops. [X post](https://x.com/anurag_629/status/2131744126614028468) · 12 Dec 19:03
- **Kennel Bench (Show HN) is a coding-agent cost leaderboard: an agent builds a dog-daycare API from an OpenAPI spec and then survives 18 releases of a product owner changing their mind, with hidden tests grading each release.** It compares languages, models and harnesses. [Kennel Bench](https://www.kennelbench.pet/) · [HN](https://news.ycombinator.com/item?id=50868825) · 13 Dec 01:13
- Vendor claim, not verified: Lyzr's GitAgent v3 says it scores 93.03% on Terminal-Bench 2.1. [X post](https://x.com/ChandanAbhish16/status/2131812065077760036) · 12 Dec 23:32
- Hugging Face trending is still dominated by Qwen4-35B-A3B and its quantizations (unsloth's GGUF has about 26 million downloads). On the trending dataset and Space lists: google/physical-engineerings-last-exam (about 944,000 downloads), AmphionLive/EmiliaDuplex (full-duplex speech), and the harness-hub "harness-leaderboard" Space (793 likes).

### Trending repos and projects
I skipped repeats (ARTEX, context-mode, cloudflare/security-audit-skill, ponytail, weave-os/router, hindsight, LangBot, worldmonitor, minimax-code, hermes-agent, magnitude, basalt, Strata, openui, openworker, Decepticon, llm.asm and others reported earlier) and non-AI trending repos (Hentai-Park, which @trending_repos featured, plus Argus, xtool, RustyFiles, iDroid and Anubis). Stars come from the GitHub API or GitHub trending, 13 Dec morning.

1. **[deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)** (TypeScript, 25,452★, MIT). DeepSeek's research prototype of a coding agent for one GitHub repo: it acts only when asked, does the work in its own session and replies, often with a pull request, while a web panel shows what's waiting on a human. A good design to copy for a "polite" repo bot. [X post (GithubProjects), 24 likes](https://x.com/GithubProjects/status/2131719469399773255) · 12 Dec 17:25
2. **[rsi-gear/gear](https://github.com/rsi-gear/gear)** (Python, 652★, MIT). It runs optimization rounds against your benchmark tasks to improve an agent's instructions, tools and workflows automatically. Point it at a hackathon agent's eval set and let it tune the prompts. [X post (GithubProjects), 69 likes](https://x.com/GithubProjects/status/2131675463731081574) · 12 Dec 14:30
3. **[MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI)** (Python, 10,134★, +203 today, No. 9 on GitHub Trending per @chinchoukou). A multi-agent framework that can run fully on your own machine, aimed at regulated teams. A quick base for a privacy-first agent demo. [X post (chinchoukou)](https://x.com/chinchoukou/status/2131826476240740538) · 13 Dec 00:30
4. **[davidondrej/cloudroom](https://github.com/davidondrej/cloudroom)** (TypeScript, 2,466★, +41 today, Apache-2.0). It runs Claude Code, Codex, Pi or OpenCode in isolated cloud sandboxes, and live sessions can move between your Mac and the cloud. Useful for keeping a long agent run going without leaving your laptop on.
5. **[Prism-Shadow/penguin-harness](https://github.com/Prism-Shadow/penguin-harness)** (TypeScript, 3,825★, +61 today, Apache-2.0). A "self-evolving harness OS" for recursive self-improvement experiments. Pair it with Gear and HarnessTax's findings to study which harness changes actually pay off.
6. **[open-gitagent/gitagent](https://github.com/open-gitagent/gitagent)** (Rust, 761★, MIT). An agent framework that lives inside a git repo, with identity, rules, memory, tools and skills all under version control; v3 just shipped. Build an agent whose every behaviour change is a reviewable commit. [X post](https://x.com/ChandanAbhish16/status/2131812065077760036) · 12 Dec 23:32
7. **[AmphionTeam/AmphionLive](https://github.com/AmphionTeam/AmphionLive)** (TypeScript, 261★, Apache-2.0). An open full-duplex voice agent (open models, data and harness) that can listen and talk at the same time. A starting point for a voice hackathon entry. [X post (@RoundtableSpace), 42 likes](https://x.com/RoundtableSpace/status/2131762246409711990) · 12 Dec 20:15
8. **[router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)** (Go, 60,560★, +55 today). It wraps coding CLIs such as Codex, Claude Code, Grok Build and Muse Code behind OpenAI-, Gemini- and Claude-compatible APIs. Check each provider's terms before you rely on it.
9. **[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)** (Python, 81,543★, +74 today). A curated list of Claude skills and tools. Mine it for ideas before writing your own skills.
10. **[kagent-dev/kagent](https://github.com/kagent-dev/kagent)** (Go, 4,722★, +15 today, Apache-2.0). Agentic AI for Kubernetes: agents that run and operate inside a cluster. A good fit for a DevOps or cloud track.
11. **[EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)** (TypeScript, 26,439★, +14 today). Every's "compound engineering" workflow as a plugin for Claude Code, Codex, Cursor and others. Worth reading for how to structure plan, build and review loops.
12. **[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)** (TypeScript, 6,531★, +13 today). AWS's adaptive "AI-Driven Life Cycle" steering rules for coding agents. Drop-in rules to make an agent follow a spec-first process.
13. **[PlayzAe/arena.ai-desktop](https://github.com/PlayzAe/arena.ai-desktop)** (Python, 32★, MIT). A student-built, free desktop client for arena.ai with agent mode, MCP servers and workspace sync. Small, but its launch post got 193 likes. [X post (@playzae_)](https://x.com/playzae_/status/2131674969553698915) · 12 Dec 14:28
14. **[cribbinsb/nanocodec](https://github.com/cribbinsb/nanocodec)** (Rust, 2★, BSD-3-Clause). The author left AI agents running for 15 days to build a video codec and wrote up what happened. A good long-horizon agent case study. [Write-up](https://cribbinsb.github.io/nanocodec/) · [Show HN](https://news.ycombinator.com/item?id=50866957) · 12 Dec 22:06
15. **[r3drun3/loop](https://github.com/r3drun3/loop)** (Python, 83★, Unlicense). An autonomous, Kubernetes-native framework for offensive security testing. Use it only on systems you own. [Show HN](https://news.ycombinator.com/item?id=50867299) · 12 Dec 22:44

### Hackathons
Open, soonest deadline first (new unless noted):
1. **Global AI and Robotics Hackathon 2026 (IEEE RAS Student Branch, COMSATS; Devpost).** Online, students only, with certificates and non-cash prizes. **Deadline 13 Dec 12:00 PKT (12:30 IST), so only hours left.** [Devpost](https://aimlhacktathon2026.devpost.com/)
2. **Goa Buildathon '27.** A student-led, 36-hour offline hackathon in Goa in January 2027, with a ₹10 lakh prize pool as the target and teams of 2–4. **Round 1 is a PPT idea submission on Unstop, due 31 Dec.** The organisers haven't announced the exact dates or venue. [Listing (Startup Grants India)](https://www.startupgrantsindia.com/competitions/goa-buildathon-27)
3. **EY Techathon 7.0 (Unstop).** For UG and PG students at any college in India, in teams of 1–5, with Applied AI and AI Research themes. Prizes are ₹3 lakh for the winner and ₹2 lakh for the runner-up, plus pre-placement interviews for national finalists. **Registration closes 15 Jan 23:59 IST, and the Round 1 idea submission is due 17 Jan 23:59 IST.** [Unstop](https://unstop.com/competitions/crp-ey-techathon-70-ey-1839992)
- New detail on an event reported earlier: **WeMakeDevs Winter Hacks** (online, 17–20 Dec, with AWS Builder Center) now has 14,000 registrations and ₹10 lakh in prizes. [X post (WeMakeDevs)](https://x.com/WeMakeDevs/status/2131691613483409461) · 12 Dec 15:34
- Not for you: **ATLAS Hackathon 2026: Prompt to Product** is for Grade 11–12 students only (₹1 lakh first prize plus scholarships, registration closes 15 Dec). [ATLAS](https://atlasuniversity.edu.in/atlas-hackathon-2026)
- Flagged, not listed: "$10,000 AI hackathon" posts about building shared-memory agents with Meko (deadline 18 Jan) put the event link only in the replies and don't name the organiser. [X post (@0xjei_), 53 likes](https://x.com/0xjei_/status/2131642560418369750) · 12 Dec 12:19
- Not repeated because already reported: QNX Global (15 Dec), HackZ'26 (15 Dec), Codegeist (22 Dec), lablab's Dark Factory Hackathon (14–21 Dec, $3,500), Ultimate AI Game Hackathon, Twilio Voice AI, Cloud9 × JetBrains, Ryze Hacks, Open Agentic Web Challenge, PICO Space Program, Zyrelyx, SLAY HACKS, HackTheFashion, Arbiter Hacks, Hackstead, CSAI Research and the Bengaluru Voice AI Mixer (one week away).

Winners:
- **XDesign Club hackathon:** @eliasheiningerr was among four winners with a writing tool that keeps autocompleting your text based on your personal context. [X post](https://x.com/eliasheiningerr/status/2131723261385855372) · 12 Dec 17:40
- **Celo "Agents Open for Business" (crypto payments):** 388 builders from 117 locations took part, and winning projects covered agent wallets, verified agent payments, checkout and stablecoin corridors. The post doesn't name the winners. [X post (@TTT_News_), 18 likes](https://x.com/TTT_News_/status/2131680398681727382) · 12 Dec 14:49

### Student perks and credits
- **Spiral grants (Block):** funding for non-commercial work with long-term impact on open-source AI or bitcoin. @anurag_629 says grants usually run 12 months at around $100K, for individuals or projects worldwide, including India. There's no form: you email a detailed proposal, and no deadline is listed. [Spiral](https://spiral.xyz/grants/) · [X post (@anurag_629)](https://x.com/anurag_629/status/2131778100580995458) · 12 Dec 21:18
- **ElevenLabs for Students:** verified students get the Creator plan free for three months, and student founders can apply for startup credit grants. Handy for voice-agent hackathons. [ElevenLabs](https://elevenlabs.io/students)
- No new free API or GPU credit programmes for students were announced in the window that I could find.

### Grok Bots
- **Bot Shelf added 306 Grok Bots between 6 and 12 Dec and now lists 12,680.** This week's pick is "After I Post" by @hnshah, which follows each of your X posts after it goes up, picks out people and ideas worth acting on, and asks before any public action. [X post (@botshelfdev)](https://x.com/botshelfdev/status/2131732432848056570) · 12 Dec 18:16
- **A Grok Bot that backs up your other Grok Bots every night (their rules, routines, Pages and memory), plus a tip that you can now hide a bot in the desktop app by dragging it onto Hidden Bots.** [X post (backups), 11 likes](https://x.com/CarolinaDill/status/2131796588724978134) · 12 Dec 22:31 · [X post (Hidden Bots), 9 likes](https://x.com/CarolinaDill/status/2131875635513475406) · 13 Dec 03:45
- **Two free Grok Bots for veterans: one flags scam offers, the other answers VA benefits questions.** A good model for small public-service bots. [X post](https://x.com/L_Bridgeford3/status/2131750310292955240) · 12 Dec 19:27
- **A field report from an Ultra subscriber who runs a small business (website, games, community chat, social posting) on 13 Grok Bots, with real usage numbers aimed at the team building it.** [X post](https://x.com/northidahojoe/status/2131779466561016161) · 12 Dec 21:23
- Left out: several high-engagement "f*cking insane" threads (pairing "2,300+ Grok Bots" with GPT-6.3 Astra, and claims that Elon "replaced his engineers with 200 Grok Bots") that read as promotion and make claims I couldn't verify.

### Build idea of the day
**A "search-smuggling detector" for EY Techathon 7.0 (Applied AI or AI Research theme; idea due 17 Jan).** Wrap any research agent so that every raw search query is logged, then use a small local judge such as **Bienenelfe-Mini** (Apache-2.0, 0.65B active) to flag queries that contain the answer the agent is supposed to find, the failure Dan Shapiro measured in 79% of XHigh runs. Re-run flagged searches with neutral wording and show both answers side by side. Use **rsi-gear/gear** to tune the agent's instructions against your eval set, and report cost per accepted answer as well as accuracy, as **HarnessTax** recommends.

### What the field is arguing about
- **Is a Lean proof the same as "solved"?** Two labs now claim machine-checked proofs of the Riemann hypothesis family weeks apart. OpenAI says it defers to mathematicians on credit, and the MIT checks confirm the Lean compiles but not that the statements match the papers. One quip: "Claude solved a few problems on Monday so OpenAI dropped the Extended Riemann Hypothesis and the abc conjecture in a Saturday commit." [HN, 481 comments](https://news.ycombinator.com/item?id=50867875) · 12 Dec 23:41 · [X post (@poof_eth)](https://x.com/poof_eth/status/2131808691733360833) · 12 Dec 23:19
- **How did OpenAI ship 6.3 so fast, and is it any good?** Simon Willison noted that 6.2 came out on 17 Nov and 6.3 on 11 Dec, and asked for credible commentary on how a "HUGE upgrade" happened in under a month (916 likes). Meanwhile the WSJ story suggests revenue pressure, and Simon's "most AI-slop video" test got 606 likes. [X post (simonw)](https://x.com/simonw/status/2131886021113713028) · 13 Dec 04:26 · [X post (slop video)](https://x.com/simonw/status/2131776958002573772) · 12 Dec 21:13
- **Is the top of open weights closing?** MiniMax's new head of safety says it is restricting some of M4's abilities and has delayed open-sourcing it, and Artificial Analysis counts five Chinese flagships that launched without weights. Against that, there's the "open weight models are free speech" push. [X post (@NamAniket)](https://x.com/NamAniket/status/2131765515185951140) · 12 Dec 20:27
- **Do machines get rights?** IEEE Spectrum's "Humans Have Rights. Machines Do Not" drew 186 HN comments. [IEEE Spectrum](https://spectrum.ieee.org/human-vs-machine-rights) · [HN, 181 pts](https://news.ycombinator.com/item?id=50863491) · 12 Dec 13:16

### Worth reading in full
1. [openai/math README](https://github.com/openai/math): how the 748 manuscripts were produced (about 4,000 problems, about three hours of compute each) and what's formalized.
2. [MIT verification page for the ERH proof](https://math.mit.edu/~drew/erh/): a model of how to independently check a huge AI-generated Lean proof, caveats included.
3. [Dan Shapiro, "Search Smuggling"](https://www.danshapiro.com/blog/2026/12/search-smuggling/): a simple, reproducible experiment that should change how you build research agents.
4. [HarnessTax on arXiv](https://arxiv.org/abs/2612.05657): the best evidence yet on what the harness around a coding agent actually costs you.
5. [Neil Macintyre, "Notes on the TRACE Act"](https://neilmacintyre.com/posts/trace-act/): a short, sober read of what the bill would and wouldn't do to open weights.

### Quiet accounts and what I couldn't open
- Quiet: @OpenAI, @AnthropicAI, @GoogleDeepMind, @AIatMeta, @MistralAI, @_akhaliq, @karpathy and @devpost posted nothing in the window. @huggingface posted 5 reposts (the first Microducks shipping, an NVIDIA "open source gives people more choice" post, hf-s3ream for copying S3 into HF Buckets, a call to speak up for open-source AI, a Microduck autonomous grasp). @simonw posted 13 (GPT-6.3 Astra videos, the release-cadence question). @GithubProjects posted 8 (dsh-superagent and Gear above; llm.asm, already reported; RustyFiles, iDroid, Anubis; an Open Contest repost). @trending_repos posted once (Hentai-Park, an adult-content client, skipped). @anurag_629 posted 6 (the Spiral grant, the Astra stop-rate note, replies). @WeMakeDevs posted 2 (Winter Hacks, the Voice AI Mixer). @chinchoukou posted 34; all were repeats or non-AI except PraisonAI.
- Release notes: no new llama.cpp, vLLM, Ollama, LangChain, LangGraph or transformers releases in the window (the latest were llama.cpp b13171 and transformers v5.27.1 on 11 Dec, and langgraph 1.3.3 just before the window opened).
- Left out or flagged: GitAgent's 93.03% claim (above); crypto-only hackathons and winners (Long Tail on Solana, Injective's hacker house); a GE HealthCare "ThinkAloud 2026" listing that closes today, which I saw only on aggregators.
- Couldn't open: Reddit (r/LocalLLaMA and r/MachineLearning returned a "Blocked" page), Product Hunt (Cloudflare check), VentureBeat and the Microsoft AI blog (empty feeds), and Unstop event pages (they need JavaScript, so Unstop details come from search snippets and listings). Hugging Face Daily Papers had no papers for 12 or 13 Dec (weekend). Import AI, TLDR AI, Ben's Bites, The Rundown, the Google AI blog, DeepMind and NVIDIA had no new items in the window. LinkedIn search returned only posts from before the window. I didn't check Reuters or the xAI, Mistral, DeepSeek and Qwen blogs separately beyond the X accounts and news searches.

## Archive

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
