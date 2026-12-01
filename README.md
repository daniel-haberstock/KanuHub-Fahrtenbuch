# KanuHub Fahrtenbuch

> Teil des [**KanuHub**](https://github.com/daniel-haberstock/KanuHub)-Ökosystems – Open-Source-Module für Kanu- und Wassersportvereine.

Web-basiertes Fahrtenbuch für Kanu-, Ruder- und Wassersportvereine.
Touch-/Kiosk-optimiert, ohne Cloud-Abhängigkeit, ohne Node/npm, läuft auf jedem Standard-LAMP-Webserver.

**Am schnellsten ausprobieren:** Das Repo [KanuHub](https://github.com/daniel-haberstock/KanuHub) enthält
Fahrtenbuch + Vereins-App mit einer fertigen Docker-Demo (100 Mitglieder, 100 Boote, 820 Fahrten) –
`docker compose up -d --build`, fertig.

---

## Screenshots

Alle Bilder stammen aus der Demo mit frei erfundenen Daten.

### Version 1 (classic) und Version 2 im Vergleich

Das Layout wird im Admin unter *Layout* umgeschaltet (`config/layout.php`: `classic` oder `v2`).

| Version 1 (classic) | Version 2 |
|---|---|
| ![Version 1](docs/screenshots/fahrtenbuch-v1-kiosk-uebersicht.png) | ![Version 2](docs/screenshots/fahrtenbuch-v2-kiosk-uebersicht.png) |

### Mitgliederbereich (`/statistik/`)

| Statistik | Errungenschaften | Rangliste |
|---|---|---|
| ![Statistik](docs/screenshots/mitgliederbereich-02-statistik.png) | ![Errungenschaften](docs/screenshots/mitgliederbereich-04-errungenschaften.png) | ![Rangliste](docs/screenshots/mitgliederbereich-05-rangliste.png) |

| Fahrten | Arbeitsdienst | Eigene Boote |
|---|---|---|
| ![Fahrten](docs/screenshots/mitgliederbereich-06-fahrten.png) | ![Arbeitsdienst](docs/screenshots/mitgliederbereich-07-arbeitsdienst.png) | ![Boote](docs/screenshots/mitgliederbereich-08-boote.png) |

### Wetter und Admin

| Wetter, Pegel & Sturmwarnung | Admin – Übersicht | Admin – Boote |
|---|---|---|
| ![Wetter](docs/screenshots/wetter-modal.png) | ![Admin](docs/screenshots/fahrtenbuch-admin-01-uebersicht.png) | ![Boote](docs/screenshots/fahrtenbuch-admin-02-boote.png) |

---

## Features

- **Kiosk-Hauptbildschirm** – Bootsliste · Aktionen · Live-Status (Layout *v2* oder *classic*)
- **Fahrt-Wizard**: Boot wählen → Crew → Start → Beenden (mit Distanz/Strecke)
- **Anschließen** an laufende Fahrten · **Reservieren** von Booten · **Schadensmeldungen**
- **Mitgliederbereich** mit Statistik, Rangliste, Errungenschaften (Badges), Fahrten, Arbeitsdienst, eigenen Booten
- **Wetter**: Vorhersage, Wind, Wassertemperatur, Pegel, Sturmwarnung
- **Admin** – Mitglieder, Boote, Strecken, Schäden, Wetter-Konfiguration, Layout
- **REST-API** für die [Vereins-App](https://github.com/daniel-haberstock/KanuHub-App) (Bearer-Token)
- **Kiosk-fähig** – Vollbild im Chromium auf dem Raspberry Pi ([KanuHub-Kiosk](https://github.com/daniel-haberstock/KanuHub-Kiosk), [install_client.md](install_client.md))
- Optional: GPS-Tracker ([KanuHub-Tracker](https://github.com/daniel-haberstock/KanuHub-Tracker)), REDAXO/YCom-Anbindung ([KanuHub-Fahrtenbuch-Redaxo-Plugins](https://github.com/daniel-haberstock/KanuHub-Fahrtenbuch-Redaxo-Plugins))

## Technik

- **Backend:** PHP 8.1+ (getestet mit 8.2), MySQL/MariaDB 10.4+
- **Frontend:** PHP-Templates + Vanilla JS + Bootstrap 5 (lokal, kein CDN, kein Build-Prozess)
- **Mail:** PHPMailer (mitgeliefert); ohne `SMTP_HOST` werden keine Mails verschickt
- **Login:** `AUTH_MODE=local` (Passwort aus `members.password`, Standard) oder `redaxo` (REDAXO-YCom)

## Installation (Webhosting)

1. Repo-Inhalt in den Webroot kopieren (z. B. `/var/www/fahrtenbuch`).
2. Datenbank anlegen und `database/schema_current.sql` einspielen (Gesamtschema inkl. Standardwerten).
3. Konfiguration über **Umgebungsvariablen** setzen – `config/config.php` liest alles per `getenv()`
   und enthält keine Zugangsdaten. Die vollständige Liste mit Erklärungen steht in der
   [`.env.example` des KanuHub-Repos](https://github.com/daniel-haberstock/KanuHub/blob/main/.env.example).
   Ohne Umgebungsvariablen (Shared Hosting) die Defaults in `config/config.php` anpassen –
   die Datei dann **nicht** mit Zugangsdaten committen.
4. Kiosk und Admin schützen: `AuthUserFile` in `.htaccess` und `admin/.htaccess` auf den Serverpfad setzen,
   `.htpasswd` anlegen (siehe `admin/README_HTPASSWD.md`).
5. `logs/`, `uploads/` und `data/` beschreibbar machen.

Wichtige Variablen:

| Variable | Bedeutung |
|----------|-----------|
| `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS` | Fahrtenbuch-Datenbank |
| `AUTH_MODE` | `local` oder `redaxo` |
| `FAHRTENBUCH_API_KEY` | Token für App und REDAXO-Plugin |
| `CLUB_NAME`, `CLUB_SHORT_NAME`, `CLUB_BOAT_PREFIX` | Vereinsname; Boote mit dem Präfix sind Vereinsboote |
| `SMTP_*`, `NOTIFY_MAIL_*` | Mailversand (leer = aus) |
| `SESSION_COOKIE_SECURE` | lokal ohne HTTPS `0`, produktiv weglassen |

## Verzeichnis-Struktur

```
fahrtenbuch/
├── index.php, fahrt.php        Kiosk (Frontend-Router)
├── layouts/v2/, includes/      Layout v2 bzw. classic, Helper, Modals, PHPMailer
├── statistik/                  Mitgliederbereich
├── admin/                      Admin-UI
├── api/                        REST-Endpunkte
├── assets/                     CSS, JS, Vendor, Badges
├── config/                     config.php (env-basiert), layout.php, badges.php
├── database/                   schema_current.sql + Migrationen
├── redaxo_plugin/              optionales REDAXO-Plugin
└── hardware/, tracking/        GPS-Tracker (Hardware + Firmware-Planung)
```

## Lizenz

AGPL-3.0 – siehe [LICENSE](LICENSE). Änderungen am Code müssen ebenfalls unter AGPL veröffentlicht werden,
**auch beim Hosten als Webdienst**.

## Mitmachen

Issues und Pull Requests willkommen. Bitte vor größeren Änderungen ein Issue zur Abstimmung eröffnen.
