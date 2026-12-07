---
layout: post
title: "Chunky Monkey"
comments: true
share: true
modified:
categories: javascript
excerpt:
tags: []
image:
  feature:
date: 2026-04-16T15:39:55-04:00
modified: 2026-04-16T15:39:55-04:00
---




# Chunky Monkey



 ### Write a function that splits an array (first argument) into groups the length of size (second argument) and returns them as a two-dimentional array
 ---
 ```
function chunkyMonkey(arr, size) {
  const nested = []

  let count = 0
  while(count < arr.length) {
    nested.push(arr.slice(count,count += size))
  }


  return nested;
}

console.log(chunkyMonkey(['a','b','c','d'],2)) [ [ 'a', 'b' ], [ 'c', 'd' ] ]
console.log(chunkyMonkey([0,1,2,3,4,5],4)) [ [ 0, 1, 2, 3 ], [ 4, 5 ] ]


```




## Overview

`chunkyMonkey(arr, size)` splits a flat array (`arr`) into smaller sub-arrays (chunks) of length `size` and returns them inside a new outer array (`nested`). It steps through `arr` using `Array.prototype.slice()` while advancing the start index by `size` on each loop iteration.

---

## Step-by-Step Breakdown

1. **Initialize Output and Index**
   * Creates an empty array `nested` to collect the chunks.
   * Sets `count = 0` to track the current slice start position in `arr`.

2. **Loop Until the End of `arr`**
   * Runs `while (count < arr.length)` so every element from index `0` up to `arr.length - 1` is included.

3. **Slice and Advance `count`**
   * On each pass, `count += size` increments `count` and evaluates to the new end index for `arr.slice(start, end)`.
   * Pushes the resulting sub-array into `nested`. Because `slice()` stops at `arr.length` if `count` exceeds it, the final chunk can be shorter than `size`.

4. **Return the Result**
   * Returns `nested` once `count` reaches or passes `arr.length`.

---

## Example Trace

| Call | `arr.length` | Iteration 1 | Iteration 2 | Output |
| :--- | :--- | :--- | :--- | :--- |
| `chunkyMonkey(['a', 'b', 'c', 'd'], 2)` | `4` | `count` becomes `2`, slices `0..2` (`['a', 'b']`) | `count` becomes `4`, slices `2..4` (`['c', 'd']`) | `[['a', 'b'], ['c', 'd']]` |
| `chunkyMonkey([0, 1, 2, 3, 4, 5], 4)` | `6` | `count` becomes `4`, slices `0..4` (`[0, 1, 2, 3]`) | `count` becomes `8`, slices `4..8` (`[4, 5]`) | `[[0, 1, 2, 3], [4, 5]]` |

> **Watch-out:** In your second call, `size` is omitted (`chunkyMonkey([0, 1, 2, 3, 4, 5])`), so `size` is `undefined`. There `count += undefined` becomes `NaN`, and `count < arr.length` (`NaN < 6`) is `false`, returning `[]`. Passing a positive integer like `4` (or setting a default parameter like `size = 1`) produces `[ [ 0, 1, 2, 3 ], [ 4, 5 ] ]`. Also, if `size` is `0` or negative, `count += size` will not advance toward `arr.length` and will cause an infinite loop.
---