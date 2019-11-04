`RequestHandler`s are how users interface with client HTTP requests that are received over the network. 

More formally, a `RequestHandler` encapsulates the user defined logic of how to respond to an incoming client request matching a specified `RequestHandler#method` and `RequestHandler#path`. The most important aspect of a `RequestHandler` however is its `action`. This attribute defines the functionality that is applied to incoming requests received. The composition of this functionality is intentionally simple however: a user is given a `Request` and is expected to return a `Response`. That's it. 

### Variable Paths
Providing variable path routes and receiving their corresponding values is initiated through the syntax provided to `RequestHandler#path`. To construct a variable segment path, a user can provide a resource path with variable segments surrounded by a `{}`. For example, given an `path` of `/users/{userId}/orders/{orderId}`, the corresponding handler will match any request with variable values in `{userId}` or `{orderId}`. The value of these variable identifiers are then simply retrieved via `Request#getPathVariable`. Note that placeholder values for variable segments must be alphanumeric only.

### Default Handlers
Any requests that do not have a matching path/method, (i.e. requests for which users have not provided a `RequestHandler`) simply result in a `404` response returned to the client. This is handled transparently by Dashi.