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
_162 projects. List updated 21 Dec 2026; GitHub stars refreshed 21 Dec 2026. Browse, search and filter it at [ai-rebuilds.com](https://ai-rebuilds.com)._

- [ArtCraft Crafting Apps](#artcraft-crafting-apps)
- [Software rebuilt with AI](#software-rebuilt-with-ai)
- [Games rebuilt with AI](#games-rebuilt-with-ai)
- [Game engine reimplementations](#game-engine-reimplementations)
- [Decompilations and recompilations](#decompilations-and-recompilations)
- [Clean-room classics](#clean-room-classics)
- [Tools for rebuilders](#tools-for-rebuilders)

### ArtCraft Crafting Apps

A suite of desktop apps, each rebuilding a well-known creative or office tool from scratch in Rust. The authors describe them as clean-room reimplementations written predominantly by Claude Code and other AI agents.

- **[PhotoCraft](https://github.com/storytold/photocraft)**: rebuilds Adobe Photoshop. A layer-based photo editor written from scratch in Rust. _AI-built, Clean-room, ★ 85.4k_
- **[ArtCraft](https://getartcraft.com)**: rebuilds Adobe Creative Cloud and Microsoft Office. The umbrella project and launcher for the Crafting Apps below. ([write-up](https://www.phoronix.com/news/Photocraft-Filmcraft-AI)) _AI-built, Clean-room, ★ 44.1k_
- **[PdfCraft](https://github.com/storytold/pdfcraft)**: rebuilds Adobe Acrobat. A PDF reader and editor written from scratch in Rust. _AI-built, Clean-room, ★ 24.1k_
- **[FilmCraft](https://github.com/storytold/filmcraft)**: rebuilds Adobe Premiere Pro. A nonlinear video editor written from scratch in Rust. _AI-built, Clean-room, ★ 20.2k_
- **[WordCraft](https://github.com/storytold/wordcraft)**: rebuilds Microsoft Word. A word processor, described as a clean-room reimplementation in pure Rust. _AI-built, Clean-room, ★ 19.6k_
- **[LightCraft](https://github.com/storytold/lightcraft)**: rebuilds Adobe Lightroom. A non-destructive photo developer and organizer written from scratch in Rust. _AI-built, Clean-room, ★ 17.1k_
- **[VectorCraft](https://github.com/storytold/vectorcraft)**: rebuilds Adobe Illustrator. A vector art tool written from scratch in Rust. _AI-built, Clean-room, ★ 12.7k_
- **[EffectCraft](https://github.com/storytold/effectcraft)**: rebuilds Adobe After Effects. Motion graphics and compositing, written from scratch in Rust. _AI-built, Clean-room, ★ 10k_
- **[CADCraft](https://github.com/storytold/cadcraft)**: rebuilds AutoCAD. Computer-aided design and drafting, described as a clean-room AutoCAD-style app in Rust. _AI-built, Clean-room, ★ 9.2k_
- **[GridCraft](https://github.com/storytold/gridcraft)**: rebuilds Microsoft Excel. A spreadsheet, described as a clean-room reimplementation in pure Rust. _AI-built, Clean-room, ★ 8.3k_
- **[FigCraft](https://github.com/storytold/figcraft)**: rebuilds Figma. Interface design and prototyping, a clean-room take on collaborative design tools in Rust. _AI-built, Clean-room, ★ 6.2k_
- **[DesignCraft](https://github.com/storytold/designcraft)**: rebuilds Adobe InDesign. A page layout and publishing editor written from scratch in Rust. _AI-built, Clean-room, ★ 5.6k_
- **[DeckCraft](https://github.com/storytold/deckcraft)**: rebuilds Microsoft PowerPoint. Presentations and slide shows, described as a clean-room reimplementation in pure Rust. _AI-built, Clean-room, ★ 5.2k_
- **[SoundCraft](https://github.com/storytold/soundcraft)**: rebuilds Avid Pro Tools. A digital audio workstation, described as a clean-room reimplementation in pure Rust. _AI-built, Clean-room, ★ 4.9k_
- **[AniCraft](https://github.com/storytold/anicraft)**: rebuilds Adobe Animate. A 2D animation editor written from scratch in Rust. The newest app in the suite. _AI-built, Clean-room, ★ 703_

### Software rebuilt with AI

Frameworks, compilers, parsers and engines that were rebuilt, ported or rewritten mostly by coding agents, with the people directing them.

- **[Ladybird LibJS in Rust](https://github.com/LadybirdBrowser/ladybird)**: rebuilds Ladybird's C++ JavaScript engine frontend. Andreas Kling ported LibJS's lexer, parser, AST and bytecode generator from C++ to Rust in about two weeks, using Claude Code and Codex. ([write-up](https://ladybird.org/posts/adopting-rust/)) _AI-assisted, Port, ★ 72.6k_
- **[DiPlay](https://shihabal3amri.github.io/DiPlay/)**: rebuilds Apple CarPlay receiver. An independent CarPlay receiver app for compatible BYD Android head units, wired and wireless, in a public preview. Most commits are co-written with Claude. _AI-built, Reimplementation, ★ 14.8k_
- **[vinext](https://github.com/cloudflare/vinext)**: rebuilds Next.js. Cloudflare reimplemented the Next.js API surface on Vite in about a week, with one engineer directing AI models. ([write-up](https://blog.cloudflare.com/vinext/)) _AI-built, Reimplementation, ★ 9.5k_
- **[pgrust](https://pgrust.com)**: rebuilds PostgreSQL. A Rust reimplementation of Postgres that speaks its wire protocol and SQL dialect, with a new JIT-compiled query engine. Its author built it by directing coding agents, mainly Codex. Still in beta. ([write-up](https://malisper.me/pgrust-rebuilding-postgres-in-rust-with-ai/)) _AI-built, Reimplementation, ★ 6.9k_
- **[Claude's C Compiler](https://github.com/anthropics/claudes-c-compiler)**: rebuilds GCC, as a C compiler. Sixteen parallel Claude agents wrote a dependency-free C compiler in Rust that can build the Linux kernel. Not validated for production use. ([write-up](https://www.anthropic.com/engineering/building-c-compiler)) _AI-built, Reimplementation, ★ 2.9k_
- **[chardet 7](https://github.com/chardet/chardet)**: rebuilds chardet 6 (LGPL). An AI-driven rewrite of the Python encoding detector that changed its licence from LGPL to MIT, then 0BSD. The project's original author disputes the relicensing. It became the test case for AI clean-room claims. ([write-up](https://simonw.substack.com/p/can-coding-agents-relicense-open)) _AI-built, Rewrite, ★ 2.7k_
- **[FastRender](https://github.com/wilsonzlin/fastrender)**: rebuilds A web browser engine. An experimental browser engine written by thousands of parallel agents in Cursor's research on long-running autonomous coding. ([write-up](https://simonwillison.net/2026/Jan/23/fastrender/)) _AI-built, Reimplementation, ★ 1.6k_
- **[JustHTML](https://github.com/EmilStenstrom/justhtml)**: rebuilds html5lib. A pure-Python HTML5 parser built with coding agents against the official html5lib test suite, which it passes in full. ([write-up](https://emilstenstrom.github.io/justhtml/correctness.html)) _AI-built, Reimplementation, ★ 1.2k_
- **[UU Remote Linux host](https://github.com/VallierDev/uu-remote-linux)**: rebuilds NetEase UU Remote host (Linux). An unofficial Linux host for NetEase's UU Remote desktop app, written before NetEase shipped one. The author says it was made with Claude and Codex. _AI-assisted, Reimplementation, ★ 1.1k_
- **[ElixirOffice](https://github.com/leag1234/elixiroffice)**: rebuilds Microsoft Office's interface. An office suite with Microsoft Office's ribbon, dialogs and shortcuts, built on the ONLYOFFICE engine by way of Euro-Office. Gaël Duval directed LLM coding agents to build it. Desktop and self-hosted server versions, in beta. _AI-built, Reimplementation, ★ 1k_
- **[AARE](https://github.com/prototux/AARE)**: rebuilds Android Auto (phone side). An open-source reimplementation of the phone side of Android Auto. Most commits are co-written with Claude. _AI-built, Reimplementation, ★ 827_
- **[solidcore](https://tangency-labs.github.io/solidcore/)**: rebuilds NVIDIA SMLib, a CAD solid-modelling kernel. A safe-Rust port of the open-source SMLib B-rep kernel that now runs SolidCraft. Many coding agents work on it in parallel under a shared AGENTS.md rulebook, and it has since moved away from the original design. Experimental. _AI-built, Port, ★ 596_
- **[justjshtml](https://github.com/simonw/justjshtml)**: rebuilds JustHTML, in JavaScript. Simon Willison had a coding agent port JustHTML to JavaScript, using the same test suite as the referee. _AI-built, Port, ★ 174_
- **[rec-rs](https://rec-rs.vercel.app)**: rebuilds OBS Studio (recording). A fast macOS screen and camera recorder in Rust, reverse engineered clean-room from OBS Studio's behaviour with REA and Claude Code. Records screen, system audio, microphone and webcam into one file. _AI-built, Clean-room, ★ 144_
- **[sketch](https://github.com/michaelshimeles/sketch)**: rebuilds Paper (design canvas). A native Rust infinite canvas for design and whiteboarding, modelled clean-room on the behaviour of Paper with REA and Claude Code. _AI-assisted, Clean-room, ★ 121_
- **[Champagne](https://github.com/unixzii/Champagne)**: rebuilds Mac OS X 10.6 Snow Leopard app runtime. Runs applications from Mac OS X 10.6 on other systems without a virtual machine, the way Wine runs Windows programs. Many commits are co-written with Claude. _AI-assisted, Reimplementation, ★ 111_
- **[OpenGHub](https://github.com/Slyvan25/OpenGHub)**: rebuilds Logitech G HUB. A Linux-native reimplementation of Logitech G HUB that talks HID++ 2.0 to the devices directly: DPI, lighting, macros, on-board profiles, racing wheels and firmware updates. Many commits are co-written with Claude. _AI-assisted, Reimplementation, ★ 60_

### Games rebuilt with AI

Decompilations, recompilations and reconstructions of games where AI agents did much of the work. Every one needs your own copy of the game.

- **[TotK Recomp](https://github.com/valentderah/totk-pc-recomp)**: rebuilds The Legend of Zelda: Tears of the Kingdom (Switch, 2023). A static recompilation to native Windows and Linux with a Vulkan renderer; playable, with bugs still expected. The README says most of the code is written by Claude Code under the maintainer's direction. _AI-built, Recompilation, ★ 9.3k_
- **[MacNativeGames](https://github.com/ly05010419/MacNativeGames)**: rebuilds Zelda: Tears of the Kingdom and Breath of the Wild (Switch). Runs your own copies natively on Apple silicon Mac, iPhone and iPad: the games' ARM64 code runs directly, with NVN rebuilt on Metal. Most commits are co-written with Claude. _AI-built, Recompilation, ★ 8.8k_
- **[Savage Wind Recomp](https://github.com/Revivedx/SavageWindRecomp)**: rebuilds The Legend of Zelda: Breath of the Wild (Switch, 2017). A work-in-progress static recompilation of BotW 1.9.0 for Windows, Linux and Apple silicon Macs. The README says it is written by Claude through Claude Code, directed and tested by a human. _AI-built, Recompilation, ★ 6.1k_
- **[LAS Recomp](https://github.com/peiikai/LASRecomp)**: rebuilds The Legend of Zelda: Link's Awakening (Switch, 2019). A static recompilation to native Windows, macOS, Linux, Android and iOS, in beta. The README says its code is written and maintained by Claude through Claude Code. _AI-built, Recompilation, ★ 2.7k_
- **[Super Smash Bros. Melee decompilation](https://github.com/doldecomp/melee)**: rebuilds Super Smash Bros. Melee (GameCube, 2001). A human-led project since 2020 that finished matching all functions in 2026. AI tools proposed candidates, and some commits credit AI co-authors. _AI-assisted, Decompilation, ★ 2.5k_
- **[Mario Kart World Recomp](https://github.com/adriadam10/mkw-recomp)**: rebuilds Mario Kart World (Switch 2, 2025). Translates the game's AArch64 code to C ahead of time and builds a native Linux and Windows program from your own dump. Most commits are co-written with Claude. _AI-built, Recompilation, ★ 2.3k_
- **[Zelda Wind Waker HD Recomp](https://github.com/ZeldaWWHDRecomp/ZeldaWWHDRecomp)**: rebuilds The Legend of Zelda: The Wind Waker HD (Wii U, 2013). A static recompilation of the Wii U release for macOS, Linux, Windows and Android, where a setup app builds the game on the phone. Nearly every commit is co-written with Claude. _AI-built, Recompilation, ★ 2.1k_
- **[WiiCompiled](https://github.com/patchzyy/Wiicompiled)**: rebuilds Mario Kart Wii (Wii, 2008). The first static recompilation of a Wii game: a native PC port of Mario Kart Wii with no emulator, interpreter or JIT. Its README says AI coding tools were used in development, and other Wii ports now build on it. _AI-assisted, Recompilation, ★ 1.5k_
- **[BOTW Recomp Android](https://github.com/mamcjr/BOTWRecompAndroid)**: rebuilds The Legend of Zelda: Breath of the Wild (Switch, 2017). A port of BotW to Android phones by static recompilation, not emulation. The README says it is made almost entirely with Claude Code. _AI-built, Recompilation, ★ 1.4k_
- **[inFAMOUS Second Son PC](https://github.com/HayatoG/iss_pc)**: rebuilds inFAMOUS Second Son (PS4, 2014). Runs the game's original code natively on the CPU, with the PS4 system reimplemented and the GPU translated to Vulkan; playable, in development. First Light runs too. Many commits are co-written with Claude. _AI-assisted, Recompilation, ★ 1.4k_
- **[Ocarina Recomp](https://github.com/sostenesfreitas/ocarina-recomp)**: rebuilds The Legend of Zelda: Ocarina of Time (Switch 2 release). Translates the game's code to C and compiles it as a Windows program, with the Switch 2 graphics converted to Vulkan, all built on your PC from your own copy. Most commits are co-written with Claude. _AI-built, Recompilation, ★ 1.3k_
- **[Hell's Gate](https://github.com/florinp93/hells-gate-recomp)**: rebuilds Dante's Inferno (Xbox 360, 2010). A PC port built with the ReXGlue SDK, translating the Xbox 360 PowerPC executable into portable C++. Many commits are co-written with Claude. _AI-assisted, Recompilation, ★ 1k_
- **[benilla](https://github.com/benilla-dev/benilla)**: rebuilds World of Warcraft 1.12.1 client (PC, 2006). A complete WoW 1.12.1 client written from scratch in Rust and Bevy: questing, raids, battlegrounds, guilds and the auction house, on the stock interface with your addons, over the original protocol. Nearly every commit is co-written with Claude. _AI-built, Reimplementation, ★ 1k_
- **[UltraTears](https://github.com/kuraeow/ultratears)**: rebuilds The Legend of Zelda: Tears of the Kingdom (Switch, 2023). Another static recompilation of TotK 1.4.3, for Windows, Linux and the Steam Deck, with shaders and textures prepared at build time. Nearly every commit is co-written with Claude. _AI-built, Recompilation, ★ 1k_
- **[Super Odyssey PC Recomp](https://github.com/Simon3Sarkis/super-odyssey-pc-recomp)**: rebuilds Super Mario Odyssey (Switch, 2017). A native port for Windows, Linux and the Steam Deck, with an experimental Mac build, made by static recompilation. The README says AI agents, mostly Claude, write the code. _AI-built, Recompilation, ★ 982_
- **[GTA: Vice City Stories Recomp](https://github.com/gothamor/gta-vcs-recomp)**: rebuilds Grand Theft Auto: Vice City Stories (PS2, 2007). Recompiles the PS2 executable into C++ for native Windows (Direct3D 11) and Linux (Vulkan). Nearly every commit is co-written with Claude. _AI-built, Recompilation, ★ 877_
- **[SpeedBreaker](https://projectugarte.com/speedbreaker/)**: rebuilds Need for Speed: Most Wanted (Xbox 360, 2005). A static recompilation for Steam Deck, Linux and Mac, with an experimental iPhone and iPad build. Bring your own disc. Some commits are co-written with Claude. _AI-assisted, Recompilation, ★ 780_
- **[Takedawn](https://github.com/xenophobentx/takedawn)**: rebuilds Burnout 3: Takedown (Xbox, 2004). A static recompilation of the original Xbox version for Mac, Windows, Linux, the Steam Deck and Android handhelds. The author says Claude does much of the typing. _AI-assisted, Recompilation, ★ 721_
- **[B2recomp](https://github.com/K0NL/B2recomp)**: rebuilds Bayonetta 2 (Switch, 2018). Translates the Switch version's AArch64 code to C on your own PC and builds a native Windows game from your dump. Many commits are co-written with Claude. _AI-assisted, Recompilation, ★ 681_
- **[Yakumo](https://teamgdb.github.io/Yakumo/)**: rebuilds Monster Hunter Portable 3rd HD (PSP/PS3, 2011). A native port made by static recompilation of the PSP code to C++, running on a reimplementation of the PSP system software with Vulkan and SDL3. Many commits are co-written with Codex and Claude. _AI-assisted, Recompilation, ★ 663_
- **[OpenSmash-Ultimate](https://github.com/OpenSmash-Ultimate/ssbu-recomp)**: rebuilds Super Smash Bros. Ultimate (Switch, 2018). A native Windows port by static recompilation, with a Vulkan renderer and fighters as readable C++; online play and rollback are in progress. The author says almost all the code is written by Claude under their direction. _AI-built, Recompilation, ★ 657_
- **[melee-pc](https://github.com/999sian/melee-pc)**: rebuilds Super Smash Bros. Melee (GameCube, 2001). A native PC port built from the doldecomp matching decompilation, in beta, with LAN, friend codes and ranked rollback online in development. Some commits are co-written with Claude. _AI-assisted, Port, ★ 638_
- **[The Last Guardian PC](https://github.com/HayatoG/tlg_pc)**: rebuilds The Last Guardian (PS4, 2016). A native Linux and Windows port on the same core as the inFAMOUS port: stable 30 FPS, optional 60, mouse and keyboard, from your own dump. Most commits are co-written with Claude. _AI-built, Recompilation, ★ 635_
- **[ReStreet](https://samuelit0davila.github.io/fifa-street-pc-port/)**: rebuilds FIFA Street (Xbox 360/PS3, 2012). FIFA Street recompiled for Windows, with online play and a launcher with friends, chat and rooms. Developed with ChatGPT, Codex and Claude Code, directed and tested by the author. _AI-assisted, Recompilation, ★ 556_
- **[NVForever](https://nv-forever.com)**: rebuilds Fallout: New Vegas engine (PC, 2010). A clean-room Rust reimplementation of the New Vegas engine in the spirit of OpenMW; it runs on your own game's data and contains no Bethesda or Gamebryo code. Many commits are co-written with Claude. _AI-assisted, Clean-room, ★ 468_
- **[Downpour Recomp](https://github.com/LittleBitUA/DownpourRecomp)**: rebuilds Silent Hill: Downpour (Xbox 360, 2012). A native Windows port by static recompilation, stable at v1.0, with 60 FPS, DualSense triggers and an installer that extracts your own ISO. Developed with Claude Code alongside hands-on reverse engineering. _AI-built, Recompilation, ★ 384_
- **[CPS-2 Recomp](https://github.com/tmcleroy/cps2recomp)**: rebuilds Capcom CPS-2 arcade games (1993 to 2003). Translates each game's program ahead of time into C++ and runs it on a purpose-built machine, not an emulator, on macOS, Linux, Windows and Android. The fighting games gain training mode, rollback netplay and widescreen. Most commits are co-written with Claude or Codex. _AI-built, Recompilation, ★ 375_
- **[Yu-Gi-Oh! Forbidden Memories Recompiled](https://github.com/krystalgamer/Yu-Gi-Oh-Forbidden-Memories-Recompiled)**: rebuilds Yu-Gi-Oh! Forbidden Memories (PS1, 1999). Rebuilt from its decompiled source as a native game for Windows and Linux, with a macOS source build. Most commits are co-written with Claude. _AI-built, Decompilation, ★ 371_
- **[God of War: Ascension Recomp](https://github.com/bc160201983/GoW-Ascension-Recomp)**: rebuilds God of War: Ascension (PS3, 2013). A static recompilation of the PS3 game to native Windows, with single player and community online multiplayer. Some commits are co-written with Claude. _AI-assisted, Recompilation, ★ 344_
- **[King Kong Recompiled](https://kong.tekrantgaming.com/)**: rebuilds Peter Jackson's King Kong (Xbox 360, 2005). A native PC port by static recompilation. Its AI disclosure says it was made almost entirely with Claude Code. _AI-built, Recompilation, ★ 328_
- **[Demon's Souls Recomp](https://github.com/timboat/demons-souls-recomp)**: rebuilds Demon's Souls (PS3, 2009). Recompiles the game's PPU and SPU code to C and C++ with ps3recomp and runs it natively with Direct3D 12, Vulkan or Metal. Nearly every commit is co-written with Claude. _AI-built, Recompilation, ★ 325_
- **[OpenRAC](https://openrac.dev/)**: rebuilds Ratchet & Clank series (PS2, 2002 to 2005). A matching decompilation and PC port of the series. Ratchet & Clank and Going Commando are playable from your own disc; the later games are in progress. Some commits are co-written with Claude and Codex. _AI-assisted, Decompilation, ★ 311_
- **[Super Mario 64 DS decompilation](https://github.com/tangosdev/sm64ds-decomp)**: rebuilds Super Mario 64 DS (Nintendo DS, 2004). A from-scratch, byte-matching decompilation into C and C++, nearly complete, made with Claude, Codex and other models. _AI-built, Decompilation, ★ 295_
- **[Resident Evil Code: Veronica X recomp](https://github.com/kastieloficial/RE-Code-Veronica-PS3-HD-Recomp-PC)**: rebuilds Resident Evil Code: Veronica X HD (PS3, 2011). A native Windows port of the PS3 release made by static recompilation, with speedrun tools, saves anywhere and custom skins. Bring your own PSN copy. Most commits are co-written with an AI agent. _AI-built, Recompilation, ★ 261_
- **[Paleblood](https://github.com/Yharnam-Hunters/Paleblood)**: rebuilds Bloodborne (PS4, 2015). Rewrites the game's code as readable C++, one verified function at a time, with its own runtime. Not playable yet: it reaches the title screen and early scenes. Many commits are co-written with Codex. _AI-assisted, Decompilation, ★ 246_
- **[God of War Recomp](https://github.com/KIexster/god-of-war-recomp)**: rebuilds God of War (PS2, 2005). A native PC port that statically recompiles the game's MIPS code to C++ with PS2Recomp. Many commits are co-written with Claude. _AI-assisted, Recompilation, ★ 242_
- **[DPRecomp](https://github.com/LittleBitUA/DPRecomp)**: rebuilds Deadly Premonition (Xbox 360, 2010). A native Windows port by static recompilation with a DirectX 12 renderer, 60 FPS, mouse look and FSR 3. Developed with Claude through Claude Code. _AI-built, Recompilation, ★ 205_
- **[Snowboard Kids 2 decompilation](https://github.com/cdlewis/snowboardkids2-decomp)**: rebuilds Snowboard Kids 2 (N64, 1999). Chris Lewis ran Claude in an unattended loop, one function at a time, and reached a 100% matching decompilation. His blog posts made the method famous. ([write-up](https://blog.chrislewis.au/using-coding-agents-to-decompile-nintendo-64-games/)) _AI-built, Decompilation, ★ 201_
- **[Halo 2 decompilation](https://github.com/kirklandsig/halo2-decompiled)**: rebuilds Halo 2 (Xbox, 2004). A community matching decompilation, rebuilt byte for byte, aimed at native PC, Linux and handheld ports. Contributors, the maintainer included, work in parallel lanes with Claude and Codex; about 89% of the game's code matches so far. _AI-built, Decompilation, ★ 198_
- **[DQ8 Recompiled](https://github.com/Sinan-Karakaya/DQ8-Recompiled)**: rebuilds Dragon Quest VIII (PS2, 2004). An experimental native PC and Mac port built with PS2Recomp, translating the game's MIPS code to C++ on your machine. Some commits are co-written with Claude. _AI-assisted, Recompilation, ★ 159_
- **[Earthworm Jim HD Recompiled](https://github.com/TekRantGaming/earthworm-jim-hd-recompiled)**: rebuilds Earthworm Jim HD (Xbox 360, 2010). A native Windows and Linux port of the XBLA game by static recompilation, with a controller-friendly launcher. Its AI disclosure says it was made almost entirely with Claude Code. _AI-built, Recompilation, ★ 153_
- **[Snap64 Recomp](https://github.com/JackandBeans/Snap64Recomp)**: rebuilds Pokémon Snap (N64, 1999). A native port for Windows, Linux, the Steam Deck, macOS and Android made with N64: Recompiled; it plays like the cartridge and every enhancement is opt-in. Made with Claude Code. _AI-built, Recompilation, ★ 151_
- **[mdk-sdl](https://github.com/nautilusbits/mdk-sdl)**: rebuilds MDK (PC, 1997). A port of Shiny's MDK to C++20 and SDL3 based on reverse engineering, with stereo 3D, a Cardboard VR viewer and gamepads; work in progress. Nearly every commit is co-written with Claude. _AI-built, Reimplementation, ★ 130_
- **[Dead Rising 2: Case Zero Recomp](https://github.com/wivi514/Dead_Rising_2_Case_Zero_Xenon_Recomp)**: rebuilds Dead Rising 2: Case Zero (Xbox 360, 2010). A native Windows and Linux port of the XBLA prologue by static recompilation, with Vulkan and online play through the XenonLive launcher. Nearly every commit is co-written with Claude. _AI-built, Recompilation, ★ 127_
- **[DX-Ball reconstruction](https://github.com/N0zoM1z0/dx-ball)**: rebuilds DX-Ball 1.07 (Windows, 1996). A coding agent driving REA reconstructs the game, checked against the original x86 with differential tests and a pinned MSVC toolchain. _AI-built, Reimplementation, ★ 124_
- **[Dead Rising 2: Case West Recomp](https://github.com/wivi514/Dead_Rising_2_Case_West_Xenon_Recomp)**: rebuilds Dead Rising 2: Case West (Xbox 360, 2010). The same treatment for the XBLA epilogue: native Windows and Linux, Vulkan, keyboard and controller. Most commits are co-written with Claude. _AI-built, Recompilation, ★ 122_
- **[Benilla-WotLK](https://github.com/Onixaz/benilla-wotlk)**: rebuilds World of Warcraft 3.3.5a client (PC, 2010). Grew out of benilla into a standalone Rust and Bevy client for Wrath of the Lich King 3.3.5a that connects to compatible servers. Nearly every commit is co-written with Claude. _AI-built, Reimplementation, ★ 113_
- **[NYC REEDux](https://github.com/roz1077/true-crime-new-york-city-recomp)**: rebuilds True Crime: New York City (Xbox, 2005). A native Windows and Linux port of the Xbox game, statically recompiled to C++ with Xbox XBE Recomp, adding widescreen, modern upscalers and save fixes. Many commits are co-written with an AI agent. _AI-assisted, Recompilation, ★ 109_
- **[Chinatown Wars Native](https://github.com/official-kryo-to/ctw-native)**: rebuilds Grand Theft Auto: Chinatown Wars (Android 4.4.243). GTA: Chinatown Wars as a native Windows and Linux game rebuilt in C++ with SDL2 and OpenGL, running from your own Android copy's files. Most commits are co-written with Claude. _AI-built, Reimplementation, ★ 106_
- **[Brave Fencer Musashi decompilation](https://github.com/Druthulu/BFM-decomp)**: rebuilds Brave Fencer Musashi (PlayStation, 1998). A matching decompilation whose rebuilt binaries are byte-identical to the originals. The repo documents how AI was used. ([write-up](https://github.com/Druthulu/BFM-decomp/blob/main/docs/story.md)) _AI-assisted, Decompilation, ★ 104_
- **[Wing Commander source reconstruction](https://github.com/neuromancer/wc1-re)**: rebuilds Wing Commander (PC, 1990). Recreates the source of Wing Commander as shipped in The Kilrathi Saga, rebuilding WC1.EXE byte for byte, plus an SDL2 port. Codex and Claude were used. _AI-built, Decompilation, ★ 93_
- **[Ultimate Mortal Kombat 3 iOS decompilation](https://github.com/MaryNCRT/Ultimate-Mortal-Kombat-3-iOS-Decompiled)**: rebuilds Ultimate Mortal Kombat 3 (iOS, 2011). All 2,572 game functions transcribed to C and checked against the original binary, with a native PC port adding widescreen, HD textures and multiplayer. Most commits are co-written with Claude. _AI-built, Decompilation, ★ 92_
- **[Gran Turismo 4 ReGPU](https://github.com/zer0ducksgiven/Gran-Turismo-4-ReGPU)**: rebuilds Gran Turismo 4 (PS2, 2004). A native Windows port built on the gt4-decomp matching decompilation, developed with Claude Code. Playable but in progress; bring your own copy. _AI-built, Port, ★ 80_
- **[OpenBattlefield2](https://github.com/Moxnatiy/OpenBattlefield2)**: rebuilds Refractor 2 engine, Battlefield 2 (PC, 2005). A clean-room C++20 reimplementation of DICE's Refractor 2 engine; it ships no content and reads your installed copy. Many commits are co-written with Claude. _AI-assisted, Clean-room, ★ 78_
- **[Vandal Hearts PC Port](https://github.com/HalmyLyseas/VandalHearts-PcPort)**: rebuilds Vandal Hearts (PS1, 1996). A native Windows and Linux port built on byte-exact matching decompilations; one executable runs the US, Asian and Japanese discs. Most commits are co-written with Claude. _AI-built, Decompilation, ★ 72_
- **[OpenSGolf](https://crspytopgn.github.io/opensgolf/)**: rebuilds Sid Meier's SimGolf (PC, 2002). An open engine that plays SimGolf, now with multiplayer, on Windows, macOS, Linux, Android and the web; it uses the original files if you have them or its own free art. Nearly every commit is co-written with Claude. _AI-built, Reimplementation, ★ 70_
- **[DRIG](https://github.com/PipeKnight/drig-race-driver)**: rebuilds Race Driver: GRID (PC, 2008). A Rust and Bevy engine that plays the 2008 racing game from your own Steam or GOG copy. The author studies the original in Ghidra and checks the new code against recorded driving and audio traces. Single races can be finished; v0.1.0 is experimental. _AI-built, Reimplementation, ★ 68_
- **[Ultima V engine](https://synthwave-pixel.github.io/ultima5/)**: rebuilds Ultima V: Warriors of Destiny (DOS, 1988). A new TypeScript engine for the browser, desktop, Steam Deck and Android that, like OpenMW, ships none of the game and plays your own copy. Most commits are co-written with Claude. _AI-built, Reimplementation, ★ 66_
- **[Snowboard Kids decompilation](https://github.com/cdlewis/snowboardkids-decomp)**: rebuilds Snowboard Kids (N64, 1998). The same approach applied to the first game, again reaching 100% matching code, with several AI models. _AI-built, Decompilation, ★ 60_
- **[Little Planet](https://github.com/carl0srmz/littleplanet)**: rebuilds Sonic CD (Mega-CD, 1993). A static recompilation of Sonic CD into a native PC program. _AI-assisted, Recompilation, ★ 57_
- **[OpenMCM2](https://crspytopgn.github.io/openmcm2/)**: rebuilds Motocross Madness 2 (PC, 2000). An engine written from scratch in Rust from a study of the original, native on macOS, Windows and Linux; built with Claude Code and tested ride by ride against the game. _AI-built, Reimplementation, ★ 56_
- **[TA Reborn](https://ta-reborn.com/)**: rebuilds Total Annihilation (PC, 1997). A clean-room Rust reimplementation of the RTS engine that plays your own GOG or Steam copy with ray tracing, 20,000-unit battles, lockstep multiplayer and a mod launcher. Most commits are co-written with Claude. _AI-built, Clean-room, ★ 53_
- **[Wing Commander II source reconstruction](https://github.com/neuromancer/wc2-re)**: rebuilds Wing Commander II (PC, 1991). The same for Wing Commander II: a byte-for-byte rebuild of WC2.EXE and an SDL2 port. Codex and Claude were used. _AI-built, Decompilation, ★ 52_
- **[X-Men 2: Clone Wars PC](https://github.com/crabsmack/xmen2-pc)**: rebuilds X-Men 2: Clone Wars (Genesis, 1995). A native PC game built from a complete decompilation, with widescreen, high frame rates and up to four players locally or online with rollback. The README says Claude Code wrote almost all of it in nine days. _AI-built, Decompilation, ★ 49_
- **[Breath of Fire III PC Port](https://github.com/kerokline/BreathOfFire3PCPort)**: rebuilds Breath of Fire III (PC, 2001). Replaces the buggy 2001 Chinese PC port's executable with a decompiled one that carries no Capcom code, and installs from the PC, PlayStation or PSP release. The author, a database developer, says the project relies heavily on AI for its code. _AI-built, Decompilation, ★ 45_
- **[Railroad Tycoon II reimplementation](https://github.com/pedryvo/rrt2-decomp)**: rebuilds Railroad Tycoon II (PC, 1998). Reverse engineering and a modern Rust reimplementation with the same isometric gameplay at 1080p, 4K and ultrawide; the work is split between specialised AI agents. _AI-built, Reimplementation, ★ 35_
- **[Klonoa: Empire of Dreams decompilation](https://github.com/macabeus/kl-eod-decomp)**: rebuilds Klonoa: Empire of Dreams (GBA, 2001). A matching decompilation in progress since March 2026, with Claude Code credited in its commits. _AI-assisted, Decompilation, ★ 17_
- **[PipeKnight's PS2 racing recompilations](https://github.com/PipeKnight?tab=repositories&q=recomp)**: rebuilds TOCA Race Driver 2 and 3, WRC: Rally Evolved, Sega Rally 2006, R: Racing Evolution and four Tokyo Xtreme Racer games (PS2). Nine game-specific launchers that use ps2-native-recomp to build a native Windows runner from your own disc, with Linux and macOS packages. Also by DRIG's author, who directs the work and uses coding agents to implement and test it. _AI-assisted, Recompilation, ★ 14_
- **[OpenAllies](https://playopenallies.com/openallies)**: rebuilds Axis & Allies (PC, 2004). This Rust reimplementation uses Bevy to run campaigns, LAN battles and a scenario editor. It loads maps, models and audio from your own copy of the game with Expanded 16.1 installed. _AI-assisted, Reimplementation, ★ 7_
- **[HardDaysEngine](https://github.com/krj29b/HardDaysEngine)**: rebuilds Moonstone: A Hard Days Knight (Amiga, 1991). A Python engine that decodes the game's scripts, graphics and sound from your own Amiga disk images at runtime, and runs a deterministic 50 Hz simulation with exact 68000 arithmetic. The author describes it as a clean-room reimplementation. _AI-built, Clean-room, ★ 3_

### Game engine reimplementations

Long-running community engines that play classic games on modern systems. Most load the data files from a copy you own.

- **[OpenRA](https://www.openra.net)**: rebuilds Command & Conquer, Red Alert and Dune 2000. A modern engine for early Westwood strategy games, with online play. _Reimplementation, ★ 18k_
- **[OpenRCT2](https://openrct2.io)**: rebuilds RollerCoaster Tycoon 2. A full reimplementation of the game with multiplayer, bigger maps and modern display support. Uses the data files from your copy. _Reimplementation, ★ 16.7k_
- **[openage](https://github.com/SFTtech/openage)**: rebuilds Age of Empires II. A free engine clone of Age of Empires and its successors. _Reimplementation, ★ 14.7k_
- **[DevilutionX](https://github.com/diasurgical/DevilutionX)**: rebuilds Diablo and Hellfire. Diablo for modern systems, built from reconstructed source code. Needs the data file from your copy. _Port, ★ 10.1k_
- **[OpenTTD](https://www.openttd.org)**: rebuilds Transport Tycoon Deluxe. Started as a reimplementation and grew into its own game. It runs on free replacement graphics and sound, so you don't need the original. _Reimplementation, ★ 8.6k_
- **[OpenMW](https://openmw.org)**: rebuilds The Elder Scrolls III: Morrowind. A new open-world RPG engine that plays Morrowind from your own data files. _Reimplementation, ★ 6.9k_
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
- **[Falltergeist](https://github.com/falltergeist/falltergeist)**: rebuilds Fallout 2. A cross-platform Fallout 2 engine in C++. Development has been quiet since 2023. _Reimplementation, ★ 885_
- **[Exult](https://exult.info)**: rebuilds Ultima VII. Recreates Ultima VII and its expansion for modern systems from the original data files. _Reimplementation, ★ 719_
- **[Open Fodder](https://github.com/OpenFodder/openfodder)**: rebuilds Cannon Fodder. An open-source engine for Cannon Fodder that also runs the free demo data. _Reimplementation, ★ 636_

### Decompilations and recompilations

Human-led projects that turned console games back into buildable source code or native PC programs. They ship no game assets.

- **[Super Mario 64 decompilation](https://github.com/n64decomp/sm64)**: rebuilds Super Mario 64 (N64, 1996). The landmark matching decompilation that started the modern decomp scene and led to PC ports. _Decompilation, ★ 9k_
- **[Zelda64Recomp](https://github.com/Zelda64Recomp/Zelda64Recomp)**: rebuilds The Legend of Zelda: Majora's Mask (N64, 2000). A static recompilation into a native PC program, with high frame rates and widescreen support. _Recompilation, ★ 7.8k_
- **[Ship of Harkinian](https://github.com/HarbourMasters/Shipwright)**: rebuilds The Legend of Zelda: Ocarina of Time (N64, 1998). A PC port built on the Ocarina of Time decompilation. It reads the assets from your own ROM. _Port, ★ 6.3k_
- **[Ocarina of Time decompilation](https://github.com/zeldaret/oot)**: rebuilds The Legend of Zelda: Ocarina of Time (N64, 1998). A matching decompilation by the zeldaret team. _Decompilation, ★ 5.8k_
- **[2 Ship 2 Harkinian](https://github.com/2ship2harkinian/2ship2harkinian)**: rebuilds The Legend of Zelda: Majora's Mask (N64, 2000). A PC port of Majora's Mask built on its decompilation. _Port, ★ 2.6k_
- **[Perfect Dark PC port](https://github.com/perfect-dark-pc-port/perfect_dark)**: rebuilds Perfect Dark (N64, 2000). A port of the Perfect Dark decompilation to modern platforms. _Port, ★ 2.1k_
- **[DriveClub Recomp](https://github.com/OverkillLabs3/driveclub-recomp)**: rebuilds DriveClub (PS4, 2014). DriveClub 1.28 running natively on Windows, Linux and macOS, with a launcher, benchmark mode and planned modding plugins. _Recompilation, ★ 1.2k_
- **[ps2-native-recomp](https://github.com/exoteric33/ps2-native-recomp)**: rebuilds PlayStation 2 games. Turns a PS2 disc image into a native PC program by static recompilation, building on ps2-web-recomp; dozens of games have been tested and God of War II played through. Bring your own disc. _Recompilation, ★ 305_
- **[Lain decompilation](https://github.com/virtualonno/lain)**: rebuilds Serial Experiments Lain (PS1, 1998). A 100% matching decompilation in C and MIPS assembly; both discs' executable is rebuilt byte for byte from one source tree. _Decompilation, ★ 204_
- **[SSX 3, decompiled](https://github.com/andersfischernielsen/ssx3-decomp)**: rebuilds SSX 3 (PS2, 2003). Statically recompiles the game to Rust, then replaces it function by function with hand-ported Rust; rendering, sound and input are native. Fully playable. Ships an AGENTS.md for coding agents. _AI-assisted, Recompilation, ★ 74_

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

- **[REA](https://github.com/morluto/rea)**: rebuilds Reverse engineering for AI agents. Gives a coding agent tools to study apps and binaries, including APKs, native code, .NET, Electron and web pages. Every finding cites its evidence. The DX-Ball reconstruction above uses it. _Tool, ★ 506k_
- **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)**: rebuilds Disassembler and decompiler. The NSA's free reverse-engineering suite, with disassembly, pseudocode and scripting. _Tool, ★ 104k_
- **[jadx](https://github.com/skylot/jadx)**: rebuilds Android app decompiler. Decompiles DEX and APK files to readable Java. _Tool, ★ 52.4k_
- **[IDA Pro MCP](https://github.com/mrexodia/ida-pro-mcp)**: rebuilds IDA Pro, for AI agents. Connects IDA Pro to language models over MCP. _Tool, ★ 13.8k_
- **[GhidraMCP](https://github.com/LaurieWired/GhidraMCP)**: rebuilds Ghidra, for AI agents. An MCP server that lets an AI model drive Ghidra. _Tool, ★ 12.4k_
- **[N64Recomp](https://github.com/N64Recomp/N64Recomp)**: rebuilds N64 static recompiler. Turns N64 game code into C that compiles to a native program. Zelda64Recomp is built with it. _Tool, ★ 8.5k_
- **[S2Arm](https://s2arm.com)**: rebuilds Switch games on iPhone, iPad, Mac and Android. Rewrites Switch game code to native ARM64 and sends graphics straight to Metal or Vulkan, in one app for your whole library. Bring your own games and keys. Many commits are co-written with Claude. _AI-assisted, Tool, ★ 5.2k_
- **[Kuna](https://kuna.noelo.org)**: rebuilds Agent-first decompiler. A Rust decompiler ported from Ghidra's and built to be driven and improved by coding agents. Ships a skill for Claude Code, Codex and OpenCode, and can serve as Ghidra's decompiler backend. Its commits are co-written with Claude. _AI-built, Tool, ★ 1.3k_
- **[GhidrAssist](https://github.com/symgraph/GhidrAssist)**: rebuilds LLM help inside Ghidra. A Ghidra extension that explains functions and suggests names with an LLM. _Tool, ★ 792_
- **[m2c](https://github.com/matt-kempster/m2c)**: rebuilds Assembly to C. A decompiler that turns MIPS, PowerPC, ARM and SuperH assembly into a first draft of C. _Tool, ★ 687_
- **[decomp.me](https://decomp.me)**: rebuilds Shared matching decompilation. Paste a function and work with others in the browser until the compiled output matches the original. _Tool, ★ 671_
- **[objdiff](https://github.com/encounter/objdiff)**: rebuilds Object file diffing. A local tool that diffs your compiled code against the original, used by most decompilation projects. _Tool, ★ 635_
- **[decomp.wtf](https://github.com/i12bp8/decomp.wtf)**: rebuilds Agent-driven matching decompilation. A command-line tool that lets Claude Code and similar agents decompile GameCube and Wii games you own, function by function. Its author archived it in October 2026. _Tool, ★ 560_
- **[splat](https://github.com/ethteck/splat)**: rebuilds Binary splitter. Splits a ROM into code and asset files to start a decompilation. _Tool, ★ 392_
- **[decompdecomp](https://decomp.ndelic.com/)**: rebuilds AI game decompilation app. A desktop app where coding agents decompile games you own into C or C++; a function counts only when the original compiler rebuilds it byte for byte. Works with Claude Code, Codex, Cursor and others. _AI-assisted, Tool, ★ 294_
- **[decomp-permuter](https://github.com/simonlindholm/decomp-permuter)**: rebuilds Match finder. Randomly rewrites C code to find a version that compiles to the original bytes. _Tool, ★ 252_
- **[PortPipeline](https://github.com/GeneralAtrox/PortPipeline)**: rebuilds Agent-guided console porting pipeline. Translates Dreamcast, Saturn, GameCube, Xbox and Xbox 360 machine code into readable C one function at a time, with an emulator-backed judge proving equivalent behaviour, then builds native Windows ports. _AI-assisted, Tool, ★ 64_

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
- [Awesome Reverse Engineered (alexgaoth)](https://github.com/alexgaoth/awesome-reverse-engineered) by alexgaoth. 17,000+ open-source tools built by reverse engineering closed apps, APIs and devices.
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
