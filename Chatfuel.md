# Prototyp Chatfuel

In diesem Kapitel wird der [Prototyp Chatfuel](https://chatfuel.com/bot/HHZ-SCM-als-Data-Product-403363433393802) vorgestellt, der als einer von zwei Prototypen während dem Modul 2 in einen Go-Live ging. Der Prototyp wurde mittels des Bot-Builders [Chatfuel](https://chatfuel.com/) erstellt. Dieser ist eng mit Facebook verzahnt, weswegen der Facebook Messenger als Plattform für die Interaktion ausgewählt wurde.

In den folgenden Unterkapiteln werde ich einmal auf die [Architektur des Prototypen](https://github.com/cdeck3r/SCM-DataProduct/wiki/Chatfuel/#prototyp-architektur), sowie auf die vorhandenen [Features](https://github.com/cdeck3r/SCM-DataProduct/wiki/Chatfuel/#features) eingehen. Zudem wird am Ende dieser Wiki-Seite ein [Ausblick](https://github.com/cdeck3r/SCM-DataProduct/wiki/Chatfuel/#ausblick) auf weitere Möglichkeiten im Einsatz mit Chatfuel gegeben.

### Prototyp-Architektur

Für den Prototypen wurde nachfolgende Architektur ausgewählt und umgesetzt:
![Architektur Chatfuel Prototyp](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/ArchitekturChatfuel2.PNG)

Die Bot-Plattform Chatfuel ist als zentrale Bot-Technologie gesetzt. Sie empfängt, interpretiert und antwortet auf alle Eingaben des Users. Die User-Schnittstelle ist dabei der Messenger von Facebook.
Die Plattformen [Zapier](https://zapier.com/), sowie [Glitch](https://glitch.com/) wurden zur Integration weitere Features eingesetzt und werden via [Chatfuel JSON API](https://blog.chatfuel.com/help/facebook-messenger/plugins/json-plugin/) angesprochen. In Zapier sind die Integration von Trello, Twitter, GoogleDocs und Google Kalender gebündelt. In Glitch wurde die Integration mit dem [QnA-Maker](https://qnamaker.ai/) von Microsoft abgebildet. Zudem entscheidet Glitch, ob bei einer Eingabe des Users die Google Suche bemüht wird. 

Auf Basis der Eingabe interpretiert Chatfuel via definiertem Workflow, welche Aktionen durchzuführen sind. 
Folgende Vorgaben / Ziele wurden im Prototypen umgesetzt:
* Ziel ist es, auf alle Eingaben zu reagieren -> **immer antworten**
* Ziel ist es, auf Eingaben unterschiedlich zu reagieren -> **Alternativen bieten**
* Ziel ist es, auf unterschiedlich gestellte Fragen zu agieren -> **Natural Language Processing**
* Ziel ist es, eine ständige Verbesserung im Antwortverhalten zu erzielen -> **Evolution** 
* Ziel ist es, den Bot als zentrale Schnittstelle zum HHZ zu etablieren -> **Integration**

Wie wurden die Vorgaben im Bot umgesetzt? Dies wird im nachfolgenden Features Kapitel dargestellt:

### Features

**_Immer Antworten_:**

Alle Eingaben des Users werden prozessiert. Dies ist sichergestellt, da es eine definierte "Default Answer" gibt, die immer dann zum Einsatz kommt, wenn kein anderer Workflow angesprochen wurde.

**_Alternativen bieten_:**

Die Eingaben des User werden unterschiedlich prozessiert. Abgebildet werden folgende Themen:
* Small Talk via [AI Rules](http://docs.chatfuel.com/ai/ai-documentation/ai-setup) in Chatfuel 
* Komplexe Fragen via [Knowledge-Base](https://github.com/cdeck3r/SCM-DataProduct/wiki/Chatbot:-Wissensdatenbank) im QnA-Maker sowie [Google-Suche](http://docs.chatfuel.com/plugins/plugin-documentation/google-search) via Chatfuel
* Support anbieten via [Live Chat](http://docs.chatfuel.com/plugins/plugin-documentation/live-chat) sowie [Mail](http://docs.chatfuel.com/tips-and-tricks/integrations/sending-user-feedback-to-your-email) in Chatfuel

**_Natural Language Processing_:**

Das Thema NLP wurde via QnA-Maker von Microsoft umgesetzt, da dieses Bot-Framework ein NLP standardmäßig unterstützt. Die Integration mit Chatfuel erfolgte via JSON API. Als Middleware zwischen den beiden Bot-Frameworks agiert Glitch (Cloud-Infrasturktur mit NodeJS-Engine). Hier läuft eine programmierte [NodeJS App](https://glitch.com/edit/#!/hhzbot).

**_Evolution_:**

Damit der Bot ständig weiterentwickelt werden kann und sowohl gezielter als auch besser auf Eingaben der User reagiert, werden die Analyse-Möglichkeiten von Chatfuel und dem Facebook-Messenger selber genutzt.

Chatfuel bietet in seinem [Analyse-Bereich](http://docs.chatfuel.com/analytics/analytics-guides/tracking-performance) standardmäßig u.a. folgende Statistiken zur Verbesserung des Antwortverhaltens an:

![User Input](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/AnalyseUserInput.PNG)

Auflistung von User-Inputs, der nicht direkt von Chatfuel verarbeitet wurden. Diese wurden dann an die Knowledge-Base weitergegeben oder von Google beantwortet

![Komplexe Eingaben](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/AnalysenKomplexeFragen.PNG)

In dieser Auswertung wird dargestellt, wie die Steuerung der Nutzer erfolgt.

![Steuerung der Nutzer](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/AnalyseBlocksButtons.PNG)

Zudem können Third-Party Analytics mit Chatfuel verbunden werden. Zur Verfügung stehen [dashbot.io](https://www.dashbot.io/), [YandesMetrica](https://metrica.yandex.com/about?) sowie [botanalytics](https://botanalytics.co/).

Der Facebook-Messenger dokumentiert standardmäßig alle empfangenen und gesendete Nachrichten. Damit können alle Gespräche zwischen dem Bot und den Usern bei Bedarf verifiziert und qualitätsgesichert werden. 

**_Integration_:**

Chatfuel bietet eine Vielzahl an Integrationsmöglichkeiten mit anderen Plattformen oder Produkten an:

![Integration Chatfuel](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Integration.PNG)

Des Weiteren bietet Chatfuel mit dem JSON API-Plugin eine Schnittstelle an, um weitere Services anzusprechen. So wurde u.a. auch die Kommunikation mit Glitch hergestellt.

Insgesamt wurden im Prototypen bisher die Dienste mit den Use-Cases 
* **Trello** -> aktive Information bei neuen Themen für die Masterthesis
* **Twitter** -> aktive Information bei neuen Tweets vom HHZ
* **GoogleDocs** -> automatische Dokumentation von bspw. Ergebnissen, Umfragen aber auch Content-Pflege
* **Google Suche** -> suche Ergebnisse auf hhz.de
* **Google Calendar** -> Suche nach Terminen, Abonniere Erinnerungen an Vorlesungen (24h vor Beginn)
* **QnA-Maker** -> suche nach Antworten in der FAQ
* **Zapier** -> Plattform zur Integration
* **Glitch** -> Middleware (NodeJS-Engine) zum Anbinden von weiteren Plattformen

integriert. 

### Ausblick

**Allgemein**

Der Bot kann als zentrale Anlaufstelle für das HHZ von den Studierenden und Interessenten genutzt werden. Die User haben das Gefühl permanent Teilhaber des Service SCM zu sein. Sie können bei Neuigkeiten informiert werden (u.a. Tweets, Masterthesis, sonstige Information via Broadcast), können direkt alle ihre Fragen stellen und erhalten eine sofortige Antwort. Sie werden an Vorlesungen erinnert, können den Studienkalender durchsuchen und in Kontakt mit den Dozenten treten (via Support).
Für die Mitarbeiter des HHZ kann der Chatbot bei der Kommunikation und Verbreitung von Informationen unterstützen. Die Hoffnung ist, dass Studierende sowie Interessenten den Bot aktiv nutzen und bei Fragen rund um das Studium diesen befragen. Damit sollte der Aufwand für die Betreuung der Studierenden deutlich reduziert werden können. Die Reduzierung kann durch die Evolution des Bots weiter erhöht werden.

**Bot veröffentlichen** 

Die Integration des Bots ist dabei einfach und schnell umsetzbar. Über die Facebook-Seite des HHZ, kann der Bot direkt hinterlegt werden und ist so für Interessenten und Studierende nutzbar. Dies wurde auch im Projekt so durchgeführt:

![Facebook](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Facebook.PNG)

Des Weiteren bietet der Chatfuel eine [Landing-Page für den Bot](https://chatfuel.com/bot/HHZ-SCM-als-Data-Product-403363433393802) an sowie eine vorgefertigte Webseiten-Integration, sodass der Bot direkt in der HHZ-Homepage hinterlegt werden kann.

**Weitere Einsatzmöglichkeiten**

Nachfolgend werden noch weitere Use-Cases in Verbindung mit dem Chatbot vorgestellt, die umgesetzt werden können:
* Schnelle Umfragen erstellen zu Vorlesungseinheiten
* Information verbreiten, dass Noten im HIP hinterlegt wurden
* Integration mit u.a. Instagram, LinkedIn oder Youtube analog Twitter
* Integration mit Slack (bspw. Integration mit dem Dozenten-Slack zur Versorgung des Bots)
* ...
--------------
[Zurück zu Home](Home) oder weiter zu [Prototyping](Prototyping) 