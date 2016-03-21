# multiply2DMatrix(int[][] firstMatrix,int[][] secondMatrix)
##### Multiply the 'first matrix' with 'second matrix'
#### Returns product of two matrix as int[][] 
## Usage:
##### Java Code:

    public class Test {
	        public static void main(String...args){
	   int[][] A = {{1,0,3},{3,9,1},{9,1,3}};
	   int[][] B = {{1,2,1},{9,2,1},{2,2,3}};
           EasyMath.print2DMatrix(EasyMath.multiply2DMatrix(A, B));
	       }
              }
            //Console Output:
               {7,8,10}
               {86,26,15}
               {24,26,19}
