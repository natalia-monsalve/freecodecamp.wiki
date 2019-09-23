### Introduction to Basic Algorithm Scripting

A computer algorithm is a sequence of steps that is followed to achieve a particular outcome. To write an algorithm, you must first understand a problem, and then solve it with coding.

To make solving problems easier, it can be helpful to break them down into many chunks. Then, each chunk can be solved one by one. For example, if you are building a calculator, don't try to solve the problem as a whole. First, consider how to get inputs. Then, determine each arithmetic operation one by one. Finally, display the results.

In this section we will learn to solve basic algorithm problems using JavaScript. This will help you improve your problem solving skills and prepare you to later solve more complex problems.

#### Hint

If you get stuck, try using `console.log()` to log variable values to the console. This will help to debug problems.

<details><summary><b>1. Convert Celsius to Fahrenheit</b></summary>

The algorithm to convert from Celsius to Fahrenheit is the temperature in Celsius times `9/5`, plus `32`.

You are given a variable `celsius` representing a temperature in Celsius. Use the variable `fahrenheit` already defined and assign it the Fahrenheit temperature equivalent to the given Celsius temperature. Use the algorithm mentioned above to help convert the Celsius temperature to Fahrenheit.

Don't worry too much about the function and return statements as they will be covered in future challenges. For now, only use operators that you have already learned.

```javascript
function convertToF(celsius) {
  let fahrenheit;
  return fahrenheit;
}

convertToF(30);
```

**My Solution:**

```javascript
function convertToF(celsius) {
  let fahrenheit;
  return fahrenheit = celsius * 9/5 + 32;
}

convertToF(30);
```
</details>

<details><summary><b>2. Reverse a String</b></summary>

Reverse the provided string.

You may need to turn the string into an array before you can reverse it.

Your result must be a string.

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck/19514) if you get stuck. Write your own code.

```javascript
function reverseString(str) {
  return str;
}

reverseString("hello");
```

**My Solution:**

```javascript
function reverseString(str) {
  let revArr = [];
  let arr = [];
  let letter = "";
  arr = str.split("");
  for (let i = 0; i < str.length; i++) {
    letter = arr[i];
    revArr.unshift(letter);
  }
  return String(revArr.join(''));
}

reverseString("hello");
```
</details>

<details><summary><b>3. Factorialize a Number</b></summary>

Return the factorial of the provided integer.

If the integer is represented with the letter n, a factorial is the product of all positive integers less than or equal to n.

Factorials are often represented with the shorthand notation `n!`

For example: `5! = 1 * 2 * 3 * 4 * 5 = 120`

Only integers greater than or equal to zero will be supplied to the function.

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck-coding/19514) if you get stuck. Write your own code.

```javascript
function factorialize(num) {
  return num;
}

factorialize(5);
```

**My Solution:**

```javascript
function factorialize(num) {
  if (num === 0) {
    return 1;
  }
  let sum = 0;
  for (let i = 1; i < num; i++) {
    if (sum === 0) {
      sum = i * (i + 1);
    }
    else {
      sum = sum * (i + 1);
    }
  }
  return sum;
}

factorialize(5);
```
</details>

<details><summary><b>4. Find the Longest Word in a String</b></summary>

Return the length of the longest word in the provided sentence.

Your response should be a number.

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck-coding/19514) if you get stuck. Write your own code.

```javascript
function findLongestWordLength(str) {
  return str.length;
}

findLongestWordLength("The quick brown fox jumped over the lazy dog");
```

**My Solution:**

```javascript
function findLongestWordLength(str) {
  let arr = [];
  let count = 0;
  arr = str.split(" ");

  for (let i = 0; i < arr.length; i++) {
    if (arr[i].length > count) {
      count = arr[i].length;
    }
  }
  return count;
}

findLongestWordLength("The quick brown fox jumped over the lazy dog");
```
</details>

<details><summary><b>5. Return Largest Numbers in Arrays</b></summary>

Return an array consisting of the largest number from each provided sub-array. For simplicity, the provided array will contain exactly 4 sub-arrays.

Remember, you can iterate through an array with a simple for loop, and access each member with array syntax `arr[i]`.

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck-coding/19514) if you get stuck. Write your own code.

```javascript
function largestOfFour(arr) {
  // You can do this!
  return arr;
}

largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);
```

**My Solution:**

```javascript
function largestOfFour(arr) {
  // You can do this!
  let newArr = [];
  let largest_num = arr[0][0];
  for (let i = 0; i < arr.length; i++) {
    largest_num = arr[i][0];
    for (let j = 0; j < arr[i].length; j++) {
      if (arr[i][j] > largest_num) {
        largest_num = arr[i][j];
      }
    }
    newArr.push(largest_num);
  }
  return newArr;
}

largestOfFour([[4, 5, 1, 3], [13, 27, 18, 26], [32, 35, 37, 39], [1000, 1001, 857, 1]]);
```
</details>

<details><summary><b>6. Confirm the Ending</b></summary>

Check if a string (first argument, `str`) ends with the given target string (second argument, `target`).

This challenge _can_ be solved with the `.endsWith()` method, which was introduced in ES2015. But for the purpose of this challenge, we would like you to use one of the JavaScript substring methods instead.

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck-coding/19514) if you get stuck. Write your own code.

```javascript
function confirmEnding(str, target) {
  // "Never give up and good luck will find you."
  // -- Falcor
  return str;
}

confirmEnding("Bastian", "n");
```

**My Solution:**

```javascript
function confirmEnding(str, target) {
  // "Never give up and good luck will find you."
  // -- Falcor
  return str.substr(-(target.length)) === target ? true : false;
}

confirmEnding("Bastian", "n");
```
</details>

<details><summary><b>7. Repeat a String Repeat a String</b></summary>

Repeat a given string `str` (first argument) for `num` times (second argument). Return an empty string if `num` is not a positive number.

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck-coding/19514) if you get stuck. Write your own code.

```javascript
function repeatStringNumTimes(str, num) {
  // repeat after me
  return str;
}

repeatStringNumTimes("abc", 3);
```

**My Solution:**

```javascript
function repeatStringNumTimes(str, num) {
  // repeat after me
  let newStr = "";
  if (num < 0) {
    return "";
  }
  else {
    for (let i = 0; i < num; i++) {
      newStr = newStr + str;
    }
    return newStr;
  }
}

repeatStringNumTimes("abc", 3);
```
</details>

<details><summary><b>8. Truncate a String</b></summary>

Truncate a string (first argument) if it is longer than the given maximum string length (second argument). Return the truncated string with a `...` ending.

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck-coding/19514) if you get stuck. Write your own code.

```javascript
function truncateString(str, num) {
  // Clear out that junk in your trunk
  return str;
}

truncateString("A-tisket a-tasket A green and yellow basket", 8);
```

**My Solution:**

```javascript
function truncateString(str, num) {
  // Clear out that junk in your trunk
  newStr = str.slice(0, num);
  return str.length <= num ? newStr : newStr + "...";
}

truncateString("A-tisket a-tasket A green and yellow basket", 8);
```
</details>

<details><summary><b>9. Finders Keepers</b></summary>

Create a function that looks through an array (first argument) and returns the first element in the array that passes a truth test (second argument). If no element passes the test, return undefined.

Remember to use [Read-Search-Ask](http://forum.freecodecamp.org/t/how-to-get-help-when-you-are-stuck/19514) if you get stuck. Try to pair program. Write your own code.

```javascript
function findElement(arr, func) {
  let num = 0;
  return num;
}

findElement([1, 2, 3, 4], num => num % 2 === 0);
```

**My Solution:**

```javascript
function findElement(arr, func) {
  let num = 0;
  for (let i = 0; i < arr.length; i++) {
    num = func(arr[i]);
    if (num === true) {
      return arr[i];
    }
  }
}

findElement([1, 2, 3, 4], num => num % 2 === 0);
```
</details>

<details><summary><b>10. Boo who</b></summary>

Check if a value is classified as a boolean primitive. Return true or false.

Boolean primitives are true and false.

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck-coding/19514) if you get stuck. Try to pair program. Write your own code.

```javascript
function booWho(bool) {
  // What is the new fad diet for ghost developers? The Boolean.
  return bool;
}

booWho(null);
```

**My Solution:**

```javascript
function booWho(bool) {
  // What is the new fad diet for ghost developers? The Boolean.
  return (bool === true || bool === false) ?  true : false;
}

booWho(null);
```
</details>

<details><summary><b>11. Title Case a Sentence</b></summary>

Return the provided string with the first letter of each word capitalized. Make sure the rest of the word is in lower case.

For the purpose of this exercise, you should also capitalize connecting words like "the" and "of".

Remember to use [Read-Search-Ask](https://www.freecodecamp.org/forum/t/how-to-get-help-when-you-are-stuck-coding/19514) if you get stuck. Write your own code.

```javascript
function titleCase(str) {
  return str;
}

titleCase("I'm a little tea pot");
```

**My Solution:**

```javascript
function titleCase(str) {
  return str;
}

titleCase("I'm a little tea pot");
```
</details>