# Projektorganisation

In dem Wiki-Artikel [Tools für die Kollaboration](https://github.com/cdeck3r/SCM-DataProduct/wiki/Tools-f%C3%BCr-die-Kollaboration) wurden bereits die einzelnen Tools vorgestellt, die während des Moduls "Projekt 1" ihren Einsatz fanden.

In diesem Kapitel wird nun beschrieben, wie die Integration dieser Tools durchgeführt und eine Projektorganisation aufgebaut wurde. Hierfür wird zu ebenfalls die Methodik Kanban kurz erläutert.

## Integration der Tools

Als zentrales Tool für die Kommunikation im Projekt wurde das Tool [Slack](https://slack.com/) benutzt. Um eine Integration der verschiedenen Tools zu ermöglichen wurden daher die weiteren Tools in Slack integriert. Slack bitte dafür hunderte Bots und Connected Apps an, die in einem [App Directory](https://slack.com/apps) gefunden werden können. Passend für unser Projekt konnte so die Integration der Tools Trello, Google-Docs, Appear und GitHub erfolgen: 

   ![Apps in Slack](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Slack_Apps.PNG)

Auch wurden weitere Bots hinzugefügt, wie beispielsweise ein Umfrage-Bot, mit denen schnell und einfach Umfragen untern den Projektmitgliedern durchgeführt und Online ausgewertet werden konnte:

![Umfrage-Bot](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Poll.PNG)

Durch personalisierte Konfigurationsmöglichkeiten der jeweiligen Apps können die Funktionen weiter auf die Bedürfnisse zugschnitten werden. So kann beispielsweise definiert werden, in welchen Channel welche App automatisiert Infos absetzt, wenn bestimmte Aktionen durchgeführt wurden. 
Für das Projekt 1 wurden die nachfolgenden Channels eröffnet um die Diskussionen zu kanalisieren und strukturieren zu können:

![Channels in Slack](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Slack_Channels.png) 

Der _General_-Channel ist für allgemeine Diskussionen und wichtige Anmerkungen zu dem Projekt eröffnet wurden. Hier wurden zum Beispiel die nächsten Treffen ausgemacht, oder auch via der App-Integration [Appear](appear.in) ein Chat-Raum eröffnet:
 ![Appear in Slack](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/AppearinSlack.PNG)

Im Channel _Brainstorming_ wurden neue Ideen im Bezug auf das Projekt besprochen und diskutiert.
Wenn die jeweilige Idee für gut und wichtig gehalten wird, wird ein separater Channel eröffnet, wie es bei _CustomerJourney_ geschehen ist. 

Im Channel _random_ wurden Diskussionen platziert die keinen direkten Mehrwert haben, als auch für das Absetzen von unwichtigen Infos.

Im Channel _Wiki_ wurden die Aufgaben und Infos besprochen, rund um das GitHub-Wiki, das als zentrale Projektdokumentation gilt und daher einen hohen Stellenwert besitzt.

**Wie sieht es also aus, wenn Bots in ein Channel schreiben?**

Wenn beispielsweise Trello-Karten erledigt oder bestimmte (definierbare) Aktionen auf Karten ausgeführt wurden (bspw. Karten erstellt, verändert, archiviert, gelöscht, Checkliste erstellt...) gibt es eine automatisierte Info in einem Slack-Channel (random oder Wiki, je nach Aktion). So werden die Informationen immer zentral gehalten und die Projektmitglieder werden bei Veränderungen immer pro-aktiv informiert und müssen nicht selbst nach den aktuellen Infos suchen. 
Im nachfolgenden Bild sind die automatisierten Notifications im Channel _Wiki_ abgebildet:

![Wiki-Bot](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Wiki_Bot.PNG)

Ein Klick auf den jeweiligen Link öffnet die spezifische Trello-Karte in Trello und ermöglicht einem so, sich detaillierter Infos zu der Aktion zu beschaffen, sofern gewünscht.

## Vorstellung Kanban

Kanban ist ursprünglich ein System das in Japan zur Produktionssteuerung entwickelt wurde.
Kanban bedeutet wörtlich "Karte" und identifiziert jede Komponente, die sich im Betrieb befindet.
Das System beruht auf dem "Holprinzip" auch Pull-Verfahren genannt. Karten werden demnach nicht von außen gesteuert zugewiesen, sondern "geholt".

Das System wurde auf die Softwareentwicklung übertragen. Karten stehen in diesem Zusammenhang, für Tätigkeiten oder Aufgabenpakete die noch erledigt werden müssen. Meist werden diese in einem Aufgaben-Pool abgelegt und jeder Teilnehmer des "Kanban-Boards" (an dem die Karten angebracht sind) holt sich seine Karten selbständig.

Einige wichtige Kernaspekte und Vorteile der Methodik werden im nachfolgenden aufgelistet:

* Visualisiere den Fluss der Arbeit
* Begrenze die Menge angefangener Arbeit
* Miss und steuere den Fluss
* Mache die Regeln für den Prozess explizit

Quellen: 
[Kanban-System: Gabler Wirtschaftslexikon](http://wirtschaftslexikon.gabler.de/Definition/kanban-system.html)
[Kanban (Softwareentwicklung): Wikipedia](https://de.wikipedia.org/wiki/Kanban_(Softwareentwicklung))


## Big-Picture Projektorganisation


------------------
[Zurück zu Home](Home) oder [Zurück zum Vorgehen](Vorgehen)