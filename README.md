# Zehnfinger-Lehrgang

Eine Web-App, mit der man das Zehnfingersystem auf einer QWERTZ-Tastatur (Deutschland/Schweiz) Schritt für Schritt und dauerhaft lernt.

## Funktionen

- **18 Lektionen**: von der Grundstellung (F und J) über alle Buchstaben, Komma, Punkt und Bindestrich bis zu Grossbuchstaben und ganzen Sätzen
- **Farbige Fingerzonen** auf der Bildschirmtastatur und zwei stilisierte Hände, die den nächsten Finger anzeigen
- **Live-Messung** von Anschlägen pro Minute, Genauigkeit und Fehlern
- **Bestehensregel**: mindestens 94 % Genauigkeit und das Tempoziel der Lektion (60 bis 120 Anschläge/Min), bis zu drei Sterne
- **Verteilte Wiederholung**: bestandene Lektionen werden nach 1, 3, 7, 16 und 35 Tagen wieder fällig
- **Tagesplan** mit fälliger Wiederholung, nächster neuer Lektion und Schwachstellen-Training
- **Fehlerstatistik pro Taste**, Fehlerkarte auf der Tastatur und Training mit den Problemtasten
- **Übungskalender** der letzten zwölf Wochen, Tagesziel von 10 Minuten und Serie in Tagen
- **Blindmodus**: Tastenbeschriftung ausblenden

## Benutzung

`index.html` im Browser öffnen. Es braucht keinen Server und keinen Build-Schritt.
Der Fortschritt wird im Browser gespeichert (`localStorage`). Als claude.ai-Artifact geöffnet, wird er zusätzlich im Konto gespeichert.

Gehostet werden kann die Seite z. B. über GitHub Pages (Settings → Pages → Branch `main`, Ordner `/`).
