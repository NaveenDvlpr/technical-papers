# Multiple Promises Consumption & Error Handling in Promises

### How to Consume Multiple Promises by Chaining
* We can consume mutliple promises as a chain by returning the promise result of an intermediate operation in each then block. 
* This way of consumption is sequential which means that the actions need to be performed are ordered.
* Promise adoption - If you resolve a promise with another promise, the outer promise waits for the inner promise and adopts its eventual state.

**Example**
```js
const getUserData = (userId) => {
  console.log("Reading user data...");
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (userId > 0) {
          resolve({ id: userId, name: "John Doe", age: 25 });
      } else {
        reject(new Error("Invalid userId"));
      }
    }, 2000);
  });
}


const processUserData = (user) => {
  console.log("Processing data...");
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (user) {
        resolve(`Welcome! ${user.name}! Your age is ${user.age}.`);
      } else {
        reject(new Error("User not defined"));
      }
    }, 1000);
  })
}

const saveMessage = (message) => {
  console.log("Saving message to DB...");
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (message) {
        resolve(`Message "${message}" saved succesfully.`);
      } else {
        reject(new Error("Empty message."));
      }
    }, 1000);
  })
}

getUserData(1).then((user) => {
  return processUserData(user);
}).then((message) => {
  return saveMessage(message);
}).then((res) => {
  console.log(res);
}).catch((err) => {
  console.error(err);
})
```


### How to Consume Multiple Promises Using Promise.all()
If we have more than one async operations which are independant of each other. It is better to use the Promise.all(). Promise.all() observes the promises you pass to it. The asynchronous operations generally start when those promises are created, not when Promise.all() is called. Parallel execution time is lesser than sequential execution.
* Accepts an iterable of promises
* Results an promise
* Rejects if any single input promise gets rejected. The reject reason will be copied.
* The fulfillment values are in the order of the promises passed, regardless of completion order. 

```js
const getStudentDetails = (classId) => {
  console.log("Fetching students details...");
    return new Promise((resolve, reject) => {
        if(classId < 0) {
            reject(new Error("Invalid Class"))
        } else {
          setTimeout(() => {
            resolve(`class${classId} students details.`);
          }, 3000);
        }
    })
}

const getTeacherDetails = (classId) => {
  console.log("Fetching teachers details...");
  return new Promise((resolve, reject) => {
    if (classId < 0) {
      reject(new Error("Invalid Class"))
    } else {
      setTimeout(() => {
        resolve(`class${classId} teachers details.`);
      }, 2000);
    }
  });
}

const sequentialRetrieval = (classId) => {
  console.time();
  let allData = "";
  getStudentDetails(classId).then((studentsData) => {
    allData += studentsData;
    return getTeacherDetails(classId);
  }).then((teacherData) => {
    allData += teacherData;
    return allData;
  }).then((allData) => {
    console.log(allData);
   }).catch((err) => {
    console.error(err);
  }).finally(() => {
    console.timeEnd();
  })
}

const parallelRetrieval = (classId) => {
  console.time();
  const studentsData = getStudentDetails(classId);
  const teacherData = getTeacherDetails(classId);

  Promise.all([studentsData, teacherData]).then((allData) => {
    for (let data of allData) {
      console.log(data);
    }
  }).catch((err) => {
    console.error(err);
  }).finally(() => {
     console.timeEnd();
  })
}

sequentialRetrieval(3);
//parallelRetrieval(3);
```

### How to Handle Errors When Using Promises
* It is recommended to throw the error as a new Error object when the promise fails.
* We can handle the error thrown by a rejected promise using .catch().
* .catch() returns a promise as well.
* We can go for another route or operation if we encounter an error in a specific route.
* We can throw an error in .catch() block. This is called error propagation.

```js
Promise.reject(new Error("Fuel empty..."))
  .catch((err) => {
    throw new Error("System crashing...")
  }).catch((err) => {
    console.log(err.message);
  })

getUserData(-1).then((user) => {
  return processUserData(user);
}).catch((err) => {
  console.error(err);
  return getUserData(1);
}).then((user) => {
  return processUserData(user);
}).then((message) => {
  return saveMessage(message);
}).then((res) => {
  console.log(res);
}).catch((err) => {
  console.error(err);
})


```

### References
[MDN Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
