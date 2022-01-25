## CVS Questions
### 1. Responsive Design
1. Responsive Web Design is about using HTML and CSS to automatically resize, hide, shrink, or enlarge, a website, to make it look good on all devices (desktops, tablets, and phones):
2. set a master layout, flex box, Grid, fluid layouts, media queries.
### 2. How to handle Cross-browser issue
1. Polyfills in angular makes the application compatible for different browsers.
1. Do cross-browser testing, Using mobile/desktop browser emulators for each browser.
3. CSS Reset - Every browser has different default CSS rules that they follow. Use Frameworks like Bootstrap.
### 4. can you explain hit the link and what happens next? 
The browser checks the cache for a DNS record to find the corresponding IP address of maps.google.com.   
_**First, it checks the browser cache.** The browser maintains a repository of DNS records for a fixed duration for websites you have previously visited. So, it is the first place to run a DNS query._   
_**Second, the browser checks the OS cache.** If it is not found in the browser cache, the browser would make a system call (i.e. gethostname on Windows) to your underlying computer OS to fetch the record since the OS also maintains a cache of DNS records._  
_**Third, it checks the router cache.** If it’s not found on your computer, the browser would communicate with the router that maintains its’ own cache of DNS records._   
_**Fourth, it checks the ISP cache.** If all steps fail, the browser would move on to the ISP. Your ISP maintains its’ own DNS server which includes a cache of DNS records which the browser would check with the last hope of finding your requested URL._        
If the requested URL is not in the cache, ISP’s DNS server initiates a DNS query to find the IP address of the server that hosts maps.google.com.    
Browser initiates a TCP connection with the server.   
The browser sends an HTTP request to the web server.   
The server handles the request and sends back a response.The browser displays the HTML content.  
### 5. Deployment process. After you merge, what happened? How do you deploy your code?
       After local development, coding, unit test, git commit push to GitHub. 
### 7. Unit test, Ngrx, how update state. 
     Store state in the store. store will dispatch the action to reducer.
### 8. Coding: show me how to create service. By angular cli
### 9. Get api, inside service, inject HttpClient,
### 10. How do you use angular lifecycle hook?
### 11. Reduce Valunability as a developer? Safety: route guard.
### 12. Any questions for us. A brief introduction for the project.