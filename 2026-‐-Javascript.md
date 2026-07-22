# Javascript
### Marketing questions:
#### what's prototype?
Every JavaScript object has an internal hidden property called prototype, that points to another object. When you try to access a property or a method on an object, JavaScript follows a specific lookup path:
1. It looks for the property directly on the current object.
1. If it is not found, it moves up to the object's prototype.
1. It repeats this search up the prototype chain until it finds the property.
1. If it reaches the end of the chain (null), it returns undefined

### Topic sheet:
#### 1. JavaScript equality: == vs ===
 "==" checks the equality after the type coercion, === check the equality without type coercion

#### 2. null vs undefined semantics
undefined means a variable exists but not been assigned and null means the developer intentionally assigned nothing

#### 3. var vs let vs const, scope, hoisting
var is function scope
let and const are block scope 
all hoisted, but var is initialized with undefined, others not.

#### 4.regular function vs arrow function, this binding
regular function get this from how they are called. Can be used as object method. hoisted, can be called before it's been defined.
Arrow function get this from the outer scope. no hoisted, only variable is hoisted.

#### 5.call / apply / bind
bind → Return a new function with this permanently bound<br>
call → Invoke a function immediately, passing arguments one by one<br>
apply → Invoke a function immediately, passing arguments as an array<br>

`fn.call(thisArg, arg1, arg2)`<br>
`fn.apply(thisArg, [arg1, arg2])`<br>
`const newFn = fn.bind(thisArg, arg1, arg2)`<br>


#### 6.lexical scope, closure, memory implications
* lexical scope: In JavaScript, an inner function always has access to the variables declared in its outer (parent) function, but the reverse is not true
* closure: The inner function can access variables from the outer function, this creates closure.
* memory implications(leak): occurs when an inner function maintains a live reference to variables in its parent scope, preventing the JavaScript garbage collector from freeing that memory even after the parent function has finished executing.

#### 7.higher-order function, pure function, currying
* high-order function: either takes another function as argument or return another function. 
* Pure function: always give same output for same input.
* currying: converting a multi-argument function into nested single argument functions

#### 8.callback hell, promise-based refactor
callback hell: mean many nested callbacks, making async code hard to read and maintain

#### 9.Promise basics, async/await, then/catch
async/await and then/catch are ways to handle asynchronous operations with Promises in JavaScript， avoid callback hell, then/catch chainable, async/await makes promise read like synchronize code.

#### 10.Promise concurrency: Promise.all, allSettled, race
* promise.all: run multiple promise in parallel and reject if any promise fails
* Promise.allSettled also waits for all of them but doesn't fail early, it just tells use which ones passed and which failed. 
* Promise.race just returns whichever one finishes first, success or failed

#### 11. sequential vs parallel async execution
* Sequential async execution means async tasks run one after another. The next task waits for the previous task to finish before it starts.
* Parallel async execution means multiple async tasks are started at the same time, so they can run together. 

#### 12.JavaScript event loop model
is the mechanism that allows JavaScript to handle asynchronous operations while still being single-threaded. 
1. Execute call stack, synchronize code
2. When stack is empty:
   - run ALL microtasks, Promise callbacks (.then/.catch/.finally), async/await continuations
3. Run ONE macrotasks, setTimeout, setInterval, DOM events
4. Repeat

#### 13.browser events: bubbling, capturing, delegation, propagation
* Event Bubbling (default): The event starts at the specific target element and bubbles up to the outermost ancestor (e.g., window or document).If you want to stop the event bubbling, this can be achieved by the use of the event.stopPropagation() method.
* Event Capturing: The event starts at the outermost ancestor and trickles down to the specific target element
* Event delegation: is a JavaScript design pattern used to manage events efficiently by attaching a single event listener to a parent element instead of adding separate listeners to multiple individual child elements. It relies entirely on event bubbling, a process where an event triggered on a child element propagates (bubbles) up through its ancestors in the DOM tree.
* Event propagation: is how an event (like click, keydown, submit) travels through the DOM tree.

#### 14. object / array shallow copy vs deep copy
* A shallow copy duplicates only the top-level structure of an object or array, meaning nested objects or arrays still share the exact same memory references as the original. 
* A deep copy fully clones the entire data structure recursively, creating completely independent copies of all nested values

#### 15.deep equality vs reference equality
* Reference equality checks whether two variables point to the exact same object in memory.
* Deep equality checks whether two objects have the same values inside, even if they are different objects in memory.

#### 16.prototype chain, prototypal inheritance
The prototype chain is the lookup path JavaScript uses when trying to find a property or method. If the object does not have it, JavaScript looks at its prototype, then that prototype’s prototype, and keeps going until it finds it or reaches null. Prototypal inheritance is how objects inherit properties and methods from another object through the prototype chain.

#### 17. instance methods vs prototype methods vs static methods
* An instance method is created for every object, so each instance owns its own copy. 
* A prototype method is shared by all instances through the prototype chain, making it much more memory efficient and the preferred choice for behaviors shared by all objects. Array.prototype.push
* A static method belongs to the constructor or class itself rather than any instance, so it's called as Class.method() and is typically used for utility functions or factory methods, like Array.isArray() or Object.keys()

#### 18.Object vs Array vs Map vs Set
* An object stores data as key-value pairs. It is good for representing one entity with properties, like a user or product.
* An array stores an ordered list of values using numeric indexes. It is good when order matters or when you need to loop through items.
* A Map also stores key-value pairs, but it is better when you need frequent adding, deleting, or looking up keys, and the keys can be any type, not just strings.
* A Set stores unique values only. It is good when you want to remove duplicates or check if a value already exists.


