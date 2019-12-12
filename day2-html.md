1. What’s new in HTML5         
semantic HTML       
 `<section>` defines sections of pages.   
`<header>` defines the header of a page.   
`<footer>` defines the footer of a page.   
`<nav>` defines the navigation on a page.   
`<article>` defines the article or primary content on a page.    
`<aside>` defines extra content like a sidebar on a page.  
`<figure>` defines images that annotate an article.     
1. [Semantic HTML](https://medium.com/adalab/the-importance-of-semantic-html-78e74fb75ff0)   
Clearer code and easier to maintain.     
Help your site be accessible for screen readers (disabled people).    
Improve your SEO positioning. 
1. > SEO stands for Search Engine Optimization, which is the practice of increasing the quantity and quality of traffic to your website through organic search engine results.       全称是搜索引擎优化，通俗点说就是1、让更多的用户通过搜索引擎搜到你的网站2、让更多的用户喜欢你的网站(从而增加粘性与转化率)
1. meta tag in HTML     
The meta tag is used to specify the important keyword related to the HTML document.    
used for **viewport** for mobile, **SEO**, **charset**.  
    > responsive design: Responsive Web Design is about using HTML and CSS to automatically resize, hide, shrink, or enlarge, a website, to make it look good on all devices (desktops, tablets, and phones):   
how to realize:   
1, A <meta> viewport element gives the browser instructions on how to control the page's dimensions and scaling.; 2, css media query.   
`<meta name="viewport" content="width=device-width, initial-scale=1.0">`
1. What is iframe and how it works    
An iframe is used to display a web page within a web page.    
`<iframe src="demo_iframe.htm" height="200" width="300"></iframe>`
1. What is Character Encoding   
A character encoding tells the computer how to interpret raw zeroes and ones into real characters. It usually does this by pairing numbers with characters. Words and sentences in text are created from characters and these characters are grouped into a character set. UTF-8， ASCII， unicode.     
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
1.Cookie 是浏览器访问服务器后，服务器传给浏览器的一段数据。   
2.浏览器需要保存这段数据，不得轻易删除。  
3.此后每次浏览器访问该服务器，都必须带上这段数据。       
Cookies are primarily for server-side reading (can also be read on client-side), localStorage and sessionStorage can only be read on client-side.    
Size must be less than 4KB.    
Cookies can be made secure by setting the httpOnly flag as true for that cookie. This prevents client-side access to that cookie    
1. What does a DOCTYPE do  
Doctype stands for Document Type Declaration. It informs the web browser about the type and version of HTML used in building the web document. This helps the browser to handle and load it properly.    
1. Can a web page contain multiple `<header>` /`<footer>` elements?      
You can use multiple `<header>` and `<footer>` in only one page, since it's semantically right: the page (`<body>`) itself should contain only one of each at direct child, but you can use other ones in specific containers as `<article>` which can have semantical `<header>` and `<footer>` attached (direct child) of them    
1. Why is it generally a good idea to position CSS `<link>`s between `<head></head>` and JS `<script>`s just before `</body>`? 
HTML is loaded line by line.  
For `<script>`:  if it was to be added at the top, it would make the page rendering slow and thus it would take more time for page load. Moreover since the DOM won't be rendered fully, JS won't be able to manipulate the elements.     
For `<link>`: CSS files are linked in the head because they get applied regardless of DOM already rendered or not.
if it is linked at the end, then the page will “flicker”: it will show plain HTML content and then readjust it, which is not considered good user experience. 
1. [What are `defer` and `async` attributes on a <script> tag](https://bitsofco.de/async-vs-defer/)   
The async attribute is used to indicate to the browser that the script file can be executed asynchronously. The HTML parser does not need to pause at the point it reaches the script tag to fetch and execute, the execution can happen whenever the script becomes ready after being fetched in parallel with the document parsing.  
`<script async src="script.js"> `   
The defer attribute tells the browser to only execute the script file once the HTML document has been fully parsed.    
`<script defer src="script.js">`   
1. [What is DOM](https://bitsofco.de/what-exactly-is-the-dom/)      
Document Object Model. The DOM is an object-based representation of the source HTML document. The DOM is an interface to an HTML document. It is used by browsers as a first step towards determining what to render in the viewport, and by Javascript programs to modify the content, structure, or styling of the page.   
1. XHTML vs HTML5   
XHTML is hybrid between HTML and XML, whereas HTML5 is a version of HTML. XHTML and HTML are two different ways of representing markup. ... XHTML has some restrictions about what tags can be nested inside each other. XHTML is stricter version of HTML; HTML5 is an upgrade of HTML.       
1. 508 policy / accessibility / aria    
508 requires that all electronic and information technology that is developed by or purchased by the Federal Agencies be accessible by people with disabilities.   
Accessible Rich Internet Applications (ARIA) is a set of attributes that define ways to make web content and web applications (especially those developed with JavaScript) more accessible to people with disabilities. It supplements HTML so that interactions and widgets commonly used in applications can be passed to assistive technologies when there is not otherwise a mechanism.   
`<div id="percent-loaded" role="progressbar" aria-valuenow="75" `
     `aria-valuemin="0" aria-valuemax="100">`
`</div>`
