# JavaScript
JavaScript is a cross-platform and Object-Oriented programming language. It can run both on client and server sides. On client side, we can manipulate the browser elements and the DOM. On server side we can use it to interact with databases and serve user requests.

### DataTypes
We have primarily eight datatypes. Out of them seven are primitive datatypes and the other is Object.  
**Primitive Datatypes**
1. Boolean
2. null
3. undefined
4. Number
5. String
6. BigInt
7. Symbol

```js
const myHero = {
 "name": "Peter Parker",
  "age": 20,
  "isSuperMan": false,
  "fans": 99999999999999999999999999n,
  "height": 5.8,
  "randomProperty": undefined,
  "randomProperty2": null,
  "uid": Symbol("Peter Parker")
}

for(key in myHero) {
  const value = myHero[key];
  console.log(value, "\ttype:", typeof value);
}
````

##### Boolean
Boolean datatype represent a logical value;
* `true`
* `false`

```js
let value = 1;
console.log(Boolean(value));
value = -2;
console.log(Boolean(value));
value = 0;
console.log(Boolean(value));
console.log();

value = "0";
console.log(Boolean(value));
value = ""
console.log(Boolean(value));
console.log();

value = [];
console.log(Boolean(value));
value = {};
console.log(Boolean(value));
let value2;
console.log(Boolean(value2));
````

### null
`null` represts a reference for invalid or non-existing object or memory address. During DOM manipulations and regex matching we may encounter `null` when no output is returned.

```js
let myNull = null;
console.log(typeof myNull);
// object
````

### undefined
`undefined` is a primitive value that is automatically assigned to declared variables and formal arguements of a function which don't have an actual parameter.

```js
let myName;
console.log(myName);

function myFunction(myVar) {
  console.log(myVar);
}

myFunction();
myFunction("I don't know surfing.")
```

##### Number
Number datatype is a double precision 64 bit floating point. It includes both integer and floating point numbers.
```js
let seasons = 3;
console.log(typeof seasons);
let watchTime = 48.65;
console.log(typeof watchTime);
let delta = NaN;
console.log(typeof delta);
let mini = Infinity;
console.log(typeof mini);
let max = -Infinity;
console.log(typeof max);
```

##### BigInt
`BigInt` is used to declare only integers and the range of BigInt is very large. We declare a BigInt value by appending n at the last of the integer.

```js
let myNumber = 123n;
console.log(typeof myNumber);
console.log(myNumber == 123 ? true : false);
console.log(myNumber === 123 ? true : false
console.log(myNumber+3);
console.log(myNumber+BigInt(3));
````

##### String
String is primitive value which is a collection of characters. String class is a wrapper around string value.

```js
const movie = "DoomsDay";
console.log(typeof movie);
const myHero = new String("Iron Man");
console.log(typeof myHero);
const myVar = "This is \"fine\"."
console.log(myVar);
console.log("string" == new String("string") ? true : false);
console.log("string" === new String("string") ? true : false);
```

##### Symbol 
Symbol is a primitive datatype that represents a unique ID. Each Symbol value created with the Symbol() function is always unique, even though the descriptive data provided in the string is same. Symbol value is not a hash. It is a unique ID counter in the browser.

```js
const symbol1 = Symbol("symbol");
const symbol2 = Symbol("symbol");

console.log(symbol1, typeof symbol1);
console.log(symbol1 == symbol2 ? true : false);
console.log(symbol1 === symbol2 ? true : false);
```


### Scopes in JavaScript
* Global Scope - Default scope for the code running in a script.
* Module Scope - Default scope for the code running in a module.
* Block Scope - Scope created using a pair of curly braces `{}`.
* Function Scope - Scope created by a function.

**Scope** of a variable is the region where the variable is visible and accessible and the time of the variable. It resolves naming conflicts by determining the visibility and lifetime of the variables.

```js
let num = 100;

console.log(num);

function myFun1() {
  num += 100;
}

myFun1();
console.log(num);

function myFun2() {
  let num = 300;
  console.log(num);
}
myFun2();
console.log(num);

{
  const myName = "Naveen Moyya";
  console.log(myName);
}
// console.log(myName);

let num = 30;

function testFun(num) {
  num += 10;
  console.log(num);
}

testFun(50);
console.log(num);
testFun(num); // pass by value
console.log(num)

function myFun() {
  var resistance = 2;
  console.log(resistance);
}

myFun();
console.log(resistance); // resistance - function scoped

{
  var voltage = 120;
  console.log(voltage);
}
console.log(voltage);

{
  let power = 35;
  console.log(power);
}
console.log(power);
```

### let, var, const
These JavaScript keywords are used to declare the variables. `var` is the older version of declaring the variables. `let` and `const` are new version of variable declaration defined in ES6.

**Differences**
`var`
* Global scoped
* hoisted as undefined
* can be accessed anywhere
* supports redeclaration and reintialization.
`let`
* Block scoped
* Hoisted without any value
* Cannot be accessed before declaration.
* Supports only reintialization
`const`
* Block scoped
* Hoisted without any value
* Cannot be accessed before declaration.
* Doesn't supprot redeclaration or reintialization.

```js
var director = "Rajamouli";
console.log(director);
var director = "Nitesh Tiwari";
console.log(director);

let director = "Rajamouli";
console.log(director);
director = "Prashanth Neel";
console.log(director)
let director = "Nitesh Tiwari";
console.log(director);

const PI = 3.14;
console.log(PI);
PI = 4.14;
console.log(PI);

const moviesWatched = ["Batha", "RRR", "Barfi"];
moviesWatched.push("Rockstar");
console.log(moviesWatched);

moviesWatched = ["Kumbalangi Nights", "Inthi Ninna Preethiya"];
console.log(moviesWatched);
```

### Why we should not use var
Since `var` is a global scoped it can be modified anywhere from the code. Which makes the `var` variables vulnerable to use. `var` supports redeclaration which may give unexpected results. 

* `var` is not block scoped.
* `var` supports redeclaration
* Hoisting can be confusing
* Problems with loops and closures
```js
for (var i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);
    }, 1000);
}

for (let i = 0; i < 3; i++) {
    setTimeout(() => {
        console.log(i);
    }, 1000);
}
```

### why using global variables is bad
* Global variable can be modified anywhere from the code.
* Naming conflicts
* Makes testing difficult
* Hard to maintain


### Truthy and falsy values
In JavaScript, every value can be evaluated as true(truthiness) or false(falsiness) in boolean contexts. 

**Truthy values** are the values which evaluates to true when used in boolean context.
* Non-zero numbers: 42, -1, 3.14
* Non-empty strings: "hello", "0", " "
* Objects and arrays: {}, []
* Functions: function() {}
* Dates: new Date()
* Symbols: Symbol()
* BigInt values other than 0n: 10n

**Falsy values** are the values which evaluates to false when used in boolean context.
* false
* 0 (and -0)
* 0n (BigInt zero)
* "" (empty string)
* null
* undefined
* NaN
* document.all (used for backward compatibility)

### Function Hoisting
Hoisting is a mechanism where the JavaScript engine takes the declaration of the variables and functions to the start of the program. It makes the variables(`var` type) and functions accessible anywhere in the code.

```js
console.log(add(2, 3));

function add(num1, num2) {
  return num1+num2;
}
```

### What happens when a function does not have a return statement?
It returns undefined.

```js
console.log(add(2, 3));

function add(num1, num2) {
  console.log(num1+num2);
}
```

### Different ways of declaring a function
1. Using the `function` keyword
```js
function greetPresident() {
  console.log("Good morning, Honorable President.");
}
```
2. Declaring as arrow functions.
```js
const add = (num1, num2) => {
  return num1+num2;
}

const add2 = (num1, num2) => num1+num2;

const double = num => num*2;

console.log(add(2,3));
console.log(add2(4,5));
console.log(double(8));
```

### Pass by reference and Pass by value
In **pass by value** we pass the values to the function. This means the formal arguments in the function takes the values from the input. They point towards the value instead the input variables. Primitive variables are passed as values.

```js
function add10(num) {
  num += 10;
  return num;
}

let num = 10;
console.log(add10(num));
console.log(num);
```

In this example, we can see that the variable `num` has been passed as a value. Any changes made in the outer functions will not affect the actual input variables.

In **pass by reference** the address of the input variable will be passed to the formal argument instead of the value of the input variable. Any changes made in the function call will affect the input variables. Non-primitive datatypes like Array and Object are passed as reference to a function.

```js
function addCountry(user, country) {
  user["country"] = country;
}

user = {
  name: "Naveen",
  age: 28,
  isGame: false,
}

console.log(user);

addCountry(user, "India");
console.log(user);
```

In this example we can see the user object has been updated due to the function call.


### Types of loops
* Basic `for` loop
```js
for(let i = 1; i <= 10; i += 2) {
  console.log(i);
}
```

* for..in
For in loop is used to iterate over the keys of an object.
```js
const myObject = {
  name: "Janaki",
  age: 45,
  isMarried: true,
  city: "Kanpur"
}

for(let key in myObject) {
  console.log(key);
}
```

* for..of
For of loop is used to iterate over the values of an array.
```js
const myObject = {
  name: "Janaki",
  age: 45,
  isMarried: true,
  city: "Kanpur"
}

for(let value of Object.values(myObject)) {
  console.log(value);
}
```

* while loop
While is used when we want to run a set of instructions until a condition is true. It is used in server and game loops.
```js
let num = 1;

while(num <= 10) {
  console.log(num);
  num += 1;
}
```

* do-while loop
Do while loop is an exit control loop. The code block in the do while loop is guaranteed to execute once.
```js
num = 11;
do {
  console.log(num);
} while(num <= 10);
```

### Searching mdn (mozilla developer network)
* Open [MDN](https://developer.mozilla.org/en-US/)
* In header we can find different topics and subjects(Like HTML, CSS, JavaScript).
* Click on them to select the relevant topic
* We can use the search button to find a topic quickly.
* Once you're in a topic you can use the left side filter bar to view a particular section.
* Or you can do a `ctrl+f` to search a relevant subsection.

### References
* [MDN Datatypes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types)
* [w3schools strings](https://www.w3schools.com/js/js_strings.asp)
* [FreeCodeCamp let, var, const](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)
* [GFG Truthy and Falsy values](https://www.geeksforgeeks.org/javascript/explain-the-concept-of-truthy-falsy-values-in-javascript/)
* [Function declarations](https://dmitripavlutin.com/6-ways-to-declare-javascript-functions/)
* [GFG pass by value and pass by reference](https://www.geeksforgeeks.org/javascript/pass-by-value-and-pass-by-reference-in-javascript/)
* [MDN loops and jump statements](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)
