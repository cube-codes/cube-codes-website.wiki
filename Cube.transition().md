----------------------
Cube.Move(Face face): Dreht das Face f im Uhrzeigersinn um 90 Grad

Hart verdrahtet werden zuerst die folgenden Permutationen und Umorientierungen definiert

> face=F: 
> PCorner=(2,1,4,3,7,5,6,0)
> PEdge=(4,1,2,3,8,0,6,7,5,9,10,11)
> OCorner=(2,0,1,0,2,0,0,1)
> OEdge=(0,0,0,0,1,1,0,0,0,0,0,0)
> face=R: 
> PCorner=(1,3,0,2,4,5,6,7)
> PEdge=(0,5,2,3,4,9,1,7,8,6,10,11)
> OCorner=(1,2,2,1,0,0,0,0)
> OEdge=(0,0,0,0,0,1,1,0,0,0,0,0)
> face=U: 
> PCorner=(0,1,3,5,2,4,6,7)
> PEdge=(1,2,3,0,4,5,6,7,8,9,10,11)
> OCorner=(0,0,0,0,0,0,0,0)
> OEdge=(0,1,0,1,0,0,0,0,0,0,0,0)
> face=B: 
> PCorner=(0,6,2,1,4,3,5,7)
> PEdge=(0,1,6,3,4,5,10,2,8,9,7,11)
> OCorner=(0,1,0,2,0,1,2,0)
> OEdge=(0,0,1,0,0,0,0,0,0,0,1,0)
> face=L: 
> PCorner=(0,1,2,3,5,6,7,4)
> PEdge=(0,1,2,7,3,5,6,11,8,9,10,4)
> OCorner=(0,0,0,0,1,2,1,2)
> OEdge=(0,0,0,1,0,0,0,0,0,0,0,1)
> face=D: 
> PCorner=(7,0,2,3,4,5,1,6)
> PEdge=(0,1,2,3,4,5,6,7,11,8,9,10)
> OCorner=(0,0,0,0,0,0,0,0)
> OEdge=(0,0,0,0,0,0,0,0,1,0,1,0)

Mit dieser Information werden die neuen Permutationen und Orientierungen berechnet:

PermutationDerKanten=PEdge.inverse()*PermutationDerKanten
PermutationDerEcken=PCorner.inverse()*PermutationDerEcken
OrientierungDerKanten=PEdge(OrientierungDerKanten)+OEdge
OrientierungDerEcken=PCorner(OrientierungDerEcken)+OCorner

In dieser Formel werden die folgenden Operationen der Klassen Permutation und Orientierung verwendet (siehe Java quellcode oder fragen)
* Permutation(Liste) sortiert eine Liste gleicher Länge entsprechend um 
* Permutation.inverse() die inverse Permutation (suche für jede Zahl auf welchem Platz sie ist, das ergibt eine neue Liste die die Zahlen 0....n enthält)
* Permutation1*Permutation2 die Multiplikationen zweier Permutatione (Bei jeder Zahl 0...n erstmal sehen, auf welchen Platz es Permutation2 schickt, und dann Permutation1)
* Orientierung+Orientierung wird  pro Eintrag addiert modulo 2 oder 3

PS: Die Permutationen und Umorientierungen für die Mitten bei den zusätzlichen Zügen muss ich mir kurz überlegen und vor allem dann ausprobieren

