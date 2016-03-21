# TransposeMatrix([][] n)
##### Returns the transpose of matrix 'n'
#### Return types: int[][] , char[][], String[][], float[][], double[][] 
## Usage:
##### Java Code:

    public class Test {
	        public static void main(String...args){
	        double[][] x = {{1,2,3},
                                {3,2,1},
                                {2,1,3}};
	        x = EasyMath.transposeMatrix(x);
                EasyMath.print2DMatrix(x);
	       }
              }
            //Console Output:
               {1.0,3.0,2.0}
               {2.0,2.0,1.0}
               {3.0,1.0,3.0}
