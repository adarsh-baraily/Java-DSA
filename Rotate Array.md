## 01. Rotate Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/rotate-array-by-n-elements-1587115621/1)

### Problem Description

**Task:** Given an array arr[]. Rotate the array to the left (counter-clockwise direction) by d steps, where d is a positive integer. Do the mentioned change in the array in place.Note: Consider the array as circular.Examples :Input: arr[] = [1, 2, 3, 4, 5], d = 2

#### Examples

##### Example 1

- **Output:**
```text
[3, 9, 1, 7]
```
- **Explanation:** when we rotate 9 times, we'll get [3, 9, 1, 7] as resultant array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 23:57:44
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public void rotateArr(int arr[], int d) {
        int n = arr.length;
        int[] temp = new int[d];
        if(n == 0) {
            return;
        }
        d %= n;
        if(d == 0) {
            return;
        }
        for(int i = 0; i < d; i++) {
            temp[i] = arr[i];
        }
        for(int i = d; i < n; i++) {
            arr[i-d] = arr[i];
        }
        for(int i = 0; i < d; i++) {
            arr[n - d + i] = temp[i];
        }
    }
}
```

*Generated on: 11/30/2026, 11:58:14 PM*