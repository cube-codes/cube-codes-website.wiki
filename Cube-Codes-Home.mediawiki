Das Projekt ist in Javascript geschrieben und läuft vollständig im Browser https://ide.cube.codes/app/, das Projekt wird in GitHub gehosted  https://github.com/cube-codes/. Es bietet zuallererst einen animierten Rubicks-Würfel, der mit der Maus in Perspektive bewegt werden kann.
Es gibt Knöpfe für die Auführung von Zügen, das Zuräcksetzen auf den gelösten Würfen, das Mischen, auch das Mischen-durch-Zerlegen (wodurch i.d.R. die Lösbarkeit verloren geht, s.u.). Unten findet sich eine History, in der zurückgesprungen werden kann, um Zugfolgen analysieren zu können. Für den aktueller Zustand (inkl. History) kann über "share" ein Link generiert werden, der z.B. per Email verschickt werden kann und 30 Tage gültig ist. Alternativ kann der aktuelle Zustand auch in einer eigenen Weblocation dauerhaft hinterlegt und zugänglich gemacht werden (z.B. in diesem Wiki)

![CubeCodes1](https://user-images.githubusercontent.com/56647417/113137760-3c6aa780-9225-11eb-9bc4-c852bb91735d.png)
https://ide.cube.codes/app/?init=loadFromUrl&url=https://github.com/cube-codes/cube-codes-website/files/6236242/FirstScreenshot.txt

Des weiteren gibt es ein Scriptfenster, in dem in Javascript Zugriff auf alle internen Funktionen besteht. Dadurch ist die Entwicklung der Funktionen von der Verfügbarkeit von Knöpfen in der UI losgekoppelt, vor allem aber bietet sich die Möglichkeit, Entwicklung von Algorithmen im Schuleinsatz. Es können auch Funktionen definiert werden etc. Aktuell speichern wir den Code mit Share oder als Text, aber demnächst sollen abgespreicherte Codeteile mit "include" eingebunden werden. Damit könne Bibliotheken von Funktionen oder auch nur "Verschönerungen" des Codes für den Schuleinsatz aufgebaut werden.
Insgesamt gibt es aktuelle z.B. folgende Möglichkeiten:

* Eingeben von Zügen in verschiedenen Formaten, vor allem als Strings im WCA Standard Format, damit kann ein Zuglexikon angelegt werden.

SCREENSHOT
LINK irgendein krasser Zug

* Eingaben oder Ausgeben vom Würfel-Zustand als Text, damit z.B. Beispielsituationen eingegeben werden können.

SCREENSHOT
LINK irgendein interessanter Zustand, z.B.

* Programmieren von Algorithmen

SCREENSHOT
LINK zu dem fertigen Programm für erste Ebene

* Permutationen

............


Version 1. TODOs für Version 2:
* Kleineres wie Include und Farben
* Graphisches wie andere Knöpfe, y-Knopf, Bessere Grafik mit Lichtquellen Material
* Dokumentation
* Fähigkeit zum Ändern und Deployement (aktuelle macht das immer Lukas Lentner)
* Anbindung des Modells an eine Standard Math Library mit Permutationen
*




