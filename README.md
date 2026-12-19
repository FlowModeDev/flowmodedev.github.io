<a href="https://flowmodedev.github.io/"><img src="assets/banner.svg" width="100%" alt="Mihai Balan: Applied AI engineer · Multi-agent systems architect · Founder. Bucharest, Romania. 2,700+ commits in 36 days; 97 versions released to production, each approved by me; 600+ tasks closed in the project notes; 73,000+ messages with AI agents, 19,800+ tool calls; 7 live sites and one desktop app in beta."></a>

<p align="center">
<a href="https://flowmodedev.github.io/"><img src="assets/btn-open.svg" height="46" alt="Open the portfolio"></a>
<a href="https://flowmodedev.github.io/CV-Mihai-Balan-portfolio-EN.pdf"><img src="assets/btn-pdf-en.svg" height="46" alt="The portfolio as a PDF, English"></a>
<a href="https://flowmodedev.github.io/CV-Mihai-Balan-portofoliu-RO.pdf"><img src="assets/btn-pdf-ro.svg" height="46" alt="The portfolio as a PDF, Romanian"></a>
</p>

<a href="https://flowmodedev.github.io/"><img src="assets/preview.png" width="100%" alt="The portfolio in a browser window, in light mode, and on a phone, in dark mode"></a>

## What you will find

I build software with a team of AI agents that I designed and run myself. I set the product, the architecture and the rules; the agents write the code and the tests and do the research, and nothing reaches production without my approval.

- **32 projects**, each with what it is, how it works and my part in it. They come in five groups: my own products and ventures; for clients, through MesterWeb; AI agents, automation and computer vision; security, cryptography and research; play and experiments.
- **The numbers behind them**: commits, releases to production, tests, search traffic and sales.
- **How I work**: the team of AI agents, the rules they follow and the gate nothing passes without me.
- **Two languages, two themes, any screen**: English and Romanian, light and dark, phone to desktop, plus the same content as a 10-page PDF.

## How the studio works

<img src="assets/flow.svg" width="100%" alt="How the studio works: Me (product, architecture, rules and approvals) → Lead agent (proposes the day’s plan and dispatches the approved tasks (QUEUE)) → AI workers (one per project, up to 4 at once; a REPORT of at most 8 lines) → Checks (tests, a preview deploy and, when needed, an independent reviewer (OpenAI Codex)) → My gate (deploy-prod: pinned commit, live check (sha256 or smoke test), rollback ID logged) → Production (the live sites; the Orbital releases, signed and published by me).">

## Where the work went

<img src="assets/commits.svg" width="100%" alt="Projects by commit count, 11 November – 16 December 2026: Hub · AI team 694 (in use), CodulZilei 396 (live), Impact Utilaje 277 (live), MesterWeb 219 (live), Spaces by the hour 145 (in progress), Wellness Intim 141 (live), Portal 118 (in use), QuantI · PQ internet 102 (research), Orbital · site 66 (live), Orbital · app 60 (beta), OSINT 51 (in use), Detecție Live 49 (in progress); plus 14 smaller projects.">

<img src="assets/activity.svg" width="100%" alt="Commits per day, 11 November – 16 December 2026. 2,705 commits over 24 active days; the peak: 675 on 13 December.">

## The projects

#### My own products and ventures

**[CodulZilei](https://codulzilei.ro)** · live<br>
A Romanian site with discount codes and deals from hundreds of shops. When someone buys through one of its links, the shop pays a commission; that is how the site earns.
<details><summary>How it works</summary>

1. Every few hours it pulls shops and promotions from 4 affiliate networks
2. It keeps the price history, so fake discounts show
3. Every day Claude picks the deal that helps the customer most
4. The customer buys from the shop, the site gets the commission and account holders get points

**My role:** Founder and operator: product, partnerships, marketing, social media and every release.<br>
**Built with:** Cloudflare Workers · D1 · Claude API · 2Performant · Profitshare · Awin · CJ

</details>

**[MesterWeb](https://mesterweb.ro)** · live<br>
My web studio: I build websites and online shops for small businesses and make them easy to find in Google and in AI assistants such as ChatGPT.
<details><summary>How it works</summary>

1. The client picks a package or configures the project on the site
2. An AI sales assistant answers their questions
3. I build the site with my own code and host it on Cloudflare or Vercel
4. Then I maintain it and grow it in Google, for a monthly fee

**My role:** Founder: I sell, deliver and maintain the sites, and I set the offer and the prices.<br>
**Built with:** Cloudflare Workers · D1 · Claude Opus 5.5 · Python tooling

</details>

**[WikiKids](https://wikikids.online)** · live<br>
A learning site for children aged 2–15 and their parents, in Romanian and English: an encyclopedia, courses, games and a 3D island to explore.
<details><summary>How it works</summary>

1. The child reads articles and takes courses with tests and a certificate
2. On the 3D island they complete missions and earn XP
3. WikiBot finds answers in the articles; AI helps only with a parent’s approval
4. Progress stays in the browser, with no cookies, and moves to another device with a QR code

**My role:** The concept is mine: an encyclopedia, games and quizzes that never judge the child. I decided the shop would open as a showcase, without payments, and I approve what goes live.<br>
**Built with:** Static site · WebGL 2 (3D) · Cloudflare

</details>

**[Orbital](https://orbitalmission.app)** · beta<br>
A desktop app (Windows, macOS, Linux) where you talk privately with many AI models and let AI coding agents work safely, each locked in its own container.
<details><summary>How it works</summary>

1. You add your own AI keys; the app keeps them encrypted
2. You chat with any model, within a spending limit
3. A coding agent (Claude Code, Codex, opencode) works in its own container and network
4. Secrets are stripped before anything leaves the computer; updates arrive signed

**My role:** The idea and the product calls are mine: a desktop app, security first, a closed beta with 15 seats. The agents write the code and I publish the releases.<br>
**Built with:** TypeScript · Electron · Node.js 24 · Docker · Cloudflare Pages · D1 · R2

</details>

**[Wellness Intim](https://wellnessintim.ro)** · live<br>
My own wellness brand for couples: spa-style rituals, guides and a selection of products through affiliate links.
<details><summary>How it works</summary>

1. People find the guides in Google
2. Every health claim has a dated source
3. Recommended products lead to partner shops, which pay a commission
4. Visits are measured only with the visitor’s consent

**My role:** Founder and brand lead: concept, design, content and compliance.<br>
**Built with:** Cloudflare Workers · Email Routing · Playwright · GA4

</details>

**Spaces by the hour** · in progress<br>
A marketplace where you rent a photo, video or podcast studio, or an event space, by the hour. Built and tested, not launched yet.
<details><summary>How it works</summary>

1. A host lists the space; AI helps write the listing from photos
2. A guest searches in plain words and sees the free hours
3. They book an hour; the system never lets two people book the same slot
4. Daily limits and a monthly cap keep the AI cost under control

**My role:** I wrote the brief and chose the platforms: web, iOS, Android and Linux. I asked for as much automation as possible for the hosts; the agents build and test.<br>
**Built with:** TypeScript · Next.js 16 · React 19 · Hono · PostgreSQL 17 · Vitest · Playwright

</details>

#### For clients, through MesterWeb

**[Impact Utilaje](https://impactutilaje.ro)** · live<br>
The website of an Ilfov company that rents out backhoe loaders and does earthworks; its job is to bring in calls and requests.
<details><summary>How it works</summary>

1. People find it in Google or through Google and Meta ads
2. An AI chat answers questions using the site’s own pages
3. Visitors call or write on WhatsApp in one tap
4. Every call and click is measured without cookies, so I know what brings clients

**My role:** Through MesterWeb: site, SEO, Google and Meta ads, AI chat and maintenance.<br>
**Built with:** Cloudflare Pages Functions · D1 · Email Routing · Claude Sonnet 5.5 · Google Ads · GA4

</details>

**[Ionela Hair Style](https://ionelahairstyle.ro)** · live<br>
The website of a hair-colouring studio in Ilfov, which the studio can edit on its own.
<details><summary>How it works</summary>

1. Clients see the services and the gallery
2. They send a booking request or write on WhatsApp
3. The studio changes texts, photos and services right on the page

**My role:** Through MesterWeb: I built and delivered the site.<br>
**Built with:** Vercel · in-page CMS

</details>

#### AI agents, automation and computer vision

**Hub · AI team** · in use<br>
The system I use to run all my projects with AI agents: a lead agent splits the work, one agent works on each project, and I approve what goes live.
<details><summary>How it works</summary>

1. The lead agent proposes the day’s plan; I approve it
2. It sends each task to that project’s agent (QUEUE)
3. The agent works, tests and reports back in 8 lines (REPORT)
4. Only I publish to production, with a script that checks and logs every release

**My role:** Architect: I designed the system and run it every day.<br>
**Built with:** Claude Code · Bash · Python · tmux · Codex CLI · MCP · restic

</details>

**Creier** · in use<br>
My digital brain: one place to search the notes of all my projects, used by me and by my AI agents.
<details><summary>How it works</summary>

1. Every 15 minutes it copies every project’s notes into an Obsidian vault
2. It splits them into short passages and indexes them
3. I or an agent ask and get the right passages in milliseconds
4. Agents check it before any new research; files that look secret are never copied

**My role:** I asked for one shared memory for every project that I can read too, in Obsidian and in the Portal. The rule I approved: the agents search here first and only then ask me.<br>
**Built with:** Python · BM25 · Obsidian · cron

</details>

**Portal** · in use<br>
My private control panel, on phone and desktop: everything I run, in one place.
<details><summary>How it works</summary>

1. Content: I approve AI-written posts with one click
2. Tracking: the market bots, sorted e-mail and competitor research
3. Watch: a 3D globe with planes, ships and satellites and live AI detection
4. A Claude agent answers questions and shows what each answer cost

**My role:** I decide what goes into it and how it opens: private only, nothing public. From here I approve posts, see the alerts and follow my projects.<br>
**Built with:** Python · vanilla JS · SQLite · Claude API

</details>

**Telegram assistant** · in use<br>
A private Telegram bot that sends me alerts from all my projects and answers my questions, using Claude.
<details><summary>How it works</summary>

1. The projects send alerts to the bot
2. I ask in plain words or send a photo
3. Claude answers with 16 tools: project data, web search, reminders
4. It can only draft posts, and only after a ‘yes’; it never publishes or deletes

**My role:** I wanted one bot for every project, with alerts and AI. I also decided what it may send: from e-mails, only the sender and the subject.<br>
**Built with:** Python · Telegram Bot API · Anthropic SDK · systemd

</details>

**n8n bots** · in use<br>
Bots that watch the market and the competition day and night and send me short reports, at low cost.
<details><summary>How it works</summary>

1. Scrapers collect news and prices all day
2. A cheap AI model (Haiku) scores each item from 0 to 10
3. Only the important ones reach a stronger model (Opus), which writes the report
4. Alerts are checked on the web before they reach me

**My role:** I choose what the bots watch: finance and my portfolio first, tagged URGENT, then general news in short form.<br>
**Built with:** n8n · Docker · headless Chromium · Claude Haiku · Sonnet · Opus · Semrush API

</details>

**E-mail monitor** · beta<br>
A tool that reads my mailboxes, without changing anything, and sorts every message by importance, so I see the urgent ones first.
<details><summary>How it works</summary>

1. It reads new e-mails, read-only
2. Simple rules and sender memory sort the obvious ones
3. Claude labels the rest: urgent, important, normal or ignored
4. It learns from what I do; message bodies are not stored on disk

**My role:** I asked for all my inboxes to be read in one place and approved the limits: read-only, data kept for 90 days.<br>
**Built with:** Python · Playwright · Claude Opus 5.5 · SQLite

</details>

**Financial analyst** · beta<br>
An AI agent that follows my stock portfolio and writes me investment notes. It never trades.
<details><summary>How it works</summary>

1. It gathers prices and news for my stocks
2. Claude writes a morning note, a summary twice a day and a weekly review
3. It follows a handbook of 22 investing principles
4. The code blocks trading and caps the monthly cost

**My role:** I set the portfolio limits, by group and by position. The agent reads, compares and warns; the trades are mine alone.<br>
**Built with:** Python · Claude Opus 5.5 · Fable 5.2 · web search · Finnhub · SQLite

</details>

**Social posts** · beta<br>
A studio that prepares Facebook and Instagram posts for 4 of my sites; nothing goes out without me.
<details><summary>How it works</summary>

1. Claude writes the text and draws the image in HTML and SVG
2. It looks at its own image and fixes it
3. Numbers and codes in the text are checked against the site’s data
4. I approve each post; it goes out only when I type PUBLICA

**My role:** I set each brand’s style and approve every post.<br>
**Built with:** Python · Claude Opus 5.5 (vision) · Playwright · Meta Graph API

</details>

**OSINT · domains and companies** · in use<br>
An internal tool for competitor research and for checking domains and companies from public sources. Companies and domains only, not people.
<details><summary>How it works</summary>

1. I describe the target in plain words; Claude extracts it and a fixed filter decides
2. Open-source tools run in throwaway containers
3. Claude writes the report in about a minute
4. It also watches my own sites: certificates, injected scripts, look-alike domains

**My role:** I asked for a tool for competitors, domains and companies, with the results in the Portal. I give it the targets and confirm every request before it runs.<br>
**Built with:** Python · Docker · theHarvester · SpiderFoot · Claude Opus 5.5

</details>

**SEO outreach** · in progress<br>
A tool that helps me earn links from other sites to mine, the honest way. Pilot stage; no e-mail sent yet.
<details><summary>How it works</summary>

1. Claude searches the web for suitable sites
2. It scores them and drafts a personal e-mail
3. Nothing is sent until I click ‘Approve’
4. The code enforces a 90-day pause per domain, an opt-out list and a daily budget

**My role:** I asked for my part to be a single button: the system finds, checks and writes, and I read and press ‘Approve’. No paid links and no mass mailing.<br>
**Built with:** Python · Claude web search · SQLite · SMTP

</details>

**impozitlocal.ro** · parked<br>
An experiment: a site about local taxes, built and run by AI agents, with a human who is legally responsible. Paused for now.
<details><summary>How it works</summary>

1. Two agents read the council decisions separately
2. A third compares their figures cell by cell
3. Every official source has a SHA-256 fingerprint
4. Pages are labelled as AI-generated, as the AI Act requires

**My role:** Initiator and operator: I designed the experiment and I am legally accountable.<br>
**Built with:** Astro · Preact · Cloudflare Workers · Claude

</details>

**Detecție Live** · in progress<br>
An app that counts people, cars and objects in a video, in real time and anonymously, on an ordinary server with no graphics card. It is also my thesis topic.
<details><summary>How it works</summary>

1. It takes the browser camera, a video or a public stream
2. A YOLO model, sped up with OpenVINO, finds people and objects in every frame
3. A tracker follows them, so the same person is counted once
4. Nothing is saved: no images, faces or names; everything is erased when it stops

**My role:** Author: the specs, privacy rules, measurements and the thesis.<br>
**Built with:** Python · YOLO11 · YOLO26 · YOLOE · OpenVINO · ByteTrack · OpenCV

</details>

#### Security, cryptography and research

**QuantI · post-quantum internet** · research<br>
A private internet in the style of Tor, protected against future quantum computers too. In development.
<details><summary>How it works</summary>

1. Traffic passes through several relays, in layers, so no relay knows both who you are and where you go
2. Every key exchange combines a classic and a post-quantum algorithm
3. A small chain keeps the list of trusted relays
4. Signatures are triple, so breaking one kind of maths is not enough

**My role:** The idea is mine, and I asked for the stronger cryptography in both the signatures and the key exchange. The agents wrote the code, the tests and the specification.<br>
**Built with:** Node.js 24 · OpenSSL 3.5 · ML-KEM · ML-DSA · SLH-DSA · ChaCha20-Poly1305 · SOCKS5

</details>

**[Baryon](https://github.com/FlowModeDev/baryon)** · research<br>
An experimental open-source cryptocurrency: a fork of Neptune Core, with private transactions by default. Unaudited, on test networks only; test coins have no value.
<details><summary>How it works</summary>

1. Anyone can mine with an ordinary processor (RandomX)
2. Transactions and blocks carry STARK proofs, made with Triton VM
3. New coins only as block rewards: nothing premined, nothing sold

**My role:** The idea, the design and the decisions are mine.<br>
**Built with:** Rust · RandomX · Triton VM · STARK

</details>

**Dead man’s switch** · in progress<br>
A safety service: if I do not check in at the agreed time, it starts sending messages.
<details><summary>How it works</summary>

1. It waits for a check-in at a set time
2. If none comes, it sends a reminder
3. Then it sends more and more urgent messages, step by step

**My role:** I approved the alert steps and asked to control it from the Portal and from Telegram. Only I can switch on the real mode.<br>
**Built with:** TypeScript · Cloudflare Workers · Durable Objects · systemd

</details>

**Market study · Solana** · parked<br>
A study: can trading new Solana tokens make money? The answer was no, so I stopped it before risking any money.
<details><summary>How it works</summary>

1. It recorded 24 hours of data: 10,591 launches
2. It tested 5,280 strategy variants
3. The best ones were rechecked on fresh data
4. None was reliably profitable after costs

**My role:** Initiator: I commissioned the study and stopped the project on the data.<br>
**Built with:** Node.js · WebSocket · Solana JSON-RPC

</details>

#### Play and experiments

**FlowTerm** · play<br>
My own SSH client: a desktop app for connecting to servers, with tabs and file transfer. Built in about 14 hours.
<details><summary>How it works</summary>

1. I save my servers once
2. I open them in terminal tabs
3. I move files in a built-in file browser (SFTP)
4. Colour themes are generated from a picture

**My role:** The first project on the new server: I wanted an SSH client in the style of Termius, but to my own taste. I asked for the features, the agent wrote the code.<br>
**Built with:** TypeScript · Electron · React 19 · xterm.js · ssh2

</details>

**3D globe · Bucharest** · play<br>
An open-source 3D globe (God’s Eye View, by Bilawal Sidhu) that I run on my server, centred on Bucharest and wired into my Portal.
<details><summary>How it works</summary>

1. It shows planes, ships and satellites on a 3D globe
2. I added a local data service for the Portal’s Claude agent
3. And an air-quality estimate when stations send no data

**My role:** I self-hosted the open-source project and wired it into my portal.<br>
**Built with:** Node.js · Vite · 3D globe

</details>

**Network visibility** · play<br>
A page for the Portal that shows which devices are on my own networks, by listening only.
<details><summary>How it works</summary>

1. It listens passively, without sending anything
2. It lists the devices it sees
3. It refuses public interfaces and non-private networks

**My role:** I wanted to see what is connected to my own networks, with no active scanning and without touching anyone else’s.<br>
**Built with:** bettercap (passive) · Bash

</details>

**Tooling review** · play<br>
A review of AI and developer tools, to choose what my agents use.
<details><summary>How it works</summary>

1. I went through the index of 703 ‘awesome’ lists
2. I read five in detail
3. I also checked 26 repositories for leaked secrets: no real one found

**My role:** I commissioned the review and chose what to adopt.<br>
**Built with:** Claude Code research agents · gitleaks

</details>

**Infrastructure** · in use<br>
The inventory and plan for my computers and server: what runs where, backup and AI training on the graphics card at home.
<details><summary>How it works</summary>

1. 9 research agents studied the options
2. 52 claims checked before deciding
3. Result: a plan for the server, the home PC, local models and backup

**My role:** I asked for the inventory and the plan, and I decide what runs at home and what stays on the server.<br>
**Built with:** Claude Code workflows · restic · Docker

</details>

**Mafia** · stopped<br>
A multiplayer phone game (Android and iOS), with game lobbies and an AI assistant. It got close to launch, but the code was not kept.
<details><summary>How it works</summary>

1. Players meet in a game lobby
2. They play together on their phones; an AI assistant helps

**My role:** The idea and the development were mine, with help from AI.<br>
**Built with:** mobile · multiplayer

</details>

**Clothing brand** · idea<br>
An idea for a clothing brand with my own prints and embroidery, made only to order, with no stock.
<details><summary>How it works</summary>

1. A customer orders from my own shop
2. A print-on-demand partner makes it and ships worldwide
3. No stock and no unsold goods

**My role:** The idea and the business model.

</details>

**Home PC as a server** · in progress<br>
My home desktop, with an RTX 2070 Super graphics card, works as extra computing power and storage for the server.
<details><summary>How it works</summary>

1. The server sends a job to the home PC
2. The PC runs it in Docker, on the graphics card when needed (AI models, training)
3. The server gets 400 GB of storage there, and Orbital an isolated space with access to the graphics card
4. The result goes back to the server
5. When idle, the PC sleeps

**My role:** I did the Windows side myself. I also set the rule: the server controls only the Linux box, not Windows.<br>
**Built with:** WSL2 · Docker · Ollama · CUDA

</details>

## What comes next

<img src="assets/next.svg" width="100%" alt="What comes next: Spaces by the hour: The web app is built and tested; the public launch comes next, under its own brand.; Orbital: The closed beta has 15 seats; a public beta comes next.; Baryon: A public test network comes next. A main network waits for an external audit; there is no date.; QuantI: On its roadmap: decentralisation, then traffic that is harder to recognise.; Detecție Live: It is also my thesis topic, in preparation.">

## How this page is made

- **One HTML file**, about 1 MB. The fonts, the screenshots and the data are inside it: no trackers, no cookies, no requests to other servers.
- **One data file in two languages** feeds the page, the PDFs and the pictures on this page, so the numbers are the same everywhere.
- **The PDFs are the same page**, printed by headless Chromium: tagged, with clickable links.
- **This repository holds the build output.** The source, with the research behind every claim, is private.

## Contact

[balanmihai724@gmail.com](mailto:balanmihai724@gmail.com) · [LinkedIn](https://www.linkedin.com/in/mihai-balan-dev/) · [mesterweb.ro](https://mesterweb.ro) · [codulzilei.ro](https://codulzilei.ro) · [orbitalmission.app](https://orbitalmission.app) · [github.com/FlowModeDev](https://github.com/FlowModeDev)
