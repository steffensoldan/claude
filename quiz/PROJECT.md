# Quiz-Assistent · ISO/IEC 42001

**Status:** Produktiv (in Erprobung auf dem Zielgerät)
**Erstellt:** 2026-12-05
**Implementiert durch:** Claude Code
**Verantwortlicher Client:** Claude Code
**Lizenz:** privat / nicht spezifiziert (Normtext lizenziert, verbleibt nur auf dem Gerät)

Deklarative, tool-neutrale Projektbeschreibung als primärer Einstiegspunkt
(Wiederherstellbarkeit / Zero-Context-Start).

---

## 1. Übersicht & Stakeholder

* **Ziel:** Serverlose PWA für unbewertete Selbstlernquizze zu ISO/IEC 42001.
  Das iPhone fotografiert eine Quizseite, schickt Bild + Normtext an die
  Claude-API und zeigt nur die Antwort (Buchstabe / Nummer / Zuordnung) mit
  Sicherheitswert (hoch / mittel / niedrig) und aufklappbarer Ein-Zeilen-Begründung.
* **Maintainer / Bus-Faktor:** Repo-Inhaber (`steffensoldan/claude`).
* **Nutzungsgrenze:** Ausschließlich für unbewertete, unbeaufsichtigte Selbstlernquizze.

## 2. Technologie-Stack & Lauffähigkeit

* **Core:** Eine einzige Datei `index.html` (HTML + Vanilla JS + Vanilla CSS). Kein Build, kein Bundler.
* **Abhängigkeiten:** Keine npm-/pip-Pakete. Laufzeit-CDNs im Browser: Tailwind (CDN), React 19 (nur falls Preview-Teile genutzt — hier nicht zutreffend).
* **Externe API:** Anthropic Claude API, direkter Browser-Aufruf
  (`anthropic-dangerous-direct-browser-access: true`, `anthropic-version: 2023-06-01`).
* **Modell:** Standard `claude-sonnet-5-5`; umschaltbar auf `claude-haiku-5-5` / `claude-opus-5-5` (Dropdown in der App).
* **Persistenz (lokal, nur Gerät):** `localStorage` (Konfiguration, API-Key), `IndexedDB` (Normtext-PDF als ArrayBuffer).
* **Styling / UI:** Vanilla CSS, Dark-UI, kein Framework.

## 3. Setup- & Startbefehle (Zero-Context)

Kein Build und kein Paketmanager. Zwei Wege:

* **Lokal ansehen:** `index.html` im Browser öffnen (`file://`). Kamera/Secure-Context-Funktionen
  erfordern jedoch HTTPS → für den echten Betrieb Hosting nötig.
* **Betrieb (iPhone):** Über HTTPS ausliefern (GitHub Pages) und in Safari per
  *Teilen → Zum Home-Bildschirm* installieren.
  Aktuell aktiv: `https://steffensoldan.github.io/claude/quiz/` (Pages-Quelle:
  Branch `claude/festive-hawking-f8kqtk`, Ordner `/quiz`).
* **Headless-Smoke-Test (optional, Entwicklung):** Playwright-Skript lädt
  `index.html`, prüft `#appVer`, Grundelemente und JS-Fehlerfreiheit.
  Chromium ist in der Entwicklungsumgebung vorinstalliert (`require('playwright')`).
* **Linter / Test-Suite / Produktions-Build:** keine (Single-File, kein Toolchain).

## 4. Einmalige Einrichtung in der App

1. Seite in Safari öffnen, zum Home-Bildschirm hinzufügen, Kamerazugriff erlauben.
2. In der Einrichtungsansicht:
   * **API-Key** eintragen (privates Anthropic-Console-Konto, eigener Key mit Ausgabenlimit) — bleibt nur in `localStorage`.
   * **Modell** wählen (Standard: Sonnet 5.5).
   * **Normtext (PDF)** laden (englische Originalfassung ISO/IEC 42001) — bleibt in `IndexedDB`;
     einmaliger Upload über die Files-API, danach Referenz per `file_id`; bei Upload-Fehler Inline-Fallback. Prompt-Caching aktiv.
   * Optional: **Kursskript** als zweite Quelle.

## 5. Bedienung

* Auslösen: großer Button, **Leertaste** oder **Bluetooth-Taster** (als Tastatur erkannt).
* Ausgabe: Antwort groß · Sicherheit · aufklappbare Begründung · optionales Vorlesen (TTS).
* Nach der Antwort automatischer Rücksprung zum Aufnahmebildschirm.
* Unleserliches Foto oder fehlende Optionen → klare Rückmeldung statt Raten.

## 6. Verzeichnisse & Struktur

* `quiz/index.html` — die gesamte App (Single-File-PWA).
* `quiz/README.md` — Kurzanleitung Einrichtung/Bedienung.
* `quiz/PROJECT.md` — dieses Dokument (deklarativer Einstieg).
* `quiz/task.md` — Statusblock und Aufgabenliste.
* `quiz/walkthrough.md` — Änderungsnachweis.

## 7. Datenschutz / Sicherheit (bindend)

* **API-Key und Normtext liegen ausschließlich lokal auf dem Gerät** — nie im Code, nie im Repo, nie im Chat.
* Die ausgelieferte Seite enthält ausschließlich Code, keine Secrets.
* Normtext ist lizenziert: nur auf dem eigenen Gerät, keine Weitergabe.
* Entwicklung nur auf Branch `claude/festive-hawking-f8kqtk`; kein Push auf `main`, kein PR ohne ausdrückliche Freigabe.
