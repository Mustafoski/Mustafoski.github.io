---
layout: post
title: "Contains Close Nums"
comments: true
share: true
categories: [javascript]
excerpt: 
tags: [javascript, algorithms, arrays]
image:
  feature:
date: 2026-04-23T15:39:55-04:00
modified: 2026-04-23T15:39:55-04:00
---

## Contains Close Nums

Given an array of integers `nums` and an integer `k`, determine whether there are two distinct indices `i` and `j` in the array where `nums[i] === nums[j]` and the absolute difference between `i` and `j` is less than or equal to `k`.
---
```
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
```
---
🔍 Contains Close Numbers – Implementation Summary

🎯 Objective

The containsCloseNums() function checks whether an array contains two identical numbers whose indices are within a given distance k.true – Two identical numbers exist within distance k.false – No matching pair satisfies the distance condition.

⚙️ How It WorksOuter loop (i) – Iterates through each element in the array to select the first number for comparison.Inner loop (j) – Starts at i + 1 to avoid comparing an element with itself, checking the remaining elements.Duplicate & distance check – Uses strict equality (===) to confirm equal values and 

Math.abs(i - j) <= k to verify the index gap.

Early return – Returns true immediately on the first valid pair, or false after exhausting all pairs.

💻Example WalkthroughJavaScriptcontainsCloseNums([0, 1, 2, 3, 5, 2], 3);

Index  012345Value012352

First occurrence of 2: index 2Second occurrence of 2: index 5Distance: Math.abs(2 - 5) = 3 (3 <= 3 → true)

🧪 Test CasesInputExpected OutputExplanation([0, 1, 2, 3, 5, 2], 3)trueDistance is 3, which satisfies 3 <= 		3.([0, 1, 2, 3, 5, 2], 2)falseDistance is 3, which is greater than 2.
---