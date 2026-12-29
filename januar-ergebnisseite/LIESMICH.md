# Januar-Ergebnisseite (Typ-Test) – Übergabe

Stand 29.12.2026. Zweig `januar-ergebnisseite`, Basis `master` 2620e5e. **Nicht live.** GitHub Pages veröffentlicht nur `master`.
Dieses Repo ist öffentlich: keine Kundendaten, Passwörter oder internen Links hineinschreiben.

## Auftrag (PDF 383)
- Weg: langes Video, Ergebnis als Text, alte Wege Kurs/Termin.
- Neu, von oben: „Dein Ergebnis ist fertig“ → Video T1 (Computer quer, Handy hochkant) → großer Knopf „Mein Zuhause öffnen“ → kleiner Knopf „Termin wählen“.
- Der große Knopf gibt Vorname, E-Mail, Muster und `von=typ` ans Portal mit.
- Der Test nimmt `?von=workshop` an und gibt es an GoHighLevel und ans Zuhause weiter.
- Vor dem Live-Schalten am Handy und am Computer testen, dann Hischam und Vincent Bescheid geben.

## Was gebaut ist
| Datei | Änderung |
|---|---|
| `typ-test/v6/danke-zuhause.html` | Neue Ergebnis-Seite. Oben im Skript: `ZUHAUSE_URL` (leer), `FELDER` (Feldnamen, angenommen), `MEDIA`. |
| `typ-test/loader.js` | Schalter `ZUHAUSE_SEITE = false`. Bei `true` sehen alle die neue Seite, Seite 1, Seite 2 und der 50/50-Test enden. Merkt sich `?von=workshop`. Vorschau mit `?neu=1`. |
| `typ-test/v6/typ-test.html` | `typ_quelle` = `workshop` (wenn keine `utm_source`), dazu „\| Von: workshop“ in `typ_antworten`. Vier Sätze zum Ergebnis passen sich an, wenn die neue Seite an ist. |

Bei Workshop-Frauen geht `von=workshop` statt `von=typ` ans Portal (Annahme, Vincent fragen).

## Offen
1. Videos T1 fehlen. Verkleinern (Originale je über 70 MB) und ablegen als `typ-test/v6/media/t1-quer.mp4`, `t1-hoch.mp4`, dazu Vorschaubilder `t1-quer.jpg`, `t1-hoch.jpg`.
2. Von Vincent: Portal-Adresse und Feldnamen → `ZUHAUSE_URL` und `FELDER` eintragen.
3. Mit Vincent klären: Schreibweise der Mischungen (jetzt `A-B`, `A-C`, `B-C`, `A-B-C`), was bei `OFFEN` passiert, `von` bei Workshop-Frauen, Anmeldung ohne Passwort (sagt das Video), E-Mail und Muster möglichst nicht offen im Link.
4. Klären: Ruft das Team nach dem Test weiter von sich aus an? Formular („für den Rückruf“) und FAQ der Testseite sprechen noch davon.
5. Mails und WhatsApps in GoHighLevel prüfen, sie können noch das alte Ergebnis oder einen Anruf ankündigen. Nicht angefasst.
6. Echter Durchlauf mit Absenden: kommen Vorname und E-Mail nach der Weiterleitung auf der Ergebnis-Seite an?
7. Ramys Freigabe, dann `ZUHAUSE_SEITE = true`, nach `master` mergen und pushen.

## Geprüft (lokal, 29.12.)
Handy 375×812 und Computer 1366×768: beide Knöpfe ohne Scrollen sichtbar. Fragebogen bis zum Formular durchgeklickt (nicht abgeschickt), Kennung kommt an. Knopf-Link mit Probe-Adresse richtig. Ohne `?neu=1` laufen Seite 1 und Seite 2 weiter.

## Vorschau starten
Im Hauptordner des Repos `python -m http.server 8767` starten, dann:
- `http://localhost:8767/januar-ergebnisseite/vorschau-test.html?neu=1&von=workshop`
- `http://localhost:8767/januar-ergebnisseite/vorschau-ergebnis.html?neu=1&first_name=Maria&email=maria@example.com&m=B-C`
- `http://localhost:8767/januar-ergebnisseite/vorschau-mit-probe-adresse.html?neu=1&m=A-B`

Nur zum Bauen: Den Ordner `januar-ergebnisseite` vor dem Merge nach `master` löschen.
