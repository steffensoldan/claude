# Quiz-Assistent · ISO/IEC 42001

Eine einzelne, serverlose PWA (`index.html`). Sie fotografiert eine Quizseite mit der
iPhone-Kamera, schickt das Bild zusammen mit dem Normtext an die Claude-API und zeigt
nur die Antwort (Buchstabe, Nummer oder Zuordnung) mit einem Sicherheitswert.

**Nur für unbewertete Selbstlernquizze** ohne Aufsicht gedacht.

## Einrichtung (einmalig)

1. Seite auf dem iPhone in **Safari** öffnen, über *Teilen → Zum Home-Bildschirm*
   hinzufügen, Kamerazugriff erlauben.
2. In der App (Zahnrad-/Einrichtungsansicht):
   - **API-Key** eintragen (privates Anthropic-Console-Konto, eigener Key mit
     Ausgabenlimit). Bleibt nur lokal im Browser (localStorage).
   - **Modell** wählen (Standard: Sonnet 5.5; umschaltbar auf Haiku 5.5 / Opus 5.5).
   - **Normtext (PDF)** laden: englische Originalfassung ISO/IEC 42001. Bleibt lokal
     (IndexedDB); wird einmalig über die Files-API hochgeladen, danach nur per `file_id`
     referenziert. Scheitert der Upload im Browser, wird das PDF pro Anfrage inline
     gesendet. Beides mit Prompt-Caching.
   - Optional: **Kursskript** als zweite Quelle.

## Bedienung

- Großer Auslöser auf dem Display, alternativ **Leertaste** (z. B. Bluetooth-Taster,
  der als Tastatur auftritt).
- Anzeige: Antwort groß · Sicherheit (hoch/mittel/niedrig) · aufklappbare Begründung.
- Unleserliches Foto → „Bitte neu aufnehmen“ statt Raten.

## Datenschutz / Sicherheit

- Key und Normtext liegen ausschließlich lokal auf dem Handy, nie im Code, nie im Repo.
- Die ausgelieferte Seite enthält nur Code.
- Normtext ist lizenziert: nur auf dem eigenen Gerät, keine Weitergabe.

## Technik

- Direkter Browser→API-Aufruf via Header `anthropic-dangerous-direct-browser-access`.
- Bild wird auf max. 1568 px Längskante skaliert und als JPEG (~0,72) komprimiert.
- Antwort als striktes JSON (readable, type, answer, confidence, reason, message).
