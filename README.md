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
# Mitwirken bei EventsARIA AI Live TV

1. Fork → Feature-Branch (`git checkout -b feature/mein-feature`)
2. Backend-Tests bestehen lassen: `cd backend && pytest tests/ -v`
3. Theme-ZIP neu bauen bei Theme-Änderungen: `./scripts/build-wp-zip.sh`
4. Pull Request gegen `main` — CI muss grün sein.
# Changelog

## 2.0.0 (2026-12-10)
- FastAPI-Backend: 17 Router, 11 Services, Unified Worker, Watchdog
- Next.js-Frontend: Command Center, Wizard, Login, 4 Dashboard-Tabs
- WordPress-Theme: 4 Shortcodes, REST-Proxy, CPTs, Black/Gold/White-Design
- Scripts: install/start/stop/update/backup/restore/healthcheck/build-wp-zip
- Fallback-Garantie: läuft ohne externe API-Keys (lokale KI/TTS/Whisper)
# Sicherheit

- Secrets NIE committen — `.env` ist in `.gitignore`
- Sicherheitslücken bitte privat an den Repository-Inhaber melden
- Admin-Passwort nach erstem Login ändern (`.env`: ADMIN_PASSWORD)
#!/bin/bash
# Einmalig: Repo mit GitHub verbinden und pushen
set -e
cd "$(dirname "$0")/.."
[ -d .git ] || git init -b main
git add -A
git commit -m "EventsARIA AI Live TV v2.0.0 — komplettes autonomes KI-TV-System" || true
git remote remove origin 2>/dev/null || true
git remote add origin https://github.com/anyomousafg/eventsaria-ai-tv.git
git push -u origin main
echo "✓ Gepusht zu https://github.com/anyomousafg/eventsaria-ai-tv"
#!/bin/bash
cd "$(dirname "$0")/.."
TS=$(date +%Y%m%d_%H%M%S)
mkdir -p backups
tar czf backups/eventsaria_$TS.tar.gz .env media database backend/app frontend/src wordpress-theme 2>/dev/null
echo "✓ Backup: backups/eventsaria_$TS.tar.gz"
#!/bin/bash
# Baut dist/eventsaria-ai-tv-theme.zip sauber (ohne Meta-Dateien)
set -e
cd "$(dirname "$0")/.."
mkdir -p dist
rm -f dist/eventsaria-ai-tv-theme.zip
TMP=$(mktemp -d)
cp -r wordpress-theme/eventsaria-ai-tv "$TMP/"
find "$TMP" -name ".DS_Store" -delete
(cd "$TMP" && zip -qr "$OLDPWD/dist/eventsaria-ai-tv-theme.zip" eventsaria-ai-tv)
rm -rf "$TMP"
echo "✓ dist/eventsaria-ai-tv-theme.zip gebaut"
ls -lh dist/eventsaria-ai-tv-theme.zip
#!/bin/bash
OK=0
curl -sf http://localhost:8000/api/system/health >/dev/null && echo "✓ Backend" || { echo "✗ Backend DOWN"; OK=1; }
curl -sf http://localhost:3000 >/dev/null && echo "✓ Frontend" || echo "⚠ Frontend nicht erreichbar"
curl -sf http://localhost:9090/-/healthy >/dev/null 2>&1 && echo "✓ Prometheus" || true
exit $OK
#!/bin/bash
# EventsARIA V2 — One-Click-Installation
set -e
cd "$(dirname "$0")/.."
[ -f .env ] || { cp .env.example .env; echo "✓ .env angelegt — bitte Keys eintragen: nano .env"; }
mkdir -p media logs
if command -v docker >/dev/null 2>&1; then
  docker compose up -d --build
  echo "✓ Gestartet. Dashboard: http://localhost:3000 · API: http://localhost:8000/docs"
else
  echo "⚠ Docker nicht gefunden — lokaler Python-Modus:"
  cd backend && pip install -r requirements.txt && uvicorn app.main:app --host 0.0.0.0 --port 8000 &
  echo "✓ API: http://localhost:8000/docs"
fi
#!/bin/bash
cd "$(dirname "$0")/.."
[ -z "$1" ] && { echo "Nutze: ./restore.sh backups/ARCHIV.tar.gz"; exit 1; }
tar xzf "$1" && echo "✓ Wiederhergestellt aus $1" && ./scripts/start.sh
#!/bin/bash
cd "$(dirname "$0")/.."
if command -v docker >/dev/null 2>&1; then docker compose up -d; else (cd backend && nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > ../logs/backend.log 2>&1 &); fi
echo "✓ EventsARIA gestartet"
#!/bin/bash
cd "$(dirname "$0")/.."
command -v docker >/dev/null 2>&1 && docker compose down || pkill -f "uvicorn app.main" 2>/dev/null
echo "✓ EventsARIA gestoppt"
#!/bin/bash
cd "$(dirname "$0")/.."
git pull 2>/dev/null || true
docker compose build --no-cache && docker compose up -d
echo "✓ Aktualisiert"
