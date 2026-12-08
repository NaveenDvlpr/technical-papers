# Different utility methods
## Arrays
Array is a collection of values. These values can be heterogeneous not like native arrays in C, C++. The values in the array are positioned index-wise. This means that the first value is at index 0, second value is at 1, and so on.

Since arrays can have heterogeneous values, arrays can nest arrays and objects.
#### Basics:
```js
const myArr = [12, "Hari", {"country": "India", "isGamer": true}, [1, 2, [3,4]]];
console.log(myArr);
```
#### Array.pop()
Array.pop() is a mutating method. It removes the last element from the array and returns the deleted element. We can only remove the last element from the array using pop().

```js
const myNumbers = [1];

console.log(myNumbers.pop());
console.log(myNumbers);
console.log(myNumbers.pop());
console.log(myNumbers);

// 1
// []
// undefined
// []
```

#### Array.push()
The Array.push() method is used to insert one or more values at the end of the array. It is a mutating method and returns the new length of the array.

```js
const numbers = [1, 2, 3, 4];
console.log(numbers.push(5));
console.log(numbers);
console.log(numbers.push(6,7));
console.log(numbers);
const numbers2 = [8,9];
console.log(numbers.push(...numbers2));
console.log(numbers);
```

#### Array.concat()
The Array.concat() method is used to concat arrays and elements to a single array. This method is a non-mutating method. The output array is returned in this method.

```js
const nums = [1,2,3,4];
const moreNums = [5,6,7];
const moreMoreNums = [8,9,10]
const allNums = nums.concat(moreNums, moreMoreNums, 11, 12, 13, 14);
console.log(nums);
console.log(moreNums);
console.log(allNums);
```
#### Array.slice(start, end)
The Array.slice() method is used to get a continuous subsection of an array. It is a non-mutating method. It accepts the first indes of the subsection and the last index of the subsection and returns the required sub-section. 

```js
const nums = [1, 2, 3, 4];
console.log(nums.slice(1, 3)); // 2nd and 3rd
console.log(nums.slice(-2, -1)); // last second element
```

#### Array.splice(start, deleteCount, newitem1, newitem2, ...)
The Array.splice is a mutating array method. Using this method we can remove, replace, or add new elements to an array.
```js
const nums = [1, 2, 3, 4, 5];
console.log(nums);
nums.splice(1, 0, 6); // Adding element
console.log(nums);
nums.splice(2,1,7); // Replacing element
console.log(nums);
nums.splice(0, 3, 101, 102, 103); // Replacing and adding elements
console.log(nums);
nums.splice(0, 2); // Deleting elements
console.log(nums);
```

#### Array.join(seperator)
The Array.join() method is used to join the stringified values in an array to a single array. This method only stringifies simple arrays. Objects in the array are marked as object.

```js
const arr = [123, "Prasanthi", {name: "Prasanti", age: 24}, [], {}, null, undefined, NaN];
console.log(arr.join("-"));
// 123-Prasanthi-[object Object]--[object Object]---NaN
```

#### Array.flat(depth)
The Array.flat() method is used to get the elements from an array of a specified depth. By default the depth is 1.
```js
const nums = [1,2,[3,[4,[5,[6]]]]];
console.log(nums.flat(0)); // input array
console.log(nums.flat());
console.log(nums.flat(2));
console.log(nums.flat(Infinity));
```
#### Array.flatMap()
The Array.flatMap() method is a combination of map and flat of depth 1. 
```js
const nums = [1,2,[3,[4,[5,[6]]]]];
console.log(nums.flatMap((num) => num));
//[ 1, 2, 3, [ 4, [ 5, [Array] ] ] ]
```
#### Array.find()
The array.find() method is used to find the first element passing a condition provided in the callback function. It is a non-mutating function.
```js
const nums = [8,31,4,313,3,33];
console.log(nums.find((num) => {
  return num > 100;
}))
```

#### Array.indexOf(element)
The Array.indexOf() method is used to find the first occurrence of an element in an array. This is a non-mutating method returns -1 when the element is not found in the array.
```js
const nums = [8,31,4,33,3,33];
console.log(nums.indexOf(33)); // 3
console.log(nums.indexOf(100)) // -1
```

#### Array.includes(element)
The includes() method is used to determine whether an element exists an array. If element exists then returns true. If not, returns false.
```js
const nums = [8,31,4,33,3,33];
console.log(nums.includes(33)); // true
console.log(nums.includes(100)) // false
```

#### Array.findIndex(cb)
The Array.findIndex() method is similar to find() method but it returns the index of the element matched for the condition provided in the callback function.
```js
const nums = [1, 2,  3, 4];
console.log(nums.findIndex((num) => {
  return num == 2;
}))
```

#### Array.forEach
The forEach() method is used to iterate over each element in the array and a callback function is executed on the individual element. This function does not mutates the array and returns undefined.
```js
const nums = [1, 2,  3, 4];
console.log(nums.forEach((num) => {
  num *= 2;
  num += 2;
  console.log(num);
}));

console.log(nums);
```
#### Array.filter()
The filter() method is used to filter a set of elements from the array using the callback function. It does not mutates the array. If no satisfying element exists it returns empty array.
 ```js
 const nums = [1, 2,  3, 4];
 const evens = nums.filter(num => {
   return num%2 == 0;
 })
 
 console.log(nums);
 console.log(evens);
 ```
#### Array.map()
The map() functions execustes a callback function on individual element in the array. It returns an array of the outputs obtained from each iteration.
```js
const nums = [1, 2,  3, 4];
const triples = nums.map(num => {
  return num*3;
})

console.log(nums);
console.log(triples);
```

#### Array.reduce((element, accumulator)=>{}, startingValue)
The reduce() method is used to reduce te array into a single meaningful value by applying the callback funcion to each element in the array and globally sotring the value in the accumulator. By default if the starting value of the accumulator is not mentinoed the first element is taken as the initial value of the accumulator. There is no problem if the default value is a number. But when the output is an array or an object the starting value should be mentioned.
```js
const nums = [1, 2,  3, 4];
const cummulativeProduct = nums.reduce((num, product) => {
  return num*product;
});

console.log(cummulativeProduct);
````
#### Array.sort()
The sort() method is used to sort the elements in the array. Sorting happens in place and it returns the reference to the same array. By default sort() function sorts the elements in a lexicographical manner. We can specify the sorting rules in a callback function. Use toSorted() for a non-mutating sort().
```js
let nums = [4,3,2,11,1];
nums.sort()
console.log(nums); // [ 1, 11, 2, 3, 4 ]
nums.sort((num1, num2) => {
  return num1-num2;
})
console.log(nums); 
nums = [4,3,2,11,1];
nums.sort((num1, num2) => {
  return num2-num1;
})
console.log(nums); 
nums = [4,3,2,11,1,3,5,67,89,76,34,56,2,11];
nums.sort((num1, num2) => {
  if(num2%2) return 1;
  else return -1;
})

console.log(nums);
```

#### Array methods chaining
We can chain the array method to meaningful results.
```js

nums = [4,3,2,11,1,3,5,67,89,76,34,56,2,11];
console.log(nums.toSorted((num1, num2) => {
  return num1-num2;
}).map(num => {
  return num*2;
}).filter(num => {
  return num%4 === 0;
}).findIndex(num => {
  return num == 68;
}));
```

### References
[MDN Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
