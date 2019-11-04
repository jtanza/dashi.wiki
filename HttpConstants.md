For convenience, a collection of HTTP specific message values have been provided in `com.tanza.dashi.HttpConstants`. A best effort attempt was made to provide as many as the more common values as possible, but the list is far from complete. Dashi has been designed however to accept string literals in all places where constants are expected. 

For example, it is possible to build a `Response` from either a `HttpConstants.StatusCode` or a reason phrase/ code combo. 

```
Response.from(StatusCode.OK);
Response.from("I'm a teapot", 418);
```