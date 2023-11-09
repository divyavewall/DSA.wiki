[3sum](https://leetcode.com/problems/3sum/description/)
# Description
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.
Notice that the solution set must not contain duplicate triplets.

## Solution - Bruteforce
 * First, we will declare a set data structure as we want unique triplets.
*  Then we will use the first loop(say i) that will run from 0 to n-1.
*  Inside it, there will be the second loop(say j) that will run from i+1 to n-1.
*  Then there will be the third loop(say k) that runs from j+1 to n-1.
*  Now, inside these 3 nested loops, we will check the sum i.e. arr[i]+arr[j]+arr[k], and if it is equal to the target i.e. 0 we will sort this triplet and insert it in the set data structure.
*  Finally, we will return the list of triplets stored in the set data structure.

```
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
      Set<List<Integer>> st = new HashSet<>();
      for(int i =0; i < nums.length; i++){
          for(int j = i+1; j < nums.length; j++){
              for(int k = j+1; k < nums.length; k++){
                  if(nums[i] + nums[j]+ nums[k] == 0){
                    List<Integer> list = Arrays.asList(nums[i], nums[j], nums[k]);
                    list.sort(null);
                    st.add(list);
                  }
              }
          }
      }
      List<List<Integer>> ans = new ArrayList<>(st);
      return ans;
    }
```
**Time Complexity = O(N3 * log(no. of unique triplets)), where N = size of the array.
Reason: Here, we are mainly using 3 nested loops. And inserting triplets into the set takes O(log(no. of unique triplets)) time complexity. But we are not considering the time complexity of sorting as we are just sorting 3 elements every time.**

**Space complexity = O(2 * no. of the unique triplets) as we are using a set data structure and a list to store the triplets.**

## Solution - Better
* First, we will declare a set data structure as we want unique triplets.
* Then we will use the first loop(say i) that will run from 0 to n-1.
* Inside it, there will be the second loop(say j) that will run from i+1 to n-1.
* Before the second loop, we will declare another HashSet to store the array elements as we intend to search for the third element using this HashSet.
* Inside the second loop, we will calculate the value of the third element i.e. -(arr[i]+arr[j]).
* If the third element exists in the HashSet, we will sort these 3 values i.e. arr[i], arr[j], and the third element, and insert it in the set data structure declared in step 1.
* After that, we will insert the j-th element i.e. arr[j] in the HashSet as we only want to insert those array elements that are in between indices i and j.
* Finally, we will return a list of triplets stored in the set data structure.
```
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        int n = nums.length;
        Set<List<Integer>> set = new HashSet<>();
      for(int i = 0; i < n; i++){
          HashSet<Integer> hashset = new HashSet<>();
          for(int j = i+1; j < n; j++){
              int third = -(nums[i] + nums[j]);
              if(hashset.contains(third)){
                  List<Integer> list = Arrays.asList(nums[i] , nums[j], third);
                  list.sort(null);
                  set.add(list);
              }
              hashset.add(nums[j]);
          }
      }
      List<List<Integer>> ans = new ArrayList<>(set);
      return ans;
    }
}
```
**Time complexity =  O(N2 * log(no. of unique triplets)), where N = size of the array.
Reason: Here, we are mainly using 3 nested loops. And inserting triplets into the set takes O(log(no. of unique triplets)) time complexity. But we are not considering the time complexity of sorting as we are just sorting 3 elements every time.**
**Space complexity = O(2 * no. of the unique triplets) + O(N) as we are using a set data structure and a list to store the triplets and extra O(N) for storing the array elements in another set.**

## Solution - Optimal 

```
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        int n = nums.length;
        Arrays.sort(nums);
        List<List<Integer>> ans = new ArrayList<>();
        for(int i =0; i < n; i++){
            if(i != 0 && nums[i] == nums[i-1])continue;
            int j = i+1;
            int k = n-1;
            while(j < k){
                int sum = nums[i] + nums[j] + nums[k];
                if(sum > 0) k--;
                else if(sum < 0)j++;
                else{
                    List<Integer> list = Arrays.asList(nums[i], nums[j], nums[k]);
                    ans.add(list);
                    j++;
                    k--;
                    //skipping the duplicates
                    while(j < k && nums[j] == nums[j-1]) j++;
                    while(j < k && nums[k] == nums[k+1]) k--;
                }
            }
        }
        return ans;
    }
}
```
**Time Complexity: O(NlogN)+O(N2), where N = size of the array.**
**Reason: The pointer i, is running for approximately N times. And both the pointers j and k combined can run for approximately N times including the operation of skipping duplicates. So the total time complexity will be O(N2). **

**Space Complexity: O(no. of quadruplets), This space is only used to store the answer. We are not using any extra space to solve this problem. So, from that perspective, space complexity can be written as O(1).**