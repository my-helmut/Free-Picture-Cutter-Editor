# Free Picture Cutter Editor

[English](README.md) | [Deutsch](README.de.md) | [Ελληνικά](README.el.md)

Ein Editor für Freihand-Bildzuschnitte, der vollständig im Browser läuft. Ziehen Sie eine Auswahl um den gewünschten Bildausschnitt, schneiden Sie ihn zu und exportieren Sie ihn lokal – ohne Uploads und ohne Server.

## Funktionen

### Auswahlmodi

- **Rechteck (Standard)** — ziehen Sie eine rechteckige Auswahl auf, verschieben oder vergrößern Sie sie mit den Griffen, halten Sie `Shift` für ein Quadrat oder verwenden Sie **Alles auswählen**, um das gesamte Bild auszuwählen.
- **Freihand** — halten Sie die Maustaste gedrückt und zeichnen Sie frei um das Motiv.
- **Polygon** — klicken Sie, um Ecken hinzuzufügen; klicken Sie auf den Startpunkt oder doppelklicken Sie, um die Form zu schließen.

### Arbeitsfläche & Navigation

- Zoomen Sie mit dem Mausrad, dem Zoomregler oder den +/−-Schaltflächen beziehungsweise setzen Sie den Zoom auf 100 % zurück.
- Verschieben Sie die Ansicht bei gedrückter `Leertaste` durch Ziehen oder mit der mittleren Maustaste. Dies funktioniert in jedem Modus.
- **Bild verschieben**: In jedem Auswahlmodus verschiebt Ziehen das Foto, statt eine Auswahl zu erstellen oder zu verändern. Das Ziehen mit einem Finger auf Touchscreens wird ebenfalls unterstützt.
- Die Aktionen der Werkzeugleiste verwenden größere Symbole mit lokalisierten Hover-Tooltips und barrierefreien Bezeichnungen, damit sie in jeder Sprache kompakt bleiben.
- **Verschieben rückgängig** und **Löschen** für die aktuelle Auswahl.

### Zuschnittseinstellungen

- **Einstellungen** öffnet einen modalen Dialog für Weichzeichnung, Exporthintergrund und automatisches Zuschneiden; Änderungen werden sofort übernommen.
- **Ausrichten** befindet sich neben dem Zoomregler in der Werkzeugleiste; auf kleinen Bildschirmen werden beide kompakten Regler untereinander angeordnet. Der lokalisierte Tooltip erklärt die Tastaturbedienung: Klicken Sie auf das Symbol, um den Regler zu fokussieren, und verwenden Sie anschließend die Pfeiltasten links/rechts für 1°-Schritte. Der aktive Regler wird hervorgehoben. Richten Sie das Bild vor dem Zuschneiden im Bereich **−45° bis +45°** aus. Die Drehung verwendet immer das Originalbild, um wiederholte Neuaufbereitung zu vermeiden; eine Winkeländerung setzt die aktuelle Auswahl und den Undo-Verlauf zurück. Nach dem Ausrichten kann **Speichern** das gesamte veränderte Bild auch ohne Auswahl exportieren.
- **Kanten weichzeichnen** — weichen Sie die Kanten im Bereich von 0 bis 20 px auf.
- **Transparente Ränder automatisch zuschneiden** — verfügbar in den Modi Freihand und Polygon, standardmäßig aktiviert.
- **Exporthintergrund** — Transparent, Weiß oder Schwarz. Wird beim Export des zugeschnittenen Bildes angewendet.

### Export

- **Speichern** ist nach dem Laden eines Bildes immer verfügbar. Ein Klick erzeugt automatisch einen Zuschnitt in voller Auflösung aus der aktuellen Auswahl und den aktuellen Einstellungen. Dafür ist eine gültige geschlossene Auswahl erforderlich; die Ausnahme für ausgerichtete Gesamtbilder ist oben beschrieben.
- **Speichern** öffnet anschließend einen modalen Dialog mit bearbeitbarem Dateinamen und einer Auswahl des Exportformats: **PNG**, **JPG** oder **WebP**. **OK** startet den Export, während **Abbrechen** den Dialog ohne Speichern schließt und nicht bestätigte Änderungen verwirft.
- Das Exportformat wird anhand des Originalbildes vorausgewählt:
  - JPG → JPG
  - PNG → PNG
  - WebP → WebP
  - Andere Formate (z. B. SVG, GIF, BMP, AVIF) → PNG, um Transparenz zu erhalten.
- **OK** öffnet den nativen Speichern-unter-Dialog des Browsers, sofern dieser unterstützt wird. Browser ohne File System Access API verwenden stattdessen einen normalen Download in den Download-Ordner. Das Abbrechen eines der beiden Dialoge exportiert keine Datei.
- Wenn das Originalbild Transparenz enthalten kann (z. B. PNG, WebP, SVG, GIF) und JPG als Exportformat gewählt wird, weist eine Bestätigung darauf hin, dass transparente Bereiche mit Weiß oder der gewählten Hintergrundfarbe gefüllt werden.
- Benutzeroberfläche in Englisch, Deutsch und Griechisch.
- Ein lokalisierter Info-Dialog hebt die README der ausgewählten Sprache hervor und verweist gleichwertig auf dieses Projekt und das Original-Repository von billys149.

## Erste Schritte

Es sind weder ein Build-Schritt noch eine Installation erforderlich:

1. Öffnen Sie `index.html` in einem modernen Browser.
2. Ziehen Sie ein Bild auf die Ablagefläche oder klicken Sie auf **Datei auswählen**.
3. Wählen Sie einen Auswahlmodus und ziehen Sie eine Auswahl um den gewünschten Bereich.
4. Öffnen Sie **Einstellungen**, um Weichzeichnung, Exporthintergrund oder automatisches Zuschneiden anzupassen.
5. Klicken Sie auf **Speichern**, um die aktuelle Auswahl automatisch zuzuschneiden und den Speicherdialog zu öffnen.
6. Wählen Sie Dateiname und Format und klicken Sie anschließend auf **OK** oder auf **Abbrechen**, um ohne Export zurückzukehren.

Die Seite lädt Tailwind CSS, die Schriftart Inter und die Lucide-Symbole über CDNs. Für die vollständige Darstellung und die Symbole ist daher eine Internetverbindung erforderlich.

## Browserunterstützung

- Aktuelle Versionen von Chrome, Edge, Firefox und Safari.
- Der native Speichern-unter-Dialog verwendet die File System Access API und ist in Chromium-basierten Browsern verfügbar. Andere Browser verwenden den Download-Fallback.
- Die unterstützten Exportformate hängen vom Canvas-Encoder des Browsers ab; PNG, JPG und WebP werden von aktuellen Browsern unterstützt.

## Technik

- Einzelne Datei mit HTML, CSS und JavaScript
- Tailwind CSS (CDN)
- Lucide-Symbole
- Canvas API für Zuschnitt, Weichzeichnung, Transparenz und Export

## Projektstruktur

- `index.html` — die vollständige Anwendung mit Oberfläche, Stilen und Logik
- `favicon.svg` — App-Symbol und Browser-Favicon
- `README.md` — englische Dokumentation
- `README.de.md` — deutsche Dokumentation
- `README.el.md` — griechische Dokumentation
