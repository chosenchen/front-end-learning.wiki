get function name.    
`function functionName() {`    
    `console.log( arguments.callee.name );`    
`}`    
`functionName();`    

class:
`class Person{`
    `constructor(name, gender){`
        `this.name = name;`
        `this.gender = gender;`
        `this.say = function(){`
            `console.log("In Constructor");`
            `console.log(this.name, this.gender);`
        `}`
    `}`

    `say() {`
        `console.log(this.name, this.gender);`
        `console.log(`The person's name is: ${this.name}`);`
    `}`

`}`

`// constructor function`
`function Person(name, gender){`
    `this.name = name;`
    `this.gender = gender;`
    `this.say = function(){`
        `console.log("In Constructor");`
        `console.log(this.name, this.gender);`
    `}`
`}`
`Person.prototype.say = function(){`
    `console.log(this.name, this.gender);`
`}`

`let p= new Person("partrick", "male");`
`console.log(p);`
`p.say();`