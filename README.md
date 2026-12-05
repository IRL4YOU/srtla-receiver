# IRL4YOU SRTLA Receiver

Empfänger für IRL-Streaming: nimmt gebündelte Mobilfunk-Übertragungen (SRTLA) und reines SRT an, gibt den Stream per SRT an OBS weiter und zeigt Statistiken an (auch für NOALBS). Mit Benutzer- und Schlüsselverwaltung, Sicherungen und Schutz gegen Passwort-Raten, als Docker-Image.

*English in short:* SRTLA/SRT ingest with per-stream keys, web admin, backups and fail2ban hardening, packaged as a Docker image. Documentation is in German.

Ausführliche Anleitung: [irl4you.de/srtla-server-docker.html](https://irl4you.de/srtla-server-docker.html) (English: [irl4you.de/en/srtla-server-docker.html](https://irl4you.de/en/srtla-server-docker.html)). Hintergrund zu SRTLA: [irl4you.de/srtla.html](https://irl4you.de/srtla.html) (English: [irl4you.de/en/srtla.html](https://irl4you.de/en/srtla.html)).

## Keine Portfreigaben zu Hause

Läuft der Empfänger auf einem Server im Rechenzentrum, müssen am eigenen Router keine Ports geöffnet werden: Sende-App und OBS verbinden sich selbst mit dem Server. Die Ports werden nur dort freigegeben. Das hilft besonders bei Anschlüssen ohne eigene öffentliche IPv4-Adresse (DS-Lite, CGNAT). In der Regel genügt ein kleiner, günstiger Mietserver mit öffentlicher IPv4-Adresse.

## Raspberry Pi und ARM

Ab `1.0.3` gibt es das Image für normale PCs und Server (`amd64`) und für ARM mit 64 Bit (`arm64`). Docker wählt automatisch das passende, die Befehle für Installation und Update sind dieselben.

Getestet auf einem Raspberry Pi 3 Model B+ (1 GB) mit Raspberry Pi OS Lite (64 Bit): Installation, 164 Funktionstests und ein 1080p-Testbild mit Wiedergabe. Bis 30 Mbit/s lag die Gesamtauslastung unter 20 %. Mit steigender Bitrate gingen mehr Pakete verloren und wurden erneut angefordert (bei 20 Mbit/s 180, bei 30 Mbit/s rund 1100 in 60 Sekunden, keines endgültig verworfen). Gemessen im Heimnetz per Kabel, nicht über Mobilfunk. Andere ARM-Geräte und ARM-Server sind nicht getestet, 32-Bit-Systeme werden nicht unterstützt.

Beim Raspberry Pi: SSH ist ab Werk ausgeschaltet (im Raspberry Pi Imager beim Beschreiben einschalten), und das Netzteil muss ausreichen (beim Pi 3 B+ 5 V und mindestens 2,5 A).

## Schnellstart

Ein Befehl auf einem frischen Ubuntu- oder Debian-Server (aktualisiert das System, richtet Git und Docker ein, installiert alles):

```bash
wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --ssh-haerten
```

**Kostenlose Domain aus der IP (empfohlen):** Im Skript **2** (Rechenzentrum/Internet) wählen und bei der Domain einfach **Enter** drücken. Aus der öffentlichen IP des Servers entsteht eine Adresse wie `203-0-113-7.sslip.io` mit echtem HTTPS-Zertifikat von Let's Encrypt. Nichts zu kaufen oder anzumelden. Die Ports 80/tcp und 443/tcp müssen offen sein. `--ssh-haerten` schaltet nach Rückfrage die SSH-Anmeldung mit Passwort ab. Ist kein SSH-Schlüssel hinterlegt, bleibt SSH unverändert.

Eigene Domain (sie muss auf den Server zeigen):

```bash
wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --caddy meine.domain.de --ssh-haerten
```

Zu Hause ohne Domain: `bash get.sh` ohne Optionen und **1** wählen (Verwaltung im eigenen Netz über `http://IP:8181/schluessel`). Am Ende zeigt eine Zusammenfassung Adresse, Einmalcode und Ports.

Die ganze Anleitung steht in [ANLEITUNG.md](ANLEITUNG.md), Optionen und Hintergründe in [DETAILS.md](DETAILS.md).

## Inhalt

- `get.sh` (alles in einem Schritt), `install.sh`, `update.sh`, `compose.yaml`, `config/`, `fail2ban/`: das Paket.
- `quellen/`: Dockerfile und unsere Patches für die Open-Source-Teile (Quelltext-Angebot).
- [NOTICE.md](NOTICE.md): Fremdkomponenten und Lizenzen. [CHANGELOG.md](CHANGELOG.md): Änderungen. [SECURITY.md](SECURITY.md): Sicherheit.

## Lizenz

- Eigene Teile (Skripte, Konfiguration, Texte, Verwaltungsoberfläche): kostenlos nutzbar, auch gewerblich für den eigenen Betrieb; nicht verkaufen, nicht als Dienst anbieten, nicht weitergeben, Name bleibt stehen. Siehe [LICENSE](LICENSE).
- Open-Source-Teile im Image: SRTLA-Empfänger AGPL-3.0, SRT-Bibliothek MPL-2.0, SRT-Server MIT. Quelltext unserer Änderungen im Ordner `quellen/` ([Lizenz](quellen/LICENSE.md)), Einzelheiten in [NOTICE.md](NOTICE.md).
- Die Verwaltungsoberfläche im Image ist nicht quelloffen. Sie darf zusammen mit diesem Image kostenlos genutzt werden.

Kein Anspruch auf Gewährleistung.

## Hilfe, Wünsche und Anregungen

Fehler, Wünsche und Anregungen bitte hier melden: [GitHub Issues](https://github.com/IRL4YOU/srtla-receiver/issues). Fragen und Austausch im Discord: https://discord.gg/7AQRAQAp4C
(Sicherheitslücken nicht öffentlich melden, siehe [SECURITY.md](SECURITY.md).)
