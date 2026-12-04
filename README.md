# Hi there, I'm Fabrizio La Rosa 👋

**Software Engineer · AI agents & developer tooling** | Education Development Lead @ [Shapescape](https://shapescape.com/)

I've been building and running production software since 2014: Java services for large multiplayer platforms, Node.js backends and the Linux infrastructure under them. Today I build LLM agents and MCP tooling that automate parts of development and testing, mostly in Python and TypeScript.

---

## 🤖 What I'm building

### AI agents & MCP tooling

- 📚 [**UnStudy**](https://github.com/Fabrimat/UnStudy) - turns study PDFs into fact-checked summaries: LLM draft, a second LLM verification pass, then deterministic checks that every quote exists verbatim in the source · NestJS, Python, Postgres · live in private beta
- 🎙️ [**Tulsa**](https://github.com/Fabrimat/Tulsa) - self-hosted meeting intelligence for [Orca](https://github.com/stablyai/orca): transcripts and reports (summary, decisions, action items) after a meeting, a live copilot during it, per-meeting privacy switches, and nothing reaches agents until you approve it · TypeScript
- 🔌 [**CentralMCP**](https://github.com/Fabrimat/CentralMCP) - lightweight self-hosted MCP gateway: aggregates remote MCP servers behind per-namespace endpoints with explicit upstream auth (static or OAuth), one binary under 50 MB of RAM · Go, SQLite · early development
- 🧠 [**LessMemory**](https://github.com/Fabrimat/LessMemory) - local-first Markdown memory for AI agents over MCP: hybrid full-text and vector search in ~10 MB of RAM · Rust, SQLite
- 🏢 [**LessCubicles**](https://github.com/Fabrimat/lesscubicles) - virtual office where coding agents (Claude Code, Codex, ...) and people share rooms over MCP, hosted or self-hosted · TypeScript, React, SQLite
- 🔍 [**ctxtruth**](https://github.com/Fabrimat/ctxtruth) - catches drift between your code and the docs AI coding agents read (AGENTS.md, CLAUDE.md, README, docs/), with a GitHub Action for pull requests · TypeScript · v0.x
- 🐙 [**My Claude Skills**](https://github.com/Fabrimat/My-Claude-Skills) - Claude Code skills for multi-agent orchestration (OCTOPUS, MAESTRO, ENSEMBLE): a planning head splits the work into briefs for parallel builder agents, each gated by an independent reviewer

### Minecraft tooling

- 🔦 [**Beacon**](https://github.com/Fabrimat/Beacon) - open-source toolchain for Minecraft Bedrock and Education add-ons: validation, packaging and performance checks for behavior and resource packs · Rust · pre-alpha
- 🖼️ [**MC Painting Maker**](https://github.com/Fabrimat/MC-Painting-Maker) - browser tool that turns images into Bedrock custom paintings and exports them as a `.mcaddon`, Education Edition included · TypeScript · [try it](https://mc-paintings.larosa.work/)

### Side experiments

- 🎓 [**AI-Guide**](https://github.com/Fabrimat/AI-Guide) - Italian/English site that teaches how to use AI, from the basics to advanced topics, with an optional local AI assistant that runs entirely in the browser · Astro, Starlight, Transformers.js
- 📡 [**Home-CSI**](https://github.com/Fabrimat/Home-CSI) - Wi-Fi CSI people counting: ESP32 boards around the house estimate how many people are home · TypeScript, ESP32 · not yet validated on the new hardware

### At Shapescape & on my own servers

- ⚙️ **Agent workflows for the SDLC** - LLM agents connected to our tools and build pipelines over MCP, taking over parts of development and testing at Shapescape (60% faster production, 40% fewer post-release bugs)
- 🔒 **Security & performance analysis** - periodic security assessments of internal infrastructure, automated performance tests on low-end hardware, AI-driven triage of the findings
- 🏠 **Self-hosted agent playground** - multi-node stack on Hetzner (CapRover, n8n, TimescaleDB, Tailscale) where I prototype agent services

## 🛠️ Open source

- [ShapescapeMC/Educator-Tools](https://github.com/ShapescapeMC/Educator-Tools) - tools for educators running multiplayer sessions (TypeScript)
- [ShapescapeMC/StorageAPI](https://github.com/ShapescapeMC/StorageAPI) · [ShapescapeMC/SpaceAPI](https://github.com/ShapescapeMC/SpaceAPI) - storage and geometry libraries for Bedrock scripting (TypeScript)
- [Bedrock-OSS/regolith](https://github.com/Bedrock-OSS/regolith) - contributor to the Bedrock add-on compiler pipeline (Go)
- [HiveGamesOSS/Chunker](https://github.com/HiveGamesOSS/Chunker) - world converter between Minecraft Java and Bedrock (Java)
- [MinecraftToJMX](https://github.com/Fabrimat/MinecraftToJMX) - expose Minecraft server metrics to JMX for monitoring (Java)

## 💻 Tech Stack

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/-TimescaleDB-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![n8n](https://img.shields.io/badge/-n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Claude](https://img.shields.io/badge/-Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/-Model_Context_Protocol-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Minecraft](https://img.shields.io/badge/-Minecraft_Dev-62B47A?style=flat-square&logo=minecraft&logoColor=white)

## 🏆 Highlights

- 🥇 **Hack the Rails 2026** - won the European Sleeper night-train challenge (Brussels, 21-22 Nov 2026)
- 🏁 **Tectonic Hackathon 2026** - finalist at Belgium's largest hackathon (Ghent, 20 Oct 2026) · [project](https://github.com/Fabrimat/Tectonic-Finals-Hackaton)
- 🛰️ **Zero Robotics** - finalist, programmed satellites on the ISS
- 🛡️ Ran public game servers under near-continuous exploit and attack attempts for 7 years, and kept them up

## 🎯 Interests

- 🔐 **Security** - secure code, AI-assisted code analysis, hardening the things I run
- 🎮 **Minecraft Development** - educational experiences and marketplace content
- 🍕 **Pizza** - fueling creativity one slice at a time

## 🎓 Education & Work

- 🎓 BSc in **Computer Science**, [Università Pegaso](https://www.unipegaso.it/)
- 🎓 Master in **Digital Marketing & Business Transformation**, [Rome Business School](https://romebusinessschool.com/)
- 💼 **Education Development Lead** at [Shapescape](https://shapescape.com/) - owning the engineering backlog and technical direction

## 🌍 About Me

- 📍 Gent, Belgium 🇧🇪
- 🗣️ Languages: Italian 🇮🇹 | English 🇬🇧 | Dutch 🇳🇱 (learning)
- 😄 Pronouns: He/Him
- 🏳️‍🌈 Inclusive & collaborative mindset

## 📫 Let's Connect

[![Website](https://img.shields.io/badge/-larosa.work-000000?style=flat-square&logo=google-chrome&logoColor=white)](https://larosa.work)
[![LinkedIn](https://img.shields.io/badge/-Fabrizio_La_Rosa-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/fabriziolarosa/)

---

[![@fabrimat's Holopin board](https://holopin.io/api/user/board?user=fabrimat)](https://holopin.io/@fabrimat)
