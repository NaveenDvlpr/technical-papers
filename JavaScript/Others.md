# Exception handling and Closure

#### when to use forEach, when to use array utility methods like map, filter, reduce
* use forEach when we want to only access each value of the array without returning any value.
* use map, filter, reduce when we want to use the resultant value or array in somewhere else.
* Map, filter, and reduce support function chaining. Which can be helpful to get useful results with less code.

#### immutable and mutable methods
Immutable methods does not change the input value.
* map
* reduce
* filter
Mutable methods changes the input value.
* push
* pop
* sort
* shift

#### error handling (try catch)
In programming, we may encounter unexpected error when our program is running. This can result in termination of the program. To avoid this, we use exception handling.

Try block contains the code that might throw an error. Catch block catches the error and runs when an error is thrown.
```js
try {
  // Code that may cause an error
} catch (error) {
  // Code to handle the error
}
```

#### throwing errors
When an unwanted behaviour is expected we throw errors from the try block. These errors are handled in the catch block.
```js
throw "Too big"; 
throw 500;
```

#### difference between throw new Error("Error message here") and throw "Error message here
* `throw "Error message here"` statement throws a string value
* `throw new Error("Error message here")` throws an Error object

#### reading error messages and tracing issues from the stack trace when errors happen - practice this daily for 2 weeks with different examples. this is very important
* Identify the error type.
* Understand the error message.
* Locate the first relevant stack frame.
* Inspect the corresponding line.
* Trace the function calls leading to that line.
* Inspect the values passed between functions.
* Identify the root cause and fix it.

#### importance of catch block
* Depending on the errors we have received, we can display the error to the user or prompt them what we are not expecting while interacting with the application.

#### spread operator
* it used to pass the values of an array as individual values instead of array.
```js
const odds = [1, 3, 5];
const evens = [2, 4, 6];
const numbers = [...odds, ...evens];
console.log(numbers);
```
#### template literals
* used to create strings which can accept variable values
```js
const movie = "Ramayana"
const time = 6

console.log(`Today I'm going to movie ${movie} at ${time}PM.`);
```

#### default parameters
The default parameters are the values we assign to formal arguements of a function. When the actual arguements are missing the default parameters come to action.
```js
function add(num1 = 0, num2 = 0) {
  return num1+num2;
}

console.log(add())
console.log(add(2))
console.log(add(2,3))
```
#### destructuring
* getting selected values of an object as individual variables.
```js
const user = {
  name: "Naveen",
  age: 28
}

const {name, age} = user;

console.log(name, age);
```

#### closures
* Binding of lexicographical environment of a parent function to the internal function declared in the parent function. 
```js
function outer() {
  let x = 10;
  return function inner() {
    x += 1;
    console.log(x);
  }
}

const fun = outer();
fun()
fun()
fun()
```

#### difference between arrow functions and regular functions
* arrow functions can skip curly braces when it has only the return statement
* arrow functions can skip paranthesis if there is only on formal parameter
* arrow functions should be declared as function expressions.
* arrow functions are mostly lexically inherited.
* arrow functions cannot act as constructors.


#### difference between === and ==
* `==` is loosely typed checking. If the core values are same it returns true.
* `===` is strictly typed checking. The operats must match the core value and datatype.

#### why using value === undefined is better than using !value
* !value checks for a falsy value
* `===` checks for the exact match.
* When checking for undefined, it is preferred to use strict equality.

#### array utility methods chaining
* Array methods which can return value as arrays can be chained to produce excellent results
```js
const result = arr.map()
                  .filter()
                  .findIndex()
```

#### difference between null and undefined
* `null` points to a value or address which is invalid.
* `undefined` is simply the value has not defined.

#### importing and exporting modules using require and module.exports
* In Node.js we use module.exports and require to create exporting and importing of functions from one module to another module.
* module.exports in a file is used to specify the functions which are being exported.
* require is used to import the modules

#### the different methods of console such as console.log, console.error, console.info and so on
```js
console.clear();
console.log("Hello world!")
console.assert(4 % 2 === 1, "even");
console.warn("Environment degrading...");
console.error("Ur chatting with a bot.");
console.debug("A debug messsage");
console.table(["a","b","c","d"], [1, 2, 3, 4]);
```

#### all the best practices mentioned on the LMS - indendation, variable naming, loop variable naming and all the others
* have a consistent naming convention
* In JS, it camel case for variables
* Have descriptive loop variable names insted of `i` use like `index`.
* Don't write arrow functions without braces for readability and extension.
* Have proper indentation. Don't keep the whole logic as a single block of code.
* Seperate the code to individual sections and give line breaks.

#### passing functions to other functions and invoking them on demand
* Functions which can be passed to other functions are called as callback functions. Functions accepts callback functions are called higher order functions.

#### differences between named functions and anonymous functions
* Named functions can be reused in the code.
* Anonymous functions can only be used once in the code.
* When we no a function is only used once as a parameter it is better to keep it as anonymous.

#### variable number of arguments passed to functions
* We can accept variable number of arguements using the rest operator.
```js
const add = (...numbers) => {
  return numbers.reduce((num1, num2) => {
    return num1+ num2;
  }, 0);
}

console.log(add())
console.log(add(1))
console.log(add(1,2))
console.log(add(1,2,3))
```

#### debugging strategies
* Reproduce the issue.
* Form a hypothesis.
* Inspect the relevant values.
* Trace the execution flow.
* Identify the root cause.
* Fix it.
* Verify with test cases.

### References
[w3schools exception handling](https://www.w3schools.com/js/js_errors.asp)
