# 3-Day Challenge

Zu Beginn des Moduls "Projekt 2" hat sich das Projektteam dazu entschlossen, eine 3-Day Challenge durchzuführen. 
Gründe hierfür waren:

* die Möglichkeit mehrere Tage am Stück für das Projekt zu arbeiten
* zusammen (vor Ort) arbeiten, diskutieren und gemeinsam gestalten zu können
* auf einem neutralen Boden andere/neue Ideen entwickeln
* als Team zusammenwachsen
* der Zeitpunkt, da Projekt 1 erfolgreich abgeschlossen wurde

Nach mehrtägiger Suche hat sich das Team für Straßburg als Zieldestination entschieden und ein Apartment im Boulevard Tauler vom 09.06.17 bis 11.06.17 angemietet.


### Das Appartment
Um optimale Voraussetzungen für das Erreichen der Ziele zu schaffen, haben wir ein Apartment ausgewählt, das sowohl ein großzügiges Arbeitszimmer, als auch ein größeres Wohnzimmer zur Verfügung hat. 

**Der Eingangsbereich:**

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS.jpg)

**Das Arbeitszimmer:**

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(11).jpg)

**Blick aus dem Arbeitszimmer ins Wohnzimmer:**

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(10).jpg)

**Das Maskottchen :)**

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(1).jpg)


### Die Agenda / Vorbereitungen
Für die 3-Day Challenge haben wir folgende Agenda aufgestellt:

![Agenda](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(3).jpg)

Die einzelnen Tage werden in den folgenden Unterkapitel im Detail dargestellt.


### Tag 1

Am Anreisetag wurde die Zeit genutzt, um eine Bestandsaufnahme des aktuellen Projekts durchzuführen, sowie Verbesserungspotentiale gemeinsam festzustellen und diese zu besprechen. Der eigentliche Start der Challenge erfolgte danach mit einem gemeinsamen Kick-Off und dem Brainstorming, welche Themen in der Challenge bearbeitet werden sollten. 

Zu Beginn wurden mögliche Bots in einem gemeinsamen Brainstorming katalogisiert und aufgeschrieben.
Bei der Recherche der Bots kamen u.a. diverse Literaturen (u.a. com!, iX & heise), als auch diverse Internetseiten zum Einsatz:

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(4).jpg)

Aus diesem Brainstorming sind folgende Mindmaps entstanden:

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(5).jpg)

Funktionen, die für die Zielerreichung von Projekt 2 aus Teamsicht notwendig sind:

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(6).jpg)

Und zu guter Letzt die Kriterien, die für die jeweiligen Bots herangezogen wurden:

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(7).jpg)

Alles zusammen, im Arbeitszimmer:

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(8).jpg)

Nach dem erfolgreichem Arbeiten wurde noch zusammen gekocht und gegessen:

![Essen](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(9).jpg)


### Tag 2

Der Tag 2 war ein sehr intensiver Arbeitstag, an dem vor Allem das eigentliche Prototyping im Fokus stand. Aus den am Vortag im Brainstorming erarbeitet Bot-Frameworks, sowie die Funktionen und Kriterien, galt es nun diese im eigentlichen Hands-On auf "Herz und Nieren" zu prüfen.

Die jeweiligen Ergebnisse dieses Tages finden sich in dem eigenständigen Wiki-Kapitel [Hands-On](Hands-On) wieder.

Gegen Nachmittag/Abend stand Sightseeing auf dem Programm:

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/Image%20uploaded%20from%20iOS%20(12).jpg)

### Tag 3

Am Abreisetag stand laut Agenda das Thema Dokumentation und die Planung der Folgeaktivitäten auf dem Programm. 
Die meiste Zeit verbrachte das Projektteam aber weiterhin an den Prototypen und der Erkundung weitere Bot-Frameworks:

![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/IMG_20170611_150629.jpg)

Die Zeit konnte vom Team auch deshalb so genutzt werden, da die Dokumentationen kontinuierlich während der Challenge durchgeführt wurden. Die Planung für die Folgeaktivität war der letzt Programmpunkt. Es wurde besprochen, dass die erzeugten Ergebnisse Herrn Decker so schnell wie möglich dargestellt werden sollen, so dass der weitere Verlauf des Projektes besprochen und abgestimmt werden kann.

### Folgeaktivität
Die Vorstellung der Bots wurde am HHZ am 20.06.17 durchgeführt. Das zugehörige Protokoll (hier noch hinterlegen) ist im Wiki hinterlegt.

Folgende Bots wurden vorgestellt:

### Chatbot via Telegram (Botfather)

Der Autor ist dem Tutorial von [Tutonaut](https://www.tutonaut.de/anleitung-einfuehrung-in-telegram-bots-nachrichten-und-dateien-aus-dem-terminal-senden/) gefolgt und stellt hierbei die Schritte dar.

Zu Beginn muss der Kontakt BotFather in Telegramm hinzugefügt werden. Über den Befehl "/start" wird eine Chat-Funktion gestartet, die das Ziel hat, einen beliebigen Bot neu anzulegen.

Nach diversen Einstellungen (u.a. Namen, Beschreibung, Sprache...) ist der fertige Bot angelegt und der User erhält einen API-Token, der es erlaubt, den Bot via HTTP aufzurufen.

Über curl und der Chat-ID des Chats ist es nun möglich, mit dem User zu chatten. Telegramm wird hierbei als Schnittstelle genutzt. Die API von Telegramm können Sie [hier](https://core.telegram.org/bots/api) nachlesen.

### Ergebnis
Der Telegram-Bot lässt sich schnell und komfortabel via Chat anlegen. Doch um eine gewisse Funktionalität im Bot integrieren zu können, ist viel Aufwand notwendig. Telegramm stellt lediglich eine API zur Verfügung, die grundlegende Themen, wie das Versenden und Empfangen von Text, Ton und Bildmaterial erlaubt. Auch sind andere Funktionen die Telegram anbietet in der API hinterlegt. Doch eigentliche Funktionalitäten eines Bots, wie der Interpretation von Nachrichten, einer KI-Funktionalität, Wartungsschnittstellen und Monitoringverfahren sind nicht vorhanden. Diese Themen müssten nativ und aufwändig entwickelt werden. Aus diesen Gründen ist der Autor dazu übergegangen, einen weiteren Chatbot zu prüfen.


--------------
[Zurück zu Home](Home) oder weiter zu [Hands-On](Hands-On) 