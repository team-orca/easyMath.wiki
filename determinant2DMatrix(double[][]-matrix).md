# determinant2DMatrix(double[][] matrix)
##### Returns the determinant of 'matrix'
## Usage:
##### Java Code:

    public class Test {
	        public static void main(String...args){
	        double[][] x = {{1,2,3},{3,2,1},{2,1,3}};
	        double N = 0;
	        try {
		N = EasyMath.determinant2DMatrix(x);
	        } catch (Exception e) {
	
		e.printStackTrace();
	        }
	        System.out.println(N);
	       }
              }
            //Console Output:
            -12