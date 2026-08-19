---
tags:
  - Original
---

# Sliding Window Maximum

Given an array $A$ and window size $K$, find the maximum element in every contiguous sliding window.

## Complexity

- **Time Complexity:** $O(N)$
- **Space Complexity:** $O(K)$

## Implementation

=== "C++20 (Monotonic Deque)"

    ```cpp
    #include <vector>
    #include <deque>

    std::vector<int> maxSlidingWindow(const std::vector<int>& nums, int k) {
        std::deque<int> dq;
        std::vector<int> ans;
        for (int i = 0; i < (int)nums.size(); ++i) {
            if (!dq.empty() && dq.front() <= i - k) dq.pop_front();
            while (!dq.empty() && nums[dq.back()] <= nums[i]) dq.pop_back();
            dq.push_back(i);
            if (i >= k - 1) ans.push_back(nums[dq.front()]);
        }
        return ans;
    }
    ```

=== "C++ (Multiset $O(N \log K)$)"

    ```cpp
    #include <vector>
    #include <set>

    std::vector<int> maxSlidingWindowSlow(const std::vector<int>& nums, int k) {
        std::multiset<int> window;
        std::vector<int> ans;
        for (int i = 0; i < (int)nums.size(); ++i) {
            window.insert(nums[i]);
            if (i >= k) window.erase(window.find(nums[i - k]));
            if (i >= k - 1) ans.push_back(*window.rbegin());
        }
        return ans;
    }
    ```

??? question "Practice Problems"
    - [LeetCode 239 - Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)