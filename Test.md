# Durchführung der Tests

In diesem Kapitel wird die Durchführung der Tests im Zuge der Entwicklung und Bereitstellung des Prototypen Chatfuel beschrieben. 

## Vorgehen beim Test und Entwicklung

Als Methode wurde die testgetriebene Entwicklung (test-driven development) gewählt, da hier die Vorteile der Bot-Entwicklung mit Chatfuel voll zum Tragen kamen.

Die Vorteile sind:
* Hot-Deployment -> Änderungen können im laufenden Betrieb durchgeführt werden
* elegantes & einfaches Testen -> Der Bot konnte direkt über den Facebook-Messenger vom Entwickler getestet werden
* schnelle Fehleridentifikation & Fehlerbehebung -> durch granulares Hinzufügen von Funktionen
* laufende Weiterentwicklung -> Auf Basis der Test & Analysen konnten weitere Use-Cases gefunden und hinzugefügt werden

## Planung und Durchführung der Tests

Die Tests wurden stufenweise geplant und durchgeführt. Folgende Stufen wurden bei der Entwicklung berücksichtigt:

1. Entwicklertest -> durchgeführt durch den (einen) Entwickler
2. Test durch Projektmitglieder -> ein Paket an neuen Funktionen wurde zum Testen an die Projektteilnehmer weitergeben
3. Test durch die Kommilitonen -> Der Zugang zu dem Chatbot wurde dem eigenen Jahrgangssemester mitgeteilt
4. Test durch die SCM-Studenten -> Der Zugang zu dem Chatbot wurde allen SCM-Studenten bereitgestellt.

Im Nachfolgenden werden die einzelnen Tests im Detail dargestellt:

### Entwicklertests
Die Entwicklertests wurden durch den Entwickler immer im Anschluss an einer Weiterentwicklung durchgeführt. Hierbei bietet Chatfuel die Möglichkeit, direkt die Änderung über die Seite www.messenger.com durchzuführen. Hierauf gelangt man via Button "Test this Chatbot" in Chatfuel:

![Test Chatbot](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/TestChatbot.PNG)

Die Darstellung ist identisch zum Standard Facebook-Messenger. Getestet wird über den Facebook-Account, dem der Bot zugeteilt ist:

![Darstellung FM](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/DarstellungFM.PNG)

### Test durch Projektmitglieder
Der Test durch die Projektmitglieder wurde deutlich geringer durchgeführt als der Entwicklertests. Die Ankündigung zum Testen erfolgte durch den Entwickler meist im Slack. Die Ergebnisse der Test und mögliche Verbesserungen oder Bugs wurden ebenfalls wieder über [Slack](Tools-für-die-Kollaboration) gemeldet und dann eingebunden. Für die Organisation der Tests wurde ein eigener Prototyp-Channel im Slack aufgemacht.



---------------
[Zurück zu Home](Home)