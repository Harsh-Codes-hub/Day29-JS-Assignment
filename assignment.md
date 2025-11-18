# Assignment - 29 Oct

---

## 1. Basic Operations (*Arithmetic*, *Assignment*, *Increment*, *Decrement*, *Comparison*, *Logical*, *Bitwise*)

### a. Create two numbers `a = 10` and `b = 3`. Perform and Log: `a + b`, `a - b`, `a * b`, `a / b`, `a % b`

#### *Ans*
Code for this -
```js
let a = 10;
let b = 3;

console.log(`${a} + ${b} = ${a + b}`);
console.log(`${a} - ${b} = ${a - b}`);
console.log(`${a} * ${b} = ${a * b}`);
console.log(`${a} / ${b} = ${(a / b).toFixed(2)}`);
console.log(`${a} % ${b} = ${a % b}`);
```

Output for this will be -
```bash
10 + 3 = 13
10 - 3 = 7
10 * 3 = 30
10 / 3 = 3.33
10 % 3 = 1
```

### b. Write: `let x = 5; x = x + 3;` Now rewrite same using `+=`. Do the same for `-=`, `*=`, `/=`.
#### *Ans*
Code for this -
```js
let x = 5;
console.log(`x initial value ${x}`);
x = x + 3;
console.log(`x = ${x} + 3; Now x will be ${x}`);
x += 3;
console.log(`x += 3; Now x will be ${x}`);
x -= 3;
console.log(`x -= 3; Now x will be ${x}`);
x *= 3;
console.log(`x *= 3; Now x will be ${x}`);
x /= 3;
console.log(`x /= 3; Now x will be ${x}`);
```

Output for this will be -
```bash
x initial value 5
x = 8 + 3; Now x will be 8
x += 3; Now x will be 11
x -= 3; Now x will be 8
x *= 3; Now x will be 24
x /= 3; Now x will be 8
```

### c. `let count = 5;` Use `count++` and log value before and after. Repeat for `count--`.
#### *Ans*
Code for this -
```js
let count = 5;
console.log(`count value before count++ is ${count}`);
count++;
console.log(`count value after count++ is ${count}`);

console.log(`Resetting count value to 5`);
count = 5;

console.log(`count value before count-- is ${count}`);
count--;
console.log(`count value after count-- is ${count}`);
```

Output for this will be -
```bash
count value before count++ is 5
count value after count++ is 6
Resetting count value to 5
count value before count-- is 5
count value after count-- is 4
```

### d. Compare two values: `5 == "5"` and `5 === "5"`. Observe difference.
#### *Ans*
Difference is that `==` in `5 == "5"` will give `true` as output because it only checks if the value is same or not. It don't depend on the datatype. But `===` in `5 === "5"` check both value and datatype. Hence it will give output as `false` because we are comparing number 5 with string 5 which is not equal.

### e. Check if 10 is greater than 5, less than 20, and equal to 10.
#### *Ans*
Code for this -
```js
console.log((10 > 5 && 10 < 20 && 10 === 10));
```

Output for this will be -
```bash
true
```

### f. Try logical AND and OR: `true && false`, `true || false`, `!(true)`
#### *Ans*
Code for this -
```js
console.log(true && false);
console.log(true || false);
console.log(!(true));
```

Output for this will be -
```bash
false
true
false
```

### g. Predict the result of: `(5 > 3 && 10 > 8)`, `(5 > 3 || 10 < 8)`
#### *Ans*
For `(5 > 3 && 10 > 8)` result will be `true` and for `(5 > 3 || 10 < 8)` will be `true`.

### h. Bitwise (light intro): Evaluate and your observation (no deep explanation needed now).
#### *Ans*
Code for this -
```js
console.log(5 & 1);
console.log(5 | 1);
```

Output for this will be -
```bash
1
5
```

Bitwise AND `&` gives the output 1 if both bits have 1 in it.
Bitwise OR `|` gives the output 5 if one bit have 1 in it.

## 2. Variable Hoisting in JavaScript

### a. Predict output of:
```js
console.log(a);
var a = 10;
```
#### *Ans*
Output will be - 
```bash
undefined
```

### b. Predict output of:
```js
console.log(b);
let b = 10;
```
#### *Ans*
Output will be an error saying we can't access element or variable b before initialization.

### c. Predict output of:
```js
test();
function test () { console.log("Hello"); }
```
#### *Ans*
Output will be -
```bash
Hello
```

### d. Try writing a function expression before initialization and call it. Write what happened and why.
```js
hello();
var hello = function() { console.log("Hi") }
```
#### *Ans*
Output will be -
```bash
hello is not a function
```
Because hello is a variable that gets hoisted at the top of script. But in hoisting only definition part gets hoisted not the initialization part thats why we always get the error `hello is not a function`

### e. Write one Sentence: 
```bash
1. What gets hoisted?
2. What does not get hoisted fully? 
```
#### *Ans*
1. In above part only `var hello;` part got hoisted and thats the definition part.
2. In above part the initialization part which was `function() { console.log("Hi") }` not got hoisted.

## 3. Conditional Operations (`if`, `else`, `else-if`, `ternary`, `switch`)

### a. Take input using `prompt` for age. If age is 18 log "Adult". Else log "Minor".
#### *Ans*
Code for this -
```js
let age = parseInt(prompt("Enter your age in digits"));
if (age >= 18) {
    console.log("Adult");
    } else {
    console.log("Minor");
}
```

Output for the input `22` -
```bash
Adult
```

### b. Write a program:
```bash
if marks >= 90 log "A grade"
else if marks >= 75 log "B grade"
else if marks >= 50 log "C grade"
else log "Fail" 
```
#### *Ans*
Code for this -
```js
let marks = 88;

if (marks >= 90) {
  console.log("A grade");
} else if (marks >= 75) {
  console.log("B grade");
} else if (marks >= 50) {
  console.log("C grade");
} else {
  console.log("Fail");
}
```

Output will be -
```bash
B grade
```

### c. Create a variable city = "Bhopal".
```bash
if city is "Bhopal" log "MP"
else if city is "Delhi" log "Capital"
else log "Unknown City"
```
#### *Ans*
code for this -
```js
let city = "Bhopal";
if (city === "Bhopal") {
  console.log("MP");
} else if (city === "Bhopal") {
  console.log("MP");
} else {
  console.log("Unknown City");
}
```

Output will be -
```bash
MP
```

### d. Use ternary operator:
```bash
let score = 40;
if score > 35 log "Pass" else log "Fail" using ternary.
```
#### *Ans*
Code for this -
```js
let score = 40;
(score > 35) ? console.log("Pass") : console.log("Fail");
```

Output will be -
```bash
Pass
```

### e. Convert this `if-else` into a `ternary`:
```js
if (temperature > 30) {"Hot"} else {"Pleasant"}
```
#### *Ans*
Code for this -
```js
let temperature = 24;
(temperature > 30) ? console.log("Hot") : console.log("Pleasant");
```

Output will be -
```bash
Pleasant
```

### f. Write a switch case:
```bash
Take day number (1 to 7)
Print the day name.
Default case: "Invalid Day".
```
#### *Ans*
Code for this -
```js
let dayNo = 2;

switch (dayNo) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  case 3:
    console.log("Wednesday");
    break;
  case 4:
    console.log("Thursday");
    break;
  case 5:
    console.log("Friday");
    break;
  case 6:
    console.log("Saturday");
    break;
  case 7:
    console.log("Sunday");
    break;
  default:
    console.error("Not Eligible");
    break;
}
```

Output will be -
```bash
Tuesday
```

### g. Using Logical operators in condition:
```bash
if age > 18 and country == "India" log "Eligible for Vote"
else log "Not Eligible"
```
#### *Ans*
Code for this -
```js
let age = 22;
let country = "India";
if (age > 17 && country === "India") {
    console.log("Eligible for Vote");
} else {
    console.log("Not Eligible");
}
```

Output will be -
```bash
Eligible for Vote
```
---
*Made by __Harsh Gajrani__ with __Markdown__*  

---