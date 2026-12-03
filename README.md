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
- **Töne**: dezenter Tastenklick, tiefer Doppelton bei Fehlern, kleine Melodie bei Erfolgen (im Browser erzeugt, abschaltbar)

## Benutzung

`index.html` im Browser öffnen. Es braucht keinen Server und keinen Build-Schritt.
Der Fortschritt wird im Browser gespeichert (`localStorage`). Als claude.ai-Artifact geöffnet, wird er zusätzlich im Konto gespeichert.

Online: https://nicopeterwinterthur-create.github.io/10-Fingersystem/ (GitHub Pages, Branch `main`, Ordner `/`).

## Pädagogisches Konzept

- **Kleine Schritte**: pro Lektion nur zwei bis drei neue Tasten, geübt zuerst als Fingerübung, dann in echten Wörtern, die nur bekannte Tasten enthalten
- **Genauigkeit vor Tempo**: Bei einem Fehler geht es erst mit der richtigen Taste weiter. Bestanden ist eine Lektion erst ab 94 % Genauigkeit, die Tempoziele steigen langsam (40 bis 120 Anschläge/Min).
- **Sofortige Korrektur**: Wörter mit Fehlern kommen am Ende jeder Lektion in einer Korrekturrunde noch zweimal.
- **Verteilte Wiederholung**: bestandene Lektionen kommen nach 1, 3, 7, 16 und 35 Tagen wieder. Im Tastengarten welken Blumen, wenn eine Wiederholung verpasst wird.
- **Gezieltes Üben**: Fehler werden pro Taste gezählt (ab 10 Anschlägen, ältere Daten zählen weniger). Liste, Fehlerkarte und Schwachstellen-Training nutzen dieselben Daten: trainiert werden immer die drei Tasten mit der höchsten Fehlerquote, jedes Wort enthält mindestens eine davon, und die Auswertung zeigt die Quote vorher und nachher.
- **Rhythmus**: Neben Tempo und Genauigkeit wird gemessen, wie gleichmässig getippt wird.
- **Blindschreiben**: ab Lektion 9 Hinweis, die Tastenbeschriftung auszublenden
- **Gesund üben**: Haltungs-Checkliste beim ersten Start, Tagesziel 10 Minuten, Pausenhinweis ab 20 Minuten

## Belohnungen

- XP und zehn Level vom Samenkorn bis zum Zehnfinger-Profi
- 16 Abzeichen, etwa für Serien, fehlerfreie Lektionen, Blindflug oder Taktgefühl
- Tastengarten: eine Blume pro Lektion, die mit jeder Wiederholung grösser wird
- Spiel „Blütenfang“ ab Lektion 6: fallende Wörter abtippen, mit Serienbonus und Bestwert

## Als App installieren

Die Seite ist eine Progressive Web App. In Chrome oder Edge in der Adressleiste auf „Installieren“ klicken, auf dem iPad über „Teilen → Zum Home-Bildschirm“. Danach läuft sie auch offline.
