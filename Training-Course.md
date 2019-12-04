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
An iframe is used to display a web page within a web page.    
`<iframe src="demo_iframe.htm" height="200" width="300"></iframe>`
1. SEO   
SEO stands for Search Engine Optimization, which is the practice of increasing the quantity and quality of traffic to your website through organic search engine results.    
全称是搜索引擎优化，通俗点说就是1、让更多的用户通过搜索引擎搜到你的网站2、让更多的用户喜欢你的网站(从而增加粘性与转化率)
1. What is Character Encoding   
A character encoding tells the computer how to interpret raw zeroes and ones into real characters. It usually does this by pairing numbers with characters. Words and sentences in text are created from characters and these characters are grouped into a character set. UTF-8， ASCII， unicode.
1. What’s new in HTML5    
 `<section>` defines sections of pages.
`<header>` defines the header of a page.
`<footer>` defines the footer of a page.
`<nav>` defines the navigation on a page.
`<article>` defines the article or primary content on a page.
`<aside>` defines extra content like a sidebar on a page.
`<figure>` defines images that annotate an article.    
1. Canvas vs SVG   
![compare](images/compare.png)
1. Cookie vs SessionStorage vs LocalStorage   
LocalStorage        
Stores data with no expiration date, and gets cleared only through JavaScript, or clearing the Browser cache / Locally Stored Data.    
Storage limit is the maximum amongst the three      
SessionStorage         
The sessionStorage object stores data only for a session, meaning that the data is stored until the browser (or tab) is closed.
Data is never transferred to the server.
Storage limit is larger than a cookie (at least 5MB).    
Cookie     
Stores data that has to be sent back to the server with subsequent requests. Its expiration varies based on the type and the expiration duration can be set from either server-side or client-side (normally from server-side).
Cookies are primarily for server-side reading (can also be read on client-side), localStorage and sessionStorage can only be read on client-side.    
Size must be less than 4KB.    
Cookies can be made secure by setting the httpOnly flag as true for that cookie. This prevents client-side access to that cookie    
1. What does a DOCTYPE do  
Doctype stands for Document Type Declaration. It informs the web browser about the type and version of HTML used in building the web document. This helps the browser to handle and load it properly.    
1. Can a web page contain multiple <header> /<footer> elements?      
You can use multiple <header> and <footer> in only one page, since it's semantically right: the page (<body>) itself should contain only one of each at direct child, but you can use other ones in specific containers as <article> which can have semantical <header> and <footer> attached (direct child) of them    
1. Why is it generally a good idea to position CSS <link>s between <head></head> and JS <script>s just before </body>?   
HTML is loaded line by line. if it was to be added at the top, it would make the page rendering slow and thus it would take more time for page load. Moreover since the DOM won't be rendered fully, JS won't be able to manipulate the elements. CSS files are linked in the head because they get applied regardless of DOM already rendered or not.
if it is linked at the end, then the page will “flicker”: it will show plain HMTL content and then readjust it, which is not considered good user experience. 
1. [What are `defer` and `async` attributes on a <script> tag](https://bitsofco.de/async-vs-defer/)   
The async attribute is used to indicate to the browser that the script file can be executed asynchronously. The HTML parser does not need to pause at the point it reaches the script tag to fetch and execute, the execution can happen whenever the script becomes ready after being fetched in parallel with the document parsing.   
The defer attribute tells the browser to only execute the script file once the HTML document has been fully parsed.
1. [What is DOM](https://bitsofco.de/what-exactly-is-the-dom/)      
The DOM is an interface to an HTML document. It is used by browsers as a first step towards determining what to render in the viewport, and by Javascript programs to modify the content, structure, or styling of the page.   
1. XHTML vs HTML5   
XHTML is hybrid between HTML and XML, whereas HTML5 is a version of HTML. XHTML and HTML are two different ways of representing markup. ... XHTML has some restrictions about what tags can be nested inside each other. XHTML is stricter version of HTML; HTML5 is an upgrade of HTML.       
1. Where should we put `<link>` and `<script>` and why?     
It is a best practice to put JavaScript `<script>` tags just before the closing `</body>` tag.   
he HTML `<link>` tag is used for defining a link to an external resource. It is placed in in the `<head>` section of the HTML document.    
1. 508 policy / accessibility / aria    
508 requires that all electronic and information technology that is developed by or purchased by the Federal Agencies be accessible by people with disabilities.   
Accessible Rich Internet Applications (ARIA) is a set of attributes that define ways to make web content and web applications (especially those developed with JavaScript) more accessible to people with disabilities. It supplements HTML so that interactions and widgets commonly used in applications can be passed to assistive technologies when there is not otherwise a mechanism.   
`<div id="percent-loaded" role="progressbar" aria-valuenow="75" `
     `aria-valuemin="0" aria-valuemax="100">`
`</div>`
