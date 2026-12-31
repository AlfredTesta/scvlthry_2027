# Conventional Commits – Übersicht der Typ-Angaben

Bei Commit-Nachrichten hat sich der Industriestandard **Conventional Commits** etabliert. Jede Commit-Nachricht beginnt mit einem festen **Typ-Kürzel**, gefolgt von einem Doppelpunkt und einer kurzen, prägnanten Beschreibung.

---

## 1. Die wichtigsten Commit-Typen

| Typ | Bedeutung | Beispiel |
| :--- | :--- | :--- |
| `feat` | **Feature:** Eine neue Funktion oder Fähigkeit wurde hinzugefügt. | `feat: Export als PDF-Datei hinzugefügt` |
| `fix` | **Bugfix:** Ein Fehler im Code oder Verhalten wurde behoben. | `fix: Absturz bei leerem Eingabefeld behoben` |
| `docs` | **Dokumentation:** Änderungen ausschließlich an Dokumentationen (z. B. `README.md`, Cheat-Sheets). | `docs: Git-Befehle im Cheat-Sheet ergänzt` |
| `style` | **Formatierung:** Rein optische Anpassungen ohne Logik-Änderung (Leerzeichen, Einrückungen, Semikolons). | `style: Einrückungen im Skript korrigiert` |
| `refactor` | **Umstrukturierung:** Code wurde verbessert oder umgebaut, ohne dass sich die Funktion ändert oder ein Bug behoben wird. | `refactor: Datenbankabfrage vereinfacht` |
| `perf` | **Performance:** Eine Änderung, die die Geschwindigkeit oder den Ressourcenverbrauch verbessert. | `perf: Ladezeit der Startseite halbiert` |
| `test` | **Tests:** Hinzufügen oder Korrigieren von automatisierten Tests. | `test: Unit-Test für Login-Funktion ergänzt` |
| `build` | **Build-System:** Änderungen am Build-Prozess oder an externen Abhängigkeiten (z. B. npm, pip, Docker). | `build: Python-Abhängigkeiten aktualisiert` |
| `ci` | **Continuous Integration:** Änderungen an CI/CD-Konfigurationsdateien (z. B. GitHub Actions, GitLab CI). | `ci: Automatischen Testlauf eingerichtet` |
| `chore` | **Wartung/Sonstiges:** Routineaufgaben, die keinen Programmcode betreffen (z. B. `.gitignore` anpassen). | `chore: .gitignore für Markdown-Dateien konfiguriert` |
| `revert` | **Rückgängig:** Macht einen früheren Commit wieder rückgängig. | `revert: feat: Export als PDF-Datei hinzugefügt` |

---

## 2. Aufbau & optionale Erweiterungen

Ein vollständiger Conventional Commit folgt diesem allgemeinen Schema:

```text
<typ>(<bereich>): <kurze beschreibung>
```

### Bereich / Scope (optional)
In runden Klammern direkt hinter dem Typ kannst du angeben, welcher Teil oder welches Modul des Projekts betroffen ist:
* `docs(git): Abschnitt zu Branches hinzugefügt`
* `fix(login): Passwort-Prüfung korrigiert`

### Breaking Changes (Wichtige, inkompatible Änderungen)
Wenn eine Änderung nicht abwärtskompatibel ist, setzt du ein Ausrufezeichen (`!`) vor den Doppelpunkt (und erläuterst die Änderung optional im Textkörper des Commits):
* `feat!: Konfigurationsformat auf YAML umgestellt`
* `refactor(api)!: Endpunkt-Struktur grundlegend geändert`
