# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

### Question 1
The code throws a reference error for the variable `currentStatus` bacause it has not been defined. In order to avoid the error the following changes has to be made to the code: 
```
const react = (isReuben) => {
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
The following code logs Michael Jordan. The `console.log` statement refers to the variable `theGoat.name`. `theGoat` variable is set equal to `bestPlayer`. On the trird line it is specified that `bestPlayer.name` is equal to the string `"Michael Jordan"`

### Question 3
The following code logs `'Paul is the hardest working person in the room.'` `'Laisha is also the hardest working person in the room.'`
When the function `shoutOut` is called using `shoutOut()`, it console logs the value of the variable `theHustler` which is inside the body of the function. Inside the function the value of `theHustler` is set equal to `"Paul"`. However, on the last line, `theHustler` uses the variable defined on the first line of the code because it is outside of the `shoutOut` function.


### Question 4
In JavaScript, rest parameters are used for setting up arguments within a function when the parameters are unknown. It can also be used to refer to an ***indefinite*** amount of parameters as arguments. 
We turn a parameter into a rest parameter by using `{...}` followed by the name of the parameter.
```
const sum = (...int) => {
     let total = 0

}
```

### Question 5
In JavaScript, scope is used to refer to the location from which a variable can be accessed. The varibales that are declared within a functioon can only be visible inside that function. You can think of it like - If a heart surgeon was performing a surgery on a patients heart, the surgeon can only access the artery inside the heart by cutting into the heart. Organs other than the heart can be accessed from anywhere within the body so in this case the other ograns would be the ***Global Scopes***. For example: 
```
let globalVar = "outside";

function example() {
  let localVar = "inside";
  console.log(globalVar); 
  console.log(localVar);  
}

example();
console.log(globalVar); 
console.log(localVar); //Does not work

```
In this example, the variable `localVar` is inside the `example` function. Therefore, it cannot be accessed from outside of the function. On the other hand, the variable `globalVar` is a ***Global Scope***, it can be accessed from anywhere within the code.
### Question 6
In JavaScript, modules can be used to separate codes into different files. It is helpful to keep codes organised. The method of importing and exporting can be used to connect to seperate files so that in can work efficiently. For example: In order to export files we use the code -

```
module.exports = {
    file1,
    file2,
    file3
}
```
Explanation:

In order to import files -

```
const import = require('./home');

```
Explanation:

### Question 7
In order to run the code, the second line has to be modified. We have to use `arrCopy` instead of `arr` since `arr` has already been defined using a constant varibale. The `fruitsMinusOne` function is set equal to `removeLastFrom` which is not denifed anywhere within the code. `fruitsMinusOne` has to be set equal to the function `removeLastPurely`. Making this two changes will make it possible to find the values held by `fruits` and `fruitsMinusOne`. 

It is necessary to make a copy of the array so that it does not overwrite the original array. If the originial array was overwritten it would not remain a pure function.

Mutating the input array itself would cause confusion if the array is reffered in the future. The original array would keep getting mutated and it might invalidate previous code. Therefore, not making a copy of the array increases the chances of making an error.

### Question 
In order to represent a single item in the cart I would use strings `'singleItem'`. I would put the entire shopping list into an array. For example -
```
let shoppingList = ['laptop', 'mouse', 'keyboard'];

```


