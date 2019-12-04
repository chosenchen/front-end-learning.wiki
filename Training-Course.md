# Questions
## day1
What happens when you type an URL in the browser and press enter?
* The browser checks the cache for a DNS record to find the corresponding IP address of maps.google.com.

First, it checks the browser cache. The browser maintains a repository of DNS records for a fixed duration for websites you have previously visited. So, it is the first place to run a DNS query.__
Second, the browser checks the OS cache. If it is not found in the browser cache, the browser would make a system call (i.e. gethostname on Windows) to your underlying computer OS to fetch the record since the OS also maintains a cache of DNS records.
Third, it checks the router cache. If it’s not found on your computer, the browser would communicate with the router that maintains its’ own cache of DNS records.
 Fourth, it checks the ISP cache. If all steps fail, the browser would move on to the ISP. Your ISP maintains its’ own DNS server which includes a cache of DNS records which the browser would check with the last hope of finding your requested URL.
* If the requested URL is not in the cache, ISP’s DNS server initiates a DNS query to find the IP address of the server that hosts maps.google.com.
* Browser initiates a TCP connection with the server.
* The browser sends an HTTP request to the web server.
* The server handles the request and sends back a response.The browser displays the HTML content.
 

## day2-HTML
1. HTML5
1. [Semantic HTML](https://medium.com/adalab/the-importance-of-semantic-html-78e74fb75ff0)   
Clearer code and easier to maintain.     
Help your site be accessible for screen readers (disabled people).    
Improve your SEO positioning. 
    > SEO stands for Search Engine Optimization, which is the practice of increasing the quantity and quality of traffic to your website through organic search engine results.       

1. meta tag in HTML     
The meta tag is used to specify the important keyword related to the HTML document.    
used for **viewport**, **SEO**, **charset**.  
    > responsive design: 1, meta tag; 2, css media query.
1. What is iframe and how it works
1. SEO
1. What is Character Encoding
1. Semantic html 
1. What’s new in HTML5
1. Canvas vs SVG
1. Cookie vs SessionStorage vs LocalStorage
1. What does a DOCTYPE do
1. Can a web page contain multiple <header> /<footer> elements?
1. Why is it generally a good idea to position CSS <link>s between <head></head> and JS <script>s just before </body>?
1. What are `defer` and `async` attributes on a <script> tag
1. What is DOM
1. XHTML vs HTML5
1. Where should we put <link> and <script> and why
1. 508 policy / accessibility / aria

