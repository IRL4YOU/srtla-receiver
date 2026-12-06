# Restreamer: ein Stream, mehrere Empfänger (ab 1.1.0)

🇩🇪 Deutsch · [🇬🇧 English below](#english)

## Wozu

Ein eingehender Stream (SRTLA oder reines SRT) wird **unverändert** an mehrere Personen verteilt, ohne Umcodieren. Jede Person trägt eine eigene Adresse in ihr OBS und eine eigene Statistik-Adresse in ihr NOALBS ein. Beispiel: Du streamst vom Handy, dein Schnitt-PC, ein Co-Streamer und ein Zweit-OBS holen denselben Stream, jeder mit eigenem Zugang.

## Rollen

| Rolle | Darf |
|---|---|
| **Administrator** | alles verwalten, bestimmt je Benutzer, wie viele Empfänger möglich sind |
| **Benutzer (Streamer)** | eigene Streams und eigene Empfänger anlegen, Empfänger sperren, löschen, Passwort neu setzen |
| **Empfänger** | sich anmelden, Passwort ändern, die Adressen der für ihn freigegebenen Streams sehen. **Kein** Senden, keine Verwaltung. |

Ein Empfänger sieht nie den Sendeschlüssel und nie die Daten anderer Empfänger oder Streams.

## Einrichtung in sechs Schritten

1. **Administrator:** Beim Benutzer unter **Konto verwalten** das Feld **Empfängergrenze** setzen (0 bis 50, Standard 0 = Funktion aus). Beim Anlegen eines neuen Benutzers gibt es dasselbe Feld. Für schon vorhandene Benutzer geht es nachträglich, ein Update auf 1.1.0 ändert nichts an ihnen.
2. **Streamer:** Im eigenen Konto den Block **Restreamer-Empfänger** öffnen, **Empfänger anlegen**. Einzugeben sind ein Name (2 bis 32 Zeichen: Kleinbuchstaben, Ziffern, `_`, `-`; frei, solange nicht schon als Benutzer oder Empfänger vergeben) und die Streams, die der Empfänger sehen darf.
3. Das **Startpasswort** wird erzeugt und **einmal** angezeigt. Kopieren und zusammen mit der Adresse der Verwaltung (`https://DOMAIN/schluessel`) und dem Namen weitergeben, am besten über einen anderen Kanal als die Adresse.
4. **Empfänger:** Öffnet `https://DOMAIN/schluessel`, meldet sich mit Namen und Startpasswort an und wählt sofort ein eigenes Passwort. Bis dahin ist nichts anderes möglich.
5. Danach sieht er für jeden freigegebenen Stream: **OBS-Adresse** (`srt://…:8282?streamid=play/live/…`), **NOALBS-Statistikadresse** (`https://…/stats/…`) und den Namen des Streamers. Beides trägt er in OBS und NOALBS ein.
6. **Laufender Betrieb:** Der Streamer kann Freigaben ändern (**Streams ändern**), ein neues Startpasswort erzeugen, den Empfänger **sperren**, wieder entsperren oder **löschen**.

## Schlüssel

Jede Freigabe (Empfänger × Stream) hat **eigene** Schlüssel: einen zum Abspielen (OBS) und einen für die Statistik (NOALBS). Sie sind nicht erratbar (40 Hexzeichen) und werden nur im Image-Datenvolumen gespeichert (versiegelt wie die übrigen Schlüssel). Der Sendeschlüssel des Streamers bleibt unverändert und geheim. Wird ein Empfänger gelöscht oder ein Stream entfernt, werden die zugehörigen Schlüssel sofort ungültig.

## Sperren

- **Sperren:** Der Empfänger kann sich nicht mehr anmelden, seine Schlüssel gelten für **neue** Verbindungen nicht mehr.
- **Sperren und laufende Verbindungen trennen:** Zusätzlich wird die laufende Übertragung beendet. Technisch kann der Server nur den **Sender** eines Streams trennen, nicht einen einzelnen Zuschauer. Der Sender verbindet sich danach in der Regel selbst wieder, es gibt eine kurze Unterbrechung für alle.
- Wird der Besitzer eines Empfängers gesperrt, sind auch dessen Empfänger gesperrt.

## Schutz

- Anlegen und Löschen von Empfängern stehen im **Sicherheitsprotokoll**. Fehlgeschlagene Anmeldungen schreiben eine Zeile für `fail2ban` (Filter `irl4you-web`, standardmäßig 10 Fehlversuche in 10 Minuten).
- Das **Durchprobieren von Statistikschlüsseln** wird gebremst: Ab 20 verschiedenen unbekannten Schlüsseln innerhalb von 5 Minuten von derselben Adresse antwortet der Server mit „zu viele Anfragen“, jeder neue falsche Schlüssel kommt in die Sperrliste von `fail2ban`.
- **Passwörter** werden nur als PBKDF2-Prüfwert gespeichert, Startpasswörter sind zufällig.
- Beim Abspielen (OBS) kennt der SRT-Server die Adresse des Zuschauers nicht, dort gibt es deshalb kein `fail2ban`. Ein Schlüssel mit 40 Hexzeichen lässt sich nicht erraten.
- Alle Daten stehen weiter nur hinter der Anmeldung. Öffentlich sind nur die Statusseite und die öffentliche Statistik ohne Schlüssel.

## Update und Sicherung

- Das Update auf 1.1.0 stellt die Datenbank selbständig auf Schema 2 um (neue Liste `recipients`, Grenze 0 bei allen Benutzern). Alle Zugänge, Schlüssel und Streams bleiben unverändert. Der Rückweg (`bash update.sh --rueckweg`) bleibt möglich.
- Empfänger und ihre Freigaben sind in den Sicherungen enthalten und werden mit zurückgespielt.

## Was es kostet

Gemessen auf einer Heim-VM und einem Raspberry Pi 3 B+ (Kabel, NOALBS fragt jede Sekunde ab):

- **CPU:** auf der VM je Zuschauer etwa 0,006 bis 0,015 Kerne, **Speicher** 2 bis 4 MB.
- **Datenrate:** ausgehend wird **Zuschauer × Bitrate** gesendet. 10 Zuschauer bei 20 Mbit/s sind 200 Mbit/s. Das ist die eigentliche Grenze.
- **Raspberry Pi 3 B+:** 10 Zuschauer bei 8 Mbit/s: 31 % Gesamtauslastung. 10 Zuschauer bei 20 Mbit/s: 51 % und 48 °C, die Netzgrenze des Pi ist dann erreicht. Jeder Zuschauer bekam die volle Rate, ohne Verlust.
- Die NOALBS-Abfragen (jede Sekunde je Zuschauer) kosten kaum etwas (etwa 0,02 Kerne bei 20 Zuschauern).

## Grenzen (bitte beachten)

- **Mit Domain sinnvoll:** Die Anmeldung läuft über die Verwaltung. Zu Hause ohne Domain ist sie nur im eigenen Netz erreichbar, dann können Empfänger von außen nicht an ihre Adressen.
- Ein einzelner Zuschauer lässt sich während der Übertragung nicht trennen (siehe Sperren).
- Gemessen im Kabelnetz mit lokalen Abspielern, nicht über Mobilfunk und nicht mit einer großen Zahl echter OBS.
- Grenze je Benutzer höchstens 50 Empfänger. Die Server-Leitung (Upload) setzt die praktische Grenze.

---

<a id="english"></a>

# Restreamer: one stream, several recipients (since 1.1.0)

## Purpose

One incoming stream (SRTLA or plain SRT) is passed on **unchanged** to several people, without re-encoding. Each person enters their own address in OBS and their own statistics address in NOALBS. Example: you stream from your phone; your editing PC, a co-streamer and a second OBS each pull the same stream with their own login.

## Roles

| Role | May |
|---|---|
| **Administrator** | manage everything, sets per user how many recipients are allowed |
| **User (streamer)** | create own streams and recipients, block, delete, reset passwords |
| **Recipient** | sign in, change the password, see the addresses of the streams shared with them. **No** sending, no administration. |

A recipient never sees the sending key and never sees data of other recipients or streams.

## Setup in six steps

1. **Administrator:** under **Manage account** of a user set **Recipient limit** (0 to 50, default 0 = off). The same field exists when creating a user. It can be set later for existing users; updating to 1.1.0 changes nothing for them.
2. **Streamer:** open the **Restreamer recipients** block in your account, **Create recipient**. Enter a name (2 to 32 characters: lower-case letters, digits, `_`, `-`; not yet used as a user or recipient) and tick the streams the recipient may see.
3. The **start password** is generated and shown **once**. Copy it and pass it on together with the admin address (`https://DOMAIN/schluessel`) and the name, ideally on a different channel than the address.
4. **Recipient:** opens `https://DOMAIN/schluessel`, signs in with name and start password and chooses their own password straight away. Nothing else is possible before that.
5. Then they see, for every shared stream: the **OBS address** (`srt://…:8282?streamid=play/live/…`), the **NOALBS statistics address** (`https://…/stats/…`) and the streamer's name. Both go into OBS and NOALBS.
6. **Ongoing:** the streamer can change shares (**Change streams**), generate a new start password, **block**, unblock or **delete** the recipient.

## Keys

Every share (recipient × stream) has its **own** keys: one for playback (OBS) and one for statistics (NOALBS). They cannot be guessed (40 hex characters) and are only stored in the data volume (sealed like the other keys). The streamer's sending key stays unchanged and secret. If a recipient is deleted or a stream removed, the matching keys become invalid at once.

## Blocking

- **Block:** the recipient can no longer sign in and their keys stop working for **new** connections.
- **Block and disconnect running connections:** also ends the running transmission. Technically the server can only disconnect the **sender** of a stream, not a single viewer. The sender usually reconnects by itself; there is a short interruption for everyone.
- If the owner of a recipient is blocked, their recipients are blocked too.

## Protection

- Creating and deleting recipients is written to the **security log**. Failed logins write a line for `fail2ban` (filter `irl4you-web`, by default 10 failures in 10 minutes).
- **Guessing statistics keys** is throttled: from 20 different unknown keys within 5 minutes from the same address the server answers "too many requests", and each new wrong key is counted for `fail2ban`.
- **Passwords** are stored only as PBKDF2 hashes; start passwords are random.
- On playback (OBS) the SRT server does not know the viewer's address, so there is no `fail2ban` there. A key of 40 hex characters cannot be guessed.
- All data stays behind the login. Only the status page and the public statistics without keys are public.

## Update and backup

- Updating to 1.1.0 migrates the database to schema 2 by itself (new list `recipients`, limit 0 for all users). All logins, keys and streams stay unchanged. The rollback (`bash update.sh --rueckweg`) remains possible.
- Recipients and their shares are part of the backups and are restored with them.

## What it costs

Measured on a home VM and a Raspberry Pi 3 B+ (wired, NOALBS polling every second):

- **CPU:** on the VM about 0.006 to 0.015 cores per viewer, **memory** 2 to 4 MB.
- **Data rate:** outgoing traffic is **viewers × bitrate**. 10 viewers at 20 Mbit/s are 200 Mbit/s. That is the real limit.
- **Raspberry Pi 3 B+:** 10 viewers at 8 Mbit/s: 31 % total load. 10 viewers at 20 Mbit/s: 51 % and 48 °C; the pi's network limit is reached then. Every viewer got the full rate, without loss.
- NOALBS polling (every second per viewer) costs very little (about 0.02 cores at 20 viewers).

## Limits (please note)

- **Makes sense with a domain:** the login runs through the admin page. At home without a domain it is only reachable in the local network, so recipients outside cannot reach their addresses.
- A single viewer cannot be disconnected during a transmission (see Blocking).
- Measured on a wired network with local players, not over mobile data and not with a large number of real OBS instances.
- At most 50 recipients per user. The server's upload line sets the practical limit.
