# IRL4YOU SRTLA-Docker-Container inklusive Restreamer

🇩🇪 Deutsch · [🇬🇧 English below](#english)

SRTLA-Docker-Container inklusive Restreamer für IRL-Streaming: nimmt gebündelte Mobilfunk-Übertragungen (SRTLA) und reines SRT an, gibt den Stream per SRT an OBS weiter und verteilt ihn auf Wunsch unverändert an mehrere Empfänger mit eigenen Zugängen. Zeigt Statistiken an (auch für NOALBS). Mit Benutzer- und Schlüsselverwaltung, Sicherungen und Schutz gegen Passwort-Raten, als Docker-Image.

Anleitung und Quelltext der geänderten Open-Source-Teile: https://github.com/IRL4YOU/srtla-receiver

Ausführliche Anleitung auf Deutsch: https://irl4you.de/srtla-server-docker.html

## Keine Portfreigaben zu Hause

Läuft der Empfänger auf einem Server im Rechenzentrum, müssen am eigenen Router keine Ports geöffnet werden: Sende-App und OBS verbinden sich selbst mit dem Server. Die Ports werden nur dort freigegeben. Das hilft besonders bei Anschlüssen ohne eigene öffentliche IPv4-Adresse (DS-Lite, CGNAT). In der Regel genügt ein kleiner, günstiger Mietserver mit öffentlicher IPv4-Adresse.

## Ein Stream, mehrere Empfänger (Restreamer)

Ab `1.1.0` kann ein eingehender Stream unverändert an mehrere Personen verteilt werden, ohne Umcodieren. Jede Person bekommt eigene Zugangsdaten und sieht nur die Adressen für OBS und für NOALBS (Bitrate). Das Weiterreichen eines einzelnen Links entfällt, der Zugang läuft über Benutzername und Passwort.

- Der Streamer legt in der Verwaltung bei seinem Konto unter **Restreamer-Empfänger** einen Empfänger an (Name, Streams zum Freigeben). Das Startpasswort wird einmal angezeigt. Beim ersten Anmelden muss der Empfänger ein eigenes Passwort wählen.
- Der Empfänger meldet sich unter derselben Adresse an (`/schluessel`) und sieht die OBS-Adresse, die NOALBS-Statistikadresse und den Namen des Streams, mit eigenen Schlüsseln.
- Der Administrator legt je Benutzer fest, wie viele Empfänger möglich sind (0 bis 50, Standard 0). Das geht auch für schon vorhandene Benutzer.
- Ein Empfänger lässt sich sperren (neue Verbindungen sofort) oder sperren und laufende Verbindungen trennen (der Sender wird dabei kurz getrennt, ein einzelner Zuschauer kann nicht getrennt werden).
- Fehlgeschlagene Anmeldungen und das Durchprobieren von Statistikschlüsseln fallen unter `fail2ban`. Anlegen und Löschen von Empfängern stehen im Sicherheitsprotokoll.
- Sinnvoll mit Domain (Server im Rechenzentrum), weil die Verwaltung dort von außen erreichbar ist. Zu Hause ohne Domain nur im eigenen Netz.

Ausführlich: https://github.com/IRL4YOU/srtla-receiver/blob/main/RESTREAMER.md

Mehrlast gemessen (Heim-VM und Raspberry Pi 3 B+, per Kabel, NOALBS-Abfrage jede Sekunde): je Zuschauer etwa 0,006 bis 0,015 CPU-Kerne und 2 bis 4 MB Speicher auf der VM. Die Grenze ist die Datenrate: ausgehend wird Zuschauer × Bitrate gesendet. Auf dem Raspberry Pi 3 B+ liefen 10 Zuschauer bei 20 Mbit/s (200 Mbit/s ausgehend) mit 51 % Gesamtauslastung und 48 °C, dort ist die Netzgrenze des Pi erreicht; bei 8 Mbit/s waren es 31 %.

## Raspberry Pi und ARM

Ab `1.0.3` gibt es das Image für normale PCs und Server (`amd64`) und für ARM mit 64 Bit (`arm64`). Docker wählt automatisch das passende, die Befehle für Installation und Update sind dieselben.

Getestet auf einem Raspberry Pi 3 Model B+ (1 GB) mit Raspberry Pi OS Lite (64 Bit): Installation, 164 Funktionstests und ein 1080p-Testbild mit Wiedergabe. Bis 30 Mbit/s lag die Gesamtauslastung unter 20 %. Mit steigender Bitrate gingen mehr Pakete verloren und wurden erneut angefordert (bei 20 Mbit/s 180, bei 30 Mbit/s rund 1100 in 60 Sekunden, keines endgültig verworfen). Gemessen im Heimnetz per Kabel, nicht über Mobilfunk. Andere ARM-Geräte und ARM-Server sind nicht getestet, 32-Bit-Systeme werden nicht unterstützt.

Beim Raspberry Pi: SSH ist ab Werk ausgeschaltet (im Raspberry Pi Imager beim Beschreiben einschalten), und das Netzteil muss ausreichen (beim Pi 3 B+ 5 V und mindestens 2,5 A).

## Installation

Empfohlen ist das Paket auf GitHub: Ein Befehl auf einem frischen Ubuntu- oder Debian-Server aktualisiert das System, richtet Git, Docker und `fail2ban` ein und installiert den Empfänger. Als normaler Benutzer mit `sudo` ausführen. Das Skript fragt am Anfang nach der Sprache (Deutsch oder English; oder gleich `--de` / `--en` anhängen).

**Variante 1: automatische Domain über sslip.io (empfohlen für Server im Internet).** Keine eigene Domain, nichts zu beantragen: `203-0-113-7.sslip.io` zeigt automatisch auf die IP `203.0.113.7`, Caddy holt dafür ein echtes HTTPS-Zertifikat von Let's Encrypt. Beim Skript „Rechenzentrum (2)“ wählen und bei der Domain Enter drücken. Ports 80/tcp und 443/tcp müssen offen sein. `--ssh-haerten` schaltet nach Rückfrage die SSH-Anmeldung mit Passwort ab. Ist kein SSH-Schlüssel hinterlegt, bleibt SSH unverändert.

    wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --ssh-haerten

**Variante 2: eigene Domain.** A-Eintrag auf die IP des Servers setzen, dann:

    wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --caddy meine.domain.de --ssh-haerten

**Variante 3: ohne Domain, eigenes Netz.** Beim Skript „Zuhause (1)“ wählen. Verwaltung unter `http://IP:8181/schluessel`, unverschlüsselt, nur im eigenen Netz.

    wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh

Am Ende zeigt das Skript die Adresse der Verwaltung, den Einmalcode, die Sendeadressen und die freizugebenden Ports. Das Paket liegt danach in `~/srtla-receiver`. Alle Optionen: `DETAILS.md` im Repository.

**Ports:** `8383/udp` SRTLA-Senden, `8384/udp` reines SRT, `8282/udp` OBS, `80/tcp` + `443/tcp` HTTPS (nur mit Domain), `8181/tcp` Verwaltung direkt (nur eigenes Netz).

## Update

Neue Versionen zeigt die Verwaltung unter „Updates und Hilfe“. Eingespielt wird nie automatisch. Auf dem Server, als normaler Benutzer (nicht root):

    cd ~/srtla-receiver && git pull && bash update.sh

`git pull` holt die neuesten Skripte, `update.sh` sichert die Daten, lädt das neue Image von Docker Hub, ersetzt den Container und prüft danach, dass Zugänge, Schlüssel und Streams unverändert sind. Sprache vorgeben: `--de` oder `--en`. Geht etwas schief, kehrt das Skript von selbst zurück. Von Hand zurück:

    bash update.sh --rueckweg

Ohne Internet auf dem Server: eine Image-Datei `srtla-*.tar.gz` (mit `.sha256`) in den Paketordner legen, `update.sh` lädt sie dann statt Docker Hub.

## Tags

`1.1.2` (Sicherheitsupdate der Systempakete), `1.1.1` (Korrektur der englischen Oberfläche, Fußzeile), `1.1.0` (feste Version: Empfänger-Zugänge, ein Stream für mehrere OBS/NOALBS), `1.0.3` (deutlich weniger Log), `1.0.2` (aktuelle Paketstände), `1.0.1` (zweisprachige Oberfläche, Sprachabfrage bei Installation und Update), `1.0.0`, `latest` (neueste Version, wird von `update.sh` verwendet). Ab `1.0.3` ist das Image für `amd64` und `arm64` gebaut, ältere Versionen nur für `amd64`. `1.0.3-arm64` enthält nur die ARM-Fassung.

**Nur das Image ohne Paket:** läuft ohne `fail2ban` und ohne die Trennung des Schlüssels vom Datenvolumen. Das Paket ist der empfohlene Weg.

**Lizenz:** Der Receiver ist kostenlos nutzbar, auch gewerblich für den eigenen Betrieb. Nicht erlaubt ohne unsere Erlaubnis: verkaufen, als Dienst anbieten, weitergeben. Name und Hinweise bleiben stehen (Text: https://github.com/IRL4YOU/srtla-receiver/blob/main/LICENSE). Die enthaltenen Open-Source-Teile behalten ihre Lizenzen: SRTLA-Empfänger AGPL-3.0, SRT-Bibliothek MPL-2.0, SRT-Server MIT. Deren Lizenztexte liegen im Image unter `/usr/share/licenses/irl4you/`.

**Wünsche und Anregungen:** Fehler und Ideen bitte auf GitHub melden: https://github.com/IRL4YOU/srtla-receiver/issues. Fragen und Austausch im Discord: https://discord.gg/7AQRAQAp4C

---

## English

SRTLA Docker container including restreamer for IRL streaming: accepts bonded cellular streams (SRTLA) and plain SRT, passes the stream on to OBS via SRT, optionally distributes it unchanged to several recipients with their own logins, and shows statistics (also for NOALBS). With user and key management in the browser (German and English, switch in the top bar), automatic backups and protection against password guessing.

Instructions and source code of the modified open-source parts: https://github.com/IRL4YOU/srtla-receiver

Detailed guide in English: https://irl4you.de/en/srtla-server-docker.html

### No port forwarding at home

If the receiver runs on a server in a data centre, you don't need to open any ports on your own router: the sending app and OBS connect to the server themselves. Ports are only opened there. This helps especially with connections that have no public IPv4 address of their own (DS-Lite, CGNAT). A small, inexpensive rented server with a public IPv4 address is usually enough.

### One stream, several recipients (restreamer)

Starting with `1.1.0` one incoming stream can be passed on unchanged to several people, without re-encoding. Each person gets their own credentials and only sees the addresses for OBS and for NOALBS (bitrate). Access is by user name and password instead of a link that could be forwarded.

- The streamer creates a recipient in the admin page under **Restreamer recipients** in their account (name, streams to share). The start password is shown once; at first login the recipient must choose their own.
- The recipient signs in at the same address (`/schluessel`) and sees the OBS address, the NOALBS statistics address and the stream name, with their own keys.
- The administrator sets per user how many recipients are allowed (0 to 50, default 0), also for existing users.
- A recipient can be blocked (new connections at once) or blocked and disconnected (the sender is dropped briefly; a single viewer cannot be disconnected).
- Failed logins and the guessing of statistics keys are covered by `fail2ban`. Creating and deleting recipients is written to the security log.
- Makes most sense with a domain (server in a data centre). At home without a domain it is reachable in the local network only.

In detail: https://github.com/IRL4YOU/srtla-receiver/blob/main/RESTREAMER.md

Measured extra load (home VM and Raspberry Pi 3 B+, wired, NOALBS polling every second): about 0.006 to 0.015 CPU cores and 2 to 4 MB memory per viewer on the VM. The limit is the data rate: outgoing traffic is viewers × bitrate. On the Raspberry Pi 3 B+, 10 viewers at 20 Mbit/s (200 Mbit/s outgoing) ran at 51 % total load and 48 °C, which is the pi's network limit; at 8 Mbit/s it was 31 %.

### Raspberry Pi and ARM

Starting with `1.0.3` the image is available for regular PCs and servers (`amd64`) and for 64-bit ARM (`arm64`). Docker picks the right one automatically; the install and update commands are the same.

Tested on a Raspberry Pi 3 Model B+ (1 GB) with Raspberry Pi OS Lite (64-bit): installation, 164 functional tests and a 1080p test picture with playback. Up to 30 Mbit/s total CPU load stayed below 20 %. With higher bitrates more packets were lost and requested again (180 at 20 Mbit/s, about 1100 at 30 Mbit/s within 60 seconds, none dropped for good). Measured in a wired home network, not over cellular. Other ARM devices and ARM servers are untested; 32-bit systems are not supported.

On the Raspberry Pi: SSH is off by default (enable it in Raspberry Pi Imager when writing the card), and the power supply must be strong enough (Pi 3 B+: 5 V, at least 2.5 A).

### Installation

The recommended way is the package on GitHub: one command on a fresh Ubuntu or Debian server updates the system, sets up Git, Docker and `fail2ban`, and installs the receiver. Run it as a normal user with `sudo`. The script asks for the language first (German or English; or add `--de` / `--en`).

**Option 1: automatic domain via sslip.io (recommended for internet servers).** No domain of your own, nothing to apply for: `203-0-113-7.sslip.io` automatically points to the IP `203.0.113.7`, and Caddy gets a real HTTPS certificate from Let's Encrypt for it. In the script choose "data center (2)" and press Enter at the domain question. Ports 80/tcp and 443/tcp must be open. `--ssh-haerten` turns off SSH password login after asking. If no SSH key is stored, SSH stays unchanged.

    wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --en --ssh-haerten

**Option 2: your own domain.** Create an A record pointing to the server's IP, then:

    wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --en --caddy my.domain.com --ssh-haerten

**Option 3: no domain, own network.** In the script choose "home (1)". The admin page is at `http://IP:8181/schluessel`, unencrypted, for your own network only.

    wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --en

At the end the script shows the admin address, the one-time code, the send addresses and the ports to open. The package is then in `~/srtla-receiver`. All options: `DETAILS.md` in the repository.

**Ports:** `8383/udp` SRTLA sending, `8384/udp` plain SRT, `8282/udp` OBS, `80/tcp` + `443/tcp` HTTPS (domain only), `8181/tcp` admin directly (own network only).

### Update

The admin page shows new versions under "Updates und Hilfe" (Updates and help). Nothing is installed automatically. On the server, as a normal user (not root):

    cd ~/srtla-receiver && git pull && bash update.sh --en

`git pull` fetches the latest scripts; `update.sh` backs up the data, pulls the new image from Docker Hub, replaces the container and then checks that accounts, keys and streams are unchanged. If something goes wrong, the script rolls back by itself. To roll back by hand:

    bash update.sh --rueckweg

Without internet on the server: put an image file `srtla-*.tar.gz` (with `.sha256`) into the package folder, and `update.sh` loads it instead of Docker Hub.

### Tags

`1.1.2` (security update of system packages), `1.1.1` (fix for the English interface, footer), `1.1.0` (fixed version: recipient logins, one stream for several OBS/NOALBS), `1.0.3` (much less logging), `1.0.2` (current packages), `1.0.1` (bilingual interface, language prompt for install and update), `1.0.0`, `latest` (newest version, used by `update.sh`). Starting with `1.0.3` the image is built for `amd64` and `arm64`; older versions are `amd64` only. `1.0.3-arm64` contains just the ARM build.

**Image only, without the package:** runs without `fail2ban` and without keeping the key separate from the data volume. The package is the recommended way.

**License:** The receiver is free to use, also commercially for your own operation. Not allowed without our permission: selling, offering as a service, redistributing. Name and notices must stay (text: https://github.com/IRL4YOU/srtla-receiver/blob/main/LICENSE). The bundled open-source parts keep their licenses: SRTLA receiver AGPL-3.0, SRT library MPL-2.0, SRT server MIT. Their license texts are in the image under `/usr/share/licenses/irl4you/`.

**Feedback:** please report bugs and ideas on GitHub: https://github.com/IRL4YOU/srtla-receiver/issues. Questions and discussion on Discord: https://discord.gg/7AQRAQAp4C
