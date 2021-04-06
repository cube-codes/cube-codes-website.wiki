Cube Codes ist ein digitaler Rubiks Cube, intendiert zum Einsatz im Schulunterricht.  Das Projekt wird aktuell gemeinsam entwickelt von der Technischen Hochschule Rosenheim, der Universität Hamburg, und der Städtischen Realschule für Mädchen Rosenheim, Initiatoren sind Lukas, Simon und Wolfgang Lentner. Kontakt unter simon.lentner@uni-hamburg.de. Das parallele Pilotprojekt im Schulunterricht findet sich in http://mint.lentner.net/index.php?title=Rubik  

Das Programm ist in Javascript geschrieben und läuft vollständig im Browser https://ide.cube.codes/app/, es wird in GitHub gehosted  https://github.com/cube-codes/. Es bietet zuallererst einen animierten Rubiks-Würfel, der mit der Maus in Perspektive bewegt werden kann.
Es gibt Knöpfe für die Auführung von Zügen, das Zurücksetzen auf den gelösten Würfen, das Mischen, auch das Mischen-durch-Zerlegen (wodurch i.d.R. die Lösbarkeit verloren geht, s.u.). Unten findet sich eine History, in der zurückgesprungen werden kann, um Zugfolgen analysieren zu können. Der aktuelle Zustand (inkl. History etc) kann als JSON exportiert werden, der dann entweder als 30 Tage gültiger Link z.B. per Email verschickt werden kann, oder in einer eigenen Weblocation dauerhaft hinterlegt und zugänglich gemacht werden, wie unten:

![CubeCodes1](http://www.math.uni-hamburg.de/home/lentner/Rubik/Beispiele/FirstScreenshot.png)
<!---https://ide.cube.codes/app/?init=loadFromUrl&url=https://www.math.uni-hamburg.de/home/lentner/Rubik/Beispiele/FirstScreenshot.json--->

https://ide.cube.codes/app/?init=loadFromUrl&url=https://share-repository.cube.codes/v1/appStates/457ddbc7-cb1f-4fc8-ab8c-0898cdc55581

Des weiteren gibt rechts es ein Scriptfenster, in dem in der nativen Sprache Javascript Zugriff auf alle Objekte und Funktionen besteht. Damit bietet sich im fortgeschrittenen Schuleinsatz mit Schwerpunkt Programmierung die Möglichkeit, Algorithmen und Analyse Tools zu programmieren. Außerdem ist die Entwicklung der Funktionen von der Verfügbarkeit von Knöpfen in der UI losgekoppelt. Es können dort auch eigene Funktionen definiert werden und sogar als externe abgespreicherte Codeteile eingebunden werden. Damit könne Bibliotheken von Funktionen oder zur Verschönerungen/Vereinfachung des Codes für den Schuleinsatz aufgebaut werden.

Insgesamt gibt es aktuelle z.B. folgende Möglichkeiten:

* **Eingeben von Zügen** in verschiedenen Formaten, vor allem als Strings im [WCA Standard Züge](https://www.worldcubeassociation.org/regulations/translations/german/#article-12-notation), damit kann im Schuleinsatz ein Lexikon von häufig auftretenden Zugfolgen und Strategien angelegt werden. Beispielsweise der folgende Zug zum lösen der dritten Ebene

![CubeCodes1](http://www.math.uni-hamburg.de/home/lentner/Rubik/Beispiele/ZugClaudia.png)

https://ide.cube.codes/app/?init=loadFromUrl&url=https://share-repository.cube.codes/v1/appStates/ec5a142c-a6af-4f62-b4ce-52f4b2982b54

Weitere Beispiele, hier für den 4x4x4 Würfel:

![CubeCodes1](http://www.math.uni-hamburg.de/home/lentner/Rubik/Beispiele/MoreMoves.png)

https://ide.cube.codes/app/?init=loadFromUrl&url=https://share-repository.cube.codes/v1/appStates/52683d06-751f-47e5-9c1f-48c72227d498

* **Eingabe oder Ausgabe** vom Würfel-Zustand als Text: Damit können z.B. Beispiel-Situationen oder der Zustand eines realen Würfels eingegeben werden. 

![CubeCodes1](http://www.math.uni-hamburg.de/home/lentner/Rubik/Beispiele/ExportImport.png)

https://ide.cube.codes/app/?init=loadFromUrl&url=https://share-repository.cube.codes/v1/appStates/50e12589-8848-401a-9943-15e6e2b15ae0

* **Programmieren von Algorithmen:** Im folgenden wurde ein vollständiger Lösungsalgorithmus mit verschiedenen Schritten im Scriptfenster implementiert. Diese Möglichkeiten eigenen sich zum fortgeschrittenen Schuleinsatz in einem Projekt zum Thema Programmierung.

![CubeCodes1](http://www.math.uni-hamburg.de/home/lentner/Rubik/Beispiele/MRSAlgorithmus.png)

https://ide.cube.codes/app/?init=loadFromUrl&url=https://share-repository.cube.codes/v1/appStates/3b3cd7e4-eac3-4309-85ac-ed4b10a983be

* **Permutationen:** In der mathematischen Behandlung des Rubicks Würfels werden Zustände als Permutationen und Drehzahlen codiert. Damit konnte z.B. geklärt werden, welche Würfelzustände durch Züge überhaupt lösbar sind (etwa wenn der Würfel zerlegt und falsch wieder zusammengebaut wurde). Diese Möglichkeiten eigenen sich zum fortgeschrittenen Schuleinsatz in einem Projekt zum Thema Permutationen. 

![CubeCodes1](http://www.math.uni-hamburg.de/home/lentner/Rubik/Beispiele/Permutations.png)
https://ide.cube.codes/app/?init=loadFromUrl&url=https://github.com/cube-codes/cube-codes-website/files/6238229/Permutations.txt

https://ide.cube.codes/app/?init=loadFromUrl&url=https://share-repository.cube.codes/v1/appStates/a452e144-553d-4531-beee-89fad36808dd



