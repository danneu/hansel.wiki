## Creating responses

``` swift
Response() // skeleton 200 response, useful at the start of a chain
Response(.Error)
Response(.Ok, headers: [("X-Test", "example")])
```

## Updating response status

#### response.setStatus(Status)

``` swift
res.setStatus(.Ok)         // 200
res.setStatus(.BadRequest) // 400
res.setStatus(.Error)      // 500
```

Look at Status.swift for a list of statuses.

## Updating response body

#### response.none()

Clears the body. Sets `Content-Length` to 0.

#### response.text(String)

Sets `text/plain` body.

#### response.html(String)

Sets `text/html` body. Pass in anything that conforms to `HtmlConvertible` which includes Strings and Hansel's built-in `d` templating library.

**Important**: The HTML is escaped by default. Wrap the string in the `SafeString.Safe()` enum to opt out.

``` swift
res.html("<h1>hello</h1>")              //=> &lt;h1&gt;hello&lt;/h1&gt;
res.html(.Safe("<h1>hello</h1>"))       //=> <h1>hello</h1>
res.html(d.h1("hello"))                 //=> <h1>hello</h1>
res.html(d.h1("<h1>hello</h1>"))        //=> <h1>&lt;h1&gt;hello&lt;/h1&gt;</h1>
res.html(d.h1(.Safe("<h1>hello</h1>"))) //=> <h1><h1>hello</h1></h1>
```

#### try response.json(Any)

Sets `application/json` body. Throws if input cannot be encoded.

``` swift
res.json(["hello": 42])
res.json([42, 42, 42])
```

#### response.bytes([UInt8], type: String?)

Set body to byte array. Pass it a `Content-Type` string if you have one (like "image/png"), else it defaults to "application/octet-stream".

#### response.stream(FileStream, type: String?)

A `FileStream` is basically a file path with some `stat` info (modified-at timestamp and file size).

When the response is ready to be sent to the client, the data at the path is streamed to the client instead of being read entirely into memory. If you know the `Content-Type` you can pass it in as the `type` argument.

This is used by the static file serving middleware, for example.

## Redirection

**Note**: 302 is `.MovedPermanently`, 302 is `.Found`.

#### response.redirect

``` swift
res.redirect("/foo")
res.redirect("/foo", .MovedPermanently)
```

302 (temporary redirect) by default. If you pass in a status, it must be a redirect status, else it defaults back to 302.

#### response.redirectBack

``` swift
response.redirectBack(request)
response.redirectBack(request, altUrl: "/login")
```

Redirects client from where they came from "referrer header". If there is no referrer, then client will get
redirected to "/" unless you supply `altUrl`.

## response.finalize()

A special function that is called right before the response is sent to the client/socket.

It ties up loose ends like setting default Content-Type.