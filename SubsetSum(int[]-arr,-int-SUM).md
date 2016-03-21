# SubsetSum(int[] arr, int SUM)
##### The aim is to find the number of subsets of the array 'arr', such that the sum of their elements equals SUM. 
##### Returns the number of subsets of the array 'arr' such that the sum of their elements equals SUM.
_SubsetSum problem is one of [NP-Complete Problem](https://https://en.wikipedia.org/wiki/NP-completeness/) and here is [SubsetSum Problem](https://en.wikipedia.org/wiki/Subset_sum_problem)._
## Usage:
##### Java Code:

     import math.EasyMath;
     class Test{
     public static void main(String...args){
     int [] arr ={1,2,3,4,5};
     int numberOfSubsets=0, SUM=5;
     numberOfSubsets = EasyMath.SubsetSum(arr,SUM);
     System.out.println(numberOfSubsets);
     }
     }
     //Console Output
     3
