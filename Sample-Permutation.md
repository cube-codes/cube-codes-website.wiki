https://ide.cube.codes/app/?init=loadFromUrl&url=https://share-repository.cube.codes/v1/appStates/33a38608-b68d-4914-87d2-0d3cc2f76d6f

CUBE.setSolved();

// Cube nach Permutation
let PERMUTATIONCONVERTER=new PermutationCubeStateConverter(CUBE.cube.spec);

let ZustandAlsPermutation=PERMUTATIONCONVERTER.fromCubeState(CUBE.cube.getState());
UI.log("Gelöster Würfel als Permutation: "+ZustandAlsPermutation.toString());

CUBE.shuffleByMove(20);

let ZustandAlsPermutation2=PERMUTATIONCONVERTER.fromCubeState(CUBE.cube.getState());
UI.log("Gemischter Würfel als Permutation: "+ZustandAlsPermutation2.toString());

//Cube aus Permutation
let ZustandAlsPermutation3= new PermutationCubeState(CUBE.cube.spec,
[ [3,7,1,2,6,4,0,5], [0,10,8,11,3,2,9,5,7,4,6,1], [2,3,4,1,5,0]],
[ [2,2,0,0,0,0,0,2],[1,1,0,0,0,0,0,1,0,0,0,0], [0,0,0,0,0,0]]
);
UI.log("Neuer Würfel aus Permutation: "+ ZustandAlsPermutation3.toString());
await CUBE.cube.setState(PERMUTATIONCONVERTER.toCubeState(ZustandAlsPermutation3));

//Orbits
UI.log("Orbit des ersten Würfels:"+ZustandAlsPermutation.getColor3Orbit(CUBE.cube.spec).toString());
UI.log("Lösbarkeit des ersten Würfels:"+ZustandAlsPermutation.getColor3Orbit(CUBE.cube.spec).isSolvable());
UI.log("Orbit des zweiten Würfels:"+ZustandAlsPermutation2.getColor3Orbit(CUBE.cube.spec).toString());
UI.log("Lösbarkeit des zweiten Würfels:"+ZustandAlsPermutation2.getColor3Orbit(CUBE.cube.spec).isSolvable());
UI.log("Orbit des zweiten Würfels:"+ZustandAlsPermutation3.getColor3Orbit(CUBE.cube.spec).toString());
UI.log("Lösbarkeit des zweiten Würfels:"+ZustandAlsPermutation3.getColor3Orbit(CUBE.cube.spec).isSolvable());