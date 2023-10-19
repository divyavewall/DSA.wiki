# Desrciption
Given an integer array nums sorted in non-decreasing order, remove the duplicates [in-place ](https://en.wikipedia.org/wiki/In-place_algorithm) such that each unique element appears only once. The relative order of the elements should be kept the same. Then return the number of unique elements in nums.
Consider the number of unique elements of nums to be k, to get accepted, you need to do the following things:
* Change the array nums such that the first k elements of nums contain the unique elements in the order they were present in nums initially. 
* The remaining elements of nums are not important as well as the size of nums.
* Return k.

## Custom Judge:
````
The judge will test your solution with the following code:
int[] nums = [...]; // Input array
int[] expectedNums = [...]; // The expected answer with correct length
int k = removeDuplicates(nums); // Calls your implementation
assert k == expectedNums.length;
for (int i = 0; i < k; i++) {
    assert nums[i] == expectedNums[i];
}
If all assertions pass, then your solution will be accepted.
````
_**Example 1:**_
Input: nums = [1,1,2]
Output: 2, nums = [1,2,_]
Explanation: Your function should return k = 2, with the first two elements of nums being 1 and 2 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).

**_Example 2:_**
Input: nums = [0,0,1,1,1,2,2,3,3,4]
Output: 5, nums = [0,1,2,3,4,_,_,_,_,_]
Explanation: Your function should return k = 5, with the first five elements of nums being 0, 1, 2, 3, and 4 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).

## Brute force Approach
Intuition: We have to think of a data structure that does not store duplicate elements. So can we use a Hash set? Yes! We can. As we know HashSet only stores unique elements.

## Solution 1: Brute Force
* Declare a HashSet.
* Run a for loop from starting to the end.
* Put every element of the array in the set.
* Store size of the set in a variable K.
* Now put all elements of the set in the array from the starting of the array.
* Return K.
* **Time complexity = O(n*logn) + O(n)**
* **Space complexity = O(n)**

## Solution 2: Optimal (Two pointers)
Intuition: We can think of using two pointers ‘i’ and ‘j’, we move ‘j’ till we don’t get a number arr[j] which is different from arr[i]. As we got a unique number we will increase the i pointer and update its value by arr[j]. 

Approach:
* Take a variable i as 0;
* Use a for loop by using a variable ‘j’ from 1 to length of the array.
* If arr[j] != arr[i], increase ‘i’ and update arr[i] = arr[j].
*  After completion of the loop return i+1, i.e size of the array of unique elements.
![image](https://github.com/divyavewall/DSA/assets/132549573/6a6bf3b3-cb98-4b3e-839c-6e258cf366a2)

```
class Solution {
    public int removeDuplicates(int[] arr) {
        int i = 0;
        for (int j = 1; j < arr.length; j++) {
            if (arr[i] != arr[j]) {
                i++;
                arr[i] = arr[j];
            }
        }
        return i + 1;
    }
}
```
* **Time Complexity: O(N)**
* **Space Complexity: O(1)**
