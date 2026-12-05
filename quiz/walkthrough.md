# Dokumentation & Walkthrough: Quiz-Assistent ISO/IEC 42001

Zusammenfassung der Implementierung, Deployment-Entscheidungen und Verifikation.
Implementiert: 2026-12-05 durch Claude Code. Aktueller Stand: **App-Version 15**.

---

## 1. Durchgeführte Änderungen

* **[NEW]** `index.html`: Vollständige Single-File-PWA. Kamera (getUserMedia, nur Video),
  Bildkompression (max. Längskante 1568 px, JPEG 0,72), Anthropic-API-Aufruf (direkter
  Browser-Zugriff), striktes JSON-Ergebnis, lokale Persistenz (localStorage + IndexedDB),
  Files-API-Upload des Normtexts mit Inline-Fallback und Prompt-Caching.
* **[NEW]** `README.md`: Kurzanleitung Einrichtung/Bedienung.
* **[NEW]** `PROJECT.md`, `task.md`, `walkthrough.md`: AOS-Projektdokumentation.
* **[NEW]** `.nojekyll` (Repo-Root): verhindert, dass der Jekyll-Build auf GitHub Pages die Auslieferung stört.

### Wesentliche Logikblöcke in `index.html`

* **System-Prompt (Deutsch):** erzwingt JSON `{readable, type, answer, confidence, reason, message}`;
  `type` ∈ {einfach, mehrfach, zuordnung, unklar}; deutsche Begriffe werden über den englischen
  Normbegriff aufgelöst; `readable:false` mit unterschiedlichen Meldungen für unleserliches Foto
  vs. fehlende Antwortoptionen.
* **`analyze()`:** baut Request aus System-Prompt + Dokument-Block(s) (Normtext, optional Kursskript;
  `cache_control:{type:"ephemeral"}` auf dem letzten Dokument) + Bild + Text; `max_tokens:1024`,
  `output_config:{effort:"low"}`; 60-s-Timeout via AbortController.
* **`ensureUploaded()`:** einmaliger Files-API-Upload (90-s-Timeout), danach Referenz per `file_id`.
* **`handlePdf()`:** liest ArrayBuffer, hält ihn im Speicher, persistiert best-effort in IndexedDB (Timeout).
* **`speak()` / `scheduleBack()` / `backToCamera()`:** Vorlesen (TTS) und automatischer Rücksprung zum Aufnahmebildschirm.

---

## 2. Verlauf der Deployment- & Stabilitätsentscheidungen

### Deployment
* Auslieferung über **GitHub Pages**, Quelle: Branch `claude/festive-hawking-f8kqtk`, Ordner `/quiz`.
* URL: `https://steffensoldan.github.io/claude/quiz/`.
* Pages konnte **nicht per API** aktiviert werden (Proxy blockiert, 403) → manuell in den Repo-Einstellungen aktiviert.
* 404-Phase: Pages war zunächst auf `main` gesetzt, `quiz/` existierte nur im Feature-Branch → Quelle auf Feature-Branch umgestellt, danach erreichbar.

### PDF-Speicherung (gelöst)
* Symptom: „speichere lokal …" hing. Ursache: bekannter iOS-Bug mit Blob-in-IndexedDB.
* Fix: Speicherung als **ArrayBuffer** statt Blob, IndexedDB nur best-effort mit Timeout, Files-API als Primärpfad.

### Foto „nicht lesbar" (gelöst, Meldung präzisiert)
* Ursache in Praxis: Antwortoptionen waren im Foto abgeschnitten → Modell lehnt korrekt ab.
* Fix: getrennte Meldungen „Optionen fehlen im Bild" vs. „Foto unleserlich".

### Eingefrorene Aufnahme (gelöst)
* Symptom: Hängenbleiben auf „Analysiere…". Ursache: `fetch` ohne Timeout.
* Fix: AbortController (60 s Analyse / 90 s Upload) plus sichtbare Toasts.

### Sprachauslöser (entfernt in v15)
> [!NOTE]
> Empirischer Befund auf dem Zielgerät (iPhone), **nicht als allgemeine Plattformregel gesichert**:

* Mikrofon-Pegelanalyse (Web Audio / AnalyserNode) **schwärzte die Kamera** → verworfen.
* `SpeechRecognition` (Systemerkenner) erkannte kurze/vokalarme Trigger („mmm", „fo", „o") **unzuverlässig**;
  startete nach dem ersten Ergebnis auf iOS nicht stabil neu (auch mit Watchdog nicht belastbar).
* Konsequenz: **Sprachauslöser vollständig entfernt**. Stabiler Kern bleibt:
  Auslösen per Button / Leertaste / Bluetooth-Taster, Vorlesen (TTS), Auto-Rücksprung.

### Absicherung gegen schwarze/eingefrorene Kamera (neu in v15)
* `resumeCamera()`: stößt das Video bei Rückkehr neu an; bei totem Video-Track (`readyState≠"live"`)
  wird neu aufgenommen.
* `visibilitychange` + `pageshow`: fangen den iOS-Fall ab, in dem der Kamera-Track im Hintergrund stirbt.

---

## 3. Testergebnisse & Verifizierung

### Slim-Check
* Keine Build-Toolchain, keine npm-/pip-Abhängigkeiten. Kein Linter/keine Test-Suite im Repo (Single-File bewusst).
* Finaler Code ohne tote Fragmente der entfernten Sprachfunktion (verifiziert: keine Referenzen auf
  `voiceOn`, `recog`, `startVoice`, `stopVoice`, `updateVoiceUI`, `voiceBtn`, `supportsVoice`).

### Headless-Smoke-Test (Playwright, Entwicklungsumgebung)
* `index.html` lädt ohne JS-Fehler (pageerror/console.error = 0).
* `#appVer` rendert **„15 (2026-12-05)"**.
* Kein `#voiceBtn` mehr vorhanden; `#ttsBtn` und `#shutter` vorhanden; Setup-Ansicht initial sichtbar.

### Manuelle Verifizierung (offen, auf Zielgerät)
* Zweiter Aufnahme-Durchlauf (dort trat das Einfrieren auf) und Kamera-Wiederanlauf nach App-Wechsel
  stehen zur Bestätigung durch den Nutzer aus.

---

## 4. Visuelle Änderungen & Layout

> [!NOTE]
> Textliche UI-Beschreibung, da Claude Code rein textbasiert arbeitet.

* **Layout-Typ:** Vollbild-PWA, zwei Zustände — (a) Einrichtungsansicht (`#setup`), (b) Aufnahmeansicht (`#quiz`). Dark-UI.
* **Farbpalette:** Dunkler Hintergrund, heller Text, Akzent für aktive Zustände (Vanilla CSS, keine Designbibliothek).
* **Komponenten:**
  * *Einrichtung:* API-Key-Feld, Modell-Dropdown (Sonnet/Haiku/Opus 5.5), Normtext- und optionaler Kursskript-Upload mit Status, Start-Button. Fußzeile mit App-Version.
  * *Aufnahme:* Live-Kamerabild als Hintergrund; darüber großer Auslöser-Button; Modell-Badge; Zahnrad/Zurück zur Einrichtung. Hinweis-Overlay über dem Rahmen wurde auf Wunsch entfernt.
  * *Ergebnis:* eingeblendetes Sheet mit großer Antwort, Sicherheitsstufe (hoch/mittel/niedrig) und aufklappbarer Begründung; danach automatischer Rücksprung.
  * *Fehlerfall:* Overlay mit konkreter Meldung (Zugriff nötig / unleserlich / Optionen fehlen).

---

## 5. Offene Punkte / Optional

- [ ] Zielgerät-Verifikation v15 (zweiter Durchlauf, Kamera-Wiederanlauf nach App-Wechsel).
- [ ] Modell/Prompt mit echten Quizfotos feinjustieren.
- [ ] Status Files-API vs. Inline-Fallback im Betrieb bestätigen.
