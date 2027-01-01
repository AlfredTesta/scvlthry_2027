#!/usr/bin/env python3
"""Rendert json_mndmp_3.md als grafische Mindmap (JPG) – nur Python-Standardbibliothek."""

from __future__ import annotations

import json
import os
import re
import shutil
import subprocess
import sys
import tempfile
import textwrap
import tkinter as tk
from dataclasses import dataclass, field


# Farbskala für die 6 Hauptäste (Root = Dunkelblau)
ROOT_COLOR = "#1E293B"
BRANCH_COLORS = [
    "#1D4ED8",  # I.
    "#0F766E",  # II.
    "#B45309",  # III.
    "#6D28D9",  # IV.
    "#BE123C",  # V.
    "#475569",  # VI.
]


@dataclass
class NodeLayout:
    title: str
    question: str
    depth: int
    color: str
    children: list["NodeLayout"] = field(default_factory=list)
    x: float = 0.0
    y: float = 0.0
    width: float = 0.0
    height: float = 0.0
    lines: list[str] = field(default_factory=list)


def load_mindmap_json(path: str) -> dict:
    """Liest die JSON-Datei und entfernt versehentliche Copy-Paste-Zeilen."""
    with open(path, "r", encoding="utf-8") as f:
        raw = f.read()

    # Bekanntes Fragment vor section III bereinigen
    cleaned = re.sub(r"^\s*Verwende Code mit Vorsicht\.\s*$", "", raw, flags=re.MULTILINE)

    # Falls Markdown-Codefences enthalten sind, nur den JSON-Block extrahieren
    start = cleaned.find("{")
    end = cleaned.rfind("}")
    if start == -1 or end == -1:
        raise ValueError("Kein gültiges JSON-Objekt in der Datei gefunden.")

    return json.loads(cleaned[start : end + 1])


def build_tree(data: dict, depth: int = 0, color: str = ROOT_COLOR) -> NodeLayout:
    title = data.get("title", "").strip()
    question = data.get("question", "").strip()
    wrap_w = 28 if depth == 0 else (34 if depth == 1 else 38)
    lines = textwrap.wrap(title, width=wrap_w) or [title]

    node = NodeLayout(title=title, question=question, depth=depth, color=color, lines=lines)

    line_h = 18 if depth == 0 else (15 if depth == 1 else 14)
    pad_x = 18 if depth == 0 else 12
    pad_y = 12 if depth == 0 else 8
    max_chars = max(len(line) for line in lines)
    char_w = 8.4 if depth == 0 else (7.0 if depth == 1 else 6.4)

    node.width = max(170.0, max_chars * char_w + 2 * pad_x)
    node.height = len(lines) * line_h + 2 * pad_y

    children_raw = data.get("children", [])
    for idx, child_data in enumerate(children_raw):
        child_color = BRANCH_COLORS[idx % len(BRANCH_COLORS)] if depth == 0 else color
        node.children.append(build_tree(child_data, depth + 1, child_color))

    return node


def compute_subtree_height(node: NodeLayout, v_gap: float = 16.0) -> float:
    if not node.children:
        return node.height
    total = sum(compute_subtree_height(c, v_gap) for c in node.children)
    total += v_gap * (len(node.children) - 1)
    return max(node.height, total)


def assign_positions(
    node: NodeLayout, x: float, y_top: float, h_gap: float = 70.0, v_gap: float = 16.0
) -> float:
    """Weist jedem Knoten rekursiv seine (x, y)-Koordinate zu (Links-nach-Rechts-Baum)."""
    node.x = x
    if not node.children:
        node.y = y_top
        return node.height

    total_children_h = sum(compute_subtree_height(c, v_gap) for c in node.children)
    total_children_h += v_gap * (len(node.children) - 1)
    subtree_h = max(node.height, total_children_h)

    child_y = y_top + (subtree_h - total_children_h) / 2.0
    child_x = x + node.width + h_gap

    for child in node.children:
        ch = compute_subtree_height(child, v_gap)
        assign_positions(child, child_x, child_y, h_gap=h_gap, v_gap=v_gap)
        child_y += ch + v_gap

    # Elternknoten vertikal zentriert zwischen erstem und letztem Kind ausrichten
    first_cy = node.children[0].y + node.children[0].height / 2.0
    last_cy = node.children[-1].y + node.children[-1].height / 2.0
    node.y = (first_cy + last_cy) / 2.0 - node.height / 2.0
    return subtree_h


def get_bounds(node: NodeLayout) -> tuple[float, float]:
    max_x = node.x + node.width
    max_y = node.y + node.height
    for c in node.children:
        cx, cy = get_bounds(c)
        max_x = max(max_x, cx)
        max_y = max(max_y, cy)
    return max_x, max_y


def draw_rounded_rect(
    canvas: tk.Canvas, x1: float, y1: float, x2: float, y2: float, r: float, **kwargs
) -> None:
    points = [
        x1 + r, y1,
        x2 - r, y1,
        x2, y1,
        x2, y1 + r,
        x2, y2 - r,
        x2, y2,
        x2 - r, y2,
        x1 + r, y2,
        x1, y2,
        x1, y2 - r,
        x1, y1 + r,
        x1, y1,
    ]
    canvas.create_polygon(points, smooth=True, **kwargs)


def draw_tree(canvas: tk.Canvas, node: NodeLayout) -> None:
    # 1. Verbindungslinien zu den Kindern (kubische/geglättete Kurve)
    sx = node.x + node.width
    sy = node.y + node.height / 2.0
    for child in node.children:
        tx = child.x
        ty = child.y + child.height / 2.0
        mx1 = sx + (tx - sx) * 0.45
        mx2 = tx - (tx - sx) * 0.45
        canvas.create_line(
            sx, sy, mx1, sy, mx2, ty, tx, ty,
            smooth=True,
            width=2.6 if node.depth == 0 else 1.8,
            fill=child.color,
        )
        draw_tree(canvas, child)

    # 2. Knoten-Kasten
    if node.depth == 0:
        fill_col, outline_col, text_col = ROOT_COLOR, ROOT_COLOR, "#FFFFFF"
        font = ("DejaVu Sans", 11, "bold")
    elif node.depth == 1:
        fill_col, outline_col, text_col = node.color, node.color, "#FFFFFF"
        font = ("DejaVu Sans", 9, "bold")
    else:
        fill_col, outline_col, text_col = "#FFFFFF", node.color, "#0F172A"
        font = ("DejaVu Sans", 8, "normal")

    draw_rounded_rect(
        canvas,
        node.x,
        node.y,
        node.x + node.width,
        node.y + node.height,
        r=8,
        fill=fill_col,
        outline=outline_col,
        width=2 if node.depth <= 1 else 1.5,
    )

    text_str = "\n".join(node.lines)
    canvas.create_text(
        node.x + node.width / 2.0,
        node.y + node.height / 2.0,
        text=text_str,
        fill=text_col,
        font=font,
        justify="center",
    )


def convert_ps_to_jpg(ps_path: str, jpg_path: str, dpi: int = 150) -> None:
    """Konvertiert die Tkinter-PostScript-Ausgabe mittels Ghostscript in ein JPG."""
    gs = shutil.which("gs")
    if gs:
        cmd = [
            gs,
            "-dSAFER",
            "-dBATCH",
            "-dNOPAUSE",
            "-sDEVICE=jpeg",
            "-dJPEGQ=92",
            f"-r{dpi}",
            "-dEPSCrop",
            f"-sOutputFile={jpg_path}",
            ps_path,
        ]
        proc = subprocess.run(cmd, capture_output=True, text=True, check=False)
        if proc.returncode != 0:
            raise RuntimeError(f"Ghostscript-Fehler:\n{proc.stderr or proc.stdout}")
        return

    raise RuntimeError(
        "Ghostscript ('gs') wurde nicht gefunden. "
        "Unter Linux Mint installieren mit: sudo apt install ghostscript"
    )


def render_mindmap_to_jpg(input_path: str, output_jpg: str) -> None:
    data = load_mindmap_json(input_path)
    mm = data["mindmap"]
    root_node = build_tree(mm["root"])

    margin_x, margin_y = 50.0, 70.0
    assign_positions(root_node, x=margin_x, y_top=margin_y + 20.0, h_gap=70.0, v_gap=18.0)
    max_x, max_y = get_bounds(root_node)

    canvas_w = int(max_x + margin_x)
    canvas_h = int(max_y + margin_y)

    # Offscreen-Tkinter-Fenster erstellen
    tk_root = tk.Tk()
    tk_root.withdraw()

    canvas = tk.Canvas(tk_root, width=canvas_w, height=canvas_h, bg="#F8FAFC", highlightthickness=0)
    canvas.pack()

    # Kopftitel
    canvas.create_text(
        margin_x,
        34,
        text=mm.get("title", "Mindmap"),
        anchor="w",
        fill="#0F172A",
        font=("DejaVu Sans", 16, "bold"),
    )
    canvas.create_line(margin_x, 54, canvas_w - margin_x, 54, fill="#CBD5E1", width=1.5)

    draw_tree(canvas, root_node)
    canvas.update()

    with tempfile.NamedTemporaryFile(suffix=".ps", delete=False) as tmp:
        ps_path = tmp.name

    try:
        canvas.postscript(
            file=ps_path,
            colormode="color",
            x=0,
            y=0,
            width=canvas_w,
            height=canvas_h,
            pagewidth=canvas_w,
            pageheight=canvas_h,
        )
        convert_ps_to_jpg(ps_path, output_jpg, dpi=150)
    finally:
        tk_root.destroy()
        if os.path.exists(ps_path):
            os.remove(ps_path)


if __name__ == "__main__":
    src = sys.argv[1] if len(sys.argv) > 1 else "json_mndmp_3.md"
    dst = sys.argv[2] if len(sys.argv) > 2 else "krakauer_marienaltar_mindmap.jpg"

    render_mindmap_to_jpg(src, dst)
    print(f"Mindmap erfolgreich gespeichert unter: {dst}")

