# Hands-on

In diesem Wiki-Kapitel werden die einzelnen Chatbots vorgestellt, die für eine nähere Betrachtung und Entwicklung aus der Challenge ausgewählt wurden. Chatbots, die während dem Hands-on einen vielversprechenden Eindruck hinterlassen haben, wurden als Prototypen weiterentwickelt.

## Chatbot via Telegram (Botfather)

In diesem Kapitel wird das Hands-On mit Botfather, dem Chatbot-Verfahren von Telegramm dargestellt.

Der Autor ist dem Tutorial von [Tutonaut](https://www.tutonaut.de/anleitung-einfuehrung-in-telegram-bots-nachrichten-und-dateien-aus-dem-terminal-senden/) gefolgt und stellt hierbei die Schritte dar.

Zu Beginn muss der Kontakt BotFather in Telegramm hinzugefügt werden. Über den Befehl "/start" wird eine Chat-Funktion gestartet, die das Ziel hat, einen beliebigen Bot neu anzulegen:

![BotFather](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/29D7545C-C6B0-45F3-929D-6A78983E8A8A.PNG)

Nach diversen Einstellungen (u.a. Namen, Beschreibung, Sprache...) ist der fertige Bot angelegt und der User erhält einen API-Token, der es erlaubt, den Bot via HTTP aufzurufen.

Über curl und der Chat-ID des Chats ist es nun möglich, mit dem User zu chatten. Telegramm wird hierbei als Schnittstelle genutzt. Die API von Telegramm können Sie [hier](https://core.telegram.org/bots/api) nachlesen.

### Ergebnis

Der Telegram-Bot lässt sich schnell und komfortabel via Chat anlegen. Doch um eine gewisse Funktionalität im Bot integrieren zu können, ist viel Aufwand notwendig. Telegramm stellt lediglich eine API zur Verfügung, die grundlegende Themen, wie das Versenden und Empfangen von Text, Ton und Bildmaterial erlaubt. Auch sind andere Funktionen die Telegram anbietet in der API hinterlegt. Doch eigentliche Funktionalitäten eines Bots, wie der Interpretation von Nachrichten, einer KI-Funktionalität, Wartungsschnittstellen und Monitoringverfahren sind nicht vorhanden. Diese Themen müssten nativ und aufwändig entwickelt werden. Aus diesen Gründen ist der Autor dazu übergegangen, einen weiteren Chatbot zu prüfen.


## Chatbot via Chatfuel (Facebook)

In diesem Kapitel wird das Hands-On mit Chatfuel dargestellt. Mit Chatfuel lassen sich vor Allem Facebook-Bots erstellen.
Der Autor hat Chatfuel mit Hilfe der Seite bereitgestellten Tutorials bearbeitet.
------------
[Zurück zu Home](Home)

