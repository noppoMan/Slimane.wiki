# The Basic

```swift
app.use(.get, "/articles/:id") { request, response, responder in
    var response = response
    response.text("Hello World")
    responder(.respond(response))
}
```

# Available Methods
* get
* options
* post
* put
* patch
* delete
* other(method: String)

# Routing with Request Parameters


## Static Parameters

```swift
app.use(.get, "/articles/:id") { request, response, responder in
    var response = response
    response.text("Article ID is: \(req.params["id"]!)")
    responder(.respond(response))
}
```

## Wild Card
 Not implemented yet.

# With Middlewares

```swift
app.use(.get, middlewares: [JWTAuthenticatable], "/users/secret") { request, response, responder in
 ....
}
```