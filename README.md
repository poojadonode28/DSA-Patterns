# DSA-Patterns


## Fixed-Size Sliding Window

### Algorithm

1. Initialize `left = 0`.
2. Iterate through the array using the `right` pointer.
3. Add the incoming element to the window.
4. If the window size becomes `k`:
   - Calculate or update the answer.
   - Remove the outgoing element from the window.
   - Increment `left` to slide the window.

### Java Template

```java
int left = 0;

for (int right = 0; right < nums.length; right++) {

    // Add incoming element
    add(nums[right]);

    if (right - left + 1 == k) {

        // Calculate or update answer

        // Remove outgoing element
        remove(nums[left]);

        // Slide the window
        left++;
    }
}
```

### Key Formula

Window Size = right - left + 1

### Pattern to Remember

Add → Check Window Size → Calculate Answer → Remove → Move Left

### Complexity

- Time Complexity: O(n), assuming constant-time window operations.
- Space Complexity: Depends on the data structure used.

### When to Use

- Maximum/minimum sum of K consecutive elements.
- Maximum average of a subarray of size K.
- Count distinct elements in a window of size K.
- Problems involving a fixed-length substring or subarray.
