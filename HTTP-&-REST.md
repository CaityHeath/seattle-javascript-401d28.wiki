## HTTP -> Hypertext Transfer Protocol
Http is stateless "it assumes very little about a particular system and does not keep state between different message exchanges"-Podila.  HTTP is a channel between a variety of hosts and clients that takes place over TCP server. Communication is delivered through the request and response pair.
Client initiates a request by asking the server for something 
--> Server delivers via a response

Requests are sent via **URL** -> Uniform Resource Locators

Request commands 
* Post -> **creates** a new resource and carries it to the new location. HTML form takes a Action =(page being posted to) Method=(Post)
* Get -> **fetch/read** the thing exists and can be located with the url, go get it!
* Put -> **update** an existing resource. You can't make a put request from a form like you can with a post
* Delete -> **delete** an existing resource
### CRUD

#### Errors 
* 2xx  tells the client that the req was successful 
   * 202 Accepted, 
   * 204 No content in the response body
* 3xx Redirection tells the client to take a different action like using a different url bc the req data moved. 
   * 301 Resource in a in new URL location
   * 303 Resource may be in a temporary URL location
   * 304 Not modified, use the resources cached copy
* 4xx Client Error tells the client its their fault by making a bad request. 
   * 400 request was malformed
   * 401 unauthorized
   * 403 forbidden 
   * 404 invalid: doesn't exist in the server
   * 405 invalid HTTP verb
   * 409 Conflict
* 5xx Server Error
   * 501 "Not implemented: the server does not yet support the requested functionality"
   * 503 "Service Unavailable: An internal system on the server has failed or the server is overloaded. 

________________________________________________________________________________________________________

### API Application Program Interface 

Api is a messenger between running software. Clients format requests to bring back specific data that meets the formatting of the API they are accessing.

### Representational State Transfer -> REST
Operates and relies on a stateless protocol -> HTTP
Can be used by any programming language 

### Endpoints 
The URL that the http requests are sent to ex: https://github.com/caityheath.
You can use the same URL but it must be used on different request commands. 


### Citations
podila, pavan. “HTTP: The Protocol Every Web Developer Must Know - Part 1.” Code Envato Tuts , 8 Apr. 18, [code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177](code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177).