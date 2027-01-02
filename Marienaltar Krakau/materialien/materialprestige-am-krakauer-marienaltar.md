Der Krakauer Marienaltar (1477–1489) von Veit Stoß ist im Streit um das Materialprestige kein Verlegenheitsbehelf, sondern ein Gegenbeweis gegen die italienische Rangordnung: **Holz** (Lindenholz für die Figuren, Eiche für den Aufbau) war dort kein billiger Ersatz für **Marmor**, sondern ein hochgradig funktionales, technisch anspruchsvolles Leitmedium.

---

### 1. Die Asymmetrie des Prestiges: Marmor als Diskurs, Holz als Praxis

In der kunsttheoretischen Debatte – vor allem im italienischen *paragone* – bezog Marmor sein Prestige aus drei Faktoren: antiker Legitimation, geographischer Seltenheit und der Illusion von Ewigkeit. Nördlich der Alpen funktionierte die Wertschöpfung anders. Dort entstand Prestige nicht aus der bloßen Rohstoffrente des Steins, sondern aus der **Kombination von Werkstoffbeherrschung, Polychromie und architektonischer Inszenierung**.

* **Lindenholz (Skulpturen):** Homogene Faserstruktur, geringe Spaltneigung, erlaubt tiefe Unterschneidungen, scharfe Faltengrate und dramatische Gestik – in Krakau bei rund 13 Metern Höhe und Figuren bis knapp drei Metern ein statischer wie ästhetischer Vorteil.
* **Eichenholz (Schrein und Konstruktion):** Tragfähigkeit für das monumentale Retabelgerüst (ca. 13 × 11 Meter) samt Flügelwerk und Gesprenge.
* **Fassung und Vergoldung:** Was aus der Distanz wie ein Triumph des Kostbaren wirkt, ist eine ökonomische Verschiebung: Das Prestige wandert vom Steinblock in Goldauflage, Pigmente und Werkstattarbeit. Für den Auftrag wurden 2.808 Florinen veranschlagt – eine Größenordnung, die das Werk sozialgeschichtlich jenseits jeder „Minderwertigkeit“ verortet.

| Dimension | Holz / Polychromie (Krakauer Marienaltar) | Marmor (Antiken- & Renaissance-Paradigma) |
| :--- | :--- | :--- |
| **Legitimationsquelle** | Handwerkliche Virtuosität, Fassung, Raumwirkung | Antike Kontinuität, Import-/Steinbruchprestige |
| **Statik im Retabel** | Geringeres Eigengewicht bei extremen Ausladungen | Hohe Lastkonzentration, Bruchgefahr bei Freiplastik |
| **Oberflächenlogik** | Farbschicht, Lüster, Vergoldung; Licht wird *gebrochen* | Transluzenz, Politur, Maserung; Licht wird *durchdrungen* |
| **Wahrnehmungsrisiko** | Vergänglichkeit, Schädlings-/Feuchteanfälligkeit, Übermalung | Kälte, Monochromie in schwach beleuchteten Chören |

---

### 2. Mindmap-Struktur (JSON) & JPG-Exportplan

Für die Weiterarbeit im Corpus (inklusive NotebookLM-Aufbereitung) folgt hier die hierarchische Knoten-Kanten-Struktur als JSON. **Hinweis zum Export:** Eine JPG-Datei wird hier nicht auf dem Datenträger erzeugt; der Export erfolgt nachgelagert über ein Skript (z. B. Graphviz/Python) oder manuell aus einem Mindmap-Tool.

```json
{
  "title": "Materialprestige: Holz vs. Marmor am Krakauer Marienaltar",
  "nodes": [
    { "id": "root", "label": "Materialprestige: Holz vs. Marmor" },
    { "id": "krakau", "label": "Krakauer Marienaltar (1477–1489)" },
    { "id": "paragone", "label": "Paragone & Kunsttheorie" },
    { "id": "oekonomie", "label": "Werkstatt, Auftrag & Kosten" },
    { "id": "konservierung", "label": "Restaurierung & Rezeption" },
    { "id": "linde", "label": "Lindenholz: Hinterschneidung & Expressivität" },
    { "id": "eiche", "label": "Eiche: Tragwerk des Retabels" },
    { "id": "marmor_mythos", "label": "Marmor: Antike, Transluzenz, Import" }
  ],
  "edges": [
    { "from": "root", "to": "krakau" },
    { "from": "root", "to": "paragone" },
    { "from": "root", "to": "oekonomie" },
    { "from": "root", "to": "konservierung" },
    { "from": "krakau", "to": "linde" },
    { "from": "krakau", "to": "eiche" },
    { "from": "paragone", "to": "marmor_mythos" },
    { "from": "oekonomie", "to": "krakau" },
    { "from": "konservierung", "to": "krakau" }
  ]
}
```

* **JPG-Rendering-Spezifikation:** Querformat (`16:9`, mind. 2400 px Breite), links-nach-rechts-Hierarchie, serifenlose Auszeichnungsschriften mit klaren Kantengewichten, gedeckte Palette (Schiefergrau, Warmweiß, gedämpftes Ocker/Gold als Akzent, kein Neonspektrum).

---

### 3. Arbeitsgliederung (Entwurf)

1. **Einleitung – Die Fiktion des universellen Steinprestiges:** Warum die Gleichung *Marmor = höher, Holz = niedriger* historisch kontingent ist. *(Primärquelle: Vertragliche/chronikalische Bauzeugnisse; Sekundärquelle: paragone*-Forschung.)
2. **Materialität in Krakau:** Lindenholz-Figuren, Eichenkonstruktion und die Rolle der Fassung im Chorgestühl-/Retabelraum.
3. **Ökonomie der Sichtbarkeit:** Vergütung (2.808 Florinen), Werkstattarbeitsteilung und die Verschiebung des Luxusbegriffs.
4. **Konservierung als Epistemologie:** Was die Restaurierungen (u. a. Nachkriegszeit und die 2021 abgeschlossene Konservierung) über die Materialgrenzen von Holz verraten.
5. **Kontroverse & Provenienz:** Trennung zwischen kunsthistorischem Konsens, Werkstattzuschreibungen und kriegs-/nachkriegszeitlichen Deutungen.

---

### 4. Literaturübersicht (mit Prüfhinweisen)

* **Monografien & Standardwerke:** Michael Baxandall, *Die Kunst der Bildschnitzer. Tilman Riemenschneider, Veit Stoß und ihre Zeitgenossen* (Grundlage für süddeutsche Lindenholz-Ästhetik und Marktlogik); Gottfried Sello, *Veit Stoß* (1988).
* **Kunsttheorie / Gattungsvergleich:** Literatur zum *paragone* (u. a. Ulrich Pfisterer / Quellenanthologien zu Renaissance-Debatten über Malerei und Skulptur).
* **Konservierung & Institutionelles:** Berichte und Dokumentationen zur Restaurierung des Krakauer Hochaltars (Abschluss der jüngsten Maßnahmen 2021; *Signatur-/Archivnummern und Seitenzahlen hier nicht verifiziert – bitte direkt im Bestand prüfen*).

---

### 5. NotebookLM-Korpusbaustein (Markdown)

```markdown
---
title: Materialprestige am Krakauer Marienaltar (Holz vs. Marmor)
author: Arbeitsnotiz (Krakauer-Marienaltar-Korpus)
date: 2027-01-01
provenance: Sekundär- und Vergleichslektüre (keine Autopsie-Signatur)
tags: [veit-stoss, krakau, materialprestige, lindenholz, paragone, skulptur]
---

Der Krakauer Marienaltar (1477–1489) zeigt, dass Materialprestige im späten 15. Jahrhundert
nicht allein an Steinbrüche oder antike Marmorrezeption gebunden war. Die Kombination aus
tragfähigem Eichenaufbau, fein bearbeitbaren Lindenholzfiguren und polychromer Fassung
erzeugte eine eigenständige repräsentative Autorität im sakralen Raum.
```
