get function name. 
```   
function functionName() {    
    console.log( arguments.callee.name );    
}    
functionName(); 
```   

class or constructor function:
```
class Person{
    constructor(name, gender){
        this.name = name;
        this.gender = gender;
        this.say = function(){
            console.log("In Constructor");
            console.log(this.name, this.gender);
        }
    }

    say() {
        console.log(this.name, this.gender);
        console.log(`The person's name is: ${this.name}`);
    }

}

// constructor function
function Person(name, gender){
    this.name = name;
    this.gender = gender;
    this.say = function(){
        console.log("In Constructor");
        console.log(this.name, this.gender);
    }
}
Person.prototype.say = function(){
    console.log(this.name, this.gender);
}

let p= new Person("partrick", "male");
console.log(p);
p.say();
```

### AJAX = Asynchronous JavaScript And XML.
AJAX just uses a combination of:    
A browser built-in XMLHttpRequest object (to request data from a web server)   
JavaScript and HTML DOM (to display or use the data)   
```
var xhttp = new XMLHttpRequest();
    xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
           // Typical action to be performed when the document is ready:
           console.log(xhttp.response);
        }
    };
    xhttp.open("GET", "https://jsonplaceholder.typicode.com/todos/1", true);
    xhttp.send();
```

### three way to do async:
1. callback
```  
var res;

function getDataA(cb){
    var xhttp = new XMLHttpRequest();
    xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
           // Typical action to be performed when the document is ready:
           console.log(JSON.parse(xhttp.response)));
           cb();
        }
    };
    xhttp.open("GET", "https://jsonplaceholder.typicode.com/todos/1", true);
    xhttp.send();
}

function getDataB(cb){
    var xhttp = new XMLHttpRequest();
    xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
           // Typical action to be performed when the document is ready:
           cb(xhttp.response);         
        }
    };
    xhttp.open("GET", "https://jsonplaceholder.typicode.com/todos/2", true);
    xhttp.send();
}

function useData(res){
    console.log("useData");
    console.log(res);
}

getDataA(()=>getDataB(useData));
```
1. promise   
将异步过程转化成promise对象  
对象有3种状态 
pending: initial state, neither fulfilled nor rejected.
fulfilled: meaning that the operation completed successfully.
rejected: meaning that the operation failed. 
通过.then注册状态的回调  
已完成的状态能触发回调  
```
function getDataA(cb){
    var xhttp = new XMLHttpRequest();
    xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
           // Typical action to be performed when the document is ready:
           cb(JSON.parse(xhttp.response));
        }
    };
    xhttp.open("GET", "https://jsonplaceholder.typicode.com/todos/1", true);
    xhttp.send();
}

function getDataB(cb){
    var xhttp = new XMLHttpRequest();
    xhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
           // Typical action to be performed when the document is ready:
           cb(JSON.parse(xhttp.response));         
        }
    };
    xhttp.open("GET", "https://jsonplaceholder.typicode.com/todos/2", true);
    xhttp.send();
}

let p = new Promise((resolve, reject)=>{
    getDataA(resolve)
}).then(val => {
    consolo.log(val);
    new Promise((resolve, reject)=>{
        getDataB(resolve)
    }).then(data => {
        console.log(data);
    });
});
```
自己构造promise
```
class MyPromise{
    constructor(callBack){
        this.value = undefined;
        this.status = 'pending';
        this.thenCallBackList =[];
        callBack(this.resolve.bind(this), this.reject.bind(this));       
    }

    resolve(val){
        this.status = "resolved";
        this.val = val;
        this.thenCallBackList.forEach(cb =>{
            cb(this.val);
        })
    }
    reject(){
        this.status = "rejected";
    }
    then(callBackThen){
        this.thenCallBackList.push(callBackThen);
        return this
    } 
}
```
`JSON.parse(string) return object;`
`JSON.stringify(obj) return string;`
1. async/await
await must use inside async function
```
async function showAvatar() {

  // read our JSON
  let response = await fetch('/article/promise-chaining/user.json');
  let user = await response.json();

  // read github user
  let githubResponse = await fetch(`https://api.github.com/users/${user.name}`);
  let githubUser = await githubResponse.json();

  // show the avatar
  let img = document.createElement('img');
  img.src = githubUser.avatar_url;
  img.className = "promise-avatar-example";
  document.body.append(img);

  // wait 3 seconds
  await new Promise((resolve, reject) => setTimeout(resolve, 3000));

  img.remove();

  return githubUser;
}

showAvatar();
```
```
async function getData(){
    let response = await fetch("https://jsonplaceholder.typicode.com/posts");
    let user = await response.json();
    return user;
}

getData().then(data => {
    console.log(data);
}
)
```
using fetch method we can also get the data and it is the real data. do not need to resolve, but 3 methods above could handle all the async(like setTimeout()), fetch can only handle data request.
```
fetch("https://jsonplaceholder.typicode.com/todos/1")
    .then(response => response.json())
    .then(json => {
        console.log(json); // return real data type: object
    });
```