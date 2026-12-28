---
layout: post
title: "Compose Ranges"
comments: true
share: true
modified:
categories: javascript
excerpt:
tags: [array,javascript,algorithm]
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




⚙️ Compose Ranges – Implementation Details
Parameters
- nums (Array<number>): A sorted array of integers that needs to be compressed into range strings.
- The array may contain negative numbers, consecutive integers, and duplicate values.
Step-by-Step Logic
1. Validate the Input: Use Array.isArray(nums) to check whether the input is an array and nums.length === 0 to check whether it is empty. If either condition is true, return [].
2. Initialize the Ranges: Create an empty array ranges = [] to store completed intervals.
3. Initialize the Current Range: Create an object current containing start and end, both initialized with the first element of nums.
4. Iterate Through the Array: Use a for loop starting at index 1 to examine the remaining numbers.
5. Skip Duplicates: Check whether num === current.end. If true, use continue to skip duplicate values without changing the current range.
6. Check Consecutive Numbers: Use num === current.end + 1 to determine whether the current number is consecutive. If true, update current.end = num to extend the existing range.
7. Handle Gaps: If the number is not consecutive, push the current range into ranges and initialize a new range using { start: num, end: num }.
8. Save the Final Range: After the loop finishes, push the last current range into ranges.
9. Format the Output: Use map() to convert each range object into a string:
   - If start === end, return a single number as a string.
   - Otherwise, return a range using the format `${start}->${end}`.
Examples
JavaScript
composeRanges([-1, 0, 1, 2, 6, 7, 9]);
// → ['-1->2', '6->7', '9']

composeRanges([]);
// → []

composeRanges([1, 1, 2, 4, 5, 5, 7]);
// → ['1->2', '4->5', '7']


Key JavaScript Concepts
Concept Purpose
Array.isArray() Checks whether the input is an array.
nums.length Checks the number of elements in the array.
for loop  Iterates through the array elements.
continue  Skips duplicate values and moves to the next iteration.
=== Checks strict equality between values.
+ 1 Checks whether two numbers are consecutive.
Array.prototype.push()  Adds completed ranges to the array.
Array.prototype.map() Transforms range objects into formatted strings.
Ternary operator (? :)  Chooses between single-number and range formatting.
Template literals Format the range string using ${start}->${end}.
Main Idea
Convert a sorted array of integers into compact range strings by grouping consecutive numbers together, ignoring duplicates, and separating ranges whenever a gap occurs.
---

