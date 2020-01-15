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
In Angular, a module is a mechanism to group components, directives, pipes and services that are related, in such a way that can be combined with other modules to create an application. An Angular application can be thought of as a puzzle where each piece (or each module) is needed to be able to see the full picture.

1. What are pipes? Give me an customized Pipe example that u write for your most recent project
1. Differences between Angular JS /angular 4 /angular 6
1. What is a component? Why would you use it.
1. Difference between component and directive.
1. What is a service in angular, and when will you use it.
1. How can I select an element in a component template?
1. How would you protect a component being activated through the router?
1. What is an observable? Observable vs Promise
1. What is bootstrapping module
1. What are angular component life cycle hooks?
1. Why should ngOnInit be used, if we already have a constructor?
1. How to bundle an Angular app for production?
1. What is difference between “declarations”,”providers” and “import” in NgModule?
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