# DSA Mastery Roadmap for SDE2 & SDE3 Roles

This guide provides a comprehensive plan to master Data Structures and Algorithms (DSA) for SDE2 and SDE3 interviews at top tech companies.

---

## 1. Core Data Structures
- Arrays & Strings: Manipulation, sliding window, two pointers
- Linked Lists: Single, double, cycle detection, reversal
- Stacks & Queues: Applications, monotonic stack/queue
- Hash Tables & Sets: Hashing, collision resolution, custom hash
- Trees: Binary, BST, AVL, Trie, Segment Tree, Fenwick Tree
- Heaps: Min/Max heap, heapify, priority queue
- Graphs: Representation, BFS, DFS, shortest path, topological sort

---

## 2. Algorithms
- Sorting: Quick, Merge, Heap, Radix, Counting
- Searching: Binary search, search in rotated array
- Recursion & Backtracking: Subsets, permutations, N-Queens
- Dynamic Programming: Memoization, tabulation, patterns (knapsack, LIS, LCS, matrix DP)
- Greedy Algorithms: Activity selection, interval scheduling
- Bit Manipulation: XOR, AND, OR tricks
- String Algorithms: KMP, Rabin-Karp, Z-algorithm

---

## 3. Advanced Topics
- Graph Algorithms: Dijkstra, Bellman-Ford, Floyd-Warshall, Kruskal, Prim, Tarjan's SCC
- Range Queries: Segment Tree, Binary Indexed Tree
- Disjoint Set Union (DSU): Union-find, path compression
- Geometry: Convex hull, line sweep
- Mathematical Algorithms: Sieve, GCD, modular arithmetic

---

## 4. Problem Solving Strategy
- Practice on LeetCode, Codeforces, InterviewBit, HackerRank
- Focus on patterns, not memorization
- Time yourself to simulate interviews
- Review solutions and optimize

---

## 5. Resources
- **Books:**
    - "Cracking the Coding Interview" by Gayle Laakmann McDowell
    - "Elements of Programming Interviews" by Adnan Aziz
- **Websites:**
    - LeetCode (must-do lists)
    - Codeforces (contests)
    - GeeksforGeeks (topic-wise)
    - InterviewBit (interview tracks)
- **YouTube Channels:**
    - "Abdul Bari" (DSA explanations)
    - "WilliamFiset" (visualizations)

---

## 6. Weekly Plan (Sample)
- **Weeks 1-2:** Arrays, Strings, Linked Lists, Stacks, Queues
- **Weeks 3-4:** Trees, Heaps, Hash Tables, Sets
- **Weeks 5-6:** Graphs, Recursion, Backtracking
- **Weeks 7-8:** DP, Greedy, Bit Manipulation
- **Weeks 9-10:** Advanced topics, mock interviews

---

## 7. DSA Patterns: Identification, Questions & Tips

Below are the most important DSA patterns for interviews. For each pattern, you’ll find:
- How to identify the pattern
- 20 representative questions
- Tips for solving

### 1. Sliding Window
**How to Guess:** Problems involving subarrays/substrings, fixed or variable window size, maximum/minimum sum/count.
**Questions:**
1. Maximum Sum Subarray of Size K
2. Longest Substring Without Repeating Characters
3. Minimum Size Subarray Sum
4. Longest Substring with K Distinct Characters
5. Fruits into Baskets
6. Permutation in String
7. Smallest Window in String Containing All Characters
8. Longest Repeating Character Replacement
9. Maximum Points You Can Obtain from Cards
10. Subarrays with K Different Integers
11. Count Number of Nice Subarrays
12. Find All Anagrams in a String
13. Maximum Number of Vowels in a Substring
14. Longest Subarray of 1's After Deleting One Element
15. Shortest Subarray with Sum at Least K
16. Longest Subarray with Sum Less Than or Equal to K
17. Subarray Product Less Than K
18. Longest Substring with At Most Two Distinct Characters
19. Longest Substring with At Most K Repeating Characters
20. Maximum Average Subarray
**Tips:**
- Use two pointers to define window boundaries
- Expand/shrink window based on constraints
- Maintain running counts/sums

### Sliding Window Solutions

#### 1. Maximum Sum Subarray of Size K
```python
# Given an array and integer k, find the maximum sum of any contiguous subarray of size k.
def max_sum_subarray(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    return max_sum
```

#### 2. Longest Substring Without Repeating Characters
```python
# Given a string, find the length of the longest substring without repeating characters.
def length_of_longest_substring(s):
    char_set = set()
    left = 0
    max_len = 0
    for right in range(len(s)):
        while s[right] in char_set:
            char_set.remove(s[left])
            left += 1
        char_set.add(s[right])
        max_len = max(max_len, right - left + 1)
    return max_len
```

#### 3. Minimum Size Subarray Sum
```python
# Given an array and a target sum, find the minimal length of a contiguous subarray with sum >= target.
def min_subarray_len(target, arr):
    left = 0
    total = 0
    min_len = float('inf')
    for right in range(len(arr)):
        total += arr[right]
        while total >= target:
            min_len = min(min_len, right - left + 1)
            total -= arr[left]
            left += 1
    return min_len if min_len != float('inf') else 0
```

#### 4. Longest Substring with K Distinct Characters
```python
# Given a string, find the length of the longest substring with at most K distinct characters.
def longest_substring_k_distinct(s, k):
    left = 0
    max_len = 0
    char_count = {}
    for right in range(len(s)):
        char_count[s[right]] = char_count.get(s[right], 0) + 1
        while len(char_count) > k:
            char_count[s[left]] -= 1
            if char_count[s[left]] == 0:
                del char_count[s[left]]
            left += 1
        max_len = max(max_len, right - left + 1)
    return max_len
```

#### 5. Fruits into Baskets
```python
# Given an array representing types of fruits, find the length of the longest subarray with at most 2 types.
def total_fruit(fruits):
    left = 0
    max_len = 0
    basket = {}
    for right in range(len(fruits)):
        basket[fruits[right]] = basket.get(fruits[right], 0) + 1
        while len(basket) > 2:
            basket[fruits[left]] -= 1
            if basket[fruits[left]] == 0:
                del basket[fruits[left]]
            left += 1
        max_len = max(max_len, right - left + 1)
    return max_len
```

#### 6. Permutation in String
```python
# Given two strings s1 and s2, return True if s2 contains a permutation of s1.
def check_inclusion(s1, s2):
    from collections import Counter
    n, m = len(s1), len(s2)
    if n > m:
        return False
    s1_count = Counter(s1)
    window = Counter(s2[:n])
    if s1_count == window:
        return True
    for i in range(n, m):
        window[s2[i]] += 1
        window[s2[i-n]] -= 1
        if window[s2[i-n]] == 0:
            del window[s2[i-n]]
        if window == s1_count:
            return True
    return False
```

#### 7. Smallest Window in String Containing All Characters
```python
# Given two strings s and t, find the minimum window in s which contains all the characters of t.
def min_window(s, t):
    from collections import Counter
    if not t or not s:
        return ""
    dict_t = Counter(t)
    required = len(dict_t)
    l, r = 0, 0
    formed = 0
    window_counts = {}
    ans = float('inf'), None, None
    while r < len(s):
        character = s[r]
        window_counts[character] = window_counts.get(character, 0) + 1
        if character in dict_t and window_counts[character] == dict_t[character]:
            formed += 1
        while l <= r and formed == required:
            character = s[l]
            if r - l + 1 < ans[0]:
                ans = (r - l + 1, l, r)
            window_counts[character] -= 1
            if character in dict_t and window_counts[character] < dict_t[character]:
                formed -= 1
            l += 1
        r += 1
    return "" if ans[0] == float('inf') else s[ans[1]:ans[2]+1]
```

#### 8. Longest Repeating Character Replacement
```python
# Given a string s and an integer k, find the length of the longest substring containing the same letter you can get after performing at most k replacements.
def character_replacement(s, k):
    count = {}
    max_count = 0
    left = 0
    result = 0
    for right in range(len(s)):
        count[s[right]] = count.get(s[right], 0) + 1
        max_count = max(max_count, count[s[right]])
        while (right - left + 1) - max_count > k:
            count[s[left]] -= 1
            left += 1
        result = max(result, right - left + 1)
    return result
```

#### 9. Maximum Points You Can Obtain from Cards
```python
# Given an array of card points and an integer k, pick k cards from either end to maximize the score.
def max_score(cardPoints, k):
    n = len(cardPoints)
    total = sum(cardPoints[:k])
    max_total = total
    for i in range(1, k+1):
        total = total - cardPoints[k-i] + cardPoints[-i]
        max_total = max(max_total, total)
    return max_total
```

#### 10. Subarrays with K Different Integers
```python
# Given an array, return the number of subarrays with exactly K different integers.
def subarrays_with_k_distinct(A, K):
    def at_most_k(A, K):
        count = {}
        res = left = 0
        for right in range(len(A)):
            count[A[right]] = count.get(A[right], 0) + 1
            while len(count) > K:
                count[A[left]] -= 1
                if count[A[left]] == 0:
                    del count[A[left]]
                left += 1
            res += right - left + 1
        return res
    return at_most_k(A, K) - at_most_k(A, K-1)
```

#### 11. Count Number of Nice Subarrays
```python
# Given an array of integers and an integer k, return the number of subarrays with exactly k odd numbers.
def number_of_nice_subarrays(nums, k):
    def at_most_k(nums, k):
        left = res = count = 0
        for right in range(len(nums)):
            if nums[right] % 2 == 1:
                k -= 1
            while k < 0:
                if nums[left] % 2 == 1:
                    k += 1
                left += 1
            res += right - left + 1
        return res
    return at_most_k(nums, k) - at_most_k(nums, k-1)
```

#### 12. Find All Anagrams in a String
```python
# Given a string s and a non-empty string p, find all start indices of p's anagrams in s.
def find_anagrams(s, p):
    from collections import Counter
    res = []
    p_count = Counter(p)
    s_count = Counter(s[:len(p)-1])
    for i in range(len(p)-1, len(s)):
        s_count[s[i]] += 1
        if s_count == p_count:
            res.append(i - len(p) + 1)
        s_count[s[i - len(p) + 1]] -= 1
        if s_count[s[i - len(p) + 1]] == 0:
            del s_count[s[i - len(p) + 1]]
    return res
```

#### 13. Maximum Number of Vowels in a Substring
```python
# Given a string s and an integer k, return the maximum number of vowel letters in any substring of s with length k.
def max_vowels(s, k):
    vowels = set('aeiou')
    count = max_count = 0
    for i in range(len(s)):
        if s[i] in vowels:
            count += 1
        if i >= k and s[i - k] in vowels:
            count -= 1
        max_count = max(max_count, count)
    return max_count
```

#### 14. Longest Subarray of 1's After Deleting One Element
```python
# Given a binary array, find the length of the longest subarray containing only 1's after deleting one element.
def longest_subarray(nums):
    left = 0
    zero_count = 0
    max_len = 0
    for right in range(len(nums)):
        if nums[right] == 0:
            zero_count += 1
        while zero_count > 1:
            if nums[left] == 0:
                zero_count -= 1
            left += 1
        max_len = max(max_len, right - left)
    return max_len
```

#### 15. Shortest Subarray with Sum at Least K
```python
# Given an array and an integer k, find the length of the shortest, non-empty, subarray with sum at least k.
from collections import deque
def shortest_subarray(A, K):
    n = len(A)
    prefix = [0]
    for num in A:
        prefix.append(prefix[-1] + num)
    res = n + 1
    dq = deque()
    for i in range(len(prefix)):
        while dq and prefix[i] - prefix[dq[0]] >= K:
            res = min(res, i - dq.popleft())
        while dq and prefix[i] <= prefix[dq[-1]]:
            dq.pop()
        dq.append(i)
    return res if res <= n else -1
```

#### 16. Longest Subarray with Sum Less Than or Equal to K
```python
# Given an array and integer k, find the length of the longest subarray with sum <= k.
def longest_subarray_sum_leq_k(nums, k):
    left = total = 0
    max_len = 0
    for right in range(len(nums)):
        total += nums[right]
        while total > k and left <= right:
            total -= nums[left]
            left += 1
        max_len = max(max_len, right - left + 1)
    return max_len
```

#### 17. Subarray Product Less Than K
```python
# Given an array of positive integers and integer k, return the number of contiguous subarrays where the product is less than k.
def num_subarray_product_less_than_k(nums, k):
    if k <= 1:
        return 0
    prod = 1
    left = res = 0
    for right in range(len(nums)):
        prod *= nums[right]
        while prod >= k:
            prod //= nums[left]
            left += 1
        res += right - left + 1
    return res
```

#### 18. Longest Substring with At Most Two Distinct Characters
```python
# Given a string, find the length of the longest substring with at most two distinct characters.
def length_of_longest_substring_two_distinct(s):
    left = 0
    max_len = 0
    char_count = {}
    for right in range(len(s)):
        char_count[s[right]] = char_count.get(s[right], 0) + 1
        while len(char_count) > 2:
            char_count[s[left]] -= 1
            if char_count[s[left]] == 0:
                del char_count[s[left]]
            left += 1
        max_len = max(max_len, right - left + 1)
    return max_len
```

#### 19. Longest Substring with At Most K Repeating Characters
```python
# Given a string and integer k, find the length of the longest substring with at most k repeating characters.
def longest_substring_k_repeating(s, k):
    left = 0
    max_len = 0
    char_count = {}
    for right in range(len(s)):
        char_count[s[right]] = char_count.get(s[right], 0) + 1
        while char_count[s[right]] > k:
            char_count[s[left]] -= 1
            left += 1
        max_len = max(max_len, right - left + 1)
    return max_len
```

#### 20. Maximum Average Subarray
```python
# Given an array and integer k, find the maximum average value of any contiguous subarray of length k.
def find_max_average(nums, k):
    window_sum = sum(nums[:k])
    max_sum = window_sum
    for i in range(k, len(nums)):
        window_sum += nums[i] - nums[i - k]
        max_sum = max(max_sum, window_sum)
    return max_sum / k
```

### 2. Two Pointers
**How to Guess:** Problems with sorted arrays, finding pairs/triplets, removing duplicates, partitioning.
**Questions:**
1. Two Sum II - Input Array Is Sorted
2. Remove Duplicates from Sorted Array
3. Move Zeroes
4. Container With Most Water
5. Trapping Rain Water
6. 3Sum
7. 4Sum
8. Remove Element
9. Reverse String
10. Merge Sorted Array
11. Intersection of Two Arrays
12. Valid Palindrome
13. Squares of a Sorted Array
14. Rotate Array
15. Sort Colors
16. Minimum Size Subarray Sum
17. Find the Duplicate Number
18. Pair with Target Sum
19. Dutch National Flag Problem
20. Subarray Sum Equals K
**Tips:**
- Use left/right pointers to scan from ends
- Move pointers based on comparison
- Useful for in-place operations

### Two Pointers Solutions

#### 1. Two Sum II - Input Array Is Sorted
```python
# Find two numbers in a sorted array that add up to a target.
def two_sum(numbers, target):
    left, right = 0, len(numbers) - 1
    while left < right:
        s = numbers[left] + numbers[right]
        if s == target:
            return [left + 1, right + 1]
        elif s < target:
            left += 1
        else:
            right -= 1
    return []
```

#### 2. Remove Duplicates from Sorted Array
```python
# Remove duplicates in-place from a sorted array and return the new length.
def remove_duplicates(nums):
    if not nums:
        return 0
    i = 0
    for j in range(1, len(nums)):
        if nums[j] != nums[i]:
            i += 1
            nums[i] = nums[j]
    return i + 1
```

#### 3. Move Zeroes
```python
# Move all zeroes to the end of the array while maintaining the order of non-zero elements.
def move_zeroes(nums):
    j = 0
    for i in range(len(nums)):
        if nums[i] != 0:
            nums[j], nums[i] = nums[i], nums[j]
            j += 1
```

#### 4. Container With Most Water
```python
# Find two lines that together with the x-axis form a container, such that the container contains the most water.
def max_area(height):
    left, right = 0, len(height) - 1
    max_area = 0
    while left < right:
        max_area = max(max_area, min(height[left], height[right]) * (right - left))
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    return max_area
```

#### 5. Trapping Rain Water
```python
# Given n non-negative integers representing an elevation map, compute how much water it can trap after raining.
def trap(height):
    left, right = 0, len(height) - 1
    left_max, right_max = 0, 0
    water = 0
    while left < right:
        if height[left] < height[right]:
            left_max = max(left_max, height[left])
            water += left_max - height[left]
            left += 1
        else:
            right_max = max(right_max, height[right])
            water += right_max - height[right]
            right -= 1
    return water
```

#### 6. 3Sum
```python
# Find all unique triplets in the array which gives the sum of zero.
def three_sum(nums):
    nums.sort()
    res = []
    for i in range(len(nums)):
        if i > 0 and nums[i] == nums[i-1]:
            continue
        left, right = i+1, len(nums)-1
        while left < right:
            s = nums[i] + nums[left] + nums[right]
            if s < 0:
                left += 1
            elif s > 0:
                right -= 1
            else:
                res.append([nums[i], nums[left], nums[right]])
                left += 1
                right -= 1
                while left < right and nums[left] == nums[left-1]:
                    left += 1
                while left < right and nums[right] == nums[right+1]:
                    right -= 1
    return res
```

#### 7. 4Sum
```python
# Find all unique quadruplets in the array which gives the sum of target.
def four_sum(nums, target):
    nums.sort()
    res = []
    n = len(nums)
    for i in range(n):
        if i > 0 and nums[i] == nums[i-1]:
            continue
        for j in range(i+1, n):
            if j > i+1 and nums[j] == nums[j-1]:
                continue
            left, right = j+1, n-1
            while left < right:
                s = nums[i] + nums[j] + nums[left] + nums[right]
                if s < target:
                    left += 1
                elif s > target:
                    right -= 1
                else:
                    res.append([nums[i], nums[j], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left-1]:
                        left += 1
                    while left < right and nums[right] == nums[right+1]:
                        right -= 1
    return res
```

#### 8. Remove Element
```python
# Remove all instances of a value in-place and return the new length.
def remove_element(nums, val):
    i = 0
    for j in range(len(nums)):
        if nums[j] != val:
            nums[i] = nums[j]
            i += 1
    return i
```

#### 9. Reverse String
```python
# Reverse the input string in-place.
def reverse_string(s):
    left, right = 0, len(s) - 1
    while left < right:
        s[left], s[right] = s[right], s[left]
        left += 1
        right -= 1
```

#### 10. Merge Sorted Array
```python
# Merge two sorted arrays into one sorted array in-place.
def merge(nums1, m, nums2, n):
    i, j, k = m-1, n-1, m+n-1
    while i >= 0 and j >= 0:
        if nums1[i] > nums2[j]:
            nums1[k] = nums1[i]
            i -= 1
        else:
            nums1[k] = nums2[j]
            j -= 1
        k -= 1
    while j >= 0:
        nums1[k] = nums2[j]
        j -= 1
        k -= 1
```

#### 11. Intersection of Two Arrays
```python
# Return the intersection of two arrays as a list of unique elements.
def intersection(nums1, nums2):
    return list(set(nums1) & set(nums2))
```

#### 12. Valid Palindrome
```python
# Check if a string is a palindrome considering only alphanumeric characters.
def is_palindrome(s):
    s = ''.join(c.lower() for c in s if c.isalnum())
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```

#### 13. Squares of a Sorted Array
```python
# Return an array of the squares of each number sorted in non-decreasing order.
def sorted_squares(nums):
    n = len(nums)
    res = [0] * n
    left, right = 0, n - 1
    for i in range(n-1, -1, -1):
        if abs(nums[left]) > abs(nums[right]):
            res[i] = nums[left] ** 2
            left += 1
        else:
            res[i] = nums[right] ** 2
            right -= 1
    return res
```

#### 14. Rotate Array
```python
# Rotate the array to the right by k steps.
def rotate(nums, k):
    k %= len(nums)
    nums[:] = nums[-k:] + nums[:-k]
```

#### 15. Sort Colors
```python
# Sort an array with 0s, 1s, and 2s in-place.
def sort_colors(nums):
    low, mid, high = 0, 0, len(nums) - 1
    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
```

#### 16. Minimum Size Subarray Sum
```python
# Find the minimal length of a contiguous subarray with sum >= target.
def min_subarray_len(target, nums):
    left = 0
    total = 0
    min_len = float('inf')
    for right in range(len(nums)):
        total += nums[right]
        while total >= target:
            min_len = min(min_len, right - left + 1)
            total -= nums[left]
            left += 1
    return min_len if min_len != float('inf') else 0
```

#### 17. Find the Duplicate Number
```python
# Find the duplicate number in an array containing n+1 integers where each integer is between 1 and n.
def find_duplicate(nums):
    slow = nums[0]
    fast = nums[0]
    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break
    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = fast.next
    return slow
```

#### 18. Pair with Target Sum
```python
# Find indices of the two numbers in a sorted array that add up to the target.
def pair_with_target_sum(arr, target):
    left, right = 0, len(arr) - 1
    while left < right:
        s = arr[left] + arr[right]
        if s == target:
            return [left, right]
        elif s < target:
            left += 1
        else:
            right -= 1
    return [-1, -1]
```

#### 19. Dutch National Flag Problem
```python
# Sort an array of 0s, 1s, and 2s in-place.
def dutch_national_flag(nums):
    low, mid, high = 0, 0, len(nums) - 1
    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
```

#### 20. Subarray Sum Equals K
```python
# Count the number of subarrays whose sum equals k.
def subarray_sum(nums, k):
    from collections import defaultdict
    count = 0
    curr_sum = 0
    prefix = defaultdict(int)
    prefix[0] = 1
    for num in nums:
        curr_sum += num
        count += prefix[curr_sum - k]
        prefix[curr_sum] += 1
    return count
```

### 3. Fast & Slow Pointers (Tortoise & Hare)
**How to Guess:** Linked list cycles, finding middle, palindrome check, duplicate detection.
**Questions:**
1. Linked List Cycle
2. Linked List Cycle II
3. Happy Number
4. Middle of the Linked List
5. Palindrome Linked List
6. Find Duplicate Number
7. Detect Cycle in Array
8. Circular Array Loop
9. Intersection of Two Linked Lists
10. Remove Nth Node From End of List
11. Reorder List
12. Split Linked List in Parts
13. Odd Even Linked List
14. Rotate List
15. Find the Start of Cycle
16. Find Length of Cycle
17. Find Duplicate in Array
18. Find Intersection Point
19. Find Length of Linked List
20. Check if Linked List is Palindrome
**Tips:**
- Use two pointers moving at different speeds
- Detect cycles or find mid-point efficiently

### Fast & Slow Pointers Solutions

#### 1. Linked List Cycle
```python
# Detect if a linked list has a cycle.
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

#### 2. Linked List Cycle II
```python
# Find the node where the cycle begins in a linked list.
def detect_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            break
    else:
        return None
    slow = head
    while slow != fast:
        slow = slow.next
        fast = fast.next
    return slow
```

#### 3. Happy Number
```python
# Determine if a number is happy.
def is_happy(n):
    def get_next(num):
        return sum(int(i) ** 2 for i in str(num))
    slow = fast = n
    while True:
        slow = get_next(slow)
        fast = get_next(get_next(fast))
        if slow == fast:
            break
    return slow == 1
```

#### 4. Middle of the Linked List
```python
# Find the middle node of a linked list.
def middle_node(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

#### 5. Palindrome Linked List
```python
# Check if a linked list is a palindrome.
def is_palindrome(head):
    vals = []
    while head:
        vals.append(head.val)
        head = head.next
    return vals == vals[::-1]
```

#### 6. Find Duplicate Number
```python
# Find the duplicate number in an array using cycle detection.
def find_duplicate(nums):
    slow = nums[0]
    fast = nums[0]
    while True:
        slow = nums[slow]
        fast = nums[nums[fast]]
        if slow == fast:
            break
    slow = nums[0]
    while slow != fast:
        slow = nums[slow]
        fast = fast.next
    return slow
```

#### 7. Detect Cycle in Array
```python
# Detect a cycle in an array where each value is an index to jump to.
def circular_array_loop(nums):
    n = len(nums)
    def next_index(i):
        return (i + nums[i]) % n
    for i in range(n):
        slow = fast = i
        while True:
            slow = next_index(slow)
            fast = next_index(next_index(fast))
            if nums[slow] * nums[i] < 0 or nums[fast] * nums[i] < 0:
                break
            if slow == fast:
                if slow == next_index(slow):
                    break
                return True
    return False
```

#### 8. Circular Array Loop
```python
# Same as above, but with more explicit cycle check.
# See previous solution for circular_array_loop.
```

#### 9. Intersection of Two Linked Lists
```python
# Find the intersection node of two singly linked lists.
def get_intersection_node(headA, headB):
    a, b = headA, headB
    while a != b:
        a = a.next if a else headB
        b = b.next if b else headA
    return a
```

#### 10. Remove Nth Node From End of List
```python
# Remove the nth node from the end of a linked list.
def remove_nth_from_end(head, n):
    dummy = ListNode(0, head)
    fast = slow = dummy
    for _ in range(n):
        fast = fast.next
    while fast.next:
        fast = fast.next
        slow = slow.next
    slow.next = slow.next.next
    return dummy.next
```

#### 11. Reorder List
```python
# Reorder a linked list as L0→Ln→L1→Ln-1→L2→Ln-2→...
def reorder_list(head):
    if not head or not head.next:
        return
    # Find middle
    slow, fast = head, head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    # Reverse second half
    prev, curr = None, slow
    while curr:
        next_temp = curr.next
        curr.next = prev
        prev = curr
        curr = next_temp
    # Merge two halves
    first, second = head, prev
    while second.next:
        tmp1, tmp2 = first.next, second.next
        first.next = second
        second.next = tmp1
        first, second = tmp1, tmp2
```

#### 12. Split Linked List in Parts
```python
# Split a linked list into k parts as evenly as possible.
def split_list_to_parts(head, k):
    length = 0
    curr = head
    while curr:
        length += 1
        curr = curr.next
    part_size, extra = divmod(length, k)
    res = []
    curr = head
    for i in range(k):
        head = curr
        for j in range(part_size + (i < extra) - 1):
            if curr:
                curr = curr.next
        if curr:
            next_part = curr.next
            curr.next = None
            curr = next_part
        res.append(head)
    return res
```

#### 13. Odd Even Linked List
```python
# Group all odd nodes together followed by even nodes.
def odd_even_list(head):
    if not head or not head.next:
        return
    odd, even = head, head.next
    even_head = even
    while even and even.next:
        odd.next = even.next
        odd = odd.next
        even.next = odd.next
        even = even.next
    odd.next = even_head
    return head
```

#### 14. Rotate List
```python
# Rotate a linked list to the right by k places.
def rotate_right(head, k):
    if not head or not head.next:
        return head
    # Compute length
    old_tail = head
    length = 1
    while old_tail.next:
        old_tail = old_tail.next
        length += 1
    old_tail.next = head
    k = k % length
    new_tail = head
    for _ in range(length - k - 1):
        new_tail = new_tail.next
    new_head = new_tail.next
    new_tail.next = None
    return new_head
```

#### 15. Find the Start of Cycle
```python
# See Linked List Cycle II above (detect_cycle).
```

#### 16. Find Length of Cycle
```python
# Find the length of the cycle in a linked list.
def cycle_length(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            length = 1
            fast = fast.next
            while slow != fast:
                fast = fast.next
                length += 1
            return length
    return 0
```

#### 17. Find Duplicate in Array
```python
# See Find Duplicate Number above.
```

#### 18. Find Intersection Point
```python
# See Intersection of Two Linked Lists above.
```

#### 19. Find Length of Linked List
```python
# Find the length of a linked list.
def length_of_list(head):
    length = 0
    while head:
        length += 1
        head = head.next
    return length
```

#### 20. Check if Linked List is Palindrome
```python
# See Palindrome Linked List above.
```

---

## 8. Merge Intervals
- Merge Intervals: Merging overlapping intervals in a list
- Insert Interval: Inserting a new interval and merging if necessary
- Meeting Rooms: Checking if a person can attend all meetings
- Meeting Rooms II: Finding the minimum number of meeting rooms required
- Minimum Number of Arrows to Burst Balloons: Finding the minimum number of arrows to burst all balloons
- Non-overlapping Intervals: Finding the minimum number of intervals to remove to make the rest non-overlapping
- Employee Free Time: Finding common free time intervals among employees
- Interval List Intersections: Finding intersections between two lists of intervals
- Conflicting Appointments: Checking if any appointments conflict
- Summary Ranges: Summarizing ranges in a sorted array

---

## Merge Intervals Solutions

#### 1. Merge Intervals
```python
# Merge all overlapping intervals.
def merge(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = []
    for interval in intervals:
        if not merged or merged[-1][1] < interval[0]:
            merged.append(interval)
        else:
            merged[-1][1] = max(merged[-1][1], interval[1])
    return merged
```

#### 2. Insert Interval
```python
# Insert a new interval into a list of non-overlapping intervals and merge if necessary.
def insert(intervals, newInterval):
    res = []
    for i in intervals:
        if i[1] < newInterval[0]:
            res.append(i)
        elif i[0] > newInterval[1]:
            res.append(newInterval)
            newInterval = i
        else:
            newInterval[0] = min(newInterval[0], i[0])
            newInterval[1] = max(newInterval[1], i[1])
    res.append(newInterval)
    return res
```

#### 3. Meeting Rooms
```python
# Determine if a person could attend all meetings.
def can_attend_meetings(intervals):
    intervals.sort(key=lambda x: x[0])
    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i-1][1]:
            return False
    return True
```

#### 4. Meeting Rooms II
```python
# Find the minimum number of meeting rooms required.
def min_meeting_rooms(intervals):
    if not intervals:
        return 0
    starts = sorted([i[0] for i in intervals])
    ends = sorted([i[1] for i in intervals])
    s = e = rooms = 0
    while s < len(intervals):
        if starts[s] < ends[e]:
            rooms += 1
            s += 1
        else:
            e += 1
            s += 1
    return rooms
```

#### 5. Minimum Number of Arrows to Burst Balloons
```python
# Find the minimum number of arrows to burst all balloons.
def find_min_arrow_shots(points):
    if not points:
        return 0
    points.sort(key=lambda x: x[1])
    arrows = 1
    end = points[0][1]
    for x, y in points[1:]:
        if x > end:
            arrows += 1
            end = y
    return arrows
```

#### 6. Non-overlapping Intervals
```python
# Find the minimum number of intervals to remove to make the rest non-overlapping.
def erase_overlap_intervals(intervals):
    intervals.sort(key=lambda x: x[1])
    count = 0
    end = float('-inf')
    for i in intervals:
        if i[0] < end:
            count += 1
        else:
            end = i[1]
    return count
```

#### 7. Employee Free Time
```python
# Find common free time intervals among employees.
def employee_free_time(schedule):
    intervals = [i for s in schedule for i in s]
    intervals.sort(key=lambda x: x.start)
    res = []
    prev_end = intervals[0].end
    for i in intervals[1:]:
        if i.start > prev_end:
            res.append([prev_end, i.start])
        prev_end = max(prev_end, i.end)
    return res
```

#### 8. Interval List Intersections
```python
# Find intersections between two lists of intervals.
def interval_intersection(A, B):
    i = j = 0
    res = []
    while i < len(A) and j < len(B):
        lo = max(A[i][0], B[j][0])
        hi = min(A[i][1], B[j][1])
        if lo <= hi:
            res.append([lo, hi])
        if A[i][1] < B[j][1]:
            i += 1
        else:
            j += 1
    return res
```

#### 9. Conflicting Appointments
```python
# Check if any appointments conflict.
def has_conflict(intervals):
    intervals.sort(key=lambda x: x[0])
    for i in range(1, len(intervals)):
        if intervals[i][0] < intervals[i-1][1]:
            return True
    return False
```

#### 10. Summary Ranges
```python
# Summarize ranges in a sorted array.
def summary_ranges(nums):
    res = []
    i = 0
    while i < len(nums):
        start = nums[i]
        while i + 1 < len(nums) and nums[i + 1] == nums[i] + 1:
            i += 1
        end = nums[i]
        if start == end:
            res.append(str(start))
        else:
            res.append(f"{start}->{end}")
        i += 1
    return res
```

#### 11. Erase Overlapping Intervals
```python
# See Non-overlapping Intervals above (erase_overlap_intervals).
```

#### 12. Find Right Interval
```python
# Find the right interval for each interval.
def find_right_interval(intervals):
    import bisect
    starts = sorted((x[0], i) for i, x in enumerate(intervals))
    res = []
    for x in intervals:
        idx = bisect.bisect_left(starts, (x[1],))
        res.append(starts[idx][1] if idx < len(starts) else -1)
    return res
```

#### 13. Maximum Length of Pair Chain
```python
# Find the longest chain of pairs.
def find_longest_chain(pairs):
    pairs.sort(key=lambda x: x[1])
    curr = float('-inf')
    res = 0
    for x, y in pairs:
        if x > curr:
            res += 1
            curr = y
    return res
```

#### 14. Range Module
```python
# Implement a range module (add/remove/query intervals).
# This is a complex problem, see LeetCode 715 for full implementation.
```

#### 15. Car Pooling
```python
# Determine if it is possible to pick up and drop off all passengers.
def car_pooling(trips, capacity):
    stops = [0] * 1001
    for num, start, end in trips:
        stops[start] += num
        stops[end] -= num
    curr = 0
    for s in stops:
        curr += s
        if curr > capacity:
            return False
    return True
```

#### 16. My Calendar I
```python
# Book intervals without overlap.
class MyCalendar:
    def __init__(self):
        self.bookings = []
    def book(self, start, end):
        for s, e in self.bookings:
            if max(s, start) < min(e, end):
                return False
        self.bookings.append((start, end))
        return True
```

#### 17. My Calendar II
```python
# Book intervals allowing double booking but not triple.
# See LeetCode 731 for full implementation.
```

#### 18. My Calendar III
```python
# Book intervals and return the maximum number of concurrent bookings.
# See LeetCode 732 for full implementation.
```

#### 19. Find Common Free Time
```python
# See Employee Free Time above.
```

#### 20. Split Intervals
```python
# Split intervals into non-overlapping groups.
# This is a custom problem, typically solved by sorting and grouping.
```

### Cyclic Sort
**How to Guess:** Problems with arrays containing numbers in a range (1 to N), finding missing/duplicate numbers, in-place sorting.
**Questions:**
1. Find the Missing Number
2. Find All Numbers Disappeared in an Array
3. Find Duplicate Number
4. Find All Duplicates in an Array
5. First Missing Positive
6. Set Mismatch
7. Find Error Numbers
8. Find Smallest Missing Number
9. Find Repeating and Missing Number
10. Find Numbers with Odd Occurrences
11. Find Numbers with Even Occurrences
12. Find Numbers Appearing Once
13. Find Numbers Appearing Twice
14. Find Numbers Appearing Thrice
15. Find Numbers Not Present
16. Find Numbers Present Multiple Times
17. Find Numbers in Range
18. Find Numbers Out of Range
19. Find Numbers in Cyclic Order
20. Find Numbers in Non-Cyclic Order
**Tips:**
- Place each number at its correct index
- Swap elements until every number is at its correct position
- Useful for O(n) time and O(1) space solutions

### Cyclic Sort Solutions

#### 1. Find the Missing Number
```python
def missing_number(nums):
    n = len(nums)
    total = n * (n + 1) // 2
    return total - sum(nums)
```

#### 2. Find All Numbers Disappeared in an Array
```python
def find_disappeared_numbers(nums):
    for i in range(len(nums)):
        index = abs(nums[i]) - 1
        nums[index] = -abs(nums[index])
    return [i + 1 for i in range(len(nums)) if nums[i] > 0]
```

#### 3. Find Duplicate Number
```python
def find_duplicate(nums):
    while nums[0] != nums[nums[0]]:
        nums[nums[0]], nums[0] = nums[0], nums[nums[0]]
    return nums[0]
```

#### 4. Find All Duplicates in an Array
```python
def find_duplicates(nums):
    res = []
    for num in nums:
        index = abs(num) - 1
        if nums[index] < 0:
            res.append(abs(num))
        else:
            nums[index] = -nums[index]
    return res
```

#### 5. First Missing Positive
```python
def first_missing_positive(nums):
    n = len(nums)
    for i in range(n):
        while 1 <= nums[i] <= n and nums[nums[i]-1] != nums[i]:
            nums[nums[i]-1], nums[i] = nums[i], nums[nums[i]-1]
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```

#### 6. Set Mismatch
```python
def find_error_nums(nums):
    n = len(nums)
    count = [0] * (n + 1)
    for num in nums:
        count[num] += 1
    for i in range(1, n + 1):
        if count[i] == 2:
            duplicate = i
        if count[i] == 0:
            missing = i
    return [duplicate, missing]
```

#### 7. Find Error Numbers
```python
def find_error_numbers(nums):
    n = len(nums)
    count = [0] * (n + 1)
    for num in nums:
        count[num] += 1
    for i in range(1, n + 1):
        if count[i] == 2:
            duplicate = i
        if count[i] == 0:
            missing = i
    return [duplicate, missing]
```

#### 8. Find Smallest Missing Number
```python
def smallest_missing_number(nums):
    n = len(nums)
    for i in range(n):
        while 0 < nums[i] <= n and nums[nums[i]-1] != nums[i]:
            nums[nums[i]-1], nums[i] = nums[i], nums[nums[i]-1]
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```

#### 9. Find Repeating and Missing Number
```python
def find_repeating_and_missing(nums):
    n = len(nums)
    repeating = missing = -1
    for num in nums:
        if nums[abs(num)-1] < 0:
            repeating = abs(num)
        else:
            nums[abs(num)-1] *= -1
    for i in range(n):
        if nums[i] > 0:
            missing = i + 1
    return (repeating, missing)
```

#### 10. Find Numbers with Odd Occurrences
```python
def find_odd_occurrences(nums):
    from collections import Counter
    return [num for num, count in Counter(nums).items() if count % 2 == 1]
```

#### 11. Find Numbers with Even Occurrences
```python
def find_even_occurrences(nums):
    from collections import Counter
    return [num for num, count in Counter(nums).items() if count % 2 == 0]
```

#### 12. Find Numbers Appearing Once
```python
def find_numbers_appearing_once(nums):
    from collections import Counter
    return [num for num, count in Counter(nums).items() if count == 1]
```

#### 13. Find Numbers Appearing Twice
```python
def find_numbers_appearing_twice(nums):
    from collections import Counter
    return [num for num, count in Counter(nums).items() if count == 2]
```

#### 14. Find Numbers Appearing Thrice
```python
def find_numbers_appearing_thrice(nums):
    from collections import Counter
    return [num for num, count in Counter(nums).items() if count == 3]
```

#### 15. Find Numbers Not Present
```python
def find_numbers_not_present(nums, n):
    return list(set(range(1, n+1)) - set(nums))
```

#### 16. Find Numbers Present Multiple Times
```python
def find_numbers_present_multiple_times(nums):
    from collections import Counter
    return [num for num, count in Counter(nums).items() if count > 1]
```

#### 17. Find Numbers in Range
```python
def find_numbers_in_range(nums, start, end):
    return [num for num in nums if start <= num <= end]
```

#### 18. Find Numbers Out of Range
```python
def find_numbers_out_of_range(nums, start, end):
    return [num for num in nums if num < start or num > end]
```

#### 19. Find Numbers in Cyclic Order
```python
def is_cyclic_order(nums):
    n = len(nums)
    for i in range(n):
        if nums[i] != (i + 1):
            return False
    return True
```

#### 20. Find Numbers in Non-Cyclic Order
```python
def is_non_cyclic_order(nums):
    n = len(nums)
    for i in range(n):
        if nums[i] == (i + 1):
            return False
    return True
```

---

## Tree Traversal Solutions

#### 1. Binary Tree Inorder Traversal
```python
# Iterative
def inorder_traversal(root):
    res, stack = [], []
    curr = root
    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        res.append(curr.val)
        curr = curr.right
    return res
```

#### 2. Binary Tree Preorder Traversal
```python
# Iterative
def preorder_traversal(root):
    res, stack = [], [root]
    while stack:
        node = stack.pop()
        if node:
            res.append(node.val)
            stack.append(node.right)
            stack.append(node.left)
    return res
```

#### 3. Binary Tree Postorder Traversal
```python
# Iterative
def postorder_traversal(root):
    res, stack = [], [root]
    while stack:
        node = stack.pop()
        if node:
            res.append(node.val)
            stack.append(node.left)
            stack.append(node.right)
    return res[::-1]
```

#### 4. Binary Tree Level Order Traversal
```python
from collections import deque

def level_order(root):
    res = []
    if not root:
        return res
    queue = deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        res.append(level)
    return res
```

#### 5. Zigzag Level Order Traversal
```python
from collections import deque

def zigzag_level_order(root):
    res = []
    if not root:
        return res
    queue = deque([root])
    left_to_right = True
    while queue:
        level = deque()
        for _ in range(len(queue)):
            node = queue.popleft()
            if left_to_right:
                level.append(node.val)
            else:
                level.appendleft(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        res.append(list(level))
        left_to_right = not left_to_right
    return res
```

#### 6. Maximum Depth of Binary Tree
```python
def max_depth(root):
    if not root:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

#### 7. Diameter of Binary Tree
```python
def diameter_of_binary_tree(root):
    diameter = 0
    def depth(node):
        nonlocal diameter
        if not node:
            return 0
        left = depth(node.left)
        right = depth(node.right)
        diameter = max(diameter, left + right)
        return 1 + max(left, right)
    depth(root)
    return diameter
```

#### 8. Symmetric Tree
```python
def is_symmetric(root):
    def is_mirror(t1, t2):
        if not t1 and not t2:
            return True
        if not t1 or not t2:
            return False
        return t1.val == t2.val and is_mirror(t1.left, t2.right) and is_mirror(t1.right, t2.left)
    return is_mirror(root, root)
```

#### 9. Path Sum
```python
def has_path_sum(root, target_sum):
    if not root:
        return False
    if not root.left and not root.right:
        return root.val == target_sum
    return has_path_sum(root.left, target_sum - root.val) or has_path_sum(root.right, target_sum - root.val)
```

#### 10. Lowest Common Ancestor
```python
def lowest_common_ancestor(root, p, q):
    if not root or root == p or root == q:
        return root
    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)
    if left and right:
        return root
    return left or right
```

#### 11. Serialize and Deserialize Binary Tree
```python
class Codec:
    def serialize(self, root):
        vals = []
        def dfs(node):
            if node:
                vals.append(str(node.val))
                dfs(node.left)
                dfs(node.right)
            else:
                vals.append('#')
        dfs(root)
        return ' '.join(vals)
    def deserialize(self, data):
        vals = iter(data.split())
        def dfs():
            val = next(vals)
            if val == '#':
                return None
            node = TreeNode(int(val))
            node.left = dfs()
            node.right = dfs()
            return node
        return dfs()
```

#### 12. Construct Binary Tree from Traversal
```python
def build_tree(preorder, inorder):
    if not preorder or not inorder:
        return None
    root = TreeNode(preorder[0])
    idx = inorder.index(preorder[0])
    root.left = build_tree(preorder[1:idx+1], inorder[:idx])
    root.right = build_tree(preorder[idx+1:], inorder[idx+1:])
    return root
```

#### 13. Flatten Binary Tree to Linked List
```python
def flatten(root):
    if not root:
        return
    flatten(root.left)
    flatten(root.right)
    if root.left:
        right = root.right
        root.right = root.left
        root.left = None
        curr = root.right
        while curr.right:
            curr = curr.right
        curr.right = right
```

#### 14. Invert Binary Tree
```python
def invert_tree(root):
    if not root:
        return None
    root.left, root.right = invert_tree(root.right), invert_tree(root.left)
    return root
```

#### 15. Count Complete Tree Nodes
```python
def count_nodes(root):
    if not root:
        return 0
    return 1 + count_nodes(root.left) + count_nodes(root.right)
```

#### 16. Balanced Binary Tree
```python
def is_balanced(root):
    def check(node):
        if not node:
            return 0
        left = check(node.left)
        if left == -1:
            return -1
        right = check(node.right)
        if right == -1:
            return -1
        if abs(left - right) > 1:
            return -1
        return 1 + max(left, right)
    return check(root) != -1
```

#### 17. Binary Tree Paths
```python
def binary_tree_paths(root):
    res = []
    def dfs(node, path):
        if node:
            path += str(node.val)
            if not node.left and not node.right:
                res.append(path)
            else:
                dfs(node.left, path + '->')
                dfs(node.right, path + '->')
    dfs(root, '')
    return res
```

#### 18. Sum Root to Leaf Numbers
```python
def sum_numbers(root):
    def dfs(node, curr_sum):
        if not node:
            return 0
        curr_sum = curr_sum * 10 + node.val
        if not node.left and not node.right:
            return curr_sum
        return dfs(node.left, curr_sum) + dfs(node.right, curr_sum)
    return dfs(root, 0)
```

#### 19. Find Leaves of Binary Tree
```python
def find_leaves(root):
    res = []
    def dfs(node):
        if not node:
            return -1
        level = 1 + max(dfs(node.left), dfs(node.right))
        if level == len(res):
            res.append([])
        res[level].append(node.val)
        return level
    dfs(root)
    return res
```

#### 20. Subtree of Another Tree
```python
def is_subtree(s, t):
    def is_same(a, b):
        if not a and not b:
            return True
        if not a or not b:
            return False
        return a.val == b.val and is_same(a.left, b.left) and is_same(a.right, b.right)
    if not s:
        return False
    if is_same(s, t):
        return True
    return is_subtree(s.left, t) or is_subtree(s.right, t)
```

---

## Binary Search Solutions

#### 1. Binary Search
```python
def binary_search(nums, target):
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

#### 2. Search in Rotated Sorted Array
```python
def search_rotated(nums, target):
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        if nums[left] <= nums[mid]:
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1
    return -1
```

#### 3. Find Minimum in Rotated Sorted Array
```python
def find_min(nums):
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        if nums[mid] > nums[right]:
            left = mid + 1
        else:
            right = mid
    return nums[left]
```

#### 4. Find Peak Element
```python
def find_peak_element(nums):
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        if nums[mid] < nums[mid + 1]:
            left = mid + 1
        else:
            right = mid
    return left
```

#### 5. Search Insert Position
```python
def search_insert(nums, target):
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return left
```

#### 6. Find First and Last Position of Element
```python
def search_range(nums, target):
    def find_bound(is_left):
        left, right = 0, len(nums) - 1
        bound = -1
        while left <= right:
            mid = (left + right) // 2
            if nums[mid] == target:
                bound = mid
                if is_left:
                    right = mid - 1
                else:
                    left = mid + 1
            elif nums[mid] < target:
                left = mid + 1
            else:
                right = mid - 1
        return bound
    return [find_bound(True), find_bound(False)]
```

#### 7. Find Kth Smallest/Largest Element
```python
def find_kth(nums, k):
    nums.sort()
    return nums[k-1]
```

#### 8. Find Square Root
```python
def my_sqrt(x):
    left, right = 0, x
    while left <= right:
        mid = (left + right) // 2
        if mid * mid == x:
            return mid
        elif mid * mid < x:
            left = mid + 1
        else:
            right = mid - 1
    return right
```

#### 9. Find Median of Two Sorted Arrays
```python
def find_median_sorted_arrays(nums1, nums2):
    nums = sorted(nums1 + nums2)
    n = len(nums)
    if n % 2 == 1:
        return nums[n // 2]
    else:
        return (nums[n // 2 - 1] + nums[n // 2]) / 2
```

#### 10. Find Element in Infinite Sorted Array
```python
def search_in_infinite_array(get, target):
    left, right = 0, 1
    while get(right) < target:
        left = right
        right *= 2
    while left <= right:
        mid = (left + right) // 2
        val = get(mid)
        if val == target:
            return mid
        elif val < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

#### 11. Find Range in Sorted Array
```python
def find_range(nums, target):
    left = search_insert(nums, target)
    right = search_insert(nums, target + 1) - 1
    if left < len(nums) and nums[left] == target:
        return [left, right]
    return [-1, -1]
```

#### 12. Find Missing Number
```python
def missingNumber(nums):
    res = len(nums)
    for i, num in enumerate(nums):
        res ^= i ^ num
    return res
```

#### 13. Find Rotation Count
```python
def count_rotations(nums):
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        if nums[mid] > nums[right]:
            left = mid + 1
        else:
            right = mid
    return left
```

#### 14. Find Element in Mountain Array
```python
def find_in_mountain_array(arr, target):
    def find_peak():
        left, right = 0, len(arr) - 1
        while left < right:
            mid = (left + right) // 2
            if arr[mid] < arr[mid + 1]:
                left = mid + 1
            else:
                right = mid
        return left
    def binary_search(left, right, asc=True):
        while left <= right:
            mid = (left + right) // 2
            if arr[mid] == target:
                return mid
            if asc:
                if arr[mid] < target:
                    left = mid + 1
                else:
                    right = mid - 1
            else:
                if arr[mid] > target:
                    left = mid + 1
                else:
                    right = mid - 1
        return -1
    peak = find_peak()
    idx = binary_search(0, peak)
    if idx != -1:
        return idx
    return binary_search(peak + 1, len(arr) - 1, False)
```

#### 15. Kth Largest Element in Array
```python
import heapq
def find_kth_largest(nums, k):
    return heapq.nlargest(k, nums)[-1]
```

#### 16. Top K Frequent Elements
```python
from collections import Counter
import heapq
def top_k_frequent(nums, k):
    count = Counter(nums)
    return [item for item, _ in heapq.nlargest(k, count.items(), key=lambda x: x[1])]
```

#### 17. K Closest Points to Origin
```python
import heapq
def k_closest(points, k):
    return heapq.nsmallest(k, points, key=lambda x: x[0]**2 + x[1]**2)
```

#### 18. Kth Smallest Element in Matrix
```python
import heapq
def kth_smallest(matrix, k):
    flat = [num for row in matrix for num in row]
    return heapq.nsmallest(k, flat)[-1]
```

#### 19. Kth Largest Number in Stream
```python
import heapq
class KthLargest:
    def __init__(self, k, nums):
        self.k = k
        self.heap = nums
        heapq.heapify(self.heap)
        while len(self.heap) > k:
            heapq.heappop(self.heap)
    def add(self, val):
        heapq.heappush(self.heap, val)
        if len(self.heap) > self.k:
            heapq.heappop(self.heap)
        return self.heap[0]
```

#### 20. Kth Largest Value in Tree
```python
def kth_largest_tree(root, k):
    vals = []
    def dfs(node):
        if node:
            vals.append(node.val)
            dfs(node.left)
            dfs(node.right)
    dfs(root)
    vals.sort(reverse=True)
    return vals[k-1]
```

---

## BFS/DFS Solutions

#### 1. Clone Graph
```python
from collections import deque
class Node:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def clone_graph(node):
    if not node:
        return None
    clones = {}
    queue = deque([node])
    clones[node] = Node(node.val)
    while queue:
        curr = queue.popleft()
        for neighbor in curr.neighbors:
            if neighbor not in clones:
                clones[neighbor] = Node(neighbor.val)
                queue.append(neighbor)
            clones[curr].neighbors.append(clones[neighbor])
    return clones[node]
```

#### 2. Number of Islands
```python
def num_islands(grid):
    if not grid:
        return 0
    m, n = len(grid), len(grid[0])
    def dfs(i, j):
        if i < 0 or i >= m or j < 0 or j >= n or grid[i][j] != '1':
            return
        grid[i][j] = '0'
        dfs(i+1, j)
        dfs(i-1, j)
        dfs(i, j+1)
        dfs(i, j-1)
    count = 0
    for i in range(m):
        for j in range(n):
            if grid[i][j] == '1':
                dfs(i, j)
                count += 1
    return count
```

#### 3. Word Ladder
```python
from collections import deque

def ladder_length(beginWord, endWord, wordList):
    wordSet = set(wordList)
    queue = deque([(beginWord, 1)])
    while queue:
        word, steps = queue.popleft()
        if word == endWord:
            return steps
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                next_word = word[:i] + c + word[i+1:]
                if next_word in wordSet:
                    wordSet.remove(next_word)
                    queue.append((next_word, steps + 1))
    return 0
```

#### 4. Course Schedule
```python
from collections import defaultdict, deque

def can_finish(numCourses, prerequisites):
    graph = defaultdict(list)
    indegree = [0] * numCourses
    for dest, src in prerequisites:
        graph[src].append(dest)
        indegree[dest] += 1
    queue = deque([i for i in range(numCourses) if indegree[i] == 0])
    count = 0
    while queue:
        node = queue.popleft()
        count += 1
        for neighbor in graph[node]:
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)
    return count == numCourses
```

#### 5. Pacific Atlantic Water Flow
```python
from collections import deque

def pacific_atlantic(matrix):
    if not matrix or not matrix[0]:
        return []
    m, n = len(matrix), len(matrix[0])
    def bfs(starts):
        visited = set(starts)
        queue = deque(starts)
        while queue:
            i, j = queue.popleft()
            for x, y in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
                if 0 <= x < m and 0 <= y < n and (x, y) not in visited and matrix[x][y] >= matrix[i][j]:
                    visited.add((x, y))
                    queue.append((x, y))
        return visited
    pacific = bfs([(i,0) for i in range(m)] + [(0,j) for j in range(n)])
    atlantic = bfs([(i,n-1) for i in range(m)] + [(m-1,j) for j in range(n)])
    return list(pacific & atlantic)
```

#### 6. Shortest Path in Binary Matrix
```python
from collections import deque



def shortest_path_binary_matrix(grid(grid):
    n = len(grid)
    if grid[0][0] != 0 or grid[n-1][n-1] != 0:
        return -1
    queue = deque([(0, 0, 1)])
    visited = set([(0, 0)])
    directions = [(-1,-1),(-1,0),(-1,1),(0,-1),(0,1),(1,-1),(1,0),(1,1)]
    while queue:
        x, y, dist = queue.popleft()
        if (x, y) == (n-1, n-1):
            return dist
        for dx, dy in directions:
            nx, ny = x + dx, y + dy
            if 0 <= nx < n and 0 <= ny < n and grid[nx][ny] == 0 and (nx, ny) not in visited:
                visited.add((nx, ny))
                queue.append((nx, ny, dist + 1))
    return -1
```

#### 7. Rotting Oranges
```python
from collections import deque

def oranges_rotting(grid):
    m, n = len(grid), len(grid[0])
    queue = deque()
    fresh = 0
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 2:
                queue.append((i, j, 0))
            elif grid[i][j] == 1:
                fresh += 1
    time = 0
    while queue:
        i, j, t = queue.popleft()
        for x, y in [(i+1,j),(i-1,j),(i,j+1),(i,j-1)]:
            if 0 <= x < m and 0 <= y < n and grid[x][y] == 1:
                grid[x][y] = 2
                fresh -= 1
                queue.append((x, y, t+1))
                time = t+1
    return time if fresh == 0 else -1
```

#### 8. Minimum Genetic Mutation
```python
from collections import deque

def min_mutation(start, end, bank):
    bank = set(bank)
    queue = deque([(start, 0)])
    while queue:
        gene, steps = queue.popleft()
        if gene == end:
            return steps
        for i in range(len(gene)):
            for c in 'ACGT':
                mutation = gene[:i] + c + gene[i+1:]
                if mutation in bank:
                    bank.remove(mutation)
                    queue.append((mutation, steps + 1))
    return -1
```

#### 9. Find Eventual Safe States
```python
def eventual_safe_nodes(graph):
    n = len(graph)
    safe = [False] * n
    visited = [0] * n
    def dfs(node):
        if visited[node] == 1:
            return False
        if visited[node] == 2:
            return safe[node]
        visited[node] = 1
        for nei in graph[node]:
            if not dfs(nei):
                return False
        visited[node] = 2
        safe[node] = True
        return True
    return [i for i in range(n) if dfs(i)]
```

#### 10. Keys and Rooms
```python
def can_visit_all_rooms(rooms):
    visited = set()
    def dfs(room):
        visited.add(room)
        for key in rooms[room]:
            if key not in visited:
                dfs(key)
    dfs(0)
    return len(visited) == len(rooms)
```

#### 11. Graph Valid Tree
```python
def valid_tree(n, edges):
    if len(edges) != n - 1:
        return False
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    visited = set()
    def dfs(node, parent):
        visited.add(node)
        for nei in graph[node]:
            if nei == parent:
                continue
            if nei in visited or not dfs(nei, node):
                return False
        return True
    for i in range(n):
        if visited[i] == 0:
            if dfs(i, -1) == False:
                return False
    return True
```

#### 12. Connected Components in Graph
```python
def count_components(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    visited = set()
    def dfs(node):
        visited.add(node)
        for nei in graph[node]:
            if nei not in visited:
                dfs(nei)
    count = 0
    for i in range(n):
        if i not in visited:
            dfs(i)
            count += 1
    return count
```

#### 13. All Paths from Source to Target
```python
def all_paths_source_target(graph):
    res = []
    def backtrack(node, path):
        if node == len(graph) - 1:
            res.append(path[:])
            return
        for nei in graph[node]:
            path.append(nei)
            backtrack(nei, path)
            path.pop()
    backtrack(0, [0])
    return res
```

#### 14. Find Cycle in Graph
```python
def has_cycle(graph):
    n = len(graph)
    visited = [0] * n
    def dfs(node, parent):
        visited[node] = 1
        for nei in graph[node]:
            if visited[nei] == 0:
                if dfs(nei, node):
                    return True
            elif nei != parent:
                return True
        return False
    for i in range(n):
        if visited[i] == 0:
            if dfs(i, -1):
                return True
    return False
```

#### 15. Find Bridges in Graph
```python
def find_bridges(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    ids = [0] * n
    low = [0] * n
    res = []
    time = [0]
    def dfs(at, parent):
        time[0] += 1
        ids[at] = low[at] = time[0]
        for to in graph[at]:
            if to == parent:
                continue
            if ids[to] == 0:
                dfs(to, at)
                low[at] = min(low[at], low[to])
                if ids[at] < low[to]:
                    res.append([at, to])
            else:
                low[at] = min(low[at], ids[to])
    for i in range(n):
        if ids[i] == 0:
            dfs(i, -1)
    return res
```

#### 16. Find Articulation Points
```python
def find_articulation_points(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    ids = [0] * n
    low = [0] * n
    visited = [False] * n
    res = set()
    time = [0]
    def dfs(at, parent):
        visited[at] = True
        time[0] += 1
        ids[at] = low[at] = time[0]
        children = 0
        for to in graph[at]:
            if to == parent:
                continue
            if not visited[to]:
                dfs(to, at)
                low[at] = min(low[at], low[to])
                if parent != -1 and ids[at] <= low[to]:
                    res.add(at)
                children += 1
            else:
                low[at] = min(low[at], ids[to])
        if parent == -1 and children > 1:
            res.add(at)
    for i in range(n):
        if not visited[i]:
            dfs(i, -1)
    return list(res)
```

#### 17. Find Strongly Connected Components
```python
def strongly_connected_components(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
    ids = [0] * n
    low = [0] * n
    on_stack = [False] * n
    stack = []
    sccs = []
    time = [0]
    def dfs(at):
        time[0] += 1
        ids[at] = low[at] = time[0]
        stack.append(at)
        on_stack[at] = True
        for to in graph[at]:
            if ids[to] == 0:
                dfs(to, at)
                low[at] = min(low[at], low[to])
            elif on_stack[to]:
                low[at] = min(low[at], ids[to])
        if ids[at] == low[at]:
            scc = []
            while True:
                node = stack.pop()
                on_stack[node] = False
                scc.append(node)
                if node == at:
                    break
            sccs.append(scc)
    for i in range(n):
        if ids[i] == 0:
            dfs(i)
    return sccs
```

#### 18. Find Topological Order
```python
def topological_sort(n, edges):
    graph = [[] for _ in range(n)]
    for u, v in edges:
        graph[u].append(v)
    visited = [False] * n
    stack = []
    def dfs(node):
        visited[node] = True
        for nei in graph[node]:
            if not visited[nei]:
                dfs(nei)
        stack.append(node)
    for i in range(n):
        if not visited[i]:
            dfs(i)
    return stack[::-1]
```

#### 19. Find Eulerian Path/Circuit
```python
def has_eulerian_path(graph):
    odd = 0
    for node in graph:
        if len(graph[node]) % 2 != 0:
            odd += 1
    return odd == 0 or odd == 2
```

def find_eulerian_path(graph):
    stack = []
    path = []
    def dfs(u):
        while graph[u]:
            v = graph[u].pop()
            dfs(v)
        path.append(u)
    start = next(iter(graph))
    dfs(start)
    return path[::-1]
```

#### 20. Find Hamiltonian Path/Circuit
```python
def has_hamiltonian_path(graph, n):
    def dfs(node, visited):
        if len(visited) == n:
            return True
        for nei in graph[node]:
            if nei not in visited:
                if dfs(nei, visited | {nei}):
                    return True
        return False
    for node in graph:
        if dfs(node, {node}):
            return True
    return False
```

---

## Dynamic Programming Solutions

#### 1. Fibonacci Number
```python
def fib(n):
    if n <= 1:
        return n
    dp = [0, 1]
    for i in range(2, n+1):
        dp.append(dp[-1] + dp[-2])
    return dp[n]
```

#### 2. Climbing Stairs
```python
def climbStairs(n):
    if n <= 2:
        return n
    a, b = 1, 2
    for _ in range(3, n+1):
        a, b = b, a + b
    return b
```

#### 3. Coin Change
```python
def coinChange(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] = min(dp[i], dp[i - coin] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1
```

#### 4. Longest Increasing Subsequence
```python
def lengthOfLIS(nums):
    dp = [1] * len(nums)
    for i in range(len(nums)):
        for j in range(i):
            if nums[i] > nums[j]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp) if nums else 0
```

#### 5. Longest Common Subsequence
```python
def longestCommonSubsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(m):
        for j in range(n):
            if text1[i] == text2[j]:
                dp[i+1][j+1] = dp[i][j] + 1
            else:
                dp[i+1][j+1] = max(dp[i][j+1], dp[i+1][j])
    return dp[m][n]
```

#### 6. Edit Distance
```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(m+1):
        dp[i][0] = i
    for j in range(n+1):
        dp[0][j] = j
    for i in range(1, m+1):
        for j in range(1, n+1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    return dp[m][n]
```

#### 7. House Robber
```python
def rob(nums):
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]
    dp = [0]*len(nums)
    dp[0], dp[1] = nums[0], max(nums[0], nums[1])
    for i in range(2, len(nums)):
        dp[i] = max(dp[i-1], dp[i-2] + nums[i])
    return dp[-1]
```

#### 8. House Robber II
```python
def rob(nums):
    def helper(arr):
        if not arr:
            return 0
        if len(arr) == 1:
            return arr[0]
        dp = [0]*len(arr)
        dp[0], dp[1] = arr[0], max(arr[0], arr[1])
        for i in range(2, len(arr)):
            dp[i] = max(dp[i-1], dp[i-2] + arr[i])
        return dp[-1]
    if len(nums) == 1:
        return nums[0]
    return max(helper(nums[1:]), helper(nums[:-1]))
```

#### 9. Decode Ways
```python
def numDecodings(s):
    if not s:
        return 0
    dp = [0]*(len(s)+1)
    dp[0], dp[1] = 1, 1 if s[0] != '0' else 0
    for i in range(2, len(s)+1):
        if s[i-1] != '0':
            dp[i] += dp[i-1]
        if 10 <= int(s[i-2:i]) <= 26:
            dp[i] += dp[i-2]
    return dp[-1]
```

#### 10. Unique Paths
```python
def uniquePaths(m, n):
    dp = [[1]*n for _ in range(m)]
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i-1][j] + dp[i][j-1]
    return dp[-1][-1]
```

#### 11. Minimum Path Sum
```python
def minPathSum(grid):
    m, n = len(grid), len(grid[0])
    dp = [[0]*n for _ in range(m)]
    dp[0][0] = grid[0][0]
    for i in range(1, m):
        dp[i][0] = dp[i-1][0] + grid[i][0]
    for j in range(1, n):
        dp[0][j] = dp[0][j-1] + grid[0][j]
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = min(dp[i-1][j], dp[i][j-1]) + grid[i][j]
    return dp[-1][-1]
```

#### 12. Partition Equal Subset Sum
```python
def canPartition(nums):
    total = sum(nums)
    if total % 2 != 0:
        return False
    target = total // 2
    dp = [False] * (target + 1)
    dp[0] = True
    for num in nums:
        for i in range(target, num-1, -1):
            dp[i] = dp[i] or dp[i-num]
    return dp[target]
```

#### 13. Target Sum
```python
def findTargetSumWays(nums, S):
    total = sum(nums)
    if (S + total) % 2 != 0 or S > total:
        return 0
    target = (S + total) // 2
    dp = [0] * (target + 1)
    dp[0] = 1
    for num in nums:
        for i in range(target, num-1, -1):
            dp[i] += dp[i-num]
    return dp[target]
```

#### 14. Combination Sum IV
```python
def combinationSum4(nums, target):
    dp = [0] * (target + 1)
    dp[0] = 1
    for i in range(1, target + 1):
        for num in nums:
            if i >= num:
                dp[i] += dp[i - num]
    return dp[target]
```

#### 15. Palindromic Substrings
```python
def countSubstrings(s):
    n = len(s)
    count = 0
    dp = [[False]*n for _ in range(n)]
    for i in range(n-1, -1, -1):
        dp[i][i] = True
        count += 1
        for j in range(i+1, n):
            if s[i] == s[j] and (j-i < 2 or dp[i+1][j-1]):
                dp[i][j] = True
                count += 1
    return count
```

#### 16. Longest Palindromic Subsequence
```python
def longestPalindromeSubseq(s):
    n = len(s)
    dp = [[0]*n for _ in range(n)]
    for i in range(n-1, -1, -1):
        dp[i][i] = 1
        for j in range(i+1, n):
            if s[i] == s[j]:
                dp[i][j] = dp[i+1][j-1] + 2
            else:
                dp[i][j] = max(dp[i+1][j], dp[i][j-1])
    return dp[0][n-1]
```

#### 17. Distinct Subsequences
```python
def numDistinct(s, t):
    m, n = len(s), len(t)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(m+1):
        dp[i][0] = 1
    for i in range(1, m+1):
        for j in range(1, n+1):
            if s[i-1] == t[j-1]:
                dp[i][j] = dp[i-1][j-1] + dp[i-1][j]
            else:
                dp[i][j] = dp[i-1][j]
    return dp[m][n]
```

#### 18. Best Time to Buy and Sell Stock
```python
def maxProfit(prices):
    min_price = float('inf')
    max_profit = 0
    for price in prices:
        min_price = min(min_price, price)
        max_profit = max(max_profit, price - min_price)
    return max_profit
```

#### 19. Maximum Product Subarray
```python
def maxProduct(nums):
    res = max(nums)
    cur_max, cur_min = 1, 1
    for n in nums:
        if n == 0:
            cur_max, cur_min = 1, 1
            continue
        tmp = cur_max * n
        cur_max = max(n, tmp, cur_min * n)
        cur_min = min(n, tmp, cur_min * n)
        res = max(res, cur_max)
    return res
```

#### 20. Word Break
```python
def wordBreak(s, wordDict):
    dp = [False] * (len(s) + 1)
    dp[0] = True
    for i in range(1, len(s) + 1):
        for word in wordDict:
            if i >= len(word) and s[i-len(word):i] == word:
                dp[i] = dp[i] or dp[i-len(word)]
    return dp[-1]
```

---

## Backtracking Solutions

#### 1. Subsets
```python
def subsets(nums):
    res = []
    def backtrack(start, path):
        res.append(path[:])
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i+1, path)
            path.pop()
    backtrack(0, [])
    return res
```

#### 2. Permutations
```python
def permute(nums):
    res = []
    def backtrack(path, used):
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i in range(len(nums)):
            if not used[i]:
                used[i] = True
                path.append(nums[i])
                backtrack(path, used)
                path.pop()
                used[i] = False
    backtrack([], [False]*len(nums))
    return res
```

#### 3. Combination Sum
```python
def combinationSum(candidates, target):
    res = []
    def backtrack(start, path, total):
        if total == target:
            res.append(path[:])
            return
        if total > target:
            return
        for i in range(start, len(candidates)):
            path.append(candidates[i])
            backtrack(i, path, total + candidates[i])
            path.pop()
    backtrack(0, [], 0)
    return res
```

#### 4. Letter Combinations of a Phone Number
```python
def letterCombinations(digits):
    if not digits:
        return []
    mapping = {'2':'abc','3':'def','4':'ghi','5':'jkl','6':'mno','7':'pqrs','8':'tuv','9':'wxyz'}
    res = []
    def backtrack(index, path):
        if index == len(digits):
            res.append(''.join(path))
            return
        for c in mapping[digits[index]]:
            path.append(c)
            backtrack(index+1, path)
            path.pop()
    backtrack(0, [])
    return res
```

#### 5. Word Search
```python
def exist(board, word):
    m, n = len(board), len(board[0])
    def backtrack(i, j, k):
        if k == len(word):
            return True
        if i < 0 or i >= m or j < 0 or j >= n or board[i][j] != word[k]:
            return False
        tmp, board[i][j] = board[i][j], '#'
        found = (backtrack(i+1, j, k+1) or backtrack(i-1, j, k+1) or
                 backtrack(i, j+1, k+1) or backtrack(i, j-1, k+1))
        board[i][j] = tmp
        return found
    for i in range(m):
        for j in range(n):
            if backtrack(i, j, 0):
                return True
    return False
```

#### 6. N-Queens
```python
def solveNQueens(n):
    res = []
    board = [['.']*n for _ in range(n)]
    cols = set()
    diag1 = set()
    diag2 = set()
    def backtrack(row):
        if row == n:
            res.append([''.join(r) for r in board])
            return
        for col in range(n):
            if col in cols or (row+col) in diag1 or (row-col) in diag2:
                continue
            board[row][col] = 'Q'
            cols.add(col)
            diag1.add(row+col)
            diag2.add(row-col)
            backtrack(row+1)
            board[row][col] = '.'
            cols.remove(col)
            diag1.remove(row+col)
            diag2.remove(row-col)
    backtrack(0)
    return res
```

#### 7. Sudoku Solver
```python
def solveSudoku(board):
    def isValid(r, c, ch):
        for i in range(9):
            if board[r][i] == ch or board[i][c] == ch:
                return False
        br, bc = 3*(r//3), 3*(c//3)
        for i in range(br, br+3):
            for j in range(bc, bc+3):
                if board[i][j] == ch:
                    return False
        return True
    def backtrack():
        for i in range(9):
            for j in range(9):
                if board[i][j] == '.':
                    for ch in '123456789':
                        if isValid(i, j, ch):
                            board[i][j] = ch
                            if backtrack():
                                return True
                            board[i][j] = '.'
                    return False
        return True
    backtrack()
```

#### 8. Palindrome Partitioning
```python
def partition(s):
    res = []
    def isPalindrome(sub):
        return sub == sub[::-1]
    def backtrack(start, path):
        if start == len(s):
            res.append(path[:])
            return
        for end in range(start+1, len(s)+1):
            if isPalindrome(s[start:end]):
                path.append(s[start:end])
                backtrack(end, path)
                path.pop()
    backtrack(0, [])
    return res
```

#### 9. Restore IP Addresses
```python
def restoreIpAddresses(s):
    res = []
    def backtrack(start, path):
        if len(path) == 4:
            if start == len(s):
                res.append('.'.join(path))
            return
        for end in range(start+1, min(start+4, len(s)+1)):
            part = s[start:end]
            if int(part) > 255 or (len(part) > 1 and part[0] == '0'):
                continue
            backtrack(end, path + [part])
    backtrack(0, [])
    return res
```

#### 10. Generate Parentheses
```python
def generateParenthesis(n):
    res = []
    def backtrack(path, left, right):
        if len(path) == 2*n:
            res.append(''.join(path))
            return
        if left < n:
            path.append('(')
            backtrack(path, left+1, right)
            path.pop()
        if right < left:
            path.append(')')
            backtrack(path, left, right+1)
            path.pop()
    backtrack([], 0, 0)
    return res
```

#### 11. Combination Sum II
```python
def combinationSum2(candidates, target):
    res = []
    candidates.sort()
    def backtrack(start, path, total):
        if total == target:
            res.append(path[:])
            return
        if total > target:
            return
        for i in range(start, len(candidates)):
            if i > start and candidates[i] == candidates[i-1]:
                continue
            path.append(candidates[i])
            backtrack(i+1, path, total + candidates[i])
            path.pop()
    backtrack(0, [], 0)
    return res
```

#### 12. Combinations
```python
def combine(n, k):
    res = []
    def backtrack(start, path):
        if len(path) == k:
            res.append(path[:])
            return
        for i in range(start, n+1):
            path.append(i)
            backtrack(i+1, path)
            path.pop()
    backtrack(1, [])
    return res
```

#### 13. Permutations II
```python
def permuteUnique(nums):
    res = []
    nums.sort()
    used = [False]*len(nums)
    def backtrack(path):
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i in range(len(nums)):
            if used[i] or (i > 0 and nums[i] == nums[i-1] and not used[i-1]):
                continue
            used[i] = True
            path.append(nums[i])
            backtrack(path)
            path.pop()
            used[i] = False
    backtrack([])
    return res
```

#### 14. Word Break II
```python
def wordBreak(s, wordDict):
    res = []
    def backtrack(start, path):
        if start == len(s):
            res.append(' '.join(path))
            return
        for end in range(start+1, len(s)+1):
            if s[start:end] in wordDict:
                path.append(s[start:end])
                backtrack(end, path)
                path.pop()
    backtrack(0, [])
    return res
```

#### 15. Expression Add Operators
```python
def addOperators(num, target):
    res = []
    def backtrack(index, path, value, prev):
        if index == len(num):
            if value == target:
                res.append(path)
            return
        for i in range(index+1, len(num)+1):
            temp = num[index:i]
            if len(temp) > 1 and temp[0] == '0':
                continue
            n = int(temp)
            if index == 0:
                backtrack(i, temp, n, n)
            else:
                backtrack(i, path + '+' + temp, value + n, n)
                backtrack(i, path + '-' + temp, value - n, -n)
                backtrack(i, path + '*' + temp, value - prev + prev * n, prev * n)
    backtrack(0, '', 0, 0)
    return res
```

#### 16. All Paths from Source to Target
```python
def allPathsSourceTarget(graph):
    res = []
    def backtrack(node, path):
        if node == len(graph) - 1:
            res.append(path[:])
            return
        for nei in graph[node]:
            path.append(nei)
            backtrack(nei, path)
            path.pop()
    backtrack(0, [0])
    return res
```

#### 17. Beautiful Arrangement
```python
def countArrangement(n):
    res = 0
    def backtrack(i, used):
        nonlocal res
        if i > n:
            res += 1
            return
        for j in range(1, n+1):
            if not used[j] and (i % j == 0 or j % i == 0):
                used[j] = True
                backtrack(i+1, used)
                used[j] = False
    backtrack(1, [False]*(n+1))
    return res
```

#### 18. Increasing Subsequences
```python
def findSubsequences(nums):
    res = set()
    def backtrack(start, path):
        if len(path) >= 2:
            res.add(tuple(path))
        for i in range(start, len(nums)):
            if not path or nums[i] >= path[-1]:
                backtrack(i+1, path + [nums[i]])
    backtrack(0, [])
    return [list(x) for x in res]
```

#### 19. Factor Combinations
```python
def getFactors(n):
    res = []
    def backtrack(start, path, product):
        if product == n and len(path) > 1:
            res.append(path[:])
            return
        for i in range(start, n):
            if product * i > n:
                break
            if n % i == 0:
                path.append(i)
                backtrack(i, path, product * i)
                path.pop()
    backtrack(2, [], 1)
    return res
```

#### 20. Partition to K Equal Sum Subsets
```python
def canPartitionKSubsets(nums, k):
    target, rem = divmod(sum(nums), k)
    if rem or max(nums) > target:
        return False
    nums.sort(reverse=True)
    buckets = [0] * k
    def backtrack(index):
        if index == len(nums):
            return True
        for i in range(k):
            if buckets[i] + nums[index] > target:
                continue
            buckets[i] += nums[index]
            if backtrack(index+1):
                return True
            buckets[i] -= nums[index]
            if buckets[i] == 0:
                break
        return False
    return backtrack(0)
```

