# Änderungen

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
