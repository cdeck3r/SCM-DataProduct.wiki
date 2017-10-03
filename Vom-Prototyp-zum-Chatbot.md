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
Chatfuel bietet eine kostenpflichtige Version an, damit die Info "Create a bot on chatfuel" im Menü entfernt wird:

![Persistent Menu](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/PersistenMenu.png)

Die Kosten belaufen sich auf 30 $ pro Monat. Dies ist für einen Einsatz am HHZ aber nicht notwendig.

**QnA-Maker**

Der QnA-Maker, indem die Knowledge-Base verwaltet wird, ist **aktuell** kostenlos. Nichtsdestotrotz ist in der FAQ des Services beschrieben, dass die [Aufrufe pro User dokumentiert](https://docs.microsoft.com/en-us/azure/cognitive-services/qnamaker/faqs) werden.

**Glitch**

Der Anbieter Glitch ist vollkommen kostenlos und kann daher uneingeschränkt genutzt werden.

**Zapier**

Zapier selbst bietet ein kostenloses, stark eingeschränkte Abonnement an, sowie weitere kostenpflichtige Alternativen.
Diese können unter nachfolgenden Link angesehen werden: [Abonnements Zapier](https://zapier.com/app/billing/plans).

Für den Einsatz am HHZ würde das kostenlose Abonnement nicht ausreichen, da hier nur 5 Anwendungen parallel laufen können, sowie maximal 100 Task pro Monat. Im Vergleich: Aktuell hat Scotty bereits 10 parallele Anwendungen in Zapier laufen.

Es existiert für Hochschulen und Universitäten aber ein kostenlose Abonnement für 6 Monate, das die gleiche Funktionalität wie eine kostenpflichtigen Alternative aufweist. Dies wurde hinterlegt. Demzufolge kann die Funktionalität für die nächsten 6 Monate kostenfrei genutzt werden. Ab dann muss entschieden werden, ob der Einsatz von **Scotty** dem HHZ ein Mehrwert bietet und wenn ja, welches Abonnement für den Einsatz ausreichend ist.
Selbstverständlich können die einzelnen Anwendung auch außerhalb von Zapier neuimplementiert werden.

**Alle weiteren Services können kostenlos genutzt werden**

## Content-Management über Google-Docs

Anbei noch ein Ausblick/Idee, wie Scotty weiter professionalisiert werden kann:

Aktuell wird GoogleDocs als Dokumentation von bspw. Umfragen, Feedback oder Gewinnspielen verwendet. Via Zapier kann GoogleDocs aber auch als eine Art Content-Management genutzt werden. So kann bspw. das Menü des Bots außerhalb vom Chatfuel-Dashboard gesteuert und aktualisiert werden. Dazu werden die Inhalte in einem Google-Docs Dokument gepflegt und bei einer Änderung wird das Bot-Menü aktualisiert.

Anbei ein [Video-Tutorial](http://www.craftain.com/project/create-a-facebook-messenger-bot-without-coding/lecture/adding-content-using-google-spreadsheets), wie dies durchgeführt werden kann. 



---------------
[Zurück zu Home](Home)