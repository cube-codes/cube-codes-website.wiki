------------------------------------------------------------------------------------
Cube.toColorString()

Wandelt einen Cube in einen String um, der die Farben auf jeder Seite darstellt. Ich verwende intern die folgende Nummerierung für die PositionOnFace
	             
	     +++++++         
	     ++876++       
	     ++543++         
	     ++210++        
	 +++++++++++++++++++++
	 +012++012++012++012++
	 +345++345++345++345++
	 +678++678++678++678++
	 ++++++++++++++++++++++
	     ++876++
	     ++543++
	     ++210++
	     +++++++
 
Man verdrahtet hart, welcher der Würfel in Standard Position welche PositionOnFace auf den im Enum schon definierten Faces haben.

	public static Integer[] getFacePositions_Edge(int value) {
	     if (value==1) return new Integer[] {1,1}; // U F 
	else if (value==2) return new Integer[] {3,1}; // U R 
	else if (value==3) return new Integer[] {1,7}; // B U 
	else if (value==4) return new Integer[] {1,5}; // L U 
	else if (value==5) return new Integer[] {5,3}; // L F 
	else if (value==6) return new Integer[] {5,3}; // F R 
	else if (value==7) return new Integer[] {5,3}; // R B 
	else if (value==8) return new Integer[] {5,3}; // B L 
	else if (value==9) return new Integer[] {7,7}; // F D 
	else if (value==10) return new Integer[] {7,3}; // R D 
	else if (value==11) return new Integer[] {1,7}; // D B 
	else if (value==12) return new Integer[] {5,7}; // D L 
	else return null; // cannot happen
}

	public static Integer[] getFacePositions_Corner(int value) {
	     if (value==1) return new Integer[] {6,6,8}; // D R F 
	else if (value==2) return new Integer[] {0,6,8}; // D B R 
	else if (value==3) return new Integer[] {0,2,0}; // U F R  
	else if (value==4) return new Integer[] {6,2,0}; // U R B 
	else if (value==5) return new Integer[] {2,2,0}; // U L F  
	else if (value==6) return new Integer[] {8,2,0}; // U B L  
	else if (value==7) return new Integer[] {2,6,8}; // D L B  
	else if (value==8) return new Integer[] {8,6,8}; // D F L  
	else return null; // cannot happen
}

Dann geht man alle Würfel durch, guckt wohin sie gehen, und malt die zwei oder drei Flächen entsprechend an, wobei die Reihenfolge nochmal um die Orientierung gedreht ist


	public ColorCube(Cube cube) throws Exception  {
	
	//Generate empty lists, filled preliminary with illegal color 0
	this.colors=new ArrayList<List<Color>>();
	for(int face=1;face<=6;face++) {
		List<Color> facecolors=new ArrayList<Color>();
		for(int position=0;position<=8;position++) {
			facecolors.add(new Color(0)); 
		}
		this.colors.add(facecolors);
	}
	//Color all face mids with the standard color=face 
	for(int face=1;face<=6;face++) {
		this.colors.get(face-1).set(4, new Color(face));
	}
	//Color all edges 
	for(int edge=1;edge<=12;edge++) {
		int edgeposition=cube.edgePermutation.applyPermutationTo(edge);
		//Take the first and then the second face (according to the order) of the new edgeposition. Plus the Orientation. This is the entry of the color of the edge.
		//int firstedgeposition_face=Edge.getFaces(edgeposition)[0]-1;
		//int firstedgeposition_position=ColorCube.getFacePositions(edgeposition)[0];
		//int firstedgeposition_color=Edge.getFaces(edge)[(0+cube.edgeOrientation.get(edge-1)) % 2]);
		
		this.colors.get(Edge.getFaces(edgeposition)[0]-1)
		.set(ColorCube.getFacePositions_Edge(edgeposition)[0],
		new Color(Edge.getFaces(edge)[(0+cube.edgeOrientations.get(edge)) % 2]));
		
		this.colors.get(Edge.getFaces(edgeposition)[1]-1)
		.set(ColorCube.getFacePositions_Edge(edgeposition)[1],
		new Color(Edge.getFaces(edge)[(1+cube.edgeOrientations.get(edge)) % 2]));
	}
	//Color all corners 
	for(int corner=1;corner<=8;corner++) {
		int cornerposition=cube.cornerPermutation.applyPermutationTo(corner);
		//Take the first, second third face (according to the order) of the new cornerposition. Plus the Orientation. This is the entry of the color of the edge.
		
		this.colors.get(Corner.getFaces(cornerposition)[0]-1)
		.set(ColorCube.getFacePositions_Corner(cornerposition)[0],
		new Color(Corner.getFaces(corner)[(0+cube.cornerOrientations.get(corner)) % 3]));
		
		this.colors.get(Corner.getFaces(cornerposition)[1]-1)
		.set(ColorCube.getFacePositions_Corner(cornerposition)[1],
		new Color(Corner.getFaces(corner)[(1+cube.cornerOrientations.get(corner)) % 3]));
		
		this.colors.get(Corner.getFaces(cornerposition)[2]-1)
		.set(ColorCube.getFacePositions_Corner(cornerposition)[2],
		new Color(Corner.getFaces(corner)[(2+cube.cornerOrientations.get(corner)) % 3]));
		
	}
	}
	
	Dann die Ausgabe z.B.
	
		
	public String toString() {
		String result="";
		
		result+="       "+this.colors.get(2).get(8).toString()+" "+this.colors.get(2).get(7).toString()+" "+this.colors.get(2).get(6).toString()+"\n";
		result+="       "+this.colors.get(2).get(5).toString()+" "+this.colors.get(2).get(4).toString()+" "+this.colors.get(2).get(3).toString()+"\n";
		result+="       "+this.colors.get(2).get(2).toString()+" "+this.colors.get(2).get(1).toString()+" "+this.colors.get(2).get(0).toString()+"\n";
		
		result+=this.colors.get(4).get(0).toString()+" "+this.colors.get(4).get(1).toString()+" "+this.colors.get(4).get(2).toString()+"  "	
			   +this.colors.get(0).get(0).toString()+" "+this.colors.get(0).get(1).toString()+" "+this.colors.get(0).get(2).toString()+"  "
			   +this.colors.get(1).get(0).toString()+" "+this.colors.get(1).get(1).toString()+" "+this.colors.get(1).get(2).toString()+"  "
			   +this.colors.get(3).get(0).toString()+" "+this.colors.get(3).get(1).toString()+" "+this.colors.get(3).get(2).toString()+"\n";

		result+=this.colors.get(4).get(3).toString()+" "+this.colors.get(4).get(4).toString()+" "+this.colors.get(4).get(5).toString()+"  "	
			   +this.colors.get(0).get(3).toString()+" "+this.colors.get(0).get(4).toString()+" "+this.colors.get(0).get(5).toString()+"  "
			   +this.colors.get(1).get(3).toString()+" "+this.colors.get(1).get(4).toString()+" "+this.colors.get(1).get(5).toString()+"  "
			   +this.colors.get(3).get(3).toString()+" "+this.colors.get(3).get(4).toString()+" "+this.colors.get(3).get(5).toString()+"\n";

		result+=this.colors.get(4).get(6).toString()+" "+this.colors.get(4).get(7).toString()+" "+this.colors.get(4).get(8).toString()+"  "	
		       +this.colors.get(0).get(6).toString()+" "+this.colors.get(0).get(7).toString()+" "+this.colors.get(0).get(8).toString()+"  "
			   +this.colors.get(1).get(6).toString()+" "+this.colors.get(1).get(7).toString()+" "+this.colors.get(1).get(8).toString()+"  "
			   +this.colors.get(3).get(6).toString()+" "+this.colors.get(3).get(7).toString()+" "+this.colors.get(3).get(8).toString()+"\n";

		result+="       "+this.colors.get(5).get(8).toString()+" "+this.colors.get(5).get(7).toString()+" "+this.colors.get(5).get(6).toString()+"\n";
		result+="       "+this.colors.get(5).get(5).toString()+" "+this.colors.get(5).get(4).toString()+" "+this.colors.get(5).get(3).toString()+"\n";
		result+="       "+this.colors.get(5).get(2).toString()+" "+this.colors.get(5).get(1).toString()+" "+this.colors.get(5).get(0).toString();
		
		
		return result;
		
	}

