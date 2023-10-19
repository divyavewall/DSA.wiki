# Description : 
Given an array of integers nums containing n + 1 integers where each integer is in the range [1, n] inclusive.
There is only one repeated number in nums, return this repeated number.
You must solve the problem without modifying the array nums and uses only constant extra space.
* Example 1:
Input: nums = [1,3,4,2,2]
Output: 2
* Example 2:
Input: nums = [3,1,3,4,2]
Output: 3
## Brute Force Approach 
As the elements of array are in the range [1,n]
* First sort the array
* After sorting elements will be at their correct index except the one which is duplicate
* we run the loop in array and whenever element becomes equal to index store that element in a variable and break the loop
```class Solution {
    public int findDuplicate(int[] nums) {
        Arrays.sort(nums);
        int duplicate = 0;
        for(int i =0; i < nums.length; i++){
            if(i == nums[i]){
                duplicate = nums[i];
                break;
            }
        }
        return duplicate;
    }
}
```
*  **Time complexity O(nlogn)+O(n)**
*  **Space complexity O(1)**