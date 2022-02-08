*  HTML to define the content of web pages

*  CSS to specify the layout of web pages

*  JavaScript to program the behavior of web pages

* promise: The Promise object represents the eventual completion (or failure) of an asynchronous operation, and its resulting value.    
A Promise is in one of these states:   
pending: initial state, neither fulfilled nor rejected.  
fulfilled: meaning that the operation completed successfully.  
rejected: meaning that the operation failed.  
将异步过程转化成promise对象     
对象有3种状态    
通过.then注册状态的回调   
已完成的状态能触发回调   
As the Promise.prototype.then() and Promise.prototype.catch() methods return promises, they can be chained.   
* Data Type  
![js-datatype](images/jsdatatype.png)  
primitive also has Symbol. 
if object, it's by reference.
* prototype:
help class contructor functions.
## OOP and functional programming.  
### Object Oriented Programming is a language model that is organized around objects rather than actions and data rather than logic.     
[four principles and examples for oop](https://medium.com/@benjaminpjacobs/the-four-principle-of-object-oriented-programming-f78600f62608)  
**Encapsulation**: It helps in hiding the irrelevant data from a user and prevents the user from unauthorized access.  
Like a hood for a car. We have defined a simple Person class. We encapsulate the data(first name, last name, age) and the functions needed for that data(getter methods for names and a format method for date) inside the class. We have packaged all relevant information together and only the methods within that package can directly manipulate that information.       
**Abstraction**: It helps in letting the useful information or relevant data to a user, which increases the efficiency of the program and make the things simple.   
No longer do we have to call “first_name” and “last_name” on our person instance but rather can simply ask the object who it is or how old it is.           
**Inheritance**: It helps in inheriting the methods, functions, properties, and fields of a base class in the derived class.  
If we go back to our Person class and add a new class, Child, that inherits from Person we can illustrate this point. give child an instance named "Jane"; Jane can tell you who she is and how old she is, but she can also tell you what grade she is in. We are able to extend the functionality of a child class without duplicating all the code from the parent. It makes our code reusable and keeps us from repeating ourselves.         
**Polymorphism( many(poly) forms(morph).)** : It helps in doing one task in many ways with the help of overloading and overriding which is also known as compile-time and run-time polymorphism respectively.   
one of the fundamentally useful aspects of this principle is that affecting or overriding a method in the child class does not change that same method in the parent class.   
### Functional programming (also called FP) is a way of thinking about software construction by creating pure functions.     
[Functional Programming vs OOP](https://www.educba.com/functional-programming-vs-oop/)   

1. this    
call: The first parameter in call() method sets the "this" value, which is the object, on which the function is invoked upon. The rest of the parameters are the arguments to the actual function.     
`//Demo with javascript .call()`  
`var obj = {name:"Niladri"};`   
`var greeting = function(a,b,c){`   
    `return "welcome "+this.name+" to "+a+" "+b+" in "+c;`   
`};`   
`console.log(greeting.call(obj,"Newtown","KOLKATA","WB"));`     
`// returns output as welcome Niladri to Newtown KOLKATA in WB  `   
apply:  first parameter in apply() method sets the "this" value. the second parameter of the apply() method accepts the arguments to the actual function as an array.   
`var args = ["Newtown","KOLKATA","WB"];`  
`console.log(greeting.apply(obj,args));`   
bind: The first parameter to the bind() method sets the value of "this" in the target function when the bound function is called. The rest of the parameters following the first parameter in bind() method are passed as arguments which are prepended to the arguments provided to the bound function when invoking the target function.
`var obj = {name:"Niladri"};`    
`var greeting = function(a,b,c){`    
    `return "welcome "+this.name+" to "+a+" "+b+" in "+c;`   
`};`   
`//creates a bound function that has same body and parameters `   
`var bound = greeting.bind(obj); `   
`console.dir(bound); ///returns a function`   
`console.log("Output using .bind() below ");`   
`console.log(bound("Newtown","KOLKATA","WB")); ` 
used on a function, You can use call() / apply() to invoke the function immediately. bind() returns a bound function that, when executed later,  

1. What is coercion in JavaScript  
Type coercion is the process of converting value from one type to another (such as string to number, object to boolean, and so on).   
1. What is Scope in JavaScript  
function scope (local)： Variables declared within a JavaScript function, become LOCAL to the function.   
block scope： A block scope is the area within if, switch conditions or for and while loops. Generally speaking, whenever you see {curly brackets}, it is a block.
1. Explain equality in JavaScript     
The equality operator converts the operands if they are not of the same type, then applies strict comparison.  
`1    ==  1         // true`  
`'1'  ==  1         // true`   
`1    == '1'        // true`  
`0    == false      // true`  
`0    == null       // false`   
`var object1 = {'key': 'value'}, object2 = {'key': 'value'}; `   
`object1.key == object2.key //true`  
`0    == undefined  // false`   
`null == undefined  // true`   
The identity operator returns true if the operands are strictly equal (see above) with no type conversion. 
`3 === 3   // true`   
`3 === '3' // false`   
`var object1 = {'key': 'value'}, object2 = {'key': 'value'};`   
`object1 === object2 //false `   
1. Null / Undefined / Not defined in JavaScript   
**Null**: reserved keyword in javascript. Null essentially represents a non-existent or an empty value. `let v = null;`  
**undefined**: Whenever we declare a variable without assigning any value to it, javascript implicitly assigns its value as undefined. (出现了但没有赋值)  `var v;`  
**Not defined**: A not defined is a variable which is not declared at a given point of time with declaration keyword like var, let or const. (在用之前没有declare)  `s = v + 5;`  
1. What is strict mode in JavaScript    
The statement “use strict”; instructs the browser to use the Strict mode, which is a reduced and safer feature set of JavaScript.   The purpose of "use strict" is to indicate that the code should be executed in "strict mode".With strict mode, you can not, for example, use undeclared variables.
1. What is a Polyfill  
A polyfill is a piece of code (usually JavaScript on the Web) used to provide modern functionality on older browsers that do not natively support it.   
1. Var / let / const  
var: hoisting, function scope.   logging a variable before it was declared (you get undefined)   
hoisting: In JavaScript, variables are initialized with the value of undefined when they are created.     
let: could be reassigned, block scope.     
const:  once you’ve assigned a value to a variable using const, you can’t reassign it to a new value, block scope.   
1. Explain event bubbling and how one may prevent it.    
Event Bubbling is the event starts from the deepest element or target element to its parents, then all its ancestors which are on the way to bottom to top. At present, all the modern browsers have event bubbling as the default way of event flow. If you want to stop the event bubbling, this can be achieved by the use of the event.stopPropagation() method.  
event capturing: from window to bottom;    
event delegation:  The whole idea behind event delegation is that instead of listening for a change on the inputs directly, we should look for an HTML element that is going to be on the page when the page initially loads.  
1. How to empty an array in JavaScript    
`A = [1,2,3,4];`  
`A = []; A.length = 0 A.splice(0,A.length)`   
1. How to check if an object is an array   
`Array.isArray(obj)`
1. How would you use a closure to create a private counter  
A JavaScript closure is when an inner function has access to its outer enclosing function's variables and properties.    
You can create a function within an outer function (a closure) that allows you to update a private variable but the variable wouldn't be accessible from outside the function without the use of a helper function.   
[3 common JavaScript closure questions](https://coderbyte.com/algorithm/3-common-javascript-closure-questions)       
` function Counter(){`    
     `var counter = 0;`   
     `return {`   
         `addOne : function(){`   
             `counter++;`   
         `},`   
         `subOne: function(){`   
             `counter--;`   
         `},`    
         `getCounter:function(){`   
             `return counter;`   
         `}`   
     `}`   
`}`    
`var counter = Counter();`  
`counter.addOne();`  
`counter.addOne();`  
`console.log(counter.getCounter()); `   

1. Callback function example      
      >A callback function is a function passed into another function as an argument, which is then invoked inside the outer function to complete some kind of routine or action.   promise argument is a callback function.     
1. How to iterating over object properties and array items?     
for...in  
Array.prototype.forEach()   
`array.forEach(function(currentValue, index, arr), thisValue) `             
Array.prototype.map(callback, [thisValue]): creates a new array with the results of calling a function for every array element.    
`array.map(function(currentValue, index, arr), thisValue) `     
Array.prototype.filter(callback, [thisValue]): The filter() method creates an array filled with all array elements that pass a test (provided as a function). The output array contains only those input elements for which callback returns true.        
`array.filter(function(currentValue, index, arr), thisValue)`   
1. Why we need to avoid touching global scope and how to avoid it.
It’s harder to read the code and reason about it when variables seem to appear.   
Anyone can update a global variable from any point in the program at any time.  
It’s probable that you'll encounter global variable name clashes.    
1. DOM event DOMContentLoaded   
[DOM event](https://www.w3schools.com/jsref/dom_obj_event.asp)  
The lifecycle of an HTML page has three important events:     
DOMContentLoaded – the browser fully loaded HTML, and the DOM tree is built, but external resources like pictures <img> and stylesheets may be not yet loaded.   
load – not only HTML is loaded, but also all the external resources: images, styles etc.   
beforeunload/unload – the user is leaving the page. we can check if the user saved the changes and ask them whether they really want to leave.        
`document.addEventListener('DOMContentLoaded', (event) => {`   
    `console.log('DOM fully loaded and parsed');`   
`}); `   
1. Deep Copy in js     
A shallow copy successfully copies primitive types like numbers and strings, but any object reference will not be recursively copied, but instead the new, copied object will reference the same object.  (spread operator)   
1. ES5 vs ES6   
ES6 Features:   
Arrows: These are a function which is described by the ‘=>’ syntax   
Objects: Object literals are used to support the prototype assignments.   
Classes: ES6 classes can be easily implemented over the prototype based object oriented pattern   
Destructing: It allows binding pattern which is based primarily on the pattern matching.  
String interpolation   
Default   
Spread  
Module Loaders   
Weak set   
Map  
New Library  
Promises   
Proxies   
1. Rest operator vs spread operator
 spread operator(...):   
`var arr1 = [0, 1, 2];`  
`var arr2 = [3, 4, 5];`   
`arr1 = [...arr1, ...arr2];`   
rest operator: The rest parameter syntax allows us to represent an indefinite number of arguments as an array.  
`function sum(...theArgs) {`   
  `return theArgs.reduce((previous, current) => {`   
    `return previous + current;`   
  `});`   
`}`   
`console.log(sum(1, 2, 3));`  
`// expected output: 6`   
`console.log(sum(1, 2, 3, 4));`   
`// expected output: 10`   
1. What is high order function  and what is currying?    
Higher-order functions either take other functions as arguments or return them as results.  Higher-order functions allow partial applications or currying. This technique applies a function to its arguments one at a time, as each application returning a new function which accepts the next argument.  
 `function foo(){`      
     `var a = 5;`   
     `return function(){`   
         `console.log(a);`   
     `};`   
 `}`   
 `foo()();  // currrrying`  
1. Add(5)(10)(8) // return 23
`function myAdd(...a){`   
    `return function(...b){`   
        `return function(...c){`   
            `add = [...a, ...b, ...c];`   
            `sum = add.reduce((a, b)=> a + b , 0);`   
            `console.log(sum);`   
        `}`   
    `}`   
`}`   
`myAdd(5)(6)(5); // output: 16`   
`myAdd(5, 5)(6, 4, 5)(5, 5);`       