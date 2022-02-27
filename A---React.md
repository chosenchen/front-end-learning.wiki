#### 1. Why function components not class-based components?
* Because we can use Hooks in the function component. we can create custom hooks and inject the reusable logic into our component without having to create HOCs by simply using customized hooks that contain the logic that it needs. hooks was introduced in React 16.8. The lastest is 16.13.1 which in this update they revert some warning inside of class render lifecycles.
* class-based components:The main way to inject reusable logic to our component is by wrapping it in another component, which is called HOC. For example, withRouter, connect, withAuth, withUrlLoader, withError. When we want to reuse multiple pieces of these HOCs, it will lead to callback hell, we call it like a HOC hell.

#### 2. React Native
* Native app is directly using the API provided from the operating system. Web app is using the browser APIs.

#### 3. virtual DOM
* It’s a representation of a UI that is kept in memory and synced with the real DOM by a library such as ReactDOM. For example, instead of creating an actual div element containing a ul element, it creates a React.div object that contains a React.ul object in javascript.  It can manipulate these objects very quickly without actually touching the real DOM. When renders a component, React is using a Diff algorithm to compare the difference between previous virtual DOM and next virtual DOM and figure out a best way to update the real DOM.

#### 4. Have you ever deal with security problems in the past?
* we use passport JS for authentication and JWT token for authentication.  XSS attacks enable attackers to inject client-side scripts into web pages viewed by other users. In the React Project, sine we are using JSX, it will automatically help us to escape <script> tag.

#### 5. Where do you store API key? Masking an API key?
* We had documentation about the credential stuff. We had local configuration folder. Then we put the API key inside that folder locally. We can download from the company server. We can use crypto, Hash + st to mask API key.

#### 6. Did you work with JWT token? How did it work?
* JWT is only for authentication. To make sure that the user who is sending request to your server is the same user that’s logged in.

#### 7. What is a pure component?
* components which do not re-renders when the value of state and props has been updated with the same values.
* It is similar to React.Component. The difference is that React.Component does not implement shouldComponentUpdate(), but React.PureComponent implements a shallow prop and state comparison.
* It is a performance booster since only the things that need to be re-rendered are re-rendered.

React Components re-renders in the following scenarios:
* “setState” is called in Component
* “props” values are updated
* this.forceUpdate() is called

#### 8. Redux
* It is a global state management tool which follows Flux structure. It is useful when we have large amounts of application state that are needed in many places in the application. 

#### 9. HOC
* Higher Order Component is a function that takes a component as an argument and returns a new Component. We use HOC to reuse the lifecycle method logic inside the class component. Example: Connect in react-redux, withRouter in react-router and your own hoc like withUrlLoader to reuse the loading State. 
* Disadvantage: HOC could be nested and there could be a lot HOC nested each other like a callback hell which is not readable and maintainable, After React 16.8  we could use react function hooks to solve this problem.

#### 10. Lifecycle methods in react
[react-lifecycle-methods-diagram](https://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/)
* The main phases are mounting, update and unmount.
1. Constructor() is initialize the objects and states.
1. static getDerivedStateFromProps() is called just before calling render() method. It returns an object to update state or null if there’s no changes.
1. shouldComponentUpdate() is to let react know if a component is not affected by the state and props changes. there was a challenge for us to improve the app performance in the project I’ve done, we optimized it with this method
1. Render() is the most used and the only required method within a class component. It happens during mounting and updating phases. It is pure with no side effects.
1. ComponentDidMount() is called as soon as component is mounted and ready. It is a good place to initiate API calls.
1. componentDidUpdate() is invoked as soon as the updating happens. Updating the DOM in response to prop and state changes.
1. componentWillUnmount() is called just before the component is unmounted and destroyed. This is the place to do the cleanups like unsubscription. I remember one time someone forgot to clean up and memory leak happened.
1. getSnapshotBeforeUpdate() is called right before DOM is updated.

#### 11. Explain concept of destructuring.
* making it possible to unpack values from arrays, or properties from objects, into distinct variables.

#### 12. Promise vs async/await
* Promise object represents the eventual completion of an async operation and its resulting values. A promise is in one of these states: pending (initial state), fulfilled (operation completed successfully), rejected (the operation failed)
* Async/await is actually just syntax sugar built on top of promises.
* they are both asynchronous, but async/await makes the code look more like synchronous code.
* Await suspends the function execution until the promise is settled. Only works inside of the async function
* async/await adv: clean, error handling using try catch, conditional, error stacks, good for debugging

#### 13. How to set cookie at client side vs. server side
Client side: using document.cookie api Or using chrome dev tool
Server side: using set cookie response header

#### 14. Benefits of using SCSS
2. it allows you to nest selectors within selectors. When you change the "name" of an element, you only need to change it in one place (the outer selector) instead of in numerous places like you would when writing CSS.
3. SCSS encourages more modular code with @extend, because nesting is harder in SCSS I find myself using @extend a lot more frequently. I tend to write code that is nested 1 - 2 levels deep underneath an abstract or virtual class name that is then extended by other selectors.
4. Use mixin to reuse the css logic.

#### 15. declarative vs imperative
* “Imperative programming is like how you do something (focusing on detail), and declarative programming is more like what you do. (focusing on result)”

#### 16. What is CI/CD?
* CI is continuous integration, the practice of merging in small code changes frequently - rather than merging in a large change at the end of a development cycle. establish a consistent and automated way to build, package, and test applications. It is automated all the way to push into production.
* CD is continuous delivery, the automated deployment. The ability to deploy often using automation. Ensure that software can be released reliably often. May involve a manual step to approve a deployment.

#### 17. Client-side pagination vs. Server-side pagination
* Client-Side Pagination means that when a query is made, the server returns to the client all the data in one big chunk. Client-Side Pagination is more like going to a restaurant and ordering one of everything on the menu. The time it takes the kitchen to produce all that food is going to be significantly longer. However, once it is all at the table, it is super easy to switch from eating one thing to another.
high interaction, simple data
* Server-side pagination is when the server in which the data is hosted only returns a subset of the data requested by the Client. like ordering a meal at a restaurant. The restaurant only brings you what you ask for, but you have to wait for them to make it.
low interaction, complex data

#### 18. stateless pure component vs. stateful component
* the lack of state and lifecycle methods, this is why functional components are also commonly referred to as stateless components.

#### 19. Hooks
* useState: store state in a functional component. It returns a pair the current state value and a function that lets you update it. [state, setState]
* useEffect: allows you to perform side effects in functional components. For example, data fetching, setting up subscription, and manually changing the DOM in react components… it is the combination of componentDidMount, componentDidUpdate, and componentWillUnmount.
* useReducer: an alternative to useState, it accepts a reducer of type (state, action) => new State and returns the current state paired with a dispatch method. useReducer is usually preferable to useState when you have complex state logic that involves multiple sub-values or when the next state depends on the previous one.
* useRef: it is essentially a “box” that can hold a mutable value in its .current property, which is initialized to the passed argument(initialValue). It is handy for keeping any mutable value around.

#### 20. what would happen if set state in render?
* Infinite loop. We should never modify component state within a render function.

#### 21. best lifecycle method to make API call
* it gets something from the server and it will update the state, when it updates the state it has to re render the component. I want to make sure the DOM is already ready at the moment, so we use componentDidMount

#### 22. why do we use arrow function in react?
* when you define a this in an arrow function, since arrow function does not have its own this, so it automatically takes the this in the arrow function to the class.

#### 23. What does React.memo do (function)
* Components will only re render if its props have changed! Normally all of our React components in our tree will go through a render when changes are made. With PureComponent and React.memo(), we can have only some components render.
* It is performance boost since only the things that need to be re rendered are re rendered.

#### 24. how to prevent components from re rendering?
* shouldComponentUpdate() 
* React.PureComponent: shallow compares the last state and new state (work with class) / React.memo() (work with function, to render some components only)

#### 25. what is props and state, and the difference
* Props are like arguments to a function. props are passed into the component. And they are handled outside of the component and must be updated outside of that component.
* We can’t actually change props we need to change them outside of the component, most likely it’s going to be state stored somewhere else in our application that is being passed down as props.
 
* State is handled inside of the component and we can update it inside the component.
* When we change state inside of the application it’s going to re render that section of the application.
* When we want to re-render/update the app based on something the user has done, we use state.

#### 26. The advantages of using React
* Easy to learn and use.
* Resuable components. React is based on components. Each component has its own logic and controls its own rendering and can be reused wherever you need them. It makes apps easier to develop and maintain.
* Virtual DOM. Usually when we develop an app that has this much of user interactions and data updates, we have to consider the app structure carefully. Extensive DOM manipulation can result in annoying user experience bc DOM is tree structured simple changes at the top can cause huge ripples to the UI. In React, any view changes are first performed on virtual DOM, which lives in memory but not on screen. It uses a diffing algorithm that determines the most effective way to make these changes and apply to real DOM.
* Easier to write JSX (mix of HTML and JS). It helps to prevent injection attacks. While Angular is vulnerable to injection attacks.
* Ecosystem. There are many third-party tools that play in the react environment.

#### 27. difference between JSX and HTML
* JSX is javascript XML, an extension of JavaScript, that allows writing HTML in React, HTML is the standard markup language for web browsers.
* Nested JSX must return a single element
* All attributes and event references in JSX are in camelCase, such as onclick or onchange
* JSX uses className instead of class
* JSX uses <textarea value="something"> instead of <textarea>something</textarea>
* JSX uses <select value="something"><option value="something"></select> instead of <select><option selected value="something"></select>

#### 28. what is lexical scope
* inner functions contain the scope of parent functions
* Closure: a way of implementing lexical scope name binding in a function. It is a function object that has access to variables in its lexical scope.








