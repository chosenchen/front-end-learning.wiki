Javascript framework for creating dynamic web apps;<br>
component based `<nav>`<br>
written with TypeScript <br>
Angular is a typescript-based front end framework. It is used for building applications for web/mobile/desktop. It provides all solutions for front end problems such as router, HttpClient. We can also use observables to transfer data inside the application, which helps handle the complete logic.

long-term support: google support angular, Microsoft support typescript and rxjs.

Follow up: The difference between angular and react?
React is a Library, angular is a framework. 
Angular has the highest learning curve, good at complex projects.
React used for some projects, easy to learn and build.


ng new app-name<br>
cd app-name<br>
ng serve<br>
ng generate component component-name <br>

### TypeScript
superset of JavaScript, created by Microsoft<br>
very similar to javascript, with a few additions:<br>
types; classes; and many other features, and compiles to plain JavaScript. <br>

types can be added to variables, functions, properties. It help developer know what type of the data the variable is  or what the APIs expect.
cannot change the type of a variable.
![compare](images/component.png)

ng-content: display the content you write in a component tag.<br>
data binding: from the template to the component and from the component to the template.<br>
date flow into view:<br>
string interpolation: `{{title}}`<br>
property binding: `<input [required] = 'expression'>`<br>
event binding<br>

two way binding:
`<input [(ngModel)] = "ninjia.name">`

traverse object property in order:<br>
`<th *ngFor = "let item of posts[0] | keyvalue: 0">{{item.key}}</th>`

# FAQ on Angular: 

1. What are Route Guards in Angular?<br>
The Angular router’s navigation guards allow to grant or remove access to certain parts of the navigation. Another route guard, the CanDeactivate guard, even allows you to prevent a user from accidentally leaving a component with unsaved changes.

1. What is a module in angular, and what does it contain?  
In Angular, a **module** is a mechanism to group components, directives, pipes and services that are related, in such a way that can be combined with other modules to create an application. An Angular application can be thought of as a puzzle where each piece (or each module) is needed to be able to see the full picture.

1. What are pipes? Give me an customized Pipe example that u write for your most recent project<br>
A **pipe** is a class decorated with pipe metadata. The pipe class implements the PipeTransform interface's transform method that accepts an input value followed by optional parameters and returns the transformed value. A pipe takes in data as input and transforms it to a desired output. built-in pipes: date, uppercase, keyvalue: originalOrder<br>
customized pipe:  shrink(if the text content is too long only display the first 10 words), reverseStr, adds a string before and after our provided string;

1. Differences between Angular JS /angular 4 /angular 6<br>
AngularJS: based on JavaScript, architecture uses the model-view-controller design.
angular2: complete rewrite of its counterpart, component based approach, typescript.
angular4: typescript based open-source and front-end web app development framework, enhancement of structural directives of ngif and ngFor, use if/else design syntax for your templates.
angular 6: it has a closure compiler that generated small bundles. It provides added support for native elements.<br>
[angular-versions-difference](https://mindmajix.com/angular-versions)

1. What is a component? Why would you use it.<br>
**Components** are basically classes that interact with the .html file of the component, and control HTML views. <br>
Reusability, since every component is normally independent of other components and can easily be pluggable into the application. enhance development speed and easy integration.

1. Difference between component and directive.<br>
**Component** is a tree structure for the application. It interacts with HTML file and performs the data-bind. Components are a subset of directives.<br>
**Directives** are simply the instructions in DOM. It specifies how to place your components and business logic in Angular. It is also a class. But, Decorator (@ Directive) makes it a Directive to stand out and perform its operations.<br>
There are three types of Directives in Angular:<br>
Component Directive<br>
Structural Directive: ngIf, ngFor<br>
Attribute Directive: ngClass, ngStyle<br>
[components-vs-directives-in-angular](https://www.agiratech.com/components-vs-directives-in-angular/)

1. What is a service in angular, and when will you use it.<br>
A service is used when a common functionality needs to be provided to various modules.
Angular services are singleton objects which get instantiated only once during the lifetime of an application. They contain methods that maintain data throughout the life of an application.<br>
The separation of concerns is the main reason. functions can be invoked from any component of Angular, like Controllers, Directives, etc. This helps in dividing the web application into small, different logical units which can be reused.<br>
[what-is-a-service-in-angular-js-why-to-use-it](https://dzone.com/articles/what-is-a-service-in-angular-js-why-to-use-it)

1. How can I select an element in a component template?<br>
Instead of injecting ElementRef and using querySelector or similar from there, a declarative way can be used instead to access elements in the view directly:<br>
`<input #myname>`<br>
`@ViewChild('myname') input; `<br>
`ngAfterViewInit() {`
  `console.log(this.input.nativeElement.value);`
`}`<br>
[how-can-i-select-an-element-in-a-component-template](https://stackoverflow.com/questions/32693061/how-can-i-select-an-element-in-a-component-template)

1. How would you protect a component being activated through the router?

    There are four different guard types we can use to protect our routes:
    * CanActivate - Decides if a route can be activated
    * CanActivateChild - Decides if children routes of a route can be activated
    * CanDeactivate - Decides if a route can be deactivated
    * CanLoad - Decides if a module can be loaded lazily<br>
    [guards-in-angular-2.html](https://blog.thoughtram.io/angular/2016/07/18/guards-in-angular-2.html)<br>
[router-guards](https://codecraft.tv/courses/angular/routing/router-guards/)

1. What is an observable? Observable vs Promise

    Observables are declarative which provide support for passing messages between publishers and subscribers in your application. 

    [angular-and-observable](https://medium.com/fuzzycloud/angular-and-observable-4bf890b2a282)

    Observble are just that — things you wish to observe and take action on. Angular uses the Observer pattern which simply means — Observable objects are registered, and other objects observe (in Angular using the subscribe method) them and take action when the observable object is acted on in some way. They are similar to promises, but with some differences.
    
    * Promises execute once and then are done. Observable continue to be observed after the event occurs. 
    * Observable can also be cancelled (you can stop observing an object during runtime). Promises cannot be cancelled — which makes sense, since you’re only executing the promise one time.<br>
    * promise:A Promise handles a single event when an async operation completes or fails. observable: An Observable is like a Stream (in many languages) and allows to pass zero or more events where the callback is called for each event. Observable also has the advantage over Promise to be cancelable.  
    
    [what-is-the-difference-between-promises-and-observables](https://stackoverflow.com/questions/37364973/what-is-the-difference-between-promises-and-observables)

1. What is bootstrapping module<br>
Every application has at least one Angular module, the root module that you bootstrap to launch the application is called as bootstrapping module. It is commonly known as AppModule. 

1. What are angular component lifecycle hooks?<br>
[what-are-lifecycle-hooks-available](https://github.com/sudheerj/angular-interview-questions#what-are-lifecycle-hooks-available)

1. Why should ngOnInit be used, if we already have a constructor?

    [what-is-the-difference-between-constructor-and-ngoninit](https://github.com/sudheerj/angular-interview-questions#what-is-the-difference-between-constructor-and-ngoninit)

   it is preferred to move all of your Angular bindings to ngOnInit method. resuable method.

    ```typescript
    export class App implements OnInit{
      constructor(){
         //called first time before the ngOnInit()
      }
      ngOnInit(){
         //called after the constructor and called  after the first ngOnChanges()
      }
    }
    ```

1. How to bundle an Angular app for production?

    The AOT compiler is part of a build process that produces a small, fast, ready-to-run application package, typically for production. It converts your Angular HTML and TypeScript code into efficient JavaScript code during the build phase before the browser downloads and runs that code.

1. What is difference between “declarations”,”providers” and “import” in NgModule?

    The NgModule decorator has three options<br>
    The imports option is used to import other dependent modules. The BrowserModule is required by default for any 
    web based angular application<br>
    The declarations option is used to define components in the respective module<br>
    The bootstrap option tells Angular which Component to bootstrap in the application<br>
    imports makes the exported declarations of other modules available in the current module<br>
    declarations are to make directives (including components and pipes) from the current module available to other directives in the current module. Selectors of directives, components or pipes are only matched against the HTML if they are declared or imported.<br>
    providers are to make services and values known to DI (dependency injection). They are added to the root scope and they are injected to other services or directives that have them as dependency.

1. What is Reactive programming and how to use it with Angular?<br>
An Angular application is a reactive system. The user clicks on a button, the application reacts to this event and updates the model. The model gets updated, the application propagates the changes through the component tree.

1. Why would you use a spy in a test?<br>
asmine spies are used to track or stub functions or methods. Spies are an easy way to check if a function was called or to provide a custom return value. We can use spies to test components that depend on a service and avoid actually calling the service's methods to get a value.

1. What is TestBed?<br>
TestBed is an api for writing unit tests for Angular applications and it's libraries. Even though We still write our tests in Jasmine and run using Karma, this API provides an easier way to create components, handle injection, test asynchronous behaviour and interact with our application.

1. What is Protractor?<br>
Protractor is an end-to-end test framework for Angular and AngularJS applications. It runs tests against your application running in a real browser, interacting with it as a user would.

1. What is AOT?<br>
The AOT compiler is part of a build process that produces a small, fast, ready-to-run application package, typically for production. It converts your Angular HTML and TypeScript code into efficient JavaScript code during the build phase before the browser downloads and runs that code.

1. What is Redux and how does it relate to an Angular App?<br>
Redux is a state management tool.Redux is a predictable state container for JavaScript applications. It helps you write applications that behave consistently, run in different environments (client, server, and native), and are easy to test.

1. What is Angular Universal?<br>
Angular Universal is a server-side rendering module for Angular applications in various scenarios. This is a community driven project and available under @angular/platform-server package. Recently Angular Universal is integrated with Angular CLI.

1. How do you perform Error handling for HttpClient?<br>

    ```typescript
    this.httpClient.get('https://jsonplaceholder.typicode.com/users').pipe(
     map(response => response as UserResults),
     catchError(err => throwError(err))
    )
    ```
1. How do you do data binding in Angular?<br>

    1. From the Component to the DOM: Interpolation: {{ value }}<br>
      Property binding: [property]=”value”<br>
    1. From the DOM to the Component: Event binding: (event)=”function”: <br>
    1. Two-way binding: Two-way data binding: [(ngModel)]=”value”:<br>

1. How to set headers for every request in Angular?

    To set headers for every request in Angular, we will create a class that implements HttpInterceptor. Once the interceptor is created, we need to declare it in providers of our app.module.ts.

1. How to detect a route change in Angular?

    In Angular7, you can subscribe to router to detect the changes. 

1. Name some security best practices in Angular?

    1. Prevent cross-site scripting (XSS).
    1. Block HTTP-related vulnerabilities.
    1. Avoid risky Angular APIs.
    1. Don't customize Angular files.
    1. Stay updated with the latest Angular library.

1. What is tree-shaking? 

    Tree shaking is a step in a build process that removes unused code from a code base. Removing unused code can be thought as “tree shaking,” or you can visualize the physical shaking of a tree and the remaining dead leaves falling off of the tree.

1. What are Subjects and what are the different types of Subjects?

    An RxJS Subject is a special type of Observable that allows values to be multicasted to many Observers. While plain Observables are unicast (each subscribed Observer owns an independent execution of the Observable), Subjects are multicast.

1. What is the difference between Subject and Observable?

    Probably a more important distinction between Subject and Observable is that a Subject has state, it keeps a list of observers. On the other hand, an Observable is really just a function that sets up observation. While Subjects are Observables, Subjects also implement an Observer interface.

1. What is the difference between BehaviorSubject vs Subject?

    A BehaviorSubject holds one value. When it is subscribed it emits the value immediately. A Subject doesn't hold a value.

1. What is Content Projection in Angular?

    Content projection allows you to insert a shadow DOM in your component. To put it simply, if you want to insert HTML elements or other components in a component, then you do that using the concept of content projection. In Angular, you achieve content projection using `<ng-content></ng-content>`.

1. What is dependency injection and how does Angular incorporate dependency injection into its framework?

    Dependency injection (DI), is an important application design pattern in which a class asks for dependencies from external sources rather than creating them itself. usually inject dependency in the component constructor function. Angular comes with its own dependency injection framework for resolving dependencies( services or objects that a class needs to perform its function).So you can have your services depend on other services throughout your application.

1. What is the difference between authentication and authorization?

    Authentication confirms your identity to grant access to the system. Authorization determines whether you are authorized to access the resources. 

1. How do you do JWT authentication?

    JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object.
    login - send request - if it is in database, created jwt code and wrapped in header, send back the response - decodeJWT and save the name and userid in the localStorage - then if client post an another request, use the jwt code in the header.

JWT is only for authorization. To make sure that the user who is sending request to your server is the same user that’s logged in. It is authorizing that this user has access to this system. It is done by using session. You have a session ID and you store that in the cookie of the browsers, when the client makes a request the session ID gets sent up to the server. The server checks the id and find the user information then do the authorization. But JWT instead of using these cookies it uses the JSON web token to do the authorization. The JWT has all the information about the user built into it.

1. How do you do authorization in Angular?

    If they are logged in and authorized the canActivate() method reutrns true , otherwise it returns false and redirects the user to the login page. Angular route guards are attached to routes in the router config, this auth guard is used in app.routing.ts to protect the home page and admin page routes.

# Interview Questions in Marketing
 
1. lazy-loading in Angular?

    Lazy loading is one of the most useful concepts of Angular Routing. It helps us to download the web pages in chunks instead of downloading everything in a big bundle. It is used for lazy loading by asynchronously loading the feature module for routing whenever required using the property `loadChildren`.

1. Explain rxjs

    RxJS is a library for composing asynchronous and callback-based code using Observables. Many APIs such as HttpClient produce and consume RxJS Observables and also uses operators for processing observables. 

    ```typescript
    import { Observable, throwError } from 'rxjs';
    import { catchError, retry } from 'rxjs/operators';
    ```

    RxJS is a library that provides below utility functions for creating and working with observables.
    Converting existing code for async operations into observables<br>
    Iterating through the values in a stream<br>
    Mapping values to different types<br>
    Filtering streams<br>
    Composing multiple streams

1. rxjs operators

    Operators are functions. There are two kinds of operators:

    * pipable operator

        A Pipeable Operator is a function that takes an Observable as its input and returns another Observable. It is a pure operation: the previous Observable stays unmodified.
        the operator that canbe piped to observables buy using .pipe() function.
        the pipable operator do not change the existing observable instance, they return a new one. such as filter.

    * creation operator

        functions that used to create an observable with some common predefined behavior.

        like of(), from()


3. difference observables and promise

    * computation does not start until subscription / execute immediately on creation
    *  Multiple values over time / one value
    * can be cancelled / cannot be cancelled

5. Object Loop the property.

    * For in loop
    * Object.keys

1. How do you optimize a website assets?

    Name the assets.
    Use a content delivery network.
    Host assets on different domains but reduce dns lookups.

2. What are three ways to reduce page load time?

1. 15 Angular Performance Tips & Tricks.

    [15 Angular Performance Tips & Tricks](https://angular-guru.com/blog/angular-performance-tips)

    1. Production Builds: AOT Compilation/Minification <br>
    1. Lazy Loading Modules <br>
    1. Avoid Function Calls in Views <br>
    1. Pure Pipes: A pure pipe is a pipe that given the same input value will always return the same output, and this is a very important differentiation when it comes to optimization. note pipes are pure by default.and Angular now knows, if the value passed into the pipe does not change then we do not need to called the function. <br>
    1. Check your ngDoCheck <br>
    1. Async Pipe: It essentially allows us to use RxJS observables directly in our view.  <br>
    1. Unsubscribe: Observables are great, but you need to ensure once you are finished with them that you  unsubscribe, otherwise memory leaks can occur and this can cause performance issues. Unsubscribing is easy, you store the subscription, and then use the ngOnDestroy lifecycle hook to unsubscribe.<br>

3. What kind of things must you be wary of when design or developing for multilingual sites?<br>

    1. How will users to be directed to their native language?
    1. Restrictive Word / Sentence length
    1. Text In Images Won’t Scale.
    1. Completely remove text content from templates.
    1. Formatting Dates

1. process of ngrx and redux

    ![compare](images/ngrx.png)

    [managing-state-in-angular-with-ngrx-store](https://auth0.com/blog/managing-state-in-angular-with-ngrx-store/)

    Redux: Some developers are using Redux with AngularJS or Angular. Redux is a "predictable state container for JavaScript apps" and supports a single, immutable data store. Redux is best-known for its use with React, but it can be utilized with any view library.

    Ngrx/store is an "RxJS powered state management library for Angular applications, inspired by Redux".It shares Redux's core fundamentals but uses RxJS, which implements the observer pattern in JS and comes packaged with Angular.
    * **State** is a single, immutable data structure
    * **Actions** describe state changes： Actions are information payloads that send data from the application to the reducer
    * Pure functions called **reducers** take the previous state and the next action to compute the new state：  specify how the state changes in response to actions.
    * State accessed with the **Store**, an observable of state and an observer of actions： We can use Store to dispatch actions. We can also subscribe to observe and react to state changes over time with Store's select() method, which returns an observable.


    ngrx/effects

    Effects are an RxJS powered side effect model for Store. Effects use streams to provide new sources of actions to reduce state based on external interactions such as network requests, web socket messages and time-based events.

1. impure pipe vs pure pipe vs async pipe in angular
    [the-essential-difference-between-pure-and-impure-pipes-in-angular-and-why-that-matters](https://indepth.dev/the-essential-difference-between-pure-and-impure-pipes-in-angular-and-why-that-matters/)

    Pure: 
    
    * input parameters value determine the output so if input parameters don’t change the output doesn’t change
    * can be shared across many usages without affecting the output result

    Impure(like currying):

    * cannot use the input value to determine if the output will change
    * cannot be shared because the internal state can be affected from outside

    ```typecript
    @Pipe({
        name: 'myCustomPipe', 
        pure: false/true        <----- here (default is `true`, which means pure)
    })
    export class MyCustomPipe {}
    ```

    impure pipe: aync pipe,  JsonPipe and SlicePipe.

1. Differences between Javascript and Typescript

    TypeScript is a typed superset of JavaScript created by Microsoft that adds optional types, classes, async/await, and many other features, and compiles to plain JavaScript. Angular built entirely in TypeScript and used as a primary language. 

    Typescript benefits: 
    * strong type to reduce runtime error
    * helps you dealing with growing teams.
    * visual studio code: Autocomplete

1. Interface / how to create optional member?

    ?: question mark

1. Typescript generally use javascript, so what is Javascript prototype?

    All JavaScript objects inherit properties and methods from a prototype.

    implements inheritance, extending



1. Differences bw normalization and denormalization

    * Normalization is used to remove redundant data from the database and to store non-redundant and consistent data into it. 
    * Denormalization is used to combine multiple table data into one so that it can be queried quickly.

1. What is dependency injection in Angular?

    Dependency injection (DI), is an important application design pattern in which a class asks for dependencies from external sources rather than creating them itself. 

1. Difference between reactive forms and template-driven forms.

    |              | Reactive Forms | Template-driven forms |
    |  ----------- | ----------- |  ----------- |
    | Setup (form model)     | More explicit, created in component class | Less explicit, created by directives |
    | Data model   | Structured | Unstructured |
    | Predictability   | Synchronous | Asynchronous |
    | Form validation   | Functions | Directives |
    | Mutability   | Immutable | Mutable |
    | Scalability   | Low-level API access | Abstraction on top of APIs |

1. Ng-content, what circumstances

    Content projection allows you to insert a shadow DOM in your component. To put it simply, if you want to insert HTML elements or other components in a component, then you do that using the concept of content projection. In Angular, you achieve content projection using < ng-content >< /ng-content >.

    ```typescript
    // in app component.html
    <project-content>
        <div>This is custom footer</div>
    </project-content>

    //in project-content componet.html
    <div class="footer">
        <ng-content></ng-content>
    </div>
    ```

1. Master page

    [ngular-master-pages](https://www.radzen.com/blog/angular-master-pages/)
    
    a page that defines the layout of the web application and has placeholders for the content. The actual pages defined components that live in those placeholders.

1. Angular Material

    Angular Material is a UI component library for Angular JS developers. 

 1. create rest api

    <img src="images/rest_api.png">

    Create End point using sprint boot ,
    Answer: 
    * Controller 
    * Data access object
    * Basic logic , connect to database using jdbc.

    submit a request, these request could be get, post, delete. we will take the request within the api layer or controller layer where we receive the request, we gonna to send it to the service layer which handle all the business logic,  after you perform some business logic, you may decide to use the database, to perform some various operations, data access layer is responsible to connect to the databse, the request go through all the layer and get a response.

   **Create rest controller to handle http request used @restcontroller annotation, create service to write business logic and used data access object to separate the database from other layers. Used jdbc to connect to the database and do some operations for database**

    











# software development lifecycle(SDLC) 

Requirement Gathering -> analysis -> Development -> Testing -> deployment -> Requirement...

Requirement Gathering(product backlog): product owner, end users, stakeholders.

Team Member ( 8 - 13): 20% Business Analyst(1:2), 60% Developers, 20% QA(quality assurance) Testers, Project manager, Scrum Master(calculate efficiency)

Analysis: understand how to develop, how long, cost,

Design: involved, architectures/design pattern   decision (ngrx for state management)

Development: mainly involved, unit testing. white-box testing.
blackbox testing.  

Agile methodology
Agile scrum 
at the beginning waterfall  inflexible 
Sprint line (2 week/ 3 week) 
      patch(6 - 5 sprints)
Sprint Planning meeting: who will get the which requirement/user stories, commit
Sprint Standup meeting: what you did yesterday, what you plan to do today, do you have any dependency?
Sprint Review meeting: demo, what you did this week
sprint Retrospecture Meeting: talk about how sprint works, how to increase the efficiency.  once a sprint
Grooming Meeting: clarify the requirement.  every week.
code review: one commits, one review.

JIRA
project tracking tool.
notify others what to do.

CICD (continuously integration, continuously deployment) tools
commit, 
genkins

Master -- stable
e.g. Feature Branch after finishing sprint, merge to the master.

how to do production bug/errors?
freeze 1.0.0
same 

# Environment:
DEV: 
Integration Server: test end to end connect front end and back end
QA Server: work independently to avoid issues
UAT Server: user acceptance testing.
-> PRODUCTION

authentication
user-based:

authorization

encryption/decryption 加密/解密
for safety. password
encode/decode 编码/解码
```
HEADER:ALGORITHM & TOKEN TYPE
{
  "alg": "HS256",
  "typ": "JWT"
}
PAYLOAD:DATA
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022
  "role": ["user", "manager", "admin"]
}
VERIFY SIGNATURE
```
why do we send JWT code again and again?
Because Http is stateless. send the the request and get the response. then disconnect.
put the jwt into the header of Http.


### interceptor




