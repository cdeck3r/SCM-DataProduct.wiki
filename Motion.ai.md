# Prototyp via motion.ai

In diesem Kapitel wird der Chatbot Prototyp mit motion.ai vorgestellt, der als einer der zwei Prototypen während dem Modul 2 in den Go-Live ging. Der Prototyp wurde mit dem Botframework motion.ai erstellt. motion.ai bietet dem User ein Flow-gesteuertes Bot Interface, welches es ermöglicht durch das hinzufügen so genannter "Module" in einen Flow einen kompletten Chatbot zu erstellen.

### Features
motion.ai bietet durch die verschiedenen Module und den Flow Aufbau differenzierte Möglichkeiten zur Erstellung eines Chatbots. Die [Module](https://docs.motion.ai/v1.0/docs/what-are-modules) bieten u.a. folgenden Funktionen:

* **Bot Statement**: Funktioniert ähnlich einem "Free Form" Textfeld.
* **Multiple Choice**: Klassische Multiple Choice Frage mit vorgegebenen Antworten.
* **Phone Number collection**: Extrahiert und Validiert Telefonnummern basierend auf dem ausgewählten Land.  
* **Node.js**: Node.js Module sind der "Kern" von motion.ai. Sie bieten die Möglichkeit, direkt in motion.ai node.js Scripte auszuführen, ohne das extra node.js Server wie z.B. [Glitch](https://glitch.com/) benötigt werden. Dies ermöglicht eine sehr hohe Funktionsvielfalt. Einziger Nachteil dabei: Der node.js Code ist auf vorinstallierte [Libraries](https://github.com/MotionAI/nodejs-samples) beschränkt und ermöglicht kein zusätzliches Installieren von Custom Libraries. 




### Prototyp Architektur

Die Prototyp Architektur sah wie folgt aus: 
![](https://github.com/cdeck3r/SCM-DataProduct/blob/master/Bilder/motion%20ai%20flow.png)

Hauptbestandteil sind hier die beiden node.js Module, welche zur Integration von QnA Maker und externen Services genutzt werden.

### Integration

Integration des QnA Makers über node.js Modul.


### Gründe gegen die weitere Verwendung von motion.ai
Einer der Hauptgründe zur Verwendung von motion.ai waren die node.js Module, die es ermöglichen über Node.js viele verschiedene Funktionen einzubauen. Leider waren diese auch mit ein Grund gegen die Verwendung von motion.ai, da die Node.js Module kein nachträgliches installieren von JS Bibliotheken über npm Install zulassen und nur mit den bereits installierten [Bibliotheken](https://github.com/MotionAI/nodejs-samples) gearbeitet werden kann.
