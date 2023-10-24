[find duplicate in array](https://leetcode.com/problems/find-the-duplicate-number/)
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

## Optimal approach
previous approach is not best as its time complexity is not good enough
1. as we know elements in array are given in a range of [1,n]
2. so from this we can say that idx = nums[idx] -1 or nums[idx] = idx+1, for example idx = 0 hen element = 0+1 = 1
3. so we run a loop and check whether if nums[idx] = idx+1 or not 
* if nums[idx] is not equal to idx +1 we find correct idx using correctIdx = nums[idx]-1
* if nums[idx] is not equal to nums[correctIdx] then swap the elements of idx and corectIdx else return the nums[idx]
```
class Solution {
    void swap(int[] arr, int i, int j){
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }
    public int findDuplicate(int[] nums) {
        int idx = 0;
        while(idx < nums.length){
            if(nums[idx] != idx+1){
                int correctIdx = nums[idx] - 1;
                if(nums[idx] != nums[correctIdx])
                    swap(nums, idx, correctIdx);
                else
                    return nums[idx];
            }else{
                idx++;
            }
        }
        return -1;
    }
}
```
* **Time complexity = O(n)**
* **Space complexity = O(1)**
 