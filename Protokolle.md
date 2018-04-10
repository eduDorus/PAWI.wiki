## 10.04.2018 - Sitzung

Anwesend: Ruedi Arnold, Lucas Schnüriger, Dorus Janssens

### Weitere Arbeitsschritte / zu bearbeitende Fragestellungen
- Vorschlag: Bauanleitung fertig machen, Bounding Box
- Arbeitsschritte gleich priorisieren lassen
- in 2 Wochen geplantes Ende der explorativen Phase

### Varia
- If-Else Konstrukt in ein Enum oder einer Klasse verpacken (Strategie Pattern)
- Umsetzung der Arbeitspakete
  - AR Bauanleitung einer Kugelbahn Würfel-für-Würfel (Fortsetzung vom Prototyp zur Bauanleitung)
  - Schrittweiser Aufbau einer augmentierten Bahn durch den Benutzer indem eine Seite des Elements angetippt werden kann und anschliessend ein Würfel gesetzt werden kann
- Schiebe funktionalität der cuboro Bahn und Würfeln
- Hit-Testing dokumentieren und im Ausblick als ein mögliches weiteres Projekt festhalten 
- Herr Koller wird am Nachmittag im Modul WebLab eine Demo des aktuellen Stands erhalten
- Für Demo zwecke soll eine kleine Bahn verwendet werden.
- Anforderung: Demofilm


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