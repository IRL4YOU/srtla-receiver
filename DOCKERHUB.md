# IRL4YOU SRTLA Receiver

🇩🇪 Deutsch · [🇬🇧 English below](#english)

Empfänger für IRL-Streaming: nimmt gebündelte Mobilfunk-Übertragungen (SRTLA) und reines SRT an, gibt den Stream per SRT an OBS weiter und zeigt Statistiken an (auch für NOALBS). Mit Benutzer- und Schlüsselverwaltung im Browser (Deutsch und English, Umschalter oben in der Leiste), automatischen Sicherungen und Schutz gegen Passwort-Raten.

Anleitung und Quelltext der geänderten Open-Source-Teile: https://github.com/IRL4YOU/srtla-receiver

Ausführliche Anleitung auf Deutsch: https://irl4you.de/srtla-server-docker.html

## Keine Portfreigaben zu Hause

Läuft der Empfänger auf einem Server im Rechenzentrum, müssen am eigenen Router keine Ports geöffnet werden: Sende-App und OBS verbinden sich selbst mit dem Server. Die Ports werden nur dort freigegeben. Das hilft besonders bei Anschlüssen ohne eigene öffentliche IPv4-Adresse (DS-Lite, CGNAT). In der Regel genügt ein kleiner, günstiger Mietserver mit öffentlicher IPv4-Adresse.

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

`1.0.3` (feste Version: deutlich weniger Log), `1.0.2` (aktuelle Paketstände), `1.0.1` (zweisprachige Oberfläche, Sprachabfrage bei Installation und Update), `1.0.0`, `latest` (neueste Version, wird von `update.sh` verwendet). Ab `1.0.3` ist das Image für `amd64` und `arm64` gebaut, ältere Versionen nur für `amd64`. `1.0.3-arm64` enthält nur die ARM-Fassung.

**Nur das Image ohne Paket:** läuft ohne `fail2ban` und ohne die Trennung des Schlüssels vom Datenvolumen. Das Paket ist der empfohlene Weg.

**Lizenz:** Der Receiver ist kostenlos nutzbar, auch gewerblich für den eigenen Betrieb. Nicht erlaubt ohne unsere Erlaubnis: verkaufen, als Dienst anbieten, weitergeben. Name und Hinweise bleiben stehen (Text: https://github.com/IRL4YOU/srtla-receiver/blob/main/LICENSE). Die enthaltenen Open-Source-Teile behalten ihre Lizenzen: SRTLA-Empfänger AGPL-3.0, SRT-Bibliothek MPL-2.0, SRT-Server MIT. Deren Lizenztexte liegen im Image unter `/usr/share/licenses/irl4you/`.

**Wünsche und Anregungen:** Fehler und Ideen bitte auf GitHub melden: https://github.com/IRL4YOU/srtla-receiver/issues. Fragen und Austausch im Discord: https://discord.gg/7AQRAQAp4C

---

## English

Receiver for IRL streaming: accepts bonded cellular streams (SRTLA) and plain SRT, passes the stream on to OBS via SRT and shows statistics (also for NOALBS). With user and key management in the browser (German and English, switch in the top bar), automatic backups and protection against password guessing.

Instructions and source code of the modified open-source parts: https://github.com/IRL4YOU/srtla-receiver

Detailed guide in English: https://irl4you.de/en/srtla-server-docker.html

### No port forwarding at home

If the receiver runs on a server in a data centre, you don't need to open any ports on your own router: the sending app and OBS connect to the server themselves. Ports are only opened there. This helps especially with connections that have no public IPv4 address of their own (DS-Lite, CGNAT). A small, inexpensive rented server with a public IPv4 address is usually enough.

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

`1.0.3` (fixed version: much less logging), `1.0.2` (current packages), `1.0.1` (bilingual interface, language prompt for install and update), `1.0.0`, `latest` (newest version, used by `update.sh`). Starting with `1.0.3` the image is built for `amd64` and `arm64`; older versions are `amd64` only. `1.0.3-arm64` contains just the ARM build.

**Image only, without the package:** runs without `fail2ban` and without keeping the key separate from the data volume. The package is the recommended way.

**License:** The receiver is free to use, also commercially for your own operation. Not allowed without our permission: selling, offering as a service, redistributing. Name and notices must stay (text: https://github.com/IRL4YOU/srtla-receiver/blob/main/LICENSE). The bundled open-source parts keep their licenses: SRTLA receiver AGPL-3.0, SRT library MPL-2.0, SRT server MIT. Their license texts are in the image under `/usr/share/licenses/irl4you/`.

**Feedback:** please report bugs and ideas on GitHub: https://github.com/IRL4YOU/srtla-receiver/issues. Questions and discussion on Discord: https://discord.gg/7AQRAQAp4C
