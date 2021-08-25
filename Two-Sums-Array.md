Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.

 

Example 1:

Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Output: Because nums[0] + nums[1] == 9, we return [0, 1].
Example 2:

Input: nums = [3,2,4], target = 6
Output: [1,2]
Example 3:

Input: nums = [3,3], target = 6
Output: [0,1]
 

Constraints:

2 <= nums.length <= 104
-109 <= nums[i] <= 109
-109 <= target <= 109
Only one valid answer exists.



MY SOLUTION:




class Solution {
    public int[] twoSum(int[] nums, int target) {
                int[] result = {0,0};
            for(int i = 0; i < nums.length; i++) {
                for(int j = i+1; j < nums.length; j++){
                  if( nums[j] + nums[i] == target){
                      result[0] = i;
                      result[1] = j;
                      return result;
                  }
                }
            }
            return result;
    }
}
24ms runtime

2nd Solution
class Solution {
    public int[] twoSum(int[] nums, int target) {
        
        Map<Integer,Integer> map = new HashMap<>();
        
        for(int i=0; i<nums.length; i++)
            map.put(nums[i],i);
            
        for(int i=0; i<nums.length; i++){
            int val = target - nums[i];
            
            if (map.containsKey(val) && map.get(val) != i)
                return new int[] {i,map.get(val)};
        }
        return null;
    }
}
3ms runtime




Fastest Solution:
class Solution {
   
    public static int[] twoSum(int[] nums, int target) {
        int limit = (int)Math.ceil(nums.length/2.0) + 1;
        for (int gap=1; gap<=limit; gap++) {
            for (int i=0; i<nums.length-gap; i++) {
                 if (nums[i] + nums[i+gap] == target) {
                     return new int[] { i, i+gap };
                 }
            }
        }
        return new int[2];
    }
}
