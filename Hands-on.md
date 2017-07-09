# Hands-on

In diesem Wiki-Kapitel werden die einzelnen Chatbots vorgestellt, die für eine nähere Betrachtung und Entwicklung ausgewählt wurden. Chatbots, die während dem Hands-on einen vielversprechenden Eindruck hinterlassen haben, wurden als Prototypen weiterentwickelt.

### Chatbot via Telegramm (Botfather)

In diesem Kapitel wird das Hands-On mit Botfather, dem Chatbot-Verfahren von Telegramm dargestellt.

Der Autor ist dem Tutorial von [Tutonaut](https://www.tutonaut.de/anleitung-einfuehrung-in-telegram-bots-nachrichten-und-dateien-aus-dem-terminal-senden/) gefolgt und stellt hierbei die Schritte dar.

Zu Beginn muss der Kontakt BotFather in Telegramm hinzugefügt werden. Über den Befehl "/start" wird eine Chat-Funktion gestartet, die das Ziel hat, einen beliebigen Bot neu anzulegen:

![BotFather](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/29D7545C-C6B0-45F3-929D-6A78983E8A8A.PNG)

Nach diversen Einstellungen (u.a. Namen, Beschreibung, Sprache...) ist der fertige Bot angelegt und der User erhält einen API-Token, der es erlaubt, den Bot via HTTP aufzurufen.

Über curl und der Chat-ID des Chats ist es nun möglich, mit dem User zu chatten. Telegramm wird hierbei als Schnittstelle genutzt. Die API von Telegramm können Sie [hier](https://core.telegram.org/bots/api) nachlesen.
------------
[Zurück zu Home](Home)

