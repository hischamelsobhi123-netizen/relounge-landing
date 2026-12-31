# Januar-Ergebnisseite (Typ-Test) – Übergabe

Stand 29.12.2026, abends. Zweig `januar-ergebnisseite`, Basis `master` 2620e5e. **Nicht live.** GitHub Pages veröffentlicht nur `master`.
Dieses Repo ist öffentlich: keine Kundendaten, Passwörter oder internen Links hineinschreiben.

## Kurz
Die Seite ist fertig gebaut. **Es fehlt nur noch die Portal-Adresse von Vincent.** Danach: eintragen, einmal echt durchtesten, Ramys Freigabe, Schalter an.

## Auftrag (PDF 383 vom 26.12., PDF 381 Fassung vom 28.12.)
- Weg: langes Video, Ergebnis als Text, alte Wege Kurs/Termin.
- Neu, von oben: „Dein Ergebnis ist fertig“ → Video T1 (Computer quer, Handy hochkant) → großer Knopf „Mein Zuhause öffnen“ → kleiner Knopf „Termin wählen“.
- Der große Knopf gibt Vorname, E-Mail, Muster und Herkunft ans Portal mit.
- Der Test nimmt `?von=workshop` an und gibt es an GoHighLevel und ans Zuhause weiter. Die Ergebnis-Seite ist für Workshop-Frauen dieselbe.
- Vor dem Live-Schalten am Handy und am Computer testen, dann Hischam und Vincent Bescheid geben.

## Live schalten (alles in `typ-test/loader.js`, ein Block)
1. `window.ZUHAUSE.url`: Portal-Adresse statt `''` eintragen (`window.ZUHAUSE_URL || 'https://…'`). Heißen Vincents Felder anders, `felder` und `herkunft` darunter anpassen.
2. `ZUHAUSE_SEITE = true`.
3. Ordner `januar-ergebnisseite` löschen, nach `master` mergen, pushen.

**Sicherung:** Ohne `https://`-Adresse bleibt der Schalter wirkungslos, alle sehen weiter Seite 1 und Seite 2. **Zurück:** `ZUHAUSE_SEITE = false`.

## Was gebaut ist
| Datei | Änderung |
|---|---|
| `typ-test/v6/danke-zuhause.html` | Neue Ergebnis-Seite. Liest Adresse, Feldnamen und Herkunft aus `window.ZUHAUSE`. |
| `typ-test/v6/media/t1-quer.mp4`, `t1-hoch.mp4` + `.jpg` | Video T1, Fassung „Alltag B, Untertitel groß“ (die in PDF 381 und 383 verlinkte). 40 Sekunden, je rund 7 MB statt 73 MB, Ton von −17 auf −14,7 LUFS. |
| `typ-test/loader.js` | Schalter, Portal-Block, Sicherung. Bei „an“ enden Seite 1, Seite 2 und der 50/50-Test. Merkt sich `?von=workshop`. Vorschau mit `?neu=1`. |
| `typ-test/v6/typ-test.html` | `typ_quelle` = `workshop` (wenn keine `utm_source`), dazu „\| Von: workshop“ in `typ_antworten`. Sechs Sätze passen sich an, wenn die neue Seite an ist. `seite_variante` geht dann als `-` mit, damit eine alte „2“ bei Wiederholerinnen überschrieben wird. |

## Offen
**Vincent**
1. Adresse, die der Knopf öffnet. Im öffentlichen Portal-Code gibt es am 29.12. noch keinen Zuhause-Bereich.
2. Feldnamen. Angenommen: `vorname`, `email`, `muster`, `von`.
3. Wert für die Herkunft: PDF 383 sagt `typ`, PDF 381 (neuer) sagt `typtest`. Eingebaut ist `typ`, für Workshop-Frauen `workshop`.
4. Muster kommt als `A`, `B`, `C`, `A-B`, `A-C`, `B-C`, `A-B-C` oder `OFFEN`. Was zeigt das Portal bei `OFFEN`?
5. Das Muster ist eine Gesundheitsangabe und steht mit der E-Mail offen im Link. Besser wäre: Das Portal liest das Muster aus GoHighLevel, der Link trägt nur eine Kennung.
6. Was passiert, wenn Vorname und E-Mail fehlen (Link auf einem anderen Gerät geöffnet)? Der Knopf öffnet das Portal dann nur mit `von`.

**Hischam / Ramy**
7. Ruft das Team nach dem Test weiter von sich aus an? Das Formular („für den Rückruf“) und eine FAQ-Antwort sagen das noch.
8. Mails und WhatsApps in GoHighLevel prüfen, sie können noch das alte Ergebnis ankündigen. Dabei prüfen, ob ein Ablauf an `seite_variante` hängt. Nicht angefasst.
9. Einmal echt am Handy durchmachen, mit Absenden: Kommen Vorname, E-Mail und Muster im Zuhause an?
10. Ramys Freigabe.

## Geprüft (lokal, 29.12.)
- Handy 375×812, kleines Fenster 360×560 (wie im Instagram-Browser, nachgestellt) und Computer 1366×768: Überschrift, Video und großer Knopf ohne Scrollen sichtbar, kein seitliches Rutschen. Nur im kleinen Fenster ist „Termin wählen“ unten angeschnitten.
- Beide Videos laufen, richtige Fassung je Gerät, Messung startet.
- Ohne `?neu=1` stehen auf der Testseite die alten Sätze.
- Fragebogen mit `?von=workshop` bis zum Formular durchgeklickt (nicht abgeschickt), alle Felder kommen richtig an.
- Knopf-Link mit Probe-Adresse: alle Angaben da, `von=workshop` nach dem Workshop-Test, kaputte E-Mail und GHL-Platzhalter werden weggelassen.
- Loader in elf Fällen, darunter „Schalter an ohne Adresse“ (bleibt beim Alten) und alte Mail-Links mit `s=2`.
- **Nicht geprüft:** echtes Absenden, echtes iPhone, Eingang im Portal.

## Vorschau starten
Im Hauptordner des Repos `python -m http.server 8767` starten, dann:
- `http://localhost:8767/januar-ergebnisseite/vorschau-test.html?neu=1&von=workshop`
- `http://localhost:8767/januar-ergebnisseite/vorschau-ergebnis.html?neu=1&first_name=Maria&email=maria@example.com&m=B-C`
- `http://localhost:8767/januar-ergebnisseite/vorschau-mit-probe-adresse.html?neu=1&m=A-B`

Die Testseite zeigt in der Vorschau ein Übungs-Formular: Es verschickt nichts und führt direkt zur Ergebnis-Seite. Das echte Formular kommt mit `&echt=1`. Es fragt am PC oft nach einer Cloudflare-Prüfung, legt einen echten Kontakt an und leitet auf die **Live**-Ergebnis-Seite weiter, solange der Schalter aus ist.

Nur zum Bauen: Den Ordner `januar-ergebnisseite` vor dem Merge nach `master` löschen.
