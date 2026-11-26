## Problem
There is an integer array nums sorted in ascending order (with distinct values).

Prior to being passed to your function, nums is possibly left rotated at an unknown index k (1 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,5,6,7] might be left rotated by 3 indices and become [4,5,6,7,0,1,2].

Given the array nums after the possible rotation and an integer target, return the index of target if it is in nums, or -1 if it is not in nums.

You must write an algorithm with O(log n) runtime complexity.

Example 1:

Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4

Example 2:

Input: nums = [4,5,6,7,0,1,2], target = 3
Output: -1

Example 3:

Input: nums = [1], target = 0
Output: -1
 

Constraints:

    1 <= nums.length <= 5000
    -104 <= nums[i] <= 104
    All values of nums are unique.
    nums is an ascending array that is possibly rotated.
    -104 <= target <= 104

## Idea
find the middle and check which part is sorted. if the target lies between sorted part limit the left and right to sorted part else repeat it with other portion.

### Complexity
Time : O(log(n))  
search stops when approximately 1 element remains in the search space after k th loop,

ie n/2<sup>k</sup> = 1

 or n = 2<sup>k</sup>

 hence complexity is O(log(n))  

 Space: O(1)

 ### Code - Python
```python
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        left = 0
        right = len(nums) - 1
        
        while right >= left:
            mid = (left + right) // 2
            num_mid = nums[mid]
            if target == num_mid:
                return mid

            if nums[left] <= nums[mid]:
                if nums[left] <= target < nums[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
            else:
                if nums[mid + 1] <= target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1
        return -1
```

### Code - Java
```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        while( right >= left) {
           
            int mid = (left + right)/2;
            int numMid = nums[mid];
            if(target == numMid) {
                return mid;
            } 
            if(nums[left] <= nums[mid]) {
                if( (target >= nums[left] && target <= nums[mid])) {
                    right = mid-1;
                } else {
                   left = mid + 1; 
                }
            } else {
                if( (target >= nums[mid + 1] && target <= nums[right])) {
                    left = mid + 1;
                } else {
                    right = mid - 1; 
                }
            }
        }

        return -1;
    }
} 
```
