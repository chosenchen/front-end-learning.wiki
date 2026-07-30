# Marketing questions
#### Redux 3 elements

* Actions: Plain JavaScript objects that describe what happened in the application. They must include a type property and can optionally carry additional data.
* Reducers: Pure functions that take the current state and an action as arguments, and return the new state. They determine how state changes in response to an action.
* Store: The central object that holds the application's global state tree. It brings actions and reducers together, allows components to read state, and dispatches action

#### React lifecycle method
* mounting:
*  * constructor()
*  * render() return jsx
*  * componentDidMount() => useEffect(()=> {}, [])
* updating(state, prop)
* * shouldComponentUpdate: react.memo(component, comparisonFn)
* * render function return jsx
* * componentDidUpdate: => useEffect(()=> {}, [someState])
* unmounting
* * componentWillUnmount() => cleanup function returned from useEffect


#### useCallback vs useMemo vs React.memo
* useCallback: cache the function
* useMemo: cache the value/result
* react.memo: React.memo skips re-rendering a child component if its props haven't changed.

#### JSX vs HTML differences
* JSX is a JavaScript syntax extension used by React to describe UI. Although it looks like HTML, it's not HTML—it gets transpiled into JavaScript before running. JSX lets you embed JavaScript expressions with {}, uses JavaScript-style attribute names like className and htmlFor, requires camelCase event handlers such as onClick, and expects a single root element from a component. HTML is interpreted directly by the browser, while JSX must first be transformed into JavaScript.