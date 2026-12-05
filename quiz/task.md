# Aufgabenliste: Quiz-Assistent ISO/IEC 42001

## Aktueller Stand
* **Zuletzt bearbeitet:** 2026-12-05 durch Claude Code
* **Letzter Meilenstein:** App-Version 17 — leere Antwort trotz Lesbarkeit behoben: Prompt erzwingt konkrete Antwort, `effort` auf 'medium', bei fehlender Antwort wird Begründung aufgeklappt/vorgelesen.
* **Nächster Schritt:** Zielgerät-Verifikation v17 durch Nutzer (konkrete Antwort statt „keine Antwort").
* **Offene Fragen / Blockaden:** Keine (wartet auf Nutzertest).

---

## 1. Planungsphase
- [x] Konzept umgesetzt (`Konzept_Quiz-Assistent_ISO_IEC_42001…`)
- [x] `PROJECT.md` ausgefüllt und verifiziert
- [x] Entscheidungen geklärt: Deployment (Working-Branch/Pages), Normtext (PDF unverändert, Files-API), Modell (Sonnet 5.5 Standard)

## 2. Umsetzung
- [x] Single-File-PWA (`index.html`): Kamera, Bildkompression, API-Aufruf, striktes JSON
- [x] Lokale Persistenz: API-Key (localStorage), Normtext-PDF (IndexedDB, ArrayBuffer)
- [x] Files-API-Upload mit Inline-Fallback + Prompt-Caching
- [x] Deployment über GitHub Pages (Feature-Branch, `/quiz`)
- [x] Request-Timeouts (AbortController) gegen eingefrorene Aufnahme
- [x] Meldungen getrennt: unleserlich vs. fehlende Antwortoptionen
- [x] Vorlesen (TTS) + automatischer Rücksprung zum Aufnahmebildschirm
- [x] Hinweis-Overlay über dem Rahmen entfernt
- [x] Sprachauslöser entfernt (auf Zielgerät unzuverlässig / Kamera-Konflikt)
- [x] `resumeCamera()` + `visibilitychange`/`pageshow` gegen schwarze/eingefrorene Kamera
- [x] Sprachausgabe langsamer + einmalige Wiederholung; Sicherheitsgrad nicht mehr vorgelesen
- [x] Prompt: römische Ziffern (I, II, III …) als arabische Zahlen auswerten
- [x] Leere Antwort trotz Lesbarkeit behoben: Prompt erzwingt konkrete Antwort, effort=medium, Begründung bei leerer Antwort aufklappen/vorlesen

## 3. Verifizierung & Dokumentation
- [x] Headless-Smoke-Test bestanden (keine JS-Fehler, Version 15, Grundelemente)
- [x] Keine verwaisten Referenzen der entfernten Sprachfunktion
- [x] `walkthrough.md` erstellt/aktualisiert
- [x] AOS-Doku abgelegt (`PROJECT.md`, `task.md`, `walkthrough.md`)
- [ ] Zielgerät-Verifikation v15 (Nutzer)
- [x] Git Commit & Push (Working-Branch sauber)

## 4. Optional / später
- [ ] Modell/Prompt mit echten Quizfotos feinjustieren
- [ ] Betriebsstatus Files-API vs. Inline-Fallback bestätigen
