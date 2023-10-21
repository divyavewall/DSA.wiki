[Two sum](https://leetcode.com/problems/two-sum/)

# Description
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.
You can return the answer in any order.
```
**Example 1:**
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
_Explanation: Because nums[0] + nums[1] == 9, we return [0, 1]._

**Example 2:**
Input: nums = [3,2,4], target = 6
Output: [1,2]

**Example 3:**
Input: nums = [3,3], target = 6
Output: [0,1]
```

## Solution 1 : Brute Force
* we will take a array of size 2 to store our ans
* iterate in loop for 1st number and second loop to check whether than second number which can give us target value aftr adding with 1st number is present or not
* we'll find 2nd number = target - 1st number
* if 2nd number is present in array add the index of 1st and 2nd number in the ans array

**Code**
````
class Solution {
    public int[] twoSum(int[] nums, int target) {
        int[] ans = new int [2];
        for(int i = 0; i < nums.length; i++){
            for(int j = i+1; j < nums.length; j++){
                int second = target - nums[i];
                if(nums[j] == second){
                    ans[0] = i;
                    ans[1] = j;
                }
            }
        }
        return ans;
    }
}
````
* **Time complexity = O(n^2)**
* **Also we are using array to store our answer of size 2 then O(2) but constants are ignored in space and time complexity**