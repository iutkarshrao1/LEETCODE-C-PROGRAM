
# LeetCode Problem 1: Two Sum

## Problem Information
- Platform: LeetCode
- Problem Number: 1
- Difficulty: Easy
- Programming Language: C
- Topic: Array

## Problem Statement
Given an array of integers nums and an integer
target, return the indices of two numbers whose
sum equals the target.

You cannot use the same element twice.

## Example

Input:
nums = [2, 7, 11, 15]
target = 9

Output:
[0, 1]

## Explanation
nums[0] = 2
nums[1] = 7

2 + 7 = 9

Therefore, indices [0, 1] are returned.

## Algorithm
1. Start the first loop.
2. Start the second loop from i + 1.
3. Add the two array elements.
4. Compare their sum with target.
5. If equal, return both indices.
6. Otherwise, continue checking.

## Dry Run

| i | j | Calculation | Result |
|---|---|---|---|
| 0 | 1 | 2 + 7 = 9 | Found |

## Time Complexity
O(n²)

## Auxiliary Space Complexity
O(1)

## Important C Concepts
1. Arrays
2. Array indexing
3. Nested loops
4. If conditions
5. Pointers
6. Dynamic memory allocation
7. malloc() and free()

## Viva Questions

Q1. What is an array?
An array stores multiple elements of the same
data type.

Q2. What is an index?
An index represents an element's position.

Q3. What is malloc()?
It dynamically allocates memory.

Q4. Why use nested loops?
To check every possible pair.

Q5. What is time complexity?
It describes how an algorithm's running time
grows with input size.

## Learning Checklist
- [ ] Understand the problem
- [ ] Understand the algorithm
- [ ] Understand the C code
- [ ] Run the solution
- [ ] Solve independently
- [ ] Revise the problem

## Status
Completed: Code uploaded
Notes: In progress
