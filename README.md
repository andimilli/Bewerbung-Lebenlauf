# Lebenslauf-Anpasser

Passt einen Lebenslauf (PDF, DOCX, TXT) an eine Stellenanzeige an und exportiert ihn als PDF (modernes, einspaltiges Layout mit Kurzprofil, optionalem Foto und Unterschrift) oder als einfache Word-Datei.

## Wichtig

Die KI-Anpassung und das Speichern nutzen Funktionen von claude.ai (Artifacts).
Als eigenständige Datei oder über GitHub Pages geöffnet, funktionieren diese beiden Teile nicht.
Dafür bräuchte die App einen eigenen Server mit API-Schlüssel und eine andere Speicherfunktion.
Der API-Schlüssel darf nie in dieses Repository.

## Dateien

- `index.html`: die komplette App

Die Stellenanzeige kann als Link oder als Text angegeben werden. Ist beides ausgefüllt, zählt der Text. Links lassen sich nur lesen, wenn die App in der Claude-Desktop-App mit kostenpflichtigem Plan geöffnet ist (sie nutzt dort den eingebauten Browser) und die Seite keinen Login verlangt.

Schrift: Teilmenge von Carlito (SIL Open Font License), in `index.html` eingebettet.

## Lebenslauf-Format (Stand 12/2026)

Einspaltig und antichronologisch, mit Standardüberschriften, Zeiträumen als MM/JJJJ, Sprach- und Kenntnisniveaus als Text statt Punkten, ohne Familienstand. Die App sucht nicht selbst im Internet; das Format ist fest eingebaut.

Quellen: [karrierebibel.de](https://karrierebibel.de/moderner-lebenslauf/), [wbstraining.de](https://www.wbstraining.de/ratgeber/artikel/wie-erstelle-ich-einen-modernen-lebenslauf/)
