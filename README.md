# Lebenslauf-Anpasser

Passt einen Lebenslauf (PDF, DOCX, TXT) an eine Stellenanzeige an und exportiert ihn als PDF (Layout mit Seitenleiste, Foto und Zeitleiste) oder als einfache Word-Datei.

## Wichtig

Die KI-Anpassung und das Speichern nutzen Funktionen von claude.ai (Artifacts).
Als eigenständige Datei oder über GitHub Pages geöffnet, funktionieren diese beiden Teile nicht.
Dafür bräuchte die App einen eigenen Server mit API-Schlüssel und eine andere Speicherfunktion.
Der API-Schlüssel darf nie in dieses Repository.

## Dateien

- `index.html`: die komplette App

Die Stellenanzeige wird über den Link gelesen. Das klappt nur, wenn die App in der Claude-Desktop-App geöffnet ist (sie nutzt dort den eingebauten Browser).
Sonst oder bei Seiten hinter einem Login öffnet sich das Feld „Anzeigentext stattdessen einfügen“.

Schrift: Teilmenge von Carlito (SIL Open Font License), in `index.html` eingebettet.
