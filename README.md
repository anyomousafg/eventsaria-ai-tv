# eventsaria-ai-tv
24/7 AI-powered YouTube Live streaming system for EventsARIA - automated content generation, AI voices, video composition, and health monitoring
unzip eventsaria-ai-tv-github-repo.zip
cd eventsaria-ai-tv
./scripts/push-to-github.sh        # fragt GitHub-Login, pusht alles
# EventsARIA AI Live TV V2

Vollständiges autonomes KI-TV-System: FastAPI-Backend (14 Router, 11 Services), Next.js-Frontend,
WordPress-Theme mit Live-Dashboard, Docker-Compose, Prometheus/Nginx, Worker, Tests.

## Schnellstart
    cp .env.example .env && nano .env      # Keys eintragen (optional!)
    ./scripts/install.sh                    # Docker oder lokaler Python-Modus
    # Backend-Docs: http://localhost:8000/docs
    # Frontend:     http://localhost:3000  (Wizard → Dashboard)

## WordPress-Theme
    ./scripts/build-wp-zip.sh               # → dist/eventsaria-ai-tv-theme.zip
    # WP-Admin → Design → Themes → hochladen → aktivieren
    # Shortcodes: [eventsaria_live_tv] [eventsaria_schedule] [eventsaria_shorts] [eventsaria_dashboard]
    # Seiten anlegen: "Live TV" (Template: Live TV), "Dashboard" (Template: EventsARIA Dashboard)
    # Server: Design → Anpassen → YouTube-Live-Link; WP-Admin → EventsARIA TV → Engine-URL

## Fallback-Garantie
Ohne externe KI-/TTS-Keys bootet das System vollständig: lokale KI-Scripts, lokale TTS
(espeak/pico), FFmpeg-Fallback-Loop (assets/generate_fallback.sh), Whisper-lokal.

## Tests
    cd backend && DATABASE_URL=sqlite:///./test.db pytest tests/ -v
