Asynchronicity vs Synchronous

Async: Multiple things happen at the same time
Sync: Things happen one at a time

* A thread is " another running program whose execution may be interleaved with other programs by the operating system."

## Callbacks
______________
One solution to async programming that speeds up a function that is otherwise performing slowly is to give the function an extra argument -> callback function. 

"The action is started and when it finishes, the callback function is called with the result."

## What the heck is an event loop?

JS is a single threaded run time. It can only do one thing at a time. The call stack pushes and pops things off the top which is how the compiler knows where its at and what to read next. Blocking is code that is slow ie image processing, 100000000 iterations etc. The browser cannot render anything when it is blocked and to handle that JS uses asynchronous callbacks. 

### How do asyn callback work? 
-> <strong> Concurency & the Event Loop </strong>
You can make calls to the web APIs, which deal with the callbacks and make the language mulit-threaded even though you can't actually access those threads directly. For example setTimeOut is dealt with by the webapi not JS. When a webapi is done the call back gets pushed onto the task queue. If the stack is empty the event loop looks to the task queue and pushes the callback onto the stack and where the call back gets resolved and popped off. 

Callbacks sent to the webapis are really cool because it allows the rest of the code to run while the callback is being processed in the browser.  