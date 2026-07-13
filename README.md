# plastikcanvasmaker

**Plastic-Canvas-Stickbilder entwerfen — mit realistischem Garn-Look.**

plastikcanvasmaker bildet ein Stickgitter aus Kunststoff nach: Du setzt Garn-Stiche
von Loch zu Loch, wählst Farbe und Garnstärke, und die App zeichnet jeden Stich mit
Textur, Glanz und Schatten — es sieht aus wie echtes Garn auf dem Gitter. Das
fertige Motiv lässt sich als JSON speichern und als SVG exportieren.

Die App läuft komplett im Browser. Kein Konto, kein Build, keine Cloud — eine
HTML-Datei und ein paar lokale Assets.

<p align="center">
  <img src="docs/dark.png" width="49%" alt="plastikcanvasmaker – dunkles Theme">
  <img src="docs/light.png" width="49%" alt="plastikcanvasmaker – helles Theme">
</p>

<p align="center"><em>Umschaltbar zwischen dunklem und hellem Theme — der Schalter oben rechts merkt sich die Wahl. Die Arbeitsfläche bleibt bewusst dunkel, damit das helle Gitter Kontrast hat.</em></p>

---

## Was es kann

- **Frei konfigurierbares Gitter:** Löcher-Anzahl, Lochgröße und Stegdicke in mm.
- **Stiche Loch zu Loch** setzen — zwei Klicks, fertig ist die Bahn.
- **Realistischer Garn-Look:** geflochtene Textur, Highlight und Schlagschatten pro Stich.
- **Mehrere Garne** mit eigener Farbe und Stärke, umschaltbar in der Liste.
- **Pan & Zoom** über die ganze Fläche.
- **Speichern & Laden** als JSON, **SVG-Export** des Motivs.
- **Hell & Dunkel** per Schalter, die Wahl bleibt gespeichert.

---

## Loslegen

plastikcanvasmaker ist eine statische Seite. Am einfachsten:

```bash
git clone https://github.com/malandereideen/plastikcanvasmaker.git
cd plastikcanvasmaker
python3 -m http.server 8000
```

Dann [http://localhost:8000](http://localhost:8000) öffnen. (Direkt per Doppelklick
auf `index.html` geht auch — der lokale Server vermeidet nur eventuelle
Browser-Warnungen beim Laden der Schriftarten.)

---

## So arbeitest du

1. **Gitter einrichten.** Breite, Höhe, Lochgröße und Stegdicke setzen, dann *Canvas
   anwenden*.
2. **Garn wählen.** Farbe und Dicke einstellen, *+ Garn hinzufügen* — mehrere Garne
   sind möglich.
3. **Sticken.** Ein Loch anklicken, dann das Ziel-Loch — der Stich wird gespannt.
   Rechte Maustaste verschiebt, Mausrad zoomt.
4. **Exportieren.** *SVG Export* schreibt das Motiv.

---

## Technik

Reines HTML, CSS und JavaScript ohne Build-Schritt, keine Laufzeit-Abhängigkeiten.
Das Gitter und die Garn-Textur werden direkt auf ein Canvas gezeichnet; der Look pro
Stich entsteht aus mehreren übereinandergelegten Strichen mit abgeleiteten Schatten-
und Glanzfarben. Schriftarten sind lokal im Ordner `fonts/` gebündelt — die App läuft
vollständig offline.

Teil von **makr.tools**, einer Sammlung kleiner, self-hosted Maker-Werkzeuge.

---

## Entstehung

plastikcanvasmaker ist im Vibe Coding entstanden — komplett im Gespräch mit einer KI
gebaut, ohne selbst eine Zeile zu tippen. Die Idee, der Aufbau, die Entscheidungen:
alles aus meinem Kopf und aus meiner Erfahrung als NC-Programmierer und Maker. Den
Code hat die KI geschrieben, Schritt für Schritt, immer sofort im Browser überprüft.

Ich zeige damit gern, wie weit man heute mit diesem Ansatz kommt — von der ersten
Idee bis zum lauffähigen Werkzeug.

---

## Lizenz

MIT — siehe [LICENSE](LICENSE).
