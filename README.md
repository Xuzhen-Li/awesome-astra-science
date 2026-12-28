# Awesome Built by AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

English · [中文](README.zh.md)

A hand-picked list of genuinely interesting projects built by AI models and coding agents: compilers, emulators, operating systems, databases, playable games, handy apps, 3D worlds, synths, code-made films, and scientific software. Every entry points to a public repo or an official page, credits the model or agent named by the project's own source, and notes briefly how it came together. All model and build details come straight from each project's README, repository description, or author write-up, checked on 2026-12-28 and logged in [SOURCES_READ.tsv](SOURCES_READ.tsv).

This repo started out as `awesome-astra-science`, cataloging AI projects in science. Those 21 original entries remain untouched in the [AI-for-Science archive](archive/ai-science.md), and the 12 official GPT-6 Astra works from the old list live below under [Official model and lab showcases](#official-model-and-lab-showcases).

## What counts as "built by AI"

- It has to be real and reachable: working software, a playable game, or a finished creative piece you can actually open via a public repository, a live demo, or an official page.
- A primary source (the project's own README, its repo description, or the creator's own post) states that an AI model or coding agent wrote it, or wrote most of it. Each entry credits only the model or tool that source names.
- The entry explains how it was built, whether through an autonomous agent loop, parallel agents, a single prompt, or a person steering an agent across many turns.
- Out of scope: projects where AI only assisted a human author, tools built for using AI, benchmark scores, and news articles.
- Keep descriptions crisp: one or two sentences on what the project is and why it stands out, citing numbers only when the source provides them.

## Contents

- [Hardcore engineering](#hardcore-engineering): 9
- [Games and interactive experiments](#games-and-interactive-experiments): 9
- [Useful apps and developer tools](#useful-apps-and-developer-tools): 4
- [3D, hardware and creative visuals](#3d-hardware-and-creative-visuals): 8
- [Science, math and data](#science-math-and-data): 3
- [Official model and lab showcases](#official-model-and-lab-showcases): 12 works
- [Archive: AI for Science](#archive-ai-for-science)
- [Adding entries](#adding-entries)

---

## Hardcore engineering

Compilers, emulators, operating systems, databases, and low-level engines where the gritty details matter.

### [Claude's C Compiler](https://github.com/anthropics/claudes-c-compiler)
- Model/Agent: Claude Opus 4.6 in Claude Code
- Build mode: Autonomous team of 16 parallel agents across close to 2,000 Claude Code sessions
- A from-scratch C compiler in Rust, complete with its own assembler and linker, targeting x86-64, i686, AArch64, and RISC-V 64. Anthropic reports it can build Linux 6.9 on x86, ARM, and RISC-V, though the README notes that none of it has been validated for correctness.
- Write-up: [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler)

### [FastRender](https://github.com/wilsonzlin/fastrender)
- Model/Agent: Cursor's parallel coding agents (the Cursor post notes that GPT-5.2 models worked best for its long autonomous runs)
- Build mode: Hundreds of concurrent agents split into planner and worker roles, running for close to a week
- An experimental Rust browser rendering engine that parses HTML and CSS, computes styles, lays out pages, and paints pixels inside a desktop browser shell. Cursor reports the agents wrote over 1 million lines of code across 1,000 files.
- Write-up: [Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents)

### [vinext](https://github.com/cloudflare/vinext)
- Model/Agent: Claude in OpenCode
- Build mode: One Cloudflare engineer directing the model through over 800 OpenCode sessions in about a week
- A reimplementation of the Next.js API surface on top of Vite that deploys to Cloudflare Workers with a single command. Cloudflare puts the whole build at about $1,100 in Claude API tokens.
- Write-up: [How we rebuilt Next.js with AI in one week](https://blog.cloudflare.com/vinext/) · Site: [vinext.dev](https://vinext.dev/)

### [pgrust](https://github.com/malisper/pgrust)
- Model/Agent: Coding agents, mainly Codex (the author specifically names Codex 5.4 fast)
- Build mode: Human-directed, tackling the codebase with Codex one component at a time
- A Postgres-compatible database rewritten in Rust for fast analytics on Postgres data. The author describes coding agents as a massive accelerant, noting the first version was running real SQL queries within a little over three hours.
- Write-up: [pgrust: rebuilding Postgres in Rust with AI](https://malisper.me/pgrust-rebuilding-postgres-in-rust-with-ai/)

### [ts-rattle](https://github.com/pingdotgg/ts-rattle)
- Model/Agent: Claude Opus 5.6 in Claude Code
- Build mode: Model-driven port, December 18 to 20, 2026
- An experiment to see if Opus 5.6 could rebuild the TypeScript 7 compiler in Rattle, a language that had only just come out. The result is 840,000 lines of plain Rattle; the README says it produces the same output as the Rust port and runs faster on all 11 projects measured.

### [ZX Spectrum in Rattle](https://github.com/mark1010/zx-rattle)
- Model/Agent: Claude Opus 5.5 in Claude Code
- Build mode: Written by the model at the request and under the direction of the repository owner
- A 48K ZX Spectrum emulator built in Rattle, a Rust-like language with proofs. Every build proves the entire emulator memory safe without a handwritten proof, while a browser page serves as its screen, keyboard, and speaker.

### [vibeboy](https://github.com/northbymidwest/vibeboy)
- Model/Agent: AI coding agents, primarily Claude
- Build mode: Mostly generated by AI coding agents
- A Rust emulator for the Game Boy and Game Boy Color that also covers SGB and GBA-in-GBC-mode hardware, down to Game Boy Camera, Printer, and rumble support. Runs straight in the browser with WebGPU rendering.
- Demo: [Play in your browser](https://northbymidwest.github.io/vibeboy/)

### [Slopix](https://github.com/davidklassen/slopix)
- Model/Agent: Claude Code
- Build mode: Vibe-coded from scratch; the README notes that Claude Code wrote every line under human prompts and direction
- A bare-metal AArch64 kernel targeting QEMU virt, paired with a build system that bootstraps its own cross-toolchain from source.

### [Coda](https://github.com/adamtwiss/coda)
- Model/Agent: Claude Code
- Build mode: Human-AI collaboration; Claude Code wrote every line, with direction, testing, and review handled by a human
- A Rust UCI chess engine with a threat-aware NNUE written from scratch. According to the README, it plays around 3000 to 3080 on Lichess, placing it among the strongest engines not derived from Stockfish.

## Games and interactive experiments

Playable browser games, procedural sandboxes, and strange experiments you can jump straight into.

### [Long Wind (长风)](https://github.com/jbang2004/long-wind)
- Model/Agent: Claude Opus 5.5 in Claude Code
- Build mode: Zero human-written code; the author described the game in Chinese, playtested builds, and gave feedback while Opus 5.5 coordinated parallel sub-agents
- A real-time wuxia action game in the browser built with three.js. The README notes that the first playable version took about a day.
- Demo: [Play Long Wind](https://jbang2004.github.io/long-wind/)

### [Rallybench](https://github.com/matthewthedude/rallybench)
- Model/Agent: Claude Opus in Claude Code
- Build mode: Built by the model under Matthew Abides's direction
- A single rally stage in the browser running on its own WebGPU renderer and physics with no game engine underneath. The model handled the renderer, physics, audio, and even the menu lettering, and it supports steering wheels and online races.
- Demo: [rallybenchbymatthewabides.xyz](https://rallybenchbymatthewabides.xyz/)

### [Turbo Kart Rally](https://github.com/bridge-mind/turbo-kart-rally)
- Model/Agent: Claude Opus 5.5 in Claude Code
- Build mode: Five sub-agents working in parallel from a single prompt, with no follow-up questions
- An arcade kart racer in the spirit of Mario Kart, built entirely in three.js. Every mesh, texture, sound effect, and music track is generated in code at load time.
- Demo: [Play Turbo Kart Rally](https://bridge-mind.github.io/turbo-kart-rally/)

### [Infinite Pokémon](https://github.com/Shellishack/infinite-pokemon)
- Model/Agent: OpenAI Codex
- Build mode: Generated by Codex from loosely sketched ideas supplied by a human
- A Pokémon-style adventure whose world keeps writing itself as you play: a local harness reads your adventure history to propose new places, characters, and story hooks. A no-install browser demo comes with five prepared areas.
- Demo: [Browser demo](https://infinite-pokemon-blond.vercel.app/)

### [Three.js Quake](https://github.com/mrdoob/three-quake)
- Model/Agent: Claude
- Build mode: Ported by three.js creator Ricardo Cabello (mrdoob) working with Claude
- A playable browser port of Quake running on three.js.
- Demo: [Play Three.js Quake](https://mrdoob.github.io/three-quake/)

### [Quasar Saz](https://github.com/cleak/quasar-saz)
- Model/Agent: Claude Code
- Build mode: A dog's random keystrokes fed to Claude Code as game design instructions it had to obey
- A six-stage Godot action game complete with a boss fight. Its creator, Caleb, wired Claude Code to read keyboard input from his cavapoo Momo and treat every mashed key as an intentional design directive.

### [Celadon: The Long Ash](https://github.com/winchxyz/celadon)
- Model/Agent: Claude Opus 5 in Ultracode mode
- Build mode: Built with the model
- A 3D pottery game with zero external art assets: you throw a pot, dry it, trim a foot, glaze it, fire it, and see what the kiln does. Clay, glaze chemistry, kiln behavior, and every texture are calculated at runtime.
- Demo: [Play Celadon](https://winchxyz.github.io/celadon/)

### [GRIDLOCK '02](https://github.com/OminousIndustries/gridlock-02)
- Model/Agent: Claude Opus 5.6
- Build mode: Output from Bijan Bowen's Claude Opus 5.6 test
- An open-world macOS game set in fall 2002 New York City, where you skate, ride, and drive through twelve jobs. The entire game lives in a single C++17 file, generating the streets, vehicles, people, sound effects, and music at startup.

### [Yarn Planet (毛线星球)](https://github.com/makerjackie/yarn-planet)
- Model/Agent: Claude Opus 5.5 in Claude Code, with five Claude Sonnet 5.5 subagents and some follow-ups by DeepSeek
- Build mode: AI handled most of the planning, coding, and integration while a human set the direction, playtested, and gave feedback
- A miniature-planet walking game in the browser where your footsteps leave a colored thread behind, built with three.js and Cloudflare Durable Objects.
- Demo: [yarn.ynot.games](https://yarn.ynot.games/)

## Useful apps and developer tools

Practical everyday utilities and self-hosted apps built to scratch real itches.

### [OldPhoneDeck](https://github.com/GLAUCOMA82/OldPhoneDeck)
- Model/Agent: Claude Code
- Build mode: Built with Claude Code
- Repurposes an old iPhone or iPad into a Stream Deck-style control panel for a Mac, with app keys, now-playing controls, and widgets. Needs no jailbreak and runs right in Safari, even on an iPhone 4S stuck on iOS 9.

### [MacPilot](https://github.com/joonlab/MacPilot)
- Model/Agent: Claude Code
- Build mode: Built end-to-end with Claude Code
- Turns any phone's browser into a wireless trackpad, keyboard, and Stream Deck for your Mac, supporting momentum scrolling, pinch-zoom, and three-finger swipes. Nothing needs to be installed on the phone.

### [Memo](https://github.com/gitpod-io/memo)
- Model/Agent: AI agents using Ona
- Build mode: Built entirely by AI agents, with humans supplying intent and direction
- A Notion-style note-taking app shipped during a two-week build-in-public sprint whose goal was to deliver the whole thing without a single line of human-written code.
- Demo: [memo.software-factory.dev](https://memo.software-factory.dev/)

### [Crate](https://github.com/megamaced/crate)
- Model/Agent: Claude Code
- Build mode: 100% AI-written under the direction of a human reviewer
- A personal cataloguing app for Nextcloud that tracks the music, films, books, games, and comics you own or want, along with what they are worth, on a server you control.

## 3D, hardware and creative visuals

Hand-rolled WebGPU shaders, browser synths, tiny hardware deskmates, and short films drawn purely from code.

### [Web Ocean](https://github.com/Noniv/web-ocean)
- Model/Agent: Claude Code (Opus 5.5)
- Build mode: The author asked for realistic water, left architecture and implementation to the model, and steered with feedback along the way
- A from-scratch real-time ocean renderer on WebGPU with no engine, showing a sunset sea with simulated waves, whitecaps, sun glitter, and a physically based sky. The model checked its own work by taking screenshots reviewed by separate critic subagents.

### [Atlantis](https://github.com/Noniv/atlantis)
- Model/Agent: Claude Code (Fable 5.2)
- Build mode: The model wrote all of the code, starting from a prompt kept in the repository
- A procedural Atlantis you can fly through in the browser, with a marble garden city, crystal towers, and canals at golden hour. The whole scene is a single HTML file rendered with WebGPU, with no external images, models, or libraries.
- Demo: [noniv.github.io/atlantis](https://noniv.github.io/atlantis/)

### [AURORA synth (極光)](https://github.com/pixbvr/aurora-synth)
- Model/Agent: Claude Code
- Build mode: Built with Claude Code
- A browser-based hybrid synthesizer packing virtual-analog, wavetable, FM, and physical-modelling engines, 100 presets, and a generative jam mode. Zero dependencies and no samples: every sound is synthesized live inside an AudioWorklet.
- Demo: [aurora.pixbvr.com](https://aurora.pixbvr.com/)

### [Casa Ocaso](https://github.com/Leonxlnx/casa-ocaso)
- Model/Agent: Claude Code (Opus 5.5)
- Build mode: Built with Claude Code
- A real-time WebGPU scene in three.js recreating a cliffside living room bathed in golden-hour light.

### [Lump, a desk buddy](https://github.com/joebentham/desk-buddy)
- Model/Agent: Claude Code
- Build mode: Built with Claude Code, drawings included
- A little character on an ESP32-S3 display behind a glass prism that mirrors what your Claude sessions are up to: heads-down working, waving when a session needs you, and celebrating once a task finishes. Claude draws every frame in code.

### [Tebeşir](https://github.com/avenoxai/tebesir)
- Model/Agent: Claude Opus 5.6
- Build mode: Code written by the model
- A 3D presentation and three-minute film about the AI singularity, where a piece of chalk starts writing on its own in a classroom. Images, textures, models, music, and sound are all generated by code.

### [Squirrel View](https://github.com/Zambrini/squirrel-view-opus-5-6)
- Model/Agent: Claude Opus 5.6
- Build mode: Credited to the model by the repository
- A 30-second film touring an oak wood through the eyes of a red squirrel, built with Python and Blender Cycles and paired with synthesized sound. Everything in it comes from the code in the repo.

### [Anything, Anywhere](https://github.com/sarpstar/anything-anywhere)
- Model/Agent: Claude Opus 5.6
- Build mode: The model wrote the code
- A four-minute animated film following a sheet of paper that can turn into anything, drawn purely in JavaScript and WebGL2. The code draws all 5,760 frames at up to 4K, with no video model, image generator, or graphics library.

## Science, math and data

GPU simulation engines, reverse-engineered ML hardware drivers, and circuit tooling.

### [ACEMD Engine](https://github.com/Acellera/acemd-engine)
- Model/Agent: AI coding agents (the repository does not name a specific model)
- Build mode: One agent rewrote the 2009 ACEMD codebase for current GPUs, then swarms of agents tuned it against a verifier they could not modify
- A molecular dynamics engine for NVIDIA GPUs that serves as the engine behind Acellera's commercial ACEMD 5. The README puts the work at about 49 hours of agent time and invites anyone's coding agent to keep pushing its speed further.

### [tinycoral](https://github.com/FrederikRogalski/tinycoral)
- Model/Agent: AI agents (the repository does not name a specific model)
- Build mode: Written by AI agents, with a human setting the goal and making the calls
- Runs tinygrad models on Google's Coral USB Accelerator via a reverse-engineered instruction set, a new code generator, and a USB driver, making it possible to run a whole transformer on the stick.

### [Solum Builder](https://github.com/pbexiga/solum-builder)
- Model/Agent: Claude Opus 5.5
- Build mode: Built with the model as a way to learn pedal building
- A free, beginner-friendly circuit simulator for guitar-pedal builders. Draw a circuit, probe any point, twist its knobs, and hear it through an amp model; runs as a Mac app or in Docker.
- Site: [solumfx.com/solum-builder](https://solumfx.com/solum-builder/)

---

## Official model and lab showcases

First-party works built by a single model on its own, shown with stills from [`media/`](media/) and linked back to the creators' own pages. Stills come from video frames or official assets, and copyright remains with the original authors (see [NOTICE](NOTICE.md)).

### GPT-6 Astra (OpenAI)

This section covers only projects produced directly by GPT-6 Astra in official OpenAI demos and write-ups where Astra builds an artifact.

Source of truth: [GPT-6 Astra launch](https://openai.com/index/gpt-6-astra/) and the linked OpenAI posts.

#### Computer-use demos (launch page)

##### Cell-tracking workflow (Jupyter)

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/jupyter-cell-tracking.jpg" alt="Cell-tracking in JupyterLab" width="100%"></a>

Source: OpenAI · [launch · Cell-tracking workflow](https://openai.com/index/gpt-6-astra/)

Astra sets up and runs a microscopy cell-tracking workflow in JupyterLab (masks → tracks / lineage). This is a condensed official computer-use demo, not a journal paper.

##### KiCad PCB (`chip_design`)

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/openai-kicad.jpg" alt="KiCad PCB layout and 3D board" width="100%"></a>

Source: OpenAI · [launch](https://openai.com/index/gpt-6-astra/) · video `chip_design_no_captions_15s.mp4`

Astra places components and routes a manufacturable PCB in KiCad, producing both the 2D layout and 3D board. This is the launch electronics desk demo, not MultiQC or sequencing QC.

##### FreeCAD five-speed transmission

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/openai-freecad.jpg" alt="FreeCAD transmission" width="100%"></a>

Source: OpenAI · [launch · Car transmission](https://openai.com/index/gpt-6-astra/)

Turns a written brief into a detailed five-speed transmission concept built in FreeCAD.

##### Gear motion (FreeCAD → Blender)

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/freecad-motion.jpg" alt="Transmission gears in motion" width="100%"></a>

Source: OpenAI · [launch](https://openai.com/index/gpt-6-astra/) · video `gear-motion.mp4`

Picks up the same transmission build and animates its gears in motion in Blender.

##### Unity city scene

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/unity-city.jpg" alt="Unity city assembled by Astra" width="100%"></a>

Source: OpenAI · [launch](https://openai.com/index/gpt-6-astra/) · asset `Unity-City-high-res.png`

An aerial city scene put together in Unity, shown here as an official computer-use and game-assembly still.

#### 3D scenes and architectural visualization

##### Solace house (Blender → Unreal)

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/solace-hero.jpg" alt="Solace architectural visualization" width="100%"></a>

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/solace-ue5.jpg" alt="Solace in Unreal Engine" width="100%"></a>

Source: OpenAI Developers · [Architectural visualization with Astra](https://developers.openai.com/blog/architectural-visualization-with-astra)

An Astra-driven architectural visualization workflow for Solace, taking the project from research and Blender modeling all the way to presentation in Unreal Engine.

##### HELIOS Dyson collector

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/helios-dyson.jpg" alt="HELIOS Dyson collector concept" width="100%"></a>

Source: OpenAI Developers · same [architectural visualization](https://developers.openai.com/blog/architectural-visualization-with-astra) post

A concept build of a HELIOS / Dyson-style collector from the same official architectural visualization write-up.

##### Shipyard · AURELION-07 cruiser

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/aurelion-shipyard.jpg" alt="AURELION-07 cruiser in Blender" width="100%"></a>

Source: OpenAI Developers · [Architectural visualization with Astra](https://developers.openai.com/blog/architectural-visualization-with-astra)

Astra models the AURELION-07 cruiser in Blender for the Shipyard project, complete with a tapered hull, segmented ring, and four drives, keeping both geometry and materials editable.

##### Giverny water garden

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/giverny-garden.jpg" alt="Monet-inspired Giverny garden" width="100%"></a>

Source: OpenAI Developers · [Architectural visualization with Astra](https://developers.openai.com/blog/architectural-visualization-with-astra)

A Monet- and Giverny-inspired garden scene built by Astra with a lily pond, bridge, and planting, from the same official architectural visualization write-up.

#### Games

##### Void Explorer ship (Blender)

<a href="https://developers.openai.com/blog/how-to-build-games-with-astra"><img src="media/void-explorer-ship.jpg" alt="AURORA ship modeled in Blender" width="100%"></a>

Source: OpenAI Developers · [Building games with Astra](https://developers.openai.com/blog/how-to-build-games-with-astra)

Astra models the editable AURORA ship in Blender (193 meshes converted into a runtime asset) for the Void Explorer game.

##### Sunwake ocean + boat

<a href="https://developers.openai.com/blog/how-to-build-games-with-astra"><img src="media/sunwake-water.jpg" alt="Sunwake procedural ocean and boat" width="100%"></a>

Source: OpenAI Developers · same [games](https://developers.openai.com/blog/how-to-build-games-with-astra) post

Astra pairs a custom Three.js water renderer with a Blender boat imported into Sunwake.

##### Hollowflux water RPG

<a href="https://developers.openai.com/blog/how-to-build-games-with-astra"><img src="media/hollowflux-water.jpg" alt="Hollowflux glowing river" width="100%"></a>

Source: OpenAI Developers · [Building games with Astra](https://developers.openai.com/blog/how-to-build-games-with-astra)

Astra iterates on a code-drawn 2D action RPG set around a simulated underground river, combining a water grid, currents, and combat mechanics.

#### Astra: out of scope

Left out on purpose (or removed):

- Third-party X posts or blog demos of the "I used Astra to…" variety
- Benchmark tables (GeneBench, OSWorld, EEBench, …), which report scores rather than projects
- Journalism or "reality check" rooms
- Incorrect MultiQC attribution (never an Astra-built project; the launch electronics desk demo is KiCad)
- The Ten Lean math essay (OpenAI's text points to internal Astra rather than clearly public GPT-6 Astra builds)

For a broader roundup of Astra links, see [helloianneo/awesome-gpt6-astra](https://github.com/helloianneo/awesome-gpt6-astra).


---

## Archive: AI for Science

All 21 AI-for-Science entries from the earlier incarnation of this list (spanning protein models, math search, materials, weather forecasting, chemistry agents, and AI research teams) stay untouched in [archive/ai-science.md](archive/ai-science.md).

---

## Adding entries

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full checklist. To add a project, bring a primary source you have actually read that names the AI model or agent behind it, something people can open, one or two straight factual sentences, the matching entry in both READMEs, and a row in [SOURCES_READ.tsv](SOURCES_READ.tsv) for every page you used. A blank template lives in [templates/ENTRY.md](templates/ENTRY.md).

---

**Curator:** [Xuzhen Li](https://github.com/Xuzhen-Li) · [ORCID](https://orcid.org/0000-0003-3670-6657) · Editorial text under [CC0 1.0](LICENSE); see [NOTICE](NOTICE.md).
