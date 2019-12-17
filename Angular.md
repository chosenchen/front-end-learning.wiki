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

ng-content: display the content you write in a component tag.
data binding: from the template to the component and from the component to the template.
date flow into view:
string interpolation: `{{title}}`
property binding: `<input [required] = 'expression'>`
event binding

two way binding:
`<input [(ngModel)] = "ninjia.name">`

