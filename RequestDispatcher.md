The `RequestDispatcher` is responsible for delegating user generated `RequestHandler`s[]() to incoming client HTTP requests as they are received over the network. 

### Serving Static Resources

Serving static resources is accomplished via `RequestDispatcher#addResourcePath`. Once configured, this path is scanned for static resources to serve on matching client requests. Internally, filenames and their corresponding files are simply wrapped in a `RequestHandler` and served to client when requested. 

Note that these static files **must** be located in a subdirectory of `src/main/resources` of your project. It is only necessary however for client requests to include the filename directly. For example, a file located under `src/main/resources/web/index.html` will be served on client requests of the form `GET /index.html`.