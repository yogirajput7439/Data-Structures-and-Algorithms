# Intuition

We need to find whether any number appears more than once in the array such that the difference between their indices is less than or equal to `k`.

My first thought is to use a HashMap to store each number along with its latest index.

Whenever we encounter a number that already exists in the HashMap, we calculate the difference between the current index and its previously stored index.

If the difference is less than or equal to `k`, we return `true`. Otherwise, we update its index.

# Approach

1. Create a HashMap to store each number and its latest index.
2. Traverse the array using a loop.
3. Check whether the current number already exists in the HashMap.
4. If it exists, calculate the difference between the current index and the previously stored index.
5. If the difference is less than or equal to `k`, return `true`.
6. Otherwise, update the number's index in the HashMap.
7. If no nearby duplicate is found, return `false`.

# Complexity

- **Time complexity:** \(O(n)\) average — We traverse the array once, and HashMap operations take \(O(1)\) average time.

- **Space complexity:** \(O(n)\) — In the worst case, we store all elements in the HashMap.

# Code

### C++ Solution

```cpp
class Solution {
public:
    bool containsNearbyDuplicate(vector<int>& nums, int k) {
        unordered_map<int, int> seen;

        for (int i = 0; i < nums.size(); i++) {
            if (seen.find(nums[i]) != seen.end()) {
                if (i - seen[nums[i]] <= k) {
                    return true;
                }
            }

            seen[nums[i]] = i;
        }

        return false;
    }
};
```

### Python Solution

```python
class Solution:
    def containsNearbyDuplicate(self, nums: List[int], k: int) -> bool:
        seen = {}

        for i in range(len(nums)):
            if nums[i] in seen:
                if i - seen[nums[i]] <= k:
                    return True

            seen[nums[i]] = i

        return False
```
