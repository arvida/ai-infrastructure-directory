<a href="https://infrabase.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo.png" alt="Infrabase" width="240">
  </picture>
</a>

# AI Infrastructure Directory

A directory of 576 AI infrastructure tools: inference APIs, vector databases, agent frameworks, observability, fine-tuning, audio, and more. Every entry is reviewed and maintained by hand.

Data from [infrabase.ai](https://infrabase.ai), where each tool has a detail page with pricing, compliance data, and alternatives. Licensed [CC-BY-4.0](LICENSE).

⭐ If you find this list useful, star the repo so other developers can find it too.

*Updated 2027-01-01. Missing a tool? Open a PR or use the [submit form](https://infrabase.ai/submit), see [Contributing](#contributing).*

## Contents

- [🕵️‍♀️ Agents](#agents) (152)
- [🔊 Audio](#audio) (43)
- [🧠 Fine-tuning](#fine-tuning) (26)
- [🏗️ Frameworks & Stacks](#frameworks--stacks) (56)
- [🤖 Inference APIs](#inference-apis) (220)
- [🎬 Media Generation](#media-generation) (20)
- [📊 Observability & Analytics](#observability--analytics) (78)
- [✍️ Prompt engineering](#prompt-engineering) (12)
- [🗄️ Vector databases](#vector-databases) (28)
- [EU-headquartered providers](#eu-headquartered-providers)

## Contributing

- **Add a tool:** open a PR that adds a line to the right category, or use the [submit form](https://infrabase.ai/submit) on infrabase.ai. Each tool is checked against its own site before it goes in. Accepted tools are listed on infrabase.ai and appear here with the next update.
- **Fix an error:** open a PR or an issue. The fix is checked against the tool's own site, made on infrabase.ai and carried here with the next update.

## 🕵️‍♀️ Agents

AI agents are LLM applications designed to perform tasks independently or alongside other AIs and humans. They range from simple functions like web searches to complex ones like building web applications and conducting research. Here you find frameworks for building agents, platforms for deploying and hosting them, and tools for orchestrating agent workflows. [Browse with filters on infrabase.ai](https://infrabase.ai/agents)

- [402cron](https://402cron.com) - Scheduled, signed HTTP delivery for autonomous agents, paid per attempt with x402
- [ACK](https://ack.now/) - Email inboxes for AI agents: receive, reply in thread and draft for approval over a REST API or MCP
- [AG2](https://www.ag2.ai) - Community-driven multi-agent framework forked from AutoGen with backward-compatible API
- [Agent Barn](https://agentbarn.dev) - Open-source control plane that runs OpenClaw and Hermes agents on your own Kubernetes, reached from Slack and Teams
- [Agentivity](https://www.agentivity.io) - No-code platform to build AI agents, agent teams and workflows, hosted or self-hosted under the Elastic License
- [AgentMail](https://www.agentmail.to) - Email inbox API for AI agents: each agent gets its own address to send, receive and reply
- [AgentOps](https://www.agentops.ai/) - Build compliant AI agents with observability, evals, and replay analytics
- [AgentsKit](https://www.agentskit.io) - Open-source TypeScript ecosystem for building, distributing and operating AI agents without provider lock-in
- [AgentVM](https://agentvm.sh/) - Managed Linux machines for AI agents, with SSH, persistent storage and spend limits set before launch
- [AgentWorks](https://agent-works.ai) - EU-hosted AI workspace with multi-model chat, agents and workflows for business teams
- [AGNT](https://agnt.gg) - Local-first desktop workspace for building and running agents, with visual workflows, memory and MCP connections
- [Aident Loadout](https://aident.ai) - MCP access to 1,000+ apps for AI agents, with a credential vault and an audit trail
- [Anchor Browser](https://anchorbrowser.io) - Cloud Chromium for browser agents, with repeatable task runs that call AI only when a step needs it
- [Anyway](https://anyway.sh/agents) - Agent wallets with server-side spending caps that pay for APIs per call over x402
- [API.market MCP Gateway](https://api.market/mcp) - Hosted MCP server that lets AI agents search, inspect and call APIs from the API.market catalogue
- [Arcmira](https://arcmira.com) - Search API and MCP server over YouTube and podcast transcripts, with timestamps, speakers and sponsor reads
- [AutoGen](https://microsoft.github.io/autogen/) - Microsoft's multi-agent framework, in maintenance mode since 2026; Microsoft points new projects to Agent Framework
- [BenchGen](https://benchgen.com) - Simulated environments for benchmarking AI agents on multi-step tasks, with trajectory-level scoring
- [Bird Mailbox API](https://bird.com/en-gb/mailbox-api) - Inbox API for AI agents: claim an @inbox.ai or custom-domain address in one call and answer from code
- [BlinkVM](https://blinkvm.dev/) - MicroVM sandboxes for AI agents, billed per second, with an open-source engine you can self-host
- [Bowmark](https://bowmark.ai) - MCP server that turns websites into typed functions AI agents call to read data and take actions
- [Box by Simular](https://box.simular.ai) - Cloud Linux desktop with Chrome and a shell that any AI agent can use as a remote MCP server
- [boxfork](https://boxfork.dev) - Open-source, self-hosted sandboxes for AI agents that you can snapshot and fork, on CPU or GPU
- [Brethof Keel](https://brethof.com/keel/) - Self-hosted memory that shares rules, decisions and session history across your AI agent apps
- [Brewser](https://brewser.ai) - A browser on your own server that AI agents drive over MCP, with a link to take over for logins and codes
- [Browsa](https://browsa.io) - Cloud browsers for AI agents, driven with Playwright, Puppeteer or MCP, or by a plain-language task that returns JSON
- [Browser Use](https://browser-use.com) - Open-source library and hosted cloud browsers that let AI agents automate websites
- [Browserbase](https://www.browserbase.com) - Cloud browser infrastructure for AI agents with stealth mode, proxies, and session management
- [Burr](https://burr.apache.org/) - Build stateful AI agents and applications as state machines, with a built-in tracing UI
- [Catena](https://catena.com) - Governance and banking for AI agents: per-agent identities, spending policies, approvals and an audit trail
- [ChatBotKit](https://chatbotkit.com) - Platform for building AI agents and deploying them across web, Slack, Discord, WhatsApp, and Telegram
- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) - Build production agents with the same tools and agent loop that power Claude Code
- [Clear Ideas Agent Runtime](https://agent-runtime.clearideas.com/) - Open-source harness that runs YAML-defined agents inside your own application, with checkpoints and approvals
- [Cloudbrowser](https://cloudbrowser.tv) - Persistent Chrome cloud browsers for AI agents, controlled over CDP or a REST API
- [CloudPloy](https://cloudploy.com) - MCP server that lets a coding agent deploy apps to your own servers or cloud account
- [Clousd](https://clousd.com) - Cloud Android phones that AI agents control through an API, Python SDK or MCP server
- [Composio](https://composio.dev) - Tool integration platform connecting AI agents to 1,000+ apps with managed auth and execution
- [CrewAI](https://www.crewai.com/) - Framework for orchestrating role-playing, autonomous AI agents
- [Crossmint](https://www.crossmint.com/solutions/agentic-payments) - Agent wallets, virtual cards with spend limits and a checkout API for AI agents paying in fiat or stablecoins
- [DataRoute](https://dataroute.dev) - Public social, search and web-capture data for agents over REST and MCP, billed only on successful calls
- [Dead Simple Email](https://deadsimple.email) - Email inboxes for AI agents by API, with webhooks, IMAP, an MCP server and prompt-injection scanning
- [Deck](https://www.deck.co) - Agents that sign in to websites without an API to fetch documents, submit forms and pay bills
- [Desearch](https://desearch.ai) - Web, social and people search API for AI agents, with page extraction
- [Dust](https://dust.tt) - The operating system for AI agents
- [E2B](https://e2b.dev) - Open-source cloud sandboxes for running AI-generated code securely in Firecracker microVMs
- [easi.run](https://easi.run) - Self-hosted Chrome sessions for AI agents over MCP, with live view and one-click human takeover
- [ego lite](https://lite.ego.app/) - Chromium browser built for humans and AI agents to browse in parallel through isolated Spaces
- [Email for Agents](https://emailforagents.ai) - Email inboxes for the AI agents you already run, over remote MCP or REST, with human approval before sending
- [Emisar](https://emisar.dev) - Gateway that gives AI agents approved, audited actions on production infrastructure over CLI or MCP
- [ERIUS PHONE](https://eriusphone.com) - Real Android phones in the cloud for AI agents, driven over an HTTP API and MCP
- [ESNC](https://esnc.me) - One API and remote MCP server for agent sandboxes, cloud browsers and desktop VMs, billed per call
- [Eurobase Sandboxes](https://eurobase.dev/products/sandboxes) - Virtual machines in Europe where coding agents work on your repository and open pull requests
- [FalsifyLab](https://falsifylab.com/) - MCP server giving AI agents live financial and on-chain data tools
- [Farlook](https://farlook.dev) - Web search, extraction and crawling API for AI agents, with page monitoring and research reports
- [Firecrawl](https://www.firecrawl.dev) - Search and scrape API that turns web pages into Markdown or JSON for AI agents
- [Fixie](https://www.fixie.ai/) - The fastest way to build conversational AI agents
- [Google ADK](https://google.github.io/adk-docs/) - Open-source agent development kit from Google for building multi-agent systems
- [gpyou](https://gpyou.ai) - Infrastructure for AI agents: Linux desktops, inboxes, GPUs and an EU model gateway, with spend limits per agent
- [Graphon](https://graphon.ai) - Storage, search and cited answers over your documents, audio and video, as memory for AI agents
- [Hamster](https://tryhamster.dev) - Shared workspace and MCP knowledge graph that a product team and its coding agents work from
- [Heaven](https://heaven.dev) - Fast, cheap, reliable sandboxes for agents
- [Hostinger Agentic Mail](https://www.hostinger.com/agentic-mail) - Domain mailboxes for AI agents with a REST API, instant webhooks and an MCP server
- [Hubzoid](https://hubzoid.com) - Open-source hub that turns a folder of knowledge, rules and tools into a shared team agent
- [Hyperbrowser](https://www.hyperbrowser.ai) - Cloud browsers, sandboxes and web data APIs for AI agents, on one credit balance
- [Kernel](https://www.kernel.sh) - Open-source cloud browsers for web agents, billed by memory used, with nothing charged while idle
- [klarbase](https://klarbase.app) - MCP server that gives a team's AI tools one shared log of confirmed decisions, in the cloud or self-hosted
- [kosa8](https://kosa8.com) - MicroVM sandboxes for AI agents with checkpoints, forks, a host-side key broker and a hash-chained audit log
- [Kuasar Sandbox](https://github.com/kuasar-sandbox/kuasar-sandbox) - Self-hosted MicroVM sandboxes for AI agents with an E2B-compatible API and pause/resume
- [Laminar](https://laminar.sh) - Open-source agent observability with traces, failure detection and evals
- [Langdock](https://www.langdock.com) - GDPR-compliant enterprise AI platform with multi-LLM access and agents
- [LangGraph](https://www.langchain.com/langgraph) - Low-level framework for building stateful, long-running AI agents with graph-based orchestration
- [Langroid](https://langroid.github.io/langroid/) - Multi-agent LLM framework using message-based task delegation inspired by the Actor model
- [Letta](https://www.letta.com) - Framework for building stateful AI agents with persistent memory, formerly MemGPT
- [LiveKit Agents](https://docs.livekit.io/agents/) - Open-source framework for building real-time voice and multimodal AI agents over WebRTC
- [Lizard](https://lizard.build) - Firecracker microVM sandboxes for AI agents and CI runners, billed per second with unlimited free starts
- [Lobu](https://lobu.ai) - Open-source context layer where AI agents share company records, memory and approval rules
- [Locus](https://paywithlocus.com) - One balance for 17,900+ agent tools, billed to each of your customers with your markup and per-key budgets
- [looot](https://looot.ai) - One key and one prepaid balance for an AI agent to call 90+ data providers per call, priced before each run
- [Lumbox](https://lumbox.co) - Inboxes for AI agents that parse, thread and act on mail, including login codes and magic links
- [LumiCloud](https://lumicloud.ai) - E2B-compatible sandboxes for AI agents, billed per second of vCPU and memory
- [Macswarm](https://macswarm.com) - Hosted macOS Pods with Xcode and iOS Simulators where Claude Code and Codex agents build and test apps
- [Mastra](https://mastra.ai) - TypeScript-first AI framework for building agents, RAG pipelines, and workflows
- [Mem0](https://mem0.ai) - Open-source memory layer that stores user context and returns it to AI agents and apps across sessions
- [MemorySync](https://memorysync.io) - Hosted memory layer for AI agents, with a free plan and APIs, SDKs and an MCP server
- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/) - Build agents and graph-based multi-agent workflows in .NET and Python
- [MMW](https://mmwhub.tech) - Hosted project memory that ChatGPT, Codex, Claude Code and other MCP clients save to and search
- [Mobilebox](https://mobilebox.dev) - Cloud Android phones and iPhones for AI agents over MCP or REST, from $0.01 a minute
- [Monid](https://monid.ai) - One balance for AI agents to find, compare and pay for 5,200+ tools and APIs per call, over MCP, CLI or a skill
- [MPP (Machine Payments Protocol)](https://mpp.dev) - Open HTTP 402 payment protocol from Stripe and Tempo, extensible to stablecoins, cards and Lightning
- [Myra AI Workspace](https://www.myrasecurity.com/en/ai-workspace/) - AI gateway and team workspace on German-operated infrastructure, with PII masking
- [n8n](https://n8n.io) - AI workflow automation with 400+ integrations and native AI agents
- [Natural](https://www.natural.com) - Payments API built for AI agents: insured wallets, payments to agents, people and businesses, ACH and wires
- [Nevermined](https://nevermined.ai) - Spend mandates for AI agents: set an amount, expiry and purchase count, then let agents pay for services per call
- [NovaCortex](https://novacortex.dev) - Self-hosted memory layer for AI agents with an MCP server, typed memories and a portable export format
- [Nuntly](https://nuntly.com/features/ai-agents) - Email inboxes for AI agents with structured JSON payloads, thread context, agent memory and a Reply API
- [Nylas Agent Accounts](https://www.nylas.com/products/agent-accounts) - Hosted email and calendar identities for AI agents, created and controlled through the Nylas API
- [OneClickClaw](https://oneclickclaw.io) - Managed OpenClaw and Hermes Agent hosting on a dedicated EU server per customer, set up in about 15 minutes
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) - Official OpenAI framework for building production AI agents with tool use and guardrails
- [OpenMail](https://openmail.sh) - EU-hosted email inboxes for AI agents, with replies pushed over webhook or WebSocket
- [Openspender](https://openspender.com) - Payment router for AI agents: pay per request across LLM APIs and tools from a self-custodial wallet
- [Outcrawl](https://outcrawl.ai) - Scrape, search and cloud browser API for AI agents
- [PageFacet](https://pagefacet.dev/) - Web data API that returns Markdown, screenshots, design tokens and JSON from a public URL
- [past.dev](https://past.dev) - Context and memory API that captures work history and serves it back to agents over REST and MCP
- [PC Place](https://pc.place) - Always-on Linux PCs for AI agents, with GPUs by the job, a watchable desktop and E2B-compatible SDKs
- [Phinite AI](https://www.phinite.ai) - Platform to build, run, trace and govern AI agents inside business processes, with a Python tool studio
- [Phonebox](https://phonebox.dev) - Cloud Android phones that AI agents start, read and control over MCP, a CLI, an SDK or REST
- [Postfleet](https://postfleet.ai/) - Email inboxes for AI agents that screen inbound mail for prompt injection and return it as JSON
- [PrivateClawd](https://privateclawd.com) - Managed cloud hosting for OpenClaw AI agents with dedicated VMs, browser automation, and messaging integrations
- [PromptLeo](https://promptleo.com/) - No-code AI digital employees (Support, SDR, Research, Ops) built on open agent models, EU-hosted
- [PuppyOne](https://www.puppyone.ai) - Git-versioned context drive for AI agents, with per-agent scoped access over MCP, CLI, Git and SSH
- [Pydantic AI](https://ai.pydantic.dev) - Type-safe Python agent framework with Pydantic validation, tool calling, and dependency injection
- [Rasa](https://rasa.com) - Conversational AI platform for building enterprise AI agents
- [Roomier](https://roomier.dev) - Cloud computers where coding agents run tests, check pages and prove a fix, plus whole Mac minis by the day
- [RunSeal](https://runseal.tech/) - Open-source sandbox for agent code that returns a verifiable receipt of code, inputs and outputs for every run
- [Runtime Cloud](https://withruntime.com) - Sandboxes, web services, CI runners and browsers for code and AI agents, billed per active vCPU-hour
- [Samtal](https://samtal.moln.ai) - Swedish-hosted voice AI API with TTS, ASR, voice cloning, and conversational agents. ElevenLabs-compatible
- [Sanbox](https://sanbox.cloud) - Persistent cloud computers for AI agents that keep files, packages, browser sessions and services between runs
- [SandBase Harness](https://github.com/sandbaseai/sandbase-harness) - Local-first, self-hosted runtime for auditable AI agent sessions
- [Sandbox0](https://sandbox0.ai) - Cloud sandboxes for AI agents that keep their whole filesystem between runs
- [SandMail](https://sandmail.dev) - Email inboxes for AI agents over one API, with verification codes extracted and threaded replies
- [Sandscale](https://sandscale.dev) - Isolated Firecracker microVMs for AI agents: sandboxes, persistent workspaces and build hosts behind one API
- [Sapiom](https://sapiom.ai) - Card vault and spending rules that let AI agents buy online and pay for APIs for each of a platform's users
- [Scrape.ly](https://scrape.ly) - Web scraping platform with 982 ready-made scrapers and a cloud runtime, reachable by API, SDKs, CLI and MCP
- [Scrappy](https://scrappy.gg) - Cloud Chrome sessions for AI agents on residential IPs, driven over REST or MCP
- [screenpipe](https://screenpipe.com) - Local-first screen and audio capture that gives AI agents searchable memory of your work
- [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/) - Microsoft's SDK for building and orchestrating AI agents in .NET, Python, and Java
- [Skyfire](https://skyfire.xyz) - Verified identity and payment tokens for AI agents, for website access, log-in and checkout
- [Skyvern](https://www.skyvern.com) - Open-source browser agent that logs in, fills forms and downloads files on websites with no API
- [SLNG](https://slng.ai) - Voice agent infrastructure that routes across STT, TTS and LLM providers with region-pinned execution
- [Smolagents](https://huggingface.co/docs/smolagents) - Lightweight Python agent framework from Hugging Face where agents write Python code instead of JSON tool calls
- [Smritium](https://smritium.ai) - Local-first, open-source memory for AI agents with cited answers over a CLI, MCP server or local HTTP API
- [Solari](https://www.getsolari.com) - Cloud browsers, code sandboxes and Linux desktops for AI agents behind one API
- [SpecStream](https://specstream.ai) - Web search and page extraction API for agents, with sources on every answer
- [Stagehand](https://www.stagehand.dev) - AI-powered browser automation framework with natural language actions, extraction, and observation
- [StaticBox](https://staticbox.co/?ref=infrabase) - Hosted Chrome for AI agents that keeps your logins, with a password and 2FA vault and live take-over
- [Steel](https://steel.dev) - Open-source cloud browsers for AI agents, billed per browser hour, with proxies and CAPTCHA solving
- [Superagent](https://superagent.sh/) - Prototype and deploy agents powered by large language models
- [Superaligned](https://superaligned.to) - Open-source memory layer that gives Claude Code, Codex, Cursor and other MCP clients the same long-term memory
- [Switch AI](https://www.switchagents.ai) - Run AI agents from any vendor alongside your team in Slack, Teams or Discord, then test and cost them
- [TestMu AI Browser Cloud](https://www.testmuai.com/browser-cloud/) - Real Chrome sessions in the cloud for AI agents, with a localhost tunnel and full session replay
- [TestMu Embody](https://www.testmuai.com/embody/) - Agent sandbox with Linux and macOS machines, real iPhones and Android phones, and a cloud Chrome behind one MCP server
- [TinyFish](https://www.tinyfish.ai) - Search, fetch, cloud browser and web agent APIs that give AI agents the live web
- [Tura](https://turaai.net/) - Open-source local coding agent that turns intent into verified repository changes
- [Ujex](https://ujex.dev) - Verified identities, expiring mandates, human countersignature and tamper-evident evidence for AI agents
- [ValorBrain](https://valorbrain.com.br) - Hosted MCP memory that keeps a team's decisions and handoffs when the agent or model changes
- [VaxVoIP Agent AI SDK](https://www.vaxvoip.com/agent-ai-sdk) - SIP-to-OpenAI Realtime gateway SDK for building voice agents on SIP servers and IP-PBX systems
- [Web Search MCP](https://websearch-mcp.com) - Web search API and MCP server for agents: ranked results by country and date, plus any page as Markdown
- [Webclaw](https://webclaw.io) - Web scraping API that turns any URL into clean Markdown or JSON for LLMs, with an open-source Rust core and MCP server
- [WebCrawlerAPI](https://webcrawlerapi.com) - Crawl and scrape API that turns websites into clean Markdown, HTML or links for AI agents and LLMs
- [x402](https://www.x402.org) - Open protocol for paying per request over HTTP 402, used by AI agents to pay APIs in stablecoins
- [ZeroLog](https://zerolog.ch/swiss-ai-workspace) - Hosted Linux containers for AI coding agents, with Claude Code, Codex and open-weight models in one workspace
- [Zoho AgentInbox](https://www.zoho.com/agentinbox/) - Email infrastructure for AI agents: a permanent address, scoped credentials and an audit trail per agent

## 🔊 Audio

Generative AI audio models create realistic text-to-speech voices and music, offering a human touch to applications and enabling accessibility, as well as enriching user experiences with audio interactions. [Browse with filters on infrabase.ai](https://infrabase.ai/audio)

- [60db](https://60db.ai) - Text-to-speech, speech-to-text and voice cloning APIs on one credit balance, with a free monthly allowance
- [AssemblyAI](https://www.assemblyai.com) - Speech-to-text APIs with audio intelligence, speaker diarization, and real-time streaming
- [Bland AI](https://www.bland.ai) - Voice agent platform for high-volume inbound and outbound phone calls
- [Cartesia](https://cartesia.ai) - Real-time voice AI with ultra-low latency text-to-speech and voice cloning in 40+ languages
- [Cekura](https://cekura.ai) - Testing and monitoring platform for AI voice and chat agents
- [Deepgram](https://deepgram.com/) - Build Voice AI into your apps
- [Eleven Labs](https://elevenlabs.io/) - Natural Text to Speech & AI Voice Generator
- [Fish Audio](https://fish.audio) - Text-to-speech and voice cloning API, with Fish Speech weights published under a research licence
- [Giggy](https://giggy.ai) - Text-to-speech and speech-to-text API with free voice cloning, billed per character from $0.60 per 1M
- [Gladia](https://www.gladia.io) - Fast speech-to-text API with real-time transcription and speaker diarization
- [Gradium](https://gradium.ai) - Text-to-speech, speech-to-text and voice translation API from a Paris-based voice AI company
- [Hume AI](https://www.hume.ai) - Audio decision model: ask questions about a recording, get a probability for each answer
- [Inworld AI](https://inworld.ai) - Text-to-speech and speech-to-text APIs for real-time voice apps, with open-model LLM inference
- [JOBE Vox](https://vox.jobe.works/) - Batch transcription API that returns speaker-labelled, timestamped transcripts from an audio URL
- [KugelAudio](https://www.kugelaudio.com) - Text to speech, speech to text and noise removal for voice agents, built and hosted in Europe
- [LemonFox](https://lemonfox.ai) - Affordable speech-to-text and text-to-speech API with 100+ language support
- [LiveKit Agents](https://docs.livekit.io/agents/) - Open-source framework for building real-time voice and multimodal AI agents over WebRTC
- [LMNT](https://www.lmnt.com) - Low-latency text-to-speech API that has shut down (September 2026). See alternatives for text-to-speech
- [Munsit](https://www.munsit.com) - Arabic speech-to-text and text-to-speech APIs with dialect support and on-premises deployment
- [Murf AI](https://murf.ai/api) - Text-to-speech and streaming speech-to-text APIs for voice agents: Falcon TTS, Finch STT and 150+ voices
- [MusicGPT](https://musicgpt.com/api) - AI audio API for generating songs, speech, and sound, with stem splitting, voice conversion, and mastering
- [Neume](https://neume.io/agents) - Music API for AI agents: sign up, pay and make songs over MCP
- [OpenAI](https://openai.com/product) - API access to GPT-6 text models plus image, realtime audio and transcription models
- [Phonic](https://phonic.ai) - Speech-to-speech model and API for building real-time voice agents
- [PlayHT](https://web.archive.org/web/20250701001925/https://play.ht/) - AI voice generator acquired by Meta (July 2025) and shut down (December 2025). See alternatives for text-to-speech
- [Ramsa Speech](https://ramsaspeech.ai) - Emirati Arabic text-to-speech with real-time streaming for AI agents, IVR and voice-over
- [Respeecher](https://www.respeecher.com) - Real-time text-to-speech API plus speech-to-speech voice conversion, with licensed voices
- [Retell AI](https://www.retellai.com) - Voice agent platform for phone calls, billed per minute with no subscription
- [Rime AI](https://rime.ai) - Real-time text-to-speech API with 500+ voices, streaming over HTTP or WebSocket, in the cloud or on-premise
- [Samtal](https://samtal.moln.ai) - Swedish-hosted voice AI API with TTS, ASR, voice cloning, and conversational agents. ElevenLabs-compatible
- [SLNG](https://slng.ai) - Voice agent infrastructure that routes across STT, TTS and LLM providers with region-pinned execution
- [Smallest.ai](https://smallest.ai) - Own text-to-speech and speech-to-text models plus voice agents, with on-premise options
- [Sonilo](https://sonilo.com) - Licensed music and sound effects for video, over an API
- [Soniox](https://soniox.com) - Speech-to-text API for real-time and file transcription, with token-based pricing and text-to-speech
- [SpeechifyAI](https://speechify.ai) - Text-to-speech API with streaming, voice cloning and 48 languages on Simba 3.5
- [Speechmatics](https://www.speechmatics.com) - Enterprise speech-to-text API supporting 55+ languages with high accuracy
- [Suno](https://www.suno.ai/) - Make a song with Suno
- [Telnyx](https://telnyx.com) - OpenAI-compatible inference for open models on GPUs Telnyx owns, next to its voice AI and telephony APIs
- [Tencent RTC Conversational AI](https://trtc.io/solutions/conversational-ai) - Voice agent layer on Tencent RTC with built-in speech recognition, interruption handling and your choice of LLM and TTS
- [Vapi](https://vapi.ai) - Developer platform for building, testing and running voice agents over phone and web calls
- [VaxVoIP Agent AI SDK](https://www.vaxvoip.com/agent-ai-sdk) - SIP-to-OpenAI Realtime gateway SDK for building voice agents on SIP servers and IP-PBX systems
- [Voice Infra by Mirai Minds](https://voice.miraiminds.co) - AI phone agents in 10 Indian languages, on its own speech-to-text, text-to-speech and language models
- [VoxCPM](https://github.com/OpenBMB/VoxCPM) - Tokenizer-free open-source text-to-speech with voice cloning across 30 languages

## 🧠 Fine-tuning

Fine-tuning AI models involves adjusting the parameters of a pre-trained model to perform better on a specific task or dataset. This process allows the model to adapt its learned knowledge to new, related problems, enhancing its accuracy and effectiveness for specialized applications. [Browse with filters on infrabase.ai](https://infrabase.ai/fine-tuning)

- [Adaption AutoScientist](https://adaptionlabs.ai/auto-scientist) - Automates model training: co-optimizes your data and training recipe until the model reaches the outcome you set
- [Amazon Bedrock](https://aws.amazon.com/bedrock/) - Managed API access to foundation models on AWS with built-in fine-tuning and agent tooling
- [Anyscale](https://www.anyscale.com/) - Fast, cost-efficient, serverless APIs for LLM Serving and Fine Tuning
- [Applied Compute](https://www.appliedcompute.com) - Custom model training and inference: train open models on your data and evals, serve them serverless or in your VPC
- [Axolotl](https://axolotl.ai) - Open-source toolkit for fine-tuning LLMs with a single YAML config across the full training pipeline
- [fal](https://fal.ai/) - Build the next generation of creativity with fal. Lightning fast inference
- [FinetuneDB](https://finetunedb.com/) - Capture production data, evaluate outputs collaboratively, and fine-tune your LLM's performance
- [Hugging Face](https://huggingface.co) - The open-source AI platform with 500K+ models, inference endpoints, and fine-tuning tools
- [Klu](https://klu.ai/) - Collaborate on prompts, evaluate, and optimize LLM-powered Apps with Klu
- [Kontinent](https://kontinent.ai/en/) - EU-resident OpenAI-compatible API that routes across European model providers, plus post-training on your data
- [LangSmith](https://www.langchain.com/langsmith) - LangSmith is a unified DevOps platform for developing, collaborating, testing, deploying, and monitoring LLM applications
- [LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) - Open-source fine-tuning framework for 100+ LLMs with a web UI
- [Logits](https://logits.com) - Post-training for open models and an OpenAI-compatible inference API for Kimi K3.1 Pro and DeepSeek V4.1 Flash
- [Ludwig](https://ludwig.ai) - Declarative deep learning framework for building and fine-tuning models with YAML configuration
- [Modal](https://modal.com/) - Run generative AI models, large-scale batch jobs, job queues, and much more
- [OpenAI](https://openai.com/product) - API access to GPT-6 text models plus image, realtime audio and transcription models
- [OpenPond](https://openpond.ai) - Managed SFT and GRPO fine-tuning of open models on LoRA adapters, with held-out evaluation and serving
- [OVHcloud AI](https://www.ovhcloud.com/en/public-cloud/ai-machine-learning/) - European cloud provider with AI inference, training, and deployment services
- [Patronus AI](https://www.patronus.ai/) - Training data and simulated environments for frontier AI
- [Prem AI](https://www.premai.io/studio) - Fine-tune and deploy LLMs on your own infrastructure with full data sovereignty
- [Prime Intellect](https://www.primeintellect.ai) - Train, serve and improve open models on one stack, with a per-token API and GPU rental
- [Replicate](https://replicate.com/) - Run and fine-tune open-source models. Deploy custom models at scale. All with one line of code
- [Together AI](https://www.together.ai/) - The fastest cloud platform for building and running generative AI
- [torchtune](https://github.com/pytorch/torchtune) - PyTorch-native fine-tuning library from Meta, no longer actively maintained (development wound down in 2025)
- [TRL](https://huggingface.co/docs/trl) - Hugging Face library for training language models with RLHF, SFT, and DPO
- [Unsloth](https://unsloth.ai) - Fine-tune LLMs up to 30x faster with 90% less memory usage

## 🏗️ Frameworks & Stacks

The tools and frameworks providing the foundation for AI development offer practical solutions for constructing and deploying AI applications. They facilitate the use of collective research, knowledge, and experience in the field of AI solution development. [Browse with filters on infrabase.ai](https://infrabase.ai/frameworks-stacks)

- [9RouterX](https://9routerx.yanstd.dev) - Self-hosted LLM gateway in one Go binary, with failover across providers and per-key budgets
- [AgentsKit](https://www.agentskit.io) - Open-source TypeScript ecosystem for building, distributing and operating AI agents without provider lock-in
- [Agno (formerly phidata)](https://www.agno.com/) - Open-source framework and runtime for building agents and serving them as your own agent platform
- [AGNT](https://agnt.gg) - Local-first desktop workspace for building and running agents, with visual workflows, memory and MCP connections
- [Anycloud](https://anycloud.sh/) - CLI and Python SDK for running AI jobs, services and VMs across your own AWS, Azure, GCP, Lambda and Vast accounts
- [Atomic Chat](https://atomic.chat) - Open-source local AI chat app for running open-weight models on desktop and mobile
- [AX Engine](https://ax-engine.app) - Open-source local inference runtime for Apple Silicon, with a macOS app, OpenAI-compatible server and MTP decoding
- [Burr](https://burr.apache.org/) - Build stateful AI agents and applications as state machines, with a built-in tracing UI
- [CC Switch](https://ccswitch.co/) - Open-source desktop manager and local router for AI coding tools
- [CloudPloy](https://cloudploy.com) - MCP server that lets a coding agent deploy apps to your own servers or cloud account
- [Dify](https://dify.ai/) - Easily build and operate generative AI applications.   Create Assistants API and GPTs based on any LLMs
- [Docker Model Runner](https://www.docker.com/products/model-runner/) - Run and serve local LLMs from Docker Hub or Hugging Face with docker model commands and an OpenAI-compatible API
- [DSPy](https://dspy.ai) - Framework for programming, not prompting, language models with automatic prompt optimization
- [Foundry Local](https://foundrylocal.ai) - Microsoft's on-device AI runtime and SDK that runs ONNX models on the user's NPU, GPU or CPU
- [Google ADK](https://google.github.io/adk-docs/) - Open-source agent development kit from Google for building multi-agent systems
- [GPT4All](https://nomic.ai/gpt4all) - Desktop app and Python SDK for running open-source LLMs locally on any device
- [Haystack](https://haystack.deepset.ai/) - The Production-Ready Open Source AI Framework
- [Instructor](https://python.useinstructor.com) - Structured data extraction from LLMs using Pydantic models with automatic validation and retries
- [Jan](https://jan.ai) - Open-source desktop app for running LLMs locally with a clean GUI
- [Kaeso](https://kaeso.app) - Open-source AI gateway you run yourself, with single sign-on and request logs
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) - Single-binary llama.cpp runtime with an OpenAI-compatible API, web UI, image generation and speech
- [LangChain](https://www.langchain.com/) - LangChain gives developers a framework to construct LLM‑powered apps easily
- [LangGraph](https://www.langchain.com/langgraph) - Low-level framework for building stateful, long-running AI agents with graph-based orchestration
- [Langroid](https://langroid.github.io/langroid/) - Multi-agent LLM framework using message-based task delegation inspired by the Actor model
- [Lemonade Server](https://lemonade-server.ai/) - Local AI server for LLMs, speech and images, tuned for AMD Ryzen AI NPUs and Radeon GPUs
- [Linkly AI](https://linkly.ai/) - Local document search engine that exposes your files to AI agents over MCP
- [LiteLLM](https://www.litellm.ai) - Unified OpenAI-compatible proxy for 100+ LLM providers with cost tracking and load balancing
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - LLM inference in C/C++ with broad hardware support and aggressive quantization
- [llamafile](https://docs.mozilla.ai/llamafile) - Single-file executables that run LLMs locally on Linux, macOS, Windows and BSD with an OpenAI-compatible server
- [LlamaIndex](https://www.llamaindex.ai/) - LlamaIndex is a simple, flexible data framework for connecting custom data sources to large language models
- [llmkit](https://llmkit.aktagon.com/) - One LLM client API for 20+ providers, in Go, TypeScript, Python and Rust
- [LM Studio](https://lmstudio.ai) - Desktop app and agent for running local LLMs, with a built-in API server and optional cloud
- [LocalAI](https://localai.io/) - Open-source, self-hosted OpenAI-compatible API for running models on your own hardware
- [Magnitude](https://magnitude.dev) - Open-source desktop inference engine that tunes its kernels to your hardware and connects local models to your agent
- [Manifest](https://manifest.build) - Open-source LLM gateway with per-key budgets, fallbacks and request logs, self-hosted or in the cloud
- [Marigold](https://marigold.run) - Open-source runtime that puts one shared model layer under all your self-hosted AI applications
- [Mastra](https://mastra.ai) - TypeScript-first AI framework for building agents, RAG pipelines, and workflows
- [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/) - Build agents and graph-based multi-agent workflows in .NET and Python
- [Modular](https://www.modular.com/) - We rebuilt the modern AI software stack, from the ground up, to boost any AI pipeline, on any hardware
- [Ollama](https://ollama.com) - Run large language models locally with a single command
- [Ollaya](https://ollaya.dev) - Run open decision models locally behind a TypeSafe-compatible API, pulled and served the way Ollama runs LLMs
- [Pydantic AI](https://ai.pydantic.dev) - Type-safe Python agent framework with Pydantic validation, tool calling, and dependency injection
- [RamaLama](https://ramalama.ai) - Run and serve local LLMs in GPU-matched OCI containers with Podman or Docker
- [RightNow AI](https://www.rightnowai.co) - Generates and fuses GPU kernels for an AI model on your own GPUs, and measures the speed-up
- [Roofline](https://www.roofline.ai) - Edge AI deployment stack: an MLIR/IREE compiler and device runtime for CPUs, GPUs and NPUs
- [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/) - Microsoft's SDK for building and orchestrating AI agents in .NET, Python, and Java
- [Spring AI](https://spring.io/projects/spring-ai/) - Spring framework for building AI-powered Java applications with portable model and vector store abstractions
- [Stagehand](https://www.stagehand.dev) - AI-powered browser automation framework with natural language actions, extraction, and observation
- [TanStack AI](https://tanstack.com/ai) - Framework-agnostic TypeScript library for AI chat, streaming, tools, and structured outputs
- [TextGen](https://github.com/oobabooga/textgen) - Formerly text-generation-webui: open-source desktop app and web UI for local LLMs with an OpenAI-compatible API
- [Tokenade](https://tokenade.net) - Local proxy that compacts what a coding agent sends to the model
- [Vercel AI SDK](https://ai-sdk.dev) - Open-source TypeScript toolkit for building AI applications with streaming, tool calling, and agents
- [vLLM](https://vllm.ai) - High-throughput LLM inference engine with PagedAttention for efficient GPU memory usage
- [Vynaris](https://vynaris.com) - OpenAI-compatible gateway that routes each request to a smaller model and returns a cost receipt
- [Xinference](https://xinference.co) - Open-source inference engine for 300+ open models, plus a hosted API and managed GPUs served from Australia
- [Zero1LLM](https://www.zero1llm.ai) - Desktop app for running open models locally, with a local REST API, a CLI and optional hosted models

## 🤖 Inference APIs

APIs and runtimes for AI models, especially LLMs, enable powerful text generation and processing in apps. They serve as the foundation for many AI solutions and allow easy integration, making advanced AI accessible for developers. [Browse with filters on infrabase.ai](https://infrabase.ai/inference-apis)

- [2kw.ai](https://2kw.ai) - EU-hosted AI integration platform combining a provider gateway, document extraction, evals and cost observability
- [AI Gateway HQ](https://aigatewayhq.com) - LLM gateway built around spend limits enforced before a request reaches a provider
- [AiQu](https://aiqu.ai) - Swedish GPU infrastructure and LLM hosting platform with API-first deployment, no Kubernetes required
- [Airon](https://airon.ai) - Dedicated bare-metal GPU infrastructure for AI workloads, hosted in Nordic datacenters
- [AISIX](https://api7.ai/ai-gateway) - Open-source AI gateway in Rust with one OpenAI-compatible API across 100+ LLM providers
- [AkashML](https://akashml.com) - Per-token API for open-weight models running on GPUs from the Akash Network marketplace
- [AKI.IO](https://aki.io) - European AI API for open-source models on EU infrastructure
- [Akumi](https://akumi.eu/) - EU-hosted OpenAI-compatible inference API with data residency, PII pseudonymization and per-request audit trails
- [Alibaba Cloud Model Studio](https://www.alibabacloud.com/en/product/modelstudio) - Hosted API access to Qwen and third-party models across six global regions
- [Amazon Bedrock](https://aws.amazon.com/bedrock/) - Managed API access to foundation models on AWS with built-in fine-tuning and agent tooling
- [Anthropic Claude](https://claude.ai/) - Claude API for building AI applications with Opus, Sonnet, and Haiku models
- [Anyscale](https://www.anyscale.com/) - Fast, cost-efficient, serverless APIs for LLM Serving and Fine Tuning
- [Apidly Cloud](https://apidly.com) - Managed GPU servers billed by the second, set up with AI software and monitored for you
- [Applied Compute](https://www.appliedcompute.com) - Custom model training and inference: train open models on your data and evals, serve them serverless or in your VPC
- [Arcium Blackthorn](https://www.arcium.com/blackthorn) - Confidential inference API: open models in encrypted GPU enclaves, frontier models sent anonymously
- [ARK Labs](https://ark-labs.cloud) - Sovereign AI inference infrastructure for regulated EU environments, with heterogeneous GPU support
- [Aurora Inference](https://aurorainfra.ai/products/inference) - OpenAI-compatible API for open-weight models, with in-region deployment on reserved capacity
- [AVIS](https://www.avis.net) - Vietnamese AI gateway with one API key for 400+ text, image, video and audio models, priced in VND
- [Baidu Qianfan](https://intl.cloud.baidu.com/product/qianfan.html) - Baidu AI Cloud's model platform for ERNIE and DeepSeek models, with agent development tools
- [Baseten](https://www.baseten.co) - AI inference platform for deploying and serving ML models with autoscaling and optimized infrastructure
- [Beam](https://www.beam.cloud) - Open-source serverless GPU cloud with sub-second cold starts and auto-scaling
- [BentoML](https://bentoml.com/) - BentoML is the platform for software engineers to build AI products
- [Berget AI](https://berget.ai) - EU-sovereign AI inference platform with OpenAI-compatible API
- [Bespoke Nimble](https://console.bespokelabs.ai) - Hosted and open decision models that return a probability for every answer
- [Boundless](https://boundless.network) - Per-token API for open and frontier models, with engineers who tune the serving setup to your traffic
- [BroadNet Inference](https://inference.broadnet.ai) - OpenAI-compatible API for open-weight models, per token or as flat-price unlimited sessions, plus Arabic speech-to-text
- [Celeris Decision](https://celeris.ai/decisions) - Diffusion-based decision model: yes/no, choice and score answers with probabilities and optional one-line reasons
- [Cerebras](https://cerebras.ai) - Ultra-fast inference on custom wafer-scale hardware with OpenAI-compatible API
- [Cerebrium](https://www.cerebrium.ai) - Serverless GPU infrastructure for deploying AI models with sub-5 second cold starts
- [CheapestInference](https://cheapestinference.com) - Flat-rate unlimited inference on open-weight models, sold in daily 8-hour windows
- [Chutes](https://chutes.ai) - Open models through one API, with confidential-compute models served inside verified TEEs
- [Clef](https://developers.cloudflare.com/workers-ai/models/clef/) - Cloudflare's open decision models: typed choices, scores and yes/no answers with probabilities, hosted or self-run
- [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) - Run AI models at the edge on Cloudflare's global network with serverless inference
- [CodingPlanX](https://codingplanx.ai) - Unified AI API gateway providing access to 600+ models from OpenAI, Anthropic, Google, DeepSeek, and more
- [Cohere](https://cohere.com/) - Cohere’s world-class LLMs help enterprises build powerful, secure applications that search, understand meaning and converse in text
- [Command Code MOAT](https://commandcode.ai/moat) - Membership for wholesale-priced open-model tokens on an OpenAI- and Anthropic-compatible API
- [Confidential AI](https://confidential.ai) - Private LLM inference and GPU VMs that run inside hardware-encrypted enclaves
- [Confidential Router](https://router.superprotocol.com) - OpenAI-compatible LLM API that serves open-weight models inside hardware-attested confidential environments
- [Coral Bricks](https://coralbricks.ai) - OpenAI-compatible inference for coding and research agents, serving DeepSeek V4.1 Flash and Qwen4 in three speed tiers
- [CoreHu](https://corehu.com) - GPU rental marketplace with per-second billing, from RTX cards to A100, H100 and H200
- [CoreWeave](https://www.coreweave.com) - GPU cloud infrastructure built for large-scale AI training and inference workloads
- [Cortecs AI](https://cortecs.ai) - European AI inference gateway with smart routing across EU providers
- [Cyfuture AI](https://cyfuture.ai) - Hourly NVIDIA GPU rental from V100 to H100 and B300, with capacity in India, the US and the EU
- [Darkbloom](https://www.darkbloom.ai) - Inference API for open models served by a grid of people's Apple silicon Macs, plus CI and sandboxes
- [Decision Models](https://decisionmodels.io) - Hosted open decision models behind a Jev-compatible API, run on contracted EU operators
- [DeepInfra](https://deepinfra.com/) - Inference cloud for 200+ models: serverless API, dedicated GPUs and customer-owned B300 clusters. SOC 2 and ISO 27001
- [DeepSeek](https://platform.deepseek.com) - Cost-effective inference API with OpenAI-compatible endpoints and open-weight models
- [DigitalOcean Inference Engine](https://www.digitalocean.com/products/inference-engine) - DigitalOcean's managed inference: serverless LLM and image APIs, dedicated GPU endpoints and batch jobs
- [Eden AI](https://www.edenai.co) - OpenAI-compatible gateway to around 1,000 LLMs and expert models from 50+ providers, with an EU-only endpoint
- [Eldrim Compute](https://eldrim.ai) - OpenAI-compatible API for open models on Swedish compute, with residency rules and per-request route records
- [Enverge](https://enverge.ai) - On-demand NVIDIA GPUs on surplus renewable energy, from DGX Spark to B300, billed by the minute
- [EUrouter](https://eurouter.ai) - European AI gateway that routes to 100+ models with EU data residency
- [EverXCloud](https://everxcloud.ai/en) - GPU marketplace: rent data center, workstation and GeForce GPUs by the hour from reviewed suppliers
- [evroc](https://evroc.com) - European-sovereign cloud and inference APIs running open-source models on NVIDIA Blackwell GPUs in EU data centers
- [EZO Labs Inference API](https://ezolabs.net/inference) - OpenAI-compatible API serving stock DeepSeek V4.1 Flash weights on GPUs EZO Labs owns in Dallas
- [fal](https://fal.ai/) - Build the next generation of creativity with fal. Lightning fast inference
- [Fast Pivot](https://www.datallmlab.com/) - Unified OpenAI-compatible API for routing across 300+ models from 50+ providers
- [Fastino GLiDE](https://docs.fastino.ai/concepts/glide) - Fastino's thinking decision model: one selected action, a confidence and a probability for every option
- [Featherless](https://featherless.ai) - Serverless API over 50,000+ open Hugging Face models, billed per token or flat monthly
- [FerryAPI](https://www.ferryapi.io/) - OpenAI-compatible API gateway with prepaid balance and usage billing
- [Fireworks AI](https://fireworks.ai/) - The production AI platform built for developers
- [FlexAI](https://flex.ai) - Open-weight models through an OpenAI-compatible API, with EU-only workspaces and dedicated GPUs
- [General Compute](https://www.generalcompute.com) - ASIC-powered inference cloud built for AI agents, OpenAI-compatible API
- [Geodd](https://www.geodd.io) - Managed AI inference endpoints and GPU infrastructure with OpenAI-compatible API
- [Google Cloud Gemini Platform](https://cloud.google.com/gemini/platform) - Google Cloud's managed API for Gemini, Claude, GPT-6 and open models, formerly Vertex AI
- [Google Gemini API](https://ai.google.dev/) - Google's API for Gemini models with text, image, video, and audio capabilities
- [GPU Flow](https://gpuflow.ai) - OpenAI-compatible inference, GPU sandboxes and dedicated B200s, hosted in Spain and billed in euros
- [gpyou](https://gpyou.ai) - Infrastructure for AI agents: Linux desktops, inboxes, GPUs and an EU model gateway, with spend limits per agent
- [Great Work Labs](https://labs.greatwork.company/) - 35 task-specific models behind one prepaid API: prompt-injection checks, moderation, embeddings, transcripts
- [GreenPT](https://greenpt.com/) - Dutch inference API for open-weight models with EU and US endpoints, plus embeddings, reranking and speech-to-text
- [Grok API](https://docs.grok.com/developers/models) - API for the Grok models from SpaceX Super Intelligence (formerly xAI), with text, voice, image and video
- [Groq](https://groq.com/) - LPU-powered inference API for LLMs, speech, and vision models with usage-based pricing
- [Grunden AI](https://grunden.ai) - OpenAI-compatible API for open-weight models, run on Grunden's own GPU clusters in Nordic data centers
- [Hackrouter](https://hackrouter.ai/) - One key for DeepSeek, GLM and Kimi models through the OpenAI or Anthropic API you already use
- [haimaker](https://haimaker.ai) - OpenAI-compatible gateway to 300+ models with one key, one balance and task-based auto-routing
- [Heabsy](https://heabsy.com/platform) - EU inference API on its own GPUs in the EEA, with zero data retention and OpenAI- and Anthropic-compatible endpoints
- [Helmcode](https://helmcode.com) - Private inference on open models for European teams, priced per API key, zero logs and EU processing for open models
- [Hetzner GPU Servers](https://www.hetzner.com/dedicated-rootserver/matrix-gpu/) - Dedicated single-GPU servers with NVIDIA RTX PRO Blackwell cards, billed hourly, in Finland and Germany
- [Hopscotch](https://hopscotchlabs.ai) - LLM router with one API for 500+ models at provider list prices, plus spend limits per key and teammate
- [Hostnot GPU](https://hostnotgpu.ae) - On-demand GPU cloud with serverless inference and wallet-based billing
- [HostYourAI](https://hostyourai.com) - EU-hosted inference router with OpenAI and Anthropic drop-in compatibility, plus dedicated vLLM instances
- [Hyperstack](https://www.hyperstack.cloud) - On-demand cloud GPU platform for AI and ML workloads with per-minute billing
- [Inception Mercury Decide](https://docs.inceptionlabs.ai/capabilities/decisions) - Inception's decision model: yes/no probabilities, categorical choices and ordinal scores over text, JSON and images
- [Inceptron](https://www.inceptron.io) - EU-hosted LLM inference with an in-house compiler: serverless open-weight model APIs and dedicated GPU deployments
- [Infer by Flow7](https://infer.flow7.org/) - AI gateway for coding agents with Responses, Chat Completions and Messages APIs
- [Inferbase](https://inferbase.ai) - AI gateway with policy routing, fallback, guardrails and logs, on your own provider keys or managed models
- [Infercom](https://infercom.ai) - European sovereign AI inference with OpenAI-compatible APIs hosted in EU datacenters
- [inference shell](https://inference.sh) - One API key for any AI model, with skills, agents and a CLI
- [Inference.net](https://inference.net) - OpenAI-compatible API for open-weight models, with monthly passes for coding agents
- [Infron](https://infron.ai) - OpenAI-compatible router over 600+ model listings, with per-request provider ranking and explicit fallback lists
- [INGATE](https://www.ingate.de/en/bare-metal/gpu-server) - Dedicated NVIDIA GPU servers in Munich, from RTX PRO 4000 Blackwell to H100 NVL and RTX PRO 6000, rented by the month
- [IONOS AI Model Hub](https://cloud.ionos.com/managed/ai-model-hub) - OpenAI-compatible API for open-weight LLMs and image models, hosted in IONOS EU data centers
- [IonRouter](https://ionrouter.io) - High-throughput inference API with OpenAI-compatible access to open-source models at half market rate
- [Jina AI](https://jina.ai) - Search APIs for embeddings, reranking, and web-to-markdown conversion
- [Juice Factory](https://juicefactory.ai) - OpenAI-compatible LLM and embedding API on its own hardware in Sweden, with no prompt or response retention
- [Kev](https://github.com/jaredpalmer/kev) - Open decision models from 0.8B to 27B, built on Qwen and compatible with TypeSafe's Jev API
- [Koi](https://koicompute.co) - GPU cloud from RTX 4090s to B300s, billed by the second with no egress fees, plus open models by the token
- [Kontinent](https://kontinent.ai/en/) - EU-resident OpenAI-compatible API that routes across European model providers, plus post-training on your data
- [KV Cache Store](https://kvcachestore.com) - Build, share and reuse precomputed KV-cache artifacts to skip redundant prefill
- [KYZON Router](https://www.kyzon.com/router) - Prepaid multi-provider LLM API with one key, banded router fees and wholesale token quotes
- [Lambda](https://lambda.ai) - GPU cloud for AI training and inference with on-demand and cluster options
- [Laya](https://github.com/NandhaKishorM/laya) - Open-source multilingual decision model: typed choices, scores and yes/no answers in one forward pass
- [Lepton](https://www.nvidia.com/en-us/data-center/dgx-cloud-lepton/) - GPU compute marketplace from NVIDIA (formerly Lepton AI). Connects developers to 20+ cloud providers through one interface for training, dev pods, and inference
- [LibertAI](https://libertai.io) - Decentralized, privacy-first inference API running open-source LLMs in trusted execution environments
- [Liquid AI d1](https://www.liquid.ai/blog/d1-open) - Open-weight 3B decision model on LFM2.5-VL: typed answers over text, JSON and images in one forward pass
- [Lium](https://lium.io) - GPU rental marketplace where independent providers list verified NVIDIA hosts, billed per second
- [LLM Tech](https://llmtech.eu) - EU inference provider serving Qwen3.8-27B from dedicated Helsinki GPUs it rents and operates itself, with zero data retention
- [LLMBase](https://llmbase.ai) - EU-hosted inference API with 30+ open-source models, OpenAI-compatible, GDPR-compliant
- [LLMWise](https://llmwise.ai) - Multi-LLM API orchestration platform for comparing and blending AI models
- [Logits](https://logits.com) - Post-training for open models and an OpenAI-compatible inference API for Kimi K3.1 Pro and DeepSeek V4.1 Flash
- [LowRouter](https://www.lowrouter.ai) - LLM router hosted in France, with a carbon figure on every call
- [Lyceum](https://lyceum.technology) - EU-hosted inference cloud for open-source models, OpenAI-compatible
- [Løynd](https://loynd.no) - OpenAI-compatible inference from Norway: open models on its own GPUs, zero retention, prepaid EUR pricing
- [Mapika Decider](https://github.com/Mapika/decider) - Open-weight decision models fine-tuned from Qwen3.5: choices, scores and yes/no probabilities from one forward pass
- [Melious AI](https://melious.ai) - European inference API serving 60+ open-weight models on OpenAI- and Anthropic-compatible endpoints
- [Meriarc Token](https://token.meriarc.com) - One OpenAI-compatible endpoint for 54 models, billed in prepaid credits
- [Meshive](https://meshive.ai) - Per-minute GPU pods on RTX 5090 and RTX PRO Blackwell cards, plus an OpenAI-compatible serverless API
- [Meta Model API](https://dev.meta.ai/products/meta-model-api) - Meta's OpenAI-compatible API for its Muse models: 1M-context Muse Spark, image, transcription and SAM
- [Miapi](https://miapi.uk) - Web-grounded AI answers API with citations, OpenAI-compatible, pay-per-query pricing
- [Microsoft Foundry Models](https://azure.microsoft.com/en-us/products/ai-foundry/models/) - Azure's serverless API for OpenAI, Grok, DeepSeek, Kimi, Llama and other models, billed per token
- [Microsoft-Decision-1](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-microsoft-decision) - Microsoft's decision model on Foundry: typed scores and yes/no answers with probabilities instead of text
- [MiniMax](https://www.minimax.io/) - APIs for language, video, speech, and music models
- [Mistral](https://mistral.ai/) - Use models in a few clicks with our platform. Download our open models for deep access
- [Modal](https://modal.com/) - Run generative AI models, large-scale batch jobs, job queues, and much more
- [ModelRush](https://modelrush.ai) - One prepaid API key for text, image, video and voice models, with async video jobs
- [Moonshot AI](https://platform.kimi.ai/) - Hosted API for Kimi language and multimodal models
- [Morse](https://trymorse.ai/inference) - Private OpenAI-compatible inference for 80+ open models, routed by privacy tier with an open-source enclave
- [Nace.AI Drex](https://www.nace.ai/drex) - Jev-compatible decision models with open weights: a probability for every option from one pass, 128K context
- [nafnaf.ai](https://nafnaf.ai) - Swiss GPU marketplace with a 5% platform fee, plus an OpenAI-compatible API with free open models
- [NanoGPT](https://nano-gpt.com) - One OpenAI-compatible API for 600+ models, with text billed at provider list prices
- [Nebius](https://nebius.com) - Full-stack AI cloud with GPU infrastructure for training and inference
- [NEOXIS](https://neoxis.ai) - Dedicated 8x RTX PRO 6000 Blackwell GPU servers in Bulgaria, rented by the month with power and bandwidth included
- [Nextbit](https://www.nextbit256.com) - Open-model inference with an EU-only endpoint, OpenAI and Anthropic compatible, plus dedicated endpoints and GPU cloud
- [NodeHelix](https://nodehelix.io) - One OpenAI-compatible key for DeepSeek, GLM and Seed chat models, Seedance video and Seedream images
- [Novita AI](https://novita.ai/) - AI and agent cloud: 200+ serverless model APIs, dedicated endpoints, GPU instances and an agent sandbox
- [nRouter](https://nrouter.ai) - OpenAI-compatible router at provider list prices, with team budgets, virtual keys and optional own keys
- [Nscale](https://www.nscale.com) - European AI hyperscaler with serverless inference and GPU cloud
- [NVCL AI](https://nvcl.ai) - Self-hosted inference engine for open LLMs on NVIDIA GPUs, with an OpenAI-compatible API
- [OceanToken](https://oceantoken.ai) - One OpenAI-compatible API for 500+ text, image, video and speech models, billed from a prepaid balance
- [OctoAI](https://octo.ai/) - OctoAI delivers production-grade GenAI solutions running on the most efficient compute, empowering builders to launch the next generation of AI applications
- [Ofox](https://ofox.ai) - One API key for 100+ LLMs at provider list prices, with OpenAI- and Anthropic-compatible endpoints
- [OpenAI](https://openai.com/product) - API access to GPT-6 text models plus image, realtime audio and transcription models
- [OpenAI Decisions API](https://developers.openai.com/api/docs/guides/decisions) - Typed answers with probabilities for yes/no checks, fixed choices and rubric scores
- [OpenRelay](https://openrelay.inc) - Per-token inference on open models and hourly GPU rental, served from a pooled network of GPU sites
- [OpenRouter](https://openrouter.ai) - Unified API for 400+ AI models across 60+ providers, OpenAI SDK-compatible, pay-as-you-go
- [Openspender](https://openspender.com) - Payment router for AI agents: pay per request across LLM APIs and tools from a self-custodial wallet
- [Opper](https://opper.ai) - European AI gateway: 700+ models through one EU-hosted, OpenAI-compatible API
- [Orion AI Factory](https://orionfactory.ai) - NVIDIA B200 GPU cloud and token-priced inference hosted in Serbia
- [OurToken](https://ourtoken.ai/) - Unified OpenAI-compatible API gateway that routes requests across multiple LLM providers
- [OVHcloud AI](https://www.ovhcloud.com/en/public-cloud/ai-machine-learning/) - European cloud provider with AI inference, training, and deployment services
- [Packet.ai](https://packet.ai/) - On-demand NVIDIA GPU cloud billed by the minute, plus an OpenAI-compatible per-token inference API
- [ParalonCloud](https://paraloncloud.com) - GPU marketplace billed by the minute, plus an OpenAI-compatible API for open models
- [Parasail](https://www.parasail.io) - Per-token inference for open models, with priority endpoints and dedicated GPUs as traffic grows
- [Parity Layer](https://paritylayer.com) - Proves a cheaper model matches your current one on your own prompts, then routes to it
- [Perplexity API](https://docs.perplexity.ai) - Web search, agent, embeddings and decision APIs from Perplexity, billed per request or per token
- [Perplexity pplx-decider](https://docs.perplexity.ai/docs/decisions/quickstart) - Perplexity's open decision model: typed yes/no, choice and score answers with probabilities, by API or open weights
- [Powerspring](https://powerspring.eu) - OpenAI-compatible API for open-weight models like DeepSeek, GLM, Qwen and gpt-oss, run on EU-owned infrastructure
- [Prem AI](https://www.premai.io/studio) - Fine-tune and deploy LLMs on your own infrastructure with full data sovereignty
- [PrimaLabs](https://www.primalabs.ai) - Dedicated inference stacks for open models like DeepSeek and GLM, tuned to each workload on live traffic
- [Prime Intellect](https://www.primeintellect.ai) - Train, serve and improve open models on one stack, with a per-token API and GPU rental
- [Project Zero](https://github.com/shifulegend/project-zero) - CPU-only LLM inference engine in C with no runtime dependencies
- [QuantaCloud](https://quantacloud.net) - On-demand NVIDIA GPU VMs in the US Midwest and Canada East, prepaid and billed by the second
- [Regolo](https://regolo.ai) - OpenAI-compatible inference API run on Italian infrastructure with zero data retention
- [Reka](https://reka.ai) - Reka's own multimodal models plus hosted open models such as GLM, DeepSeek and Kimi through one OpenAI-compatible API
- [Replicate](https://replicate.com/) - Run and fine-tune open-source models. Deploy custom models at scale. All with one line of code
- [Requesty](https://requesty.ai) - LLM gateway and router with one OpenAI-compatible API across 400+ models
- [Respan Span](https://www.respan.ai/models/span-02) - Open-weight decision model: typed answers with a full probability distribution over JSON, text and images
- [Roder](https://roder.ai) - EU-hosted AI gateway that checks prompts, responses and MCP tool calls against policy, with DLP and team budgets
- [Runcrate](https://www.runcrate.ai) - On-demand GPUs and inference for AI teams, and for the agents they run
- [Runpod](https://www.runpod.io/) - GPU cloud with per-second Pods, serverless endpoints and multi-node clusters in 31 regions
- [Runware](https://runware.ai/) - Unified API for image, video, audio and 3D generation running on custom inference hardware
- [SaladCloud](https://salad.com) - Container GPU cloud on a distributed network of consumer RTX GPUs, billed per second by priority tier
- [SambaNova](https://sambanova.ai) - Custom AI chip inference platform with purpose-built hardware for high-throughput LLM serving
- [Sayob](https://sayob.com) - Dedicated NVIDIA DGX Spark machines rented by the month in Frankfurt, Germany
- [ScaleDown Classify-1](https://scaledown.ai/) - Jev-compatible decision API for classification: label probabilities over text, images and documents up to 1M tokens
- [Scaleway](https://www.scaleway.com/en/generative-apis/) - European serverless AI inference APIs, 100% hosted in Europe
- [SGLang](https://docs.sglang.ai/) - High-performance open-source serving framework for LLMs and multimodal models
- [SiliconFlow](https://siliconflow.com) - OpenAI-compatible API serving 200+ open-source LLM and multimodal models
- [SimpleLLM](https://simplellm.eu) - OpenAI-compatible API for open-weight models, hosted only in EU data centres
- [Simplismart](https://simplismart.ai) - Deploy and serve open-source and custom models via API, on dedicated GPUs, or in your own cloud
- [Solheim AI](https://solheim.ai) - Private EU-hosted LLM instances billed at a flat monthly fee rather than per token
- [SovInfra](https://sovinfra.ai) - OpenAI-compatible inference API for open-weight models, run on EU GPUs with no request retention
- [Standard Compute](https://standardcompute.com) - Flat-rate LLM API subscription: a monthly compute budget spent across the model catalog through one OpenAI-compatible key
- [Strands Decider](https://github.com/strands-labs/strands-decider) - Open-weight decision models from AWS's Strands project: pick between options or rate on a scale, with a confidence
- [StreamLake](https://www.streamlake.ai) - Vanchin model platform serving Qwen, DeepSeek, GLM, Kimi, MiniMax and MiMo models per token
- [Strom](https://uprelic.com) - EU-hosted decision model for text, JSON and images, with calibrated probabilities
- [SubQ Snap](https://subq.ai) - Long-context decision model with typed answers and probabilities
- [Synap](https://synap402.com) - OpenAI-compatible API for open-weight models like Qwen3, gpt-oss, GLM 5.3 and DeepSeek V4
- [Synexa](https://synexa.ai) - Simple, fast, and stable. Deploy AI models with just one line of code
- [Taiga Cloud](https://taigacloud.com) - European GPU cloud for AI training and inference by Northern Data Group
- [Telnyx](https://telnyx.com) - OpenAI-compatible inference for open models on GPUs Telnyx owns, next to its voice AI and telephony APIs
- [TensorX](https://tensorx.ai) - EU-sovereign inference API with 42+ open-source models and zero data retention
- [TheRouter.ai](https://therouter.ai) - OpenAI-compatible LLM router with fallbacks, per-key spend tracking and bring-your-own-key
- [Theta EdgeCloud](https://www.thetaedgecloud.com) - GPU rental and model serving across hosted, AWS and community-run nodes, billed by the hour
- [Together AI](https://www.together.ai/) - The fastest cloud platform for building and running generative AI
- [Token360](https://www.token360.ai) - OpenAI-compatible API for video, image and language models from many providers, with tenant-wide key controls
- [TokensMind](https://tokensmind.ai) - Unified OpenAI-compatible API gateway to 100+ models across providers
- [Tokenware](https://tokenware.ai/) - Unified OpenAI-compatible API to 200+ models with smart routing and failover
- [TrueOpen](https://platform.trueopen.ai) - OpenAI-compatible API for text, images, speech and video on EU GPUs with zero retention of prompts and outputs
- [TrustedTokens](https://trustedtokens.eu) - OpenAI-compatible inference on open-weights models, run on TNG's own GPUs in Germany
- [TrustRoute](https://trustroute.ch) - OpenAI-compatible LLM gateway hosted in Switzerland, with per-workload rules on which models data may reach
- [TypeSafe Jev](https://typesafe.ai) - Hosted decision model that returns typed choices, scores and yes/no answers with calibrated confidence
- [Upstage Solar Decide](https://console.upstage.ai/docs/models/solar-decide) - Upstage decision model on Solar Mini 4: choices, scores and yes/no answers with probabilities, Jev-compatible
- [Varion](https://varion.tech/) - OpenAI-compatible proxy that trims LLM token usage before requests reach your provider
- [Vast.ai](https://vast.ai) - GPU marketplace for renting compute at market-driven prices with per-second billing
- [Vercel AI Gateway](https://vercel.com/ai-gateway) - Unified API for hundreds of AI models, with built-in rate limiting and key management
- [Verda](https://verda.com) - European GPU cloud with on-demand instances and serverless inference
- [VIA Inference](https://useviaapi.com/_api/inf/pricing) - Prepaid API for open models: GPT-OSS, Qwen, DeepSeek, Kimi and GLM, OpenAI and Anthropic compatible
- [vLLM](https://vllm.ai) - High-throughput LLM inference engine with PagedAttention for efficient GPU memory usage
- [vMetal](https://www.vmetal.ai/) - Bare metal GPU server provisioning for companies building AI compute clouds
- [Vora Compute](https://voracompute.com/inference) - Flat-rate inference on open models served from Europe, through a chat app and an API
- [Voyage AI](https://www.voyageai.com/) - Embedding and reranker models for RAG retrieval quality, from MongoDB
- [Vynaris](https://vynaris.com) - OpenAI-compatible gateway that routes each request to a smaller model and returns a cost receipt
- [Wafer](https://www.wafer.ai) - Serverless inference API for open-weight models, OpenAI-compatible and billed per token
- [WAYSCloud](https://wayscloud.no) - Norwegian cloud platform with an LLM inference API running open-weight models in Norway
- [Webvines AI API](https://webvines.de/en/products/ai-api) - OpenAI-compatible LLM and embedding API run in a German data centre, prepaid per token
- [Wiro AI](https://wiro.ai) - One API for image, video, audio and LLM models, billed per run from a prepaid balance
- [Xinference](https://xinference.co) - Open-source inference engine for 300+ open models, plus a hosted API and managed GPUs served from Australia
- [Z.ai](https://z.ai/) - Hosted API for GLM language and multimodal models
- [ZenMux](https://zenmux.ai) - LLM router: one API key for 280+ models over OpenAI-, Anthropic- and Google-compatible endpoints

## 🎬 Media Generation

APIs that generate images, video and interactive avatars from a prompt, an image or an audio stream. These are the model-serving endpoints developers integrate as a component, billed per second or per generation. [Browse with filters on infrabase.ai](https://infrabase.ai/media-generation)

- [AirCube](https://aircube.ai) - One API and one bill for 450+ image, video and audio generation models
- [Anam](https://anam.ai/) - Real-time photorealistic avatar models and streaming APIs for interactive video agents
- [Black Forest Labs](https://bfl.ai/) - API for the FLUX image models and FLUX 3 Video from the German lab that trains them, pay as you go
- [Clipwright](https://clipwright.io) - Video generation for agents: UGC clips and faceless videos through MCP, CLI or REST
- [CLōD](https://clod.io) - One OpenAI-compatible API and MCP server for about 85 video, image, audio and text models, pay as you go
- [Cuddler API](https://platform.cuddler.ai) - Pay-as-you-go API for video, image and audio generation models, with per-model prices and named providers
- [Ideogram API](https://developer.ideogram.ai/) - Image, SVG and video generation API with Ideogram's own models, per-image pricing and dry-run price quotes
- [Kling AI](https://kling.ai/dev) - Developer API for Kling's video and image models, from text-to-video and image-to-video to lip sync and 4K stills
- [Krea API](https://www.krea.ai/api) - API for Krea's own Krea 2 image model and dozens of other image and video models, billed per generation
- [LemonSlice](https://lemonslice.com) - Interactive video avatar API that streams video back from your audio
- [LTX](https://ltx.io) - Video generation API billed per second of output, with no request fees
- [Luma AI](https://lumalabs.ai) - Image and video generation APIs built on the Ray and Uni model families
- [ModelsLab](https://modelslab.com) - Generation API for images, video, audio and 3D: open models on its own GPUs plus partner models per call
- [Muart API](https://muart.ai) - One API and MCP server for image, video and audio generation models, billed from prepaid credits
- [OpenGen](https://opengen.dev) - Open-source API and MCP gateway that compares and routes image, video and audio generation across providers
- [Pixel Dojo API](https://pixeldojo.ai/api-platform) - One API key for 160+ image and video models, with each model's price shown against the maker's list price
- [Recraft API](https://www.recraft.ai/docs) - Image generation API built for design work, with vector (SVG) output, brand styles and editing tools
- [Runway](https://dev.runwayml.com/) - Video, image and audio generation API with Runway's Gen models plus Veo, Seedance and Wan behind one key
- [Tavus](https://www.tavus.io) - Real-time conversational video API for AI agents with a face
- [VizoAPI](https://vizoapi.com) - Video generation API for Seedance, Kling and Wan models, paid per request with prepaid credits

## 📊 Observability & Analytics

Specialized DevOps tools tailored for optimizing LLMs: from tuning parameters to enhance task-specific performance to analytics for monitoring and refining LLM applications. [Browse with filters on infrabase.ai](https://infrabase.ai/observability-analytics)

- [2kw.ai](https://2kw.ai) - EU-hosted AI integration platform combining a provider gateway, document extraction, evals and cost observability
- [AcruxCore](https://acruxcore.com) - Open-source LLMOps platform for prompts, gateway, tracing and evaluation
- [Agenta](https://agenta.ai) - Open-source prompt management, evaluation, and observability for LLM apps
- [Agnost](https://agnost.ai) - Online and offline evals for production AI agents, built from your own traces
- [AI Gateway HQ](https://aigatewayhq.com) - LLM gateway built around spend limits enforced before a request reaches a provider
- [AiDren](https://aidren.co.uk) - Drop-in security proxy that blocks prompt injection and data leaks in LLM apps by changing one base URL
- [AIGov Core](https://govbase.dev) - Self-hosted runtime that records AI agent decisions in a hash-chained evidence ledger and derives a verdict
- [AISIX](https://api7.ai/ai-gateway) - Open-source AI gateway in Rust with one OpenAI-compatible API across 100+ LLM providers
- [Arize AI](https://arize.com) - AI observability platform with tracing, evaluation, and monitoring for LLM and ML applications
- [BenchGen](https://benchgen.com) - Simulated environments for benchmarking AI agents on multi-step tasks, with trajectory-level scoring
- [BotGauge](https://www.botgauge.com) - Red-team, trace and evaluate AI agents before they ship
- [Braintrust](https://www.braintrustdata.com/) - Stop building AI in the dark
- [Cekura](https://cekura.ai) - Testing and monitoring platform for AI voice and chat agents
- [Ciralgo](https://ciralgo.com) - EU-hosted layer that attributes AI usage and cost to teams and enforces policy on every call
- [Cleanlab](https://cleanlab.ai/) - Real-time detection and remediation of incorrect, unsafe, or non-compliant AI agent responses
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/) - LLM proxy with caching, logging, rate limiting, and cost analytics
- [Comet Opik](https://www.comet.com/) - Comet provides an end-to-end model evaluation platform for AI developers
- [Confident AI](https://www.confident-ai.com) - Hosted evals, tracing and monitoring for LLM apps, from the team behind DeepEval
- [Cordum](https://cordum.io) - Policy and human approval in front of risky AI agent actions, with auditable evidence
- [Datadog LLM Observability](https://www.datadoghq.com/product/llm-observability/) - LLM tracing, evaluation, and prompt monitoring built into the Datadog APM platform
- [DeepEval](https://deepeval.com) - Open-source LLM evaluation framework with 50+ metrics for testing agents, RAG, and chatbots
- [Dunetrace](https://dunetrace.com/) - Runtime reliability and failure detection for AI agents
- [EidoStack](https://eidostack.com) - Browser workspace for comparing LLM responses side by side using your own API keys
- [Emisar](https://emisar.dev) - Gateway that gives AI agents approved, audited actions on production infrastructure over CLI or MCP
- [Enoki](https://enokilabs.ai) - Automated red-teaming for AI agents: attacks your agent's endpoint, reports exploits and re-tests fixes on each release
- [evalship](https://evalship.com) - Catch issues in your AI prompts and responses: simple monitoring and evals for teams that ship daily
- [Evidently AI](https://www.evidentlyai.com) - Open-source ML and LLM evaluation with 100+ built-in metrics and CI/CD integration
- [Future AGI](https://futureagi.com) - Open-source platform for testing, monitoring, and improving AI agents with tracing, evals, guardrails, and gateway
- [Galileo](https://galileo.ai) - AI evaluation and observability platform with hallucination detection and real-time guardrails
- [GenGuardX](https://genguardx.ai) - Testing, approval and monitoring for GenAI apps and agents, with audit evidence for risk teams
- [Giskard](https://www.giskard.ai/) - Eliminate risks of biases, performance issues & security holes in AI models. In <10 lines of code
- [Great Work Labs](https://labs.greatwork.company/) - 35 task-specific models behind one prepaid API: prompt-injection checks, moderation, embeddings, transcripts
- [Greptime](https://greptime.com/) - Gain comprehensive insights into the cost, performance, feedback, traces of your LLM applications
- [Guardrails AI](https://www.guardrailsai.com/) - Open-source framework for adding input and output validators around LLM calls
- [HAIEC](https://haiec.com) - Scans AI application code, runs adversarial tests against live endpoints, and generates signed compliance evidence
- [Hamming AI](https://hamming.ai/) - At-scale testing & production monitoring for AI voice agents
- [Helicone](https://www.helicone.ai/) - Open-source LLM observability platform for monitoring, debugging, and improving AI applications
- [HOL Guard](https://hol.org/guard) - Local-first runtime firewall that intercepts AI coding agent tool calls before they run
- [Honeyhive](https://www.honeyhive.ai/) - AI Performance and Reliability, Delivered
- [Humanbound](https://humanbound.ai) - Adversarial testing, a runtime firewall and monitoring for AI agents and chatbots, with an open-source engine
- [Humanloop](https://humanloop.com/) - Develop AI features with confidence
- [Inquio](https://inquio.ai) - Audits real chatbot conversations to find wrong answers, missed intents and safety issues
- [Klu](https://klu.ai/) - Collaborate on prompts, evaluate, and optimize LLM-powered Apps with Klu
- [Lakera](https://www.lakera.ai/) - API-first runtime security for LLM apps and agents, prompt injection and data-leak defense
- [Laminar](https://laminar.sh) - Open-source agent observability with traces, failure detection and evals
- [Langfuse](https://langfuse.com/) - Traces, evals, prompt management and metrics to debug and improve your LLM application
- [LangSmith](https://www.langchain.com/langsmith) - LangSmith is a unified DevOps platform for developing, collaborating, testing, deploying, and monitoring LLM applications
- [LangWatch](https://langwatch.ai) - LLM observability platform with quality monitoring, guardrails, and evaluation workflows
- [LLM Guard](https://github.com/protectai/llm-guard) - Open-source input and output scanners for LLM apps; the repository was archived in July 2026
- [Log10](https://log10.io) - LLMOps logging and debugging platform; log10.io now redirects to a life-sciences agent product. See alternatives
- [Lunary](https://lunary.ai/) - The platform to monitor, manage and improve your LLM apps
- [Manifest](https://manifest.build) - Open-source LLM gateway with per-key budgets, fallbacks and request logs, self-hosted or in the cloud
- [Nautylus](https://nautylus.com/en/) - Enterprise control plane for generative AI: usage visibility, policies and routing across providers
- [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) - NVIDIA toolkit for adding programmable guardrails to LLM conversational apps
- [Noveum](https://noveum.ai) - Tracing, evaluation and simulation for production AI agents, with an open-source tracing SDK
- [Opami Protect](https://www.opami.ai/products/protect) - PII redaction API that hides personal data in text before an LLM reads it, hosted in the EU or on your servers
- [PIC Standard](https://madeinpluto.com/pic) - Open-source check that blocks an AI agent's tool call unless signed evidence backs it
- [Portkey](https://portkey.ai) - AI gateway for routing to 1,600+ LLMs with observability, guardrails, and prompt management
- [Presidio](https://github.com/microsoft/presidio) - Microsoft open-source SDK for detecting and anonymizing PII in text and images
- [PromptLayer](https://promptlayer.com/) - Visually manage prompts. Evaluate models. Log LLM requests. Search usage history. Collaborate as a team
- [RAGAS](https://ragas.io) - Open-source evaluation and testing framework for LLM and RAG applications
- [Redcells](https://redcells.net) - Automated adversarial testing for AI systems you own, with replayable evidence
- [Rhesis AI](https://rhesis.ai) - Open-source testing platform for LLM and agentic applications. Test generation, adversarial probing, and regression tracking
- [Roder](https://roder.ai) - EU-hosted AI gateway that checks prompts, responses and MCP tool calls against policy, with DLP and team budgets
- [RunSeal](https://runseal.tech/) - Open-source sandbox for agent code that returns a verifiable receipt of code, inputs and outputs for every run
- [SealedRun](https://sealedrun.com/) - Signed, tamper-evident record of every AI agent step that an auditor can verify offline
- [Sentrial](https://www.sentrial.com) - Production monitoring for AI agents with automated failure detection and diagnosis
- [Telemetry](https://telemetry.sh) - Structured event collection and SQL analytics for applications and coding agents
- [The Context Company](https://www.thecontextcompany.com/) - Agent observability that pairs traces with conversation analytics to catch silent failures in production
- [Traceloop](https://www.traceloop.com) - Open-source LLM observability built on OpenTelemetry, with automatic instrumentation for major providers and frameworks
- [traceroot](https://traceroot.ai) - Open-source observability for AI agents that finds failure patterns in production and turns them into fixes
- [TrueFoundry](https://www.truefoundry.com/ai-gateway) - AI gateway for routing across 250+ LLMs with fallbacks, rate limiting, guardrails, and RBAC
- [TruLens](https://www.trulens.org/) - Systematically evaluate and track LLM apps and agents with feedback functions and tracing
- [Ujex](https://ujex.dev) - Verified identities, expiring mandates, human countersignature and tamper-evident evidence for AI agents
- [Vercel AI Gateway](https://vercel.com/ai-gateway) - Unified API for hundreds of AI models, with built-in rate limiting and key management
- [Vidai](https://vidaicontrol.com) - Self-hosted AI gateway that applies cost, data and regulatory policies to every LLM call inside your network
- [Weckr](https://useweckr.com) - Tracks LLM cost and margin per end customer, with spending caps that fire before the call
- [Weights & Biases](https://wandb.ai) - ML experiment tracking, LLM observability, and evaluation platform for AI teams

## ✍️ Prompt engineering

Prompt engineering is the skill of designing inputs that steer large language models (LLMs) toward generating targeted behaviors and outputs. It is a foundation skill for developers creating AI applications using many of the current AI systems. These services enhance prompt development, maintenance and generation. [Browse with filters on infrabase.ai](https://infrabase.ai/prompt-engineering)

- [Dify](https://dify.ai/) - Easily build and operate generative AI applications.   Create Assistants API and GPTs based on any LLMs
- [FinetuneDB](https://finetunedb.com/) - Capture production data, evaluate outputs collaboratively, and fine-tune your LLM's performance
- [Fixie](https://www.fixie.ai/) - The fastest way to build conversational AI agents
- [Giskard](https://www.giskard.ai/) - Eliminate risks of biases, performance issues & security holes in AI models. In <10 lines of code
- [Klu](https://klu.ai/) - Collaborate on prompts, evaluate, and optimize LLM-powered Apps with Klu
- [Knit](https://promptknit.com/) - Professional prompt editors with gpt-4-turbo/vision, gemini-pro and more models, function call simulation and more!
- [Orq.ai](https://orq.ai) - Sovereign AI gateway and LLMOps platform: model routing, prompt management, evals, and governance
- [Portkey](https://portkey.ai) - AI gateway for routing to 1,600+ LLMs with observability, guardrails, and prompt management
- [PromptFoo](https://www.promptfoo.dev) - Open-source CLI for testing, evaluating, and red-teaming LLM applications
- [PromptLayer](https://promptlayer.com/) - Visually manage prompts. Evaluate models. Log LLM requests. Search usage history. Collaborate as a team
- [Prompty](https://www.prompty.tools/) - Structured prompt builder that treats prompts like code, with versioning and a reusable building-block library
- [Superagent](https://superagent.sh/) - Prototype and deploy agents powered by large language models

## 🗄️ Vector databases

A vector database stores data as mathematical vectors, enabling efficient similarity searches for AI-driven applications like search engines, recommendation systems, and Retrieval-Augmented Generation (RAG). This makes it easier for developers to integrate advanced AI functionalities into their applications with ability to search and understand relationships within data. [Browse with filters on infrabase.ai](https://infrabase.ai/vector-databases)

- [Azure AI Search](https://azure.microsoft.com/en-us/products/ai-services/ai-search) - Microsoft managed search service with vector, hybrid, and agentic retrieval for RAG
- [Chroma](https://www.trychroma.com/) - The AI-native open-source embedding database
- [Cloudflare Vectorize](https://developers.cloudflare.com/vectorize/) - Serverless vector database on Cloudflare's global network
- [Elasticsearch](https://www.elastic.co/elasticsearch) - Distributed full-text search and analytics engine with built-in vector and hybrid search
- [Epsilla](https://epsilla.com/) - A one-stop platform for building production ready LLM applications connected with your proprietary data
- [FAISS](https://github.com/facebookresearch/faiss) - Meta's open-source library for efficient similarity search and dense vector clustering
- [HeliosDB Nano](https://www.heliosdb.com/nano.html) - Embedded Rust SQL database with HNSW vector search that also speaks the PostgreSQL and MySQL protocols
- [LanceDB](https://lancedb.com/) - The hyper scalable, easy to use, embedded vector database
- [Layerbase](https://layerbase.com) - Managed Qdrant, Weaviate and Meilisearch alongside Postgres and 15 other engines, on flat monthly plans
- [Marqo](https://www.marqo.ai/) - Use your data to increase relevance with vector search
- [Meilisearch](https://www.meilisearch.com/) - Open-source search engine in Rust with full-text, semantic, and hybrid search
- [Milvus](https://milvus.io/) - Vector database built for scalable similarity search
- [Moss](https://www.moss.dev/) - Search runtime that loads cloud-built indexes into your app process for local retrieval
- [Myscale](https://myscale.com/) - The SQL Vector Database for Scalable AI
- [OpenSearch](https://opensearch.org/) - Open-source search and analytics suite with full-text, vector, and hybrid search
- [pgvecto.rs](https://pgvecto.rs/) - pgvecto.rs is a Postgres extension that provides vector similarity search functions
- [pgvector](https://github.com/pgvector/pgvector) - Open-source PostgreSQL extension for vector similarity search alongside relational data
- [Pinecone](https://www.pinecone.io/) - Build remarkable GenAI applications fast, with lower cost, better performance, and greater ease of use at any scale
- [Qdrant](https://qdrant.tech/) - Powering the next generation of AI applications with advanced and high-performant vector similarity search technology
- [Redis](https://redis.io/solutions/vector-database/) - In-memory vector database for low-latency similarity search across AI applications
- [Supabase Vector](https://supabase.com/modules/vector) - Open-source Postgres vector database and AI toolkit built on pgvector
- [TopK](https://www.topk.io) - AI-native search engine combining vector, keyword, and faceted search
- [Turbopuffer](https://turbopuffer.com) - Serverless vector and full-text search engine built on object storage for cost-efficient scale
- [Typesense](https://typesense.org/) - Open-source typo-tolerant search engine with built-in vector and hybrid search
- [Vespa](https://vespa.ai) - Open-source search and serving engine combining vector search, keyword search, and ML ranking at scale
- [Weaviate](https://weaviate.io/) - Weaviate is an open source, AI-native vector database that helps developers create intuitive and reliable AI-powered applications
- [Wire](https://usewire.io) - Hosted context containers that agents query over MCP, with hybrid retrieval built in
- [Zilliz](https://zilliz.com/) - A Widely-Adopted Vector Database

## EU-headquartered providers

Tools headquartered in the EU, with GDPR compliance as stated by the vendor and verified against their site. See also the maintained [EU index page](https://infrabase.ai/european).

| Tool | HQ | GDPR | What it does |
|---|---|---|---|
| [Cortecs AI](https://cortecs.ai) | AT | yes | llm-router |
| [Agentivity](https://www.agentivity.io) | BE |  | agent-platform |
| [Enoki](https://enokilabs.ai) | BE |  | llm-evaluation |
| [402cron](https://402cron.com) | BG |  | agent-platform |
| [NEOXIS](https://neoxis.ai) | BG | yes | gpu-compute |
| [AIGov Core](https://govbase.dev) | CZ |  | llm-observability |
| [2kw.ai](https://2kw.ai) | DE | yes | llm-gateway |
| [Agenta](https://agenta.ai) | DE |  | llm-observability |
| [AKI.IO](https://aki.io) | DE |  | gpu-compute |
| [Black Forest Labs](https://bfl.ai/) | DE |  | image-generation-api |
| [Decision Models](https://decisionmodels.io) | DE | yes | decision-model |
| [Dunetrace](https://dunetrace.com/) | DE |  | llm-observability |
| [Haystack](https://haystack.deepset.ai/) | DE |  | rag-framework |
| [Hetzner GPU Servers](https://www.hetzner.com/dedicated-rootserver/matrix-gpu/) | DE | yes | gpu-compute |
| [INGATE](https://www.ingate.de/en/bare-metal/gpu-server) | DE |  | gpu-compute |
| [IONOS AI Model Hub](https://cloud.ionos.com/managed/ai-model-hub) | DE | yes | hosted-inference-api |
| [Jina AI](https://jina.ai) | DE |  | embedding-api |
| [klarbase](https://klarbase.app) | DE |  | agent-memory |
| [Kontinent](https://kontinent.ai/en/) | DE |  | llm-router |
| [KugelAudio](https://www.kugelaudio.com) | DE | yes | text-to-speech |
| [Langdock](https://www.langdock.com) | DE | yes | agent-platform |
| [Langfuse](https://langfuse.com/) | DE | yes | llm-observability |
| [LemonFox](https://lemonfox.ai) | DE | yes | speech-to-text |
| [Lyceum](https://lyceum.technology) | DE | yes | hosted-inference-api |
| [Melious AI](https://melious.ai) | DE | yes | hosted-inference-api |
| [Myra AI Workspace](https://www.myrasecurity.com/en/ai-workspace/) | DE |  | agent-platform |
| [n8n](https://n8n.io) | DE | yes | workflow-builder |
| [PromptLeo](https://promptleo.com/) | DE | yes | agent-platform |
| [Qdrant](https://qdrant.tech/) | DE | yes | vector-database |
| [Rasa](https://rasa.com) | DE |  | agent-framework |
| [Rhesis AI](https://rhesis.ai) | DE |  | llm-evaluation |
| [Roofline](https://www.roofline.ai) | DE | yes | inference-engine |
| [Sanbox](https://sanbox.cloud) | DE |  | agent-sandbox |
| [Sayob](https://sayob.com) | DE |  | gpu-compute |
| [SimpleLLM](https://simplellm.eu) | DE | yes | hosted-inference-api |
| [Strom](https://uprelic.com) | DE | yes | decision-model |
| [Taiga Cloud](https://taigacloud.com) | DE | yes | gpu-compute |
| [TrustedTokens](https://trustedtokens.eu) | DE | yes | hosted-inference-api |
| [Webvines AI API](https://webvines.de/en/products/ai-api) | DE | yes | hosted-inference-api |
| [Vora Compute](https://voracompute.com/inference) | DK |  | hosted-inference-api |
| [Atomic Chat](https://atomic.chat) | EE |  | local-inference-runtime |
| [HeliosDB Nano](https://www.heliosdb.com/nano.html) | EE |  | vector-database |
| [ERIUS PHONE](https://eriusphone.com) | ES |  | agent-device |
| [GPU Flow](https://gpuflow.ai) | ES | yes | hosted-inference-api |
| [Helmcode](https://helmcode.com) | ES | yes | hosted-inference-api |
| [Nextbit](https://www.nextbit256.com) | ES |  | hosted-inference-api |
| [PIC Standard](https://madeinpluto.com/pic) | ES |  | llm-guardrails |
| [Powerspring](https://powerspring.eu) | ES |  | llm-router |
| [llmkit](https://llmkit.aktagon.com/) | FI |  | llm-orchestration-framework |
| [Roder](https://roder.ai) | FI | yes | llm-gateway |
| [Verda](https://verda.com) | FI | yes | gpu-compute |
| [Dust](https://dust.tt) | FR | yes | agent-platform |
| [Eden AI](https://www.edenai.co) | FR | yes | llm-router |
| [Giskard](https://www.giskard.ai/) | FR |  | llm-evaluation |
| [Gladia](https://www.gladia.io) | FR | yes | speech-to-text |
| [Gradium](https://gradium.ai) | FR |  | text-to-speech |
| [LibertAI](https://libertai.io) | FR |  | hosted-inference-api |
| [LowRouter](https://www.lowrouter.ai) | FR |  | llm-router |
| [Manifest](https://manifest.build) | FR |  | llm-gateway |
| [Meilisearch](https://www.meilisearch.com/) | FR | yes | ai-search |
| [Mistral](https://mistral.ai/) | FR | yes | model-lab-api |
| [Nautylus](https://nautylus.com/en/) | FR |  | llm-gateway |
| [Nuntly](https://nuntly.com/features/ai-agents) | FR | yes | agent-email |
| [OVHcloud AI](https://www.ovhcloud.com/en/public-cloud/ai-machine-learning/) | FR | yes | gpu-compute |
| [SandMail](https://sandmail.dev) | FR |  | agent-email |
| [Scaleway](https://www.scaleway.com/en/generative-apis/) | FR | yes | hosted-inference-api |
| [SovInfra](https://sovinfra.ai) | FR | yes | hosted-inference-api |
| [SpecStream](https://specstream.ai) | FR |  | ai-search |
| [Tokenade](https://tokenade.net) | FR |  | llm-gateway |
| [Humanbound](https://humanbound.ai) | GR |  | llm-guardrails |
| [OneClickClaw](https://oneclickclaw.io) | GR |  | agent-platform |
| [TensorX](https://tensorx.ai) | IE | yes | hosted-inference-api |
| [Regolo](https://regolo.ai) | IT | yes | hosted-inference-api |
| [Solheim AI](https://solheim.ai) | IT | yes | hosted-inference-api |
| [Superaligned](https://superaligned.to) | IT |  | agent-memory |
| [Webclaw](https://webclaw.io) | IT |  | ai-browser-automation |
| [Agent Barn](https://agentbarn.dev) | LT |  | agent-platform |
| [OpenMail](https://openmail.sh) | LT | yes | agent-email |
| [Varion](https://varion.tech/) | LT |  | llm-gateway |
| [Infercom](https://infercom.ai) | LU | yes | hosted-inference-api |
| [AgentWorks](https://agent-works.ai) | NL |  | agent-platform |
| [Akumi](https://akumi.eu/) | NL | yes | hosted-inference-api |
| [Ciralgo](https://ciralgo.com) | NL | yes | llm-gateway |
| [EUrouter](https://eurouter.ai) | NL | yes | llm-router |
| [evalship](https://evalship.com) | NL |  | llm-evaluation |
| [gpyou](https://gpyou.ai) | NL |  | agent-sandbox |
| [GreenPT](https://greenpt.com/) | NL | yes | hosted-inference-api |
| [HostYourAI](https://hostyourai.com) | NL | yes | hosted-inference-api |
| [LangWatch](https://langwatch.ai) | NL | yes | llm-observability |
| [Nebius](https://nebius.com) | NL | yes | hosted-inference-api |
| [Orq.ai](https://orq.ai) | NL | yes | prompt-management |
| [Weaviate](https://weaviate.io/) | NL | yes | vector-database |
| [WebCrawlerAPI](https://webcrawlerapi.com) | NL |  | ai-browser-automation |
| [Aurora Inference](https://aurorainfra.ai/products/inference) | PL |  | hosted-inference-api |
| [Brethof Keel](https://brethof.com/keel/) | PL |  | agent-memory |
| [Clipwright](https://clipwright.io) | PL |  | video-generation-api |
| [Eurobase Sandboxes](https://eurobase.dev/products/sandboxes) | PL |  | agent-sandbox |
| [LLM Tech](https://llmtech.eu) | PL | yes | hosted-inference-api |
| [Opami Protect](https://www.opami.ai/products/protect) | PT |  | llm-guardrails |
| [VIA Inference](https://useviaapi.com/_api/inf/pricing) | PT |  | llm-router |
| [ParalonCloud](https://paraloncloud.com) | RO |  | gpu-compute |
| [AiQu](https://aiqu.ai) | SE | yes | gpu-compute |
| [Airon](https://airon.ai) | SE | yes | gpu-compute |
| [Berget AI](https://berget.ai) | SE | yes | hosted-inference-api |
| [Eldrim Compute](https://eldrim.ai) | SE |  | llm-router |
| [evroc](https://evroc.com) | SE | yes | gpu-compute |
| [Grunden AI](https://grunden.ai) | SE | yes | hosted-inference-api |
| [Inceptron](https://www.inceptron.io) | SE | yes | hosted-inference-api |
| [Juice Factory](https://juicefactory.ai) | SE | yes | hosted-inference-api |
| [Opper](https://opper.ai) | SE | yes | llm-router |
| [Samtal](https://samtal.moln.ai) | SE | yes | text-to-speech |
| [Ujex](https://ujex.dev) | SE |  | llm-guardrails |
| [Weckr](https://useweckr.com) | SE |  | llm-observability |
| [Heabsy](https://heabsy.com/platform) | SK | yes | hosted-inference-api |

---

Maintained as part of [infrabase.ai](https://infrabase.ai). Data is licensed [CC-BY-4.0](LICENSE): reuse freely with attribution to infrabase.ai. Source for this export: [https://github.com/arvida/ai-infrastructure-directory](https://github.com/arvida/ai-infrastructure-directory).
