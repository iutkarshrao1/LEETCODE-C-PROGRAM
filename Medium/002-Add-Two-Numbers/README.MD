# LeetCode 002 – Add Two Numbers

**Difficulty:** Medium

**Topic:** Linked List

**Language:** C

## Problem Description

Given two non-empty linked lists representing two non-negative integers, add the two numbers and return their sum as a linked list.

The digits are stored in reverse order.

## Example

**Input:**
```text
l1 = [2,4,3]
l2 = [5,6,4]
```

**Output:**
```text
[7,0,8]
```

**Explanation:**

342 + 465 = 807

## Logic

1. Create a dummy node.
2. Initialize carry = 0.
3. Add the values of both linked lists.
4. Calculate digit using sum % 10.
5. Calculate carry using sum / 10.
6. Create a new node for each result digit.
7. Continue until both lists and carry are finished.

## Important Formulas

```c
carry = sum / 10;
digit = sum % 10;
```

## Complexity Analysis

- Time Complexity: O(max(n, m))
- Space Complexity: O(max(n, m))

## Key Concepts Learned

- Linked List
- Structures in C
- Pointers
- Dynamic Memory Allocation
- Carry Handling
