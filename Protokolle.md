## 22.05.2018 - Sitzung

Anwesend: Ruedi Arnold, Lucas Schnüriger, Dorus Janssens

### Fragen
- Demo-App: Rotation um nur eine Achse auch akzeptabel?
  - Noch einmal eine Stunde investieren, um zu sehen, ob die Rotation um alle drei Achsen nicht doch geht, bspw. mit einer Transformationsmatrix
- Dokumentation:
  - Wie sollen die (funktionalen) Anforderungen festgehalten werden: Teil des Hauptteil (Problemstellung) oder in Anhang (Architekturdokumentation)?
    - Anforderungen können im Anhang gehandhabt werden. Sie sollen aber nicht doppelt aufgeführt werden.
  - Prototypen: die Fragestellungen und Resultate in einer Übersicht sammeln oder Teil der Prototypen Beschreibung oder gar an beiden Stellen?
    - Kurze Liste mit Beschreib der Unterfangen, allenfalls Erfüllungsgrad visualisieren (bspw. mit Ampelsystem)
    - Der bisherige Aufbau zur Beschreibung der Prototypen sonst ist ok
  - Umfang des Testing: Testplan und Testprotokoll oder einfach Anforderungen validieren? Wie dokumentieren: in Hauptteil/Anhang?
    - Anforderungen validieren anhand der Akzeptanzkriterien, Erfüllungsgrad prüfen und Unvollständigkeiten begründen
    - Festhalten im Hauptteil unter "Validierung" passt
    - Unit Tests nicht notwendig

### Weitere Arbeitsschritte / zu bearbeitende Fragestellungen
- Demo-App fertigstellen:
  - Rotation nochmals überarbeiten und allenfalls darlegen warum es nicht funktioniert
  - Löschalgorithmus fertig implementieren, sodass keine "Inseln" gebildet werden können
  - Einen "About"-Bereich ergänzen (mit Name, Version)
  - Das Schachbrettmuster der Flächenerkennung nach Start Editor/Guide nicht mehr anzeigen, oder transparenter
  - Methoden der Klasse zur Persistierung statisch machen, nicht als Objekt benötigt
- Dokumentation fertigstellen:
  - Wichtig: Dokumentation muss eine objektive Bewertung und ein persönliches Fazit (pro Student) enthalten
  - Die Projektplanung (Grobplan/Meilensteine) kann direkt in den Hauptteil der Dokumentation unter "Problemstellung"
  - Protokolle, Arbeitsjournale, Risikomanagement im Anhang der Dokumentation mit abgeben aber nicht ausdrucken
  - Aufgabestellung in den Anhang, Einleitung/Ausgangslage mit eigener Formulierung
  - Source Dateien im Anhang (nicht nur von Prototypen/App, sondern auch von Bildern, Grafiken und Diagrammen)
  - Den Backlog wenn möglich anhängen (vom GitHub Project nach Möglichkeit exportieren)
- Demo Video erstellen

### Varia
- Zum letzten Statusprotokoll: der 1. und 3. Arbeitsschritt aus "Stand der Arbeit" würde in "Ausgeführte Arbeiten" kommen, "Stand der Arbeit" sollte SOLL-IST vergleichen
- Die Demo-App wurde vorgeführt, die App wurde zudem auf Herr Arnolds Gerät installiert
- digitale Abgabe nicht auf CD notwendig, kann bspw. auch als Dropbox Link sein
- Herr Arnold ist bis nächste Woche noch per Mail erreichbar, in Kalenderwoche 23 (4.-8. Juni) abwesend
- Testat erhalten, Termin für Präsentation haben wir anschliessend an die Sitzung erhalten: 25. Juni, 14.00 Uhr)


## 08.05.2018 - Sitzung

Anwesend: Ruedi Arnold, Lucas Schnüriger, Dorus Janssens

### Weitere Arbeitsschritte / zu bearbeitende Fragestellungen
- Demo App umsetzen
  - englische Benutzeroberfläche, Mehrsprachigkeit nicht notwendig
  - Architektur auf Basis VIPER ist ok, einfach nicht zuviel "Overhead" erzeugen, ein bottom-up Ansatz wäre auch ausreichend -> am Schluss ist die Funktionalität wichtig
- Anforderungen in Dokumentation fertigstellen / Korrekturen anbringen:
  - User Stories fortlaufend, bzw. eindeutig nummerieren
  - bei Bauanleitung von "Schritten" nicht "Elementen" reden
  - Anzahl integrierte Elemente: "mindestens" 4 schreiben
  - Erstellen neuer Kugelbahn: ergänzen, dass man die Kugelbahn benennen kann, unter einem Namen speichert
  - Platzieren neuer Element im Editor: präzisieren, wo das Platzieren möglich ist (nur valide Positionen)
  - zusätzliche Soll oder Kann Anforderung zur Umbenennung von gespeicherten Kugelbahnen
  - Ändern der Ausrichtung eines Element im Editor: spezifizieren, dass nur um 90° entlang der drei Achsen gedreht wird
  - allg. Formulierungen kontrollieren und präzisieren wo nötig, darauf achten, dass sie unmissverständlich sind 
- Mockups (UI):
  - AR Screen überdenken: bspw. eine Navigationsbar oben inkl. zurück-Button und deutlicher Anzeige welcher Modus aktiv ist, was der nächste Schritt für den User ist (bspw. "Fläche auswählen")
  - im Build Mode das aktuelle Element anzeigen, damit klar ist, welcher virtueller Würfel als nächstes gesetzt wird
- Konzept für Demo Video erstellen

### Varia
- Dokumentation:
  - Adäquate Deutsche Begriffe Anglizismen vorziehen (bspw. Speicher statt Memory oder Datei statt File)
  - Begriffe konsistent/einheitlich verwenden
- Die beiden Modi der App passender benennen:
  - bisherigen Editier Modus als Build Modus, da in diesem Modus virtuelle Bahnen gebaut werden
  - bisheriger Build Modus als Guide (oder ähnlich), da dies eine Anleitung ist
- Laut Herrn Arnold hatte Herr Koller kürzlich wieder Kontakt mit cuboro. Sollten wir in den nächsten Tagen nichts hören, soll um ein Statusupdate bei Herr Koller nachgefragt werden


## 23.04.2018 - Sitzung

Anwesend: Ruedi Arnold, Lucas Schnüriger, Dorus Janssens

### Weitere Arbeitsschritte / zu bearbeitende Fragestellungen
- Mockups fertigstellen
- PDF von den neuen Mockups Herr Arnold zukommen lassen
- Min. 4-5 Würfeltypen in die App integrieren
- Fertigstellen Konzept Demo-App
- Start Umsetzung Demo-App

### Varia
- Constraint setzen beim Löschen der Würfel im Editiermodus, damit keine Inseln gemacht werden können
- Demo an Herr Koller zeigen und Nachfragen ob eine Rückmeldung von cuboro eingetroffen ist
- Build- und Editiermodus mit visuellen Elementen für den Benutzer eindeutig identifizierbar machen (z.B Farbe)
- Mögliche Anschlusspunkte der Würfel hinterlegen und Anzeigen ob die Elemente zusammenpassen
- Für das Demo Video kann die Kugel in X- oder Z-Richtung angeschubst werden
- Mocks realistischer darstellen ohne Platzhalter  
- Simulation mit virtueller Kugel vorsehen (SceneKit Physikengine)


## 10.04.2018 - Sitzung

Anwesend: Ruedi Arnold, Lucas Schnüriger, Dorus Janssens

### Weitere Arbeitsschritte / zu bearbeitende Fragestellungen
- AR Bauanleitung einer Kugelbahn Würfel-für-Würfel (Fortsetzung vom Prototyp zur Bauanleitung)
- Schrittweiser Aufbau einer augmentierten Bahn durch den Benutzer
- Korrektur der Position durch manuelles Verschieben der cuboro Bahn und Würfeln
- Konzept der Demo-Applikation erarbeiten

### Varia
- If-Else Konstrukt zum Drehen der Würfel in ein Enum oder einer Klasse verpacken (Strategie Pattern)
- Hit-Testing dokumentieren und im Ausblick als ein mögliches weiteres Projekt festhalten 
- Herr Koller wird von Dorus Janssens im Modul WebLab eine Demo der aktuellen Prototypen erhalten
- Für die Demo soll eine kleine Bahn verwendet werden (ca. 4 x 4 Grundfläche)
- in 2 Wochen geplantes Ende der explorativen Phase
- Neue Anforderung: Demofilm für die Endabgabe


## 27.03.2018 - Sitzung

Anwesend: Ruedi Arnold, Lucas Schnüriger, Dorus Janssens

### Weitere Arbeitsschritte / zu bearbeitende Fragestellungen
- Vorschlag: Mehrere cuboro Elemente modellieren und eine einfache Bahn vordefinieren und augmentieren. Zweiter Schritt besteht darin mit der augmentierten Bahn zu interagieren.
- zu bearbeitende Themen:
  - Würfel/Bahn modellieren: lässt sich cuboro-Webkit Export nutzen? Ansonsten cuboro anfragen (via Herr Koller), oder dann selber Wege zur Modellierung finden.
  - virtuelles Modell einer Bahn auf einen Tisch projizieren
  - AR Bauanleitung einer Bahn mit schrittweisem Aufbau
  - erkennen ob sich innerhalb einer Bounding Box ein physischer Würfel befindet
  - mittels Touchgesten virtuelle Objekte drehen

### Varia
- Herr Arnold stets in CC nehmen bei Mails
- Herr Koller anfragen wegen Kontakt zu cuboro: für 3D Modelle der Würfel
- Versuche konkret dokumentieren: detailliert die Erkenntnisse, Versuche und Zwischenschritte festhalten; mit Screenshots, Codeausschnitten, Verweise auf Doku; im Hinterkopf behalten, dass damit jemand daran weiterarbeiten könnte, nachvollziehbar machen wieso welche Schritte genommen wurden; was wäre sonst noch möglich, Ausblick, alternative Möglichkeiten die nicht weiterverfolgt wurden
- Der Haupttreiber dieser Arbeit ist technisch, _nicht_ Business-Case
- Mail an Herr Arnold, wenn im GitHub Projects die Versuche erfasst sind
- Verweise auf die Projekte, die als Grundlage dienten, sollen im Repo enthalten sein; an passender Stelle (Readme, direkt im Code) erwähnen


## 13.03.2018 - Sitzung

Anwesend: Ruedi Arnold, Lucas Schnüriger, Dorus Janssens

### Fragen
- Können wir die Einleitung und Aufgabenstellung in der erhaltenen Form verwenden?
  - Die Einleitung und Aufgabenstellung können aktuell so beibehalten werden und gegen Ende des Projekts genauer spezifiziert werden.
- Wie werden die funktionalen Anforderungen im explorativen Verfahren gehandhabt?
  - Z.B. Overlays als Anforderung definieren und im Verlauf des Problemlösungszyklus einzelne Funktionalitäten näher festlegen.
  - Somit ergeben sich grobe Anforderungen zu Beginn des Projektes und genauer spezifizierte Anforderungen nach dem Erkenntnisgewinn.
- Planung / Vorgehen und Dokumentation bei explorativem Verfahren?
  - Die Phasen Ideenfindung und Ideenauswahl zusammenlegen, sie laufen in kleineren Zeitrahmen immer wieder ab.
  - Problemlösungszyklen einzeln dokumentieren und den Erkenntnisgewinn ausführlich formulieren.
- In welcher Phase läuft der Problemlösungszyklus?
  - Da die Ideenfindung und Ideenauswahl zusammengelegt wird ist dies ständig der Fall.

### Weitere Arbeitsschritte / zu bearbeitende Fragestellungen
- Wie kann ein Overlay auf einem physischen Würfel erzeugt werden?
  - Das SceneKit eignet sich für 3D Objekte und das SpriteKit für 2D Flächen. Welches ist passender?
- Wie können physische Körper als virtuelle Objekte modeliert werden?

### Varia
- Öfters Prototypen oder ähnliches kommunizieren
- Ein Overlay auf einem Würfel erzeugen ist aktuell priorisiert
- Die Technischenaskpekte und Umsetzung stehen im Vordergrund
- Die Dokumentation soll vor allem die technische Funktionsweise (relevanter, wesentlicher Code) und neue Erkenntnisse aufzeigen

## 27.02.2018 - Kick-Off Meeting

Anwesend: Ruedi Arnold, Lucas Schnüriger, Dorus Janssens

- Herr Arnold hat uns den Sachverhalt des Projekts erklärt.
- Die Aufgabenstellung ist bewusst offen, es sollen die Möglichkeiten der AR Technologie mit Apples ARKit ausgelotet werden.
- Alle zwei Wochen wird ein Meeting abgehalten. Das Meeting findet jeweils 10:00 bis 11:00 statt.
- Falls benötigt kann ein IOS Gerät zur Verfügung gestellt werden.
- Das Projekt wird im explorativem Verfahren gehandhabt.
- Ein Set einer Cuboro Kugelbahn steht bei Herrn Thomas Koller zur Verfügung.