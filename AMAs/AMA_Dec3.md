# AMA - Dec-3-2026

### Kiran B L: difference between "background-size: contain" and "background-size: cover"
* `background: cover` scales the image as larges as possible to cover the entire container. Different aspect ratio can result cropping of the image.
* `background: contain` scales the image to the largest size such that the entire image is visible. Different aspect ration can leave empty spaces in the container.
 
### Kummari Amaresh: different way to declare a variable in JavaScript
* Using `var`, global scoped.
* Using `let` and `const`, block scoped.

### Kuppireddy Sivashankara Reddy: what are the different data types in JavaScript
* String
* Number
* Boolean
* BigInt
* null
* undefined
* Symbol

### Manish Nalumachu: difference between ".py" and ".pyy"
* py -> standard python file extension.
* PyPy -> A JIT-compiled alternative to the standard CPython interpreter. Used for competitive programming using Python,

### Masarpu Jyothish: how to show an error in JavaScript
* Using error method of the console object.
```js
console.error("Fuel empty....")
```

### Mohd Saad Shaikh: how to access specific index value and last value in JavaScript object
```js
let numbers = [1,2,3,4]
console.log(numbers[1]);
// console.log(numbers[-1]); invalid

// We can access the array from right using at function.
console.log(numbers.at(-1))
```

### Mudrakola Sai Pavan: use of filter() in JavaScript
* filter() function is used to select elements from a list upon a condition.
```js
let numbers = [1, 2, 3, 4]
let evens = numbers.filter(number => number%2 == 0)
console.log(evens)
```

### Neha Sunil Magadum: give some Example for higher order functions in JavaScript
* map()
* reduce()
* filter()

### Palepu Veerababu: Difference between "map" and "filter"
* map() applies a set of instruction of changes to the elements in the array and returns the new array with changes.
* filter() function is used to select elements from a list upon a condition.
```js
let numbers = [1, 2, 3, 4]

let doubles = numbers.map(number => number*2)
let evens = numbers.filter(number => number % 2 == 0)

console.log(doubles)
console.log(evens)
```

### Parameswaran R: what is hoisting in JavaScript
* Hoisting is JavaScript's behavior of processing declarations before executing the code in their scope.
* Functions declared with function keyword and var variables support hoisting.

### Pavan Kumar: what is callback function
* A callback is a function passed to another function to be invoked by that function.

### Raghu B S: what is NaN
* NaN means Not-a-Number. It represents an invalid numeric result.
* JS results a NaN value when we try to do abnormal operations on numbers. (dividing a string with a number)
### Shakthivel: what is undefined in JavaScript
* `undefined` is a datatype.
* Used to specify a variable does not have any defined data.

### Sunkara Prasanth: what is "setTimeout()" in JavaScript
* setTimeout() is used to execute a block of code or a function after some specified time.

### Varad Rajesh Barbhai: can we pass array as an argument
* Yes, we can.
