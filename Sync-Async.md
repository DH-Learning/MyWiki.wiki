# Synchronous (Sync)  
* Execution is sequential.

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

