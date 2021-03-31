Cube Codes stellt einen digitalen Rubicks Cube zum Einsatz im Schulunterricht zur Verfügung.  Das Projekt wird aktuell gemeinsam entwickelt von der Universität Hamburg, der Technischen Hochschule Rosenheim, und der Städtischen Realschule für Mädchen Rosenheim, Initiatoren sind Lukas, Simon und Wolfgang Lentner. Kontakt unter simon.lentner@uni-hamburg.de. Das parallele Pilotprojekt im Schulunterricht findet sich in http://mint.lentner.net/index.php?title=Rubik  

Das Programm ist in Javascript geschrieben und läuft vollständig im Browser https://ide.cube.codes/app/, es wird in GitHub gehosted  https://github.com/cube-codes/. Es bietet zuallererst einen animierten Rubicks-Würfel, der mit der Maus in Perspektive bewegt werden kann.
Es gibt Knöpfe für die Auführung von Zügen, das Zurücksetzen auf den gelösten Würfen, das Mischen, auch das Mischen-durch-Zerlegen (wodurch i.d.R. die Lösbarkeit verloren geht, s.u.). Unten findet sich eine History, in der zurückgesprungen werden kann, um Zugfolgen analysieren zu können. Der aktuelle Zustand (inkl. History etc) kann als JSON exportiert werden, der dann entweder als 30 Tage gültiger Link z.B. per Email verschickt werden kann, oder in einer eigenen Weblocation dauerhaft hinterlegt und zugänglich gemacht werden, wie unten:

![CubeCodes1](https://user-images.githubusercontent.com/56647417/113137760-3c6aa780-9225-11eb-9bc4-c852bb91735d.png)
https://ide.cube.codes/app/?init=loadFromUrl&url=https://github.com/cube-codes/cube-codes-website/files/6236242/FirstScreenshot.txt

Des weiteren gibt rechts es ein Scriptfenster, in dem in der nativen Sprache Javascript Zugriff auf alle Objekte und Funktionen besteht. Damit bietet sich im fortgeschrittenen Schuleinsatz mit Schwerpunkt Programmierung die Möglichkeit, Algorithmen und Analyse Tools zu programmieren. Außerdem ist die Entwicklung der Funktionen von der Verfügbarkeit von Knöpfen in der UI losgekoppelt. Es können dort auch eigene Funktionen definiert werden und demnächst auch als abgespreicherte Codeteile mit "include" eingebunden werden. Damit könne Bibliotheken von Funktionen oder zur Verschönerungen/Vereinfachung des Codes für den Schuleinsatz aufgebaut werden.

Insgesamt gibt es aktuelle z.B. folgende Möglichkeiten:

* **Eingeben von Zügen** in verschiedenen Formaten, vor allem als Strings im [WCA Standard Züge](https://www.worldcubeassociation.org/regulations/translations/german/#article-12-notation), damit kann im Schuleinsatz ein Lexikon von häufig auftretenden Zugfolgen und Strategien angelegt werden. Beispielsweise der folgende Zug zum lösen der dritten Ebene

![ZugClaudia](https://user-images.githubusercontent.com/56647417/113139793-dc293500-9227-11eb-8d51-9551ee51595a.png)
https://ide.cube.codes/app/?init=loadFromUrl&url=https://github.com/cube-codes/cube-codes-website/files/6236315/ZugClaudia.txt

Weitere Beispiele, hier für den 4x4x4 Würfel:

![MoreMoves](https://user-images.githubusercontent.com/56647417/113145633-f286bf00-922e-11eb-8fa5-771045bb45c3.png)
https://ide.cube.codes/app/?init=loadFromUrl&url=https://github.com/cube-codes/cube-codes-website/files/6236582/MoreMoves.txt


* **Eingabe oder Ausgabe** vom Würfel-Zustand als Text: Damit können z.B. Beispiel-Situationen oder der Zustand eines realen Würfels eingegeben werden. 

![ExportImport](https://user-images.githubusercontent.com/56647417/113142580-560eed80-922b-11eb-8d08-0ed05414d19e.png)
https://ide.cube.codes/app/?init=loadFromUrl&url=https://github.com/cube-codes/cube-codes-website/files/6236446/ExportImport.txt

* **Programmieren von Algorithmen:** Im folgenden wurde ein vollständiger Lösungsalgorithmus mit verschiedenen Schritten im Scriptfenster implementiert. Diese Möglichkeiten eigenen sich zum fortgeschrittenen Schuleinsatz in einem Projekt zum Thema Programmierung.

![MRSAlgorithmus](https://user-images.githubusercontent.com/56647417/113184650-bca90100-9255-11eb-9e3d-5a58d3cd74f3.png)
https://ide.cube.codes/app/?init=loadFromUrl&url=https://github.com/cube-codes/cube-codes-website/files/6238285/MRSAlgorithmus.txt


* **Permutationen:** In der mathematischen Behandlung des Rubicks Würfels werden Zustände als Permutationen und Drehzahlen codiert. Damit konnte z.B. geklärt werden, welche Würfelzustände durch Züge überhaupt lösbar sind (etwa wenn der Würfel zerlegt und falsch wieder zusammengebaut wurde). Diese Möglichkeiten eigenen sich zum fortgeschrittenen Schuleinsatz in einem Projekt zum Thema Permutationen. 

![Permutations](https://user-images.githubusercontent.com/56647417/113183083-eb25dc80-9253-11eb-8626-128697950f03.png)
https://ide.cube.codes/app/?init=loadFromUrl&url=https://github.com/cube-codes/cube-codes-website/files/6238229/Permutations.txt





