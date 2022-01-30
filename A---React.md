#### 1. Why function components not class-based components?
* function components: We can use Hooks in the function component. we can inject the reusable logic into our component without having to create HOCs by simply using customized hooks that contain the logic that it needs. hooks was introduced in React 16.8. The lastest is 16.13.1 which in this update they revert some warning inside of class render lifecycles.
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
* It is similar to React.Component. The difference is that React.Component does not implement shouldComponentUpdate(), but React.PureComponent implements a shallow prop and state comparison.
* It is a performance booster since only the things that need to be re-rendered are re-rendered.

#### 8. Redux
* It is a global state management tool which follows Flux structure. It is useful when we have large amounts of application state that are needed in many places in the application. 

#### 9. HOC
* Higher Order Component is a function that takes a component as an argument and returns a new Component. We use HOC to reuse the lifecycle method logic inside the class component. Example: Connect in react-redux, withRouter in react-router and your own hoc like withUrlLoader to reuse the loading State. 
* Disadvantage: HOC could be nested and there could be a lot HOC nested each other like a callback hell which is not readable and maintainable, After React 16.8  we could use react function hooks to solve this problem.

#### 10. Lifecycle methods in react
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

#### Promise vs async/await
* Promise object represents the eventual completion of an async operation and its resulting values. A promise is in one of these states: pending (initial state), fulfilled (operation completed successfully), rejected (the operation failed)
* Async/await is actually just syntax sugar built on top of promises.
* they are both asynchronous, but async/await makes the code look more like synchronous code.
* Await suspends the function execution until the promise is settled. Only works inside of the async function
* async/await adv: clean, error handling using try catch, conditional, error stacks, good for debugging


