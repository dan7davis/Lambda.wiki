# Wanted
Imagine an intervention (e.g. a study planner or a search engine) that is not added directly as custom HTML element to one or more edX pages in a course, but simply added as an `<iframe>` element. edX supports `iframes` and in general this is a good idea to make writing and testing code much easier (no constant copy and pasting into a custom edX HTML element).

# What's the problem?
`iframes` are a good option, as long as no data from the user is required. 

But what if data needs to be exchanged between edx and the `iframe` (e.g. click data, user profile data, discussion forum data)?

Setting up a communication channel between a parent page (i.e. the edx portal) and an `iframe` (the intervention) is [messy](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage). 

In addition, if for instance our `iframe` wants access to some edx content (e.g. the search engine should also display search results from the edx forum), the browser that makes the HTTP request needs to send the edx cookie (which contains the authentication token) along with the request from the `iframe`; if the cookie is not send along, the edx content cannot be accessed. 
As the `iframe` is not hosted on the edx.org server, this requires [Cross-Origin Resource Sharing](https://www.html5rocks.com/en/tutorials/cors/) or CORS. Withouth CORS, the browser still executes the request from the `iframe`, but for security reasons the browser does not send the edx cookie along (without the cookie no edx content can be accessed). 

The server needs to be configured to allow CORS, by default it is disabled. Whether or not a server supports CORS is visible in the HTTP header sent in response to an HTTP request to the server: if the header `Access-Control-Allow-Credentials` is set to `true`, CORS is allowed; if the header is not sent, [it defaults to `false`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Credentials) and CORS is disabled. Right now, edx.org does not set this header and thus easy use of an `iframe` is not possible (once more: if the `iframe` needs to access data from edx.org).

# Solution
None yet.