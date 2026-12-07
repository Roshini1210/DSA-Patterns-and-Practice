# Sliding Window Technique

## 1. Introduction

Sliding Window is an algorithmic technique used to solve problems involving **contiguous subarrays or substrings**.

A window represents a continuous range of elements within an array or string.

Instead of repeatedly processing the entire range, we maintain information about the current window and update it as the window moves.

### Why do we use Sliding Window?

In many subarray problems, a brute-force solution repeatedly calculates values for overlapping ranges.

Sliding Window avoids these unnecessary repeated calculations by reusing information from the previous window.

It can often reduce the time complexity from O(n²) to O(n).

### Common applications

- Maximum or minimum sum of a subarray of size K.
- Smallest subarray with a sum greater than a target.
- Longest substring without repeating characters.
- First negative number in every window of size K.
- Longest subarray satisfying a given condition.
- Maximum number of consecutive elements satisfying a condition.

---

## 2. Types of Sliding Window

There are two major types:

1. Fixed-Size Sliding Window
2. Variable-Size Sliding Window

### 2.1 Fixed-Size Sliding Window

In a fixed-size sliding window, the window size remains constant throughout the process.

**Example:**

Given:

`arr = {2, 4, 6, 8, 10, 12}`

Find the sum of every consecutive group of 3 elements.

| Window | Elements | Sum |
|---|---|---:|
| 1 | 2, 4, 6 | 12 |
| 2 | 4, 6, 8 | 18 |
| 3 | 6, 8, 10 | 24 |
| 4 | 8, 10, 12 | 30 |

When moving the window one position to the right:

1. Remove the outgoing element.
2. Add the incoming element.
3. Update the result.

**Formula:**

`New Sum = Previous Sum - Outgoing Element + Incoming Element`

#### C++ Implementation Template

```cpp
int sum = 0;

// Calculate the first window
for(int i = 0; i < k; i++)
{
    sum += arr[i];
}

int answer = sum;

// Slide the window
for(int i = k; i < n; i++)
{
    sum -= arr[i-k];
    sum += arr[i];

    answer = max(answer, sum);
}
```

**How does it work?**

For the first window:

`2 + 4 + 6 = 12`

For the next window:

`12 - 2 + 8 = 18`

We don't calculate `4 + 6 + 8` from scratch. We reuse the previous sum.

**Complexity Analysis:**

- Time Complexity: O(n)
- Auxiliary Space: O(1)

#### When to use Fixed-Size Sliding Window?

Look for problems involving:

- Every consecutive group of K elements.
- Maximum or minimum sum of K consecutive elements.
- Average of every window of size K.
- First or last occurrence of an element within each window.

---

### 2.2 Variable-Size Sliding Window

In a variable-size sliding window, the window size changes dynamically depending on a condition.

It generally uses two pointers:

- `left`: Represents the beginning of the window.
- `right`: Represents the end of the window.

The window expands and shrinks based on the problem's requirements.

#### How does it work?

1. Expand the window by moving `right`.
2. Update the current window information.
3. Check whether the required condition is satisfied.
4. If satisfied, update the answer.
5. Shrink the window by moving `left` while the condition remains satisfied.
6. Continue until `right` reaches the end of the array.

#### Example

Given:

`arr = {2, 3, 1, 2, 4, 3}`

Target = 7

Find the smallest contiguous subarray whose sum is at least 7.

| Step | Current Window | Sum | Action |
|---|---|---:|---|
| 1 | [2] | 2 | Expand |
| 2 | [2, 3] | 5 | Expand |
| 3 | [2, 3, 1] | 6 | Expand |
| 4 | [2, 3, 1, 2] | 8 | Valid; record and shrink |
| 5 | [3, 1, 2] | 6 | Invalid; expand |
| 6 | [3, 1, 2, 4] | 10 | Valid; record and shrink |
| 7 | [1, 2, 4] | 7 | Valid; record and shrink |

The smallest valid subarray is `[1, 2, 4]`, with length 3.

#### C++ Implementation Template

```cpp
int left = 0;
long long sum = 0;
int answer = INT_MAX;

for(int right = 0; right < n; right++)
{
    // Expand the window
    sum += arr[right];

    while(sum >= target)
    {
        // Update the answer
        answer = min(answer, right-left+1);

        // Shrink the window
        sum -= arr[left];
        left++;
    }
}

if(answer == INT_MAX)
    answer = 0;
```

**Note:** This template finds the minimum window length with sum greater than or equal to the target. For a strictly greater condition, change `sum >= target` to `sum > target`.

**Complexity Analysis:**

- Time Complexity: O(n)
- Auxiliary Space: O(1)

#### When to use Variable-Size Sliding Window?

Look for problems involving:

- Smallest subarray satisfying a condition.
- Longest subarray satisfying a condition.
- Minimum or maximum length of a contiguous range.
- A window that expands and shrinks based on a condition.

---

## 3. Understanding the Two Pointers

The two pointers control the boundaries of the current window.

| Pointer | Responsibility |
|---|---|
| `left` | Moves forward to shrink the window |
| `right` | Moves forward to expand the window |

Important observations:

- Both pointers generally move only forward.
- Neither pointer moves backwards.
- The current window always represents a contiguous range.
- Each pointer can move at most n times.

---

## 4. Why Nested Loops Can Still Be O(n)

Consider the variable-size sliding window structure:

```cpp
for(int right = 0; right < n; right++)
{
    while(condition)
    {
        left++;
    }
}
```

At first glance, this may look like O(n²) because a `while` loop is nested inside a `for` loop.

However, the total number of executions matters.

- The `right` pointer moves at most n times.
- The `left` pointer also moves at most n times.
- The `left` pointer never moves backwards.

Therefore:

`O(n) + O(n) = O(2n) = O(n)`

**Final Time Complexity: O(n)**

This reasoning is known as **Amortized Analysis**.

We analyse the total number of operations across the entire algorithm rather than assuming that the inner loop executes n times for every outer-loop iteration.

---

## 5. Important Prerequisite: When Does Sliding Window Work?

Sliding Window is not automatically applicable to every subarray problem.

The usual sum-based variable-size sliding window works particularly well when all array elements are positive.

Why?

- Expanding the window increases the sum.
- Shrinking the window decreases the sum.
- This predictable behaviour allows us to adjust the window boundaries safely.

### What happens when negative numbers are present?

If an array contains negative numbers:

- Expanding the window might decrease the sum.
- Shrinking the window might increase the sum.

Therefore, the usual greedy expand-and-shrink approach may fail.

Other techniques such as prefix sums, hash maps, or monotonic queues may be required depending on the problem.

**Important:** Always inspect the constraints before choosing the Sliding Window technique.

---

## 6. Sliding Window vs Brute Force

| Feature | Brute Force | Sliding Window |
|---|---|---|
| Approach | Recalculate each range | Reuse previous window information |
| Time Complexity | Often O(n²) | Often O(n) |
| Auxiliary Space | Depends on implementation | Often O(1) |
| Efficiency | Repeated calculations | Avoids unnecessary calculations |

The exact complexity depends on the problem and implementation.

---

## 7. How to Identify Sliding Window Problems

Look for these clues in problem statements:

- Contiguous subarray or substring.
- Consecutive elements.
- Fixed window size K.
- Longest or shortest valid subarray.
- Maximum or minimum over consecutive elements.
- A condition involving a continuously changing range.

These clues suggest that Sliding Window might be useful.

However, always verify whether the array properties support the approach.

---

## 8. Common Mistakes

1. Forgetting that a subarray must contain contiguous elements.
2. Moving `left` or `right` in the wrong direction.
3. Updating the answer at the wrong time.
4. Using `>=` when the problem requires strictly greater than `>`.
5. Forgetting to handle cases where no valid window exists.
6. Assuming every Sliding Window problem uses the same template.
7. Applying the ordinary sum-based variable window to arrays containing negative numbers without checking whether the logic remains valid.
8. Forgetting to initialise the answer appropriately for minimum-length and maximum-length problems.

---

## 9. Practice Problems

### Beginner

- Maximum Sum Subarray of Size K.
- Average of All Subarrays of Size K.
- First Negative Number in Every Window of Size K.

### Intermediate

- Minimum Size Subarray Sum.
- Smallest Subarray with Sum Greater Than a Given Value.
- Longest Substring Without Repeating Characters.
- Maximum Consecutive Ones III.

### Advanced

- Sliding Window Maximum.
- Minimum Window Substring.
- Subarrays with K Different Integers.

Problem links and difficulty classifications are maintained separately in `PRACTICE_PROBLEMS.md`.

---

## 10. Revision Checklist

- [ ] Understand what a window represents.
- [ ] Differentiate fixed-size and variable-size windows.
- [ ] Implement fixed-size Sliding Window independently.
- [ ] Implement variable-size Sliding Window independently.
- [ ] Understand when to expand and when to shrink.
- [ ] Explain why nested loops can still result in O(n).
- [ ] Identify when the usual sum-based approach is unsuitable.
- [ ] Analyse time and auxiliary space complexity.
- [ ] Solve practice problems without referring to the implementation.

---

## Key Takeaways

- Sliding Window is useful for problems involving contiguous ranges.
- Fixed-size windows maintain a constant number of elements.
- Variable-size windows expand and shrink based on conditions.
- Two pointers generally move only forward.
- A nested `while` loop does not necessarily mean O(n²).
- The properties of the input array determine whether a particular Sliding Window approach is valid.

**Golden Rule:**

Don't memorise the template. Understand why an element enters the window, why it leaves, and when the answer should be updated.