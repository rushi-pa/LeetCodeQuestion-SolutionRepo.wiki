Given an integer array nums, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

A subarray is a contiguous part of an array.

 

Example 1:

Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
Output: 6
Explanation: [4,-1,2,1] has the largest sum = 6.
Example 2:

Input: nums = [1]
Output: 1
Example 3:

Input: nums = [5,4,-1,7,8]
Output: 23
 

Constraints:

1 <= nums.length <= 3 * 104
-105 <= nums[i] <= 105
 

Follow up: If you have figured out the O(n) solution, try coding another solution using the divide and conquer approach, which is more subtle.


Runtime: 0 ms, faster than 100.00% of Java online submissions for Maximum Subarray.
Memory Usage: 38.4 MB, less than 99.62% of Java online submissions for Maximum Subarray.


MY SOLUTION WHICH IS BEST CASE IN THIS QUESTION:


class Solution {
   public int maxSubArray(int[] nums) {
        int sum1 = nums[0];
        int sum2 = sum1;
        for(int i = 1; i < nums.length; i++){
            sum2 = Math.max(nums[i] + sum2, nums[i]);
            sum1 = Math.max(sum2, sum1);
        }
        return sum1;
    }
}