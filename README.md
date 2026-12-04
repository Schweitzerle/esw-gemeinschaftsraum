# Gemeinschaftsraum-Belegungsplan

Belegungsplan für den Gemeinschaftsraum unseres Studentenwohnheims in Regensburg.
Bewohner sehen auf einen Blick, wann der Raum frei ist, tragen sich selbst ein
(ohne Account) und können ihren Eintrag über einen geheimen Link ändern oder löschen.
Die ganze Seite liegt hinter einem gemeinsamen Haus-Passwort.

| Mobil (hell)                                  | Mobil (dunkel)                                            | Desktop                                           | Eintragen-Dialog                           |
| --------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------ |
| ![Übersicht mobil](docs/uebersicht-mobil.png) | ![Übersicht mobil dunkel](docs/uebersicht-mobil-dark.png) | ![Übersicht Desktop](docs/uebersicht-desktop.png) | ![Eintragen-Dialog](docs/dialog-mobil.png) |

**Stack:** SvelteKit (Svelte 5, TypeScript, `adapter-node`) · SQLite (`better-sqlite3` + Drizzle)
· ein einzelner Node-Prozess, keine externen Dienste.

---

## Für dein eigenes Wohnheim

Du willst das bei dir einsetzen? Gern — der Code steht unter der [MIT-Lizenz](LICENSE).
Am einfachsten über **„Use this template"** auf GitHub (eigenes Repo ohne unsere
Commit-Historie). Anpassen musst du nur wenig:

- **Farben:** `src/styles/tokens.css` — `--color-accent*` (hell + dunkel) auf eure
  Hausfarbe setzen. Kontraste prüft die E2E-Suite (axe), also danach `npx playwright test`.
- **Texte:** Seitenname in `src/routes/+layout.svelte` und `src/routes/login/+page.svelte`,
  Datenschutz-Text in `src/routes/datenschutz/+page.svelte` (wer hostet, wen man fragt),
  Ruhezeiten-Hinweis in `src/lib/components/BookingFormFields.svelte`.
- **Regeln:** max. Vorlauf/Dauer als Konstanten in `src/lib/validation/booking.ts`.
- **Betrieb:** eigenes `HAUS_PASSWORT`/`SESSION_SECRET` setzen — siehe
  [Betrieb](#betrieb-für-den-hoster) unten.

## Betrieb (für den Hoster)

### Voraussetzungen

- **Node.js 22+** (getestet mit 22 und 24) — oder Docker, siehe unten
- ~128–256 MB RAM, minimaler CPU-Bedarf; SQLite-Datei wächst im niedrigen MB-Bereich

### ENV-Variablen

Alle Variablen stehen mit Beispielwerten in [`.env.example`](.env.example):

| Variable         | Pflicht   | Bedeutung                                                                                  |
| ---------------- | --------- | ------------------------------------------------------------------------------------------ |
| `HAUS_PASSWORT`  | ja        | Gemeinsames Passwort für alle Bewohner (kommt in die WhatsApp-Gruppe)                      |
| `SESSION_SECRET` | ja        | Signiert das Login-Cookie, min. 32 Zeichen: `openssl rand -hex 32`                         |
| `DATABASE_PATH`  | ja        | Pfad zur SQLite-Datei, z. B. `data/gemeinschaftsraum.db` (Verzeichnis wird angelegt)       |
| `ORIGIN`         | ja (Prod) | Öffentliche URL, z. B. `https://raum.example.de` — nötig für den CSRF-Schutz der Formulare |
| `PORT`           | nein      | Default `3000`                                                                             |

Statt `ORIGIN` gehen auch `PROTOCOL_HEADER`+`HOST_HEADER` — nötig, wenn **eine** Instanz
unter **mehreren** Hostnamen erreichbar sein soll (siehe [Mehrere Hostnamen](#mehrere-hostnamen--stagingprod)).

Fehlt eine Pflicht-Variable, bricht der Start mit einer klaren Fehlermeldung ab.

### Bauen & Starten (ohne Docker)

```bash
npm ci
npm run build
HAUS_PASSWORT=… SESSION_SECRET=… DATABASE_PATH=data/gemeinschaftsraum.db ORIGIN=https://… node build
```

Migrationen laufen automatisch beim Start (Ordner `drizzle/` muss neben dem Prozess liegen).
Alte Einträge (Ende > 30 Tage her) werden beim Start und danach täglich automatisch gelöscht —
kein Cron nötig.

### Docker (Angebot, gern auch eigenes Packaging)

```bash
docker compose up -d --build   # nutzt compose.yml, Volume für /app/data
```

### Reverse Proxy & TLS

Die App erwartet, hinter einem Reverse Proxy mit **TLS** zu laufen (Caddy/nginx/Traefik).
Das Login-Cookie ist `Secure` — ohne HTTPS funktioniert der Login in Produktion nicht.
`ORIGIN` muss auf die öffentliche URL zeigen. HSTS bitte am Proxy setzen; alle übrigen
Security-Header (CSP, `X-Content-Type-Options`, …) setzt die App selbst.

### Mehrere Hostnamen / Staging+Prod

`ORIGIN` nimmt nur **einen** Wert — mehrere URLs (kommagetrennt o. ä.) gehen nicht.
Zwei Wege, je nach Ziel:

**A) Getrennte Instanzen (empfohlen für „erst testen, dann hochziehen").**
Jede Instanz ein eigener Prozess mit eigenem `ORIGIN`, eigenem `DATABASE_PATH` und eigenem
Port — dann sind auch die Daten getrennt und Tests auf Staging landen nicht im echten Plan:

```bash
# Staging
ORIGIN=https://gesw-test.example.de DATABASE_PATH=data/staging.db PORT=3001 node build
# Prod
ORIGIN=https://gesw.example.de      DATABASE_PATH=data/prod.db    PORT=3000 node build
```

**B) Eine Instanz unter mehreren Hostnamen.** Dann `ORIGIN` **weglassen** und die Herkunft
pro Request aus den Proxy-Headern ableiten lassen (adapter-node):

```bash
PROTOCOL_HEADER=x-forwarded-proto HOST_HEADER=x-forwarded-host node build
```

Der Proxy **muss** diese Header dann für jeden Hostnamen setzen, sonst schlägt der
CSRF-Schutz fehl (403 beim Absenden von Formularen):

```nginx
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Host  $host;
```

Caddy setzt beide per Default (`reverse_proxy` → `X-Forwarded-Proto`/`-Host`).

> **Wichtig:** `PROTOCOL_HEADER`/`HOST_HEADER` nur setzen, wenn die App **ausschließlich**
> über den eigenen Reverse Proxy erreichbar ist (Node-Port nicht öffentlich). Sonst könnte
> ein Client die Header selbst schicken und den CSRF-Schutz aushebeln.

Zu wissen: Login-Cookie und die lokal gemerkten „eigenen Einträge" hängen am Hostnamen —
pro Host also einmal neu anmelden, und Bearbeiten-Rechte für eigene Einträge gelten nur auf
dem Host, auf dem der Eintrag angelegt wurde (der geheime Bearbeiten-Link funktioniert
weiterhin überall).

### Healthcheck

`GET /healthz` → `{"status":"ok"}` (ohne Passwort erreichbar, prüft auch die DB).

### Backup & Notfall-Eingriffe

- **Backup = eine Datei kopieren:** die SQLite-Datei aus `DATABASE_PATH`
  (bei WAL-Modus am saubersten per `sqlite3 gemeinschaftsraum.db ".backup backup.db"`).
- Es gibt **kein Admin-Panel.** Falls mal ein Eintrag von Hand weg muss:
  `sqlite3 data/gemeinschaftsraum.db "DELETE FROM bookings WHERE id = …;"`

---

## Entwicklung

```bash
cp .env.example .env   # Werte anpassen
npm install
npm run dev            # http://localhost:5173
```

| Befehl                           | Zweck                                                       |
| -------------------------------- | ----------------------------------------------------------- |
| `npm run test:unit -- --run`     | Vitest (Überlappung, Validierung, Tokens, Session, Cleanup) |
| `npm run test:e2e`               | Playwright-Flows inkl. A11y-Checks (baut Prod-Build)        |
| `npm run lint` / `npm run check` | Prettier + ESLint / svelte-check                            |
| `npm run db:generate`            | Neue Drizzle-Migration nach Schema-Änderung                 |

CI (GitHub Actions) fährt lint → check → unit → build und die E2E-Suite bei jedem Push.

## Wie es funktioniert

- **Kein Account-System:** Beim Eintragen erzeugt der Server ein geheimes Token
  (32 Byte, in der DB nur als SHA-256-Hash). Dein **Gerät merkt sich dieses Token
  automatisch** (localStorage) – deine eigenen Einträge zeigen dir darum direkt
  „Bearbeiten"/„Löschen", ohne dass du dir etwas merken musst. Ein Link zum Bearbeiten
  von einem anderen Gerät wird zusätzlich angeboten (einklappbar). **Löschen** darf im
  Notfall jeder angemeldete Bewohner (mit Bestätigung), damit nie ein Eintrag hängen
  bleibt, den niemand mehr entfernen kann – **Bearbeiten** nur, wer das Token hat.
- **Überlappungen** verhindert der Server in einer Transaktion; die Meldung nennt den
  störenden Eintrag. Buchungen über Mitternacht sind ein Eintrag mit Ende am Folgetag.
- **Regeln:** max. 3 Monate im Voraus, max. 12 h pro Eintrag, nicht in der Vergangenheit.
- **Datensparsamkeit:** Einträge werden 30 Tage nach ihrem Ende automatisch gelöscht.
  Kein Tracking, keine externen CDNs/Fonts, ein einziges (Login-)Cookie. Details:
  `/datenschutz`.
- **Einmal anmelden, dann Ruhe:** Das Login-Cookie gilt 180 Tage und wird bei Nutzung
  automatisch verlängert (ab 30 Tagen Alter, `shouldRenewSession`) — wer die Seite
  regelmäßig öffnet, tippt das Haus-Passwort nie wieder. Das Cookie ist `httpOnly` und
  enthält nur Ablaufdatum + HMAC-Signatur, nie das Passwort selbst. Wird das
  `HAUS_PASSWORT` geändert, bleiben bestehende Anmeldungen gültig; erst ein neues
  `SESSION_SECRET` wirft alle Geräte raus.
- **Rate-Limits** (in-memory): Login 10 Versuche / 15 min pro IP, Schreibaktionen 30 / min.
- **Bedienung:** Startseite ist ein Monatskalender mit Tages-Panel. Ein Tipp auf einen
  freien (künftigen) Tag öffnet direkt den Eintragen-Dialog mit vorbefülltem Datum,
  Einträge öffnen sich als Detail-Dialog; ohne JavaScript fällt alles auf eigene Seiten
  zurück (Progressive Enhancement). Datum/Uhrzeit sind eigene deutsche Picker
  (30-min-Raster); die Endzeit ist optional – ohne sie gilt „offenes Ende" (4 h
  reserviert). Fehler wie Belegungskonflikte erscheinen als Toast.
- **Extras:** „Jetzt gerade"-Banner (läuft etwas? wann ist der Raum wieder frei?),
  Ruhezeiten-Hinweis im Formular und ein read-only **Kalender-Abo**
  (`/kalender.ics?token=…`, Link auf der Startseite — enthält nur Titel und Zeiten,
  keine Kontaktdaten). Hell- und Dunkel-Theme folgen dem System.

## Offene Punkte

- **Impressum:** Für eine private, nicht geschäftsmäßige Haus-Seite vermutlich nicht
  nötig (§ 5 DDG greift bei geschäftsmäßigen Diensten). Bewusst offen gelassen —
  falls die Seite mal öffentlich verlinkt wird, nochmal prüfen.
- `npm audit` meldet Findings ausschließlich in `drizzle-kit` (Dev-Tooling, esbuild-
  Dev-Server) — kein Runtime-Risiko, wird mit einem späteren drizzle-kit-Update verschwinden.

## Lizenz

[MIT](LICENSE)
