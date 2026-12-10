<div align="center">

# 🔴 EVENTSARIA AI LIVE TV V2

**Autonome KI-Fernsehproduktion — 24/7 Live-Streaming, Content-Factory, SEO & Viral-Analytics**
*Ein System. Ein Server. Rund um die Uhr on air.*

[![CI](https://github.com/anyomousafg/eventsaria-ai-tv/actions/workflows/ci.yml/badge.svg)](https://github.com/anyomousafg/eventsaria-ai-tv/actions/workflows/ci.yml)
[![License: GPL v2](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-2.0.0-gold)](CHANGELOG.md)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](backend/)
[![Next.js](https://img.shields.io/badge/Next.js-14-black?logo=next.js)](frontend/)
[![WordPress](https://img.shields.io/badge/WordPress-Theme-21759B?logo=wordpress)](wordpress-theme/)

[🚀 Schnellstart](#-schnellstart) · [📺 Features](#-features) · [🧩 WordPress](#-wordpress-theme) · [🔌 API](#-api) · [🐳 Docker](#-docker) · [📖 Doku](#-dokumentation)

</div>

---

## 🌟 Was ist EventsARIA AI Live TV?

EventsARIA ist ein **vollautomatisches KI-TV-System**: Es generiert Sendungen per KI, spricht sie mit synthetischen Stimmen, rendert Videos mit Sender-Branding und streamt sie 24/7 zu YouTube — komplett autonom, mit Budget-Kontrolle, Viral-Optimierung und WordPress-Integration.

**Das Besondere:** Das System bootet **ohne einen einzigen externen API-Key** vollständig — lokale KI-Scripts, lokale TTS, lokale Whisper-Transkription. Externe APIs sind Erweiterungen, keine Pflicht.

---

## 🚀 Schnellstart

```bash
# 1. Repo klonen
git clone https://github.com/anyomousafg/eventsaria-ai-tv.git
cd eventsaria-ai-tv

# 2. Konfiguration (optional — läuft auch ohne Keys!)
cp .env.example .env
nano .env   # API-Keys eintragen, falls gewünscht

# 3. Ein-Befehl-Installation (Docker oder Python-Fallback)
./scripts/install.sh

# 4. Fertig ✅
#    Frontend-Dashboard: http://localhost:3000
#    API-Dokumentation:  http://localhost:8000/docs
#    Login: admin / eventsaria2026 (bitte ändern!)
```

> **Ohne Docker?** Kein Problem — `install.sh` erkennt das automatisch und startet den Python-Fallback-Modus.

---

## 📺 Features

### 🎬 Autonome Produktions-Pipeline
| Stufe | Technologie | Fallback |
|---|---|---|
| **Script-Generierung** | OpenAI → Kimi → Anthropic | Lokale Templates |
| **Text-to-Speech** | ElevenLabs → Azure | espeak / pico (lokal) |
| **Video-Rendering** | FFmpeg: Black/Gold-Branding, Subtitles | Fallback-Loop-Video |
| **24/7-Streaming** | FFmpeg-RTMP-Pipeline zu YouTube | Auto-Reconnect-Watchdog |
| **Transkription** | Whisper (lokal) | whisper.cpp CLI |

### 🎛️ Command Center (Next.js 14)
- 🔴 **Live-Steuerung** — Stream starten/stoppen mit einem Klick, Echtzeit-Status
- 🔑 **Key-Manager** — alle API-Keys maskiert speichern & per Knopfdruck **gegen echte APIs testen**
- 📅 **Sendeplan & Inhalte** — Workflow: `draft → ai_review → ready → approved → published → on_air`
- 📊 **Kostenkontrolle** — Warnung bei 80 %, harter Stopp bei 100 % des Monatsbudgets
- 🧠 **Viral Analytics** — Pattern-Erkennung, Gewinner/Verlierer-Analyse, Tagesplan

### 🧩 WordPress-Theme
| Shortcode | Funktion |
|---|---|
| `[eventsaria_live_tv]` | YouTube-Live-Player + Programm |
| `[eventsaria_schedule]` | Sendeplan-Grid |
| `[eventsaria_shorts]` | Shorts-Galerie (9:16) |
| `[eventsaria_dashboard]` | Komplettes Command-Center im Frontend |

**Eigenes REST-API** (`/wp-json/eventsaria/v1/proxy/…`) — WordPress steuert das Backend fern, Keys bleiben serverseitig.

### 🛡️ Enterprise-Sicherheit
JWT-Auth · bcrypt-Passwörter · Rollen (admin/editor) · Audit-Log · maskierte Keys · CORS-Whitelist · Rate-Limit-fähiger Nginx

---

## 🧱 Architektur

```
eventsaria-ai-tv/
├── backend/                  # FastAPI (17 Router, 11 Services, Unified Worker)
│   ├── app/routers/          # auth, streaming, ai_engine, cost_controller, …
│   ├── app/services/         # KI-Fallback-Kette, TTS, FFmpeg, Whisper, SEO …
│   └── tests/                # pytest-Suite (CI-geprüft)
├── frontend/                 # Next.js 14 — Command Center, Wizard, Login
├── wordpress-theme/          # installierbares Theme (Black/Gold/White)
├── scripts/                  # install·start·stop·update·backup·restore·healthcheck·build-wp-zip
├── config/                   # nginx · prometheus · grafana
├── database/                 # init.sql + Migrationen
├── assets/                   # generate_fallback.sh
└── docker-compose.yml        # Backend + Frontend + Redis + Nginx + Prometheus
```

---

## 🐳 Docker

```bash
docker compose up -d --build      # alle Services
./scripts/healthcheck.sh          # Status prüfen
./scripts/backup.sh               # Backup nach backups/
```

| Service | Port |
|---|---|
| Frontend (Next.js) | `3000` |
| Backend (FastAPI) | `8000` |
| API-Docs (Swagger) | `8000/docs` |
| Prometheus | `9090` |
| Nginx (Reverse Proxy) | `80` / `443` |

---

## 🔌 API

Vollständige interaktive Dokumentation nach dem Start unter **`/docs`** (Swagger UI) oder **`/redoc`**.

```bash
# Login
curl -X POST http://localhost:8000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"eventsaria2026"}'

# Stream starten
curl -X POST http://localhost:8000/api/streaming/start \
  -H "Authorization: Bearer $TOKEN"

# Health
curl http://localhost:8000/api/system/health
```

---

## 📦 WordPress-Theme bauen & installieren

```bash
./scripts/build-wp-zip.sh     # → dist/eventsaria-ai-tv-theme.zip
```

1. WordPress-Admin → **Design → Themes → Theme hochladen** → aktivieren
2. Seite „Live TV" anlegen → Template **Live TV**
3. Seite „Dashboard" anlegen → Template **EventsARIA Dashboard**
4. YouTube-Live-Link: *Design → Anpassen → EventsARIA Design*
5. Engine verbinden: *WP-Admin → EventsARIA TV → Engine-URL + Key*

---

## 🧪 Tests

```bash
cd backend && DATABASE_URL=sqlite:///./test.db pytest tests/ -v
```

Die CI-Workflows testen bei jedem Push automatisch: Backend (inkl. FFmpeg), Frontend-Build und Theme-ZIP ✅

---

## ⚙️ Konfiguration (.env)

| Variable | Standard | Beschreibung |
|---|---|---|
| `SECRET_KEY` | `change-me` | JWT-Secret — unbedingt ändern! |
| `ADMIN_PASSWORD` | `eventsaria2026` | Erstes Admin-Passwort |
| `AI_MONTHLY_BUDGET_EUR` | `100` | Kostenlimit mit Auto-Stopp |
| `DATABASE_URL` | `sqlite:///./eventsaria.db` | Zero-Config-Default |
| `YOUTUBE_STREAM_KEY` | — | Für YouTube-Live |
| `YOUTUBE_API_KEY` | — | Data API v3 |

Alle KI-/TTS-Keys sind **optional** — ohne sie läuft das System im lokalen Fallback-Modus.

---

## 🗺️ Roadmap

- [ ] Multi-Channel-Support (mehrere Sender gleichzeitig)
- [ ] TikTok/Instagram direkter Upload
- [ ] GPU-Rendering-Option (ComfyUI-Integration)
- [ ] WordPress-Plugin auf wp.org veröffentlichen

---

## 🤝 Mitwirken

Contributions sind willkommen! Bitte `CONTRIBUTING.md` lesen — CI muss grün sein.

## 📄 Lizenz

[GPL-2.0](LICENSE) © 2026 Omid Mangal / EventsARIA

## 🔒 Sicherheit

Sicherheitslücken bitte privat melden — siehe `SECURITY.md`.

---

<div align="center">

**⭐ Wenn Ihnen EventsARIA gefällt — gerne einen Star dalassen!**

Made with ❤️ for 24/7 autonomous television.

</div>
## Ziel
EventsARIA AI Live TV V2 ist released (siehe [README](README.md)). Dieses Issue sammelt die nächsten Meilensteine für v2.1.

## Meilensteine

### 1. Multi-Channel-Support
- [ ] Mehrere TV-Sender parallel (channels-Tabelle existiert bereits)
- [ ] Pro Kanal: eigenes Branding, eigener Sendeplan, eigener Stream-Key
- [ ] Kanal-Umschalter im Command Center

### 2. Social Multi-Platform-Upload
- [ ] TikTok Content Posting API Integration
- [ ] Instagram Reels Upload
- [ ] X / LinkedIn Auto-Posting aus `services/social_publisher.py`

### 3. GPU-Rendering (optional)
- [ ] ComfyUI-Integration für KI-generierte Visuals
- [ ] Env-Flag `GPU_RENDERING=true` in `.env.example`

### 4. WordPress
- [ ] Theme auf WordPress.org veröffentlichen
- [ ] Gutenberg-Blocks für alle 4 Shortcodes

## Akzeptanzkriterien
- [ ] CI bleibt grün (`./scripts/healthcheck.sh`)
- [ ] Backend-Tests erweitert
- [ ] README + CHANGELOG aktualisiert

## Referenzen
- Architektur: [README → Architektur](README.md)
- Services: `backend/app/services/`
[Roadmap] v2.1 — Multi-Channel, TikTok-Upload, GPU-Rendering
## Ziel
EventsARIA AI Live TV V2 ist released (siehe [README](README.md)). Dieses Issue sammelt die nächsten Meilensteine für v2.1.

## Meilensteine

### 1. Multi-Channel-Support
- [ ] Mehrere TV-Sender parallel (channels-Tabelle existiert bereits)
- [ ] Pro Kanal: eigenes Branding, eigener Sendeplan, eigener Stream-Key
- [ ] Kanal-Umschalter im Command Center

### 2. Social Multi-Platform-Upload
- [ ] TikTok Content Posting API Integration
- [ ] Instagram Reels Upload
- [ ] X / LinkedIn Auto-Posting aus `services/social_publisher.py`

### 3. GPU-Rendering (optional)
- [ ] ComfyUI-Integration für KI-generierte Visuals
- [ ] Env-Flag `GPU_RENDERING=true` in `.env.example`

### 4. WordPress
- [ ] Theme auf WordPress.org veröffentlichen
- [ ] Gutenberg-Blocks für alle 4 Shortcodes

## Akzeptanzkriterien
- [ ] CI bleibt grün (`./scripts/healthcheck.sh`)
- [ ] Backend-Tests erweitert
- [ ] README + CHANGELOG aktualisiert

## Referenzen
- Architektur: [README → Architektur](README.md)
- Services: `backend/app/services/`

