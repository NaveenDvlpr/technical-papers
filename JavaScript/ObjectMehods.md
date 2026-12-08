# Object methods
An object in JavaScript is a data structure which stores key-value pairs. Objects can have their own member functions.

#### Object.assign(target, source)
* mutating method
* assigns the enumerable values of an object to the object.
* returns the modified object
```js
const obj1 = {
  "a": 1,
  "b": 2
}

const obj2 = {
  "b": 3,
  "c": 4
}

const returnedObj = Object.assign(obj1, obj2);
console.log(returnedObj);
console.log(obj1);
console.log(obj1 === returnedObj);
```

#### Object.create()
* creates a new object using the existing object as a prototype
```js
const user = {
  name: "Naveen",
  age: 28
}

const demoUser = Object.create(user);
console.log(user);
demoUser.key = "dfaldjlajdf";
console.log(demoUser);

// { name: 'Naveen', age: 28 }
// { key: 'dfaldjlajdf' }
```


#### Object.defineProperties()
* defines new or existing properties on an object
* returns the object

```js
const object = {};

Object.defineProperties(object, {
  property1: {
    value: 42,
    writable: false,
  },
  property2: {},
});

object.property1 = 50;

console.log(object.property1);
```

#### Object.defineProperty()
* similar to defineProperties but modifies or add one property
* Object.defineProperty(objec, key, value)

#### Object.entries()
* returns an array of give object key-value pairs.

```js
const obj = {
  a: 1,
  b: [2, 3],
  c: {d: 4}
}

console.log(Object.entries(obj))
// [ [ 'a', 1 ], [ 'b', [ 2, 3 ] ], [ 'c', { d: 4 } ] ]
```

#### Object.freeze()
* this method makes the object freeze
* we can no longer add, or modify properties of the object
* The prototype of the object cannot be changes as well.
```js
const user = {
  name: "Naveen",
  isMale: true
}

Object.freeze(user);
user.name = "Praveen";
console.log(user);
// { name: 'Naveen', isMale: true }
```

#### Object.fromEntries()
* transforms a list of key-value pairs to an object.
```js
const data = [
  ["name", "Naveen"],
  ["age", 28]
];

const user = Object.fromEntries(data);

console.log(user);
```

#### Object.getOwnPropertyDescriptor()
* gives description of an object property as an object(mutable).
```js
const object = {
  foo: 42,
};

const descriptor = Object.getOwnPropertyDescriptor(object, "foo");
console.log(descriptor);
// { value: 42, writable: true, enumerable: true, configurable: true }
```

#### Object.getOwnPropertyDescriptors()
* gives description object of all own properties of the passed object.
```js
const object = {
  foo: 42,
  faa: "foo"
};

const descriptors = Object.getOwnPropertyDescriptors(object);
console.log(descriptors);
```

#### Object.getOwnPropertyNames()
* returns all the (visible) properties of the object.
```js
const object = {
  foo: 42,
  faa: "foo",
  symbol: Symbol("symbol")
};

const properties = Object.getOwnPropertyNames(object);
console.log(properties);
```

#### Object.getOwnPropertySymbols()
* returns all Symbol properties found directly on the object.

#### Object.getPrototypeOf()
* returns the prototype property value of the object.

#### Object.groupBy()
* groups the values in an iterable as per the string values returned from the callback function.
```js
const numbers = [1, 2, 3, 4, 5, 6];

const result = Object.groupBy(numbers, (number) => {
  if(number%3 == 1) {
    return "Remainder 1";
  } else if(number%3 == 2) {
    return "Remainder 2";
  } else {
    return "Remainder 0";
  }
});

console.log(Object.values(result));
```

#### Object.hasOwn(property)
* returns true if the property is marked as own property
* else returns false

#### Object.is()
* determines whether two values are the same values.

#### Object.isExtensible()
* determines whether an object is extensible or not.
```js
const user = {
  name: "Kavitha",
  age: 13
}

console.log(Object.isExtensible(user));
Object.freeze(user);
console.log(Object.isExtensible(user));
```

#### Object.isFrozen()
* determines whether an object is frozen.

#### Object.isSealed()
* determines whether an object is sealed.

#### Object.keys()
* returns enumerable with keys as strings.

#### Object.preventExtensions()
* prevents adding of new properties to the object
* prevents changing of the prototype

#### Object.seal()
* prevents extension
* prevents deletion of the properties
* prevents prototype change
* properties enumerability and configurability cannot be changed

#### Object.setPrototypeOf()
* used to set prototype of one object to another object.

#### Object.values()
* returns the enumerable string key-value pair values as an array.

Common Object Instance Methods
#### hasOwnProperty()
* returns a boolean value indicating whether property is an own property.

#### isPrototypeOf()
* checks whether an object exists in the prototype chain of other object.

#### propertyIsEnumerable()
* confirms whether a property is enumerable or not.

#### toLocaleString()
* returns a locale specific string of an object.
#### toString()
* returns the string version of an object.
```js
const user = {
  name: "Kavitha",
  age: 13
}

console.log(user.toString());
// [object Object]
```

#### valueOf()
* converts `this` value to an object.
* helps for type conversion.

### References
[MDN Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
