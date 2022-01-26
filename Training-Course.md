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
  