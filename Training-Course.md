# Day 1
## questions
1. SVN and TFS: centralized version controll system.     
means the version history is stored in a central server.    
needs two element: the server and the local copy of the file.   
but, requires you to be connected to the central repo;   
requires you to resolve conflicts manually.   
1. GIT:    
distributed version controll system, which keep track of difference in the file system, it records who made what changes and when; revert back at any time;     
coordinated work between multiple developers;      
local and remote repos.  
1. git and gitHub        
Despite their similar names, Git and GitHub are not the same thing. They work together, but they are their own distinct beasts.     
Git allows us to save specific versions of our work in a local repository on our computer.     
GitHub is an online Git project repository hosting service, which means it holds the directories that contain all the files and folders that make up our projects.          
GitHub also allows teams to work seamlessly together (most of the time) on the same codebase. Everyone on a team can pull down a local version of the repo on GitHub, and then, as work is done, the code is committed and pushed from the developer’s local repo and added to the repo on GitHub.              
1. What is HTTP protocol and how it works?    
 HTTP is the underlying protocol used by the World Wide Web and this protocol defines how messages are formatted and transmitted, and what actions Web servers and browsers should take in response to various commands.   
1. HTTP method  
GET is used to request data from a specified resource.  
POST is used to send data to a server to create/update a resource.    
PUT is used to send data to a server to create/update a resource.  
HEAD is almost identical to GET, but without the response body.   
The DELETE method deletes the specified resource.   
The OPTIONS method describes the communication options for the target resource. 
1. nvm: node version manager        
Multiple Node Environments are a Pain to Develop In Locally, NVM is the Easiest Way to Switch Node.js Environments on Your Machine.    
1. npm: node package manager   
to install packages in node.js
world's largest software registry
contains code package, use it to share package.     
1. Javascript and Node.js   
Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine. As an asynchronous event-driven JavaScript runtime, Node.js is designed to build scalable network applications.     
1. What happens when you type an URL in the browser and press enter?     
The browser checks the cache for a DNS record to find the corresponding IP address of maps.google.com.   
_**First, it checks the browser cache.** The browser maintains a repository of DNS records for a fixed duration for websites you have previously visited. So, it is the first place to run a DNS query._   
_**Second, the browser checks the OS cache.** If it is not found in the browser cache, the browser would make a system call (i.e. gethostname on Windows) to your underlying computer OS to fetch the record since the OS also maintains a cache of DNS records._  
_**Third, it checks the router cache.** If it’s not found on your computer, the browser would communicate with the router that maintains its’ own cache of DNS records._   
_**Fourth, it checks the ISP cache.** If all steps fail, the browser would move on to the ISP. Your ISP maintains its’ own DNS server which includes a cache of DNS records which the browser would check with the last hope of finding your requested URL._        
If the requested URL is not in the cache, ISP’s DNS server initiates a DNS query to find the IP address of the server that hosts maps.google.com.    
Browser initiates a TCP connection with the server.   
The browser sends an HTTP request to the web server.   
The server handles the request and sends back a response.The browser displays the HTML content.     
1. What is Git, and why should we use it?     
Git is a version control system (VCS). VCSs keep track of the differences in file systems at different points in time. We interact with Git from the command line. We use Git to commit changes to our project. These commits serve as snapshots in time (or versions) of the project. A project that uses Git has a complete history of the code changes made throughout its existence, which can be powerful if you want to look at the origin of a bug, or if you want to revert to an old version of a project. Git is used throughout the software development community, not only for web development - it gives developers a robust way to collaborate, share, and maintain code bases.    


# Day 2 Html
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

# Day 3 CSS
1. BEM (Block-Element- Modifier)     
1. Explain the three main ways to apply CSS styles to a web page    
  external part `<link>`  donn't need to write everything together.   
  style tag   `<style>`  seconde priority.   
  inline `<div style="">`   first priority, hard to debug   
   override        
1. What is CSS selector? Name some.   
  In CSS, selectors are patterns used to select the element(s) you want to style.   with property.<br>     
 `*` universal selector(everything)  classname, tagname.      
1. SASS(SCSS)/LESS   
Sass is a CSS pre-processor.It reduces repetition of CSS and saves time.   
1. CSS box model/ box-sizing
box model consist of element, padding, border.     
box-sizing property:defines how the width and height of an element are calculated: should they include padding and borders, or not. If you set box-sizing: border-box; on an element padding and border are included in the width and height.    content-box, not include.
1. CSS Flexbox   
layout
parent: display; flex-direction; flex-wrap; justify-content; align-items;    
children: order; flex-grow(ratio/proportion);flex-shrink; flex-basis(width)    
[guide to flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)     
1. CSS Grid  
It is a 2-dimensional system, meaning it can handle both columns and rows, unlike flexbox which is largely a 1-dimensional system.
```   
.container {
  grid-template-columns: 1fr 1fr 1fr;
}
```   
[guide to grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
1. CSS resetting   
it is hard to remember every layout default styles. Using a CSS Reset, CSS authors can force every browser to have all its styles reset to null, thus avoiding cross-browser differences as much as possible. 
```
/* CSS Reset */
#element { 
margin:0; 
padding:0; 
font-size:100%; 
line-height:1; 
}
```
```
/* #element rules: */
#element { 
margin:5px 0 10px; 
font-size:13px; 
line-height:1.5; 
}
```
1. What is a Grid System in CSS?
1. How would you approach fixing browser-specific styling issues?   
meta tag and media query.   
1. Describe pseudo-elements and discuss what they are used for   
A CSS pseudo-element is used to style specified parts of an element.   
For example, it can be used to:   
Style the first letter, or line, of an element.  
Insert content before, or after, the content of an element.
```
p::first-letter {
  color: #ff0000;
  font-size: xx-large;
}
h1::before {
  content: url(smiley.gif);
}  //[emoji]This is a heading. 
```
1. Responsive image in HTML5  
```
img {
  width: 100%;
  height: auto;
}
img {
  max-width: 100%;
  height: auto;
}
```
1. **CSS position**     
**static(default)**: normal flow; not affected by the top, bottom, left, and right properties.     
**relative**: an element with `position: relative;` is positioned relative to its normal position. Setting the top, right, bottom, and left properties of a relatively-positioned element will cause it to be adjusted away from its normal position.  (move)  
**fixed**: an element with `position: fixed;` is positioned relative to the viewport, which means it always stays in the same place even if the page is scrolled.The top, right, bottom, and left properties are used to position the element.    
**absolute**: An element with position: absolute; is positioned relative to the nearest **positioned ancestor**.(must positioned except static).  
**sticky**: An element with `position: sticky;` is positioned based on the user's scroll position.  toggles between relative and fixed. (`position: sticky; top:0;` )     
Elements are then positioned using the top, bottom, left, and right properties. However, these properties will not work unless the position property is set first. 

1. CSS Z-index   
z-index property specifies the stack/layer order of an element. default is 0. z-index:1 layer set on the top.       
1. Display:none vs visibility: hidden    
display property to none. hides an element, the page will be displayed as if the element is not there.    
visibility:hidden; also hides an element. However, the element will still take up the same space as before. The element will be hidden, but still affect the layout.    
1. What kind of grid system did u use before
1. coding a website to be responsive vs using a mobile-first strategy
website responsive: add @media screen and (max-width: 800px)  
mobile-first strategy: add  @media screen and (min-width: 800px)
1. How could you center the items  
```
.form-container{   
    position: fixed;      
    width:100%;   
    max-width: 50rem;   
    top:50%;   
    left:50%;  
    transform: translate(-50%, -50%);   
}
```    
`margin：auto;` only for horizontally centered.    
`flexbox: dispaly: flex; justify-content: center; align-items: center;`     
`text-aligh: center `  for text.
1. form, table, input  
form: submit all the data on the form.
```
<table style="width:100%">
  <tr>
    <th>Firstname</th>
    <th>Lastname</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td>
    <td>50</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>Jackson</td>
    <td>94</td>
  </tr>
</table>
```
1. `<input type="submit">` vs <`input type="button"> ` vs `<button></button>`     
will trigger submit event, button not.   
button tag could contain something inside.   
1. input name="x" and label for="x"    
combine them together and trigger the same thing.
1. em, rem   
While em is relative to the font-size of its direct or nearest parent, rem is only relative to the html (root) font-size.      
