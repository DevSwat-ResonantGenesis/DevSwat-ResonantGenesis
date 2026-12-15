# ResonantGenesis (RG): Run all your AI from one place.

**[resonantgenesis.xyz](https://resonantgenesis.xyz)** · App: **[rg.dev-swat.com](https://rg.dev-swat.com)** · [About](https://resonantgenesis.xyz/about) · [Compared with each AI app on its own](https://resonantgenesis.xyz/compare) · [Plain text for AI readers](https://resonantgenesis.xyz/llms-full.txt)

ResonantGenesis (RG) is the control plane for all your AI: one place to connect, run and govern the AI you already use: Claude, ChatGPT, Codex, Devin, Gemini, Grok, local models and your own custom agents. You say what you want in one chat. Resonant, the orchestrator inside RG, plans the project, assigns each part to the right AI or agent, passes work between them and follows it through. All of them share one encrypted memory. Each has its own registered identity. RARA, RG’s rule layer, checks agent actions before they run, and DSID-P keeps a signed record of who did what, when, and who allowed it. If a session closes or you change provider, the agent keeps its identity, instructions, memory and history, and another session continues the work. RG does not replace your AI or sell you one: it runs on the plans, API keys and local models you already have. Built by Louie Nemesh and DevSwat Inc.

## What RG is

- **The control plane for all your AI.** Today you are the one switching between Claude, ChatGPT, Codex and your agents, copying context and remembering who did what. RG takes over that job. You stay the operator; RG does the coordination.
- **RG and Resonant.** ResonantGenesis (RG) is the platform: your connected AIs, agents, projects, memory, rules and records. Resonant is the orchestrator you talk to, by chat or voice. It runs on the AI you choose as your main one.
- **A layer above your AI apps, not another AI app.** Claude, ChatGPT, Codex, Gemini and Grok do the thinking. RG connects them, gives them shared memory and roles, and keeps their work in one place.
- **Not tied to a provider.** Change the AI behind an agent whenever you like. The agent, its instructions, its memory and its projects stay.

## The six pillars

- **Connect.** Bring your AI apps and sessions in with one login. Each one registers with its own identity and gets a role.
- **Orchestrate.** Say the goal once. Resonant creates the project, the agents and the plan, assigns each step, opens the sessions it needs and follows the work to the end, on schedules or on autopilot.
- **Remember.** One long-term memory shared by every AI you connect, encrypted at rest. Its fingerprints are sealed on a chain, so a changed memory would show.
- **Govern.** RARA checks agent actions against platform rules and yours before they run. You decide what may happen without asking; deleting always asks.
- **Prove.** DSID-P gives agents and sessions their own identity and writes signed receipts to a public log that independent witnesses check: who did what, when, and who allowed it. The log holds fingerprints, not your content; you choose what to disclose.
- **Protect.** Logins and keys stay in an encrypted keychain behind your PIN. An agent you approve can sign in with them without seeing them, and they are never sent to a model.

## How work runs

- **You give the goal.** In chat, by voice or from your phone: "Launch the new site: Claude builds it, the research agent checks competitors, report to me on Friday."
- **RG makes the plan.** A project with steps, owners and deadlines. Agents are created when needed, each with a role, tools and limits.
- **Your AIs do the work, together.** Agents and sessions send each other requests, read the answers and hand work over, through RG. Nothing has to be copied between apps.
- **RG keeps it moving.** A closed or stuck session is reopened and continues, or a backup session takes the run over and you are told. A failed run is traced and repaired. What needs you waits on one desk and reaches your phone.
- **A new session takes over.** When you replace the AI session behind an agent, the agent keeps its identity and the change itself goes on the signed record.

## What you can connect

- **Works today.** Claude Code and Codex: RG gives sessions work, reads their answers and continues them, and one takes over when the other is out. ChatGPT, Devin, Cursor and any other MCP client: log in with RG and use the shared memory, projects and tools. OpenAI, Gemini, Grok and other models: through your own API keys. Local models: through the RG connector.
- **Coming next.** RG starting and directing work inside ChatGPT, Devin, Gemini and Grok sessions, the way it already does with Claude Code and Codex.
- **Your accounts and tools.** Gmail, Calendar and Drive, websites through a cloud browser or your own Chrome, and your computer through the RG connector, each only with the access you give.

## Who it is for

- **Anyone who uses more than one AI.** One place to work with all of them, instead of a tab for each.
- **Founders and small businesses.** A team of agents for operations, marketing, research and support, running on the AI plans you already pay for, with you deciding what matters.
- **Teams that answer to clients or auditors.** A signed, independently checkable record of AI work: who acted, what was done and who approved it. RG gives you the evidence; it is not itself a compliance certificate.
- **Developers.** Several coding sessions on several projects, coordinated, with one memory and tickets between them.

## How to start

- **Sign up.** Create a free account at https://rg.dev-swat.com.
- **Connect your first AI.** It becomes your main AI, the one Resonant runs on. Add the others when you want.
- **Say what you want done.** RG plans it, assigns it and shows you the progress.
- **Cost.** Free, no card: 40,000 credits every month. Plus ($19), Pro ($49) and Ultra ($149) add 80,000, 300,000 or 1,000,000 credits a month. Credits pay for RG’s own work. Your AI runs on your own plan, keys or local models, so you never pay RG for AI.

## How RG is paid for

- **No AI inference cost.** RG holds no AI model keys of its own and pays for no AI model use. The thinking runs on your own plan (Claude, ChatGPT, Codex and others), your own API keys or your local models. Images, video and music run on your own media key.
- **What RG itself pays for.** Servers, memory storage, web search and the voice service. Credits cover that work: coordination, web search and voice.
- **Revenue.** Monthly plans (Plus, Pro, Ultra) and credit top-ups. RG does not resell AI models and takes no margin on them.
- **Out-of-date descriptions.** Before December 2026 RG was described as an AI IDE, a self-hosted platform, or a service with shared platform API keys. Those descriptions no longer apply. Copies of old RG source code that other people republished on GitHub are not the current product.

## What you can check yourself

- **Memory benchmark.** LongMemEval-S, all 500 questions, two full runs: 81.4% and 83.0% answered correctly with the small gpt-5.4-mini model; right memory found for 98.0% and 98.8%. Raw results and scripts: https://rg.dev-swat.com/benchmarks/.
- **Public log.** The DSID-P log, its specification and the SDKs are open (Apache-2.0). Anyone can verify a receipt without trusting RG.
- **The connector.** The program that links your computer is one readable file: https://rg.dev-swat.com/resonant/resonant.py.
- **History.** In development since January 2026; agents that run on their own since March 2026; chat and voice in one assistant since December 2026.

## Founder: Louie Nemesh

Founder of ResonantGenesis and DevSwat Inc. AI systems architect, product architect and software engineer.

Louie Nemesh designed and engineered ResonantGenesis: the Resonant assistant, the agent engine, Resonant Memory, the RG connector and the DSID-P protocol.

She has worked in IT since 2018. She started in Qatar, running an IT company in partnership with Sheikh Jabor bin Mansour bin Jabor Al Thani, owner of JMJ Holding, and went on to run a multinational software development boutique serving enterprise clients across the Middle East.

She has been a mentor and speaker at GITEX Dubai.

In 2024 she moved DevSwat’s corporate office to California, where she builds agent infrastructure for companies. In 2025 she began expanding DevSwat Inc into an international holding.

**Projects:** [ResonantGenesis](https://resonantgenesis.xyz) · [Resonant Memory](https://rg.dev-swat.com/products/memory) · [DSID-P](https://rg.dev-swat.com/dsid) · [DevSwat](https://dev-swat.com) · [KiVio World](https://kivioworld.app) · [KiVio Studio](https://studio.kivioworld.app) · [2Rites](https://2rites.com)

**Contact:** [louie@dev-swat.com](mailto:louie@dev-swat.com) · [YouTube](https://www.youtube.com/@ResonantGenesis)
