# 🚀 Complete Interview Prep Guide: DSA + System Design
> 30-Day Structured Plan · 500+ Questions · Solutions & Approach for Every Question

---

# PART 1: DATA STRUCTURES & ALGORITHMS

---

## 📦 Section 1: Arrays

> **Core Idea:** Arrays are the foundation. Master index manipulation, in-place operations, prefix sums, and frequency counting before moving on.

---

### Q1. Two Sum
**Difficulty:** Easy

**Approach:**
Use a hash map to store each number's index as you iterate. For each element `x`, check if `target - x` already exists in the map. This avoids the O(n²) brute force.

**Solution:**
```python
def twoSum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        diff = target - n
        if diff in seen:
            return [seen[diff], i]
        seen[n] = i
```
**Time:** O(n) | **Space:** O(n)

---

### Q2. Best Time to Buy and Sell Stock
**Difficulty:** Easy

**Approach:**
Track the minimum price seen so far. At every step, compute profit = current - min. Update the running maximum profit.

**Solution:**
```python
def maxProfit(prices):
    min_price, max_profit = float('inf'), 0
    for p in prices:
        min_price = min(min_price, p)
        max_profit = max(max_profit, p - min_price)
    return max_profit
```
**Time:** O(n) | **Space:** O(1)

---

### Q3. Contains Duplicate
**Difficulty:** Easy

**Approach:**
Insert elements into a set. If an element already exists in the set, a duplicate is found.

**Solution:**
```python
def containsDuplicate(nums):
    return len(nums) != len(set(nums))
```
**Time:** O(n) | **Space:** O(n)

---

### Q4. Product of Array Except Self
**Difficulty:** Medium

**Approach:**
Use two passes. Left pass builds prefix products. Right pass multiplies suffix products in-place. No division needed.

**Solution:**
```python
def productExceptSelf(nums):
    n = len(nums)
    res = [1] * n
    prefix = 1
    for i in range(n):
        res[i] = prefix
        prefix *= nums[i]
    suffix = 1
    for i in range(n - 1, -1, -1):
        res[i] *= suffix
        suffix *= nums[i]
    return res
```
**Time:** O(n) | **Space:** O(1) output excluded

---

### Q5. Maximum Subarray (Kadane's Algorithm)
**Difficulty:** Medium

**Approach:**
At each index, decide: extend the current subarray or start a new one from the current element. Track global max.

**Solution:**
```python
def maxSubArray(nums):
    max_sum = cur = nums[0]
    for n in nums[1:]:
        cur = max(n, cur + n)
        max_sum = max(max_sum, cur)
    return max_sum
```
**Time:** O(n) | **Space:** O(1)

---

### Q6. Maximum Product Subarray
**Difficulty:** Medium

**Approach:**
Track both max and min product ending at current index (negative × negative = positive). Update global max.

**Solution:**
```python
def maxProduct(nums):
    res = max(nums)
    cur_min = cur_max = 1
    for n in nums:
        if n == 0:
            cur_min = cur_max = 1
            continue
        tmp = cur_max * n
        cur_max = max(n, cur_max * n, cur_min * n)
        cur_min = min(n, tmp, cur_min * n)
        res = max(res, cur_max)
    return res
```
**Time:** O(n) | **Space:** O(1)

---

### Q7. Find Minimum in Rotated Sorted Array
**Difficulty:** Medium

**Approach:**
Binary search. Compare mid with right boundary. If nums[mid] > nums[right], minimum is in right half; else left half (including mid).

**Solution:**
```python
def findMin(nums):
    l, r = 0, len(nums) - 1
    while l < r:
        m = (l + r) // 2
        if nums[m] > nums[r]:
            l = m + 1
        else:
            r = m
    return nums[l]
```
**Time:** O(log n) | **Space:** O(1)

---

### Q8. Search in Rotated Sorted Array
**Difficulty:** Medium

**Approach:**
Binary search with a twist. Identify which half is sorted, then check if target lies within that half to decide search direction.

**Solution:**
```python
def search(nums, target):
    l, r = 0, len(nums) - 1
    while l <= r:
        m = (l + r) // 2
        if nums[m] == target:
            return m
        if nums[l] <= nums[m]:
            if nums[l] <= target < nums[m]:
                r = m - 1
            else:
                l = m + 1
        else:
            if nums[m] < target <= nums[r]:
                l = m + 1
            else:
                r = m - 1
    return -1
```
**Time:** O(log n) | **Space:** O(1)

---

### Q9. 3Sum
**Difficulty:** Medium

**Approach:**
Sort array. Fix one element, use two pointers for the other two. Skip duplicates carefully to avoid repeating triplets.

**Solution:**
```python
def threeSum(nums):
    nums.sort()
    res = []
    for i, a in enumerate(nums):
        if i > 0 and a == nums[i - 1]:
            continue
        l, r = i + 1, len(nums) - 1
        while l < r:
            s = a + nums[l] + nums[r]
            if s < 0: l += 1
            elif s > 0: r -= 1
            else:
                res.append([a, nums[l], nums[r]])
                l += 1
                while l < r and nums[l] == nums[l - 1]:
                    l += 1
    return res
```
**Time:** O(n²) | **Space:** O(1)

---

### Q10. Container With Most Water
**Difficulty:** Medium

**Approach:**
Two pointers at both ends. Area = min(height[l], height[r]) × (r - l). Move the pointer with the smaller height inward.

**Solution:**
```python
def maxArea(height):
    l, r, res = 0, len(height) - 1, 0
    while l < r:
        res = max(res, min(height[l], height[r]) * (r - l))
        if height[l] < height[r]:
            l += 1
        else:
            r -= 1
    return res
```
**Time:** O(n) | **Space:** O(1)

---

### Q11. Trapping Rain Water
**Difficulty:** Hard

**Approach:**
Two pointers. Track maxLeft and maxRight. Water at a position = min(maxLeft, maxRight) - height[pos]. Process from the side with the smaller max.

**Solution:**
```python
def trap(height):
    l, r = 0, len(height) - 1
    max_l, max_r, res = height[l], height[r], 0
    while l < r:
        if max_l <= max_r:
            l += 1
            max_l = max(max_l, height[l])
            res += max_l - height[l]
        else:
            r -= 1
            max_r = max(max_r, height[r])
            res += max_r - height[r]
    return res
```
**Time:** O(n) | **Space:** O(1)

---

### Q12. Rotate Array
**Difficulty:** Medium

**Approach:**
Reverse entire array → reverse first k elements → reverse remaining. This achieves rotation in-place.

**Solution:**
```python
def rotate(nums, k):
    k %= len(nums)
    nums.reverse()
    nums[:k] = reversed(nums[:k])
    nums[k:] = reversed(nums[k:])
```
**Time:** O(n) | **Space:** O(1)

---

### Q13. Subarray Sum Equals K
**Difficulty:** Medium

**Approach:**
Prefix sum + hash map. Store count of each prefix sum seen. At each index, check how many times (prefix_sum - k) has occurred.

**Solution:**
```python
def subarraySum(nums, k):
    count = 0
    prefix = 0
    freq = {0: 1}
    for n in nums:
        prefix += n
        count += freq.get(prefix - k, 0)
        freq[prefix] = freq.get(prefix, 0) + 1
    return count
```
**Time:** O(n) | **Space:** O(n)

---

### Q14. Majority Element
**Difficulty:** Easy

**Approach:**
Boyer-Moore Voting. Maintain a candidate and count. When count hits 0, change candidate. The surviving candidate is the majority element.

**Solution:**
```python
def majorityElement(nums):
    candidate, count = nums[0], 1
    for n in nums[1:]:
        if count == 0:
            candidate = n
        count += 1 if n == candidate else -1
    return candidate
```
**Time:** O(n) | **Space:** O(1)

---

### Q15. Spiral Matrix
**Difficulty:** Medium

**Approach:**
Maintain four boundaries (top, bottom, left, right). Traverse in order: right → down → left → up, shrinking boundaries after each direction.

**Solution:**
```python
def spiralOrder(matrix):
    res = []
    top, bottom, left, right = 0, len(matrix)-1, 0, len(matrix[0])-1
    while top <= bottom and left <= right:
        for c in range(left, right + 1): res.append(matrix[top][c])
        top += 1
        for r in range(top, bottom + 1): res.append(matrix[r][right])
        right -= 1
        if top <= bottom:
            for c in range(right, left - 1, -1): res.append(matrix[bottom][c])
            bottom -= 1
        if left <= right:
            for r in range(bottom, top - 1, -1): res.append(matrix[r][left])
            left += 1
    return res
```
**Time:** O(m×n) | **Space:** O(1)

---

### Q16. Merge Intervals
**Difficulty:** Medium

**Approach:**
Sort intervals by start time. Merge current interval with the last one in the result if they overlap (current start ≤ last end).

**Solution:**
```python
def merge(intervals):
    intervals.sort()
    res = [intervals[0]]
    for s, e in intervals[1:]:
        if s <= res[-1][1]:
            res[-1][1] = max(res[-1][1], e)
        else:
            res.append([s, e])
    return res
```
**Time:** O(n log n) | **Space:** O(n)

---

### Q17. Next Permutation
**Difficulty:** Medium

**Approach:**
Find rightmost ascending pair (i, i+1) where nums[i] < nums[i+1]. Swap nums[i] with next larger element from right. Reverse the suffix after i.

**Solution:**
```python
def nextPermutation(nums):
    n = len(nums)
    i = n - 2
    while i >= 0 and nums[i] >= nums[i + 1]:
        i -= 1
    if i >= 0:
        j = n - 1
        while nums[j] <= nums[i]:
            j -= 1
        nums[i], nums[j] = nums[j], nums[i]
    nums[i + 1:] = reversed(nums[i + 1:])
```
**Time:** O(n) | **Space:** O(1)

---

### Q18. Find All Duplicates in Array
**Difficulty:** Medium

**Approach:**
Use array indices as a hash map. For each value v, negate nums[v-1]. If it's already negative, v is a duplicate.

**Solution:**
```python
def findDuplicates(nums):
    res = []
    for n in nums:
        idx = abs(n) - 1
        if nums[idx] < 0:
            res.append(abs(n))
        else:
            nums[idx] *= -1
    return res
```
**Time:** O(n) | **Space:** O(1)

---

### Q19. Sliding Window Maximum
**Difficulty:** Hard

**Approach:**
Use a monotonic deque storing indices. Remove elements outside window. Remove smaller elements from back (they can never be max). Front always holds current window max.

**Solution:**
```python
from collections import deque
def maxSlidingWindow(nums, k):
    dq = deque()
    res = []
    for i, n in enumerate(nums):
        while dq and dq[0] < i - k + 1:
            dq.popleft()
        while dq and nums[dq[-1]] < n:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            res.append(nums[dq[0]])
    return res
```
**Time:** O(n) | **Space:** O(k)

---

### Q20. Count of Smaller Numbers After Self
**Difficulty:** Hard

**Approach:**
Modified merge sort. During merge, count how many elements from right half are placed before elements from left half (inversions).

**Solution:**
```python
def countSmaller(nums):
    result = [0] * len(nums)
    indexed = list(enumerate(nums))
    
    def merge_sort(arr):
        if len(arr) <= 1:
            return arr
        mid = len(arr) // 2
        left = merge_sort(arr[:mid])
        right = merge_sort(arr[mid:])
        merged, r = [], 0
        for i, (orig_i, val) in enumerate(left):
            while r < len(right) and right[r][1] < val:
                merged.append(right[r])
                r += 1
            result[orig_i] += r
            merged.append((orig_i, val))
        return merged + right[r:]
    
    merge_sort(indexed)
    return result
```
**Time:** O(n log n) | **Space:** O(n)

---

## 🔗 Section 2: Linked Lists

> **Core Idea:** Master pointer manipulation. Always draw diagrams. Be careful with null pointers. The "dummy node" pattern solves many edge cases.

---

### Q21. Reverse a Linked List
**Difficulty:** Easy

**Approach:**
Iterative: maintain `prev = None` and `curr = head`. At each step, save `next`, point `curr.next = prev`, advance both pointers.

**Solution:**
```python
def reverseList(head):
    prev = None
    while head:
        nxt = head.next
        head.next = prev
        prev = head
        head = nxt
    return prev
```
**Time:** O(n) | **Space:** O(1)

---

### Q22. Merge Two Sorted Lists
**Difficulty:** Easy

**Approach:**
Use a dummy head node. Compare the two list heads, attach the smaller one, advance that pointer. Attach the remaining non-null list.

**Solution:**
```python
def mergeTwoLists(l1, l2):
    dummy = curr = ListNode()
    while l1 and l2:
        if l1.val <= l2.val:
            curr.next, l1 = l1, l1.next
        else:
            curr.next, l2 = l2, l2.next
        curr = curr.next
    curr.next = l1 or l2
    return dummy.next
```
**Time:** O(m+n) | **Space:** O(1)

---

### Q23. Linked List Cycle Detection
**Difficulty:** Easy

**Approach:**
Floyd's Tortoise and Hare. Slow moves 1 step, fast moves 2. If they meet, cycle exists. To find cycle start: reset one pointer to head, advance both 1 step at a time.

**Solution:**
```python
def hasCycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False
```
**Time:** O(n) | **Space:** O(1)

---

### Q24. Find Start of Cycle
**Difficulty:** Medium

**Approach:**
After detecting meeting point in cycle, reset one pointer to head. Move both one step at a time. They meet at cycle start (mathematical proof).

**Solution:**
```python
def detectCycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            slow = head
            while slow is not fast:
                slow = slow.next
                fast = fast.next
            return slow
    return None
```
**Time:** O(n) | **Space:** O(1)

---

### Q25. Remove Nth Node from End
**Difficulty:** Medium

**Approach:**
Two pointers with a gap of n. Advance fast pointer n steps first. Then move both until fast reaches end. Slow points to node before the one to remove.

**Solution:**
```python
def removeNthFromEnd(head, n):
    dummy = ListNode(0, head)
    slow, fast = dummy, head
    for _ in range(n):
        fast = fast.next
    while fast:
        slow = slow.next
        fast = fast.next
    slow.next = slow.next.next
    return dummy.next
```
**Time:** O(n) | **Space:** O(1)

---

### Q26. Merge K Sorted Lists
**Difficulty:** Hard

**Approach:**
Use a min-heap. Push the head of each list. Pop minimum, add to result, push popped node's next into heap.

**Solution:**
```python
import heapq
def mergeKLists(lists):
    heap = []
    for i, node in enumerate(lists):
        if node:
            heapq.heappush(heap, (node.val, i, node))
    dummy = curr = ListNode()
    while heap:
        val, i, node = heapq.heappop(heap)
        curr.next = node
        curr = curr.next
        if node.next:
            heapq.heappush(heap, (node.next.val, i, node.next))
    return dummy.next
```
**Time:** O(n log k) | **Space:** O(k)

---

### Q27. Reorder List
**Difficulty:** Medium

**Approach:**
1. Find middle (slow/fast pointers). 2. Reverse second half. 3. Merge two halves alternately.

**Solution:**
```python
def reorderList(head):
    slow, fast = head, head.next
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    second = slow.next
    slow.next = None
    prev = None
    while second:
        nxt = second.next
        second.next = prev
        prev = second
        second = nxt
    first, second = head, prev
    while second:
        tmp1, tmp2 = first.next, second.next
        first.next = second
        second.next = tmp1
        first, second = tmp1, tmp2
```
**Time:** O(n) | **Space:** O(1)

---

### Q28. Add Two Numbers (as linked lists)
**Difficulty:** Medium

**Approach:**
Simulate addition digit by digit. Maintain a carry. Create new nodes for each sum digit. Handle remaining carry at the end.

**Solution:**
```python
def addTwoNumbers(l1, l2):
    dummy = curr = ListNode()
    carry = 0
    while l1 or l2 or carry:
        v1 = l1.val if l1 else 0
        v2 = l2.val if l2 else 0
        total = v1 + v2 + carry
        carry, val = divmod(total, 10)
        curr.next = ListNode(val)
        curr = curr.next
        if l1: l1 = l1.next
        if l2: l2 = l2.next
    return dummy.next
```
**Time:** O(max(m,n)) | **Space:** O(max(m,n))

---

### Q29. Copy List with Random Pointer
**Difficulty:** Medium

**Approach:**
Two passes with a hash map. First pass: create clones. Second pass: set next and random pointers using the map.

**Solution:**
```python
def copyRandomList(head):
    old_to_new = {None: None}
    curr = head
    while curr:
        old_to_new[curr] = Node(curr.val)
        curr = curr.next
    curr = head
    while curr:
        old_to_new[curr].next = old_to_new[curr.next]
        old_to_new[curr].random = old_to_new[curr.random]
        curr = curr.next
    return old_to_new[head]
```
**Time:** O(n) | **Space:** O(n)

---

### Q30. Reverse Linked List II (portion)
**Difficulty:** Medium

**Approach:**
Find the node just before position `left`. Reverse nodes from `left` to `right` using a running reversal. Reconnect the reversed portion.

**Solution:**
```python
def reverseBetween(head, left, right):
    dummy = ListNode(0, head)
    prev = dummy
    for _ in range(left - 1):
        prev = prev.next
    curr = prev.next
    for _ in range(right - left):
        nxt = curr.next
        curr.next = nxt.next
        nxt.next = prev.next
        prev.next = nxt
    return dummy.next
```
**Time:** O(n) | **Space:** O(1)

---

### Q31. LRU Cache
**Difficulty:** Medium

**Approach:**
Combine a hash map with a doubly linked list. Map stores key → node. List maintains access order. On get/put, move node to front (most recently used). Evict from back when over capacity.

**Solution:**
```python
class LRUCache:
    class Node:
        def __init__(self, k=0, v=0):
            self.key, self.val = k, v
            self.prev = self.next = None

    def __init__(self, capacity):
        self.cap = capacity
        self.cache = {}
        self.head = self.Node()  # dummy left
        self.tail = self.Node()  # dummy right
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _insert(self, node):  # insert at front
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        if key in self.cache:
            self._remove(self.cache[key])
            self._insert(self.cache[key])
            return self.cache[key].val
        return -1

    def put(self, key, value):
        if key in self.cache:
            self._remove(self.cache[key])
        self.cache[key] = self.Node(key, value)
        self._insert(self.cache[key])
        if len(self.cache) > self.cap:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]
```
**Time:** O(1) all ops | **Space:** O(capacity)

---

## 🥞 Section 3: Stack & Queue

> **Core Idea:** Stack = LIFO, Queue = FIFO. Monotonic stacks are powerful for "next greater/smaller" problems. Deques give O(1) on both ends.

---

### Q32. Valid Parentheses
**Difficulty:** Easy

**Approach:**
Push opening brackets onto stack. For each closing bracket, check if top of stack is the matching opener. Stack must be empty at end.

**Solution:**
```python
def isValid(s):
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}
    for c in s:
        if c in pairs:
            if not stack or stack[-1] != pairs[c]:
                return False
            stack.pop()
        else:
            stack.append(c)
    return not stack
```
**Time:** O(n) | **Space:** O(n)

---

### Q33. Min Stack
**Difficulty:** Medium

**Approach:**
Maintain a parallel min-stack alongside the main stack. Each push also pushes the current minimum onto the min-stack.

**Solution:**
```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)
        min_val = min(val, self.min_stack[-1] if self.min_stack else val)
        self.min_stack.append(min_val)

    def pop(self):
        self.stack.pop()
        self.min_stack.pop()

    def top(self):
        return self.stack[-1]

    def getMin(self):
        return self.min_stack[-1]
```
**Time:** O(1) all ops | **Space:** O(n)

---

### Q34. Daily Temperatures
**Difficulty:** Medium

**Approach:**
Monotonic decreasing stack storing indices. When a warmer day is found, pop indices from the stack and compute the day difference.

**Solution:**
```python
def dailyTemperatures(temps):
    res = [0] * len(temps)
    stack = []
    for i, t in enumerate(temps):
        while stack and t > temps[stack[-1]]:
            j = stack.pop()
            res[j] = i - j
        stack.append(i)
    return res
```
**Time:** O(n) | **Space:** O(n)

---

### Q35. Largest Rectangle in Histogram
**Difficulty:** Hard

**Approach:**
Monotonic increasing stack. For each bar, pop when a shorter bar is encountered. Width = distance from current index to the index after the new stack top. Area = height × width.

**Solution:**
```python
def largestRectangleArea(heights):
    stack = []
    max_area = 0
    for i, h in enumerate(heights + [0]):
        start = i
        while stack and stack[-1][1] > h:
            idx, ht = stack.pop()
            max_area = max(max_area, ht * (i - idx))
            start = idx
        stack.append((start, h))
    return max_area
```
**Time:** O(n) | **Space:** O(n)

---

### Q36. Implement Queue Using Stacks
**Difficulty:** Easy

**Approach:**
Use two stacks. Push to stack1. For pop/peek, if stack2 is empty, transfer all from stack1. Stack2 holds elements in FIFO order.

**Solution:**
```python
class MyQueue:
    def __init__(self):
        self.s1 = []  # push stack
        self.s2 = []  # pop stack

    def push(self, x):
        self.s1.append(x)

    def _transfer(self):
        if not self.s2:
            while self.s1:
                self.s2.append(self.s1.pop())

    def pop(self):
        self._transfer()
        return self.s2.pop()

    def peek(self):
        self._transfer()
        return self.s2[-1]

    def empty(self):
        return not self.s1 and not self.s2
```
**Time:** Amortized O(1) | **Space:** O(n)

---

### Q37. Evaluate Reverse Polish Notation
**Difficulty:** Medium

**Approach:**
Use a stack. For numbers, push. For operators, pop two operands, apply operator, push result.

**Solution:**
```python
def evalRPN(tokens):
    stack = []
    ops = {'+', '-', '*', '/'}
    for t in tokens:
        if t in ops:
            b, a = stack.pop(), stack.pop()
            if t == '+': stack.append(a + b)
            elif t == '-': stack.append(a - b)
            elif t == '*': stack.append(a * b)
            else: stack.append(int(a / b))
        else:
            stack.append(int(t))
    return stack[0]
```
**Time:** O(n) | **Space:** O(n)

---

### Q38. Next Greater Element
**Difficulty:** Medium

**Approach:**
Monotonic decreasing stack. Process each element; pop from stack while current > stack top and map those popped elements to current as their next greater.

**Solution:**
```python
def nextGreaterElement(nums1, nums2):
    next_greater = {}
    stack = []
    for n in nums2:
        while stack and n > stack[-1]:
            next_greater[stack.pop()] = n
        stack.append(n)
    return [next_greater.get(n, -1) for n in nums1]
```
**Time:** O(m+n) | **Space:** O(n)

---

### Q39. Sliding Window Maximum (Deque)
**Difficulty:** Hard  
*(See Q19 in Arrays section — solved with monotonic deque)*

---

### Q40. Decode String
**Difficulty:** Medium

**Approach:**
Use a stack. Push current string and current count when `[` is encountered. On `]`, pop count and previous string, repeat current string count times and append.

**Solution:**
```python
def decodeString(s):
    stack = []
    cur_str = ""
    cur_num = 0
    for c in s:
        if c.isdigit():
            cur_num = cur_num * 10 + int(c)
        elif c == '[':
            stack.append((cur_str, cur_num))
            cur_str, cur_num = "", 0
        elif c == ']':
            prev_str, num = stack.pop()
            cur_str = prev_str + cur_str * num
        else:
            cur_str += c
    return cur_str
```
**Time:** O(n × max_k) | **Space:** O(n)

---

## 🌳 Section 4: Trees

> **Core Idea:** Most tree problems are solved with DFS (recursive) or BFS (level-order). Know pre/in/post-order traversals by heart. Think recursively: solve for root, left subtree, right subtree.

---

### Q41. Invert Binary Tree
**Difficulty:** Easy

**Approach:**
Recursively swap left and right children at every node.

**Solution:**
```python
def invertTree(root):
    if not root:
        return None
    root.left, root.right = invertTree(root.right), invertTree(root.left)
    return root
```
**Time:** O(n) | **Space:** O(h)

---

### Q42. Maximum Depth of Binary Tree
**Difficulty:** Easy

**Approach:**
DFS. Depth = 1 + max(left depth, right depth). Base case: None node has depth 0.

**Solution:**
```python
def maxDepth(root):
    if not root:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))
```
**Time:** O(n) | **Space:** O(h)

---

### Q43. Same Tree
**Difficulty:** Easy

**Approach:**
Recursively check if root values match AND left subtrees match AND right subtrees match.

**Solution:**
```python
def isSameTree(p, q):
    if not p and not q:
        return True
    if not p or not q or p.val != q.val:
        return False
    return isSameTree(p.left, q.left) and isSameTree(p.right, q.right)
```
**Time:** O(n) | **Space:** O(h)

---

### Q44. Subtree of Another Tree
**Difficulty:** Easy

**Approach:**
For every node in the main tree, check if the subtree rooted there is identical to the given subtree (use isSameTree).

**Solution:**
```python
def isSubtree(root, subRoot):
    if not root:
        return False
    if isSameTree(root, subRoot):
        return True
    return isSubtree(root.left, subRoot) or isSubtree(root.right, subRoot)
```
**Time:** O(m×n) | **Space:** O(h)

---

### Q45. Lowest Common Ancestor (BST)
**Difficulty:** Medium

**Approach:**
Exploit BST property. If both p and q are less than root, go left. If both greater, go right. Otherwise, root is the LCA.

**Solution:**
```python
def lowestCommonAncestor(root, p, q):
    while root:
        if p.val < root.val and q.val < root.val:
            root = root.left
        elif p.val > root.val and q.val > root.val:
            root = root.right
        else:
            return root
```
**Time:** O(h) | **Space:** O(1)

---

### Q46. Binary Tree Level Order Traversal
**Difficulty:** Medium

**Approach:**
BFS with a queue. Process all nodes at each level before moving to the next. Track level boundaries using queue size.

**Solution:**
```python
from collections import deque
def levelOrder(root):
    if not root:
        return []
    res = []
    q = deque([root])
    while q:
        level = []
        for _ in range(len(q)):
            node = q.popleft()
            level.append(node.val)
            if node.left: q.append(node.left)
            if node.right: q.append(node.right)
        res.append(level)
    return res
```
**Time:** O(n) | **Space:** O(n)

---

### Q47. Binary Tree Right Side View
**Difficulty:** Medium

**Approach:**
BFS. At each level, the last node processed is the rightmost visible node. Add it to result.

**Solution:**
```python
def rightSideView(root):
    if not root:
        return []
    res = []
    q = deque([root])
    while q:
        for i in range(len(q)):
            node = q.popleft()
            if i == len(q):  # last in level
                res.append(node.val)
            if node.left: q.append(node.left)
            if node.right: q.append(node.right)
        res.append(node.val)  # node is last processed at this level
    return res
```
**Time:** O(n) | **Space:** O(n)

---

### Q48. Count Good Nodes in Binary Tree
**Difficulty:** Medium

**Approach:**
DFS passing max value on path from root. A node is "good" if its value ≥ max value seen so far on path.

**Solution:**
```python
def goodNodes(root):
    def dfs(node, max_so_far):
        if not node:
            return 0
        good = 1 if node.val >= max_so_far else 0
        max_so_far = max(max_so_far, node.val)
        return good + dfs(node.left, max_so_far) + dfs(node.right, max_so_far)
    return dfs(root, root.val)
```
**Time:** O(n) | **Space:** O(h)

---

### Q49. Validate Binary Search Tree
**Difficulty:** Medium

**Approach:**
DFS with valid range [min, max] at each node. Left child must be < current; right child must be > current. Tighten bounds as you descend.

**Solution:**
```python
def isValidBST(root, lo=float('-inf'), hi=float('inf')):
    if not root:
        return True
    if not (lo < root.val < hi):
        return False
    return isValidBST(root.left, lo, root.val) and \
           isValidBST(root.right, root.val, hi)
```
**Time:** O(n) | **Space:** O(h)

---

### Q50. Kth Smallest Element in BST
**Difficulty:** Medium

**Approach:**
In-order traversal of BST yields sorted order. Count nodes during traversal. Return when count reaches k.

**Solution:**
```python
def kthSmallest(root, k):
    stack = []
    curr = root
    count = 0
    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        count += 1
        if count == k:
            return curr.val
        curr = curr.right
```
**Time:** O(H+k) | **Space:** O(H)

---

### Q51. Binary Tree Maximum Path Sum
**Difficulty:** Hard

**Approach:**
DFS returning maximum gain from a node downward. At each node, candidate path = left_gain + right_gain + node.val. Update global max.

**Solution:**
```python
def maxPathSum(root):
    res = [root.val]
    def dfs(node):
        if not node:
            return 0
        left = max(dfs(node.left), 0)
        right = max(dfs(node.right), 0)
        res[0] = max(res[0], node.val + left + right)
        return node.val + max(left, right)
    dfs(root)
    return res[0]
```
**Time:** O(n) | **Space:** O(h)

---

### Q52. Serialize and Deserialize Binary Tree
**Difficulty:** Hard

**Approach:**
Preorder DFS serialization with null markers. Deserialize by consuming values from the serialized list in the same preorder fashion.

**Solution:**
```python
def serialize(root):
    res = []
    def dfs(node):
        if not node:
            res.append('N')
            return
        res.append(str(node.val))
        dfs(node.left)
        dfs(node.right)
    dfs(root)
    return ','.join(res)

def deserialize(data):
    vals = iter(data.split(','))
    def dfs():
        v = next(vals)
        if v == 'N':
            return None
        node = TreeNode(int(v))
        node.left = dfs()
        node.right = dfs()
        return node
    return dfs()
```
**Time:** O(n) | **Space:** O(n)

---

## 🔵 Section 5: Graphs

> **Core Idea:** Know BFS (shortest path in unweighted), DFS (connectivity, cycles), Union-Find (connected components), and Dijkstra (weighted shortest path). Graph problems often disguise themselves as matrix traversals.

---

### Q53. Number of Islands
**Difficulty:** Medium

**Approach:**
DFS from each unvisited land cell ('1'). Mark visited cells as '0'. Each DFS call counts as one island.

**Solution:**
```python
def numIslands(grid):
    def dfs(r, c):
        if r < 0 or c < 0 or r >= len(grid) or c >= len(grid[0]) or grid[r][c] != '1':
            return
        grid[r][c] = '0'
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            dfs(r+dr, c+dc)
    count = 0
    for r in range(len(grid)):
        for c in range(len(grid[0])):
            if grid[r][c] == '1':
                dfs(r, c)
                count += 1
    return count
```
**Time:** O(m×n) | **Space:** O(m×n)

---

### Q54. Clone Graph
**Difficulty:** Medium

**Approach:**
DFS with a hash map mapping original nodes to clones. For each neighbor, recursively clone. Return from map if already cloned.

**Solution:**
```python
def cloneGraph(node):
    if not node:
        return None
    clones = {}
    def dfs(n):
        if n in clones:
            return clones[n]
        clone = Node(n.val)
        clones[n] = clone
        for nb in n.neighbors:
            clone.neighbors.append(dfs(nb))
        return clone
    return dfs(node)
```
**Time:** O(V+E) | **Space:** O(V)

---

### Q55. Pacific Atlantic Water Flow
**Difficulty:** Medium

**Approach:**
Reverse BFS/DFS from ocean boundaries inward. Find cells reachable from both oceans. Their intersection is the answer.

**Solution:**
```python
def pacificAtlantic(heights):
    rows, cols = len(heights), len(heights[0])
    def bfs(starts):
        visited = set(starts)
        q = deque(starts)
        while q:
            r, c = q.popleft()
            for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
                nr, nc = r+dr, c+dc
                if 0<=nr<rows and 0<=nc<cols and (nr,nc) not in visited \
                   and heights[nr][nc] >= heights[r][c]:
                    visited.add((nr,nc))
                    q.append((nr,nc))
        return visited
    pacific = bfs([(r,0) for r in range(rows)] + [(0,c) for c in range(cols)])
    atlantic = bfs([(r,cols-1) for r in range(rows)] + [(rows-1,c) for c in range(cols)])
    return list(pacific & atlantic)
```
**Time:** O(m×n) | **Space:** O(m×n)

---

### Q56. Course Schedule (Topological Sort)
**Difficulty:** Medium

**Approach:**
Model as directed graph. Cycle detection via DFS with 3 states: unvisited(0), visiting(1), visited(2). If we reach a 'visiting' node again, there's a cycle.

**Solution:**
```python
def canFinish(numCourses, prerequisites):
    graph = [[] for _ in range(numCourses)]
    for a, b in prerequisites:
        graph[b].append(a)
    state = [0] * numCourses
    def dfs(u):
        if state[u] == 1: return False  # cycle
        if state[u] == 2: return True
        state[u] = 1
        for v in graph[u]:
            if not dfs(v): return False
        state[u] = 2
        return True
    return all(dfs(i) for i in range(numCourses))
```
**Time:** O(V+E) | **Space:** O(V+E)

---

### Q57. Word Ladder (BFS Shortest Path)
**Difficulty:** Hard

**Approach:**
BFS. Each word is a node. Edges exist between words differing by one letter. Find shortest path from begin to end word using level-by-level BFS.

**Solution:**
```python
from collections import defaultdict, deque
def ladderLength(beginWord, endWord, wordList):
    wordSet = set(wordList)
    if endWord not in wordSet:
        return 0
    q = deque([(beginWord, 1)])
    visited = {beginWord}
    while q:
        word, steps = q.popleft()
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                next_word = word[:i] + c + word[i+1:]
                if next_word == endWord:
                    return steps + 1
                if next_word in wordSet and next_word not in visited:
                    visited.add(next_word)
                    q.append((next_word, steps + 1))
    return 0
```
**Time:** O(M²×N) | **Space:** O(M²×N)

---

### Q58. Dijkstra's Shortest Path
**Difficulty:** Hard

**Approach:**
Min-heap (priority queue) processes nodes in order of distance. For each popped node, relax all neighbors. Skip if a shorter path was already found.

**Solution:**
```python
import heapq
def dijkstra(n, edges, src):
    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))
    dist = [float('inf')] * n
    dist[src] = 0
    heap = [(0, src)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                heapq.heappush(heap, (dist[v], v))
    return dist
```
**Time:** O((V+E) log V) | **Space:** O(V+E)

---

### Q59. Number of Connected Components (Union-Find)
**Difficulty:** Medium

**Approach:**
Union-Find data structure. Initially each node is its own component. Union nodes connected by edges. Count distinct roots.

**Solution:**
```python
def countComponents(n, edges):
    parent = list(range(n))
    rank = [0] * n
    def find(x):
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]
    def union(x, y):
        px, py = find(x), find(y)
        if px == py:
            return 0
        if rank[px] < rank[py]: px, py = py, px
        parent[py] = px
        rank[px] += rank[px] == rank[py]
        return 1
    return n - sum(union(u, v) for u, v in edges)
```
**Time:** O(E × α(V)) | **Space:** O(V)

---

### Q60. Redundant Connection
**Difficulty:** Medium

**Approach:**
Union-Find. Process edges one by one. If two nodes already belong to the same component (already connected), adding this edge creates a cycle — it's the redundant edge.

**Solution:**
```python
def findRedundantConnection(edges):
    parent = list(range(len(edges) + 1))
    def find(x):
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]
    for u, v in edges:
        pu, pv = find(u), find(v)
        if pu == pv:
            return [u, v]
        parent[pu] = pv
    return []
```
**Time:** O(n × α(n)) | **Space:** O(n)

---

## 🧩 Section 6: Dynamic Programming

> **Core Idea:** DP = Recursion + Memoization. Identify optimal substructure and overlapping subproblems. Start with a recursive solution, then add memoization (top-down) or convert to table (bottom-up).

---

### Q61. Climbing Stairs
**Difficulty:** Easy

**Approach:**
Number of ways to reach stair n = ways(n-1) + ways(n-2). This is Fibonacci. Use two variables instead of an array.

**Solution:**
```python
def climbStairs(n):
    a, b = 1, 1
    for _ in range(n - 1):
        a, b = b, a + b
    return b
```
**Time:** O(n) | **Space:** O(1)

---

### Q62. Coin Change (Minimum Coins)
**Difficulty:** Medium

**Approach:**
Bottom-up DP. dp[i] = minimum coins to make amount i. For each coin, update dp[i] = min(dp[i], dp[i-coin] + 1).

**Solution:**
```python
def coinChange(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for i in range(1, amount + 1):
        for c in coins:
            if c <= i:
                dp[i] = min(dp[i], dp[i - c] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1
```
**Time:** O(amount × coins) | **Space:** O(amount)

---

### Q63. Longest Common Subsequence
**Difficulty:** Medium

**Approach:**
2D DP. If chars match: dp[i][j] = 1 + dp[i-1][j-1]. Else: dp[i][j] = max(dp[i-1][j], dp[i][j-1]).

**Solution:**
```python
def longestCommonSubsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i-1] == text2[j-1]:
                dp[i][j] = 1 + dp[i-1][j-1]
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[m][n]
```
**Time:** O(m×n) | **Space:** O(m×n)

---

### Q64. Longest Increasing Subsequence
**Difficulty:** Medium

**Approach:**
O(n²): dp[i] = max LIS ending at i. Improved O(n log n): maintain sorted list of smallest tail elements, use binary search.

**Solution:**
```python
import bisect
def lengthOfLIS(nums):
    tails = []
    for n in nums:
        pos = bisect.bisect_left(tails, n)
        if pos == len(tails):
            tails.append(n)
        else:
            tails[pos] = n
    return len(tails)
```
**Time:** O(n log n) | **Space:** O(n)

---

### Q65. 0/1 Knapsack
**Difficulty:** Medium

**Approach:**
2D DP. dp[i][w] = max value using first i items with capacity w. Either skip item i or include it (if it fits).

**Solution:**
```python
def knapsack(weights, values, W):
    n = len(weights)
    dp = [[0] * (W + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for w in range(W + 1):
            dp[i][w] = dp[i-1][w]
            if weights[i-1] <= w:
                dp[i][w] = max(dp[i][w], values[i-1] + dp[i-1][w - weights[i-1]])
    return dp[n][W]
```
**Time:** O(n×W) | **Space:** O(n×W)

---

### Q66. Edit Distance
**Difficulty:** Hard

**Approach:**
dp[i][j] = min operations to convert word1[:i] to word2[:j]. If chars match: no cost. Else: 1 + min(insert, delete, replace).

**Solution:**
```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1): dp[i][0] = i
    for j in range(n + 1): dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
    return dp[m][n]
```
**Time:** O(m×n) | **Space:** O(m×n)

---

### Q67. Word Break
**Difficulty:** Medium

**Approach:**
dp[i] = True if s[:i] can be segmented using dict. For each i, check all j < i: if dp[j] is True and s[j:i] is in dict, set dp[i] = True.

**Solution:**
```python
def wordBreak(s, wordDict):
    word_set = set(wordDict)
    dp = [False] * (len(s) + 1)
    dp[0] = True
    for i in range(1, len(s) + 1):
        for j in range(i):
            if dp[j] and s[j:i] in word_set:
                dp[i] = True
                break
    return dp[len(s)]
```
**Time:** O(n²) | **Space:** O(n)

---

### Q68. Distinct Subsequences
**Difficulty:** Hard

**Approach:**
dp[i][j] = number of ways to form t[:j] from s[:i]. If chars match: dp[i][j] = dp[i-1][j-1] + dp[i-1][j]. Else: dp[i][j] = dp[i-1][j].

**Solution:**
```python
def numDistinct(s, t):
    m, n = len(s), len(t)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = 1
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            dp[i][j] = dp[i-1][j]
            if s[i-1] == t[j-1]:
                dp[i][j] += dp[i-1][j-1]
    return dp[m][n]
```
**Time:** O(m×n) | **Space:** O(m×n)

---

### Q69. Burst Balloons
**Difficulty:** Hard

**Approach:**
Interval DP. Think of which balloon to burst last in interval [l, r]. dp[l][r] = max coins in that interval.

**Solution:**
```python
def maxCoins(nums):
    nums = [1] + nums + [1]
    n = len(nums)
    dp = [[0] * n for _ in range(n)]
    for length in range(2, n):
        for l in range(0, n - length):
            r = l + length
            for k in range(l + 1, r):
                dp[l][r] = max(dp[l][r],
                    nums[l] * nums[k] * nums[r] + dp[l][k] + dp[k][r])
    return dp[0][n - 1]
```
**Time:** O(n³) | **Space:** O(n²)

---

### Q70. Regular Expression Matching
**Difficulty:** Hard

**Approach:**
dp[i][j] = True if p[:j] matches s[:i]. Handle `*` as zero or more of preceding char. Handle `.` as any char.

**Solution:**
```python
def isMatch(s, p):
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True
    for j in range(1, n + 1):
        if p[j-1] == '*':
            dp[0][j] = dp[0][j-2]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j-1] in {s[i-1], '.'}:
                dp[i][j] = dp[i-1][j-1]
            elif p[j-1] == '*':
                dp[i][j] = dp[i][j-2]
                if p[j-2] in {s[i-1], '.'}:
                    dp[i][j] = dp[i][j] or dp[i-1][j]
    return dp[m][n]
```
**Time:** O(m×n) | **Space:** O(m×n)

---

## 🔤 Section 7: Tries

> **Core Idea:** A Trie (prefix tree) is perfect for string prefix operations. Each node represents a character. End-of-word markers distinguish prefixes from complete words.

---

### Q71. Implement Trie (Prefix Tree)
**Difficulty:** Medium

**Approach:**
Each node has a dict of children and a boolean `is_end`. Insert: traverse, create nodes. Search: traverse exactly. StartsWith: traverse prefix.

**Solution:**
```python
class Trie:
    def __init__(self):
        self.children = {}
        self.is_end = False

    def insert(self, word):
        node = self
        for c in word:
            if c not in node.children:
                node.children[c] = Trie()
            node = node.children[c]
        node.is_end = True

    def search(self, word):
        node = self
        for c in word:
            if c not in node.children:
                return False
            node = node.children[c]
        return node.is_end

    def startsWith(self, prefix):
        node = self
        for c in prefix:
            if c not in node.children:
                return False
            node = node.children[c]
        return True
```
**Time:** O(m) per op | **Space:** O(m×n) total

---

### Q72. Add and Search Word (Wildcard)
**Difficulty:** Medium

**Approach:**
Extend Trie. For `.` during search, recursively try all children. For regular chars, proceed normally.

**Solution:**
```python
class WordDictionary:
    def __init__(self):
        self.trie = {}

    def addWord(self, word):
        node = self.trie
        for c in word:
            node = node.setdefault(c, {})
        node['#'] = True

    def search(self, word):
        def dfs(node, i):
            if i == len(word):
                return '#' in node
            c = word[i]
            if c == '.':
                return any(dfs(node[ch], i+1) for ch in node if ch != '#')
            if c not in node:
                return False
            return dfs(node[c], i+1)
        return dfs(self.trie, 0)
```
**Time:** O(m) avg, O(m×26^m) worst | **Space:** O(total chars)

---

### Q73. Word Search II (Trie + DFS)
**Difficulty:** Hard

**Approach:**
Build a Trie from the word list. DFS on the board, tracking current Trie node. When an end-of-word is reached, record the word. Prune paths not in Trie.

**Solution:**
```python
def findWords(board, words):
    trie = {}
    for word in words:
        node = trie
        for c in word:
            node = node.setdefault(c, {})
        node['$'] = word
    rows, cols = len(board), len(board[0])
    res = []
    def dfs(node, r, c):
        ch = board[r][c]
        if ch not in node:
            return
        next_node = node[ch]
        if '$' in next_node:
            res.append(next_node['$'])
            del next_node['$']
        board[r][c] = '#'
        for dr, dc in [(0,1),(0,-1),(1,0),(-1,0)]:
            nr, nc = r+dr, c+dc
            if 0<=nr<rows and 0<=nc<cols and board[nr][nc] != '#':
                dfs(next_node, nr, nc)
        board[r][c] = ch
    for r in range(rows):
        for c in range(cols):
            dfs(trie, r, c)
    return res
```
**Time:** O(M × 4 × 3^(L-1)) | **Space:** O(total word length)

---

### Q74. Longest Word in Dictionary
**Difficulty:** Medium

**Approach:**
Build Trie, inserting all words. BFS/DFS the Trie, only following paths where each prefix itself is a valid word. Track the longest valid word found.

**Solution:**
```python
def longestWord(words):
    trie = Trie()
    for word in words:
        trie.insert(word)
    longest = ""
    def dfs(node, current):
        nonlocal longest
        if len(current) > len(longest):
            longest = current
        for c, child in node.children.items():
            if child.is_end:
                dfs(child, current + c)
    dfs(trie, "")
    return longest
```
**Time:** O(total chars) | **Space:** O(total chars)

---

### Q75. Replace Words (Dictionary with Roots)
**Difficulty:** Medium

**Approach:**
Build Trie from root words. For each word in the sentence, traverse Trie and replace with shortest root found.

**Solution:**
```python
def replaceWords(dictionary, sentence):
    trie = {}
    for root in dictionary:
        node = trie
        for c in root:
            node = node.setdefault(c, {})
        node['$'] = root
    def replace(word):
        node = trie
        for c in word:
            if c not in node:
                break
            node = node[c]
            if '$' in node:
                return node['$']
        return word
    return ' '.join(replace(w) for w in sentence.split())
```
**Time:** O(total chars) | **Space:** O(total dict chars)

---

## 🔢 Section 8: Heap / Priority Queue

> **Core Idea:** Heaps give O(log n) insert and O(1) peek. Use a max-heap (negate values in Python) for largest-K problems, min-heap for smallest-K. Very powerful for streaming/online algorithms.

---

### Q76. Top K Frequent Elements
**Difficulty:** Medium

**Approach:**
Count frequencies. Use a min-heap of size k. Push all frequency pairs. If heap exceeds k, pop the minimum. Or use bucket sort for O(n).

**Solution:**
```python
import heapq
from collections import Counter
def topKFrequent(nums, k):
    count = Counter(nums)
    return heapq.nlargest(k, count.keys(), key=count.get)
```
**Time:** O(n log k) | **Space:** O(n)

---

### Q77. Find Median from Data Stream
**Difficulty:** Hard

**Approach:**
Two heaps: max-heap for lower half, min-heap for upper half. Keep them balanced (sizes differ by at most 1). Median is top of one or average of both tops.

**Solution:**
```python
class MedianFinder:
    def __init__(self):
        self.lower = []  # max-heap (negate values)
        self.upper = []  # min-heap

    def addNum(self, num):
        heapq.heappush(self.lower, -num)
        heapq.heappush(self.upper, -heapq.heappop(self.lower))
        if len(self.upper) > len(self.lower):
            heapq.heappush(self.lower, -heapq.heappop(self.upper))

    def findMedian(self):
        if len(self.lower) > len(self.upper):
            return -self.lower[0]
        return (-self.lower[0] + self.upper[0]) / 2
```
**Time:** O(log n) add, O(1) find | **Space:** O(n)

---

### Q78. K Closest Points to Origin
**Difficulty:** Medium

**Approach:**
Use a max-heap of size k. Push distance and point. Pop when size exceeds k. Remaining k elements are closest.

**Solution:**
```python
def kClosest(points, k):
    heap = []
    for x, y in points:
        dist = -(x*x + y*y)
        heapq.heappush(heap, (dist, x, y))
        if len(heap) > k:
            heapq.heappop(heap)
    return [[x, y] for _, x, y in heap]
```
**Time:** O(n log k) | **Space:** O(k)

---

### Q79. Task Scheduler
**Difficulty:** Medium

**Approach:**
Use a max-heap of frequencies. Greedily pick most frequent task. After each cycle of n+1 time slots, reduce frequencies and push back non-zero ones.

**Solution:**
```python
def leastInterval(tasks, n):
    freq = Counter(tasks)
    heap = [-f for f in freq.values()]
    heapq.heapify(heap)
    time = 0
    q = deque()  # (freq, available_at)
    while heap or q:
        time += 1
        if heap:
            f = 1 + heapq.heappop(heap)
            if f:
                q.append((f, time + n))
        if q and q[0][1] == time:
            heapq.heappush(heap, q.popleft()[0])
    return time
```
**Time:** O(n log n) | **Space:** O(n)

---

### Q80. Ugly Number II
**Difficulty:** Medium

**Approach:**
Min-heap. Start with 1. Each time, pop minimum and push ×2, ×3, ×5. Use a set to avoid duplicates. Return nth popped element.

**Solution:**
```python
def nthUglyNumber(n):
    heap = [1]
    visited = {1}
    for _ in range(n):
        val = heapq.heappop(heap)
        for f in [2, 3, 5]:
            nv = val * f
            if nv not in visited:
                visited.add(nv)
                heapq.heappush(heap, nv)
    return val
```
**Time:** O(n log n) | **Space:** O(n)

---

## 🎯 Section 9: Patterns (Two Pointers, Sliding Window, Backtracking)

> **Core Idea:** Patterns are reusable problem-solving templates. Recognize which pattern applies before coding. Backtracking = DFS with pruning; try → recurse → undo.

---

### Q81. Permutations
**Difficulty:** Medium

**Approach:**
Backtracking. At each step, pick any unused number, add to current path, recurse, then remove (backtrack). Base case: path length = nums length.

**Solution:**
```python
def permute(nums):
    res = []
    def backtrack(path, remaining):
        if not remaining:
            res.append(path[:])
            return
        for i, n in enumerate(remaining):
            path.append(n)
            backtrack(path, remaining[:i] + remaining[i+1:])
            path.pop()
    backtrack([], nums)
    return res
```
**Time:** O(n × n!) | **Space:** O(n)

---

### Q82. Subsets
**Difficulty:** Medium

**Approach:**
Backtracking. At each index, either include or exclude the element. Add current subset to result at every recursive call (not just leaf nodes).

**Solution:**
```python
def subsets(nums):
    res = []
    def backtrack(start, curr):
        res.append(curr[:])
        for i in range(start, len(nums)):
            curr.append(nums[i])
            backtrack(i + 1, curr)
            curr.pop()
    backtrack(0, [])
    return res
```
**Time:** O(n × 2^n) | **Space:** O(n)

---

### Q83. Combination Sum
**Difficulty:** Medium

**Approach:**
Backtracking. Sort candidates. At each step, try each candidate starting from current index (allow reuse). Prune when sum exceeds target.

**Solution:**
```python
def combinationSum(candidates, target):
    res = []
    candidates.sort()
    def backtrack(start, curr, total):
        if total == target:
            res.append(curr[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > target - total:
                break
            curr.append(candidates[i])
            backtrack(i, curr, total + candidates[i])
            curr.pop()
    backtrack(0, [], 0)
    return res
```
**Time:** O(2^target) | **Space:** O(target/min_candidate)

---

### Q84. N-Queens
**Difficulty:** Hard

**Approach:**
Backtracking. Place one queen per row. Use sets to track occupied columns, positive diagonals (r-c), and negative diagonals (r+c).

**Solution:**
```python
def solveNQueens(n):
    res = []
    cols, pos_diag, neg_diag = set(), set(), set()
    board = [['.' for _ in range(n)] for _ in range(n)]
    def backtrack(r):
        if r == n:
            res.append([''.join(row) for row in board])
            return
        for c in range(n):
            if c in cols or (r-c) in pos_diag or (r+c) in neg_diag:
                continue
            cols.add(c); pos_diag.add(r-c); neg_diag.add(r+c)
            board[r][c] = 'Q'
            backtrack(r + 1)
            cols.remove(c); pos_diag.remove(r-c); neg_diag.remove(r+c)
            board[r][c] = '.'
    backtrack(0)
    return res
```
**Time:** O(n!) | **Space:** O(n²)

---

### Q85. Letter Combinations of Phone Number
**Difficulty:** Medium

**Approach:**
Backtracking. Map each digit to letters. For each digit, try all its letters, recurse for next digit.

**Solution:**
```python
def letterCombinations(digits):
    if not digits:
        return []
    phone = {'2':'abc','3':'def','4':'ghi','5':'jkl',
             '6':'mno','7':'pqrs','8':'tuv','9':'wxyz'}
    res = []
    def backtrack(i, curr):
        if i == len(digits):
            res.append(curr)
            return
        for c in phone[digits[i]]:
            backtrack(i + 1, curr + c)
    backtrack(0, "")
    return res
```
**Time:** O(4^n × n) | **Space:** O(n)

---

---

# PART 2: SYSTEM DESIGN

---

## ⚖️ Section 10: CAP Theorem & Distributed Fundamentals

> **Core Idea:** In a distributed system, you can only guarantee 2 of 3: Consistency, Availability, Partition Tolerance. Since network partitions always happen, you're choosing between CP and AP.

---

### Q86. Explain the CAP Theorem
**Difficulty:** Conceptual

**Approach:**
CAP = Consistency + Availability + Partition Tolerance. Network partitions are inevitable in distributed systems, so you must choose between C and A when a partition occurs.

**Solution:**
```
CAP Triangle:
  Consistency (C): Every read sees the most recent write.
  Availability (A): Every request gets a response (not an error).
  Partition Tolerance (P): System works despite network splits.

When partition occurs, choose:
  CP (Consistent + Partition-tolerant):
    → Return error if can't guarantee consistency
    → Examples: HBase, ZooKeeper, MongoDB (default), etcd
    → Use for: banking, inventory, anything needing exact state

  AP (Available + Partition-tolerant):
    → Return best-effort (possibly stale) data
    → Examples: Cassandra, DynamoDB, CouchDB
    → Use for: shopping carts, social feeds, DNS

  CA (Consistent + Available):
    → Only possible without partitions = single node
    → Examples: Traditional RDBMS (single node)
    → Not practical for large distributed systems

Interview tip: Cassandra is tunable (quorum reads/writes
  let you slide between CP and AP per operation).
```

---

### Q87. Consistency Models (Strong, Eventual, Causal)
**Difficulty:** Conceptual

**Approach:**
Understand the spectrum from strongest to weakest consistency, and what each guarantees to readers.

**Solution:**
```
Consistency Spectrum (Strong → Weak):

1. Linearizability (Strongest):
   - Reads always see latest write
   - Operations appear instantaneous
   - Example: etcd, ZooKeeper
   - Cost: High latency, low availability

2. Sequential Consistency:
   - All operations appear in some sequential order
   - Each client sees its own operations in order
   - Weaker than linearizability (global time not required)

3. Causal Consistency:
   - Causally related operations are seen in order
   - "If you see my reply, you see my original message"
   - Example: Facebook social graph

4. Eventual Consistency (Weakest practical):
   - Given no new updates, all replicas converge eventually
   - No guarantee on when or ordering
   - Example: DNS, S3, Cassandra (default)
   - Cost: Conflicts, stale reads possible

Choose based on:
  - Finance/inventory → Linearizability
  - Social media feeds → Eventual
  - Chat messages → Causal
```

---

### Q88. ACID vs BASE
**Difficulty:** Conceptual

**Approach:**
ACID is for traditional databases (strong guarantees). BASE is for distributed systems (weaker but more scalable).

**Solution:**
```
ACID (Relational DBs: PostgreSQL, MySQL):
  Atomicity: Transaction is all-or-nothing
  Consistency: DB always in valid state
  Isolation: Concurrent txns don't interfere
  Durability: Committed data survives crashes

BASE (NoSQL: Cassandra, DynamoDB):
  Basically Available: System stays available
  Soft State: State may change even without input
  Eventually Consistent: Will converge, not immediately

ACID Example (Bank Transfer):
  BEGIN TRANSACTION
  UPDATE accounts SET balance = balance - 100 WHERE id = 'A'
  UPDATE accounts SET balance = balance + 100 WHERE id = 'B'
  COMMIT
  -- If crash after line 1: rolled back automatically

BASE Example (Shopping Cart):
  addItem(userId, itemId)  -- writes to replica
  -- May not be immediately visible to all replicas
  -- Eventually all replicas converge
  -- Acceptable because cart doesn't need perfect consistency

Choose ACID: Payments, reservations, inventory
Choose BASE: User profiles, activity feeds, analytics
```

---

### Q89. Paxos and Raft Consensus Algorithms
**Difficulty:** Hard

**Approach:**
Distributed consensus is needed when multiple nodes must agree on a value. Raft is simpler to understand (preferred in interviews).

**Solution:**
```
Raft Consensus (simplified):
  Three roles: Leader, Follower, Candidate

  Leader Election:
    1. All start as Followers
    2. If no heartbeat received in election timeout:
       → Follower becomes Candidate
    3. Candidate requests votes from all nodes
    4. Majority vote → becomes Leader
    5. Leader sends periodic heartbeats

  Log Replication:
    1. Client sends request to Leader
    2. Leader appends to its log
    3. Leader sends AppendEntries to all followers
    4. When majority ACK: Leader commits
    5. Leader responds to client
    6. Followers commit on next heartbeat

  Safety:
    - Leader has all committed entries (election constraint)
    - Committed = majority of nodes have it
    - Raft guarantees consistency with split votes

Used in: etcd, CockroachDB, TiKV, Consul
Paxos: Older, more complex, theoretically equivalent
```

---

### Q90. Vector Clocks and Conflict Resolution
**Difficulty:** Hard

**Approach:**
In distributed systems without a global clock, vector clocks track causality. Each node maintains a counter per node in the system.

**Solution:**
```
Vector Clock:
  Each node has: VC = {nodeA: 0, nodeB: 0, nodeC: 0}

  On local event: increment own counter
  On send: attach VC to message
  On receive: merge = max per element, increment own

  Example:
    A: {A:1, B:0, C:0} → sends to B
    B: receives → {A:1, B:0, C:0} → merge → {A:1, B:1, C:0}
    C: {A:0, B:0, C:1}

  Causality:
    VC1 < VC2 if all components of VC1 ≤ VC2
    → VC2 causally follows VC1

  Concurrent events:
    Neither VC1 ≤ VC2 nor VC2 ≤ VC1 → concurrent

Conflict Resolution Strategies:
  1. Last-Write-Wins (LWW): Use timestamp → simple, loses data
  2. Multi-Version: Keep both versions, show user (Dynamo)
  3. Merge: Application-level merge (CRDTs)
  4. Quorum: Read-repair, anti-entropy (Cassandra)

DynamoDB uses vector clocks + application-level resolution.
Riak uses CRDTs (Conflict-free Replicated Data Types).
```

---

## 🔄 Section 11: Caching

> **Core Idea:** Caching is the single biggest performance multiplier. Understand eviction policies, cache invalidation (the hardest problem in CS), and write strategies.

---

### Q91. Design an LRU Cache System
**Difficulty:** Medium

**Approach:**
Application-level: HashMap + Doubly Linked List. Distributed: Redis with TTL. Consider cache warming, thundering herd, and cache invalidation.

**Solution:**
```
Production LRU Cache Design:

Local Cache (in-process):
  - HashMap: O(1) lookup
  - Doubly Linked List: O(1) move to front, remove from back
  - Most recently used at front, LRU at back

Distributed Cache (Redis):
  - SETEX key ttl value  (set with expiry)
  - Redis handles LRU via maxmemory-policy: allkeys-lru

Cache Patterns:
  Cache-Aside (Lazy Loading):
    app → check cache
    cache miss → read DB → populate cache → return
    Pros: Only caches what's needed
    Cons: Cache miss penalty, potential stale data

  Write-Through:
    Write to cache AND DB synchronously
    Pros: Cache always fresh
    Cons: Write latency doubled

  Write-Behind (Write-Back):
    Write to cache, async write to DB
    Pros: Fast writes
    Cons: Data loss risk if cache crashes

  Read-Through:
    Cache handles DB reads automatically
    Similar to cache-aside but transparent to app

Eviction Policies:
  LRU: Evict least recently used
  LFU: Evict least frequently used (better for skewed access)
  FIFO: Simple, not access-aware
  TTL-based: Time-driven expiry (most common in practice)
```

---

### Q92. Cache Invalidation Strategies
**Difficulty:** Hard

**Approach:**
Cache invalidation is the hardest problem. Choose a strategy based on how much staleness is acceptable and how often data changes.

**Solution:**
```
"There are only two hard things in Computer Science:
 cache invalidation and naming things." — Phil Karlton

Strategies:

1. TTL (Time-To-Live) Expiry:
   - Set EXPIRE on key (e.g., 5 minutes)
   - Pros: Simple, automatic
   - Cons: Stale window up to TTL duration
   - Use for: Product catalog, user profiles

2. Event-Driven Invalidation:
   - On data change: DELETE cache key explicitly
   - Pros: Immediately consistent
   - Cons: Must track all keys to invalidate
   - Pattern:
     UPDATE DB → DELETE cache_key → (next read refills)

3. Cache-Aside with Short TTL:
   - Short TTL (30-60s) + manual invalidation on writes
   - Best of both worlds

4. Write-Through:
   - Update cache and DB together
   - Always consistent, but write overhead

5. Versioned Keys:
   - Key = "user:123:v5" (version in key)
   - On update: increment version
   - Old keys naturally expire via TTL
   - Pros: Zero stale reads
   - Cons: More cache misses initially

6. Cache Stampede / Thundering Herd Prevention:
   - Problem: Many requests hit DB simultaneously on cold start
   - Solutions:
     a. Mutex: Only one request populates, others wait
     b. Probabilistic Early Recomputation
     c. Background refresh before TTL expires
     d. Stagger TTLs with jitter: TTL + random(0, 30s)
```

---

### Q93. Multi-Level Caching (L1, L2, L3)
**Difficulty:** Medium

**Approach:**
Model after CPU cache hierarchy. Different cache layers with different speed/size tradeoffs.

**Solution:**
```
Cache Hierarchy for Web Services:

L1: Browser Cache (user's device)
  - Fastest (0ms)
  - Private to user
  - HTTP headers: Cache-Control, ETag, Last-Modified
  - TTL: hours to days for static assets

L2: CDN (Cloudflare, Akamai, CloudFront)
  - Geographic proximity (~10ms)
  - Shared across users
  - Cache static assets: JS, CSS, images, API responses
  - Edge caching with invalidation API
  - TTL: minutes to hours

L3: Application Cache (Redis, Memcached)
  - Fast (~1ms in same datacenter)
  - Shared across app servers
  - Store: computed results, DB query results, sessions
  - TTL: seconds to minutes

L4: Database Query Cache
  - Built into DB (MySQL query cache, deprecated)
  - Better: PostgreSQL pgBouncer, read replicas

L5: Database (source of truth)
  - Slowest (5-50ms)
  - Always consistent

Example request flow:
  User → Browser (L1 hit?) → CDN (L2 hit?)
       → App Server → Redis (L3 hit?) → DB (L4)

Cache hit rates target:
  L1: ~30%, L2: ~70%, L3: ~90%
  Goal: DB handles <10% of total requests
```

---

### Q94. CDN Architecture and Design
**Difficulty:** Medium

**Approach:**
CDN = geographically distributed proxy servers. Brings content closer to users. Reduces origin load and latency.

**Solution:**
```
CDN Architecture:

Components:
  Origin Server: Where actual content lives
  Edge Nodes (PoPs): Points of Presence in 100+ cities
  DNS: Routes user to nearest edge node via Anycast

Request Flow:
  1. User requests video.mp4
  2. DNS resolves to nearest CDN edge IP
  3. Edge checks local cache
     HIT: Serve directly (10-50ms)
     MISS: Fetch from origin (100-500ms), cache + serve

Cache Strategies:
  Push CDN: Pre-populate edge nodes (for known popular content)
  Pull CDN: Cache on first request, populate lazily

Invalidation:
  - Purge API: DELETE /cdn/cache/{url}
  - Versioned URLs: /assets/app.v3.js (no invalidation needed)
  - Surrogate keys: Tag objects, purge by tag

CDN Caching for Dynamic Content:
  Edge-Side Includes (ESI): Cache page fragments
  Vary header: Cache different versions per Accept-Encoding/User-Agent

When NOT to use CDN:
  - Highly personalized content (per-user)
  - Real-time data
  - POST/PUT requests (mutations bypass cache)

Cost considerations:
  CDN: ~$0.01-0.05 per GB served
  Without CDN: Higher bandwidth cost + higher latency
```

---

### Q95. Designing a Distributed Cache (Redis Deep Dive)
**Difficulty:** Hard

**Approach:**
Redis is a single-threaded, in-memory key-value store. For scale: Redis Cluster (16384 hash slots), Redis Sentinel (HA), or managed services.

**Solution:**
```
Redis Data Structures:
  String: SETEX, GET → cache values, counters
  Hash: HSET, HGET → object fields (user profile)
  List: LPUSH/RPOP → queues, activity feeds
  Set: SADD, SMEMBERS → tags, unique visitors
  Sorted Set: ZADD, ZRANGE → leaderboards, rate limiting
  Bitmap: SETBIT → daily active users (user_id as bit offset)

Persistence:
  RDB: Snapshot at intervals (fast restart, may lose data)
  AOF: Append every write (slower, more durable)
  AOF + RDB: Hybrid (recommended for production)

Redis Cluster (Sharding):
  - 16384 hash slots
  - HASH_SLOT = CRC16(key) % 16384
  - Each node owns a range of slots
  - Minimum 3 masters + 3 replicas

Replication:
  Master-Replica: async replication
  Sentinel: monitors, auto-failover

Common Patterns:
  Session Store: SETEX session_id json_data 3600
  Rate Limiter: INCR counter; EXPIRE counter 60
  Pub/Sub: PUBLISH channel msg / SUBSCRIBE channel
  Distributed Lock: SET key value NX EX 10
    (NX = only if not exists, EX = TTL for deadlock prevention)
  Leaderboard: ZADD board score user_id
               ZREVRANGE board 0 9 WITHSCORES → top 10
```

---

## 📨 Section 12: Message Queues & Event Streaming

> **Core Idea:** Message queues decouple producers from consumers, enable async processing, handle traffic spikes, and improve resilience. Know Kafka (streaming) vs RabbitMQ (traditional queue).

---

### Q96. Design a Message Queue System
**Difficulty:** Hard

**Approach:**
Core requirements: produce, consume, at-least-once delivery, ordering within partition, consumer groups. Kafka is the gold standard.

**Solution:**
```
Message Queue Architecture:

Core Concepts:
  Producer: Publishes messages to topics
  Topic: Named stream of messages
  Partition: Ordered, immutable log within a topic
  Consumer: Reads messages from partitions
  Consumer Group: Set of consumers sharing partitions
  Broker: Server storing partitions
  Offset: Position of consumer in partition log

Kafka Architecture:
  Topic "orders" → 3 partitions
  Partition 0: [msg0, msg1, msg2, ...]
  Partition 1: [msg0, msg1, msg2, ...]
  Partition 2: [msg0, msg1, msg2, ...]

  Consumer Group A (3 consumers):
    Consumer 1 → Partition 0
    Consumer 2 → Partition 1
    Consumer 3 → Partition 2

Message Delivery Semantics:
  At-most-once: Fire and forget (possible loss)
  At-least-once: Retry on failure (possible duplicates)
  Exactly-once: Idempotent producer + transactions

Retention:
  Kafka retains messages by time (e.g., 7 days) or size
  Unlike traditional queues: messages NOT deleted on consume
  → Multiple consumer groups can read independently

Ordering:
  Guaranteed within a partition
  NOT guaranteed across partitions
  → Route related messages to same partition (by key hash)

Throughput:
  Kafka: 100k-1M messages/sec per broker
  RabbitMQ: ~50k messages/sec
```

---

### Q97. Kafka vs RabbitMQ vs SQS
**Difficulty:** Medium

**Approach:**
Choose based on: need for replay, ordering guarantees, throughput, consumer groups, and operational complexity.

**Solution:**
```
Comparison:

Kafka:
  Type: Distributed log / event streaming
  Throughput: Very high (millions/sec)
  Retention: Durable (days/weeks)
  Ordering: Guaranteed per partition
  Consumer model: Pull, offsets managed by consumer
  Best for: Event sourcing, stream processing, audit log,
            multiple consumers of same events
  Use: Activity tracking, log aggregation, metrics

RabbitMQ:
  Type: Traditional message broker (AMQP)
  Throughput: High (50k-100k/sec)
  Retention: Until consumed (deleted after ack)
  Ordering: Per queue (single consumer)
  Consumer model: Push
  Best for: Task queues, RPC patterns, routing (fanout, topic)
  Use: Email sending, image processing, microservice calls

AWS SQS:
  Type: Managed queue service
  Standard: At-least-once, nearly FIFO
  FIFO: Exactly-once, strict ordering (3k TPS limit)
  Best for: AWS ecosystem, zero operational overhead
  Use: Decoupling AWS services, serverless

Decision Guide:
  Need replay/multiple consumers? → Kafka
  Need routing logic (fanout, topic)? → RabbitMQ
  AWS native, simple decoupling? → SQS
  Need exactly-once? → Kafka transactions or SQS FIFO
  Stream processing? → Kafka + Flink/Spark Streaming
```

---

### Q98. Dead Letter Queues and Error Handling
**Difficulty:** Medium

**Approach:**
Failed messages must not be lost or block the queue. DLQ receives messages that exceed max retry attempts.

**Solution:**
```
Dead Letter Queue (DLQ) Design:

Problem:
  Consumer processes message → fails → retries → fails again
  Without DLQ: message blocks queue OR is lost

DLQ Flow:
  1. Message published to main queue
  2. Consumer fails processing
  3. Message goes back to queue (requeue)
  4. After max retries (e.g., 3): → Dead Letter Queue
  5. Alert sent to ops team
  6. Engineer inspects DLQ manually

Implementation (SQS):
  Main queue → DLQ after maxReceiveCount=3
  DLQ has 14 day retention (time to investigate)

Implementation (Kafka):
  No built-in DLQ; build manually:
  consumer tries → fails → produces to "orders-dlq" topic

DLQ Best Practices:
  Include metadata: original topic, fail reason, timestamp
  Create per-service DLQ (not one global)
  Alert when DLQ depth > threshold
  Re-process script: drain DLQ → fix bug → re-publish
  Distinguish: Transient failures (retry) vs
               Permanent failures (DLQ immediately)

Poison Message:
  A message that always causes consumer to crash
  → Max retries → DLQ
  → Never process again without manual review
```

---

### Q99. Event-Driven Architecture and CQRS
**Difficulty:** Hard

**Approach:**
CQRS = Command Query Responsibility Segregation. Separate the write model (commands) from the read model (queries). Events are the source of truth.

**Solution:**
```
Event-Driven Architecture:

Core Pattern:
  Service A publishes event → Kafka
  Service B consumes event → updates own DB
  Service C consumes event → sends email

Benefits:
  Loose coupling: Services don't know about each other
  Resilience: Producer works even if consumer is down
  Auditability: Complete event log

CQRS:
  Command side (Write):
    - Receives commands: CreateOrder, UpdateStock
    - Validates business rules
    - Emits events: OrderCreated, StockUpdated
    - Write-optimized DB (any RDBMS)

  Query side (Read):
    - Consumes events, builds read-optimized views
    - Denormalized, pre-computed data
    - Read-optimized DB (Elasticsearch, Redis, MongoDB)
    - Multiple read models for different use cases

Event Sourcing:
  Don't store current state; store sequence of events
  Current state = replay of all events
  
  Events: UserRegistered, EmailChanged, OrderPlaced
  To get current state: replay all user events

  Pros: Complete audit trail, time travel queries, replay
  Cons: Eventual consistency, storage growth, replay latency

Saga Pattern (distributed transactions):
  Choreography: each service publishes events triggering next
  Orchestration: central saga orchestrator coordinates steps
  Compensating transactions: rollback via reverse events
```

---

### Q100. Exactly-Once Processing
**Difficulty:** Hard

**Approach:**
True exactly-once is extremely hard. Combine idempotent consumers with deduplication keys to achieve effective exactly-once semantics.

**Solution:**
```
Exactly-Once Challenges:

Problem: Network unreliable
  Producer sends message → timeout (no ACK)
  Producer retries → message delivered twice

Solution 1: Idempotent Operations
  Make processing safe to repeat:
  Instead of: balance += amount (not idempotent)
  Use: SET balance = amount WHERE txn_id = 'xyz' AND NOT EXISTS
  Check idempotency key before processing

Solution 2: Kafka Transactions (true exactly-once):
  producer.initTransactions()
  producer.beginTransaction()
  producer.send(record1)
  producer.send(record2)
  producer.sendOffsetsToTransaction(offsets, groupId)
  producer.commitTransaction()  # atomic!

Solution 3: Deduplication Table:
  CREATE TABLE processed_events (
    event_id VARCHAR PRIMARY KEY,
    processed_at TIMESTAMP
  )
  Before processing: INSERT IGNORE INTO processed_events
  If already exists: skip (duplicate detected)

Solution 4: Outbox Pattern:
  Same DB transaction: write business record + outbox entry
  Separate publisher reads outbox, publishes to Kafka
  Exactly-once write to DB; at-least-once to Kafka
  Dedup in consumer using event_id
```

---

## 📈 Section 13: Scalability & Load Balancing

> **Core Idea:** Scalability means handling growth. Vertical scaling (bigger machine) has limits. Horizontal scaling (more machines) requires stateless services, load balancing, and sharding.

---

### Q101. Horizontal vs Vertical Scaling
**Difficulty:** Conceptual

**Approach:**
Know when to scale up vs out. Vertical has hard limits; horizontal requires architectural changes.

**Solution:**
```
Vertical Scaling (Scale Up):
  Add more CPU, RAM, disk to existing machine
  Pros: Simple, no code changes, strong consistency
  Cons: Expensive, single point of failure, hard limits
  Use: DB primary (short-term), single-threaded apps

Horizontal Scaling (Scale Out):
  Add more machines to distribute load
  Pros: Unlimited scale, fault tolerant, cost-effective
  Cons: Complexity, need stateless services, data sharing
  Use: Web servers, API servers, workers, read replicas

Scaling Tiers:
  10 users: Single server (vertical)
  1k users: Separate DB server
  10k users: Load balancer + multiple app servers
  100k users: DB read replicas, caching layer
  1M users: CDN, microservices, DB sharding
  10M+ users: Multi-region, full distributed architecture

Stateless vs Stateful:
  Stateless: Any server can handle any request
    → Easy horizontal scaling
    → Store state in DB/cache, not server memory
  Stateful: Server stores session/connection state
    → Requires sticky sessions or external state store
    → Harder to scale

Golden Rule: Keep application servers stateless.
Store sessions in Redis, not in-memory.
```

---

### Q102. Load Balancing Algorithms
**Difficulty:** Medium

**Approach:**
Load balancer distributes traffic across servers. Algorithm choice depends on server homogeneity, session requirements, and traffic patterns.

**Solution:**
```
Load Balancing Algorithms:

1. Round Robin:
   Requests: 1→S1, 2→S2, 3→S3, 4→S1, ...
   Pros: Simple, even distribution
   Cons: Ignores server load and request weight
   Use: Identical servers, similar request cost

2. Weighted Round Robin:
   S1 weight=3, S2 weight=1: S1,S1,S1,S2,S1,S1,S1,S2...
   Use: Heterogeneous servers

3. Least Connections:
   Route to server with fewest active connections
   Pros: Accounts for varying request duration
   Use: Long-lived connections (WebSocket, DB)

4. Weighted Least Connections:
   Combines server weights with active connections

5. IP Hash / Sticky Sessions:
   Server = hash(client_ip) % num_servers
   Same client → always same server
   Pros: Session affinity
   Cons: Uneven distribution if few clients

6. Random:
   Pick random server
   Statistically similar to round robin at scale

7. Resource-Based (Adaptive):
   LB polls servers for CPU/memory metrics
   Route to least-loaded server
   Use: CPU-intensive tasks

Layer 4 vs Layer 7 LB:
  L4 (TCP): Fast, can't inspect content
  L7 (HTTP): Can route by path, headers, cookies
  Example: /api → API servers, /static → CDN

Tools: Nginx, HAProxy, AWS ALB/NLB, Envoy
```

---

### Q103. Database Sharding
**Difficulty:** Hard

**Approach:**
Partition data across multiple DB servers. Each server handles a subset. Choose shard key carefully — it determines data distribution and query efficiency.

**Solution:**
```
Database Sharding:

Why shard?
  Single DB can't handle write throughput or storage at scale
  DB primary: max ~10k writes/sec, ~10TB practical limit

Sharding Strategies:

1. Range-based Sharding:
   Shard 1: user_id 1-1M
   Shard 2: user_id 1M-2M
   Pros: Range queries efficient
   Cons: Hot spots (new users all go to last shard)

2. Hash-based Sharding:
   shard = hash(user_id) % num_shards
   Pros: Even distribution
   Cons: Range queries need all shards, resharding difficult

3. Directory-based Sharding:
   Lookup service maps key → shard
   Pros: Flexible, easy resharding
   Cons: Lookup service = bottleneck + single point of failure

Choosing Shard Key:
  High cardinality (many distinct values)
  Even distribution (avoid hotspots)
  Queries mostly by this key
  Never use monotonically increasing ID (causes hotspot)

Challenges:
  Cross-shard joins: Denormalize or application-level join
  Cross-shard transactions: Distributed transactions or saga
  Resharding: Consistent hashing minimizes data movement
  Hotspot shard: Add virtual nodes, split shard

Consistent Hashing:
  Nodes placed on ring; data mapped to next node
  Adding/removing node: only neighbors affected
  Virtual nodes: each physical node owns multiple ring spots
  Used by: Cassandra, DynamoDB, Riak
```

---

### Q104. API Gateway Design
**Difficulty:** Medium

**Approach:**
API Gateway is a single entry point for clients. It handles cross-cutting concerns: auth, rate limiting, routing, SSL termination, logging, request transformation.

**Solution:**
```
API Gateway Responsibilities:

1. Request Routing:
   /api/users → User Service
   /api/orders → Order Service
   /api/products → Product Service

2. Authentication & Authorization:
   Validate JWT token: decode → verify signature
   Extract user claims → pass to downstream
   OAuth2 token introspection
   API key validation

3. Rate Limiting:
   Per user/IP/API key
   Token bucket or sliding window
   Return 429 Too Many Requests

4. SSL Termination:
   External: HTTPS
   Internal: HTTP (saves compute on services)

5. Load Balancing:
   Distribute across service instances

6. Request/Response Transformation:
   Add/remove headers
   Gzip compression
   Protocol translation (REST ↔ gRPC)

7. Caching:
   Cache idempotent GET responses
   Reduce load on services

8. Circuit Breaker:
   Track service failure rate
   Open circuit if >50% failures in 10s
   Return fallback response

9. Observability:
   Log all requests/responses
   Emit metrics (latency, error rate)
   Distributed tracing (inject trace-id)

Architecture:
  Client → API Gateway → [Auth Service]
                       → [Rate Limiter]
                       → [Router]
                       → [Service A / B / C]

Tools: Kong, AWS API Gateway, Nginx, Envoy, Traefik
```

---

### Q105. Consistent Hashing
**Difficulty:** Hard

**Approach:**
Standard modulo hashing breaks when nodes are added/removed (most keys remap). Consistent hashing only remaps keys from the affected node.

**Solution:**
```
Problem with Naive Hashing:
  3 nodes: key → node = hash(key) % 3
  Add 4th node: % 4 → almost every key remaps
  → Mass cache invalidation, DB overload

Consistent Hashing:
  1. Map nodes AND keys to same ring (0 to 2^32)
  2. Each node owns keys from previous node to itself
  3. Key → walk clockwise to find responsible node

Adding a node:
  New node claims keys from its predecessor only
  Only ~1/n keys move (n = total nodes)

Removing a node:
  Its keys move to successor node only
  Only that node's keys affected

Virtual Nodes:
  Each physical node gets multiple positions on ring
  More even distribution
  Better load balancing with heterogeneous nodes

Example:
  Ring: 0 -----> 2^32
  Node A at position 100
  Node B at position 200
  Node C at position 300
  Key X hashes to 150 → assigned to Node B
  Key Y hashes to 50  → assigned to Node A

With Virtual Nodes (100 virtual per physical):
  Node A at positions: 50, 150, 250, ... (100 positions)
  Node B at positions: 70, 170, 270, ... (100 positions)

Used by: Amazon DynamoDB, Apache Cassandra, Memcached (ketama)
```

---

## 🛡️ Section 14: Fault Tolerance & Reliability

> **Core Idea:** Design for failure. Assume everything will fail. Use redundancy, graceful degradation, circuit breakers, timeouts, and retry strategies.

---

### Q106. Circuit Breaker Pattern
**Difficulty:** Medium

**Approach:**
Like an electrical circuit breaker — automatically stops calling a failing service. Three states: Closed (normal), Open (failing, skip calls), Half-Open (test if recovered).

**Solution:**
```
Circuit Breaker States:

CLOSED (Normal):
  - All requests pass through
  - Track success/failure rate
  - If failure rate > threshold → Open

OPEN (Failing):
  - All requests fail immediately (no actual calls)
  - Return cached response or error
  - Wait for timeout (e.g., 30 seconds) → Half-Open

HALF-OPEN (Testing):
  - Allow limited test requests through
  - If success → Close
  - If failure → Open again

Implementation:
  class CircuitBreaker:
    state = CLOSED
    failure_count = 0
    success_count = 0
    last_failure_time = None
    
    def call(self, fn):
      if state == OPEN:
        if time.now() - last_failure_time > timeout:
          state = HALF_OPEN
        else:
          raise CircuitOpenError()
      
      try:
        result = fn()
        on_success()
        return result
      except Exception:
        on_failure()
        raise

Threshold Examples:
  Open when: >50% failures in last 10 seconds
  Half-open after: 30 second cooldown
  Close when: 5 consecutive successes in half-open

Where to use:
  API calls to external services
  Database connections
  Message queue consumers
  Microservice-to-microservice calls

Libraries: Hystrix (Netflix), Resilience4j, Polly (.NET)
```

---

### Q107. Retry Strategies and Exponential Backoff
**Difficulty:** Medium

**Approach:**
Retrying immediately on failure often worsens the problem. Exponential backoff with jitter spreads retries over time, avoiding thundering herd.

**Solution:**
```
Retry Anti-Patterns:
  Immediate retry: May overwhelm recovering service
  Fixed interval retry: All clients retry simultaneously
  Infinite retry: Never gives up, cascades failures

Exponential Backoff Formula:
  wait = base * 2^attempt + jitter
  
  Attempt 1: 1s + random(0-1s)  = ~1-2s
  Attempt 2: 2s + random(0-2s)  = ~2-4s
  Attempt 3: 4s + random(0-4s)  = ~4-8s
  Attempt 4: 8s + random(0-8s)  = ~8-16s
  Cap at max_wait (e.g., 32s)

Why jitter?
  Without jitter: all clients retry at same times
  → Synchronized thundering herd
  With jitter: retries spread over window
  → Smooth load on recovering service

What to retry:
  ✓ Network timeouts
  ✓ 503 Service Unavailable
  ✓ 429 Rate Limited (respect Retry-After header)
  ✗ 400 Bad Request (client error, won't help)
  ✗ 401/403 Auth errors (won't fix with retry)
  ✗ 404 Not Found

Idempotency requirement:
  Only retry idempotent operations!
  GET, PUT, DELETE: safe to retry
  POST: may cause duplicates → use idempotency key

Retry budget:
  Max 3 retries for API calls
  Don't retry within retry (no cascading retry storms)
  Set absolute timeout across all attempts
```

---

### Q108. Bulkhead Pattern
**Difficulty:** Medium

**Approach:**
Isolate failures by partitioning system components (like ship bulkheads). A failure in one component doesn't sink the whole system.

**Solution:**
```
Bulkhead Pattern:

Problem:
  Service A calls Services B, C, D
  Service B becomes slow → A's thread pool fills
  A can't call C or D anymore → total failure

Solution: Separate thread/connection pools per dependency
  Pool for B: 10 threads
  Pool for C: 10 threads  
  Pool for D: 10 threads
  
  B fails → only B's pool exhausted
  C and D still work → partial functionality

Implementation approaches:
  1. Thread Pool Isolation:
     Each dependency gets its own thread pool
     Hystrix approach (Netflix)
     
  2. Semaphore Isolation:
     Limit concurrent calls per dependency
     Lighter weight than thread pools
     
  3. Process Isolation:
     Each service in separate container/process
     Kubernetes pods provide natural bulkheads
     
  4. Database Connection Pools:
     Separate connection pools per service
     Payment DB: max 20 connections
     Analytics DB: max 5 connections
     OLTP never starved by analytics

Example with timeouts + bulkhead:
  // User service calls auth + recommendations
  try:
    auth = auth_pool.execute(timeout=100ms)
    recs = recs_pool.execute(timeout=200ms)
  except TimeoutError:
    recs = cached_recommendations()  // graceful degradation
```

---

### Q109. Designing for High Availability (HA)
**Difficulty:** Hard

**Approach:**
HA means minimizing downtime. Eliminate single points of failure through redundancy at every layer.

**Solution:**
```
High Availability Design:

SLA Targets:
  99%   = 87.6 hours downtime/year
  99.9%  = 8.76 hours/year
  99.99% = 52.6 minutes/year (four nines)
  99.999% = 5.26 minutes/year (five nines)

Layers of Redundancy:

DNS:
  Multiple A records (DNS round-robin)
  Multiple DNS providers (backup if one fails)
  Low TTL for fast failover

Load Balancer:
  Active-Active: both handle traffic
  Active-Passive: standby takes over on failure
  Health checks: LB removes unhealthy servers

App Servers:
  Multiple instances across AZs
  Auto-scaling: replace unhealthy instances
  Stateless: any instance can handle any request

Database:
  Primary + Replica(s)
  Auto-failover (RDS Multi-AZ, Patroni)
  Synchronous replication for zero data loss
  Read replicas spread read load

Storage:
  Replication factor ≥ 3 (Cassandra, HDFS)
  Cross-region replication for DR

Multi-AZ Deployment:
  Deploy across 3 AZs in same region
  Each AZ = independent power, cooling, networking
  Service continues if 1 AZ fails

Disaster Recovery:
  RPO (Recovery Point Objective): max data loss acceptable
  RTO (Recovery Time Objective): max downtime acceptable
  
  Cold standby: hours to recover (low cost)
  Warm standby: minutes to recover (moderate cost)
  Hot standby: seconds (active-active, high cost)
```

---

### Q110. Chaos Engineering
**Difficulty:** Medium

**Approach:**
Intentionally inject failures in production to find weaknesses before real failures do. Netflix pioneered this with Chaos Monkey.

**Solution:**
```
Chaos Engineering Principles:

Build a hypothesis around steady-state behavior
  Steady state: p99 latency < 200ms, error rate < 0.1%

Vary real-world events
  Kill random EC2 instances
  Introduce network latency (50ms, 200ms)
  Drop packets on specific network links
  Simulate AZ failure
  Increase CPU/memory pressure

Run experiments in production
  Start small: a few % of traffic
  Compare experiment vs control group
  Automated rollback if metrics degrade

Chaos Tools:
  Chaos Monkey (Netflix): Randomly kills services
  Chaos Gorilla: Kills entire AZ
  Latency Monkey: Injects network delays
  Gremlin: Enterprise chaos platform
  AWS Fault Injection Simulator

Example Experiment:
  Hypothesis: "If Redis cache fails, API latency
              stays under 500ms via DB fallback"
  Action: Kill Redis cluster
  Observe: API latency metrics
  Result: Latency spiked to 2s (hypothesis wrong!)
  Fix: Add read replica, optimize DB queries

Game Days:
  Scheduled chaos drills with whole team
  Practice runbook execution
  Identify gaps in monitoring/alerting
  Build muscle memory for incident response

Start simple:
  1. Kill a single instance
  2. Fill disk
  3. Slow network
  4. Kill a dependency
  5. Fail an entire service
```

---

## 🏗️ Section 15: System Design — Classic Problems

> **Core Idea:** Practice end-to-end system design by articulating requirements, estimating scale, designing components, discussing trade-offs, and iterating on the design.

---

### Q111. Design a Key-Value Store (like DynamoDB)
**Difficulty:** Hard

**Approach:**
Hash-based partitioning, replication, consistency levels, conflict resolution, and request routing.

**Solution:**
```
Design a Distributed KV Store:

Requirements:
  get(key) → value
  put(key, value)
  delete(key)
  Scale: billions of keys, millions of ops/sec

Data Partitioning:
  Consistent hashing ring
  Each key hashed → assigned to node
  3x replication: write to N=3 nodes

Replication:
  Coordinator node: receives request
  Replicates to N nodes
  W (write quorum) = 2
  R (read quorum) = 2
  If W + R > N: strong consistency

Consistency Configuration:
  W=1, R=1: Fast, eventually consistent
  W=3, R=1: Slow writes, fast reads
  W=2, R=2: Balanced (DynamoDB default)

Conflict Resolution:
  Vector clocks for causality
  Last-write-wins on conflict
  Or: return both versions to client (Dynamo)

Request Flow (write):
  1. Client → any node (coordinator)
  2. Coordinator hashes key → 3 replicas
  3. Sends write to all 3
  4. Waits for W=2 ACKs → success
  5. 3rd replica eventually consistent

Failure Handling:
  Hinted handoff: if replica down, store "hint"
  On recovery: deliver hints
  Anti-entropy: background sync via Merkle trees

Storage Engine:
  LSM Tree (fast writes): Cassandra, LevelDB
  B-Tree (fast reads): Traditional RDBMS
```

---

### Q112. Design a Distributed ID Generator (Snowflake)
**Difficulty:** Medium

**Approach:**
Need globally unique, roughly sortable IDs without coordination. Twitter Snowflake: 64-bit = timestamp + machine ID + sequence.

**Solution:**
```
ID Requirements:
  Globally unique across all machines
  Roughly time-ordered (sortable)
  No coordination needed between servers
  High throughput (100k+ IDs/sec)

Snowflake ID (64 bits):
  [1 bit sign][41 bits timestamp][10 bits machine_id][12 bits sequence]
  
  41 bits: milliseconds since epoch → 69 years
  10 bits: 1024 unique machines
  12 bits: 4096 IDs per millisecond per machine

Total: 1024 × 4096 = 4M IDs/sec across all machines

Implementation:
  class Snowflake:
    epoch = 1288834974657  # Nov 04, 2010, 01:42:54 UTC (Twitter's)
    machine_id = 1  # configured per instance
    sequence = 0
    last_ms = -1
    
    def next_id(self):
      ms = current_millis() - epoch
      if ms == last_ms:
        sequence = (sequence + 1) & 4095
        if sequence == 0:
          ms = wait_next_ms(last_ms)
      else:
        sequence = 0
      last_ms = ms
      return (ms << 22) | (machine_id << 12) | sequence

Clock skew problem:
  If server clock goes backward → duplicate IDs
  Solution: Reject requests until clock catches up
            Use NTP with step sync disabled
            Generate monotonic IDs using last known ms

Alternatives:
  UUID v4: 128-bit random, no ordering, no coordination
  Database auto-increment: Coordination bottleneck
  Redis INCR: Coordination, Redis dependency
  ULID: UUID + timestamp prefix for sorting
```

---

### Q113. Design a Distributed Search System
**Difficulty:** Hard

**Approach:**
Elasticsearch-style distributed full-text search. Inverted index, sharding, replication, query routing.

**Solution:**
```
Distributed Search Architecture:

Components:
  Coordinator (Master): Manages cluster state, routing
  Data Nodes: Store shards, execute searches
  Client: Sends queries to coordinator

Indexing Flow:
  1. Document arrives at coordinator
  2. Hash(doc_id) → shard assignment
  3. Write to primary shard
  4. Replicate to replica shards
  5. Refresh (make searchable, default 1s delay)

Search Flow:
  1. Query sent to coordinator
  2. Broadcast to all relevant shards
  3. Each shard returns top K local results
  4. Coordinator merges, re-ranks, returns top K global

Inverted Index (per shard):
  "apple" → [doc1, doc3, doc7]
  "juice" → [doc3, doc7, doc9]
  
  Query "apple juice":
    Get intersection or ranked union
    Score by TF-IDF or BM25

Scaling:
  More shards → more parallelism
  More replicas → more read throughput + availability
  
  Rule of thumb per shard:
    Size: 10-50 GB
    Throughput: ~1000 queries/sec

Near Real-Time:
  Write to in-memory buffer (not searchable)
  Periodically flush to disk segment (searchable)
  Default: 1 second refresh interval

Relevance Scoring:
  TF-IDF: term frequency × inverse document frequency
  BM25: improved TF-IDF (default in Elasticsearch)
  Custom: boost recent docs, boost exact matches, ML ranking

Faceted Search:
  Pre-aggregate counts by category using aggregations
  Category → count, stored per shard, merged at coordinator
```

---

### Q114. Design a Ride-Sharing Matching System
**Difficulty:** Hard

**Approach:**
Geospatial data structure, real-time location tracking, matching algorithm, ETA computation, and supply/demand balancing.

**Solution:**
```
Uber-style Ride Matching:

Core Challenge:
  Find nearest available driver in real-time
  Millions of concurrent locations updating every 4s

Location Storage:
  Redis GEO (uses sorted set + geohash encoding):
    GEOADD drivers lng lat driver_id
    GEORADIUS drivers lng lat 5km
  Update: GEOADD drivers new_lng new_lat driver_id
  TTL: EXPIRE driver:loc:id 30  (remove if inactive)

Geospatial Indexing:
  Geohash: divide world into grid cells (base32 string)
    Prefix match = neighboring cells
    "9q8yy" → ~2km x 2km cell in San Francisco
  
  S2 (Google): Hierarchical cell decomposition
    Uber uses H3 (hexagonal grid)
    Hexagons tile evenly, consistent neighbor count

Matching Algorithm:
  1. Rider requests pickup at (lat, lng)
  2. Query Redis GEO: drivers within 5km radius
  3. Filter: available status, driver rating
  4. Score drivers: weighted(ETA, rating, car_type)
  5. Offer to top driver (10s timeout)
  6. If declined: offer to next
  7. Driver accepts → assign, notify both parties

ETA Computation:
  Simple: straight-line distance / avg_speed
  Better: road network graph + Dijkstra (MapBox, Google Maps)
  Production: pre-computed travel time matrices

Surge Pricing:
  Supply/demand ratio per H3 cell
  Update every 1-2 minutes
  Smooth: new_price = 0.7×old + 0.3×calculated

Trip Tracking:
  Driver sends GPS every 4 seconds
  Kafka topic: driver-locations
  Consumer: update Redis GEO + broadcast to rider via WebSocket
```

---

### Q115. Design a Recommendation System
**Difficulty:** Hard

**Approach:**
Two stages: candidate generation (recall) and ranking (precision). Collaborative filtering, content-based, or hybrid.

**Solution:**
```
Recommendation System Design:

Two-Tower Architecture:
  User Tower: Encode user features → user embedding
  Item Tower: Encode item features → item embedding
  Score = dot_product(user_emb, item_emb)
  High score = strong recommendation

Stage 1 — Candidate Generation (Recall):
  Goal: Reduce billions of items to ~1000 candidates
  Methods:
    Collaborative Filtering:
      Matrix factorization: User-Item matrix
      ALS (Alternating Least Squares)
      User A liked items X,Y,Z → users similar to A also liked W
    
    Content-Based:
      Recommend items similar to past liked items
      Item features: genre, tags, description embeddings
    
    Embedding Lookup (ANN):
      Pre-compute item embeddings
      At serve time: nearest neighbor search (FAISS, ScaNN)
      ~10ms for 100M items

Stage 2 — Ranking:
  Goal: Score top 1000 candidates → return top 10
  Rich feature model (gradient boosted trees or neural net)
  Features: user context, item features, interaction signals
  Optimize for: CTR, watch time, engagement

Real-time Signals:
  Last 5 items viewed (session context)
  Time of day, device type
  Recent searches

Training Pipeline:
  Collect implicit feedback: clicks, watch %, likes
  Negative sampling: items shown but not clicked
  Daily or continuous training
  A/B test new model before full rollout

Cold Start:
  New user: show popular items, ask preferences
  New item: use content features, explore/exploit
```

---

*End of Interview Prep Guide*

---

## 📋 Quick Reference: Time & Space Complexity Cheat Sheet

| Algorithm | Time | Space |
|-----------|------|-------|
| Binary Search | O(log n) | O(1) |
| DFS / BFS | O(V+E) | O(V) |
| Merge Sort | O(n log n) | O(n) |
| Quick Sort | O(n log n) avg | O(log n) |
| Dijkstra | O((V+E) log V) | O(V) |
| Trie Insert/Search | O(m) | O(m×n) |
| Heap Insert/Remove | O(log n) | O(n) |
| Hash Table Lookup | O(1) avg | O(n) |
| LRU Cache all ops | O(1) | O(n) |
| DP LCS | O(m×n) | O(m×n) |

---

## 🎯 Interview Tips

1. **Clarify requirements** before designing — ask about scale, consistency needs, latency SLAs
2. **Estimate capacity** — storage, bandwidth, QPS — always back decisions with numbers
3. **Start simple** — describe a working solution before optimizing
4. **Draw diagrams** — boxes for services, arrows for data flow
5. **Discuss trade-offs** — every choice has pros and cons; show you understand them
6. **Know your data structures** — use the right tool: cache for speed, queue for decoupling, index for search
7. **Practice out loud** — system design is as much communication as technical depth

---

*Happy grinding! 🚀 You've got this.*
