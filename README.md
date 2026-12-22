# Walsroder Zeitung E-Paper → Nextcloud

Lädt die tägliche PDF-Ausgabe der Walsroder Zeitung hinter der Paywall
(Login über Frisbii Media, früher plenigo; mit deinem legitimen Abo-Zugang)
und legt sie per WebDAV in deiner Nextcloud ab.

## Wie der Login funktioniert

`mein.wz-net.de/login` bettet ein Login-Formular in einem iframe ein. Der
Anbieter heisst inzwischen **Frisbii Media** (`sso-v3.frisbii-media.com`,
früher **plenigo**, `checkout.plenigo.com`); das Script unterstützt beide
Varianten. Nach erfolgreicher Anmeldung
setzt `mein.wz-net.de` Session-Cookies für die Domain `wz-net.de`, mit denen
dann `www.wz-net.de/.../epaper/...pdf` abrufbar ist.

Weil das Formular pro Aufruf frische CSRF-/Flow-Tokens hat und der Erfolg über
ein JavaScript-Event läuft, nutzt das Script einen **headless Chromium
(Playwright)**. Die Session wird in `state.json` gecacht – danach wird nur noch
bei abgelaufener Session neu eingeloggt.

## E-Paper-URL

Die "Gesamtausgabe" liegt unter:

```
https://www.wz-net.de/sites/default/files/content/epaper/<JJJJ>/<JJJJMMTT>_wz.pdf
```

Gelegentlich heisst die Datei `<JJJJMMTT>_wz_0.pdf`; liefert der Originalname
HTTP 404, versucht das Script diese Variante. Abgelegt wird immer unter
`<JJJJMMTT>_wz.pdf` (lokal wie in der Nextcloud; anpassbar über
`SAVE_NAME_TMPL` in `download_wz.py`).
Sonntags gibt es keine Ausgabe (HTTP 404) – das Script überspringt den Tag.

## Installation (Ubuntu-Server)

Geprüft für Ubuntu Server 22.04 / 24.04.

```bash
# 1. Systempakete (auf Ubuntu Server nicht vorinstalliert)
sudo apt update
sudo apt install -y git python3-venv python3-pip

# 2. Code holen. Das Repo ist privat -> Git fragt nach Benutzername + Personal
#    Access Token. Alternativ das Verzeichnis per scp/rsync hochladen.
sudo git clone https://github.com/sascha224/wz-epaper.git /opt/wz-epaper

# 3. Dienst-Benutzer anlegen und Verzeichnis uebergeben
sudo useradd --system --home-dir /opt/wz-epaper --shell /usr/sbin/nologin wz
sudo chown -R wz:wz /opt/wz-epaper
cd /opt/wz-epaper

# 4. venv + Python-Abhaengigkeiten (als wz)
sudo -u wz python3 -m venv .venv
sudo -u wz .venv/bin/pip install --upgrade pip
sudo -u wz .venv/bin/pip install -r requirements.txt

# 5. Chromium fuer Playwright: System-Libs als root, Browser als wz
sudo .venv/bin/playwright install-deps chromium
sudo -u wz .venv/bin/playwright install chromium
```

> Läuft ohnehin alles als root, gehen Schritt 4/5 kürzer mit
> `.venv/bin/playwright install --with-deps chromium` (zieht die System-Libs
> per apt gleich mit). `--with-deps` braucht zwingend root.

## Aktualisieren auf dem Server

Voraussetzungen wie bei der Installation: Das Repo liegt unter `/opt/wz-epaper`
und gehört dem System-User `wz` (ohne Login-Shell), das virtualenv liegt unter
`/opt/wz-epaper/.venv`. Alle Befehle auf dem Server mit `sudo` ausführen.

**1. Neueste Version holen.** Das verwirft lokale Änderungen an
`download_wz.py`, z. B. Hotfixes, die inzwischen im Repo sind:

```bash
sudo -u wz git -C /opt/wz-epaper checkout -- download_wz.py
sudo -u wz git -C /opt/wz-epaper pull
sudo -u wz git -C /opt/wz-epaper log -1 --oneline
```

**2. Nur falls sich `requirements.txt` geändert hat:** Abhängigkeiten
aktualisieren.

```bash
cd /opt/wz-epaper && sudo -u wz -H .venv/bin/pip install -q -r requirements.txt
```

Wurde dabei Playwright aktualisiert, auch den Browser nachziehen:

```bash
sudo /opt/wz-epaper/.venv/bin/playwright install-deps chromium
sudo -u wz -H /opt/wz-epaper/.venv/bin/playwright install chromium
```

**3. Testen** (nur Download, ohne Upload):

```bash
cd /opt/wz-epaper && sudo -u wz -H .venv/bin/python download_wz.py --no-upload -v 2>&1 | tail -20
```

Erwartet: „Login ok", danach „HTTP 200 (application/pdf …)" und „PDF geladen".
Mit Upload: denselben Befehl ohne `--no-upload`.

> `git` muss als User `wz` laufen (`sudo -u wz`), weil das Verzeichnis `wz`
> gehört. Als anderer User meldet git „Not a git repository".
>
> Der Cronjob (`crontab -u wz -l`) muss nach einem Update normalerweise nicht
> angepasst werden. Ausnahme: Wer den Uptime-Kuma-Push-Monitor neu nutzt,
> stellt ihn auf täglich um (`* * *` statt `* * 1-6`, siehe `crontab.example`).

## Konfiguration

```bash
sudo -u wz cp .env.example .env
sudo -u wz chmod 600 .env
sudo -u wz nano .env
```

Pflichtfelder: `WZ_USERNAME`, `WZ_PASSWORD`, `NC_WEBDAV_URL`, `NC_USERNAME`, `NC_PASSWORD`.

- **`NC_WEBDAV_URL`**: `https://<deine-cloud>/remote.php/dav/files/<NC_USERNAME>`
- **`NC_PASSWORD`**: in Nextcloud unter *Einstellungen → Sicherheit →
  „App-Passwort erstellen"* erzeugen (nicht dein Hauptpasswort).
- **`NC_TARGET_DIR`**: Zielordner in der Nextcloud, Default `WZ`. Platzhalter
  `{year}` und `{month}` möglich, z. B. `WZ/{year}` – Ordner werden
  automatisch angelegt.
- **`WZ_PUSH_URL`** (optional): Push-URL eines Uptime-Kuma-Monitors, siehe
  [Überwachung (Uptime Kuma)](#überwachung-uptime-kuma).

## Test

```bash
# Headless-Testlauf für heute, ohne Upload:
sudo -u wz .venv/bin/python download_wz.py --no-upload -v

# Bestimmtes Datum:
sudo -u wz .venv/bin/python download_wz.py --date 2026-09-08 --no-upload -v

# Voller Lauf inkl. Nextcloud:
sudo -u wz .venv/bin/python download_wz.py -v
```

Mit `--no-upload` (oder `--no-push`) meldet das Script nichts an Uptime Kuma,
damit manuelle Tests den Monitor nicht beeinflussen.

Beim ersten Lauf wird `state.json` angelegt. Danach sollten Folgeläufe ohne
erneuten Login durchlaufen. (`--headful` nur mit grafischer Umgebung, siehe
unten.)

## Automatisieren (cron)

```bash
sudo crontab -u wz -e
# Inhalt aus crontab.example übernehmen
```

`crontab.example` startet täglich um 06:00 (sonntags beendet sich das Script
sofort, siehe [Überwachung](#überwachung-uptime-kuma)), hängt die Ausgabe an
`/opt/wz-epaper/wz-epaper.log` an (Pfad anpassbar) und schickt bei Fehler-Exit
eine Mail (`MAILTO` setzen; braucht einen MTA wie `postfix` oder `msmtp`). Das
Script wiederholt selbst (`WZ_RETRIES`), falls die Ausgabe morgens noch nicht
online ist. Der cron-Dienst läuft auf Ubuntu per Default (`systemctl status cron`).

### Zeitzone

cron nutzt die **Systemzeitzone**. Viele Server (Cloud/VPS) stehen auf **UTC** –
dann feuert `0 6` um 06:00 UTC, nicht lokal. Prüfen und umstellen:

```bash
timedatectl                                  # aktuelle Zone
sudo timedatectl set-timezone Europe/Berlin
sudo systemctl restart cron                  # cron liest die Zone beim Start neu
```

Alternativ nur für diesen Job, System bleibt auf UTC – in die crontab **über**
die Job-Zeile:

```
CRON_TZ=Europe/Berlin
```

## Überwachung (Uptime Kuma)

Optional meldet das Script jedes Ergebnis an einen **Push-Monitor** in Uptime
Kuma (`WZ_PUSH_URL` in `.env`):

- Erfolg → `status=up`, Nachricht = Dateiname
- Sonntag → `status=up` („Sonntag – keine Ausgabe")
- Exit 1–6 → `status=down`, Nachricht mit Exit-Code und Grund

Empfohlene Monitor-Einstellungen: Typ *Push*, Heartbeat-Intervall **93600 s
(26 h)**, Wiederholungen **0**, Upside Down Mode **aus**. 26 h, weil der
Erfolg je nach Retries zwischen ca. 06:01 und 07:10 kommt. Dafür muss cron
**täglich** laufen (auch sonntags), sonst entsteht zwischen Samstag und Montag
eine 48-h-Lücke.

Die Push-URL muss vom Server aus erreichbar sein. Prüfen:

```bash
curl -s "<Push-URL ohne ?...>?status=up&msg=Test&ping="   # erwartet: {"ok":true}
```

Ein Fehler beim Melden ändert den Exit-Code nicht; die URL (enthält ein Token)
wird nicht geloggt.

## Verhalten / Details

- **Sonntag** wird übersprungen (keine Ausgabe). Mit `--sunday` erzwingbar.
- Liefert `<JJJJMMTT>_wz.pdf` HTTP 404, wird `<JJJJMMTT>_wz_0.pdf` versucht.
- Ist die PDF morgens noch nicht online (HTTP 404), wartet das Script
  `WZ_RETRY_WAIT` Sekunden und versucht es bis zu `WZ_RETRIES`-mal erneut.
- Heruntergeladene Bytes werden auf die PDF-Signatur `%PDF-` geprüft; kommt
  stattdessen HTML zurück (Paywall/Session abgelaufen), wird einmal neu
  eingeloggt.
- Existiert die lokale Datei schon (`WZ_LOCAL_DIR` gesetzt), wird der Download
  übersprungen – außer mit `--force`.
- Exit-Codes siehe Kopf von `download_wz.py` (cron meldet Fehler-Exit per Mail).

## Wenn der Login bricht

Ändert der Login-Anbieter (Frisbii Media, früher plenigo) das Formular, schlägt der Login mit Exit 3 fehl. Dann:

```bash
.venv/bin/python download_wz.py --headful -v
```

und im sichtbaren Browser prüfen, welche Feld-IDs/Buttons sich geändert haben
(`_do_login()` in `download_wz.py` anpassen). Aktuelle Feld-IDs bei Frisbii
Media (`sso-v3.frisbii-media.com`): `#email`, `#password`, `#rememberMe1`,
Button „Anmelden". Die alten plenigo-IDs (`#login_form__username`,
`#login_form__password`, `#login_form_rememberMe`) sind als Fallback weiter
in den Selektoren enthalten.

`--headful` braucht eine grafische Umgebung. Auf einem Server ohne Desktop
entweder lokal auf dem Arbeitsrechner testen oder mit `xvfb` starten:

```bash
sudo apt install -y xvfb
sudo -u wz xvfb-run .venv/bin/python download_wz.py --headful -v
```

## Dateien

| Datei | Zweck |
|---|---|
| `download_wz.py` | Hauptscript |
| `.env` / `.env.example` | Zugangsdaten & Optionen |
| `requirements.txt` | Python-Abhängigkeiten |
| `state.json` | gecachte Browser-Session (wird angelegt) |
| `crontab.example` | cron-Eintrag zum Übernehmen |
