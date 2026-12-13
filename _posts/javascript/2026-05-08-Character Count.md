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
date: 2026-04-18T15:39:55-04:00
modified: 2026-04-18T15:39:55-04:00
---




# Circle of Numbers



 ### Given two strings, find the number of common characters between them.
 ****
 ---
 ```

function commonCharacterCount(s1, s2) {
  const s1Chars = s1.split('');
  const s2Chars = s2.split('');

  const s1CharCount = getCharList(s1Chars);
  const s2CharCount = getCharList(s2Chars);

  let total = 0;

  for (const prop in s1CharCount) {
    if (s2CharCount.hasOwnProperty(prop)) {
      if (s2CharCount[prop] < s1CharCount[prop]) {
        total += s2CharCount[prop];
      } else {
        total += s1CharCount[prop];
      }
    }
  }

  return total;
}

function getCharList(chars) {
  const wordCount = {};

  for (let i = 0; i < chars.length; i++) {
    if (wordCount.hasOwnProperty(chars[i])) {
      wordCount[chars[i]]++;
    } else {
      wordCount[chars[i]] = 1;
    }
  }

  return wordCount;
}

console.log(commonCharacterCount('aabcc', 'adcaa')); // 3


```




⚙️Overview

This JavaScript program defines commonCharacterCount(s1, s2) to calculate the total number of shared characters between two strings, taking character frequency into account.

Example Input: 'aabcc' and 'adcaa'

Breakdown: 'a' appears twice in both strings (2), and 'c' appears once in both strings (1).

Expected Output: 3

Functions & Properties

1. commonCharacterCount(s1, s2)

The main entry point that coordinates string splitting, frequency mapping, and intersection counting.

Parameters:

s1 (string) — The first input string.

s2 (string) — The second input string.

Local Variables & Properties:

s1Chars & s2Chars (string[]) — Arrays of individual characters created via .split('').

s1CharCount & s2CharCount (Object.<string, number>) — Hash maps storing character counts for each string.

total (number) — Accumulator tracking the sum of overlapping character frequencies.

prop (string) — Dynamic property key representing each unique character in s1CharCount.

Returns: number — The total count of common characters.

2. getCharList(chars)

A helper utility that converts an array of characters into a frequency lookup object.

Parameters:

chars (string[]) — An array of single-character strings.

Local Variables & Properties:

wordCount (Object.<string, number>) — Dictionary object where each property key is a character and its value is the occurrence count.

i (number) — Loop index used to iterate over chars.

Returns: Object.<string, number> — The populated character frequency map.

Step-by-Step Execution

String Splitting
Converts both s1 and s2 into character arrays using .split('').

Frequency Mapping
Passes both arrays into getCharList() to build s1CharCount and s2CharCount.

Property Comparison
Iterates through each prop in s1CharCount using a for...in loop and verifies its existence in s2CharCount via .hasOwnProperty(prop).

Minimum Accumulation
Compares s1CharCount[prop] and s2CharCount[prop], adding the smaller count to total.

Final Output
Returns total once all properties have been evaluated.

Beautified Code

/**
 * Calculates the total number of common characters between two strings,
 * accounting for duplicate occurrences.
 *
 * @param   {string} s1 - The first input string.
 * @param   {string} s2 - The second input string.
 * @returns {number}      The total count of shared characters.
 */
function commonCharacterCount(s1, s2) {
  const s1Chars = s1.split('');
  const s2Chars = s2.split('');
  const s1CharCount = getCharList(s1Chars);
  const s2CharCount = getCharList(s2Chars);
  let total = 0;

  for (const prop in s1CharCount) {
    if (s2CharCount.hasOwnProperty(prop)) {
      if (s2CharCount[prop] < s1CharCount[prop]) {
        total += s2CharCount[prop];
      } else {
        total += s1CharCount[prop];
      }
    }
  }

  return total;
}


/**
 * Builds a frequency map object from an array of characters.
 *
 * @param   {string[]}              chars - Array of single characters.
 * @returns {Object.<string, number>}       Object mapping characters to their counts.
 */
function getCharList(chars) {
  const wordCount = {};
  for (let i = 0; i < chars.length; i++) {
    if (wordCount.hasOwnProperty(chars[i])) {
      wordCount[chars[i]]++;
    } else {
      wordCount[chars[i]] = 1;
    }
  }
  return wordCount;
}
// Example Usage
console.log(commonCharacterCount('aabcc', 'adcaa')); // 3
---