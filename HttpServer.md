The logic behind listening for and responding to client HTTP requests is contained exclusively  within `HttpServer`. As is stated in the README, within Dashi HTTP request processing relies heavily on the resources and abstractions provided in `java.nio`. Chiefly, interfacing with client requests is achieved through the use of readiness selection provided via `java.nio.channels.Selector` and its leverage of the underlying operating system. 

### Request Handling

When channels are ready to be be read from, their underlying HTTP request messages are parsed and immediately passed to `RequestHandler`s for processing in a separate thread pool. By default a `cachedThreadPool` is used as the worker pool which will dynamically grow and shrink as threads are requested. It is trivial for users to override this thread pool with one that better suits their application needs, however. 

```
HttpServer.builder(dispatcher).workerPool(Executors.newSingleThreadExecutor()).build().serve();
```

### Defaults

Attempts have been made to use sensible default values in most all places where configuration is possible. All these defaults can be overridden directly in `HttpServer#Builder`.

```
HttpServer.builder(dispatcher)
	.workerPool(Executors.newSingleThreadExecutor())
    .port(1024)
    .maxFormSize(1024 * 500)
    .build()
    .serve();
``` 