# dafeiyu-life skill

**A DeepSeek-powered QQ chatbot with long-term memory, persona, auto-detected Windows or Linux (Docker Compose) setup, and pluggable Cloud (Agensi MCP) or Local GPU image & voice.**

Open-source skill by le12377 — source repo: https://github.com/le12377/dafeiyu-life (built on zexuan604's tutorial [BV1ZSnU6REuC](https://www.bilibili.com/video/BV1ZSnU6REuC)).

## What it is

A complete, verified replication package for "Dafeiyu": an AstrBot + NapCat QQ bot that lived on a Windows PC for 12 days (2026-10-29 → 2026-11-11), with:

- **Brain:** DeepSeek (`deepseek-v4.1-flash`), backup providers included (nvidia runs on NVIDIA's free API)
- **Memory:** LivingMemory 2.8.2 + Ollama `bge-m3` embeddings — 79 long-term memories, dual-route retrieval, daily consolidation, archive-instead-of-delete
- **Voice:** Breeze-TTS-2 local TTS with a cloned voice — 329 voice messages
- **Hands:** local ComfyUI (MOSS-Image) — 54 selfies, ~70–80 s each
- **Persona:** a 3431-character system prompt that makes the bot talk like a person on QQ

## Who it is for

Developers who want their own QQ chatbot with a real personality and a memory that survives chat history being cleared — not a demo, a working setup with every step, pitfall, and config value recorded.

## How to use

1. Read `SKILL.md` — **Step 1 auto-detects Windows vs Linux** (native Windows Launcher vs Linux Docker Compose) and shows the **Option A (Cloud) vs Option B (Local GPU)** comparison table.
2. Follow the 12 steps in order (AstrBot → NapCat → DeepSeek → persona → LivingMemory → voice & image → plugins).
3. Copy configs from `config-templates/` and replace every `<...>` placeholder with your own values.
4. Run `python3 -B scripts/check_no_secrets.py <your-config-folder>` (use `python -B` on Windows; `-B` avoids `__pycache__` write errors in read-only sandboxes) before sharing any config.

## Requirements

- **Core (all users):** Windows 10/11 x64 PC OR Linux x64 server with Docker & Docker Compose v2 (~20 GB free disk), a spare QQ account + your own QQ number, a DeepSeek API key, and free ports (`6185`, `6199`, `11434`, plus `6099` on Linux Docker).
- **Extra for Option B (Local GPU image & voice):** +15.4 GB disk (35 GB total), 8 GB+ VRAM, and free ports `8137` + `8188`.

## Contents

```
dafeiyu-life/
├── SKILL.md                  # instructions (start here)
├── README.md                 # this file
├── references/
│   ├── architecture.md       # stack, versions, ports, data flow
│   ├── setup-guide.md        # Windows 10-chapter setup + pitfalls
│   ├── setup-guide-linux.md  # Linux Docker Compose setup + pitfalls
│   ├── memory-system.md      # how the memory works, with measured numbers
│   ├── image-generation.md   # ComfyUI + MOSS-Image chain, models, params
│   ├── voice-tts.md          # Breeze-TTS-2, voice cloning, known bugs + fixes
│   ├── persona.md            # full persona system prompt (replace <OWNER_QQ>)
│   ├── plugins.md            # all 20 plugins and what each does
│   └── workflows/
│       └── moss_t2i_api.json # the actual 9-node ComfyUI workflow (recovered)
├── config-templates/
│   ├── docker-compose.linux.yml # Linux Docker Compose (AstrBot + NapCat)
│   ├── livingmemory.json     # memory plugin config (incl. 2026-11-30 fixes)
│   ├── anima_master.json     # image plugin config
│   ├── mcp_server.agensi.example.json # AstrBot MCP bridge for Agensi cloud tools
│   ├── provider_sources.example.json
│   ├── runtime.example.json  # Windows ports, versions, paths (placeholders)
│   └── runtime.linux.example.json # Linux Docker ports, images, host_services
├── custom-plugins/           # 3 author-written fix plugins (by le12377)
│   ├── astrbot_plugin_tts_wav_fix/
│   ├── astrbot_plugin_local_media_uri/
│   └── astrbot_plugin_meme_marker_fix/
└── scripts/
    └── check_no_secrets.py   # scan a config folder for leaked secrets
```

Reference docs are in Chinese (they are condensed from the author's Chinese docs); config keys, ports, versions, and file names are language-independent, and `SKILL.md` states the key facts in English.

## What is NOT included

No API keys, no QQ accounts, no model weights, no chat logs, no memory databases. Everything in this package is redacted or placeholder text.
