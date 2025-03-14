01. What are the three states of a `Promise`?
> A Promise represents the eventual result of an async operation, allowing handlers for success or failure. It lets async methods return values like sync ones, providing the result later.

> A Promise can be in one of three states,
> 1. Pending: Initial state; operation in progress.
> 2. Fulfilled: Operation succeeded; Promise has a resolved value.
> 3. Rejected: Operation failed; Promise has an error reason.


02. How does the `async` keyword affect a function's return value?
> The async keyword is used to declare an asynchronous function. It automatically wraps the function's return value in a Promise. If the function returns a non-Promise value, it is implicitly converted into a resolved Promise.


03. Explain the purpose of the `await` keyword.
> The await keyword is used inside an async function to pause its execution until a Promise is resolved or rejected. It allows you to write asynchronous code in a synchronous style, making it easier to read and maintain.


04. What is a callback function and how is it used in asynchronous operations?
> A callback function is a function you pass as an argument to another function, and it gets called later. In tasks like waiting for an API response, reading a file, or setting a timer, callbacks are used to handle the result once the task is done.

> Example: Using a callback with setTimeout or fetch to run some code after the task finishes.


05. Describe the role of the event loop in JavaScript.
> The Event Loop in JavaScript is a mechanism that enables non-blocking, asynchronous behavior. It continuously checks if the main thread is free. If it is, the Event Loop takes the next task from the Callback Queue and pushes it to the Call Stack for execution.

> Synchronous Code Runs First,
> Any immediate code (like console.log) runs right away on the Call Stack.

> Asynchronous Tasks Are Delegated,
> Tasks like setTimeout, fetch, or DOM events are sent to Web APIs (browser features) to be handled in the background.

> Callbacks Wait in the Queue,
> When an async task finishes, its callback is added to the Callback Queue.

> Event Loop Checks the Stack,
> If the Call Stack is empty, the Event Loop takes the first callback from the Queue and pushes it to the Stack to run.


06. Write a function called `delayedGreeting` that takes a name as an argument and logs a greeting message to the console after a 2-second delay using `setTimeout`. Use a callback function to achieve this.

> function delayedGreeting(name, callback) {
>     setTimeout(() => {
>         callback(`Hello, ${name}!`);
>     }, 2000);
> }

> delayedGreeting("John", console.log);

