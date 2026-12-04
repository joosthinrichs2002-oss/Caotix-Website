# CAOTIX – Website pflegen

Für normale Änderungen braucht ihr fast immer nur **`content.js`**. Öffnet die Datei in einem Texteditor (z. B. VS Code), sucht den passenden Abschnitt und speichert eure Änderungen.

## Wo ändere ich was?

| Abschnitt in `content.js` | Inhalt |
| --- | --- |
| `site` | E-Mail, Social-Media-Links |
| `home` | Startseite, Texte und Buttons |
| `band` | Bandgeschichte und Vorstellung |
| `members` | Mitglieder, Steckbriefe und Fotos |
| `shows` | Konzerte und Ticketlinks |
| `music.releases` | Singles, EPs, Cover und Streaming-Links |
| `merchPage` | Merch-Texte |
| `contact` | Kontakt- und Booking-Texte |
| `meta.pages` | Seitentitel und Google-Vorschautexte |

**Grundregeln:** Texte stehen in Anführungszeichen. Kommas und Klammern nicht versehentlich löschen. `\n` bedeutet Zeilenumbruch. Leere Links als `""` stehen lassen. Bilder kommen in `assets/`; im Text den passenden Dateinamen eintragen.

## Konzert hinzufügen

Unter `shows` einen vorhandenen Eintrag kopieren und die Daten ersetzen:

```js
{ date: "2027-06-12", time: "20:00", title: "Festivalname", venue: "Location", city: "Ort", ticket: "", info: "" },
```

Datum immer `JJJJ-MM-TT`, Uhrzeit `HH:MM`. Bei freiem Eintritt `admission: "FREE ENTRY"` ergänzen. Optional `status: "soldout"`, `"cancelled"` oder `"postponed"` setzen. Die Website sortiert die Termine selbst und zeigt die nächste Show auf der Startseite. Alte Termine stehen lassen.

## Musik veröffentlichen

Unter `music.releases` einen bestehenden Eintrag kopieren:

```js
{
  type: "SINGLE",
  title: "Songname",
  date: "2027-06-12",
  cover: "assets/songname.webp",
  description: "Kurzer Text zum Release.",
  tracks: ["Songname"],
  links: { presave: "", spotify: "", youtube: "", apple: "" }
},
```

Bei einer EP `type: "EP"` und alle Songs in `tracks` eintragen. Cover in `assets/` ablegen. Fehlende Streaming-Links leer lassen. Die Startseite und Release-Anzeige aktualisieren sich automatisch anhand der Einträge.

## EPK aktualisieren

Die separate Seite `epk.html` ist online unter `https://caotix.de/epk` erreichbar. Sie ist nicht öffentlich verlinkt, aber nicht passwortgeschützt.

- Texte und Downloadkarten: `epk-content.js`
- Download-Dateien: `assets/downloads/`
- Foto-Vorschauen: `assets/press-kit/` und bei anderen Dateinamen `epk.html`

Beim Austausch einer Datei möglichst denselben Dateinamen behalten. Auch das EPK-Bundle aktualisieren, wenn enthaltene Dateien geändert werden.

## Speichern und prüfen

1. Sicherheitskopie machen, Änderungen speichern.
2. Falls SEO-Texte oder Social-Vorschaudaten geändert wurden: `sync-meta.cmd` unter Windows oder `node tools/sync-meta.js` ausführen (Node.js nötig).
3. Website über einen Webserver mit Clean-URL-Unterstützung testen, nicht per Doppelklick auf HTML-Dateien. Der Hoster muss z. B. `/band` als `band.html` ausliefern.
4. Geänderte Dateien hochladen und die betroffene Seite prüfen. Bei Fehlern die Sicherheitskopie wiederherstellen.

Design, JavaScript-Logik und versteckte Kampagnenfunktionen bleiben bei normaler Pflege unangetastet. Rechtstexte stehen in `impressum.html` und `datenschutz.html`.
