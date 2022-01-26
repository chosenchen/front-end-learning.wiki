## CVS Questions
#### 1. Responsive Design
1. Responsive Web Design is about using HTML and CSS to automatically resize, hide, shrink, or enlarge, a website, to make it look good on all devices (desktops, tablets, and phones);
2. how to realize:      
2.1. A viewport element gives the browser instructions on how to control the page's dimensions and scaling;   
    `<meta name="viewport" content="width=device-width, initial-scale=1.0">. `     
2.2. css media query. set a master layout, flex box, Grid, fluid layouts.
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
Store state in the store. store will dispatch the action to reducer.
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