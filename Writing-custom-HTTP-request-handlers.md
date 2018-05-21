Request handlers are functions with a specific prototype that can be bind to a server's request dispatcher.  
They return nothing and only accept fixed formal parameters.  
For convenience a helper macro is provided to implement these functions trough the ```httpRequestHandler.hpp``` header.   

Typical implementation:
```c++
#include <httpRequestHandler.hpp>

IMPLEMENT_HTTP_REQUEST_HANDLER( customHandler )
{
// Handling code
}
```

This syntax creates a function named **customHandler** which can be used as request handler by a HTTP server.  
Binding is done as follows:

```c++
// Assume a HTTP Server is already instantiated, with name **server**
// We'll bind our fresh new handler to manage GET requests

server.GET_requestHandler = customHandler ;

// From now on, every time the server receiver a GET request **customHandler** is invoked
```

Handlers for GET and HEAD requests are automatically assigned upon server instatiation to conform to the standard.  
Other requests by default are not handled so for them the server emits a response code ```405 METHOD NOT ALLOWED```.  
  
The library can handle all the standard request types, respective handlers can be assigned to the following attributes:

```
GET_requestHandler
HEAD_requestHandler
POST_requestHandler

```