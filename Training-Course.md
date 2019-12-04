# Questions
## day1
What happens when you type an URL in the browser and press enter?
* The browser checks the cache for a DNS record to find the corresponding IP address of maps.google.com.
In order to find the DNS record, the browser checks four caches.
_● First, it checks the browser cache. The browser maintains a repository of DNS records for a fixed duration for websites you have previously visited. So, it is the first place to run a DNS query._
_● Second, the browser checks the OS cache. If it is not found in the browser cache, the browser would make a system call (i.e. gethostname on Windows) to your underlying computer OS to fetch the record since the OS also maintains a cache of DNS records._
_● Third, it checks the router cache. If it’s not found on your computer, the browser would communicate with the router that maintains its’ own cache of DNS records._
_● Fourth, it checks the ISP cache. If all steps fail, the browser would move on to the ISP. Your ISP maintains its’ own DNS server which includes a cache of DNS records which the browser would check with the last hope of finding your requested URL._
* If the requested URL is not in the cache, ISP’s DNS server initiates a DNS query to find the IP address of the server that hosts maps.google.com.
Browser initiates a TCP connection with the server.
The browser sends an HTTP request to the web server.
The server handles the request and sends back a response.The browser displays the HTML content.
 

## day2
