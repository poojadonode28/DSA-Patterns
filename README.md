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

# Variable-Size Sliding Window Pattern

## 1. Maximum / Longest Valid Window

- Initialize `left = 0` and `max = 0`.
- Expand the window by adding the incoming element.
- Shrink the window while the condition is invalid.
- Remove the outgoing element before incrementing `left`.
- Update the maximum length outside the while loop.

### Generic Algorithm

```java
int left = 0;
int max = 0;

for (int right = 0; right < nums.length; right++) {

    // Add incoming element

    while (invalidCondition) {

        // Remove outgoing element
        left++;
    }

    max = Math.max(max, right - left + 1);
}

return max;
```

**Time Complexity:** O(N)  
**Space Complexity:** Depends on the data structure used.

> Remember: Expand → Shrink until valid → Update maximum.

---

## 2. Minimum / Shortest Valid Window

- Initialize `left = 0` and `min = Integer.MAX_VALUE`.
- Expand the window by adding the incoming element.
- Shrink the window while the condition is valid.
- Update the minimum length inside the while loop.
- Remove the outgoing element before incrementing `left`.

### Generic Algorithm

```java
int left = 0;
int min = Integer.MAX_VALUE;

for (int right = 0; right < nums.length; right++) {

    // Add incoming element

    while (validCondition) {

        min = Math.min(min, right - left + 1);

        // Remove outgoing element
        left++;
    }
}

return min == Integer.MAX_VALUE ? 0 : min;
```

**Time Complexity:** O(N)  
**Space Complexity:** Depends on the data structure used.

> Remember: Expand → Update minimum while valid → Shrink.

---

## Key Differences

| Operation | Maximum Window | Minimum Window |
|-----------|----------------|----------------|
| Initialization | `max = 0` | `min = Integer.MAX_VALUE` |
| While Condition | Invalid condition | Valid condition |
| Update Answer | Outside while loop | Inside while loop |
| Shrink Window | To make it valid | To find a smaller valid window |

## Golden Rules

- Maximum window → Shrink when invalid.
- Minimum window → Shrink when valid.
- Window size → `right - left + 1`.
- Always update the window state before moving the left pointer.
- O(N) time assumes constant-time window updates and validity checks.
- These templates apply when window validity allows monotonic pointer movement.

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

# Prefix Sum Pattern

Prefix Sum is used to calculate the sum of subarrays efficiently
without repeatedly traversing the same elements.

## 1. Generic Prefix Sum

- Create a prefix array of size `n + 1`.
- Initialize `pref[0] = 0`.
- Calculate the cumulative sum of elements.
- Use `pref[right + 1] - pref[left]` to calculate any range sum.

### Generic Algorithm

```java
int n = nums.length;
int[] pref = new int[n + 1];
pref[0] = 0;

for (int i = 1; i <= n; i++) {
    pref[i] = pref[i - 1] + nums[i - 1];
}

// Calculate range sum (inclusive)
int sum = pref[right + 1] - pref[left];
```

**Time Complexity:** O(N) preprocessing, O(1) per query  
**Space Complexity:** O(N)

---

## 2. Prefix Sum + HashMap

Used to count the number of subarrays whose sum equals K.

- Initialize HashMap with `hm.put(0, 1)`.
- Calculate the prefix sum array.
- Find the required previous prefix sum using `pref[i] - k`.
- If the required prefix sum exists, add its frequency to count.
- Store the current prefix sum and its frequency.

### Generic Algorithm

```java
int count = 0;
int n = nums.length;

HashMap<Integer, Integer> hm = new HashMap<>();
hm.put(0, 1);

int[] pref = new int[n + 1];

// Build prefix sum
for (int i = 1; i <= n; i++) {
    pref[i] = pref[i - 1] + nums[i - 1];
}

for (int i = 1; i <= n; i++) {

    // Find required previous prefix sum
    int required = pref[i] - k;

    // Count valid subarrays
    if (hm.containsKey(required)) {
        count += hm.get(required);
    }

    // Store current prefix sum frequency
    hm.put(pref[i], hm.getOrDefault(pref[i], 0) + 1);
}

return count;
```

**Time Complexity:** O(N) average  
**Space Complexity:** O(N)

---

## Important Formulas

| Operation | Formula |
|-----------|---------|
| Build prefix sum | `pref[i] = pref[i-1] + nums[i-1]` |
| Range sum | `pref[right+1] - pref[left]` |
| Required prefix sum | `pref[i] - k` |
| Count valid subarrays | `count += hm.get(required)` |

## When to Use Prefix Sum?

- Multiple range sum queries.
- Count subarrays with a given sum.
- Find pivot index.
- Count subarrays with sum divisible by K.
- Subarray sum problems involving negative numbers.

## Golden Rules

- Use `n + 1` to avoid special handling of index 0.
- Initialize HashMap with `hm.put(0, 1)` to count subarrays starting at index 0.
- Always search first, then insert the current prefix sum.
- Add the frequency instead of using `count++`.
- Prefix Sum works with both positive and negative numbers.

> Current Prefix Sum - Previous Prefix Sum = Target
>
> Required Previous Prefix Sum = Current Prefix Sum - Target
