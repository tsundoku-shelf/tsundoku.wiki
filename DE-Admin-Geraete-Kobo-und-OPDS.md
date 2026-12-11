E-Reader und Lese-Apps verbinden sich auf zwei Wegen mit Tsundoku: per **Kobo-Sync** für Kobo-E-Reader und über einen **OPDS-Katalog** für Apps wie KOReader. Beides ist eingebaut und immer verfügbar. Im Admin-Bereich musst du nichts einschalten. Du sorgst für eine erreichbare Adresse (am besten mit HTTPS), und jede Person legt pro Gerät ein App-Passwort an.

## Bevor du anfängst

1. Mach Tsundoku von dort erreichbar, wo das Gerät ist, mit **HTTPS**, sobald es dein Heimnetz verlässt: [Reverse-Proxy und HTTPS](DE-Admin-Reverse-Proxy-und-HTTPS). Setze den unverschlüsselten HTTP-Port nicht ins Netz; das Kobo-Token steckt in der Adresse, und OPDS nutzt Basic-Authentifizierung.
2. Setze `TSUNDOKU_PUBLIC_URL` (zum Beispiel `https://books.example.com`), wenn dein Proxy den `Host`-Header umschreibt. Aus ihr baut Tsundoku die Adressen für Kobo-Geräte, sonst aus dem `Host`-Header und `X-Forwarded-Proto`.
3. Weise der Person die passenden Bibliotheken zu ([Benutzer](DE-Admin-Benutzer-und-Berechtigungen)). Geräte sehen nur, was ihr Besitzer sehen darf, einschließlich der Altersgrenze.

## App-Passwörter

Jedes Gerät bekommt ein eigenes Passwort, damit ein verlorener E-Reader einzeln widerrufen werden kann. Jede Person legt ihre unter **Kontomenü › Mein Konto › Geräte** (**Lese-Apps und E-Reader**) an, dann **Gerät hinzufügen**. Details stehen in [Anmeldung und Sicherheit](DE-Admin-Anmeldung-und-Sicherheit#app-passwörter-für-opds-und-kobo).

Das Passwort wird nur einmal angezeigt. Bei einem OPDS-Gerät zeigt der Dialog zusätzlich die Katalogadressen, bei einem Kobo die Zeile für die Kobo-Konfiguration.

## OPDS

| Standard | Adresse |
|---|---|
| OPDS 1.2 (Atom), funktioniert mit fast jeder App | `https://books.example.com/opds/v1.2/catalog` |
| OPDS 2.0 (JSON) | `https://books.example.com/opds/v2/catalog` |

`https://books.example.com/opds` leitet auf den OPDS-1.2-Katalog weiter. Trage in der App den **Benutzernamen** der Person und das **App-Passwort** (nicht das Kontopasswort) mit HTTP-Basic-Authentifizierung ein. Der Katalog bietet "Weiterlesen", zuletzt hinzugefügt, Bibliotheken mit Reihen und Bänden, Suche, Downloads und Seiten-Streaming für Comics als CBZ, CBR und CB7. Welche Apps funktionieren: [OPDS-Referenz](Reference-OPDS-catalog#apps) (englisch).

## Kobo-Sync

1. Die Person fügt ein Gerät der Art **Kobo-E-Reader** hinzu und kann es auf einzelne Bibliotheken beschränken. Tsundoku zeigt eine Zeile:

   ```
   api_endpoint=https://books.example.com/kobo/<token>
   ```

2. Sie verbindet den Kobo per USB, öffnet `.kobo/Kobo/Kobo eReader.conf` und ersetzt im Abschnitt `[OneStoreServices]` die Zeile `api_endpoint=` durch diese Zeile.
3. Sie wirft den Kobo aus und startet eine Synchronisierung.

Was synchronisiert wird: EPUB-Bücher (bei Bedarf in KEPUB umgewandelt, auch aus einer Bibliothek mit dem Zielformat KEPUB), Cover und der Lesefortschritt in beide Richtungen. Comics, Manga, PDF, MOBI und AZW3 werden nicht synchronisiert; wandle sie vorher in EPUB um ([Konvertierung und Benennung](DE-Admin-Konvertierung-und-Benennung)). Die vollständige Liste und die Grenzen: [Kobo-Referenz](Reference-Kobo-sync) (englisch).

### Hinweise zum Server für Kobo

- **Header-Größe.** Kobo-Anfragen können große Header haben. Scheitert der Sync mit "400 Request Header Or Cookie Too Large" oder einem 502, erhöhe die Puffer deines Proxys, siehe das [nginx-Beispiel](DE-Admin-Reverse-Proxy-und-HTTPS#nginx).
- **Store-Proxy.** Der Kobo fragt seinen Store außerdem nach Daten für die Startseite. Standardmäßig reicht Tsundoku diese Anfragen ohne dein Token und ohne Cookies an `storeapi.kobo.com` weiter, sodass ein Gerät mit Kobo-Käufen weiter funktioniert. Setze `TSUNDOKU_KOBO_STORE_PROXY=false`, wenn Tsundoku Kobo nie kontaktieren soll; die Store-Funktionen des Geräts gehen dann nicht.
- **KEPUB-Cache.** Umgewandelte Dateien liegen im Cache `cache/kepub` im Datenordner (auf 2 GB begrenzt).
- **Alte Firmware.** Sehr alte Kobo-Firmware kennt neuere Zertifizierungsstellen womöglich nicht; Let's Encrypt funktioniert auf aktueller Firmware.
- **Beenden.** Löschst du das Gerät in Tsundoku, bekommt es keine Updates mehr. Zum Beenden stellt die Person die ursprüngliche Zeile `api_endpoint=https://storeapi.kobo.com` wieder her. Bücher auf dem Gerät bleiben, bis sie dort entfernt werden.

---

*Edit this page: [docs/de/admin/devices.md](https://github.com/tsundoku-shelf/tsundoku/edit/main/docs/de/admin/devices.md)*
