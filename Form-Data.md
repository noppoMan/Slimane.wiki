Can get parsed form data throgh the req.formData when content-type is `application/x-www-form-urlencoded`.  
`request.formData` returns `URLEncodedForm`

```swift
app.use(BodyParser.URLEncoded())

app.use { request, _, _ in
    request.formData?["foo"]
}
```