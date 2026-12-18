<div align="center">

# 🔐 Escape Room

### Ein digitales Rätselspiel in Python – entwickelt als Maturaarbeit

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/GUI-Tkinter-FFB000)](https://docs.python.org/3/library/tkinter.html)
[![Pillow](https://img.shields.io/badge/Bilder-Pillow-8A2BE2)](https://python-pillow.org/)
![Level](https://img.shields.io/badge/Level-3-c0392b)

<img src="lvl1_bg.png" alt="Level 1 – der Raum mit den Türen" width="760">

*Hinweise entschlüsseln, Codes knacken, den richtigen Ausgang finden.*

</div>

---

## 📑 Inhalt

- [Über das Projekt](#-über-das-projekt)
- [Features](#-features)
- [Spielablauf](#-spielablauf)
- [Installation & Start](#-installation--start)
- [Steuerung](#-steuerung)
- [Technische Umsetzung](#-technische-umsetzung)
- [Projektstruktur](#-projektstruktur)
- [Lösungen (Spoiler)](#-lösungen-spoiler)
- [Autor](#-autor)

---

## 📖 Über das Projekt

Dieses Projekt ist ein **digitaler Escape Room**, den ich im Rahmen meiner **Maturaarbeit** in Python programmiert habe. Man spielt sich durch drei aufeinander aufbauende Level, entschlüsselt versteckte Hinweise, knackt Zahlencodes und muss am Ende den einzigen richtigen Ausgang finden.

Die Leitfrage der Arbeit lautet:

> *Wie kann ich einen digitalen Escape Room so programmieren, dass er technisch stabil und auch spielerisch ansprechend ist?*

Die ausführliche schriftliche Dokumentation mit Planung, Umsetzung, Testphase und Auswertung befindet sich in [`Dokumentation-escap_room.docx`](Dokumentation-escap_room.docx).

## ✨ Features

- 🚪 **Drei Level** mit eigener Atmosphäre und steigendem Schwierigkeitsgrad
- 🧠 **Abwechslungsreiche Rätsel** – Geheimschriften, NATO-Alphabet, Zahlenlogik, Geschichte und Allgemeinwissen
- 🔀 **Freie Wahl im letzten Level** – drei Wege, aber nur einer führt hinaus
- 🖱️ **Interaktive Spielwelt** – klickbare Türen, ein Tresor mit Tastenfeld und Archivschubladen
- 💬 **Direktes Feedback** über Pop-up-Fenster bei richtigen und falschen Eingaben
- 🛡️ **Fehlertolerant** – fehlt ein Bild, erscheint ein farbiger Ersatzhintergrund und das Spiel läuft weiter

## 🧩 Spielablauf

```mermaid
flowchart LR
    L1["🚪 Level 1<br/>Die Türen"] -->|4-stelliger Code| L2["🔐 Level 2<br/>Der Tresor"]
    L2 -->|8-stelliger Code| L3{"🧭 Level 3<br/>Wähle einen Weg"}
    L3 -->|links| A["📜 Archiv"]
    L3 -->|Mitte| B["📚 Bibliothek"]
    L3 -->|rechts| C["❌ Falsche Fakten"]
    A -->|gelöst, aber kein Ausgang| L3
    B -->|gelöst, aber kein Ausgang| L3
    C -->|falsch| L3
    C -->|richtig| E(["🎉 Entkommen!"])
```

### Level 1 – Die Türen

Man steht in einem düsteren Raum vor einer Reihe von Türen. Vier davon lassen sich anklicken und zeigen jeweils einen **verschlüsselten Hinweis**:

| Verschlüsselung | Beispiel |
|---|---|
| Buchstaben als Zahlen (A = 1 … Z = 26) | `4-9-5` → `DIE` |
| Handytastatur (Mehrfachtippen) | `2-3-3-444-33-777-33` → `ADDIERE` |
| Buchstabensalat | `dBile edn` → `Bilde den` |

Zusammen ergeben die Hinweise einen **vierstelligen Code**, der ins Eingabefeld eingetragen wird.

### Level 2 – Der Tresor

Ein Archivschrank mit beschrifteten Schubladen und ein Tresor mit Tastenfeld. Der Hinweis *„time decides the order and in the military order is important“* führt zur Lösung. Der Code wird direkt über die Tasten des Tresors eingegeben; mit **Clear** wird die Eingabe zurückgesetzt.

### Level 3 – Drei Wege

Drei Bereiche stehen zur Wahl und können in beliebiger Reihenfolge gespielt werden:

| Weg | Rätsel | Ergebnis |
|---|---|---|
| ⬅️ **Links – Archiv** | Historische Ereignisse chronologisch ordnen; die letzten Ziffern der Jahreszahlen ergeben den Code | zurück zur Auswahl |
| ⬆️ **Mitte – Bibliothek** | Drei Rätsel nacheinander: Geschichte, Mathematik, Logik | zurück zur Auswahl |
| ➡️ **Rechts – Falsche Fakten** | Acht falsche Aussagen korrigieren; die Anfangsbuchstaben der richtigen Antworten bilden das Lösungswort | **Ausgang** 🎉 |

### Einblicke

<table>
  <tr>
    <td align="center"><img src="lvl2_bg.png" alt="Level 2 – Tresor" width="260"><br><sub>Level 2 – Tresor</sub></td>
    <td align="center"><img src="left_tag.png" alt="Level 3 – Archiv" width="260"><br><sub>Level 3 – Archiv</sub></td>
    <td align="center"><img src="right_tag.png" alt="Level 3 – Falsche Fakten" width="260"><br><sub>Level 3 – Falsche Fakten</sub></td>
  </tr>
</table>

## 🚀 Installation & Start

### Voraussetzungen

- **Python 3.8** oder neuer
- **Tkinter**: in den offiziellen Python-Installern für Windows und macOS bereits enthalten. Unter Linux muss es nachinstalliert werden, z. B. mit `sudo apt install python3-tk`.
- **Pillow** zum Laden und Skalieren der Bilder

### Schritte

```bash
# 1. Repository klonen
git clone https://github.com/schultzlennart/escape-room.git
cd escape-room

# 2. Abhängigkeit installieren
pip install Pillow

# 3. Spiel starten
python escape_room.py
```

> [!NOTE]
> Das Spiel muss **aus dem Projektordner** gestartet werden, weil die Bilder über relative Pfade geladen werden. Unter macOS und Linux heißen die Befehle je nach Installation `python3` bzw. `pip3`. Lehnt `pip` die Installation ab (*externally-managed-environment*), Pillow in einer virtuellen Umgebung installieren: `python3 -m venv .venv && source .venv/bin/activate`.

## 🎮 Steuerung

| Aktion | Bedienung |
|---|---|
| Hinweis anzeigen | Tür, Schublade oder Bereich anklicken |
| Code eingeben (Level 1 und 3) | Ins Textfeld tippen und den Button daneben anklicken |
| Code eingeben (Level 2) | Ziffern direkt am Tresor anklicken, dann **Start Next Challenge** |
| Eingabe löschen (Level 2) | **Clear** |
| Bibliotheksrätsel beantworten | Antwort eintippen und **Enter** drücken oder **Submit Answer** anklicken |

> [!TIP]
> Die Hinweisfenster der Türen schließen sich nach zwei Minuten automatisch. Also gut aufpassen oder mitschreiben!

## 🔧 Technische Umsetzung

Das gesamte Spiel steckt in [`escape_room.py`](escape_room.py). Die Oberfläche basiert auf **Tkinter**, die Bilder werden mit **Pillow** geladen und auf die Fenstergröße von 1100 × 800 Pixel skaliert.

| Baustein | Aufgabe |
|---|---|
| [`Door`](escape_room.py#L39) | Klickbare Tür mit Bild, die einen Hinweis öffnet |
| [`NumberRectangle`](escape_room.py#L6) | Unsichtbare Klickfläche über einer Tresortaste, die eine Ziffer ins Display schreibt |
| [`new_window()`](escape_room.py#L32) | Pop-up-Fenster für Hinweise und Rückmeldungen |
| [`end_window()`](escape_room.py#L139) | Prüft den Code von Level 1 |
| [`next_level()`](escape_room.py#L171) | Baut Level 2 (Tresor) auf |
| [`lvl3()`](escape_room.py#L231) | Baut Level 3 mit den drei Wegen auf |
| [`clear_window()`](escape_room.py#L757) | Entfernt alle Elemente, bevor eine neue Szene geladen wird |
| [`fin_window()`](escape_room.py#L762) | Siegerbildschirm, schließt das Spiel nach fünf Sekunden |

**Wichtige Umsetzungsideen**

- **Szenenwechsel:** Jedes Level leert das Fenster mit `clear_window()` und baut seine Oberfläche danach neu auf.
- **Unsichtbare Klickflächen:** In Level 3 liegen transparente, mit Tags markierte Rechtecke über dem Hintergrundbild. Ein gemeinsamer Klick-Handler erkennt anhand des Tags, welcher Weg gewählt wurde.
- **Zeitgesteuerte Fenster:** Hinweise und Meldungen schließen sich über `after()` automatisch.
- **Fehlerbehandlung:** Ladefehler bei Bildern werden abgefangen und durch einen farbigen Hintergrund ersetzt. Ungültige Eingaben (z. B. Buchstaben statt Zahlen) führen zu einer Meldung statt zu einem Absturz.

## 📁 Projektstruktur

```text
escape-room/
├── escape_room.py                         # Hauptprogramm – startet das Spiel
├── project1.py                            # inhaltsgleiche Kopie von escape_room.py
├── try.py · try1.py                       # Prototypen aus der Entwicklungsphase
├── spinning_screen.py                     # separater Animationstest (nicht eingebunden)
│
├── lvl1_bg.png · door.jpg                 # Level 1 – Raum und Türen
├── lvl2_bg.png                            # Level 2 – Tresor
├── by.jpg                                 # Level 3 – Auswahl der Wege
├── left_tag.png · bibo.jpg · right_tag.png  # Level 3 – Archiv, Bibliothek, Falsche Fakten
├── …                                      # weitere Bilder: Entwürfe und Grafiken der Prototypen
│
├── Dokumentation-escap_room.docx          # schriftliche Dokumentation der Maturaarbeit
└── Schriftliche_Dokummentation.docx       # Schreibleitfaden für die schriftliche Arbeit
```

## 🔑 Lösungen (Spoiler)

> [!WARNING]
> Nur aufklappen, wenn du das Spiel nicht selbst lösen möchtest, z. B. für eine schnelle Bewertung.

<details>
<summary><b>Lösungen anzeigen</b></summary>

<br>

| Level | Lösung | Herleitung |
|---|---|---|
| 1 – Türen | `4228` | Summe der ersten drei Ziffern = 8 · erste + dritte Ziffer = 6 · Durchschnitt aller Ziffern = 4 · alle Ziffern gerade |
| 2 – Tresor | `31215311` | NATO-Alphabet *Charlie, Lima, Charlie, Oscar, Kilo* → Buchstaben C, L, C, O, K → geordnet **CLOCK** (Hinweis „time“) → A = 1 … Z = 26 → 3-12-15-3-11 |
| 3 – Archiv | `6390` | 476 (Untergang Westroms) → 1453 (Fall Konstantinopels) → 1789 (Französische Revolution) → 1960 (Internet) |
| 3 – Bibliothek | `Caesar` · `6` · `2` | Groß- und Kleinschreibung beachten |
| 3 – Falsche Fakten 🏁 | `VPGKNDSN` | **V**ier · **P**aris · **G**elb · **K**alt · **N**ull · **D**rei · **S**ieben · **N**ein |

</details>

## 👤 Autor

**Lennart Schultz**, Maturaarbeit<br>
GitHub: [@schultzlennart](https://github.com/schultzlennart)

Ein großes Dankeschön an meine betreuende Lehrperson für die wertvollen Hinweise und an meine Familie, die den Escape Room unermüdlich getestet hat.

---

<div align="center">

**Viel Spaß beim Rätseln!** 🔓

</div>

