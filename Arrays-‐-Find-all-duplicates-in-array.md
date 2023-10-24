[Find all duplicates in a array](https://leetcode.com/problems/find-all-duplicates-in-an-arr)
# Description
Given an integer array nums of length n where all the integers of nums are in the range [1, n] and each integer appears once or twice, return an array of all the integers that appears twice.
You must write an algorithm that runs in O(n) time and uses only constant extra space

## Solution 1 
* as we want to find all duplicate elements we use hashmap
* we iterate in array and store elements in a map
* after storing in a map we iterate in array again and check if map contains that element already and it's index is not same then we add that element in list
```
class Solution {
    public List<Integer> findDuplicates(int[] nums) {
        HashMap<Integer, Integer> map = new HashMap<>();
        for(int i =0; i < nums.length; i++){
            map.put(nums[i], i);
        }
        List<Integer> ans = new ArrayList<>();
        for(int i =0; i < nums.length; i++){
            if(map.containsKey(nums[i]) && map.get(nums[i]) != i){
                ans.add(nums[i]);
            }
        }
        return ans;
    }
}
```
* **Time complexity = O(n)**
* **Space complexity = O(1)**