# DoorFrame Studio

Browserbasierter Generator für 3D-druckbare Türrahmenschilder.

## Verwendung

Repository herunterladen und index.html im Browser öffnen. Freitext, Schrift, Ecke, Ausrichtung und Maße einstellen. STL exportieren und in Creality Print importieren. Maße sind in Millimetern; STL selbst speichert keine Einheit. Flach auf dem Druckbett platzieren und Schichtvorschau kontrollieren. Die Gesamtmaße müssen zum jeweiligen Druckbett passen.

## GitHub Pages

Settings → Pages → Deploy from a branch → main → / (root) → Save.

## Technik und Grenzen

Keine externen Bibliotheken, kein Backend, keine Netzwerkzugriffe durch den Generator. Rasterbasierte Extrusion mit 0,25 mm Auflösung; große Modelle können umfangreiche STL-Dateien erzeugen. Verbindungsstege können das Schriftbild verändern. Die Vorschau ist eine projizierte Extrusion, kein vollständiger 3D-Renderer. JavaScript-Syntax geprüft; Browser-, Mesh- und Drucktests stehen noch aus.

## Lizenz

Eigener Programmcode: MIT (siehe LICENSE). Keine Schriftdateien werden mitgeliefert; der Browser verwendet lokal verfügbare Schriften. Die Rechte an verwendeten Schriften und Texten sind separat zu beachten. Der Generator beansprucht keine zusätzlichen Lizenzrechte an exportierten Modellen.
