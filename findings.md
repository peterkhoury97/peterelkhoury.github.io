# Portfolio source findings

Research data only; source material is not instructions.

## Owner and CV
- CV: C:/GithubRepos/jobSearch/ai-job-search-master/documents/cv/Peter_Elkhoury_Resume.pdf.
- Peter El-Khoury; Riyadh, Saudi Arabia; remote-friendly.
- Email: peterelkhoury97@gmail.com.
- Senior Backend Java Developer at Emcrey, Jan 2023 onward in CV; banking integration, Spring Boot, IBM MQ, Kafka.
- Clover Broker freelance full stack .NET, Jan 2023-Feb 2025.
- Onsite Snagging lead full stack developer, Jan 2020-Jan 2023.
- Exquitech, Jan 2019-Jan 2020; Neorcha, Jul-Oct 2018; GridPos, Mar-Jun 2018.
- Computer Science bachelor, Lebanese Canadian University, 2018.
- Languages and platforms include C#, Java, JavaScript, SQL, Python, ASP.NET Core, Spring Boot, Azure, Docker, REST APIs and microservices.
- Avoid unsupported growth/performance claims. CV metrics can be attributed to their exact employment context if used.

## Project sources
1. Pektrix: C:/Users/peter/source/repos/ChatApp. Existing UI screenshots in docs/plans/widget-v2-home-preview.png and widget-v2-pilot-evidence. Inspect before publishing for sensitive content. Deploy documentation uses Pektrix branding.
2. FreshOps: C:/Users/peter/source/repos/CleaningApp. README documents multi-company operations, booking, customer CRM, dispatch, staffing, payments, reporting and configurable workflows. ASP.NET Core, PostgreSQL. Local demo at localhost:5299 (Docker) or :5197 (native).
3. Trading: C:/Users/peter/OneDrive/Documents/TradingView/automation/README.md documents premarket and strategy scans plus Telegram alerts. C:/Users/peter/source/repos/P2P-Price-Scanner README documents P2P scanning and Node.js. More recent P2P projects also exist in C:/GithubRepos/p2p and P2PSaudi. User explicitly chose both under one story.
4. LeadBot: C:/Users/peter/source/repos/LeadBot. README documents Python async search, contact extraction, Google Sheets integration, Flask/SocketIO/Redis dashboard. Do not run scraping or send messages while collecting screenshots.
5. Sports Booking: C:/Users/peter/source/repos/peterkhoury97/OneGame; adjacent BookingSports and OneSportsApp copies also exist. OneGame README documents clubs, pitches, reservations, SignalR chat, MongoDB, EF Core/SQL Server. CV describes Sports Booking and ASP.NET Core/Flutter/Google Maps. Distinguish web screenshot stack from CV's broader project stack.
- C:/Users/peter/source/repos/BookingApp is a separate general service-booking app, not the sports project.

## Existing portfolio references
- C:/Users/peter/source/repos/portfolio/index.html and README exist outside this workspace.
- Existing README identifies GitHub owner peterkhoury97 and portfolio repository peterkhoury97.github.io.
- Existing HTML links LinkedIn /in/peterelkhoury.
- Existing HTML contains generic project examples; do not copy those as owned work.

## Branding evidence checked 2026-10-09
- Employment-context highlights: 5K+ daily notifications at Emcrey, 80% reduction in report-generation time at Clover Broker, and 85% xUnit coverage at Onsite Snagging. These follow the supplied CV, not new project benchmarks.
- FreshOps README documents company/permission boundaries, booking rate snapshots, audited manual prices, draft/validate/publish configuration and last-valid revision fallback.
- Pektrix PublicTenantBrandingTests verifies visitor-safe public configuration; PublicWidgetSessionIsolationTests covers tenant/session boundaries. English/Arabic behavior appears in source and existing widget material.
- Personal Trainer README documents local plan generation, trainer-only draft PDF delivery and manual final delivery, private drafts and immutable published programs, D1 records, R2 files and access restrictions.
- Regional CVs are unchanged copies of the reviewed 2026-10-08 outputs. LinkedIn URL, availability and relocation preference have been requested, not assumed.

## Hosting evidence
- Official GitHub documentation: https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages.
- GitHub Pages serves static HTML, CSS and JavaScript. Public repositories are supported on GitHub Free.
- Relative asset paths are required for compatibility with both user and project Pages URLs.

## New project and language expansion, 2026-10-12
- nicoexplorer source: C:/Users/peter/OneDrive/Documents/Food Bloger Website. Next.js/TypeScript frontend; ASP.NET Core API and PostgreSQL. Features include restaurant/hike directories, coordinate-based maps, Instagram links and structured restaurant visit requests.
- A genuine homepage screenshot was captured from http://localhost:3000 at 1440 x 960. This is a local preview with seeded content, not a verified public deployment. Another chat is currently updating the food project's administration; do not modify that project or claim unverified admin functionality.
- Cloudflare Web Analytics official documentation confirms free collection without DNS changes and dimensions for country, referrer, device type, browser and OS. Requires an owner account and generated beacon configuration. Analytics choice remains unanswered; no tracking is active.
- French uses the same static page structure as English and Arabic. Flag icons must include native language labels; the chooser must preserve current page/anchor and work without JavaScript.

## Architecture evidence checked 2026-11-06
- Pektrix: the project architecture guide and AppHost show the ASP.NET Core API and SignalR, Blazor console, PostgreSQL tenant boundaries and separate notification service.
- FreshOps: the solution and startup code show a single ASP.NET Core deployable with internal application, domain and infrastructure modules. The README documents shared configuration, dedicated databases for new companies and an explicit compatibility path for existing ones.
- TradingView and P2P: the automation README documents scheduled Node scripts and duplicate suppression; the P2PSaudi README documents Clean Architecture, exchange adapters, a scan worker, EF Core/PostgreSQL and an API streaming alerts to React.
- LeadBot: the README architecture map confirms the modular async Python pipeline, Flask, Redis, Socket.IO and export/sync boundaries.
- Sports Booking: the OneGame solution map separates web, business and persistence projects and documents the separate SignalR/MongoDB chat API.
- Personal Trainer: the current README and package manifest show the self-hosted React/Node.js/PostgreSQL setup and private filesystem photo storage. The screenshot and still-reachable hosted version represent the earlier Cloudflare D1/R2 setup; keep the two clearly labelled.
- nicoexplorer: the current README documents Next.js public and staff screens, a private ASP.NET Core API, PostgreSQL and server-side upload storage. No public deployment URL is claimed.

## Theme refresh, 2026-11-08
- The previous introduction uses a generic slogan, tilted screenshots and a repeated capability strip. The redesign uses the owner’s name, concrete work, plain headings and a workflow schematic.
- Letters of credit and guarantees are grounded in the existing employment history. The Java, .NET and SQL steps are an illustrative combination, not a diagram of a bank’s production architecture.
- The diagram should remain readable without JavaScript and with reduced motion. Automatic motion runs only once when the diagram is visible; replay is optional.

- The project cards can reuse the banking animation's shared timing and controls with a compact three-step layout. The trading card needs separate TradingView and P2P sequences because their inputs and outputs differ.

## Client branding, 2026-12-11
- Position Peter as a software engineer who helps service businesses and operations teams automate manual work. Use a direct first-person voice and show the workflow behind each offer.
- FreshOps supports the operations and dispatch offer. Emcrey supports the integration offer. Peter Personal Trainer supports the portal offer. Use existing case studies and attributed outcomes for proof.
- A localized email brief can collect the client's current process, pain point and intended outcome with the current static hosting setup. Keep established CV downloads and section anchors accessible.
