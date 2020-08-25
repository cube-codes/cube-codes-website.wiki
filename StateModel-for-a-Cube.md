------------------
Enum Face: Nummeriert die Seitenflächen 0...5

F, R, U, B, L, D

-----------------
Enum Edges: Nummeriert die Kantensteine 0...11

UF,  UR, BU, LU, LF, FR, RB, BL, FD, RD, RD, DB, DL

Es gibt eine Funktion, die jeder Edge ein Paar von begrenzenden Faces zuordnet, wie im Namen schon sichtbar. 
Die REIHENFOLGE ist hierbei relevant für die Berechnung der Orientierung

PS: Bei NxNxN Würfel gibt es entsprechend mehr solcher Steine, das Paar begrenzender Faces bleibt aber als Funktion, 
die die Edge aber nicht mehr eindeutig definiert.

----------------------
Enum Corner:  Nummeriert die Ecksteine 0...7

DRF, DBR, UFR, URB,	ULF, UBL, DLB, DFL

Es gibt eine Funktion, die jeder Edge ein Tripel von begrenzenden Faces zuordnet, wie im Namen schon sichtbar. 
Die REIHENFOLGE ist GEGENUHRZEIGERSINN und die die genaue Reihenfolge ist hierbei relevant für die Berechnung der Orientierung

-----------------------
Enum Mid (NEW): Nummeriert die Mittensteine 0...5

RULD, BUFD, FRBL, DLUR, DFUB, LBRF
= F, R, U, B, L, D

Es gibt eine Funktion, die jeder Edge ein Quadrupen von begrenzenden Faces zuordnet, wie im Namen schon sichtbar. 
Die REIHENFOLGE ist GEGENUHRZEIGERSINN und die die genaue Reihenfolge ist hierbei relevant für die Berechnung der Orientierung


----------------------
Cube Model 

Ein State besteht aus:
* Permutation der Kanten (0...11)
* Permutation der Ecken (0...7) 
* Permutation der Mitten (0...5), wobei nur eine Teilmenge von Permutationen legal sind.
* Orientierung der Kanten (0...11 je eine Zahl 0,1 modulo 2)
* Orientierung der Ecken (0...7 je eine Zahl 0,1,2 modulo 3)
* Orientierung der Mitten (0...5 je eine Zahl 0,1,2,3 modulo 4)

Der Standard Würfel hat Färbungen der Faces 
F, R, U, B, L, D
BLUE, RED, YELLOW, GREEN, ORANGE, WHITE
