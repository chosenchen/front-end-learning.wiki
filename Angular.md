Javascript framework for creating dynamic web apps;<br>
component based `<nav>`<br>
written with TypeScript <br>

ng new app-name<br>
cd app-name<br>
ng serve<br>
ng generate component component-name <br>

### TypeScript
superset of JavaScript<br>
very similar to javascript, with a few additions:<br>
types; classes; more..<br>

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
**Components** are basically classes that interact with the .html file of the component, which gets displayed on the browser. <br>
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

1. How would you protect a component being activated through the router?<br>
There are four different guard types we can use to protect our routes:
* CanActivate - Decides if a route can be activated
* CanActivateChild - Decides if children routes of a route can be activated
* CanDeactivate - Decides if a route can be deactivated
* CanLoad - Decides if a module can be loaded lazily<br>
[guards-in-angular-2.html](https://blog.thoughtram.io/angular/2016/07/18/guards-in-angular-2.html)<br>
[router-guards](https://codecraft.tv/courses/angular/routing/router-guards/)

1. What is an observable? Observable vs Promise<br>
[angular-and-observable](https://medium.com/fuzzycloud/angular-and-observable-4bf890b2a282)<br>
Observable are just that — things you wish to observe and take action on. Angular uses the Observer pattern which simply means — Observable objects are registered, and other objects observe (in Angular using the subscribe method) them and take action when the observable object is acted on in some way. They are similar to promises, but with some differences. Promises execute once and then are done. Observable continue to be observed after the event occurs. Observable can also be cancelled (you can stop observing an object during runtime). Promises cannot be cancelled — which makes sense, since you’re only executing the promise one time.<br>
promise:A Promise handles a single event when an async operation completes or fails.<br>
observable: An Observable is like a Stream (in many languages) and allows to pass zero or more events where the callback is called for each event.Observable also has the advantage over Promise to be cancelable. [what-is-the-difference-between-promises-and-observables](https://stackoverflow.com/questions/37364973/what-is-the-difference-between-promises-and-observables)

1. What is bootstrapping module<br>
The application launches by bootstrapping the root AppModule, which is also referred to as an entryComponent. Among other things, the bootstrapping process creates the component(s) listed in the bootstrap array and inserts each one into the browser DOM.

1. What are angular component life cycle hooks?
1. Why should ngOnInit be used, if we already have a constructor?
1. How to bundle an Angular app for production?
1. What is difference between “declarations”,”providers” and “import” in NgModule?<br>
imports makes the exported declarations of other modules available in the current module<br>
declarations are to make directives (including components and pipes) from the current module available to other directives in the current module. Selectors of directives, components or pipes are only matched against the HTML if they are declared or imported.<br>
providers are to make services and values known to DI (dependency injection). They are added to the root scope and they are injected to other services or directives that have them as dependency.

1. What is Reactive programming and how to use it with Angular?
1. Why would you use a spy in a test?
1. What is TestBed?
1. What is Protractor?
1. What is AOT?
1. What is Redux and how does it relate to an Angular App?
1. What is Angular Universal?
1. How do you perform Error handling for HttpClient?
1. How do you do data binding in Angular?
1. How to set headers for every request in Angular?
1. How to detect a route change in Angular?
1. Name some security best practices in Angular?
1. What is tree-shaking?
1. What are Subjects and what are the different types of Subjects?
1. What is the difference between Subject and Observable?
1. What is the difference between BehaviorSubject vs Subject?
1. What is Content Projection in Angular?
1. What is dependency injection and how does Angular incorporate dependency injection into its framework?
1. What is the difference between authentication and authorization?
1. How do you do JWT authentication?
1. How do you do authorization in Angular?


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








