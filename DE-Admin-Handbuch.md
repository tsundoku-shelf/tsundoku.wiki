Dieses Handbuch richtet sich an alle, die einen Tsundoku-Server betreiben: installieren, mit den eigenen Dateien verbinden, Leute hinzufügen und den Server gesund halten. Es ist aufgabenorientiert ("Wie mache ich ...?"). Für die Details hinter einer Funktion verweist es auf die technische [Referenz](Reference-Library-shelves), statt sie zu wiederholen (die Referenz ist auf Englisch). Wenn du nur lesen willst, schau ins [Benutzerhandbuch](DE-Benutzerhandbuch).

## Was ein Admin macht

- Den Container installieren und aktualisieren und per HTTPS erreichbar machen.
- Bibliotheken anlegen (die Ordner mit deinen Büchern, Manga und Comics) und festlegen, ob Tsundoku die Dateien darin verändern darf.
- Konten anlegen und festlegen, wer welche Bibliothek sieht.
- Metadaten-Anbieter einschalten und bei Bedarf Konvertierung, Requests, Kobo-Sync und Single Sign-on einrichten.
- Den Server sichern.

Die meisten Einstellungen für den Alltag findest du in der Weboberfläche unter **Kontomenü › Verwaltung**. Einstellungen, die den Server selbst betreffen (Adressen, Intervalle, Single Sign-on), sind Umgebungsvariablen, siehe [Konfiguration](DE-Admin-Konfiguration).

## Der Weg durch dieses Handbuch

| Schritt | Seite |
|---|---|
| 1. In Betrieb nehmen | [Installation](DE-Admin-Installation) |
| 2. Per HTTPS erreichbar machen | [Reverse-Proxy und HTTPS](DE-Admin-Reverse-Proxy-und-HTTPS) |
| 3. Eine Einstellung nachschlagen | [Konfiguration](DE-Admin-Konfiguration) |
| 4. Admin und erste Bibliotheken anlegen | [Erste Schritte](DE-Admin-Erste-Schritte) |
| 5. Leute hinzufügen | [Benutzer und Berechtigungen](DE-Admin-Benutzer-und-Berechtigungen) |
| 6. Passkeys, Zwei-Schritt-Anmeldung, Single Sign-on | [Anmeldung und Sicherheit](DE-Admin-Anmeldung-und-Sicherheit) |
| 7. Cover, Zusammenfassungen, Reihen | [Metadaten](DE-Admin-Metadaten) |
| 8. Ein Format, aufgeräumte Namen | [Konvertierung und Benennung](DE-Admin-Konvertierung-und-Benennung) |
| 9. Nutzer Titel anfragen lassen | [Requests und Downloads](DE-Admin-Requests-und-Downloads) |
| 10. E-Reader und Lese-Apps | [Geräte: Kobo und OPDS](DE-Admin-Geraete-Kobo-und-OPDS) |
| 11. Auf der sicheren Seite sein | [Backup und Updates](DE-Admin-Backup-und-Updates) |
| Was sich in einer Version geändert hat | [Versionshinweise](DE-Admin-Versionshinweise) |
| Wenn etwas nicht klappt | [Fehlersuche](DE-Admin-Fehlersuche) |

## Voraussetzungen

- **Docker** mit Compose, auf `linux/amd64` oder `linux/arm64` (Raspberry Pi 4/5 und Apple-Silicon-Rechner funktionieren). Ohne Docker kannst du [aus dem Quellcode bauen](DE-Admin-Installation#aus-dem-quellcode-bauen).
- **Speicherplatz** für den Datenordner (Datenbank, Cover und Caches) und für deine Bibliothek. Zwei Caches sind auf je 2 GB begrenzt (Kobo-`kepub`-Dateien und Comic-Seiten). Wenn du Dateien konvertierst, werden die Originale standardmäßig eine Weile aufbewahrt, siehe [Konvertierung und Benennung](DE-Admin-Konvertierung-und-Benennung#originale-behalten).
- **CPU und Arbeitsspeicher** brauchst du vor allem für Konvertierungen, der aufwendigste Teil. Tsundoku führt jeweils eine Konvertierung aus, solange du `TSUNDOKU_CONVERT_WORKERS` nicht erhöhst.
- **Einen aktuellen Browser.** Passkeys und die installierbare App brauchen HTTPS (`localhost` ist die Ausnahme).

### Was im Image steckt

Eine Go-Binärdatei mit der Web-App darin, dazu diese Programme aus dem Debian-Basisimage:

| Werkzeug | Wofür |
|---|---|
| Calibre (`ebook-convert`) | MOBI-, AZW3- und PDF-Bücher in EPUB umwandeln |
| MuPDF (`mutool`) | PDF-Cover und Seitenzahlen, PDFs zu CBZ rendern |
| `tini` | Init-Prozess des Containers |
| `7z` (p7zip) und `unar` | installiert, aber Tsundoku liest RAR- und 7z-Archive selbst in reinem Go und ruft sie nicht auf |

Die Umwandlung ins Kobo-Format KEPUB ([kepubify](https://github.com/pgaskin/kepubify)) steckt in der Binärdatei. Ein Health-Check (`tsundoku healthcheck`) gehört zum Image, sodass `docker ps` anzeigt, ob der Server antwortet.

---

*Edit this page: [docs/de/admin/index.md](https://github.com/tsundoku-shelf/tsundoku/edit/main/docs/de/admin/index.md)*
