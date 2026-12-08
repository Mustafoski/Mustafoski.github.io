---
layout: post
title: "Circle of Numbers"
comments: true
share: true
modified:
categories: javascript
excerpt:
tags: []
image:
  feature:
date: 2026-04-17T15:39:55-04:00
modified: 2026-04-17T15:39:55-04:00
---




# Circle of Numbers



 ### Consider inter numbers from 0 to n - 1 written down along the circle in such a way that the distance between any two neighbouring numbers us equal (note that 0 and n - 1 are neighbouring too)
 **Given n and firstNumber,find the number which is written in the radially opposite position to firstNumber**
 ---
 ```
function circleOfNumbers(n, firstNumber) {
  const numArray = []
  const halfWay = n / 2

  for(let i = 0; i < n;i++) {
  	numArray.push(i)
  }
  if (firstNumber < halfWay) {
  	return numArray[firstNumber + halfWay]
  } 

  return numArray[firstNumber - halfWay]
 }


console.log(circleOfNumbers((10,2)); 7



```




⚙️ Implementation Details

📌 Parametersn (Number): Total count of equally spaced integers on the circle (0 through n - 1).firstNumber (Number): Starting integer on the circle whose radially opposite value is found (e.g., 2, 7).

🔍 Step-by-Step LogicInitialize Output Array: Create an empty array numArray to store the circle elements.Compute Halfway Offset: Calculate halfWay = n / 2 to find the step distance directly across a circle of n elements (assuming an even n).

Populate Circle Values: Loop i from 0 up to n - 1 and push each value into numArray.Check First Half: If firstNumber is less than halfWay, return numArray[firstNumber + halfWay] to step forward across the circle.

Check Second Half: Otherwise (firstNumber is greater than or equal to halfWay), return numArray[firstNumber - halfWay] to step backward across the circle.

📊 Example TraceInput (n, firstNumber)halfWayBranch TakenIndex CalculationReturned Value(10, 2)52 is less than 5 (true)numArray[2 + 5] → numArray[7]7(10, 7)57 is less than 5 (false)numArray[7 - 5] → numArray[2]2
---