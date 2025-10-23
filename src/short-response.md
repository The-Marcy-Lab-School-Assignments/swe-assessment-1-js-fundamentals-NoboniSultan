# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

### Question 1
The code throws a reference error because the variable `currentStatus` is not defined in the scope where it's being accessed. To fix the error, declare `currentStatus` outside the blocks so it's accessible to the `console.log()` statement.
```
const react = (isReuben) => {
  let currentStatus;

  if (isReuben) {
    let currentStatus = 'Everything is just fine';
  } else {
    let currentStatus = 'Time to panic.'
  }
  
  console.log(currentStatus);
}

react(true);

```

### Question 2
The following code logs "Michael Jordan". Objects in JavaScript are reference types. When we assign `theGOAT = bestPlayer`, both variables point to the same object in memory. So when we later update `bestPlayer.name`, it also changes the value seen through `theGoat`.

### Question 3
The following code logs:
 
 ```
 'Paul is the hardest working person in the room.'`
 'Laisha is also the hardest working person in the room.'
```
When the function `shoutOut` is called using `shoutOut()`, it console logs the value of the variable `theHustler` which is inside the body of the function. Inside the function the value of `theHustler` is set equal to `"Paul"`. However, on the last line, `theHustler` uses the variable defined on the first line of the code because it is outside of the `shoutOut` function.


### Question 4
In JavaScript, rest parameters are used for setting up arguments within a function when the parameters are unknown. It can also be used to refer to an ***indefinite*** amount of parameters as arguments. 
We can create a rest parameter by using `...`.
```
const sum = (...numbers) => {
     let total = 0;
     for (let num of numbers) {
       total += num;
     }
     return total;
}

```

### Question 5
In JavaScript, ***scope*** refers to the area of a program where a variable can be accessed or used. Variables declared inside a function are only visible within that function. They cannot be reached from outside.
We can think of it like this: if a heart surgeon is performing surgery on a patient’s heart, the surgeon can only access the arteries inside the heart by opening it up. The other organs in the body, however, can be accessed from anywhere, just like variables in the ***global scope***. In this analogy, the heart represents the ***local scope***, and the rest of the body represents the ***global scope***.
 For example: 
```
let body = "organs in the body"; // global variable

function heartSurgery() {
  let heart = "arteries inside the heart"; // local variable
  console.log(`During surgery, the doctor can access ${heart}.`);
  console.log(`The doctor can also see ${body}.`);
}

heartSurgery();

console.log(`Outside the surgery, we can still see ${body}.`);
console.log(`But we cannot see ${heart} directly.`); //Does not work

```
In this example, the variable heart represents something inside the ***local scope***. It only exists within the `heartSurgery()` function. The variable body, on the other hand, represents the ***global scope*** and can be accessed anywhere in the code.
Just like a surgeon can only reach the arteries inside the heart when they’re performing the surgery, a variable inside a function can only be used while that function is running.

### Question 6
In JavaScript, modules can be used to separate codes into different files. It is helpful to seperate the code into smaller pieces. It is also helpful to keep codes organised. The method of importing and exporting can be used to connect to seperate files so that in can work efficiently. For example: In order to export files we use the code:

```
module.exports = {
    file1,
    file2,
    file3
}
```
Explanation: `module.exports` is used to send specific variables, functions, or objects from one file so that they can be reused in another file.

In order to import files:

```
const import = require('./file');

```
Explanation: `require('./file')` is used to import and access the exported code from anoother moodule into the current file.

### Question 7
In order to run the code, the second line has to be modified. We have to use `arrCopy` instead of `arr` since `arr` has already been defined using a constant varibale. The `fruitsMinusOne` function is set equal to `removeLastFrom` which is not denifed anywhere within the code. `fruitsMinusOne` has to be set equal to the function `removeLastPurely`. Making this two changes will make it possible to find the values held by `fruits` and `fruitsMinusOne`. 

It is necessary to make a copy of the array so that it does not overwrite the original array. If the originial array was overwritten it would not remain a pure function.

Mutating the input array itself would cause confusion if the array is reffered in the future. The original array would keep getting mutated and it might invalidate previous code. Therefore, not making a copy of the array increases the chances of making an error.

### Question 8
A single item in the cart can be represented using an object, because an item usually has multiple properties.

The entire shopping cart should be an array of objects, since it holds multiple items. For example:

```
let shoppingList = [
  { name: 'Laptop', price: 999, quantity: 1 },
  { name: 'Mouse', price: 25, quantity: 2 },
  { name: 'Keyboard', price: 75, quantity: 1 }
];

```


