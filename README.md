# Workout Plan – Standalone iOS PWA

Eine eigenständige, zu 100 % lokale **Progressive Web App (PWA)** zum Tracken von Trainingsplänen, Satzgewichten, Pausenzeiten und Trainingshistorie – optimiert für das **iPhone 15** im Vollbildmodus (`display: standalone`).

* **100 % kostenlos & unabhängig:** Kein Backend, kein Account, kein Abo, keine externen Frameworks.
* **100 % lokal & privat:** Alle Trainingspläne, Einstellungen und Tagebucheinträge liegen lokal im Gerätespeicher (`localStorage`).
* **100 % offline-fähig:** Startet dank Service Worker (`sw.js`) selbst im Flugmodus oder in Gyms ohne Empfang.

---

## 📁 Dateien im Repository

| Datei | Beschreibung |
| :--- | :--- |
| `index.html` | Die komplette Applikation (HTML, CSS, JavaScript und eingebettetes 24-Bit-RGB App-Icon in einer einzigen Datei). |
| `sw.js` | Optionaler Service Worker für den vollständigen Offline-Start im Flugmodus (kann jederzeit aus der App unter **Settings → Get sw.js File** exportiert werden). |
| `README.md` | Projektdokumentation, Installations-/Update-Anleitung und technische Spezifikation für künftige Weiterentwicklungen. |

---

## 📲 Installation auf dem iPhone 15

1. **GitHub Pages öffnen:** Rufe die veröffentlichte GitHub-Pages-Adresse dieses Repositories in **Safari** auf dem iPhone auf.
2. **Zum Home-Bildschirm hinzufügen:** Tippe unten in der Safari-Leiste auf das **Teilen-Symbol** (Quadrat mit Pfeil nach oben) und wähle **Zum Home-Bildschirm** (*Add to Home Screen*).
3. **Als Vollbild-App starten:** Öffne die App über das rote Hantel-Icon auf deinem Home-Bildschirm. Sie läuft ohne Browser-Rahmen wie eine native iOS-App.

---

## ✨ Funktionsumfang

### 1. Plan (Trainingsplan & Gym-Versionen)
* **Mehrere Gyms:** Unterstützung verschiedener Gym-Versionen (vorinstalliert mit **PAG**). Beim Anlegen eines neuen Gyms (`+ Gym`) kann ein bestehender Plan als Vorlage kopiert werden.
* **Drag & Drop:** Sowohl die Reihenfolge der **Trainingstage** (*Chest*, *Back*, *Legs*) als auch die Reihenfolge der **Übungen** innerhalb eines Tages lassen sich direkt am Griff-Icon (`⋮⋮`) greifen und verschieben.
* **Übungsparameter:** Name, Sätze (`Sets`), Wiederholungen (`Reps`), Gewicht (`Weight in kg`) und Pausenzeit (`Rest Time in sec`, Standard für neue Übungen: `120 s`).

### 2. Diary (Trainingstagebuch & Kalender)
* **Monatskalender (`Mon`–`Sun`):** Zeigt alle absolvierten Trainingstage farblich hervorgehoben mit einem roten Punkt an.
* **Tages-Details mit Satz-Kreisen:** Beim Antippen eines Kalendertags werden alle Übungen inklusive allgemeiner Trainingsnotiz (`Workout Note`), Übungskommentaren und runden **Satz-Kreisen** mit der geschafften Wiederholungszahl angezeigt (inkl. abweichendem Satzgewicht unter dem Kreis, falls vorhanden).
* **Nachtragen & Bearbeiten:** Über `+ Log Past` lassen sich vergangene Trainings für beliebige Kalendertage nachtragen (automatisch vorbefüllt aus dem gewählten Gym-Plan). Bestehende Einträge können jederzeit über `Edit` angepasst oder über `Delete` gelöscht werden.

### 3. Workout (Aktives Training im StrongLifts-Stil)
* **Startbildschirm (`Today's Workout`):** Einzeilige `GYM`-Auswahl, Liste der Trainingstage (der am längsten zurückliegende Tag erhält automatisch das Badge `Recommended`) und Vorschau der `Exercises`.
* **Kopfbereich im aktiven Training:** Zeigt den aktuellen Trainingstag und das Gym-Badge links sowie rechts das **Notizblock-Icon** (für die allgemeine `Workout Note` der Einheit) und `Cancel Workout`.
* **Gemeinsamer Übungsblock:** Alle Übungen liegen übersichtlich in einer gemeinsamen Karte, getrennt durch horizontale Linien:
  * **Kopfzeile pro Übung:** Links der Übungsname (ggf. mit Badge `Spontaneous` oder `Swapped`), rechts mit Punkten getrennt `Sets×Reps · Weight kg · Rest min` (z. B. `3×10 · 120 kg · 2:00 min`).
  * **Inline „Last time“-Zeile:** Zeigt das letzte Ergebnis exakt für diese Übungs-ID in derselben Zeile inkl. letztem Kommentar in Anführungszeichen (z. B. `Last time (May 12): 120 kg · 10 / 10 / 10 · "felt solid"`).
  * **Runde Satz-Kreise:**
    * **1× kurz tippen:** Satz wird rot markiert (mit Ziel-Wdh.) und startet – sofern aktiviert – den Count-Up-Pausentimer.
    * **Weiteres kurzes Tippen:** Reduziert die Wiederholungszahl jeweils um `−1` bis `0` und springt danach wieder auf die Ziel-Wdh.
    * **Langes Drücken (Long-Press, ~450 ms):** Öffnet ein Modal zur freien Eingabe der Wiederholungen (auch größer als Ziel), für ein **satzspezifisches Gewicht** (inkl. Schnell-Buttons `−2.5`, `−1.25`, `+1.25`, `+2.5`, `+5 kg`) oder zum Zurücksetzen des Satzes (`Reset Set`).
    * **`+`-Kreis:** Fügt spontan einen Zusatzsatz für heute hinzu.
* **Übungs-Einstellungen (Tippen auf Übungs-Header):**
  * Übersichtliches 2×2-Raster für **Sets**, **Target Reps**, **Weight (kg)** und **Rest Time (sec)**.
  * Checkbox **`Save to plan (PAG)`**, um spontane Änderungen direkt dauerhaft in den Trainingsplan dieses Gyms zu übernehmen.
  * Kommentarfeld **`Comment / note for today`**.
  * Button **`Swap Exercise for today`**, um eine Übung bei besetztem Gerät nur für heute durch eine Alternative zu ersetzen.
  * Kompakte Text-Historie **`History (last 5 sessions)`** (getrennt nach interner Übungs-ID).
* **Spontane Zusatzübung:** Über `Add Spontaneous Exercise` lassen sich zusätzliche Übungen nur für das heutige Training ergänzen.
* **Schwebender Pausen-Timer:** Zählt ab Satzende per `Date.now()`-Zeitstempel hoch (läuft auch bei gesperrtem iPhone-Display exakt weiter) und spielt bei Erreichen der Zielpause optional einen dezenten Web-Audio-Ton ab.
* **Workout beenden & Gym-spezifische Progression:**
  * Wurde noch kein Satz abgehakt (`0 completed sets`), öffnet `Finish & Save Workout` automatisch den Abbrechen-Dialog statt ein leeres Training zu speichern.
  * Andernfalls öffnet sich der Abschluss-Dialog mit der **Progressions-Abfrage pro Übung** (standardmäßig immer auf `Same` voreingestellt; wählbar zwischen `Same`, `+ Weight` inkl. `+1.25 / +2.5 / +5 kg` Schnellwahl und `+ Reps` mit Live-Vorschau für das nächste Mal in diesem Gym).

### 4. Settings (Einstellungen & Datensicherung)
* **Appearance:** Umschalter zwischen **Dark** (OLED-Schwarz `#000000` mit roten Akzenten `#dc2626`) und **Light**.
* **Workout & Timer:**
  * `Auto-Start Rest Timer` (Ein/Aus)
  * `Keep Display Awake` (Screen Wake Lock während eines aktiven Trainings)
  * `Rest-End Sound` (Dezenter Signalton über Web Audio API, unterbricht keine Hintergrundmusik)
* **Data Backup (JSON):**
  * `Export Backup` (Datei-Download oder JSON in die Zwischenablage kopieren) inkl. Anzeige des letzten Backup-Datums und dezenter Erinnerung nach 14 Tagen.
  * `Import Backup` mit automatischer **Live-Vorschau** (Anzahl Gyms, Trainingstage, Übungen und gespeicherte Workouts) vor dem Überschreiben.
* **Offline Cache (GitHub Pages):** Live-Status des Service Workers und `Get sw.js File` zum Herunterladen/Kopieren der `sw.js`.

---

## 🔄 App aktualisieren (ohne Datenverlust)

Da Code (`index.html` auf GitHub) und Trainingsdaten (`localStorage` im iPhone) technisch getrennt sind, bleiben alle gespeicherten Trainings bei einem Update erhalten:

1. **Optionales Sicherheits-Backup:** In der App auf dem iPhone unter **Settings → Export Backup** kurz die aktuelle `.json`-Datei sichern.
2. **Code auf GitHub ersetzen:** Die neue `index.html` in dieses GitHub-Repository hochladen und mit **Commit changes** bestätigen.
3. **App neu starten:** Nach 1–2 Minuten die App auf dem iPhone einmal komplett schließen (nach oben wegwischen) und bei aktiver Internetverbindung neu öffnen.

> **Wichtig unter iOS:** Lösche niemals das App-Icon vom iPhone-Home-Bildschirm, ohne vorher unter **Settings → Export Backup** ein JSON-Backup gespeichert zu haben, da iOS beim Entfernen eines Home-Bildschirm-Icons auch dessen lokalen Speicher bereinigt.

---

## 🤖 Technischer Kontext für KI-Weiterentwicklung (Handover)

Wenn du diese App in einem neuen KI-Chat weiterentwickeln möchtest, lade einfach **diese `README.md`** zusammen mit deiner aktuellen **`index.html`** hoch und nutze folgenden Prompt:

> *„Hier sind meine `README.md` und meine aktuelle `index.html`. Bitte behalte die Single-File-Architektur, das englische UI, das Design und vor allem den `localStorage`-Key `'trainingsplan_pwa_data_v1'` sowie das Datenmodell strikt bei. Ich möchte folgende Änderung umsetzen: [DEIN WUNSCH]“*

### Zentrale technische Leitplanken
* **Single-File-Architektur:** Gesamte App in einer einzigen `index.html` (Vanilla HTML/CSS/JS, keine externen CDNs oder Build-Schritte).
* **Unveränderlicher Storage-Key:** `const STORAGE_KEY = 'trainingsplan_pwa_data_v1';` darf niemals umbenannt werden, damit bestehende iPhone-Daten erhalten bleiben.
* **Abwärtskompatibles Datenmodell:**
  * `gyms`: `[ { id, name } ]`
  * `days`: `[ { id, name } ]`
  * `plans[gymId][dayId]`: `[ { id, name, sets, reps, weight, restSec } ]`
  * `activeWorkout`: `{ id, dateISO, startedAt, gymId, gymName, dayId, dayName, sessionNote, exercises: [ { id, templateExId, name, targetReps, weight, restSec, comment, adHoc, swapped, sets: [ { done, reps, weight } ] } ] }`
  * `history`: Array abgeschlossener Workouts inkl. `finishedAt` und `sessionNote`.
  * `settings`: `{ theme, autoRestTimer, keepAwake, timerSound, lastBackupAt }` (Standard-Pausenzeit ist fest `DEFAULT_REST_SEC = 120`).
* **Vorinstallierter PAG 3er-Split (`createInitialState`):**
  * **Chest:** Bench Press (`1×4`, 120 s, 125 kg, ID `ex_bench_1x4`), Bench Press (`3×5`, 120 s, 115 kg, ID `ex_bench_3x5`), Overhead Press (`3×8`, 120 s, 60 kg), DB Incline Bench (`3×8`, 120 s, 60 kg), Butterfly (`3×12`, 90 s, 20 kg)
  * **Back:** Pull-Ups (`3×10`, 120 s, 0 kg), Row (`3×12`, 120 s, 85 kg), Lat Pulldown (`3×12`, 120 s, 80 kg), Bicep (`3×12`, 90 s, 25 kg), Tricep (`3×12`, 90 s, 35 kg)
  * **Legs:** Leg Press (`4×8`, 120 s, 275 kg), Romanian Deadlift (`3×10`, 120 s, 120 kg), Leg Extension (`3×12`, 90 s, 4 kg), Calves (`3×12`, 90 s, 140 kg)
* **Bewusste Design-Entscheidungen (Nicht einbauen):**
  * Keine Diagramme/Charts, kein Scheiben-Rechner (Plate Calculator), kein Aufwärmsätze-Rechner (Warm-up Calculator).
  * Keine Standard-Progressions-Felder im Plan-Editor (Progression wird ausschließlich am Ende des Workouts abgefragt).
  * Kein Default-Rest-Time-Slider in den Settings (fester Standardwert `120 s`).
