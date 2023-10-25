[Container with most water](https://leetcode.com/problems/container-with-most-water/description/)
# Description
You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).
Find two lines that together with the x-axis form a container, such that the container contains the most water.
Return the maximum amount of water a container can store.
Notice that you may not slant the container.

![](https://s3-lc-upload.s3.amazonaws.com/uploads/2018/07/17/question_11.jpg)

````
Example 1:
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
Explanation: The above vertical lines are represented by array [1,8,6,2,5,4,8,3,7]. In this case, the max area of water (blue section) the container can contain is 49.
````
## Solution 1 : Brute Force
we try out all possible areas 
we run two loops 
height = min(height[loop1], height[loop2])
distance = loop2_dist - loop1_dist
area = max(area, height*distance)

```
class Solution {
    public int maxArea(int[] height) {
        int maxArea = 0;
        for(int i = 0; i < height.length; i++){
            for(int j = i+1; j < height.length; j++){
                // int area = j - i * Math.min(height[i], height[j]);
                // maxArea = Math.max(area, maxArea);
                maxArea = Math.max(maxArea, (j-i)*(Math.min(height[i], height[j])));
            }
        }
        return maxArea;
    }
}
```
* **Time complexity = O(n^2) //time limit exceed**
* **Space complexity = O(1)**

## Solution 2 : Optimal
````
class Solution {
    public int maxArea(int[] height) {
        int i = 0;
        int j = height.length-1;
        int area = 0;
        while(i < j){
            int ht = Math.min(height[i], height[j]);
            int width = j - i;
            if(height[i] <= height[j])i++;
            else j--;

            area = Math.max(area, ht*width);
        }
        return area;
    }
}
````
* **Time complexity = O(n)**
* **Space complexity = O(1)**
