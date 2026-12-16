---
layout: post
title: "Compare Integers"
comments: true
share: true
modified:
categories: javascript
excerpt:
tags: []
image:
  feature:
date: 2026-04-20T15:39:55-04:00
modified: 2026-04-20T15:39:55-04:00
---




# Compare Integers



 ### Given two integers given as a strings;
 ****
 ---
 ```
function compareIntegers(a,b) {
  return parseInt(a) > parseInt(b) ? 'greater' : parseInt(a) < parseInt(b) ? 'less' : 'equal'
}

console.log(compareIntegers('12','13'))  // less
console.log(compareIntegers('875','799')) // greater
console.log(compareIntegers('1000','1000')) // equal



```




⚙️ Compare Integers – Implementation Details

Parameters
- a (String): The first integer to be compared.
- b (String): The second integer to be compared.
Both parameters are strings representing integer values (e.g., '12', '13', '875').
Step-by-Step Logic
Convert the Values: Use parseInt(a) and parseInt(b) to convert both string inputs into integers.

Compare the First Integer: Use the greater-than operator (>) to check whether a is greater than b.

Greater Result: If a > b, return 'greater'.

Compare the Second Integer: If the first condition is false, use the less-than operator (<) to check whether a is smaller than b.

Less Result: If a < b, return 'less'.

Equal Result: If neither condition is true, both integers are equal, so return 'equal'.

Return the Result: Use nested ternary operators to return the appropriate string based on the comparison.
Examples
compareIntegers('12', '13')
// → 'less'

compareIntegers('875', '799')
// → 'greater'

compareIntegers('1000', '1000')
// → 'equal'


Key JavaScript Concepts
Concept Purpose
parseInt()  Converts a string into an integer.
> Checks whether the first integer is greater.
< Checks whether the first integer is smaller.
=== Strict equality comparison (not explicitly used here).
Ternary operator (? :)  Handles multiple comparison conditions.
return  Returns the comparison result.
Main Idea
Compare two integer values and determine whether the first number is greater than, less than, or equal to the second number.

The function uses nested ternary operators to handle all three possible comparison outcomes in a single return statement.
---

