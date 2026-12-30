# Angelos Papamichail

Software engineer in Thessaloniki, Greece (MEng in Electrical & Computer Engineering, Aristotle University of Thessaloniki). I build full-stack and applied AI systems end to end—mostly in Python, Go, and TypeScript—starting from real operational problems for people without an engineering team.

## Flagship & production work

- **[Staseis](https://staseis.gr)** (30 Greek cities): live public-transport map, keyless Go GTFS-Realtime API (`0` MobilityData validator errors), and Flutter app ([Android](https://play.google.com/store/apps/details?id=gr.staseis.app) & [iOS](https://apps.apple.com/gr/app/staseis-live-transit/id6834789305)) covering Athens, Thessaloniki, and 28 `citybus.gr` cities. Split across [staseis-rt](https://github.com/angelospk/staseis-rt) (Go), [staseis-map](https://github.com/angelospk/staseis-map) (Svelte 5 + MapLibre), and [athens-transit-app](https://github.com/angelospk/athens-transit-app) (Flutter).
- **[UniTrip.gr](https://unitrip.gr)** ([project notes](https://angelospk.github.io/projects/unitrip/)): production youth-travel booking platform built from scratch (SvelteKit, TypeScript, PocketBase, Cloudflare) with multi-step group reservations, Viva card payments and webhooks, shareable post-payment booking links, QR/UTM campaign attribution, and a realtime admin panel.
- **[Atlas Prosvasis](https://atlas.haroldpoi.dev)** ([repo](https://github.com/angelospk/atlas-prosvasis)) & **[find_doctors_server](https://github.com/angelospk/find_doctors_server)**: prefecture-level coverage map of Greece's public online medical appointment catalogue (SvelteKit + Leaflet) and a concurrent Go aggregator that finds the earliest public appointment in one search.

## Open-source contributions

- **[OpenCouncil](https://opencouncil.gr)** (Google Summer of Code 2026): **20 merged PRs** across the Next.js/TypeScript/Prisma platform ([schemalabz/opencouncil](https://github.com/schemalabz/opencouncil)), built the Greek council-speech benchmark behind their transcription provider switch (**Gladia 0.2085 → Scribe v2 0.1377 WER, -34% WER**), published a fine-tuned Whisper LoRA model (**0.1795 WER** on [Hugging Face](https://huggingface.co/opencouncil/whisper-large-v3-el-council-lora), outperforming `whisper-large-v3` and `gpt-4o-transcribe`), and built its RunPod worker ([oc-asr-serverless](https://github.com/angelospk/oc-asr-serverless) · [project notes](https://angelospk.github.io/projects/greek-council-asr/)).
- **[Ταρίφας](https://tarifas.cab)** ([christosporios/tarifas](https://github.com/christosporios/tarifas)): 3D browser game about driving a cab on the real map of Athens; contributed map-caching and voice/audio UX improvements.

## Applied AI, voice & agent tooling

- **[Voice Appointment Finder (Aloud)](https://angelospk.github.io/posts/voice-appointment-finder/)**: Greek voice-to-action prototype over the public-health appointment catalogue (streaming Greek STT, typed LLM intent, deterministic Go/TS engine; 168 → 188 of 192 checks on a 64-utterance eval, 260 ms first-card streaming latency).
- **[Brain](https://angelospk.github.io/projects/brain/)**: local-first Markdown + LanceDB RAG over personal notes with local multilingual embeddings, chronology-aware retrieval, and Telegram human-in-the-loop approvals (15 phases, 1,062 offline tests).
- **[Codex Bridge](https://angelospk.github.io/projects/codex-bridge/)**: fail-closed SQLite job queue, worker, and policy layer for multi-agent coding delegation with explicit sandboxing, allowlisted flags, live quota gating, and git-baseline scope verification (1,000+ jobs executed, 4,800 lines of tests).
- **[DictationBar + soniox-core (+ Foni)](https://angelospk.github.io/projects/dictation-stack/)** ([soniox-core](https://github.com/angelospk/soniox-core)): daily-driver Greek/English live voice dictation with tunable LLM cleanup across macOS (Swift + Go WebSocket) and iOS (Flutter + Go gateway).

## Other selected work

- **[Interactive Laptop Tutorial](https://laptop.haroldpoi.dev)** ([repo](https://github.com/angelospk/interactive_laptop_turtorial)): interactive Windows, macOS, Android, and iPhone simulators with guided tours for teaching older adults everyday digital skills.
- **[RationVet](https://rationvetauth.vercel.app)** ([rationvetauth](https://github.com/angelospk/rationvetauth)): MEng thesis — livestock ration cost optimizer running GLPK linear programming client-side in WebAssembly.

## Stack I reach for

Python, Go, TypeScript, Svelte/SvelteKit, Flutter, PostgreSQL/SQLite, Docker, and Cloudflare Workers.

## Elsewhere

- Portfolio, CV & full project archive: [angelospk.github.io](https://angelospk.github.io/) ([CV](https://angelospk.github.io/cv/) · [all projects](https://angelospk.github.io/projects/))
- LinkedIn: [linkedin.com/in/angelos-papamichail](https://linkedin.com/in/angelos-papamichail)
