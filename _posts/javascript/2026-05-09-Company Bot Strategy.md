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




⚙️ Company Bot Strategy – Implementation Details
Parameters
trainingData (Array): A two-dimensional array containing training records.

Each nested array contains two values:
- data[0] (Number): The time spent on the training attempt.
- data[1] (Number): The result of the training attempt.
  - 1 = Successful attempt.
  - -1 = Unsuccessful attempt.
  - 0 = Neutral attempt.
Step-by-Step Logic
Initialize Variables: Create two variables:
- time = 0 to store the total time of successful attempts.
- correcness = 0 to count successful attempts.
Iterate Through Training Data: Use forEach() to loop through every training record in the array.

Check Successful Attempts: Use an if statement to check whether data[1] === 1.

Calculate Total Time: If the attempt is successful, add its execution time to time.

Count Successful Attempts: Increment correcness by adding data[1] to it.

Calculate the Average: Divide the total successful training time by the number of successful attempts.

Handle Zero Successful Attempts: Use the logical OR operator (|| 0) to return 0 if there are no successful attempts.
Examples
companyBotStrategy([[3,1],[6,1],[4,1],[5,1]])
// → 4.5

companyBotStrategy([[4,1],[4,-1],[0,0],[6,1]])
// → 5

companyBotStrategy([[4,-1],[0,0],[6,-1]])
// → 0


Key JavaScript Concepts
| Concept | Purpose |
|---|---|
| forEach() | Iterates through the training records. |
| if | Filters successful attempts. |
| += | Accumulates total training time and successes. |
| / | Calculates the average. |
| || | Provides a fallback value of 0. |
Main Idea
Calculate the average time of successful training attempts only, ignoring unsuccessful and neutral attempts.
---