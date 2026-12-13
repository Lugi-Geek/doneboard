# Doneboard

**Aufgaben erledigen. Notizen behalten.** · *Get things done. Keep your notes.*

Doneboard ist ein Obsidian-Plugin als Ersatz für Microsoft To Do: jede Aufgabe ist eine normale Markdown-Notiz mit YAML-Frontmatter. Läuft auf Mac, Windows, iPad/Android-Tablet und Smartphone.

> Stand: Version 0.3.0 (Phase 1 bis 3). Marke, Website-Entwurf und Marketing-Material in `brand/`, `website/` und `marketing/`.

![Doneboard: Mein Tag](marketing/screenshots/de/01-mein-tag-desktop-hell.png)

[English version below](#english)

## Funktionen (Phase 1)

- **Schnellerfassung**: Befehl und Ribbon-Symbol «Neue Aufgabe» – Titel, Liste, Fälligkeit, Priorität, Wichtig, Mein Tag, Wiederholung, Erinnerung.
- **Natürliche Datumseingabe** (Deutsch und Englisch): «morgen», «nächsten Freitag», «in 3 Tagen», «15.1.», «Ende Monat», «tomorrow», «next Friday», «in 2 weeks» … Datum im Titel wird erkannt («Anna anrufen morgen»).
- **Smart Lists**: Mein Tag · Wichtig · Geplant (gruppiert: Überfällig, Heute, Morgen, Diese Woche, Später) · Alle · Erledigt · pro Liste · optional «Mir zugewiesen».
- **Mein Tag** mit Vorschlägen (heute fällig, überfällig, von früher noch offen).
- **Abhaken** in allen Ansichten (setzt `status: done` und `completed`).
- **Wiederkehrende Aufgaben**: beim Abhaken entsteht automatisch die nächste Instanz (Schritte zurückgesetzt). Eingabe wie «jeden Montag», «werktags», «alle 2 Wochen», «monatlich am 15.», «jeden ersten Montag».
- **Listen verwalten**: anlegen, umbenennen (alle Aufgaben werden angepasst), Farbe, Symbol, Reihenfolge, löschen.
- **Import aus Microsoft To Do**: direkt über Microsoft Graph (Anmeldung mit Einmal-Code) oder aus einer Datei (JSON im Graph-Format, CSV mit Spaltenzuordnung). Doppelte Importe werden über `ms_todo_id` verhindert.
- Oberfläche vollständig **Deutsch (Schweizer Schreibweise) und Englisch**.

## Funktionen (Phase 2)

- **Projekte und Boards**: Befehl «Neues Projekt» legt eine Projekt-Notiz mit eingebettetem Kanban-Board an (native Bases-Datei `.base`, Spalten nach `status`). Karte verschieben = Status ändern.
- **Board «Meine Aufgaben»** über alle Projekte (mit Name in den Einstellungen: nur dir zugewiesene oder nicht zugewiesene Aufgaben).
- **Bases-Ansichten für alle Listen** (Tabelle + Board) per Befehl.
- **Zeitleiste**: 2 oder 6 Wochen, Balken von `start` (sonst `created`) bis `due`, Filter nach Liste. Auf dem Handy als einfache Liste pro Woche.
- **Zeiterfassung**: Timer pro Aufgabe (Statusleiste am Desktop, Leiste in der Aufgabenliste und Menü der Notiz auf dem Handy). Summe in `time_logged`, Einträge unter «## Zeiterfassung».
- **Automationen**: Regeln «Auslöser → Aktion» in den Einstellungen, z. B. erledigt seit 30 Tagen → ins Archiv, Status «waiting» → Tag `#waiting`, überfällig → wichtig. Laufen bei Statuswechsel, beim Start und stündlich. Standardmässig aus.
- **Berichte**: erledigte Aufgaben pro Woche/Monat, Zeit pro Projekt und Liste, Überfälliges. Export als Markdown-Notiz und CSV.
- **Statusspalten** frei wählbar (z. B. `open, in-progress, review, waiting, done`).

## Funktionen (Phase 3)

- **Erinnerungen**: Feld `reminder` (Schnellerfassung oder Menü «Erinnerung …»). Solange Obsidian offen ist, erscheint eine Meldung mit «Öffnen», «Erledigt» und «+10 Min.», am Desktop zusätzlich eine Systemmitteilung.
- **Kalender-Export (ICS)**: offene Aufgaben mit Fälligkeit oder Erinnerung als `.ics`-Datei im Vault, mit Weckern. In Outlook, Apple oder Google Kalender importieren oder abonnieren, damit das Handy auch bei geschlossener App erinnert. Einstellungen: ein/aus, Pfad, Wecker-Uhrzeit für fällige Aufgaben.
- **Zuweisen**: Feld `assigned`, Menü «Zuweisen …» mit bekannten Namen, «Mir zuweisen», Filter «Mir zugewiesen». Der Name steht in jeder Zeile.
- **Kommentare**: «Kommentar hinzufügen …» schreibt `- 2026-12-11 14:20 · ML: Text` in den Abschnitt «## Kommentare» (Kürzel aus den Einstellungen).
- **Wissensdatenbank**: Vorlagen «Wissensnotiz», «Besprechungsnotiz» und «Anleitung» im Vorlagenordner (auch mit dem Obsidian-Kernplugin «Vorlagen» nutzbar). Befehl «Neue Projektnotiz» legt eine Notiz im Projektordner an und verlinkt sie mit dem Projekt. Projekt-Notizen zeigen im Abschnitt «Wissen» alle zugehörigen Notizen.

## Installation

### Manuell
1. `main.js`, `manifest.json` und `styles.css` aus dem Release herunterladen.
2. In den Vault kopieren nach `<Vault>/.obsidian/plugins/doneboard/`.
3. Obsidian neu laden, unter **Einstellungen → Community-Plugins** «Doneboard» aktivieren.

### Mit BRAT (Beta-Tester)
1. Plugin «BRAT» installieren und aktivieren.
2. **BRAT → Add Beta plugin** → Adresse des Doneboard-Repositorys eingeben.
3. Doneboard unter **Community-Plugins** aktivieren.

### Aus dem Quellcode
```bash
npm install
npm run build      # erzeugt main.js
npm test           # Unit- und Integrationstests (Vitest)
```

Voraussetzung: Obsidian 1.14 oder neuer.

## Datenmodell

```yaml
---
type: task
title: "Offerte Müller AG erstellen"
status: open             # open | in-progress | waiting | done
list: "Kunden"
project: "[[Website Relaunch]]"
priority: high           # low | medium | high
important: true
my_day: 2026-12-11
due: 2026-12-15
reminder: 2026-12-14T09:00
recurrence: "FREQ=WEEKLY;BYDAY=MO"
tags: [kunde, offerte]
created: 2026-12-11T14:10
completed:
---

## Notizen
## Schritte
- [ ] Anforderungen klären
```

Feldnamen sind sprachneutral (Englisch), damit deutsch- und englischsprachige Personen denselben Vault nutzen können. Das Plugin erkennt Abschnitte in beiden Sprachen («## Schritte» / «## Steps»).

## Import aus Microsoft To Do (Direktimport)

Befehl **«Aus Microsoft To Do importieren»** → «Mit Microsoft anmelden» → den angezeigten Code auf der Microsoft-Seite eingeben und zustimmen. Das funktioniert mit privaten und geschäftlichen Microsoft-Konten. Doneboard verwendet dafür die öffentliche App «Doneboard» von Technik-Geek; du musst nichts registrieren.

**Eigene App (nur falls deine Firma fremde Apps sperrt):**

1. <https://entra.microsoft.com> → **App-Registrierungen → Neue Registrierung**, Kontotyp nach Bedarf, keine Umleitungs-URI.
2. **Authentifizierung → Öffentliche Clientflows zulassen: Ja**.
3. **API-Berechtigungen → Microsoft Graph → Delegiert → `Tasks.Read`**.
4. Die **Anwendungs-ID (Client-ID)** in Doneboard unter **Einstellungen → Import → Eigene Client-ID** eintragen.

Doneboard liest nur (Berechtigung `Tasks.Read`). Das Zugriffstoken bleibt nur im Arbeitsspeicher und wird nicht gespeichert. Es werden keine Daten an Dritte gesendet.

## Datenschutz

Doneboard arbeitet lokal. Netzwerkzugriffe gibt es nur beim freiwilligen Microsoft-To-Do-Import (login.microsoftonline.com, graph.microsoft.com).

---

## English

Doneboard is an Obsidian plugin that replaces Microsoft To Do. Every task is a plain Markdown note with YAML frontmatter, so Bases, search, links and sync work natively. Desktop and mobile.

**Features (phase 1):** quick add with natural-language dates in English and German, smart lists (My Day, Important, Planned, All, Completed, per list), My Day suggestions, completing from every view, recurring tasks (next instance on completion), list management (color, icon, rename, delete), import from Microsoft To Do via Microsoft Graph (device-code sign-in) or from JSON/CSV files, idempotent via `ms_todo_id`. Full German and English UI.

**Features (phase 2):** project Kanban boards (native Bases), personal board, timeline, time tracking with timer, rule-based automations, reports with Markdown/CSV export.

**Features (phase 3):** reminders as in-app notice (plus system notification on desktop), calendar export (`.ics` with alarms) so your phone reminds you even when Obsidian is closed, assignment with "Assign to me" and "Assigned to me", comments with initials, knowledge base templates and project notes listed in the project.

**Install:** copy `main.js`, `manifest.json`, `styles.css` into `<Vault>/.obsidian/plugins/doneboard/` and enable the plugin, or use BRAT. Requires Obsidian 1.14+.

**Direct import:** command "Import from Microsoft To Do" → sign in with the shown code. Works with personal and work accounts via the public "Doneboard" app; no own app registration needed (optional own client ID in the settings if your organisation blocks third-party apps).

**Privacy:** local only. Network access only during the optional Microsoft To Do import.

## Lizenz / License

MIT, siehe / see [LICENSE](LICENSE).
