---
layout: post
title: "Contains Close Nums"
comments: true
share: true
categories: [javascript]
excerpt: "Check whether an array contains two equal numbers within an index distance of k using JavaScript."
tags: [javascript, algorithms, arrays]
image:
  feature:
date: 2026-04-23T15:39:55-04:00
modified: 2026-04-23T15:39:55-04:00
---

## Contains Close Nums

Given an array of integers `nums` and an integer `k`, determine whether there are two distinct indices `i` and `j` in the array where `nums[i] === nums[j]` and the absolute difference between `i` and `j` is less than or equal to `k`.

```javascript
function containsCloseNums(nums, k) {
  for (let i = 0; i < nums.length; i++) {
    // Start j at i + 1 so an index is never compared with itself
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] === nums[j] && Math.abs(i - j) <= k) {
        return true;
      }
    }
  }
  return false;
}

console.log(containsCloseNums([0, 1, 2, 3, 5, 2], 3)); // true (indices 2 and 5 -> |2 - 5| = 3 <= 3)
console.log(containsCloseNums([0, 1, 2, 3, 5, 2], 2)); // false (|2 - 5| = 3 > 2)
---

🔍 Contains Close Numbers – Implementation Summary
🎯 Objective
The containsCloseNums() function checks whether an array contains two identical numbers whose indexes are within a given distance k.

It returns:
- true – If two identical numbers are found within distance k.
- false – If no matching numbers satisfy the distance condition.
⚙️ How It Works
1. Outer Loop (i)
   - Iterates through each element in the array.
   - Selects the first number for comparison.
2. Inner Loop (j)
   - Starts at i + 1 to avoid comparing an element with itself.
   - Compares the current number with the remaining elements.
3. Check for Duplicate Numbers
   - Uses strict equality (===) to check whether two numbers are identical.
4. Check Index Distance
   - Uses Math.abs(i - j) to calculate the absolute difference between indexes.
   - Checks whether the distance is less than or equal to k.
5. Return Result
   - Returns true immediately when both conditions are satisfied.
   - Returns false if no matching pair is found after checking the array.
💻 Example Walkthrough
containsCloseNums([0, 1, 2, 3, 5, 2], 3);


ARRAY INDEXES
Index	0	1	2	3	4	5
Value	0	1	2	3	5	2
The number 2 appears twice:
- First occurrence: index 2
- Second occurrence: index 5
- Distance: Math.abs(2 - 5) = 3
Since 3 <= 3, the function returns true.
🧪 Test Cases
Input	Expected output	Explanation
([0,1,2,3,5,2], 3)	true	Distance is 3
([0,1,2,3,5,2], 2)	false	Distance is greater than 2
⏱️ Time and Space Complexity
Complexity	Value	Explanation
Time	\(O(n^2)\)	Nested loops compare elements.
Space	\(O(1)\)	No additional data structures are used.
📌 Key JavaScript Concepts
- for loops – Iterate through array elements.
- === – Compare values using strict equality.
- Math.abs() – Calculate absolute differences.
- return true – Exit immediately when a valid pair is found.
- return false – Return when no valid pair exists.
Final takeaway
The function finds duplicate numbers in an array and checks whether their index distance is less than or equal to k.