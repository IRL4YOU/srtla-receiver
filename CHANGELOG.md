# Änderungen

## 1.1.3

- Keine Warnmeldungen mehr beim Start (`tini`, Log-Pegel des SRT-Servers, Verbindungsversuch beim Hochfahren). Es waren keine Fehler, sie sahen nur so aus.
- Die Dateien der Oberfläche werden komprimiert übertragen, sie lädt dadurch schneller. CSS ist zusätzlich verkleinert.
- Sonst unverändert gegenüber 1.1.2, Daten und Einstellungen bleiben beim Update erhalten.

## 1.1.2

- Sicherheitsupdate der Systempakete im Image: nginx und njs-Modul 1.30.9 (schließt CVE-2026-137663, -141128, -141132, -141133, -141135, -141138), busybox 1.37.0-r35, apk-tools 3.0.14.
- Sonst unverändert gegenüber 1.1.1, Daten und Einstellungen bleiben beim Update erhalten. Bitte aktualisieren.

## 1.1.1

- Behoben: In der englischen Oberfläche war der Kasten mit den Zugangsdaten eines neuen Empfängers (Adresse, Benutzername, Passwort) deutsch. Er folgt jetzt der gewählten Sprache, auch der Text zum Kopieren.
- Die Fußzeile der Oberfläche trägt die neue Bezeichnung „SRTLA-Docker-Container inklusive Restreamer“ (englisch „SRTLA Docker container including Restreamer“).
- Sonst unverändert gegenüber 1.1.0, Daten und Einstellungen bleiben beim Update erhalten.

## 1.1.0

- Neu: Ein eingehender Stream kann unverändert an mehrere Personen verteilt werden (Restreamer). Der Streamer legt Empfänger mit Benutzername und Startpasswort an (Passwortwechsel beim ersten Anmelden). Jeder Empfänger sieht nur die OBS-Adresse und die NOALBS-Statistikadresse der für ihn freigegebenen Streams, mit eigenen Schlüsseln.
- Der Administrator legt je Benutzer die Zahl möglicher Empfänger fest (0 bis 50, Standard 0), auch für vorhandene Benutzer. Beim Update bleiben alle Daten erhalten (Datenbank wird selbständig auf Schema 2 gebracht).
- Empfänger lassen sich sperren, entsperren, löschen und neu mit Passwort versehen. Anlegen und Löschen von Empfängern stehen im Sicherheitsprotokoll, fehlgeschlagene Anmeldungen und das Durchprobieren von Statistikschlüsseln im Log für `fail2ban`.
- Behoben: Bei etwa 20 und mehr gleichzeitigen Abspielern brach die NOALBS-Statistik ab („too big subrequest response“). Der interne Puffer ist vergrößert.
- Die Oberfläche im Image ist verkleinert ausgeliefert (kein lesbarer Quelltext mehr im Paket). Der Quelltext der Oberfläche wird nicht mehr veröffentlicht, siehe `LICENSE` und `NOTICE.md`.
- Ausführliche Beschreibung: `RESTREAMER.md` (Deutsch und English).
- Neue Bezeichnung: „SRTLA-Docker-Container inklusive Restreamer“. Name des Images (`irl4you/srtla-receiver`) und Updateweg bleiben gleich.
- Gemessen: Mehrlast je Zuschauer, Raspberry Pi 3 B+ bei 10 Zuschauern und 20 Mbit/s: 51 % Gesamtauslastung (Netzgrenze des Pi erreicht).


## 1.0.3

- Deutlich weniger Log: Fragt eine Wiedergabe (OBS) an, obwohl niemand sendet, steht das einmal im Log, danach nur noch alle 10 Minuten als Zusammenfassung.
- Interne Vergleichswerte des SRTLA-Empfängers stehen nicht mehr im Log.
- Auch die Meldungen des SRTLA-Empfängers laufen jetzt durch den Filter, der Schlüssel unkenntlich macht.
- Nachtrag 05.12.2026: Das Image gibt es jetzt zusätzlich für ARM mit 64 Bit (`arm64`, getestet auf Raspberry Pi 3 B+). Die Fassung für `amd64` ist unverändert.

## 1.0.2

- Aktuelle Paketstände im Image: nginx 1.30.8, OpenSSL 3.5.10 sowie neuere busybox, libxml2 und zlib (Basis Alpine 3.24.4).
- Funktionen, SRT, SRTLA und Verwaltung sind unverändert.
- Das Image besteht aus einer einzigen Schicht und ist etwas kleiner als 1.0.1.
- Die Benutzernummer im Container ist fest (101:102), damit vorhandene Daten nach Updates lesbar bleiben.

## 1.0.1

- Oberfläche zweisprachig: Deutsch und English, Umschalter DE | EN oben in der Leiste (gemerkt im Browser, Standard: Browsersprache).
- Installation und Update fragen zu Beginn nach der Sprache (Deutsch oder English) und zeigen alle Meldungen in dieser Sprache. Auch per Option: `--de` oder `--en`.
- Update-Befehl mit Aktualisieren der Skripte: `cd ~/srtla-receiver && git pull && bash update.sh`.

## 1.0.0

Erste öffentliche Version.

- Empfänger für SRTLA (gebündeltes Mobilfunk-Streaming) und reines SRT, Weitergabe an OBS, Statistik auch für NOALBS.
- Verwaltung im Browser mit Benutzern, Streams und je Stream drei getrennten Schlüsseln (Senden, OBS, Statistik).
- Stabilere Übertragung bei wechselndem Mobilfunk durch verbesserte Behandlung von Bestätigungen und Nachforderungen verlorener Pakete.
- Basissystem, Webserver, SRT-Bibliothek und SRTLA-Empfänger auf dem aktuellen Stand.
- Sicherheit: Zugangsdaten nur als Hash, Schlüssel getrennt vom Datenvolumen, Anmeldesperre, `fail2ban` für SSH und Weboberfläche mit Wochensperre.
- Automatische Sicherungen, Sicherheitsprotokoll ohne IP-Adressen, Versionsanzeige und Update-Hinweis.
- Installation und Update mit je einem Befehl, Updates können Versionen überspringen.
