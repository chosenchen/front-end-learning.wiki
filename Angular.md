Javascript framework for creating dynamic web apps;<br>
component based `<nav>`<br>
written with TypeScript <br>

ng new app-name<br>
ng cd app-name<br>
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