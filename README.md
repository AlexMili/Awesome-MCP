# Awesome MCP [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers, clients, SDKs and tools.

The Model Context Protocol (MCP) is an open protocol published by [Anthropic](https://www.anthropic.com/) in November 2024. It lets LLM apps connect to external data and tools. This list covers the whole ecosystem around the protocol, organized **by use case** so you can find what you need fast.

_Servers are grouped by what they do. Each row shows the real language, repository activity (last push) and stars. **✅ = official / first-party.** Activity legend: 🟢 ≤3 mo · 🟡 ≤1 yr · 🔴 >1 yr · 🗄️ archived · ❔ unknown. Signals auto-refreshed; last update 2026-12-14._

## Contents

- [Servers](#servers)
  - [Dev, Code & Git](#dev-code--git) (19)
  - [Databases & Data](#databases--data) (2)
  - [Cloud, DevOps & Monitoring](#cloud-devops--monitoring) (8)
  - [Web, Search & Browser](#web-search--browser) (12)
  - [Productivity, Docs & Knowledge](#productivity-docs--knowledge) (11)
  - [Communication & Social](#communication--social) (12)
  - [Commerce, Ads & Business](#commerce-ads--business) (7)
  - [AI, Agents & Memory](#ai-agents--memory) (13)
  - [Media & 3D](#media--3d) (6)
  - [Finance & Crypto](#finance--crypto) (5)
  - [Other](#other) (7)
- [Clients](#clients)
- [SDKs](#sdks)
- [Tools](#tools)

## ⭐ Featured

Standout community servers by traction and activity.

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [SocialRouter](https://github.com/socialrouter/mcp) | Unified API to fetch social media data across LinkedIn, Instagram, X, Reddit, TikTok, YouTube, and more, with automatic provider failover. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 3w | 1 |
| [MarkItDown](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp) ✅ | Lightweight STDIO and SSE MCP server for calling MarkItDown. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 11d | 201.6k |
| [Playwright](https://github.com/microsoft/playwright-mcp) ✅ | Provides browser automation capabilities using Playwright. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 3d | 41k |
| [Official Github](https://github.com/github/github-mcp-server) ✅ | Seamless integration with GitHub APIs, enabling advanced automation and interaction capabilities for developers and tools. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 0d | 35.3k |
| [Blender](https://github.com/ahujasid/blender-mcp) | Interact with and control Blender using prompt assisted 3D modeling, scene creation, and manipulation. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 1d | 38.8k |
| [AWS](https://github.com/awslabs/mcp) ✅ | A suite of specialized MCP servers that bring AWS best practices directly to your development workflow. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 2d | 10k |
| [XcodeBuildMCP](https://github.com/cameroncooke/XcodeBuildMCP) | Provides Xcode-related tools for integration with AI assistants and other MCP clients. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 2d | 6.6k |
| [WhatsApp](https://github.com/lharries/whatsapp-mcp) | Search your personal Whatsapp messages, search your contacts and send messages to either individuals or groups. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🔴 1y | 7.1k |
| [Obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) | Interact with Obsidian. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟡 3mo | 4.6k |

> The canonical reference servers live in [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — listed by category below.

## Servers

### Dev, Code & Git

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [FileSystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) ✅ | Secure file operations with configurable access controls. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Github](https://github.com/modelcontextprotocol/servers/tree/main/src/github) ✅ | Repository management, file operations, and GitHub API integration. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Gitlab](https://github.com/modelcontextprotocol/servers/tree/main/src/gitlab) ✅ | GitLab API, enabling project management. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Git](https://github.com/modelcontextprotocol/servers/tree/main/src/git) ✅ | Tools to read, search, and manipulate Git repositories. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Official Github](https://github.com/github/github-mcp-server) ✅ | Seamless integration with GitHub APIs, enabling advanced automation and interaction capabilities for developers and tools. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 0d | 35.3k |
| [XcodeBuildMCP](https://github.com/cameroncooke/XcodeBuildMCP) | Provides Xcode-related tools for integration with AI assistants and other MCP clients. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 2d | 6.6k |
| [Filesystem](https://github.com/mark3labs/mcp-filesystem-server) | File operations with configurable access controls. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🔴 1y | 699 |
| [Muvon/octocode](https://github.com/Muvon/octocode) | Semantic code indexer with GraphRAG knowledge graph and MCP server. Tree-sitter AST parsing, ast-grep structural search, code signatures view. 13+ languages. Local-first, Apache 2.0. | <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/white"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="18" alt="Rust" title="Rust"></picture> | 🟢 9d | 531 |
| [Node.js](https://github.com/hyperdrive-eng/mcp-nodejs-debugger) | Gives Cursor or Claude Code access to Node.js at runtime to help you debug. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🗄️ archived | 300 |
| [VSCode Devtools (Bifrost)](https://github.com/biegehydra/BifrostMCP) | Connect to VSCode IDE and use semantic tools like `find_usages`. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟡 8mo | 225 |
| [unslop](https://github.com/avivgerz-hue/unslop) | Audits UI code for AI-generated design slop with 72 rules and generates refactor plans, exposed through 4 tools. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 87 |
| [mcp-probe-kit](https://github.com/mybolide/mcp-probe-kit) | Spec-driven dev workflow server for coding agents: orchestrated start_feature/start_bugfix, resumable plans, and a converge gate requiring spec/test/review evidence. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 4w | 41 |
| [Apple Docs 2.0 MCP](https://github.com/mishafyi/Apple-Docs-2.0-MCP) | Searches and reads Apple's developer documentation, Human Interface Guidelines and 1,700 WWDC sessions with code, with an offline index of 336,629 pages. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 13d | 32 |
| [repomap](https://github.com/SylphxAI/repomap) | Local code graph for agents: hybrid search, symbol context with callers and callees, call paths, and change impact including git diff, plus a graph UI. | <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/white"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="18" alt="Rust" title="Rust"></picture> | 🟢 1d | 19 |
| [Hoofy](https://github.com/HendryAvila/Hoofy) | Spec-driven development companion with persistent memory (SQLite + FTS5 + knowledge graph), adaptive change pipeline, and greenfield project pipeline with Clarity Gate. 32 MCP tools, single binary, zero dependencies. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟡 9mo | 16 |
| [Bestax](https://github.com/allxsmith/bestax/tree/main/bestax-mcp) | Gives coding agents the props, examples, CSS variables and Agent Skills for the Bestax React component library (Bulma v1), served offline from a bundled index. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 15 |
| [preflight](https://github.com/preflight-dev/preflight) | 24-tool MCP server for Claude Code that scores prompts before execution, catches ambiguity, tracks correction patterns, and estimates token cost — reduces wasted tokens from vague prompts. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟡 8mo | 14 |
| [CocoIndex Code](https://github.com/cocoindex-io/cocoindex-code) | Semantic code search for coding agents over a local repository, with tree-sitter AST chunking, incremental re-indexing and local or cloud embeddings, served to MCP clients as a search tool over stdio. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 0d | 0 |
| [RealUserQA](https://github.com/IRL-MCPs/real-user-qa-mcp) | Real human QA testers test your URL, signup, or checkout flow and return a 3-minute bug video Hosted at realuserqa.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |

### Databases & Data

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [PostgreSQL](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) ✅ | Read-only database access with schema inspection. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Sqlite](https://github.com/modelcontextprotocol/servers/tree/main/src/sqlite) ✅ | Database interaction and business intelligence capabilities. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |

### Cloud, DevOps & Monitoring

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [AWS Knowledge Base Retrieval](https://github.com/modelcontextprotocol/servers/tree/main/src/aws-kb-retrieval-server) ✅ | Retrieve information from the AWS Knowledge Base using the Bedrock Agent Runtime. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Sentry](https://github.com/modelcontextprotocol/servers/tree/main/src/sentry) ✅ | Retrieving and analyzing issues from Sentry.io. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [AWS](https://github.com/awslabs/mcp) ✅ | A suite of specialized MCP servers that bring AWS best practices directly to your development workflow. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 2d | 10k |
| [Cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) ✅ | Deploy, configure & interrogate your resources on the Cloudflare developer platform (e.g. Workers/KV/R2/D1). | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 7w | 4.5k |
| [stackql](https://github.com/stackql/stackql) | SQL for cloud APIs. Query AWS, GCP, Azure and dozens of other providers with SQL. Includes an MCP server for agent access. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 1d | 1.2k |
| [ZenML](https://github.com/zenml-io/mcp-zenml) | Chat with your MLOps and LLMOps pipelines using the official ZenML MCP server. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 4d | 49 |
| [Raygun](https://github.com/MindscapeHQ/mcp-server-raygun) | Interact with your crash reporting and real using monitoring data on your Raygun account. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟡 3mo | 31 |
| [StayedLive](https://github.com/IRL-MCPs/stayed-live-mcp) | 24/7 website, competitor change, restock, and backlink takedown monitor Hosted at stayedlive.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |

### Web, Search & Browser

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Puppeteer](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) ✅ | Browser automation and web scraping. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Brave Search](https://github.com/modelcontextprotocol/servers/tree/main/src/brave-search) ✅ | Web and local search using Brave's Search API. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Fetch](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) ✅ | Web content fetching and conversion for efficient LLM usage. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Playwright](https://github.com/microsoft/playwright-mcp) ✅ | Provides browser automation capabilities using Playwright. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 3d | 41k |
| [Youtube](https://github.com/anaisbetts/mcp-youtube) | Uses `yt-dlp` to download subtitles from YouTube. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟡 4mo | 555 |
| [Agent360 Browser MCP](https://github.com/agent360dev/browser-mcp) | Drives your signed-in Chrome through an extension, up to 20 agents at once in their own tab groups, and pauses to ask you on screen for a 2FA code, a CAPTCHA or a decision. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 1d | 71 |
| [Kagi](https://github.com/ac3xx/mcp-servers-kagi) | A Model Context Protocol server implementation for Kagi's API. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🔴 2y | 44 |
| [newsmcp](https://github.com/pranciskus/newsmcp) | Real-time world news for AI agents — events clustered from hundreds of sources, classified by 12 topics and 30+ geographic regions, ranked by importance. Free, no API key required. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟡 9mo | 34 |
| [Arcmira: YouTube Transcript Search](https://github.com/arcmira/mcp) | Searches indexed YouTube transcripts for timestamped quotes, speaker appearances, sponsors, and recommendations. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 3d | 33 |
| [You.com](https://github.com/youdotcom-oss/mcp) | Hosted web search MCP that works without an API key, about 100 searches a day. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 29 |
| [computer-use-mini](https://github.com/joenayer/computer-use-mini) | Local Rust MCP server and Chrome extension for driving your real signed-in Chrome and desktop apps in the background. | | | |
| [OverseasSalary](https://github.com/IRL-MCPs/overseas-salary-mcp) | Global 2026 offshore salary benchmark estimates and hiring plans Hosted at overseassalary.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |

### Productivity, Docs & Knowledge

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [MarkItDown](https://github.com/microsoft/markitdown/tree/main/packages/markitdown-mcp) ✅ | Lightweight STDIO and SSE MCP server for calling MarkItDown. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 11d | 201.6k |
| [Google Drive](https://github.com/modelcontextprotocol/servers/tree/main/src/gdrive) ✅ | File access and search capabilities for Google Drive. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) | Interact with Obsidian. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟡 3mo | 4.6k |
| [anymd](https://github.com/SylphxAI/anymd) | Converts PDF, DOCX, PPTX, XLSX/CSV, EPUB, HTML/URLs, images and audio/video to clean Markdown for agents, with read, search and inspect tools; local, no API key. | <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/white"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="18" alt="Rust" title="Rust"></picture> | 🟢 2w | 1.1k |
| [Taskade MCP](https://github.com/taskade/mcp) ✅ | Official Taskade MCP server with 50+ tools for managing workspaces, projects, tasks, custom AI agents, knowledge bases, and workflow automations. Includes OpenAPI-to-MCP codegen. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 2d | 174 |
| [open-mcp-apps](https://github.com/2nd1st/open-mcp-apps) | MCP Apps engine where the AI builds interactive UI apps — todo boards, habit trackers, dashboards — that persist across conversations, backed by data collections. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 8w | 40 |
| [BookWithHuman](https://github.com/IRL-MCPs/book-with-human-mcp) | Real human assistants call venues that do not offer online booking and lock in your slot Hosted at bookwithhuman.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [GetRealQuotes](https://github.com/IRL-MCPs/get-real-quotes-mcp) | Real human operators call local vendors and return 3 itemized quotes Hosted at getrealquotes.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [HumanCancel](https://github.com/IRL-MCPs/human-cancel-mcp) | Real human advocates sit on hold to cancel subscriptions and negotiate lower bills Hosted at humancancel.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [PortalFiler](https://github.com/IRL-MCPs/file-it-mcp) | Submit legacy web forms and business or civic portals with verified confirmation proof Hosted at portalfiler.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [ShareMyReport](https://github.com/IRL-MCPs/share-my-report-mcp) | Turn HTML reports, proposals, and styled Markdown documents into live tracked web pages Hosted at sharemyreport.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |

### Communication & Social

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Slack](https://github.com/modelcontextprotocol/servers/tree/main/src/slack) ✅ | Channel management and messaging capabilities. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [WhatsApp](https://github.com/lharries/whatsapp-mcp) | Search your personal Whatsapp messages, search your contacts and send messages to either individuals or groups. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🔴 1y | 7.1k |
| [Atomic Mail](https://github.com/Atomic-Mail/atomic-mail-agentic) | Gives an agent its own mailbox: it registers an address by proof of work, then reads, sends and searches over JMAP. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 6d | 261 |
| [Mailtrap](https://github.com/mailtrap/mailtrap-mcp) | Sends transactional and bulk email, manages templates, contacts, domains and webhooks, and reads email logs and sending stats. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 3d | 66 |
| [/call-me](https://github.com/radres/call-me) | Rings the user's phone (iPhone or Android) so an agent can ask a question out loud and get the spoken answer back as text, keep the line open for follow-ups, or send a text; a hosted remote server with no auth that needs the /call-me phone app. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 1d | 50 |
| [call4me](https://github.com/skeptrunedev/call4me) | Places real phone calls to businesses for the user (bookings, appointments, cancellations), navigates phone menus and returns the transcript and outcome; hosted at call4.me/mcp with OAuth. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 21 |
| [Telegram Archive](https://github.com/GeiserX/telegram-archive-mcp) | Searches messages, browses chats and reads archived Telegram history from a Telegram-Archive instance, over stdio or HTTP. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 0d | 17 |
| [SocialRouter](https://github.com/socialrouter/mcp) | Unified API to fetch social media data across LinkedIn, Instagram, X, Reddit, TikTok, YouTube, and more, with automatic provider failover. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 3w | 1 |
| [Automata](https://github.com/ju-li/automata-mcp) | Scoped, revocable access to WhatsApp, Telegram, PostgreSQL and email (IMAP), limited per chat, table, folder and tool. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 0d | 0 |
| [InkCardHQ](https://github.com/IRL-MCPs/ink-card-mcp) | Real pen-written cards and physical gift cards, mailed from our card desk Hosted at inkcardhq.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [SendRealInk](https://github.com/IRL-MCPs/send-real-ink-mcp) | Send real handwritten letters on heavy stationery with real pen ink and postage stamps Hosted at sendrealink.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [USPSProof](https://github.com/IRL-MCPs/usps-proof-mcp) | Send physical USPS First-Class and Certified Mail with Return Receipt directly from chat Hosted at uspsproof.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |

### Commerce, Ads & Business

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Coupang MCP](https://github.com/uju777/coupang-mcp) | Korean e-commerce (Coupang) product search with Rocket Delivery filtering. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟡 8mo | 19 |
| [Frihet](https://github.com/Frihet-io/frihet-mcp) | AI-native business management with 31 tools for invoicing, expenses, clients, products, quotes, and tax compliance (VeriFactu). Multi-currency, OCR, and Stripe Connect. Supports stdio and remote Streamable HTTP with OAuth 2.0. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 15 |
| [FloristDrop](https://github.com/IRL-MCPs/florist-drop-mcp) | Same-day local flower delivery arranged directly with top-rated neighborhood florists Hosted at floristdrop.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [HumanSecretShop](https://github.com/IRL-MCPs/human-secret-shop-mcp) | Real human mystery shoppers audit competitor sales funnels, demos, packaging, and onboarding Hosted at humansecretshop.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [PostEscrow](https://github.com/IRL-MCPs/post-escrow-mcp) | Direct-publisher guest posts backed by 12-month live escrow Hosted at postescrow.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [PrintDropHQ](https://github.com/IRL-MCPs/print-drop-mcp) | Preflight, print, and ship menus, flyers, posters, stickers, business cards, and booklets Hosted at printdrophq.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |
| [SubmitMyDir](https://github.com/IRL-MCPs/submit-my-dir-mcp) | Launch your product across 50+ startup & AI directories Hosted at submitmydir.com/mcp with OAuth 2.1. | 🌐 | 🟢 0d | 1 |

### AI, Agents & Memory

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) ✅ | Knowledge graph-based persistent memory system. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Concord MCP](https://github.com/Get-Concord-AI/concord-mcp) | Local-first shared work-state for coding agents: presence, file claims, messaging, handoffs and review packets so multiple agents (Claude Code, Cursor, Codex, etc.) can coordinate on one repo. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 3d | 2.1k |
| [deja-vu](https://github.com/vshulcz/deja-vu) | Local cross-agent session memory MCP server and CLI across 48 coding agents (Claude Code, Codex, Cursor, OpenCode, Gemini CLI) backed by a local inverted index with secret redaction. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 1d | 1.8k |
| [SandBase CLI](https://github.com/sandbaseai/cli) | Local MCP bridge that connects 25 AI clients to 2,000+ models and APIs through six MCP tools. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 7d | 184 |
| [Free LLM API Hub](https://github.com/pacocartones/free-llm-api-hub/tree/main/packages/mcp) | Read-only stdio MCP server over a dataset of LLM APIs with a free tier or trial credit: filter providers by modality, card and phone requirements, read an entry with its source page and verification date, and get an OpenAI-client config. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 1d | 180 |
| [OpenAI](https://github.com/pierrebrunelle/mcp-server-openai) | Query OpenAI models directly from Claude. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🔴 2y | 84 |
| [EGC](https://github.com/Fmarzochi/EGC) | Persistent cross-session memory MCP server for 13+ AI coding tools. SQLite-backed state survives context resets and keeps Claude Code, Cursor, Gemini CLI, Codex, and more in sync. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 1d | 74 |
| [Mnemosyne OS](https://github.com/Mnemosyne-OS/Mnemosyne-Neural-OS/tree/main/packages/mcp) | Stdio MCP server for Mnemosyne OS, a desktop memory app. Watched folders feed separate vaults on the user's machine, searched by vector and local BM25. Open core: the MCP server is MIT, the memory engine ships closed in the desktop app. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 36 |
| [Mnemoverse](https://github.com/mnemoverse/mcp-memory-server) | Hosted memory server for AI agents over MCP. Tell it a recalled memory helped or misled, and it re-ranks what comes back next. Shared rooms for multi-agent work. One key or OAuth across Claude Code, Cursor, VS Code and ChatGPT. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 3d | 30 |
| [Selvedge](https://github.com/masondelan/selvedge) | Local stdio MCP server and CLI for saving coding decisions, reasons, and rejected approaches in SQLite and retrieving them across sessions. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 5d | 28 |
| [WritBase](https://github.com/Writbase/writbase) | MCP-native task management for AI agent fleets with multi-agent permissions, delegation safety, and full provenance. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟡 8mo | 12 |
| [Model Salt](https://github.com/modelsalt/model-salt) | Adds outside randomness to creative requests, so one prompt gives a different answer each time it runs. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 3w | 10 |
| [ClickHouse Loom](https://github.com/ClickHouse/loom) | Self-hosted MCP memory server for coding agents that links lessons to the functions and files they name and flags them when that code changes, with a code index, document search and run history on the same server. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 0d | 0 |

### Media & 3D

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Blender](https://github.com/ahujasid/blender-mcp) | Interact with and control Blender using prompt assisted 3D modeling, scene creation, and manipulation. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 1d | 38.8k |
| [Funplay MCP for Unity](https://github.com/FunplayAI/funplay-unity-mcp) | Unity Editor MCP server with execute_code, play mode automation, screenshots, input simulation, prompts, and resources. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" width="18" alt="C#" title="C#"> | 🟢 4d | 339 |
| [DESIGN:OS 3D Blender](https://github.com/jangtrinh/design-os-3d-blender) | Free stdio server for Blender 5.2 LTS that lets an agent check the Blender runtime, query a bpy knowledge base, validate a part spec and run a headless Blender pass that must report success, for parametric parts with glTF/STL export; source-available (PolyForm Shield). | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 3d | 144 |
| [RunAPI](https://github.com/runapi-ai/mcp) | MCP server for model discovery and AI image, video, music/audio, text-to-speech, and LLM jobs via RunAPI. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 6d | 58 |
| [Magic Hour](https://github.com/magichourhq/magic-hour-mcp) | Hosted first-party server that lets agents generate and edit video, images, and audio through Magic Hour's API. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 1d | 10 |
| [YouTube Transcript](https://github.com/tubeagentkit/youtube-mcp) | Fetches YouTube transcripts, searches videos and channels, and lists channel uploads and playlists via the getyoutubetranscript.com API, as a local stdio server or a hosted endpoint. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 2d | 9 |

### Finance & Crypto

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Equibles](https://github.com/daniel3303/Equibles) | Self-hosted financial data MCP server for US companies: SEC filings with full-text search, XBRL financial statements, 13F holdings, insider and congressional trades, short interest and FRED macro series. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" width="18" alt="C#" title="C#"> | 🟢 0d | 258 |
| [Tapetide](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp) | Indian stock market (NSE and BSE) data for about 8,200 stocks through 55 tools: live quotes, financials, technicals, a 326-ratio fundamental screener and a technical screener, analyst ratings, shareholding, FII/DII flows, option chains and IV, parsed filings, IPOs, and portfolio and watchlist tracking. Runs locally over stdio or as a hosted Streamable HTTP endpoint with OAuth 2.1. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 2w | 157 |
| [DexPaprika](https://github.com/coinpaprika/dexpaprika-mcp) | On-chain DEX data from DexPaprika across 35 chains: networks, DEXes, pool and token search, token prices, pool OHLCV and swaps. Runs locally over stdio or as a hosted Streamable HTTP endpoint. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 1d | 122 |
| [CoinPaprika](https://github.com/coinpaprika/coinpaprika-mcp) | Crypto market data from CoinPaprika: prices and tickers for 12,000+ coins, exchanges and markets, historical OHLCV, coin search and price conversion. Runs locally over stdio or as a hosted Streamable HTTP endpoint. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 1d | 30 |
| [KovaTools Studio](https://github.com/hugo12358/kovatools-mcp-server) | Stateless zero-retention remote Streamable HTTP and stdio MCP server (12 tools, 11 keyless) for B2B invoice and VAT audits, EU VIES lookup, EN 16931 and XRechnung XML validation, Japan T-number check, ECB FX conversion, and contract redlining. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 1d | 1 |

### Other

| Server | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Google Maps](https://github.com/modelcontextprotocol/servers/tree/main/src/google-maps) ✅ | Location services, directions, and place details. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 92.8k |
| [Stdio](https://github.com/modelcontextprotocol/python-sdk/blob/main/src/mcp/server/stdio.py) ✅ | Communicate with an MCP client through standard input/output streams. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 2d | 25.1k |
| [Websocket](https://github.com/modelcontextprotocol/python-sdk/blob/main/src/mcp/server/websocket.py) ✅ | WebSocket server transport. This is an ASGI application, suitable to be used with a framework like Starlette and a server like Hypercorn. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 2d | 25.1k |
| [AppleScript](https://github.com/joshrutkowski/applescript-mcp) | Implements interaction with macOS via AppleScript. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 8d | 398 |
| [SheetsData](https://github.com/octoco-ltd/sheetsdata-mcp) | Instant access to electronic component datasheets for AI agents — specs, pinouts, package info, absolute max ratings extracted from manufacturer PDFs on demand. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟢 10d | 14 |
| [domain-mcp](https://github.com/joachimBrindeau/domain-mcp) | MCP server to search, register, and manage domains (availability, DNS, WHOIS) via Dynadot API. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟡 3mo | 13 |
| [Fulcra Context](https://github.com/fulcradynamics/fulcra-context-mcp) | Query your personal health, sleep, workout, location, calendar and annotation data stored in Fulcra. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 0d | 0 |

## Clients

| Client | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [n8n](https://github.com/nerding-io/n8n-nodes-mcp) | interact with Model Context Protocol (MCP) servers in your n8n workflows. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟡 11mo | 3k |
| [eechat](https://github.com/Lucassssss/eechat) | An open-source, cross-platform desktop application that seamlessly connects with full support for MCP, across Linux, macOS, and Windows. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🟡 4mo | 355 |
| [Off Grid AI Desktop](https://github.com/off-grid-ai/off-grid-ai-desktop) | Local-first macOS app that runs a full AI suite on-device (LLM chat, image generation, transcription, memory/RAG) and connects to MCP servers as a client, with no account or telemetry. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 1d | 209 |
| [SandBase Harness](https://github.com/sandbaseai/sandbase-harness) | Local-first TypeScript agent runtime that connects agents to stdio and URL-based MCP servers, with persistent sessions, sandboxed tools, memory, credentials, audit logs, and replay. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 2w | 643 |
| [FLUJO](https://github.com/mario-andreschak/FLUJO) | Local-first visual AI agent builder and MCP client with server management, tool inspection, multi-model chat, and workflow debugging. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 0d | 678 |

## SDKs

### Official

Core SDKs maintained by the MCP organization.

| SDK | Notes | Activity | ⭐ |
|---|---|:--:|--:|
| [Python](https://github.com/modelcontextprotocol/python-sdk) | Reference implementation, most widely used. | 🟢 2d | 25.1k |
| [TypeScript](https://github.com/modelcontextprotocol/typescript-sdk) | Reference implementation for Node.js/browser. | 🟢 6d | 13.9k |
| [Rust (rmcp)](https://github.com/modelcontextprotocol/rust-sdk) | Official Rust SDK with proc macros. | 🟢 0d | 4.2k |
| [Go](https://github.com/modelcontextprotocol/go-sdk) | Official Go SDK, maintained with Google. | 🟢 1d | 5.5k |
| [Kotlin](https://github.com/modelcontextprotocol/kotlin-sdk) | Multiplatform (JVM, Wasm, iOS). | 🟢 3d | 1.5k |
| [C#](https://github.com/modelcontextprotocol/csharp-sdk) | ASP.NET Core, Azure Functions integration. | 🟢 4d | 4.7k |
| [Java](https://github.com/modelcontextprotocol/java-sdk) | Spring Boot integration. | 🟢 3d | 3.8k |

### Community

| SDK | Notes | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Fast MCP](https://github.com/jlowin/fastmcp) | High-level Python framework used by ~70% of Python MCP servers. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 0d | 29k |
| [tower-mcp](https://github.com/joshrotenberg/tower-mcp) | Tower-native implementation with middleware composition via `.layer()`. | <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/white"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="18" alt="Rust" title="Rust"></picture> | 🟢 4d | 14 |
| [rust-mcp-sdk](https://github.com/rust-mcp-stack/rust-mcp-sdk) | Async SDK with proc macros, hyper-based HTTP transport. | <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/white"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="18" alt="Rust" title="Rust"></picture> | 🟢 0d | 205 |
| [pmcp](https://github.com/paiml/rust-mcp-sdk) | SIMD-optimized JSON-RPC parsing, performance-focused. | <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/white"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="18" alt="Rust" title="Rust"></picture> | 🟢 1d | 51 |
| [mcp-go](https://github.com/mark3labs/mcp-go) | Community SDK that inspired the official implementation. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 3d | 9.3k |
| [go-mcp](https://github.com/ThinkInAIXYZ/go-mcp) | Idiomatic Go API with strong typing. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 1d | 682 |
| [xmcp](https://github.com/basementstudio/xmcp) | TypeScript framework for building MCP servers with file-based tools, resources, prompts, hot reload, and deployment adapters. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 6d | 1.4k |

## Tools

Tooling that helps you **build, test, secure, deploy or manage** MCP servers.

| Tool | Description | Lang | Activity | ⭐ |
|---|---|---|:--:|--:|
| [Server inspector](https://github.com/modelcontextprotocol/inspector) ✅ | Visual testing tool for MCP servers. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 0d | 11.5k |
| [MCP Agent](https://github.com/lastmile-ai/mcp-agent) | Build effective agents with Model Context Protocol using simple, composable patterns. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟡 10mo | 8.6k |
| [ToolHive](https://github.com/StacklokLabs/toolhive) | A lightweight utility designed to simplify the deployment and management of MCP servers, ensuring ease of use, consistency, and security through containerization. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 1d | 2.4k |
| [MCP Installer](https://github.com/anaisbetts/mcp-installer) | A server that installs other MCP servers for you. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="18" alt="JavaScript" title="JavaScript"> | 🔴 2y | 1.5k |
| [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) | Records the MCP JSON-RPC a coding agent exchanges during a real session, on the same timeline as the model traffic and shell commands, then replays it offline. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🟢 2mo | 1.3k |
| [Fleur MCP](https://github.com/fleuristes/fleur) | A desktop app marketplace for Claude Desktop. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🔴 1y | 532 |
| [MCP get](https://github.com/michaellatman/mcp-get) | A command-line tool for installing and managing Model Context Protocol (MCP) servers. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="18" alt="TypeScript" title="TypeScript"> | 🗄️ archived | 499 |
| [Speakeasy control plane](https://github.com/speakeasy-api/gram) | MCP gateway for identity-based tool access, per-action security policies, and tool-call auditing. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 0d | 285 |
| [Langchain](https://github.com/rectalogic/langchain-mcp) | Support for LangChain. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🔴 1y | 203 |
| [Roundtable](https://github.com/askbudi/roundtable) | Zero-configuration MCP server that unifies multiple AI coding assistants (Codex, Claude Code, Cursor, Gemini) through intelligent auto-discovery and standardized interface. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🔴 1y | 129 |
| [Dify plugin](https://github.com/hjlarry/dify-plugin-mcp_server) | Change a Dify app to a mcp server. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🔴 1y | 67 |
| [ToolRegistry](https://github.com/Oaklight/ToolRegistry) | A PyPI package that simplifies tool integration by streamlining OpenAI client tool calls and managing native Python functions and MCP servers, offering both async and sync interfaces. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 0d | 67 |
| [DevLab MCP Scanner](https://github.com/devlab-group/mcp-scanner) | Security scanner for MCP servers that traces tool inputs to command, file and network sinks in source code and npm/PyPI packages, checks authentication on live servers, flags poisoned tool descriptions, and reports what it could not check. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 2w | 52 |
| [mcpscore](https://github.com/mcp-box/mcpscore) | Audits a running MCP server for protocol conformance, tool quality and security posture, and scores it 0-100 with a suggested fix for every failed check. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 1d | 43 |
| [MCP Trust Kit](https://github.com/aak204/MCP-Trust-Kit) | Deterministic CI scanner and surface-risk scoring for MCP servers. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟡 8mo | 21 |
| [Sunglasses](https://github.com/sunglasses-dev/sunglasses) | Local scanner for AI agents that pins a SHA-256 of every MCP tool descriptor to flag changed tool descriptions, and checks text and files for prompt injection and credential leaks with 1,554 patterns. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟢 0d | 11 |
| [mcpbr](https://github.com/greynewell/mcpbr) | Benchmark runner for evaluating MCP server performance and agentic capabilities. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="18" alt="Python" title="Python"> | 🟡 7mo | 11 |
| [Agent Reliability Analyzer](https://github.com/trustabl/agent-reliability-analyzer) | Deterministic local scanner for MCP server and agent code that flags vague tool descriptions, untyped parameters, missing retry and timeout handling, absent guardrails and over-broad tool grants, then applies the suggested fix as a targeted edit, with human, JSON and SARIF output. | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="18" alt="Go" title="Go"> | 🟢 0d | 0 |

