---
layout: post
title: "Compose Ranges"
comments: true
share: true
modified:
categories: javascript
excerpt:
tags: []
image:
  feature:
date: 2026-04-21T15:39:55-04:00
modified: 2026-04-21T15:39:55-04:00
---




# Compose Ranges



 ### Given a sorted integer array that does not contain any duplicates return a summary of the number ranges it cointains
 ****
 ---
 ```
function composeRanges(nums) {
  if (!Array.isArray(nums) || nums.length === 0) {
    return [];
  }

  const ranges = [];
  let current = { start: nums[0], end: nums[0] };

  for (let i = 1; i < nums.length; i++) {
    const num = nums[i];

    if (num === current.end) {
      // Duplicate value: keep current range as-is
      continue;
    }

    if (num === current.end + 1) {
      current.end = num;
    } else {
      ranges.push(current);
      current = { start: num, end: num };
    }
  }

  ranges.push(current);

  return ranges.map(({ start, end }) =>
    start === end ? String(start) : `${start}->${end}`
  );
}

console.log(composeRanges([-1, 0, 1, 2, 6, 7, 9])); // [ '-1->2', '6->7', '9' ]
console.log(composeRanges([])); // []
console.log(composeRanges([1, 1, 2, 4, 5, 5, 7])); // [ '1->2', '4->5', '7' ]

```




⚙️ Compose Ranges – Implementation DetailsParametersnums (Array<number>): A sorted array of integers to compress into range strings (e.g., [-1, 0, 1, 2, 6, 7, 9], [1, 1, 2, 4, 5, 5, 7]).Step-by-Step LogicGuard Empty or Invalid Input: Check Array.isArray(nums) and nums.length === 0; if true, return [].Initialize Active Range: Create ranges = [] for completed intervals and current = { start: nums[0], end: nums[0] } for the running range.Scan Remaining Values: Loop i from 1 to nums.length - 1 and read num = nums[i].Skip Duplicates: If num === current.end, use continue so repeated numbers leave the current range unchanged.Extend Consecutive Runs: If num === current.end + 1, update current.end = num.Commit on Gap: Otherwise, push current into ranges and start a new { start: num, end: num }.Flush & Format Output: Push the final current interval after the loop, then map each { start, end } to String(start) when equal or `${start}->${end}` when different.ExamplesJavaScriptcomposeRanges([-1, 0, 1, 2, 6, 7, 9])
// → ['-1->2', '6->7', '9']

composeRanges([])
// → []

composeRanges([1, 1, 2, 4, 5, 5, 7])
// → ['1->2', '4->5', '7']
Key JavaScript ConceptsConceptPurposeArray.isArray()Confirms nums is an array before indexing or looping.continueSkips duplicate entries without breaking the active interval.=== / + 1Checks exact equality and consecutive integer steps.Array.prototype.push()Appends finalized { start, end } intervals to ranges.Array.prototype.map()Converts interval objects into formatted strings.Ternary operator (? :)Selects between single-value and range formatting in one expression.Main IdeaGroup consecutive integers in a sorted array into compact range labels in a single pass while ignoring duplicates and handling empty inputs safely.
---

