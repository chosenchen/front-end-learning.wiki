1. angular CLI (command line interface)
1. SPA single page application  
Single page applications are an app that works inside a browser and do not need page reloading during usage. There are many examples of SPAs around the net that you use every day, such as Google, Gmail, Maps, Facebook, Twitter or GitHub etc.  
1. performance tuning   
In a nutshell, SQL performance tuning consists of making queries of a relation database run as fast as possible. As you'll see in this post, SQL performance tuning is not a single tool or technique. Rather, it's a set of practices that makes uses of a wide array of techniques, tools, and processes.    
1. minification
Minification is the process of minimizing code and markup in your web pages and script files. It's one of the main methods used to reduce load times and bandwidth usage on websites. Minification dramatically improves site speed and accessibility, directly translating into a better user experience.   
1. bundling
>Bundling and minification are two techniques you can use in ASP.NET 4.5 to improve request load time. Bundling and minification improves load time by reducing the number of requests to the server and reducing the size of requested assets (such as CSS and JavaScript.)
[Bundling and minification](https://docs.microsoft.com/en-us/aspnet/mvc/overview/performance/bundling-and-minification)
1. typescript  
The main benefit of Typescript is that it offers the ability to add static types to your Javascript code. Javascript is a dynamically typed language, which is one of its best or one of its worst features, depending on who you ask. Static typing allows you to catch errors earlier in the debugging process.   
1. compilation and transpilation
Compiler: is an umbrella term to describe a program that takes source code written in one language and produce a (or many) output file in some other language. In practice we mostly use this term to describe a compiler such as gcc which takes in C code as input and produces a binary executable (machine code) as output.   
readable code to machine code;  
Transpilers are also known as source-to-source compilers. So in essence they are a subset of compilers which take in a source code file and convert it to another source code file in some other language or a different version of the same language. The ouput is generally understandable by a human. This output still has to go through a compiler or interpreter to be able to run on the machine. 
high level language to another high level language.  
1. bootstrap(verb.)
start, initiate;
1. Module
1. S.O.L.I.D 
S - Single-responsiblity principle  
O - Open-closed principle  
L - Liskov substitution principle  
I - Interface segregation principle  
D - Dependency Inversion Principle  
[solid](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design)  
1. Environment
1. how do you organize your application?
Domain based.

1. CORS, SQL injection, XSS<br>
***Cross-Origin Resource Sharing (CORS)*** is a mechanism that uses additional HTTP headers to tell browsers to give a web application running at one origin, access to selected resources from a different origin.<br>
For security reasons, browsers restrict cross-origin HTTP requests initiated from scripts. For example, XMLHttpRequest and the Fetch API follow the same-origin policy. This means that a web application using those APIs can only request resources from the same origin the application was loaded from, unless the response from other origins includes the right CORS headers.<br>
***SQL injection*** is a code injection technique that might destroy your database. it usually occurs when you ask a user for input, like their username/userid, and instead of a name/id, the user gives you an SQL statement that you will unknowingly run on your database. <br>
***Cross-Site Scripting (XSS)*** attacks are a type of injection, in which malicious scripts are injected into otherwise benign and trusted websites. XSS attacks occur when an attacker uses a web application to send malicious code, generally in the form of a browser side script, to a different end user.<br>
