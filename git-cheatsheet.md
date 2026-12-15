# Git Cheat-Sheet – Die wichtigsten Befehle im Überblick

## 1. Repository einrichten & klonen
| Befehl mit Parametern | Erläuterung |
| :--- | :--- |
| `git init` | Erstellt im aktuellen Ordner ein neues, lokales Git-Repository (legt den versteckten `.git`-Ordner an). |
| `git clone <URL>` | Lädt ein bestehendes Repository (z. B. von GitHub) inklusive komplettem Verlauf auf deinen Rechner. |
| `git config --global user.name "<Name>"` | Legt deinen Namen fest, der bei allen deinen Commits als Autor gespeichert wird (`--global` gilt für alle Projekte auf deinem PC). |
| `git config --global user.email "<E-Mail>"` | Hinterlegt deine E-Mail-Adresse für deine Commits. |

## 2. Änderungen vormerken & speichern (Der Alltag)
| Befehl mit Parametern | Erläuterung |
| :--- | :--- |
| `git status` | Zeigt an, welche Dateien geändert, neu hinzugefügt oder für den nächsten Commit vorgemerkt sind. |
| `git add <Dateiname>` | Fügt eine einzelne Datei dem sogenannten *Staging-Bereich* hinzu (merkt sie für den nächsten Commit vor). |
| `git add .` | Merkt **alle** neuen und geänderten Dateien im aktuellen Verzeichnis (und Unterordnern) gleichzeitig vor. |
| `git commit -m "<Nachricht>"` | Speichert alle vorgemerkten Dateien dauerhaft als neuen Versionspunkt (Snapshot) im lokalen Repository. `-m` steht für *Message* (Nachricht). |
| `git commit -am "<Nachricht>"` | Kombiniert `add` und `commit` in einem Schritt: Speichert sofort alle Änderungen an bereits bekannten Dateien (ignoriert aber komplett neue Dateien). |
| `git restore <Dateiname>` | Verwirft ungespeicherte Änderungen in einer Datei und stellt den Stand des letzten Commits wieder her. |

## 3. Verlauf & Unterschiede prüfen
| Befehl mit Parametern | Erläuterung |
| :--- | :--- |
| `git log` | Listet alle bisherigen Commits chronologisch mit Autor, Datum, Nachricht und eindeutiger Commit-ID (Hash) auf. |
| `git log --oneline --graph` | Zeigt den Verlauf kompakt (eine Zeile pro Commit) und zeichnet Verzweigungen (Branches) als ASCII-Grafik. |
| `git diff` | Zeigt Zeile für Zeile genau an, was du seit dem letzten Commit an Dateien verändert hast. |

## 4. Branches (Entwicklungszweige) nutzen
| Befehl mit Parametern | Erläuterung |
| :--- | :--- |
| `git branch` | Listet alle vorhandenen lokalen Zweige auf und markiert mit `*`, auf welchem du dich gerade befindest. |
| `git switch -c <Branch-Name>` | Erstellt einen neuen Entwicklungszweig und wechselt direkt dorthin (modernere Alternative zu `git checkout -b`). |
| `git switch <Branch-Name>` | Wechselt zwischen bereits vorhandenen Branches hin und her. |
| `git merge <Branch-Name>` | Führt die Änderungen aus dem angegebenen Branch in deinen aktuell aktiven Branch zusammen. |

## 5. Mit Online-Repositories synchronisieren (z. B. GitHub/GitLab)
| Befehl mit Parametern | Erläuterung |
| :--- | :--- |
| `git remote add origin <URL>` | Verknüpft dein lokales Repository mit einem leeren Online-Repository unter dem Kurznamen `origin`. |
| `git push -u origin main` | Lädt deine lokalen Commits hoch. `-u` (*upstream*) verknüpft den lokalen `main`-Branch dauerhaft mit dem Server, sodass künftig ein kurzes `git push` reicht. |
| `git pull` | Lädt die neuesten Änderungen vom Server herunter und führt sie direkt mit deinem lokalen Stand zusammen. |
