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