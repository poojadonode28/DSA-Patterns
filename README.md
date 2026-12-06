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

## Two Pointers Pattern

## 1. Opposite Direction Two Pointers

- Initialize `left = 0` and `right = n - 1`.
- Iterate until `left < right`.
- Move the pointers based on the required condition.

### Generic Algorithm

```java
int left = 0;
int right = nums.length - 1;

while (left < right) {
    if (condition) {
        left++;
    } else {
        right--;
    }
}
```

**Time Complexity:** O(N)  
**Space Complexity:** O(1)

---

## 2. Same Direction Two Pointers

- Initialize both pointers at index `0`.
- `i` represents the writer pointer.
- `j` represents the reader pointer.
- The condition is always written for accepting the elements, not rejecting them.
- Increment `i` only when an element is accepted.
- Increment `j` in every iteration.

### Generic Algorithm

```java
int i = 0;
int j = 0;

while (j < nums.length) {
    if (acceptanceCondition) {
        // Copy or swap the accepted element
        nums[i] = nums[j];
        i++;
    }
    j++;
}
```

**Time Complexity:** O(N)  
**Space Complexity:** O(1)

### Remember

- Accepted element → Move both `i` and `j`.
- Rejected element → Move only `j`.

> The reader always moves, but the writer moves only
> when an element is accepted.
>
> Always think about which elements you want to keep,
> not which elements you want to remove.
