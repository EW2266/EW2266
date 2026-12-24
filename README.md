<h1 align="center">Hi, I'm Eric</h1>
<p align="center"><b>Full-stack & AI engineer</b>: I build LLM pipelines, computer-vision tools, quant research tools, web apps and games.</p>

---

### At a glance

- **End-to-end owner.** I take products from design doc to Docker deploy: backend, frontend, data model, CI and the docs that go with them.
- **AI that can be trusted.** My LLM work is about grounding and calibration (source-grounded extraction, measured confidence), not demos.
- **Tested, not just working.** My recent projects ship with unit and in-game tests, CI, cross-language parity tests, or statistical checks that flag when a result is just luck.
- **Range.** TypeScript, Python, Java, C#, Go and Kotlin, across web, mobile, computer vision, quant research and game engines.

### Featured projects

<h3 align="center">🎵 Call of Rythulhu: play the free browser playtest</h3>

<p align="center">
  <a href="https://ew2266.github.io/call-of-rythulhu-playtest/"><img src="https://img.shields.io/badge/%E2%96%B6_Play_in_your_browser-8B0000?style=for-the-badge" alt="Play in your browser" /></a>
  <a href="https://github.com/EW2266/call-of-rythulhu-playtest"><img src="https://img.shields.io/badge/Repo_%26_feedback-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Repo and feedback" /></a>
</p>

**[Call of Rythulhu](https://github.com/EW2266/call-of-rythulhu-playtest)** is a rhythm-action roguelike staged as a cardboard puppet show. You fight in time with the music, and attacks on the beat hit harder, with the downbeat hitting hardest. You descend through two stages, each ending in a boss fight, while a sanity meter drains: the lower it falls, the less you can trust what you see and hear. You can upload your own music, and the game detects each track's tempo. It also has a Museum of weapons, items and a bestiary, plus English and Chinese text and accessibility settings for flashing and madness effects. It needs no install: open it in a desktop browser (Chrome or Edge) and play with mouse and keyboard. This build is a playtest snapshot, and development continues in Unity, so **[bug reports and feedback](https://github.com/EW2266/call-of-rythulhu-playtest/issues) will shape the full game.**

---

**[Stay Uncut](https://github.com/EW2266/stay-uncut)** ([▶ play in your browser](https://ew2266.github.io/stay-uncut/)): a fruit-slicing game in reverse, where you are the fruit. A red line warns where each katana will land, close calls score extra, and the attacks get faster and more varied over the first minute. The katanas lead their target by predicting where you are heading. Pick from nine fruits, each with its own size and hitbox; when you are caught, the fruit splits along the blade's path. It is a single HTML file of plain JavaScript and Canvas with no libraries: the art is drawn in code and the sound effects are synthesized. It plays with mouse, touch or keyboard, and tones down its effects for players who prefer reduced motion.

**[Paper Trader](https://github.com/EW2266/tradingapp)**: an Android and desktop app for researching trading strategies honestly and paper-trading only the ones that survive. Strategies must pass walk-forward out-of-sample tests, a permutation "luck test" with Benjamini-Hochberg correction and deflated Sharpe, and a cost test. Tickets are sized with GARCH(1,1) stops, Monte Carlo rehearsal, quarter-Kelly and VaR limits. Built with Python (FastAPI, pandas, SciPy), React, Capacitor and GitHub Actions CI, and parity tests keep the JavaScript port of the engine in step with the Python one. The core research methods are adapted from [mit-trader-skill](https://github.com/Allencake/mit-trader-skill) by Allencake (MIT License); I extended them and built the apps around them.

**[EW's Battle Map](https://github.com/EW2266/ewbattlemap)** and **[EW's D20](https://github.com/EW2266/ewd20)** *(in development)*: two NeoForge 1.21.1 Minecraft mods that work alone or together. Battle Map keeps exploration real-time but turns fights into turn-based encounters, with initiative, a per-turn action economy for players and mobs, and a top-down tactical camera. Only creatures within an encounter's range freeze between turns, while the rest of the world keeps running. D20 adds rules compatible with fifth edition: ability scores, a character sheet, Armor Class, dice attack rolls and 97 data-driven stat blocks for vanilla mobs. I split them out of one mod, and D20 now plugs into Battle Map through its public event API, which other mods can use too. In both, the rules code is pure Java with no Minecraft imports and is covered by JUnit tests, while in-game GameTests check behavior inside Minecraft. Rules material comes from the SRD 5.2.1 (CC-BY-4.0).

**[Plate-Rec-Summer-Project](https://github.com/EW2266/Plate-Rec-Summer-Project)**: a parking-gate system that reads license plates automatically, so drivers need no tickets or manual registration. A YOLOv8 detector I trained finds the plate, a plate-specific OCR model reads it on the CPU, and each car's entry and exit is logged to any SQL database (SQLite, PostgreSQL, MySQL) through SQLAlchemy. Along the way I compared it against an OpenCV Haar-cascade detector, EasyOCR, and an attempt to train Tesseract on a synthetic plate font.

**Also pinned:** [DeepShit](https://github.com/EW2266/DeepShit), a hotkey script that rewrites in-game chat messages through a locally hosted DeepSeek model in LM Studio.

**Team projects:** [ImageDetectionRhythmGame](https://github.com/SeanKSaki/ImageDetectionRhythmGame), a rhythm game you control with your hands, by switching between an open palm and a closed fist in front of the camera. [CSE_111_Project_F_22](https://github.com/SeanKSaki/CSE_111_Project_F_22), a database of CPUs on the market, built as a CSE 111 class project.

### Experience

Most of my professional work lives in private repos. Here's what's in them:

- **LLM and document AI.** Production pipelines that turn messy PDFs into structured, source-grounded JSON. I've built self-correcting reviewer/proposer agent loops and calibrated confidence scoring, where a logistic model over deterministic features replaces the model's own self-reported confidence. I've worked with Gemini, DeepSeek and local models through Ollama and LM Studio.
- **Computer vision.** License-plate detection and OCR with YOLOv8, benchmarks of vision-language and OCR models, and geometric wall extraction from vector PDF floor plans (no ML needed).
- **Company workspace platform.** My biggest build: an all-in-one internal platform for projects, tasks, workload planning, meetings and a sales-leads pipeline. Its stack is NestJS, Prisma and PostgreSQL, with a Next.js frontend, Redis sessions, realtime updates and push notifications. A self-hosted transcription service (faster-whisper, speaker diarization, Cantonese support) turns meeting recordings into AI-captured tasks. I designed it as a modular monorepo, so feature packages plug into a single shared app shell, and it all ships with Docker.
- **Full-stack apps.** Agentic chat assistants built with Next.js, React 19 and the AI SDK. Digital-twin and BIM 3D viewers, IoT sensor dashboards, and backends in Go, Java/Spring and Python on PostgreSQL and Docker.
- **Mobile.** Native Android apps: an expense tracker in Kotlin, and a Java location-sharing app that pairs devices and shows them on a 3D globe rendered with OpenGL ES 3.0, with Google Maps and OpenStreetMap views.
- **Games.** [Call of Rythulhu](https://ew2266.github.io/call-of-rythulhu-playtest/), a rhythm-action roguelike. Its browser playtest runs on my own JS canvas engine, and the full game is in development in Unity 6 (C#, custom shaders), after earlier prototypes in UE5. [Stay Uncut](https://ew2266.github.io/stay-uncut/) is a small browser arcade game. I also run modded Minecraft servers and write mods for them in Java (see EW's Battle Map and D20 above).
- **Coursework.** [CSE160](https://github.com/EW2266/CSE160): a simulated sensor network in nesC on TinyOS, built on a course-provided skeleton: neighbor discovery, flooding, distance-vector routing, and a TCP-style transport layer with a three-way handshake, sliding window, RTT-based retransmission and connection teardown. [CS216](https://github.com/EW2266/CS216): a flocking simulation in Unreal Engine 5.

### Toolbox

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" />
  <br/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" />
  <img src="https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge&logo=ultralytics&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
  <img src="https://img.shields.io/badge/Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/Unity-000000?style=for-the-badge&logo=unity&logoColor=white" />
  <img src="https://img.shields.io/badge/Unreal_Engine-0E1128?style=for-the-badge&logo=unrealengine&logoColor=white" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenGL_ES-5586A4?style=for-the-badge&logo=opengl&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
</p>

### Activity

<p align="center">
  <a href="https://github.com/EW2266">
    <img src="https://streak-stats.demolab.com?user=EW2266&theme=tokyonight&hide_border=true" alt="GitHub streak" />
  </a>
</p>

<p align="center"><i>Shipping steadily since 2018, with 1,200+ contributions in 2026 alone.</i></p>
