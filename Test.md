# Durchführung der Tests

In diesem Kapitel wird die Durchführung der Tests im Zuge der Entwicklung und Bereitstellung des Prototypen Chatfuel beschrieben. 

## Vorgehen beim Test und Entwicklung

Als Methode wurde die testgetriebene Entwicklung (test-driven development) gewählt, da hier die Vorteile der Bot-Entwicklung mit Chatfuel voll zum Tragen kamen.

Die Vorteile sind:
* **Hot-Deployment** -> Änderungen können im laufenden Betrieb durchgeführt werden
* **elegantes & einfaches Testen** -> Der Bot konnte direkt über den Facebook-Messenger vom Entwickler getestet werden
* **schnelle Fehleridentifikation & Fehlerbehebung** -> durch granulares Hinzufügen von Funktionen
* **laufende Weiterentwicklung** -> Auf Basis der Test & Analysen konnten weitere Use-Cases gefunden und hinzugefügt werden

## Planung und Durchführung der Tests

Die Tests wurden stufenweise geplant und durchgeführt. Folgende Stufen wurden bei der Entwicklung berücksichtigt:

1. **Entwicklertest** -> durchgeführt durch den (einen) Entwickler
2. **Test durch Projektmitglieder** -> ein Paket an neuen Funktionen wurde zum Testen an die Projektteilnehmer weitergeben
3. **Test durch die Kommilitonen** -> Der Zugang zu dem Chatbot wurde dem eigenen Jahrgangssemester mitgeteilt
4. **Test durch die SCM-Studenten** -> Der Zugang zu dem Chatbot wurde allen SCM-Studenten bereitgestellt.

Im Nachfolgenden werden die einzelnen Tests im Detail dargestellt:

### Entwicklertests
Die Entwicklertests wurden durch den Entwickler immer im Anschluss an einer Weiterentwicklung durchgeführt. Hierbei bietet Chatfuel die Möglichkeit, direkt die Änderung über die Seite www.messenger.com durchzuführen. Hierauf gelangt man via Button "Test this Chatbot" in Chatfuel:

![Test Chatbot](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/TestChatbot.PNG)

Die Darstellung ist identisch zum Standard Facebook-Messenger. Getestet wird über den Facebook-Account, dem der Bot zugeteilt ist:

![Darstellung FM](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/DarstellungFM.PNG)

### Test durch Projektmitglieder
Der Test durch die Projektmitglieder wurde deutlich geringer durchgeführt als der Entwicklertests. Die Ankündigung zum Testen erfolgte durch den Entwickler meist im Slack. Die Ergebnisse der Test und mögliche Verbesserungen oder Bugs wurden ebenfalls wieder über [Slack](Tools-für-die-Kollaboration) gemeldet und dann eingebunden. Für die Organisation der Tests wurde ein eigener Prototyp-Channel im Slack aufgemacht.

### Test durch Kommilitonen
Nachdem der Chatbot eine gewisse Stabilität und Funktionsvielfalt zu bieten hatte, wurden die Kommilitonen aus dem gleichen Jahrgangssemester eingeladen, den Bot zu testen. Dies war der erste Zeitpunkt, an dem der Chatbot einer Benutzergruppe vorgestellt wurde, die zuvor nicht Teil des Projektes waren. 
Die Ankündigung erfolgte in der SCM-WhatsApp-Gruppe:

![WA1](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Chatverlauf_via_Whatsapp_1.PNG)

![WA2](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Chatverlauf_via_Whatsapp_2.PNG)

Die Dokumentation der Testergebnisse erfolgte automatisiert via Google-Docs. Mit dem Stichwort **Umfrage** wurden den Usern eine Reihe von Fragen gestellt, die dann gespeichert wurden. Das Dokument ist per [Link aufrufbar](https://docs.google.com/spreadsheets/d/1crqtFHUMu3o6u-XQRHWYSHnjrsYkk0gAkAMnLXg4LpY/edit?usp=sharing)

### Test durch die SCM-Studenten
Die Informationen an alle SCM-Studenten erfolgte zeitlich versetzt, nachdem wenige Kommilitonen auf die Information in WhatsApp reagierten. Auch eine erneute Erinnerung hat kein Erfolg gezeigt. Daraufhin wurde die Info per Mail über den SCM-INF-Verteiler an alle SCM-Studierenden verteilt:

![Mail](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Chatbot.png)

Leider hat sich auch hier gezeigt, dass wenige bereit waren, den Chatbot auf Basis der Mail zu testen. Daher setzen wir als Projektteam unserer Hoffnung in die Präsentation unserer Chatbots am 06.10 und dem Roll-Out am HHZ-Projekttag (09.10).

---------------
[Zurück zu Home](Home)