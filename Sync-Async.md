# Synchronous (Sync)  
* Execution is sequential

* Each step waits for the previous one to complete before moving on.

* Blocking: If one task takes time (like a long loop or heavy computation), it blocks the entire program.  
```
console.log('Start');

function greet() {
    console.log('Hello');
}

greet();

console.log('End');
```
Output:
```
Start  
Hello  
End
``` 


# Asynchronous (Async)
* Does not wait for the previous operation to finish.

* Can handle multiple tasks at the same time without blocking the program.

* Uses callbacks, promises, async/await to manage these operations.

* Common in operations like API calls, timers, reading files, etc.

Example:
```
console.log('Start');

setTimeout(() => {
    console.log('Hello after 2 seconds');
}, 2000);

console.log('End');
```
Output:
```
Start
End
Hello after 2 seconds
```

##  Modern Async Tools in JS:
* Callback Functions – Old style

* Promises – Cleaner

* async/await – Most modern and readable way


## Summary:
* Sync = "Finish this before moving on."

* Async = "Start this, but don’t wait for it. Continue with other work."


# Callback
A callback in JavaScript is a function passed as an argument to another function, which is then executed later (either immediately, after some time, or after some operation completes).

It’s a key concept in asynchronous JavaScript, but callbacks can also be used in synchronous scenarios.

Simple Definition:
👉 A callback is a function you give to another function, to be "called back" later.

Example:
```
function greetUser(name, callback) {
    console.log('Hi ' + name);
    callback();
}

function sayBye() {
    console.log('Goodbye!');
}

greetUser('Dileep', sayBye);

```
Output:
```
Hi Dileep
Goodbye!
```
Here, sayBye is passed as a callback and is executed after greetUser prints the greeting.

✅ Example 2: Callback with Asynchronous Code
```
console.log('Start');

setTimeout(function() {
    console.log('This runs after 2 seconds');
}, 2000);

console.log('End');
```
🡪 Output:
```
Start
End
This runs after 2 seconds
```
setTimeout takes a callback function that gets executed after a delay without blocking the rest of the program.

✅ Example 3: Callback for API Simulation
```
function fetchData(callback) {
    setTimeout(() => {
        console.log('Data fetched');
        callback(); // Callback runs after fetching
    }, 2000);
}

fetchData(() => {
    console.log('Processing fetched data...');
});
```
🡪 Output:
```
Data fetched
Processing fetched data...
```
🔍 Why Callbacks Matter:
Used for asynchronous tasks (like API calls, reading files, timers).  

Help control the flow of code execution.

Enable reusability and modularity.

⚡ Common Callback Issues:
Callback Hell: When callbacks are nested too deeply, making code hard to read.
```
doTask1(() => {
    doTask2(() => {
        doTask3(() => {
            console.log('All tasks done');
        });
    });
});
```
Solution: Promises or async/await make this cleaner.


# Promise:
Video link: https://youtu.be/d3jXofmQm44?t=2076   

A Promise in JavaScript is a built-in object that represents the eventual completion (or failure) of an asynchronous operation and its resulting value.

### Why Promises?
JavaScript is single-threaded. For async tasks like fetching data, we can't wait (block the thread), so Promises help handle asynchronous operations in a clean and manageable way—especially to avoid callback hell.

### States of a Promise
A Promise has three states:

* Pending – Initial state, not fulfilled or rejected.

* Fulfilled – Operation completed successfully.

* Rejected – Operation failed.

### Creating a Promise
```
const myPromise = new Promise((resolve, reject) => {
  // async task
  const success = true;
  if (success) {
    resolve("Operation successful");
  } else {
    reject("Something went wrong");
  }
});
```
### Using a Promise
```
myPromise
  .then((result) => {
    console.log(result); // if resolved
  })
  .catch((error) => {
    console.error(error); // if rejected
  });
```
_Note: if the promise returns reject then promise.then() will not get executed. if it returns resolve then .catch will not get executed._

### Real-world Example
```
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve("Data fetched");
    }, 1000);
  });
}

fetchData()
  .then(data => console.log(data))     // "Data fetched"
  .catch(error => console.error(error));
```

### Promise Chaining
You can chain .then() calls:
```
fetchData()
  .then(data => {
    console.log(data);
    return "Next step";
  })
  .then(step => {
    console.log(step);
  });
```

### Summary
* A Promise is like a placeholder for a value that will arrive later.

* It helps you write cleaner async code.

* Used with .then(), .catch() or with async/await (a more modern syntax built on top of Promises).


# Async-Await
Video link: https://youtu.be/d3jXofmQm44?t=4040

Async-Await in JavaScript is a modern way to work with asynchronous operations like fetching data from an API, reading files, or waiting for timers. It’s built on top of Promises and allows you to write asynchronous code that looks and behaves more like synchronous code, making it easier to read and debug.

### What is async?
* The async keyword is used to define a function that always returns a Promise.

* Inside an async function, you can use await to pause the execution until a Promise is resolved.
```
async function fetchData() {
  return "Hello";
}

fetchData().then(console.log); // Output: "Hello"
```

### What is await?
* The await keyword can only be used inside async functions.

* It waits for a Promise to resolve or reject before moving to the next line.

```
async function fetchData() {
  const response = await fetch("https://api.example.com/data");
  const data = await response.json();
  console.log(data);
}
```

### Benefits of Async-Await
* Cleaner syntax than .then() chaining.
* Easier error handling using try...catch.
* Looks synchronous but is non-blocking.

### Example with Error Handling
```
async function getUserData() {
  try {
    const response = await fetch("https://api.example.com/user");
    const user = await response.json();
    console.log(user);
  } catch (error) {
    console.error("Error fetching user:", error);
  }
}
```

# IIFE
IIFE stands for Immediately Invoked Function Expression.

It's a function that:

* Is defined and immediately executed.
* Has its own scope, meaning variables inside it don’t affect the outside code.

```
(function () {
  // code inside IIFE
  console.log("IIFE runs immediately");
})();
```
Or with arrow fucntion
```
(() => {
  console.log("Arrow IIFE runs immediately");
})();
```

### Why IIFE with Async-Await?
Before top-level await was supported in JavaScript (which now works in modern environments/modules), you could not use await outside an async function.

That’s where IIFE helps.

Problem:
```
// ❌ SyntaxError: await is only valid in async functions
const response = await fetch("https://api.example.com/data");
```
Solution using Async IIFE:
```
(async function () {
  const response = await fetch("https://api.example.com/data");
  const data = await response.json();
  console.log(data);
})();
```
* he IIFE is marked async, so you can use await inside.

* The code runs immediately, simulating a top-level async context.