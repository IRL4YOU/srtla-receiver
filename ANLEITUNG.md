# IRL4YOU SRTLA-Docker-Container inklusive Restreamer: Installation

Du brauchst einen Linux-Server (Ubuntu oder Debian, `amd64` oder ARM mit 64 Bit, auch Raspberry Pi) mit Docker und Docker Compose und SSH-Zugang mit `sudo`. Für HTTPS im Internet brauchst du keine eigene Domain: die automatische sslip.io-Adresse (Variante 1) reicht.

## Schnellstart: ein Befehl

Aktualisiert das System, richtet Git und Docker ein, holt das Paket und installiert alles. Als normaler Benutzer mit `sudo` ausführen.

Es gibt drei Varianten. Für einen Server im Internet (Rechenzentrum, VPS) nimmst du am besten die erste.

### Variante 1: automatische Domain über sslip.io (empfohlen, nichts zu beantragen)

Du brauchst **keine eigene Domain** und musst **nichts beantragen oder anmelden**. [sslip.io](https://sslip.io) ist ein öffentlicher Namensdienst, der einen Namen mit eingebauter IP wieder in diese IP umrechnet: `203-0-113-7.sslip.io` zeigt von selbst auf `203.0.113.7`. Die Installation bildet diesen Namen aus der öffentlichen IP deines Servers, und Caddy holt dafür automatisch ein echtes HTTPS-Zertifikat von Let's Encrypt. Die Verwaltung ist danach unter `https://203-0-113-7.sslip.io/schluessel` erreichbar (mit deiner IP).

**Warum das die beste Wahl ist:** Du bekommst einen eigenen Domainnamen, der **nichts kostet**, und ein **echtes, vom Browser anerkanntes Zertifikat** von Let's Encrypt. Es gibt keine Zertifikatswarnung, und Anmeldung, Passwort und Schlüssel laufen verschlüsselt über HTTPS. Das ist für die Verwaltung und die Statistikseite im Internet die sicherste Einrichtung, besser als der Zugriff nur über IP und Port. Nur wer einen festen, selbst gewählten Namen möchte, nimmt Variante 2.

```bash
wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --ssh-haerten
```

`--ssh-haerten` schaltet nach Rückfrage die SSH-Anmeldung mit Passwort ab. Ist kein SSH-Schlüssel hinterlegt, bleibt SSH unverändert.

Das Skript fragt nach der Sprache und danach, **wo der Server steht**. Wähle **2** (Rechenzentrum/Internet) und drücke bei der Frage nach der Domain einfach **Enter**. Die Adresse steht am Ende in der Zusammenfassung. Wer die Adresse selbst vorgeben will, setzt die IP mit Bindestrichen statt Punkten ein:

```bash
wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --caddy 203-0-113-7.sslip.io --ssh-haerten
```

Voraussetzungen und Hinweise:

- Der Server hat eine **öffentliche IP-Adresse** (nicht hinter einem Anschluss ohne eigene öffentliche IP, wie bei manchen Mobilfunk- oder Glasfaser-Zugängen).
- **Die Ports 80/TCP und 443/TCP müssen von außen offen sein**, in der Firewall des Servers und bei Cloud-Anbietern zusätzlich in deren Konsole (bei Oracle: Sicherheitsliste des Netzwerks). Let's Encrypt prüft darüber, dass der Server wirklich unter dem Namen antwortet. Zuhause braucht es dafür eine Portweiterleitung im Router.
- Ändert sich die öffentliche IP, ändert sich auch die Adresse. Für eine feste, lesbare Adresse nimm Variante 2.
- Das Zertifikat wird beim ersten Aufruf automatisch geholt und erneuert sich selbst. Es dauert beim ersten Mal einen Moment.

### Variante 2: eigene Domain

Wenn dir eine Domain gehört, lege bei deinem Domain-Anbieter einen **A-Eintrag** an, der auf die öffentliche IP des Servers zeigt, und warte, bis er gilt. Danach, mit SSH nur mit Schlüssel:

```bash
wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh --caddy meine.domain.de --ssh-haerten
```

Auch hier müssen 80/TCP und 443/TCP offen sein. Die Verwaltung liegt dann unter `https://meine.domain.de/schluessel`.

### Variante 3: ohne Domain (eigenes Netz)

Für einen Server zuhause, auf den nur du in deinem Netz zugreifst. Die Verwaltung läuft über IP und Port, **unverschlüsselt**, deshalb nur im eigenen Netz:

```bash
wget -qO get.sh https://raw.githubusercontent.com/IRL4YOU/srtla-receiver/main/get.sh && bash get.sh
```

Bei der Frage, wo der Server steht, wählst du **1** (oder Enter). Die Verwaltung liegt dann unter `http://<IP>:8181/schluessel`. Im Rechenzentrum installierst du immer mit Domain (Variante 1 oder 2).

### Was bei allen Varianten gleich ist

Während der Installation läuft nur ein Fortschrittsbalken. Am Ende zeigt das Skript in einer Zusammenfassung die **Adresse der Verwaltung**, den **Einmalcode**, die Sendeadressen und die freizugebenden Ports. Das Paket liegt danach in `~/srtla-receiver` (dort später auch `bash update.sh`). Weiter mit Schritt 3. Wer es lieber von Hand macht, nimmt die Schritte 0 bis 2.

## Raspberry Pi und ARM

Ab `1.0.3` gibt es das Image für normale PCs und Server (`amd64`) und für ARM mit 64 Bit (`arm64`). Docker wählt automatisch das passende, die Befehle für Installation und Update sind dieselben.

Getestet auf einem Raspberry Pi 3 Model B+ (1 GB) mit Raspberry Pi OS Lite (64 Bit): Installation, 164 Funktionstests und ein 1080p-Testbild mit Wiedergabe. Bis 30 Mbit/s lag die Gesamtauslastung unter 20 %. Mit steigender Bitrate gingen mehr Pakete verloren und wurden erneut angefordert (bei 20 Mbit/s 180, bei 30 Mbit/s rund 1100 in 60 Sekunden, keines endgültig verworfen). Gemessen im Heimnetz per Kabel, nicht über Mobilfunk. Andere ARM-Geräte und ARM-Server sind nicht getestet, 32-Bit-Systeme werden nicht unterstützt.

Beim Raspberry Pi: SSH ist ab Werk ausgeschaltet (im Raspberry Pi Imager beim Beschreiben einschalten), und das Netzteil muss ausreichen (beim Pi 3 B+ 5 V und mindestens 2,5 A).

Zu Hause nimmst du Variante 3 (ohne Domain).

## 0. Frischer Server: Git und Docker installieren

Nur nötig, wenn beides noch fehlt:

```bash
sudo apt update && sudo apt install -y git curl
```

```bash
curl -fsSL https://get.docker.com | sudo sh
```

## 1. Paket holen

```bash
git clone https://github.com/IRL4YOU/srtla-receiver.git
```

```bash
cd srtla-receiver
```

## 2. Installieren

Mit kostenloser Domain aus der IP (empfohlen, HTTPS, SSH nur mit Schlüssel): **2** wählen und bei der Domain **Enter** drücken.

```bash
bash install.sh --ssh-haerten
```

Mit eigener Domain:

```bash
bash install.sh --caddy meine.domain.de --ssh-haerten
```

Zu Hause ohne Domain (Verwaltung im eigenen Netz über IP und Port, **1** wählen):

```bash
bash install.sh
```

Das Skript lädt das Image, startet den Empfänger, richtet `fail2ban` ein und zeigt am Ende den **Einmalcode**.

## 3. Verwaltung einrichten

1. Die Adresse aus der Zusammenfassung öffnen (mit kostenloser Domain z. B. `https://203-0-113-7.sslip.io/schluessel`, mit eigener Domain `https://meine.domain.de/schluessel`, ohne Domain `http://<IP>:8181/schluessel`). Ohne Domain ist die Verbindung unverschlüsselt: nur im eigenen Netz verwenden. Im Rechenzentrum immer mit Domain installieren.

2. Einmalcode eingeben und ein Administrator-Passwort setzen (mindestens 12 Zeichen).
3. Benutzer und Stream anlegen. Die Verwaltung zeigt dann Adressen und Schlüssel zum Kopieren.

## 4. Ports freigeben (Router und Firewall)

| Port | Protokoll | Wofür | Wann |
|---|---|---|---|
| `22` | TCP | SSH | nur wenn du von außen auf den Server willst |
| `80` | TCP | Zertifikat (Let's Encrypt) | nur mit Domain |
| `443` | TCP | Verwaltung, Statistik und NOALBS per HTTPS | nur mit Domain |
| `8181` | TCP | Verwaltung, Statistik und NOALBS direkt | nur im eigenen Netz, ohne Domain |
| `8282` | UDP | OBS holt den Stream ab (geschützt durch den OBS-Schlüssel) | immer |
| `8383` | UDP | Senden per SRTLA (App, Handy, Box) | immer |
| `8384` | UDP | Senden per reinem SRT | immer |

## 5. Update

Neue Versionen zeigt die Verwaltung unter **Updates und Hilfe** an („Neue Version verfügbar“). Eingespielt wird nie automatisch. Du startest das Update selbst, als normaler Benutzer (nicht als root), auf dem Server:

```bash
cd ~/srtla-receiver && git pull && bash update.sh
```

**Was dabei passiert:**

1. `git pull` holt die neuesten Skripte (auch die Sprachabfrage Deutsch/English).
2. Das Skript fragt nach der Sprache und sucht den laufenden Container und das Daten-Volume.
3. Es sichert die Daten in `sicherung/` (nur für den Besitzer lesbar, die Schlüssel stehen darin im Klartext: sicher aufbewahren).
4. Es lädt das neue Image von Docker Hub und stellt `compose.yaml` darauf um.
5. Es ersetzt den Container. Die Daten bleiben im Volume.
6. Es vergleicht die Daten vorher und nachher. „Daten identisch“ heißt: Zugänge, Schlüssel und Streams sind unverändert.

Die Sprache kannst du auch vorgeben, dann kommt keine Rückfrage: `bash update.sh --de` oder `bash update.sh --en`.

**Wenn etwas schiefgeht:** Das Skript kehrt von selbst zum alten Stand zurück. Von Hand geht es so (das alte Image bleibt auf dem Rechner):

```bash
bash update.sh --rueckweg
```

Zeigt die Verwaltung danach noch die alte Version, lade die Seite hart neu und prüfe, ob du den richtigen Server geöffnet hast. Die Version steht auch unten auf jeder Seite.

## 6. Sicherung

In der Verwaltung unter **Sicherheit und Sicherungen** gibt es automatische Sicherungen und den Knopf **Sicherung herunterladen** (mit eigenem Passwort). Lade nach größeren Änderungen eine herunter und bewahre sie außerhalb des Servers auf. Wiederherstellen: neu installieren, Administrator anlegen, Sicherung einspielen. Den Ordner `secrets/` zusammen mit der Sicherung aufbewahren, nicht weitergeben.

## Streams an mehrere Empfänger weitergeben (ab 1.1.0)

Ein eingehender Stream lässt sich unverändert an mehrere Personen verteilen, ohne Umcodieren. Jede Person bekommt eigene Zugangsdaten und trägt die Adressen in ihr OBS und ihr NOALBS ein.

1. In der Verwaltung beim eigenen Konto den Block **Restreamer-Empfänger** öffnen, Namen eingeben und die Streams ankreuzen, die der Empfänger sehen darf. Das Startpasswort wird **einmal** angezeigt: kopieren und zusammen mit der Adresse der Verwaltung weitergeben.
2. Der Empfänger öffnet dieselbe Adresse (`https://DOMAIN/schluessel`), meldet sich an und wählt beim ersten Mal ein eigenes Passwort. Danach sieht er die OBS-Adresse, die NOALBS-Statistikadresse und den Namen des Streams.
3. **Sperren** wirkt sofort für neue Verbindungen. **Sperren und Verbindungen trennen** trennt zusätzlich laufende Wiedergaben, dabei wird der Sender kurz getrennt (ein einzelner Zuschauer lässt sich technisch nicht trennen). Löschen, Passwort neu setzen und andere Streams freigeben gehen am selben Eintrag.
4. Wie viele Empfänger ein Benutzer anlegen darf, stellt der Administrator beim Benutzer unter **Konto verwalten** ein (0 bis 50, Standard 0). Das gilt auch für schon vorhandene Benutzer.

Hinweise: Jeder Zuschauer belastet die Leitung des Servers mit der vollen Bitrate des Streams (10 Zuschauer bei 20 Mbit/s sind 200 Mbit/s ausgehend). Sinnvoll ist das vor allem mit Domain; zu Hause ohne Domain ist die Verwaltung nur im eigenen Netz erreichbar.

## Hilfe, Wünsche und Anregungen

Fehler, Wünsche und Anregungen: [GitHub Issues](https://github.com/IRL4YOU/srtla-receiver/issues). Fragen und Austausch: Discord https://discord.gg/7AQRAQAp4C. Alle Optionen und Hintergründe stehen in `DETAILS.md`.
