Middleware is functions that have access to the http request, the http response, and the next function in the application' s request-response cycle.

# Handy

```swift
app.use { request, response, responder in
    do {
        try doSomething()
        responder(.next(request, response)) // Chaining to the next middleware or route
    } catch {
        responder(.error(error)) // Go to `catch` handler
    }
}
```

# Middleware Protocol

```swift
struct FooMiddleware: Middleware {
    func respond(_ request: Request, _ response: Response, _ responder: @escaping (Chainer) -> Void) {
      do {
          try doSomething()
          responder(.next(request, response)) // Chaining to the next middleware or route
      } catch {
          responder(.error(error)) // Go to `catch` handler
      }
    }
}

app.use(FooMiddleware())
```