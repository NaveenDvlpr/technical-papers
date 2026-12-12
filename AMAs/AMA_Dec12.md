# AMA - Dec-12-2026
### Kummari Amaresh: What is the difference between Promise and async/await in JavaScript?
1. .then() handles fulfillment, while .catch() handles rejection.
2. async/await doesn't replace Promises. It provides syntax for working with Promises.
3. An async function always returns a Promise, even if you return an ordinary value.
4. You can use try/catch to handle errors when using await.
5. An async function is still a function; async changes its execution and return semantics.
```js
function greet(name) {
  return new Promise((resolve, reject) => {
    if(name == "Naveen") {
      resolve("Good morning, Naveen.");
    } else {
      reject("I can only greet, Naveen");
    }
  })
}

async function greet2(name) {
  if(name == "Naveen") {
      return "Good morning, Naveen.";
    } else {
      throw new Error("I can only greet, Naveen");
  }
}

const message = greet("Naveen");
message.then((data) => {
  console.log(data);
}).catch((err) => {
  console.error(err);
});


try {
  const message2 = await greet2("Praveen");
  console.log(message2);
} catch(err) {
   console.error(err);
}
```


### Kuppireddy Sivashankara Reddy: Difference between DOM and CSSOM
* DOM - A tree representation of HTML elements.
* DOM doesn't inclue the styling of the elements.
* CSSOM - A tree representation of styling of the elements.

### Manish Nalumachu: What is the difference between return and print in Python?
* print is used to output a value to the standard output device.
* `return` is used to return a value from a function.

### Masarpu Jyothish: What is the Symbol datatype in JavaScript
* It is a primitive datatype.
* The value passed in a Symbol constructor is associated with a unique counter value.
* Two symbols declared with same value are different.

### Mohd Saad Shaikh: What is the difference between .catch() and .finally() in JavaScript?
* .catch() is used to handle an error occured in a promise chain before it.
* .finally() is used to execute code that is independent of the promise result. 

### Mudrakola Sai Pavan: What is a Promise in JavaScript and what are its different states?
* It is like a real world promise. It can be resolved or rejected.
* States(pending, fulfilled, rejected).

### Neha Sunil Magadum: What is the Render Tree and how is it created?
* Render tree is a structure consituting the visible nodes of the webpage.
* It is formed by the combination of DOM and CSSOM.
* The render tree represents the elements and associated styles relevant to rendering.

### Palepu Veerababu: What is the DOM and how does it work?
* DOM - Document Object Model
* It is tree like representation of HTML elements in a webpage.
* The root element is HTML element.
* HTML element has childs HEAD and BODY elements and so on.
* Browser uses HTML parser to conver the HTML document to DOM.

### Parameswaran R: What is the difference between static methods and instance methods in JavaScript?
* Static methods are the class methods.
* We have to reference static methods by using the class name.
* Instance methods are methods available on instances, typically through the class's prototype.

### Pavan Kumar: What is the Fetch API in JavaScript and how does it work?
* Fetch API is an interface to make HTTP requests.
* It provides a modern alternative to XMLHttpRequest.
* It returns a promise and asynchronous.

### Raghu B S: Difference between getElementById() and querySelector()?
* We can select an element by id using getElementById()
* We can use querySelector to select the first element matching a `CSS selector` string.

### Shakthivel: What is event handling in JavaScript? What are the different ways to handle events?
* Event handling is manipulating our application behaviour accordig to the events hapenned in the browser.
* We can add event listenters inline, or using DOM properties, or by addEventListener() method.

### Sunkara Prasanth: What is the Event Loop in JavaScript
* Event loop is a part of JavaScript runtime environment.
* It continously monitors the call stack, task queue, and micro task queues.
* Call stack executes the code synchronously.
* Whenever the call stack is empty, event loop check the available tasks from task queue and micro task queues.
* It pushes the available actions to call stack priortizing the micro task queue first.

### Varad Rajesh Barbhai: What is lexical scope in JavaScript
* Lexical scope means variable accessibility is determined by where functions and blocks are written in the source code, rather than where they are called.
