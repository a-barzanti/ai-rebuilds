<p align="center"><a href="https://ai-rebuilds.com"><img src="assets/logo-512.png" width="96" height="96" alt="AI Rebuilds"></a></p>

# AI Rebuilds

**A tracked list of software and games rebuilt from the outside in.** It covers apps written by AI agents, game
decompilations finished with Claude, engine reimplementations, and the clean-room classics that came first.

**[Browse, search and filter it at ai-rebuilds.com →](https://ai-rebuilds.com)**

Follow new entries with the [Atom feed](https://ai-rebuilds.com/feed.xml).

[![List updated](https://img.shields.io/github/last-commit/a-barzanti/ai-rebuilds/main?path=data%2Fprojects.json&label=list%20updated)](data/projects.json)
[![Stars](https://img.shields.io/github/stars/a-barzanti/ai-rebuilds?style=flat)](https://github.com/a-barzanti/ai-rebuilds/stargazers)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-0d6a57)](CONTRIBUTING.md)

Every entry says what it rebuilds, how it was done (clean-room, reimplementation, decompilation, port…) and whether AI
was involved. GitHub stars and last-commit dates are refreshed automatically every week. Want to make your own? Read
the guide to [rebuilding software with REA](https://ai-rebuilds.com/guide/), the open-source reverse-engineering
toolkit for AI agents.

If this list is useful to you, **star the repo**. It helps other people find it.

## The list

<!-- list:start -->
_99 projects. List updated 20 Dec 2026; GitHub stars refreshed 16 Dec 2026. Browse, search and filter it at [ai-rebuilds.com](https://ai-rebuilds.com)._

- [ArtCraft Crafting Apps](#artcraft-crafting-apps)
- [Software rebuilt with AI](#software-rebuilt-with-ai)
- [Games rebuilt with AI](#games-rebuilt-with-ai)
- [Game engine reimplementations](#game-engine-reimplementations)
- [Decompilations and recompilations](#decompilations-and-recompilations)
- [Clean-room classics](#clean-room-classics)
- [Tools for rebuilders](#tools-for-rebuilders)

### ArtCraft Crafting Apps

A suite of desktop apps, each rebuilding a well-known creative or office tool from scratch in Rust. The authors describe them as clean-room reimplementations written predominantly by Claude Code and other AI agents.

- **[PhotoCraft](https://github.com/storytold/photocraft)**: rebuilds Adobe Photoshop. A layer-based photo editor written from scratch in Rust. _AI-built, Clean-room, ★ 84.8k_
- **[ArtCraft](https://getartcraft.com)**: rebuilds Adobe Creative Cloud and Microsoft Office. The umbrella project and launcher for the Crafting Apps below. ([write-up](https://www.phoronix.com/news/Photocraft-Filmcraft-AI)) _AI-built, Clean-room, ★ 43.8k_
- **[PdfCraft](https://github.com/storytold/pdfcraft)**: rebuilds Adobe Acrobat. A PDF reader and editor written from scratch in Rust. _AI-built, Clean-room, ★ 23.6k_
- **[FilmCraft](https://github.com/storytold/filmcraft)**: rebuilds Adobe Premiere Pro. A nonlinear video editor written from scratch in Rust. _AI-built, Clean-room, ★ 20k_
- **[WordCraft](https://github.com/storytold/wordcraft)**: rebuilds Microsoft Word. A word processor, described as a clean-room reimplementation in pure Rust. _AI-built, Clean-room, ★ 19.4k_
- **[LightCraft](https://github.com/storytold/lightcraft)**: rebuilds Adobe Lightroom. A non-destructive photo developer and organizer written from scratch in Rust. _AI-built, Clean-room, ★ 17k_
- **[VectorCraft](https://github.com/storytold/vectorcraft)**: rebuilds Adobe Illustrator. A vector art tool written from scratch in Rust. _AI-built, Clean-room, ★ 12.6k_
- **[EffectCraft](https://github.com/storytold/effectcraft)**: rebuilds Adobe After Effects. Motion graphics and compositing, written from scratch in Rust. _AI-built, Clean-room, ★ 9.9k_
- **[CADCraft](https://github.com/storytold/cadcraft)**: rebuilds AutoCAD. Computer-aided design and drafting, described as a clean-room AutoCAD-style app in Rust. _AI-built, Clean-room, ★ 9.1k_
- **[GridCraft](https://github.com/storytold/gridcraft)**: rebuilds Microsoft Excel. A spreadsheet, described as a clean-room reimplementation in pure Rust. _AI-built, Clean-room, ★ 8.2k_
- **[FigCraft](https://github.com/storytold/figcraft)**: rebuilds Figma. Interface design and prototyping, a clean-room take on collaborative design tools in Rust. _AI-built, Clean-room, ★ 6.1k_
- **[DesignCraft](https://github.com/storytold/designcraft)**: rebuilds Adobe InDesign. A page layout and publishing editor written from scratch in Rust. _AI-built, Clean-room, ★ 5.6k_
- **[DeckCraft](https://github.com/storytold/deckcraft)**: rebuilds Microsoft PowerPoint. Presentations and slide shows, described as a clean-room reimplementation in pure Rust. _AI-built, Clean-room, ★ 5.2k_
- **[SoundCraft](https://github.com/storytold/soundcraft)**: rebuilds Avid Pro Tools. A digital audio workstation, described as a clean-room reimplementation in pure Rust. _AI-built, Clean-room, ★ 4.8k_
- **[AniCraft](https://github.com/storytold/anicraft)**: rebuilds Adobe Animate. A 2D animation editor written from scratch in Rust. The newest app in the suite. _AI-built, Clean-room, ★ 680_

### Software rebuilt with AI

Frameworks, compilers, parsers and engines that were rebuilt, ported or rewritten mostly by coding agents, with the people directing them.

- **[Ladybird LibJS in Rust](https://github.com/LadybirdBrowser/ladybird)**: rebuilds Ladybird's C++ JavaScript engine frontend. Andreas Kling ported LibJS's lexer, parser, AST and bytecode generator from C++ to Rust in about two weeks, using Claude Code and Codex. ([write-up](https://ladybird.org/posts/adopting-rust/)) _AI-assisted, Port, ★ 72k_
- **[vinext](https://github.com/cloudflare/vinext)**: rebuilds Next.js. Cloudflare reimplemented the Next.js API surface on Vite in about a week, with one engineer directing AI models. ([write-up](https://blog.cloudflare.com/vinext/)) _AI-built, Reimplementation, ★ 9.5k_
- **[pgrust](https://pgrust.com)**: rebuilds PostgreSQL. A Rust reimplementation of Postgres that speaks its wire protocol and SQL dialect, with a new JIT-compiled query engine. Its author built it by directing coding agents, mainly Codex. Still in beta. ([write-up](https://malisper.me/pgrust-rebuilding-postgres-in-rust-with-ai/)) _AI-built, Reimplementation, ★ 6.7k_
- **[Claude's C Compiler](https://github.com/anthropics/claudes-c-compiler)**: rebuilds GCC, as a C compiler. Sixteen parallel Claude agents wrote a dependency-free C compiler in Rust that can build the Linux kernel. Not validated for production use. ([write-up](https://www.anthropic.com/engineering/building-c-compiler)) _AI-built, Reimplementation, ★ 2.9k_
- **[chardet 7](https://github.com/chardet/chardet)**: rebuilds chardet 6 (LGPL). An AI-driven rewrite of the Python encoding detector that changed its licence from LGPL to MIT, then 0BSD. The project's original author disputes the relicensing. It became the test case for AI clean-room claims. ([write-up](https://simonw.substack.com/p/can-coding-agents-relicense-open)) _AI-built, Rewrite, ★ 2.7k_
- **[FastRender](https://github.com/wilsonzlin/fastrender)**: rebuilds A web browser engine. An experimental browser engine written by thousands of parallel agents in Cursor's research on long-running autonomous coding. ([write-up](https://simonwillison.net/2026/Jan/23/fastrender/)) _AI-built, Reimplementation, ★ 1.6k_
- **[JustHTML](https://github.com/EmilStenstrom/justhtml)**: rebuilds html5lib. A pure-Python HTML5 parser built with coding agents against the official html5lib test suite, which it passes in full. ([write-up](https://emilstenstrom.github.io/justhtml/correctness.html)) _AI-built, Reimplementation, ★ 1.2k_
- **[ElixirOffice](https://github.com/leag1234/elixiroffice)**: rebuilds Microsoft Office's interface. An office suite with Microsoft Office's ribbon, dialogs and shortcuts, built on the ONLYOFFICE engine by way of Euro-Office. Gaël Duval directed LLM coding agents to build it. Desktop and self-hosted server versions, in beta. _AI-built, Reimplementation, ★ 1k_
- **[solidcore](https://tangency-labs.github.io/solidcore/)**: rebuilds NVIDIA SMLib, a CAD solid-modelling kernel. A safe-Rust port of the open-source SMLib B-rep kernel that now runs SolidCraft. Many coding agents work on it in parallel under a shared AGENTS.md rulebook, and it has since moved away from the original design. Experimental. _AI-built, Port, ★ 588_
- **[justjshtml](https://github.com/simonw/justjshtml)**: rebuilds JustHTML, in JavaScript. Simon Willison had a coding agent port JustHTML to JavaScript, using the same test suite as the referee. _AI-built, Port, ★ 174_

### Games rebuilt with AI

Decompilations, recompilations and reconstructions of games where AI agents did much of the work. Every one needs your own copy of the game.

- **[Super Smash Bros. Melee decompilation](https://github.com/doldecomp/melee)**: rebuilds Super Smash Bros. Melee (GameCube, 2001). A human-led project since 2020 that finished matching all functions in 2026. AI tools proposed candidates, and some commits credit AI co-authors. _AI-assisted, Decompilation, ★ 2.5k_
- **[CPS-2 Recomp](https://github.com/tmcleroy/cps2recomp)**: rebuilds Capcom CPS-2 arcade games (1993 to 2003). Translates each game's program ahead of time into C++ and runs it on a purpose-built machine, not an emulator, on macOS, Linux, Windows and Android. The fighting games gain training mode, rollback netplay and widescreen. Most commits are co-written with Claude or Codex. _AI-built, Recompilation, ★ 359_
- **[OpenRAC](https://openrac.dev/)**: rebuilds Ratchet & Clank series (PS2, 2002 to 2005). A matching decompilation and PC port of the series. Ratchet & Clank and Going Commando are playable from your own disc; the later games are in progress. Some commits are co-written with Claude and Codex. _AI-assisted, Decompilation, ★ 299_
- **[Super Mario 64 DS decompilation](https://github.com/tangosdev/sm64ds-decomp)**: rebuilds Super Mario 64 DS (Nintendo DS, 2004). A from-scratch, byte-matching decompilation into C and C++, nearly complete, made with Claude, Codex and other models. _AI-built, Decompilation, ★ 294_
- **[Resident Evil Code: Veronica X recomp](https://github.com/kastieloficial/RE-Code-Veronica-PS3-HD-Recomp-PC)**: rebuilds Resident Evil Code: Veronica X HD (PS3, 2011). A native Windows port of the PS3 release made by static recompilation, with speedrun tools, saves anywhere and custom skins. Bring your own PSN copy. Most commits are co-written with an AI agent. _AI-built, Recompilation, ★ 255_
- **[Paleblood](https://github.com/Yharnam-Hunters/Paleblood)**: rebuilds Bloodborne (PS4, 2015). Rewrites the game's code as readable C++, one verified function at a time, with its own runtime. Not playable yet: it reaches the title screen and early scenes. Many commits are co-written with Codex. _AI-assisted, Decompilation, ★ 246_
- **[Snowboard Kids 2 decompilation](https://github.com/cdlewis/snowboardkids2-decomp)**: rebuilds Snowboard Kids 2 (N64, 1999). Chris Lewis ran Claude in an unattended loop, one function at a time, and reached a 100% matching decompilation. His blog posts made the method famous. ([write-up](https://blog.chrislewis.au/using-coding-agents-to-decompile-nintendo-64-games/)) _AI-built, Decompilation, ★ 201_
- **[Halo 2 decompilation](https://github.com/kirklandsig/halo2-decompiled)**: rebuilds Halo 2 (Xbox, 2004). A community matching decompilation, rebuilt byte for byte, aimed at native PC, Linux and handheld ports. Contributors, the maintainer included, work in parallel lanes with Claude and Codex; about 89% of the game's code matches so far. _AI-built, Decompilation, ★ 187_
- **[DX-Ball reconstruction](https://github.com/N0zoM1z0/dx-ball)**: rebuilds DX-Ball 1.07 (Windows, 1996). A coding agent driving REA reconstructs the game, checked against the original x86 with differential tests and a pinned MSVC toolchain. _AI-built, Reimplementation, ★ 124_
- **[NYC REEDux](https://github.com/roz1077/true-crime-new-york-city-recomp)**: rebuilds True Crime: New York City (Xbox, 2005). A native Windows and Linux port of the Xbox game, statically recompiled to C++ with Xbox XBE Recomp, adding widescreen, modern upscalers and save fixes. Many commits are co-written with an AI agent. _AI-assisted, Recompilation, ★ 105_
- **[Brave Fencer Musashi decompilation](https://github.com/Druthulu/BFM-decomp)**: rebuilds Brave Fencer Musashi (PlayStation, 1998). A matching decompilation whose rebuilt binaries are byte-identical to the originals. The repo documents how AI was used. ([write-up](https://github.com/Druthulu/BFM-decomp/blob/main/docs/story.md)) _AI-assisted, Decompilation, ★ 103_
- **[Gran Turismo 4 ReGPU](https://github.com/zer0ducksgiven/Gran-Turismo-4-ReGPU)**: rebuilds Gran Turismo 4 (PS2, 2004). A native Windows port built on the gt4-decomp matching decompilation, developed with Claude Code. Playable but in progress; bring your own copy. _AI-built, Port, ★ 74_
- **[Snowboard Kids decompilation](https://github.com/cdlewis/snowboardkids-decomp)**: rebuilds Snowboard Kids (N64, 1998). The same approach applied to the first game, again reaching 100% matching code, with several AI models. _AI-built, Decompilation, ★ 60_
- **[DRIG](https://github.com/PipeKnight/drig-race-driver)**: rebuilds Race Driver: GRID (PC, 2008). A Rust and Bevy engine that plays the 2008 racing game from your own Steam or GOG copy. The author studies the original in Ghidra and checks the new code against recorded driving and audio traces. Single races can be finished; v0.1.0 is experimental. _AI-built, Reimplementation, ★ 56_
- **[Little Planet](https://github.com/carl0srmz/littleplanet)**: rebuilds Sonic CD (Mega-CD, 1993). A static recompilation of Sonic CD into a native PC program. _AI-assisted, Recompilation, ★ 56_
- **[Breath of Fire III PC Port](https://github.com/kerokline/BreathOfFire3PCPort)**: rebuilds Breath of Fire III (PC, 2001). Replaces the buggy 2001 Chinese PC port's executable with a decompiled one that carries no Capcom code, and installs from the PC, PlayStation or PSP release. The author, a database developer, says the project relies heavily on AI for its code. _AI-built, Decompilation, ★ 44_
- **[Klonoa: Empire of Dreams decompilation](https://github.com/macabeus/kl-eod-decomp)**: rebuilds Klonoa: Empire of Dreams (GBA, 2001). A matching decompilation in progress since March 2026, with Claude Code credited in its commits. _AI-assisted, Decompilation, ★ 17_
- **[HardDaysEngine](https://github.com/krj29b/HardDaysEngine)**: rebuilds Moonstone: A Hard Days Knight (Amiga, 1991). A Python engine that decodes the game's scripts, graphics and sound from your own Amiga disk images at runtime, and runs a deterministic 50 Hz simulation with exact 68000 arithmetic. The author describes it as a clean-room reimplementation. _AI-built, Clean-room, ★ 3_
- **[OpenAllies](https://playopenallies.com/openallies)**: rebuilds Axis & Allies (PC, 2004). This Rust reimplementation uses Bevy to run campaigns, LAN battles and a scenario editor. It loads maps, models and audio from your own copy of the game with Expanded 16.1 installed. _AI-assisted, Reimplementation_

### Game engine reimplementations

Long-running community engines that play classic games on modern systems. Most load the data files from a copy you own.

- **[OpenRA](https://www.openra.net)**: rebuilds Command & Conquer, Red Alert and Dune 2000. A modern engine for early Westwood strategy games, with online play. _Reimplementation, ★ 18k_
- **[OpenRCT2](https://openrct2.io)**: rebuilds RollerCoaster Tycoon 2. A full reimplementation of the game with multiplayer, bigger maps and modern display support. Uses the data files from your copy. _Reimplementation, ★ 16.7k_
- **[openage](https://github.com/SFTtech/openage)**: rebuilds Age of Empires II. A free engine clone of Age of Empires and its successors. _Reimplementation, ★ 14.7k_
- **[DevilutionX](https://github.com/diasurgical/DevilutionX)**: rebuilds Diablo and Hellfire. Diablo for modern systems, built from reconstructed source code. Needs the data file from your copy. _Port, ★ 10.1k_
- **[OpenTTD](https://www.openttd.org)**: rebuilds Transport Tycoon Deluxe. Started as a reimplementation and grew into its own game. It runs on free replacement graphics and sound, so you don't need the original. _Reimplementation, ★ 8.6k_
- **[OpenMW](https://openmw.org)**: rebuilds The Elder Scrolls III: Morrowind. A new open-world RPG engine that plays Morrowind from your own data files. _Reimplementation, ★ 6.8k_
- **[VCMI](https://vcmi.eu)**: rebuilds Heroes of Might and Magic III. An open engine for Heroes III with mod support and new features. _Reimplementation, ★ 6.1k_
- **[OpenLara](https://github.com/XProger/OpenLara)**: rebuilds Tomb Raider (1996). A classic Tomb Raider engine that runs on everything from browsers to old consoles. _Reimplementation, ★ 5.2k_
- **[CorsixTH](https://github.com/CorsixTH/CorsixTH)**: rebuilds Theme Hospital. An open-source clone of Theme Hospital's engine, using the original game's data. _Reimplementation, ★ 4.8k_
- **[fheroes2](https://github.com/ihhub/fheroes2)**: rebuilds Heroes of Might and Magic II. A recreation of the Heroes II engine with modern resolutions and quality-of-life fixes. _Reimplementation, ★ 3.8k_
- **[Julius](https://github.com/bvschaik/julius)**: rebuilds Caesar III. Reimplements Caesar III exactly, keeping the original gameplay. _Reimplementation, ★ 3.5k_
- **[ScummVM](https://www.scummvm.org)**: rebuilds LucasArts SCUMM and hundreds of other adventure engines. A collection of reimplemented point-and-click engines. Several games it supports are legally free to download. _Reimplementation, ★ 2.9k_
- **[OpenXcom](https://openxcom.org)**: rebuilds UFO: Enemy Unknown (X-COM) and Terror from the Deep. An open-source clone of the original X-COM, with a large modding scene. _Reimplementation, ★ 2.3k_
- **[Augustus](https://github.com/Keriew/augustus)**: rebuilds Caesar III. A fork of Julius that adds gameplay changes and new features. _Reimplementation, ★ 2.2k_
- **[OpenSAGE](https://github.com/OpenSAGE/OpenSAGE)**: rebuilds EA's SAGE engine (Command & Conquer: Generals). A reimplementation of the 3D strategy engine behind Generals and its successors. _Reimplementation, ★ 1.7k_
- **[Freedoom](https://freedoom.github.io)**: rebuilds Doom's game data. Complete free replacement art, sound and levels for any Doom engine. It shows how a project can avoid the original assets altogether. _Reimplementation, ★ 1.4k_
- **[GemRB](https://gemrb.org)**: rebuilds BioWare's Infinity Engine (Baldur's Gate, Planescape: Torment). A portable implementation of the Infinity Engine. _Reimplementation, ★ 1.3k_
- **[Falltergeist](https://github.com/falltergeist/falltergeist)**: rebuilds Fallout 2. A cross-platform Fallout 2 engine in C++. Development has been quiet since 2023. _Reimplementation, ★ 883_
- **[Exult](https://exult.info)**: rebuilds Ultima VII. Recreates Ultima VII and its expansion for modern systems from the original data files. _Reimplementation, ★ 718_
- **[Open Fodder](https://github.com/OpenFodder/openfodder)**: rebuilds Cannon Fodder. An open-source engine for Cannon Fodder that also runs the free demo data. _Reimplementation, ★ 633_

### Decompilations and recompilations

Human-led projects that turned console games back into buildable source code or native PC programs. They ship no game assets.

- **[Super Mario 64 decompilation](https://github.com/n64decomp/sm64)**: rebuilds Super Mario 64 (N64, 1996). The landmark matching decompilation that started the modern decomp scene and led to PC ports. _Decompilation, ★ 9k_
- **[Zelda64Recomp](https://github.com/Zelda64Recomp/Zelda64Recomp)**: rebuilds The Legend of Zelda: Majora's Mask (N64, 2000). A static recompilation into a native PC program, with high frame rates and widescreen support. _Recompilation, ★ 7.8k_
- **[Ship of Harkinian](https://github.com/HarbourMasters/Shipwright)**: rebuilds The Legend of Zelda: Ocarina of Time (N64, 1998). A PC port built on the Ocarina of Time decompilation. It reads the assets from your own ROM. _Port, ★ 6.3k_
- **[Ocarina of Time decompilation](https://github.com/zeldaret/oot)**: rebuilds The Legend of Zelda: Ocarina of Time (N64, 1998). A matching decompilation by the zeldaret team. _Decompilation, ★ 5.8k_
- **[2 Ship 2 Harkinian](https://github.com/2ship2harkinian/2ship2harkinian)**: rebuilds The Legend of Zelda: Majora's Mask (N64, 2000). A PC port of Majora's Mask built on its decompilation. _Port, ★ 2.6k_
- **[Perfect Dark PC port](https://github.com/perfect-dark-pc-port/perfect_dark)**: rebuilds Perfect Dark (N64, 2000). A port of the Perfect Dark decompilation to modern platforms. _Port, ★ 2.1k_
- **[Lain decompilation](https://github.com/virtualonno/lain)**: rebuilds Serial Experiments Lain (PS1, 1998). A 100% matching decompilation in C and MIPS assembly; both discs' executable is rebuilt byte for byte from one source tree. _Decompilation, ★ 204_
- **[SSX 3, decompiled](https://github.com/andersfischernielsen/ssx3-decomp)**: rebuilds SSX 3 (PS2, 2003). Statically recompiles the game to Rust, then replaces it function by function with hand-ported Rust; rendering, sound and input are native. Fully playable. Ships an AGENTS.md for coding agents. _AI-assisted, Recompilation, ★ 70_

### Clean-room classics

Famous independent reimplementations, from the BIOS that made PC clones possible to a Photoshop-compatible editor in the browser.

- **[ReactOS](https://reactos.org)**: rebuilds Windows NT. A free Windows-compatible operating system. It audited its own code to keep it clean-room. _Clean-room, ★ 18.7k_
- **[Redox OS](https://www.redox-os.org)**: rebuilds A Unix-like operating system. A microkernel operating system written from scratch in Rust, with its own C library so that Unix and Linux programs can be ported to it. The project does not accept contributions generated by LLMs. _Reimplementation, ★ 16.8k_
- **[Mono](https://www.mono-project.com)**: rebuilds Microsoft .NET Framework. An open implementation of .NET from the published ECMA standards. It is now looked after by the Wine project. _Reimplementation, ★ 11.5k_
- **[Photopea](https://www.photopea.com)**: rebuilds Adobe Photoshop. One developer's browser-based editor that opens and saves PSD files. It began as a PSD viewer and is written from scratch in plain JavaScript. ([write-up](https://blog.photopea.com/creating-photopea.html)) _Reimplementation, ★ 8.6k_
- **[Wine](https://www.winehq.org)**: rebuilds The Windows API. Runs Windows programs on Linux and macOS by reimplementing Windows itself. It is also what Steam's Proton is built on. _Clean-room, ★ 4.3k_
- **[Asahi Linux](https://asahilinux.org)**: rebuilds Drivers for Apple Silicon Macs. Reverse-engineered Apple's undocumented GPU and hardware to run Linux on M-series Macs. _Reimplementation, ★ 3.1k_
- **[Haiku](https://www.haiku-os.org)**: rebuilds BeOS. An operating system that reimplements BeOS and runs its applications. _Reimplementation, ★ 2.4k_
- **[Samba](https://www.samba.org)**: rebuilds Windows file sharing (SMB) and Active Directory. Reimplemented Microsoft's networking protocols by watching them on the wire. _Clean-room, ★ 1.2k_
- **[FreeDOS](https://www.freedos.org)**: rebuilds MS-DOS. A complete DOS-compatible operating system, still used to run old games and firmware tools. _Reimplementation, ★ 1.1k_
- **[AROS](https://aros.sourceforge.io)**: rebuilds AmigaOS 3.1. A portable reimplementation of the AmigaOS 3.1 programming interfaces. _Reimplementation, ★ 526_
- **[Apache Harmony](https://harmony.apache.org)**: rebuilds Java SE. A clean-room Java class library whose code lived on in Android. The project was retired in 2011. _Clean-room, ★ 95_
- **[Nouveau](https://nouveau.freedesktop.org)**: rebuilds NVIDIA's graphics drivers. Open-source NVIDIA drivers, built by tracing what the proprietary driver does. _Reimplementation_
- **[Phoenix BIOS](https://en.wikipedia.org/wiki/Clean-room_design)**: rebuilds The IBM PC BIOS. The textbook clean-room project. One team described the IBM BIOS and a separate team that had never seen it wrote new code. That made PC clones possible. Compaq did the same for its own machines a year earlier. _Clean-room_

### Tools for rebuilders

What people use to study the original and check the rebuild against it: decompilers, AI bridges, matching and diffing tools.

- **[REA](https://github.com/morluto/rea)**: rebuilds Reverse engineering for AI agents. Gives a coding agent tools to study apps and binaries, including APKs, native code, .NET, Electron and web pages. Every finding cites its evidence. The DX-Ball reconstruction above uses it. _Tool, ★ 501k_
- **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)**: rebuilds Disassembler and decompiler. The NSA's free reverse-engineering suite, with disassembly, pseudocode and scripting. _Tool, ★ 103k_
- **[jadx](https://github.com/skylot/jadx)**: rebuilds Android app decompiler. Decompiles DEX and APK files to readable Java. _Tool, ★ 52.4k_
- **[IDA Pro MCP](https://github.com/mrexodia/ida-pro-mcp)**: rebuilds IDA Pro, for AI agents. Connects IDA Pro to language models over MCP. _Tool, ★ 13.8k_
- **[GhidraMCP](https://github.com/LaurieWired/GhidraMCP)**: rebuilds Ghidra, for AI agents. An MCP server that lets an AI model drive Ghidra. _Tool, ★ 12.3k_
- **[N64Recomp](https://github.com/N64Recomp/N64Recomp)**: rebuilds N64 static recompiler. Turns N64 game code into C that compiles to a native program. Zelda64Recomp is built with it. _Tool, ★ 8.5k_
- **[Kuna](https://kuna.noelo.org)**: rebuilds Agent-first decompiler. A Rust decompiler ported from Ghidra's and built to be driven and improved by coding agents. Ships a skill for Claude Code, Codex and OpenCode, and can serve as Ghidra's decompiler backend. Its commits are co-written with Claude. _AI-built, Tool, ★ 1.2k_
- **[GhidrAssist](https://github.com/symgraph/GhidrAssist)**: rebuilds LLM help inside Ghidra. A Ghidra extension that explains functions and suggests names with an LLM. _Tool, ★ 789_
- **[m2c](https://github.com/matt-kempster/m2c)**: rebuilds Assembly to C. A decompiler that turns MIPS, PowerPC, ARM and SuperH assembly into a first draft of C. _Tool, ★ 686_
- **[decomp.me](https://decomp.me)**: rebuilds Shared matching decompilation. Paste a function and work with others in the browser until the compiled output matches the original. _Tool, ★ 670_
- **[objdiff](https://github.com/encounter/objdiff)**: rebuilds Object file diffing. A local tool that diffs your compiled code against the original, used by most decompilation projects. _Tool, ★ 630_
- **[decomp.wtf](https://github.com/i12bp8/decomp.wtf)**: rebuilds Agent-driven matching decompilation. A command-line tool that lets Claude Code and similar agents decompile GameCube and Wii games you own, function by function. Its author archived it in October 2026. _Tool, ★ 559_
- **[splat](https://github.com/ethteck/splat)**: rebuilds Binary splitter. Splits a ROM into code and asset files to start a decompilation. _Tool, ★ 392_
- **[decomp-permuter](https://github.com/simonlindholm/decomp-permuter)**: rebuilds Match finder. Randomly rewrites C code to find a version that compiles to the original bytes. _Tool, ★ 250_

### Sources and credits

We found many of these projects through the lists below. The descriptions here are our own.

- [awesome-game-remakes](https://github.com/radek-sprta/awesome-game-remakes) by Radek Sprta (CC BY-SA 4.0). Used for: Game engine reimplementations.
- [Open Source Game Clones](https://osgameclones.com) by opengaming. Used for: Game engine reimplementations.
- [open-source-games](https://github.com/bobeff/open-source-games) by bobeff (CC0 1.0). Used for: Game engine reimplementations.
- [List of game engine recreations](https://en.wikipedia.org/wiki/List_of_game_engine_recreations) by Wikipedia (CC BY-SA 4.0). Used for: Game engine reimplementations.
- [AI reverse engineered games](https://reversedwithai.com/ai-game-decompilation) by reversedwithai.com. Used for: Games rebuilt with AI.
- [AI-assisted decompilation for retro games](https://www.retroreversing.com/ai-assisted-decompilation) by Retro Reversing. Used for: Games rebuilt with AI, tools.
- [Which games has AI decompiled? The verified list](https://capitalandcompute.net/md/which-games-has-ai-decompiled.md) by Capital and Compute. Used for: Games rebuilt with AI.
- [decomp.dev](https://decomp.dev) by encounter. Used for: Decompilation progress.
- [clean-room-reimplementation topic](https://github.com/topics/clean-room-reimplementation) by GitHub. Used for: Software rebuilt with AI.
- [AI makes open-source clean-room implementations of Photoshop and Premiere](https://www.phoronix.com/news/Photocraft-Filmcraft-AI) by Phoronix. Used for: ArtCraft Crafting Apps.

### Related directories

Other lists that track rebuilds, reimplementations and decompilations. Worth browsing and starring.

- [Remade](https://remade.wiki) by replicraft. Community directory of open-source reimplementations of closed-source apps, mostly creative and productivity tools.
- [Awesome REA](https://awesomerea.org) by reacher-z. Bilingual, searchable catalog of reverse-engineering tools, reconstruction projects, case studies and research.
- [Awesome Reverse Engineering](https://github.com/morluto/awesome-reverse-engineering) by morluto. Task-oriented list of reverse-engineering tools and learning resources, by REA's maintainer.
- [Awesome Decomp Games](https://submitgame.github.io/awesome-decomp-games/) by SubmitGame. Rated index of game decompilations, recompilations, source ports and engine remakes.
- [awesome-game-decompilations](https://github.com/CharlotteCross1998/awesome-game-decompilations) by CharlotteCross1998. Hundreds of game decompilation and recompilation projects, grouped by console.
- [awesome-unofficial-pc-ports](https://github.com/Sebastrion/awesome-unofficial-pc-ports) by Sebastrion. Player-friendly guide to unofficial PC ports of console games.
- [Awesome REA Cases](https://github.com/songshikang0111/awesome-REA-cases) by songshikang0111. AI-assisted reverse-engineering case studies, separating reported from reproduced results.
- [awesome-rea](https://github.com/yibie/awesome-rea) by yibie. AI-assisted game decompilations and ports organized around their stated acceptance checks, plus practitioner write-ups.
- [Awesome REA (AIshihzong)](https://github.com/AIshihzong/awesome-reverse-engineer-anything) by AIshihzong. Bilingual (EN/中文) list of AI reverse-engineering and rebuild cases, each checked against its sources for whether it really used REA, with an index by the app a project replaces.
- [Awesome Reverse Engineer Anything (maluramichael)](https://github.com/maluramichael/awesome-reverse-engineer-anything) by maluramichael. Trending open reverse-engineering projects across apps, games, consoles, protocols and devices, with daily star trends.
<!-- list:end -->

## Contributing

Add a project by filling in the [suggestion form](https://github.com/a-barzanti/ai-rebuilds/issues/new?template=suggest-project.yml),
or edit [`data/projects.json`](data/projects.json) and open a pull request. The steps and fields are in
[CONTRIBUTING.md](CONTRIBUTING.md).

## How it works

Plain HTML, CSS and JavaScript with no framework and no build step. [Bun](https://bun.sh) runs the scripts.

```text
data/projects.json       the list: categories, projects, sources
index.html               home page; the list inside it is generated
README.md                this file; the list above is generated
feed.xml                 Atom feed of new entries; generated
scripts/render.ts        data → HTML, Markdown and the feed
scripts/sync.ts          writes the generated parts (bun run sync)
scripts/check.ts         validates the data, checks the generated parts are current (bun run check)
scripts/refresh.ts       updates GitHub stars and activity, checks links (bun run refresh)
guide/  contribute/  privacy/
docs/promotion.md        promotion plan, status and ready-to-paste posts
```

`.github/workflows/site.yml` checks and deploys to GitHub Pages on every push to `main`.
`.github/workflows/refresh.yml` runs `bun run refresh` every Monday, commits the result, and that triggers a deploy.

## License

The code and the list are MIT licensed. Listed projects belong to their authors. Descriptions are our own; see the
sources and credits above for the lists that helped us find them.
