# Vom Prototypen zum Chatbot

In diesem Kapitel wird dargestellt, welche Aktionen durchgeführt werden mussten, um den [Chatfuel-Prototypen](Chatfuel) als Chatbot **Scotty** zu überführen, damit dieser vom HHZ übernommen werden kann. Des Weiteren wird 

## Vorgehen bei der Umstellung

Auf Basis der Architektur des Chatfuel-Prototypen wurden die einzelnen Services auf eine allgemeine HHZ-Kennung, Mailadresse sowie Benutzerkennung, umgestellt:

![Architektur Chatfuel Prototyp](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/ArchitekturChatfuel2.PNG)

Für nachfolgende Services wurde ein eigenständiges, HHZ-spezifisches Konto erstellt:
* Google-Konto für Google-Docs und Google-Kalender
* Twitter-Konto für die Darstellung der Tweets
* Microsoft-Konto für die Nutzung des QnA-Makers
* Github-Konto für die Nutzung des NodeJS-Plattformanbieters Glitch 
* Trello-Konto für die Nutzung des Masterthesen-Boards

Für **Zapier** wurde die Mailadresse getauscht und die jeweiligen Zaps (Applikationen innerhalb von Zapier) auf die HHZ-spezifischen Konten umgestellt. Bei **Chatfuel** selbst, konnte der entwickelte Bot geklont werden und steht demzufolge dem HHZ eigenständig zur Verfügung. Auch hier wurden die Konten, die innerhalb von Chatfuel adressiert wurden (bspw. Mailadresse), umgestellt.

## Kostenbetrachtung

Bei der Überführung des Bots ans HHZ wurde eine Kostenbetrachtung durchgeführt, indem sämtliche Services im Hinblick auf ihre Kosten untersucht wurden. Diese Untersuchung wird im Folgenden dargestellt:

**Chatfuel:**
- bietet eine kostenpflichtige Version an, damit die Info "Create a bot on chatfuel" im Menü entfernt wird:
![Persistent Menu](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/PersistenMenu.png)
Die Kosten belaufen sich auf 30 $ pro Monat.




## Content-Management über Google-Docs

Link zu dem Menü via Google-Docs


---------------
[Zurück zu Home](Home)