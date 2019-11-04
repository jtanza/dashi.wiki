Dashi is a pretty small and simple web server. As a direct result of that, the API is small and (hopefully) easy to reason about. This wiki is broken up into parts based around the API. Along with this wiki, users are encouraged to read the source code as (again) it is not very large and is fairly well documented. 

Along with that it is worth mentioning that for those interested in `java.nio` and socket event multiplexing, Dashi may also prove to be a useful learning tool in exploring the abstractions offered there.

Lastly, as was mentioned in the README, At this moment Dashi is not for production use (completely lacks any means of authentication) but is well suited for testing/dev environments. Along with that, this project is still a work in progress and as such the API is subject to change slightly. 

### Quick Start

Build!

```
$ git clone https://github.com/jtanza/dashi.git && cd dashi
$ mvn clean install
```

And you're off!

```
HttpServer.builder(new RequestDispatcher()
    .addHandler(new RequestHandler(GET,    "/users/{id}", r -> Response.ok(userDao.getUser(r.getPathVariable("id")))))
    .addHandler(new RequestHandler(POST,   "/users",      r -> Response.ok(userDao.createUser(r.getBody()))))
    .addHandler(new RequestHandler(PUT,    "/users/{id}", r -> Response.from(NO_CONTENT).body(userDao.edit(r.getPathVariable("id")))))
	.addHandler(new RequestHandler(DELETE, "/users/{id}", r -> Response.ok(userDao.delete(r.getPathVariable("id")))))
).build().serve();
```
