[sort colors](https://leetcode.com/problems/sort-colors/)
# Description
Given an array nums with n objects colored red, white, or blue, sort them [in-place](https://en.wikipedia.org/wiki/In-place_algorithm) so that objects of the same color are adjacent, with the colors in the order red, white, and blue.

We will use the integers 0, 1, and 2 to represent the color red, white, and blue, respectively.

You must solve this problem without using the library's sort function.

Example 1:
Input: nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]

Example 2:
Input: nums = [2,0,1]
Output: [0,1,2]

## Approach 1
We can use in place sorting algorithms to sort the array but time complexity of that algorithm is not good enough.

## Approach 2
```
class Solution {
    public void swap (int[]arr, int idx1, int idx2){
        int temp = arr[idx1];
        arr[idx1] = arr[idx2];
        arr[idx2] = temp;
    }
    public void sortColors(int[] nums) {
        int i = 0;
        int j = 0;
        int k = nums.length -1;
        while(i <= k){
            if(nums[i] == 0){
                swap(nums, i, j);
                i++;
                j++;
            }else if(nums[i] == 1){
                i++;
            }else{
                swap(nums, i, k);
                k--;
            }
        }
    }
}
```
* **Time complexity = O(n)**
* **Space complexity = O(1)**