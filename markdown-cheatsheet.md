# Markdown Cheat-Sheet – Die wichtigsten Formatierungscodes

Eine kompakte Übersicht der wichtigsten Markdown-Syntax-Elemente zur Textformatierung und Strukturierung von Dokumenten.

---

## 1. Überschriften
Überschriften werden durch Rauten (`#`) am Zeilenanfang erzeugt. Nach der Raute folgt immer ein Leerzeichen.

| Markdown-Syntax | Ergebnis / Bedeutung |
| :--- | :--- |
| `# Überschrift 1` | Hauptüberschrift (H1) |
| `## Überschrift 2` | Unterüberschrift (H2) |
| `### Überschrift 3` | Abschnittsüberschrift (H3) |
| `#### Überschrift 4` | Unterabschnittsüberschrift (H4) |

---

## 2. Textformatierung (Hervorhebungen)
| Markdown-Syntax | Ergebnis / Darstellung |
| :--- | :--- |
| `**Fetter Text**` oder `__Fetter Text__` | **Fetter Text** |
| `*Kursiver Text*` oder `_Kursiver Text_` | *Kursiver Text* |
| `***Fett und kursiv***` | ***Fett und kursiv*** |
| `~~Durchgestrichen~~` | ~~Durchgestrichen~~ |
| `` `Inline-Code` `` | `Inline-Code` (Schreibmaschinenschrift) |

---

## 3. Listen & Aufgabenlisten
### Ungeordnete Liste (Aufzählung)
Verwende `-`, `*` oder `+` gefolgt von einem Leerzeichen. Einrückungen (2 oder 4 Leerzeichen) erzeugen Unterpunkte.
```markdown
- Erster Punkt
- Zweiter Punkt
  - Unterpunkt A
  - Unterpunkt B
```

### Geordnete Liste (Nummerierung)
Verwende Zahlen mit einem Punkt (`1.`). Markdown nummeriert im Ergebnis automatisch fortlaufend.
```markdown
1. Erster Schritt
2. Zweiter Schritt
3. Dritter Schritt
```

### Aufgabenliste (Checkliste / Task List)
```markdown
- [x] Erledigte Aufgabe
- [ ] Offene Aufgabe
```

---

## 4. Links & Bilder
| Element | Markdown-Syntax |
| :--- | :--- |
| **Link mit Text** | `[Linktext](https://beispiel.de)` |
| **Link mit Titel (Tooltip)** | `[Linktext](https://beispiel.de "Titel beim Überfahren")` |
| **Automatischer Link** | `<https://beispiel.de>` |
| **Bild einbinden** | `![Alternativtext](pfad/zum/bild.png)` |
| **Verlinktes Bild** | `[![Alternativtext](bild.png)](https://beispiel.de)` |

---

## 5. Zitate & Trennlinien
### Zitat (Blockquote)
Ein `>` am Zeilenanfang erzeugt einen Zitatblock:
```markdown
> Dies ist ein Zitat.
> Es kann über mehrere Zeilen gehen.
```

### Horizontale Trennlinie
Drei oder mehr Bindestriche (`---`), Sternchen (`***`) oder Unterstriche (`___`) in einer eigenen Zeile erzeugen eine Trennlinie:
```markdown
---
```

---

## 6. Codeblöcke (Syntax-Highlighting)
Mehrzeilige Codeblöcke werden mit drei Backticks (`` ``` ``) umschlossen. Direkt nach den ersten drei Backticks kann die Programmiersprache angegeben werden, um farbige Hervorhebung zu aktivieren:

````markdown
```bash
git status
git commit -m "Dokumentation aktualisiert"
```
````

---

## 7. Tabellen
Spalten werden durch senkrechte Striche (`|`) getrennt. Die zweite Zeile definiert die Ausrichtung der Spalten (`:---` linksbündig, `:---:` zentriert, `---:` rechtsbündig):

```markdown
| Links | Zentriert | Rechts |
| :--- | :---: | ---: |
| Text | Text | 100 € |
| Beispiel | Mitte | 250 € |
```

---

## 8. Sonderzeichen maskieren (Escaping)
Wenn ein Markdown-Steuerzeichen (wie `*`, `#` oder `[`) als normales Textzeichen angezeigt werden soll, stelle einen Backslash (`\`) davor:

* `\*Kein kursiver Text\*` wird zu: \*Kein kursiver Text\*
* `\# Keine Überschrift` wird zu: \# Keine Überschrift
