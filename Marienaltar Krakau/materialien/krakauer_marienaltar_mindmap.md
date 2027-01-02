{
  "title": "Materialprestige: Holz vs. Marmor am Krakauer Marienaltar",
  "version": "1.1",
  "description": "Hierarchische Mindmap-Struktur inklusive ausgebautem Paragone-Zweig und Literaturhinweisen.",
  "nodes": [
    {
      "id": "root",
      "label": "Materialprestige: Holz vs. Marmor",
      "level": 0
    },
    {
      "id": "krakau",
      "label": "Krakauer Marienaltar (1477–1489)",
      "level": 1
    },
    {
      "id": "linde",
      "label": "Lindenholz: Hinterschneidung & Expressivität",
      "level": 2
    },
    {
      "id": "eiche",
      "label": "Eiche: Tragwerk des Retabels",
      "level": 2
    },
    {
      "id": "polychromie",
      "label": "Fassung & Vergoldung als Wertträger",
      "level": 2
    },
    {
      "id": "oekonomie",
      "label": "Werkstatt, Auftrag & Kosten",
      "level": 1
    },
    {
      "id": "kosten",
      "label": "Honorar: 2.808 Florinen",
      "level": 2
    },
    {
      "id": "arbeitsteilung",
      "label": "Zunft- & Werkstattarbeitsteilung",
      "level": 2
    },
    {
      "id": "konservierung",
      "label": "Restaurierung & Rezeption",
      "level": 1
    },
    {
      "id": "paragone",
      "label": "Paragone & Kunsttheorie",
      "level": 1
    },
    {
      "id": "marmor_mythos",
      "label": "Marmor: Antike, Transluzenz, Import",
      "level": 2
    },
    {
      "id": "paragone_akteure",
      "label": "Positionen (Malerei vs. Skulptur)",
      "level": 2
    },
    {
      "id": "leonardo",
      "label": "Leonardo da Vinci: cosa mentale (Malerei)",
      "level": 3
    },
    {
      "id": "michelangelo",
      "label": "Michelangelo: levare aus dem Block (Skulptur)",
      "level": 3
    },
    {
      "id": "paragone_literatur",
      "label": "Literaturhinweise zum Paragone",
      "level": 2
    },
    {
      "id": "lit_primaer",
      "label": "Primärquellen (Quellentexte der Renaissance)",
      "level": 3
    },
    {
      "id": "lit_leonardo",
      "label": "Leonardo da Vinci: Trattato della pittura (Codex Urbinas)",
      "level": 4
    },
    {
      "id": "lit_varchi",
      "label": "Benedetto Varchi: Due lezzioni / Paragone-Umfrage (1547/1549)",
      "level": 4
    },
    {
      "id": "lit_vasari",
      "label": "Giorgio Vasari: Le Vite (Einleitungen & Proemio)",
      "level": 4
    },
    {
      "id": "lit_sekundaer",
      "label": "Sekundärliteratur & Anthologien",
      "level": 3
    },
    {
      "id": "lit_pfisterer",
      "label": "Ulrich Pfisterer: Quellentexte & Forschung zum Paragone",
      "level": 4
    },
    {
      "id": "lit_baxandall",
      "label": "Michael Baxandall: Die Kunst der Bildschnitzer (Nordalpine Perspektive)",
      "level": 4
    },
    {
      "id": "lit_sello",
      "label": "Gottfried Sello: Veit Stoß (1988)",
      "level": 4
    }
  ],
  "edges": [
    {
      "from": "root",
      "to": "krakau"
    },
    {
      "from": "root",
      "to": "paragone"
    },
    {
      "from": "root",
      "to": "oekonomie"
    },
    {
      "from": "root",
      "to": "konservierung"
    },
    {
      "from": "krakau",
      "to": "linde"
    },
    {
      "from": "krakau",
      "to": "eiche"
    },
    {
      "from": "krakau",
      "to": "polychromie"
    },
    {
      "from": "oekonomie",
      "to": "krakau"
    },
    {
      "from": "oekonomie",
      "to": "kosten"
    },
    {
      "from": "oekonomie",
      "to": "arbeitsteilung"
    },
    {
      "from": "konservierung",
      "to": "krakau"
    },
    {
      "from": "paragone",
      "to": "marmor_mythos"
    },
    {
      "from": "paragone",
      "to": "paragone_akteure"
    },
    {
      "from": "paragone_akteure",
      "to": "leonardo"
    },
    {
      "from": "paragone_akteure",
      "to": "michelangelo"
    },
    {
      "from": "paragone",
      "to": "paragone_literatur"
    },
    {
      "from": "paragone_literatur",
      "to": "lit_primaer"
    },
    {
      "from": "paragone_literatur",
      "to": "lit_sekundaer"
    },
    {
      "from": "lit_primaer",
      "to": "lit_leonardo"
    },
    {
      "from": "lit_primaer",
      "to": "lit_varchi"
    },
    {
      "from": "lit_primaer",
      "to": "lit_vasari"
    },
    {
      "from": "lit_sekundaer",
      "to": "lit_pfisterer"
    },
    {
      "from": "lit_sekundaer",
      "to": "lit_baxandall"
    },
    {
      "from": "lit_sekundaer",
      "to": "lit_sello"
    }
  ]
}