---
layout: post
title: "Company Bot Strategy"
comments: true
share: true
modified:
categories: javascript
excerpt:
tags: []
image:
  feature:
date: 2026-04-19T15:39:55-04:00
modified: 2026-04-19T15:39:55-04:00
---




# Company Bot Strategy



 
 ---
 ```
function companyBotStrategy(trainingData){
  let time = 0;
  let correcness = 0;

  trainingData.forEach((data) => {
    if(data[1] === 1) {
      time += data[0]
      correcness += data[1]
    }
    });
    return time / correcness  || 0;
}

console.log(companyBotStrategy([[3,1],[6,1],[4,1],[5,1]]))
console.log(companyBotStrategy([[4,1],[4,-1],[0,0],[6,1]]))
console.log(companyBotStrategy([[4,-1],[0,0],[6,-1]]))

```




⚙️ Implementation Details

Parameters

symbol (String): The character to be evaluated (e.g., '5', '8', 'q').

Step-by-Step Logic

Convert the Character: Use parseInt(symbol, 10) to convert the input character into an integer.

Validate the Input: Use isNaN(result) to check whether the converted value is a valid number.

Not a Digit: If the result is NaN, return 'not a digit' because the input cannot be converted into a number.

Check Even or Odd: Use the modulo operator (result % 2 === 0) to determine whether the number is divisible by 2.

Even Numbers: If the remainder is 0, return 'even'.

Odd Numbers: If the remainder is not 0, return 'odd'.

Return the Result: Return the appropriate string based on the input character.

Examples

characterParity('5') // → 'odd'
characterParity('8') // → 'even'
characterParity('q') // → 'not a digit'
---