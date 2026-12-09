# Asynchronous Javascript

#### How JS executes the code?
Javascript is a single-threaded language. JS engine maintains a call stack to run the program. Programs written are run sequentially. By default, JS is synchronous. However, with the help of callback and microtask queues it achieves asynchronicity in execution.

#### What is diff between Sync & Async ?
In synchronous programming the code is executed sequentially. If an operation is taking more time the other operations wait for it to finish so that they can execute.
In asynchronous programming, certain operations can be initiated without blocking the execution of subsequent JavaScript statements. The host environment handles these operations and schedules their callbacks or continuations when appropriate. The event loop coordinates their execution when the JavaScript execution thread is available.

#### What are the ways to make the code Async?
We can handle asynchronous operations using callbacks, Promises, and async/await. Promises provide a mechanism for representing eventual results, while async/await provides cleaner syntax for working with Promises.

#### What are Web Browser APIs?
Browser APIs are the tools exists in browsers which can be used to achieve some specific useful tasks.
* DOM
* console
* Fetch
* Timer
* Bluetooth
* Location

#### What is event loop?
An event loop manages the execution of asynchronous JavaScript code. The event loop constants monitors the availability of the call stack. If the call stack is available, it pushes the programs in ready state from the micro task queue and the callback queue into the call stack. Event loop prioritizes micro-task queue more than task queue.

#### What is a callback hell ?
A call back function is a function passed as a parameter to another function. In asynchronous JS, we pass callback functions such that will be executed once a known event is happened. 

A callback hell is a pyramid like structure we can see when the callback functions inherently have callback functions to execute.

#### What is inversion of control in callbacks?
Inversion of Control (IoC) in callbacks means handing over control of your function's execution to another function or system.

#### What is a Promise ?
A Promise is an object representing the eventual completion or failure of an asynchronous operation. It provides a standardized mechanism to handle the result or error of that operation.

#### How to create a new promise ?
We can create a promise object with new operator on the Promise constructor. The promise constructor accepts a callback function which has two parameters(resolve, reject).

#### What are different states of a Promise -pending, fulfilled, rejected
* pending - when a promise is created or waiting for the end result
* fulfilled - when a promise has been resolved
* rejected - when a promise has been rejected

#### How to consume an existing promise ?
We can use .then() and .catch() method to retrieve the result or error contains in the promise.

#### Promise Chaining
When we have a series of promises, connecting promises in such a way that the execution of operation guarantees that it parent operations are fulfilled successfully.

#### How to chain promises using .then
Promise chaining is achieved by returning a value or another Promise from a .then() callback. The next .then() receives the resolved value of the previous Promise. If a Promise is returned, the next .then() waits for it to settle.
```js
promise1
    .then((message) => {
        console.log(message);
        return promise2;
    })
    .then((message) => {
        console.log(message);
    });```


#### How to handle errors in a promise chain using .catch
The .catch() accepts an error value or object as arguement using this object we can handle the error.

#### finally block in a promise chain
The finally block is executed when the promise is in settled state(fulfilled or rejected). This block is called for cleanup and will be executed no matter any outcome of the promise. The finally is written at the end of the promise chain.

```js
const promise1 = new Promise((resolve, reject) => {
  resolve("Success1");
});

const promise2 = new Promise((resolve, reject) => {
  resolve("Success2");
});

promise1.then((message) => {
  console.log(message);
  return promise2;
}).then((message) => {
  console.log(message);
}).finally(() => {
  console.log("Program finished.");
});
```

#### What happens when an Error gets thrown inside .then when there is a .catch
In promise chain when we encounter in an intermediate then() block. The execution of then() chain will be terminated and the control goes to catch block to handle the error.

```js
const promise1 = new Promise((resolve, reject) => {
  resolve("Success1");
});

const promise2 = new Promise((resolve, reject) => {
  reject("Failed");
})


const promise3 = new Promise((resolve, reject) => {
  resolve("Success2");
});


promise1.then((message) => {
  console.log(message);
  return promise2;
}).then((message) => {
  console.log(message);
  return promise3;
}).then((message) => {
  console.log(message);
}).catch((err) => {
  console.log(err);
});
```

#### What happens when an Error gets thrown inside .then when there is no .catch
If a Promise rejection has no rejection handler, it becomes an unhandled rejection.

#### Why must .catch be placed towards the end of the promise chain?-
If we mention the .catch in between the promise chain any rejection occured above the catch block will be handled by the catch but after the execution of the catch block the chain will continue without any issue.
```js
const promise1 = new Promise((resolve, reject) => {
  resolve("Success1");
});

const promise2 = new Promise((resolve, reject) => {
  reject("Failed");
})


const promise3 = new Promise((resolve, reject) => {
  resolve("Success2");
});

const promise4 = new Promise((resolve, reject) => {
  resolve("Success3");
})


promise1.then((message) => {
  console.log(message);
  return promise2;
}).then((message) => {
  console.log(message);
  return promise3;
}).catch((err) => {
  console.log(err);
  return promise4;
}).then((message) => {
  console.log(message);
})```
#### How to consume multiple promises by chaining?
We can return the next promise in the current promise then block which will result in multiple promise chaining.

#### How to consume multiple promises by Promise.all?
The Promise.all() methods accepts an iterable of promises. It returns a single promise. If all the promises are resolved it resolves a list of all resolved values. If any promise fails it returns failed promise.

```js
const promise1 = new Promise((resolve, reject) => {
  resolve("Success1");
});

const promise2 = new Promise((resolve, reject) => {
  reject("Failed");
})


const promise3 = new Promise((resolve, reject) => {
  resolve("Success2");
});

const promise4 = new Promise((resolve, reject) => {
  resolve("Success3");
})


Promise.all([promise1, promise2, promise4])
        .then((values) => {
          for(let value of values) {
            console.log(value);
          }
        }).catch((err) => {
          console.log(err);
        });
```

#### How to do error handling when using promises?
While using the promise objects we can use .catch to handle the errors. .finally can be used to execute a code even though we encounter an error or not.

#### Why is error handling the most important part of using a promise?
Asynchronous operations can fail for several reasons, including network failures, invalid input, unavailable resources, and unexpected exceptions. Proper error handling ensures failures are handled gracefully instead of becoming unhandled rejections or causing unexpected application behaviour.

#### How to promisify an asynchronous callbacks based function - eg. setTimeout, fs.readFile
We can wrap the asynchronous code in the resolve() block. If there is any error encountered we can fail the promise from the reject block.

#### Promise.resolve
Promise.resolve() that returns a fulfilled Promise with the given value, or adopts the state of a Promise/thenable supplied to it.

#### Promise.reject
Promise.reject() returns an already-rejected Promise.

#### Promise.allSettled
The Promise.allSettled accepts an iterable of promises. It returns a single promise. The returned promise is fulfilled when all the input promises are settled. 

#### Promise.any
The Promise.any() accepts an iterable of promises. It returns a single promise. If any input promise is resolved then the output promise is fulfilled with the resolved message. If all promises are failed it rejects with an AggregateError containing the rejection reasons in its errors property.

#### Promise.race
The Promise.rac() takes a list of promises as input. It return a single promise. The output promise is settled with the stated of the first promise settled.

### References
[MDN Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
