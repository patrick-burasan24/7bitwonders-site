# Sliding Window Maximum

!!! info "Problem Metadata"
    - **Difficulty:** Medium / Hard
    - **Category:** Monotonic Data Structures
    - **Time Complexity:** $O(N)$
    - **Space Complexity:** $O(K)$

Given an array of integers $A = [a_1, a_2, \dots, a_n]$ and a sliding window size $k$, determine the maximum element inside each contiguous window of length $k$.

---

## 1. Mathematical Analysis

A brute-force scan across every window runs in $O(N \cdot k)$ time. Maintaining a binary heap (`std::priority_queue`) drops the bound to:

$$T(N, k) = O(N \log k)$$

However, by maintaining a **Monotonic Deque** (Double-Ended Queue), each index enters and leaves the queue at most once:

$$\sum_{i=1}^{N} \Big(\text{push\_back}(i) + \text{pop\_front}(i) + \text{pop\_back}(i)\Big) \le 2N \implies O(N)$$

---

## 2. Invariants & Strategy

??? tip "💡 Hint 1: Monotonicity Property"
    If index $j < i$ and $A[j] \le A[i]$, element $A[j]$ will **never** be the maximum in any subsequent window that includes $A[i]$. Thus, $A[j]$ can be permanently evicted from the back.

??? tip "💡 Hint 2: Index vs. Value Storage"
    Store **indices** in the deque rather than values. This lets you determine whether the front element has expired:

    $$\text{front\_index} \le i - k$$

---

## 3. Implementation

??? success "🎯 Accepted C++20 Implementation (Click to expand)"
    ```cpp linenums="1"
    #include <iostream>
    #include <vector>
    #include <deque>

    std::vector<int> maxSlidingWindow(const std::vector<int>& nums, int k) {
        std::deque<int> dq; // Stores indices in decreasing order of values
        std::vector<int> result;
        result.reserve(nums.size() - k + 1);

        for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
            // 1. Evict elements outside the current window [i - k + 1, i]
            if (!dq.empty() && dq.front() <= i - k) {
                dq.pop_front();
            }

            // 2. Maintain descending order in the deque
            while (!dq.empty() && nums[dq.back()] <= nums[i]) {
                dq.pop_back();
            }

            // 3. Push current index
            dq.push_back(i);

            // 4. Record the maximum once the first full window is established
            if (i >= k - 1) {
                result.push_back(nums[dq.front()]);
            }
        }

        return result;
    }

    int main() {
        std::vector<int> arr = {1, 3, -1, -3, 5, 3, 6, 7};
        int k = 3;
        auto ans = maxSlidingWindow(arr, k);

        for (int val : ans) {
            std::cout << val << " ";
        }
        std::cout << "\n";
        return 0;
    }
    ```

---

## 4. Key Takeaways

- Elements in the deque are maintained in **strictly decreasing** order.
- The answer for any window is always located at `dq.front()`.