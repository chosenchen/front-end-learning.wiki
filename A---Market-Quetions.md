## CVS Questions
#### 1. Responsive Design
1. Responsive Web Design is about using HTML and CSS to automatically resize, hide, shrink, or enlarge, a website, to make it look good on all devices (desktops, tablets, and phones);
2. how to realize:      
2.1. A viewport element gives the browser instructions on how to control the page's dimensions and scaling;   
    `<meta name="viewport" content="width=device-width, initial-scale=1.0">. ` 
2.2. css media query. set a master layout, flex box, Grid, fluid layouts.
3. 12 columns in the table and 1 row, covered with 6 columns with 2 rows, how to design this? parent div and two children div, use display flex, and give each of the children a min-width. 

#### 2. How to handle Cross-browser issue
1. Polyfills in angular makes the application compatible for different browsers.
1. Do cross-browser testing, Using mobile/desktop browser emulators for each browser.
3. CSS Reset - Every browser has different default CSS rules that they follow. Use Frameworks like Bootstrap.
#### 3. Can you explain hit the link and what happens next? 
1. The browser checks the cache for a DNS record to find the corresponding IP address of maps.google.com.   
_First, it checks the browser cache. Second, the browser checks the OS cache. Third, it checks the router cache. Fourth, it checks the ISP cache._ (see details in [Day 1](https://github.com/chosenchen/front-end-learning/wiki/day1))       
2. If the requested URL is not in the cache, ISP’s DNS server initiates a DNS query to find the IP address of the server that hosts maps.google.com.    
3. Browser initiates a TCP connection with the server.   
4. The browser sends an HTTP request to the web server.   
5. The server handles the request and sends back a response.The browser displays the HTML content.  

#### 4. Deployment process. After you merge, what happened? How do you deploy your code?
After local development, unit test, git add, git commit, git push to GitHub and deploy on Jenkins. 
#### 5. Ngrx, how to update state. 
Ngrx use redux principles with Rxjs underly library.
UI shows data, user performs actions will change the state of the data, the way to change the state is to dispatch the action, once the action is dispatched, it will go to reducer function, which will copy the current state of application along with the data changes to a new js object, the state is immutable. once the new state is created, it gets saved in a data store, we treat it as observable so we can subscribe to it from anywhere of the application.


#### 6. Get api, and output only id and login;
    http.get(url).pipe(map (res => res.map( ele => ({ id: ele.id, login: ele.login}) )), catchError(err => throwError(new Error(err))) ). 
#### 7. How do you use angular lifecycle hook?
* **ngOnChanges: When the value of a data-bound property changes, then this method is called.**. 
* **ngOnInit: This is called whenever the initialization of the directive/component after Angular first displays the data-bound properties happens.**. 
* ngDoCheck: This is for the detection and to act on changes that Angular can't or won't detect on its own.  
* ngAfterContentInit: This is called in response after Angular projects external content into the component's view.  
* ngAfterContentChecked: This is called in response after Angular checks the content projected into the component.  
* ngAfterViewInit: This is called in response after Angular initializes the component's views and child views.  
* ngAfterViewChecked: This is called in response after Angular checks the component's views and child views.  
* **ngOnDestroy: This is the cleanup phase just before Angular destroys the directive/component. do unsubscription.**. 

#### 8. Reduce Vulnerability as a developer? 
Safety: router guard.

#### 9. How to bind the value in your html? Data binding. 
1. parenthesis , two-way binding, ngModel
#### 4. Have you heard formControlName, FormGroup?  Reactive Form.
1. firstName and lastName, bind the value to .ts file and update
2. formName = this.updateName , initalName: ronal,  update the name to bill `<input formControl=“name”>`.

         this.form.get('name').valueChanges.subscribe(value => {this.formName = value})
#### 5. Transfer data between components.  
1. @input  @Output with eventEmitter
2. Service behaviorSubject to hold the value
3. Ngrx share data between components
#### 6. Decorator
1. Component, directive, module, pipe
2. Have you decorated your service? @Injectable({providedIn: 'root'})
3. Type of filter in angular filter ,  date pipe. mmddyy => ddmmyyyy , without
#### 7. How share data between child and parent and vice versa.
1.  Input -from parent to child
2. Output form child to parent

#### 8. What is metadata.
* Metadata is used to decorate a class, to make it can configure the expected behavior of the class. The metadata is represented by decorators @...  
* Class decorators, e.g. @Component and @NgModule.  
* Property decorators Used for properties inside classes, e.g. @Input and @Output.  
* Method decorators Used for methods inside classes, e.g. @HostListener.  
* Parameter decorators Used for parameters inside class constructors, e.g. @Inject, @Optional.  

## Tesla
#### Any issue of slow browser might crush. Waiting so long. Why cause it?
* memory leak > didn’t unsubscribe > cause the memory crush.
* Comflx observavle in the logic.

#### Interceptor
* Angular client service to the server, handle the error in the APi call, use interceptor to handle this, httprequest and hanle error.
* For the authentication, add token like jwt, take the token to the server, check if the user is authenticaded.


# React
#### 1.   In your own words, explain the differences between React hooks and lifecycle methods.
* Before React 16.8 we used class components to address the life cycle methods. But when react hooks were introduced, functional components are now able to take advantage of life cycle methods. For class components we had methods such as componentDidMoun, componentDidUpdate() and componentWillUnmount. But for functional components, we can do it neatly within a useEffect. An advantage of this is that you can write functions for both mounting and unmounting in the same place.

#### 2. How do you decide when to use a state management tool (e.g., Redux) in your app? When using one, is there any data you store in other places, and why?
* when an app component structure is complicated and there are lot of data being shared across different components and updated frequently. The logic to update the states may be complex. Also, if the app is worked on by many developer, Redux would be a good option as a standard way to update and centralize state.
* for the state only being used in a single component, I will store in local state. the main purpose of using Redux is to share the state across the components. if no need for that, can just store it locally

#### http vs https
* HTTPS is HTTP with encryption. HTTPS is far more secure than HTTP. HTTP data is not encrypted, so can be intercepted by third parties to gather data passed between the two systems. HTTPS involves the use of an SSL (Secure Sockets Layer) certificate, which creates a secure encrypted connection between the web server and the web browser.
* HTTP/2 allows for multiplexing (requesting multiple files at the same time). This significantly improves both site performance and server efficiency. It is available over unencrypted (http://) and encrypted (https://) channels but web browsers only support it over HTTPS.

#### http response status codes
* Informational responses (100–199)
* Successful responses (200–299)
* Redirection messages (300–399)
* Client error responses (400–499)
* Server error responses (500–599)

#### TCP vs UDP
* TCP is more reliable than UDP. It transfers your data packets from your device to a web server. UDP is faster and simpler, but it doesn't guarantee the delivery of packets. TCP is a connection-oriented protocol, whereas UDP is a connectionless protocol

### Display: inline vs inline-block vs block
* inline: default. Displays an element as an inline element (like <span>). Any height and width properties will have no effect
* inline-block: inline-block allows to set a width and height on the element.
* block: It starts on a new line, and takes up the whole width.

## LLLM
#### A/B testing
* A/B testing is the process of comparing two variations of a page element, usually by testing users' response to variant A vs. variant B and concluding which of the two variants is more effective.

## Amazon
#### How do you troubleshoot a site that just returns a blank white screen?
1. checking the networks
2. browser dev tool to check the request, http response code if 500(server error), 400(client error).
3. check the console.log if any error
3. if response code is 200, check if any of the request takes a long time.

#### click a button in the DOM, what will happen for the DOM and scripting?

#### this keyword
* In JavaScript, the this keyword refers to an object.
* In an object method, this refers to the object.
* Alone, this refers to the global object.In a function, this refers to the global object.In a function, in strict mode, this is undefined.
* In an event, this refers to the HTML element that received the event.

1. function.call(): first argument specify this object, the rest the argument of the function;
1. function.apply(): similar to call, call takes arguments separately, apply takes arguments as an array;
1. function.bind() method has to be used to prevent loosing this.

#### Give us example of great software library that you have worked with. What made it great? What did you not like about it?
* React(library): Advantages:
1. It's easy to learn and use. It's a library.
2. We can build reusable components. 
3. It's using virtual DOM (use a diffing algorithm to compare the previous virtual DOM and the next virtual DOM and figure out a best way to update the real DOM )
4. it's using JSX, which is a mix of html and js. It helps prevent injection attacks, while angular is vulnerable to injection attacks.
* Disadvantages:
1. Lack of proper documentation.
2. JSX is making html not clean.


## Doordash
1. should data fetching do at parent or component itself?
* Data Fetching at the Parent Level: 
1. Centralized Control, Easier State Management
2. Enables optimizations such as caching, memoization, and avoiding redundant API calls
* Data Fetching at the Component Level:
1. Component more independent, can be reusable



Angular (framework)
* Advantages:
1. angular is using typescript,  which will reduce the runtime error and is great for growing teams.
2.  It provides all solutions for front end problems such as router, HttpClient. We can also use observables to transfer data inside the application, which helps handle the complete logic.
3. long-term support: google support angular, Microsoft support typescript and rxjs.
* Disadvantages:
1.  It has a high learning curve because it provides a lot of front end solutions that need to be learnt.
2. I personally think that my js skill will get weak if I continue using angular.

#### why the page is loading slowly?
* Minify Resources;
* Reduce the Number of Server Calls;
* Compress Files;
#### how to optimize request when server is far away?
* reduce payload

#### how to measure if UI effectiveness(if there is a crash)?
* Average Time on Task.
* Task Completion Rate.
* Error Occurrence Rate.

#### How to reduce page loading time?
* first-time loading: server-side rendering(the ability of an application to contribute by displaying the web-page on the server instead of rendering it in the browser.)
* second-time loading: caching, prefetching,
* long-list of data: lazy loading or server side pagination.

#### How would you check the performance
* Chrome Dev tools to check the network.
* Lighthouse to generate the report.
* React profiler components to wrap the components that we want to test on. To check the render time of these components.

