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




OverviewcircleOfNumbers(n, firstNumber) finds the number radially opposite to firstNumber on a circle of n equally spaced integers (0 through n - 1). 
It builds an array of 0 to n - 1, computes halfWay = n / 2, and shifts firstNumber forward or backward by halfWay to land on the opposite point.
Step-by-Step BreakdownInitialize Array and Halfway OffsetCreates an empty array numArray to store the circle values.
Computes halfWay = n / 2, which equals the step distance directly across a circle of size n (assuming an even n).
Populate Circle Values (0 to n - 1)Loops i from 0 up to n - 1 and pushes each integer into numArray.
Find the Opposite NumberIf firstNumber < halfWay, it sits in the first half of the circle, so moving across requires adding halfWay (numArray[firstNumber + halfWay]).
Otherwise (firstNumber >= halfWay), it sits in the second half, so moving across requires subtracting halfWay (numArray[firstNumber - halfWay]).
Example TraceInput (n, firstNumber)halfWayBranch TakenIndex CalculationReturned Value(10, 2)52 < 5 (true)numArray[2 + 5] → numArray[7]7(10, 7)57 < 5 (false)numArray[7 - 5] → numArray[2]2
---