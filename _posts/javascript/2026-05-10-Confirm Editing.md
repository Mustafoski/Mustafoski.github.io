---
layout: post
title: "Confirm Editing"
comments: true
share: true
modified:
categories: javascript
excerpt:
tags: []
image:
  feature:
date: 2026-04-22T15:39:55-04:00
modified: 2026-04-22T15:39:55-04:00
---




# Confirm Editing



 ### Check if a string (first argument,str) ends with the given target string (second argument, target)
 ****
 ---
 ```
function confirmEditing(str, target) {
  const start = str.length - target.length;

  return str.substr(start) === target;
}

console.log(confirmEditing('Abstraction','action')) // true
console.log(confirmEditing('Open sesame','pen')) // false
```




⚙️ Confirm Ending – Implementation Details
Parameters
str (String): The main source string to inspect (for example, 'Abstraction', 'Open sesame').

target (String): The ending substring to check for at the tail of str (for example, 'action', 'pen').

Step-by-Step Logic
Compute starting index: calculate start = str.length - target.length to find where target would begin if it sits at the end of str.

Extract suffix: call str.substr(start) to slice out the substring from start to the end of str.

Compare with target: use strict equality (===) to verify whether the extracted tail matches target, returning true or false.
---

