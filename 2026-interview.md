# Javascript
#### 1. JavaScript equality: == vs ===
 "==" checks the equality after the type coercion, === check the equality without type coercion

#### 2. null vs undefined semantics
undefined means a variable exists but not been assigned and null means the developer intentionally assigned nothing

#### 3. var vs let vs const, scope, hoisting
var is function scope while let and const are block scope, all hoisted, but var is initialized with undefined, others not.

#### 4.regular function vs arrow function, this binding
regular function get this from how they are called. Arrow function get this from the outer scope

#### 5.call / apply / bind
call, apply, and bind are all related to controlling the this keyword in JavaScript. call and apply are similar because they both immediately call the function with a specific this value. The difference is that call passes arguments one by one, while apply passes arguments as an array. bind does not call the function immediately. Instead, it creates a new function with this already bound.

#### 6.lexical scope, closure, memory implications
lexical scope: a function can access variable based on where the function is written not where it's called

#### 7.higher-order function, pure function, currying
high-order function: either takes another function as argument or return another function. 
Pure function: always five same output for same input.
currying: converting a multi-argument function into nested single argument functions

#### 8.callback hell, promise-based refactor
callback hell: mean many nested callbacks, making async code hard to read and maintain

#### 9.Promise basics, async/await, then/catch
async/await and then/catch are ways to handle asynchronous operations with Promises in JavaScript， avoid callback hell, then/catch chainable, async/await makes promise read like synchronize code.

#### 10.Promise concurrency: Promise.all, allSettled, race
promise.all: run multiple promise in parallel and reject if any promise fails



# React