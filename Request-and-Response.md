The `Request` and `Response` are structs where most of their methods are non-destructive and return a new struct.

The goal of their API is to be chainable.

They implement some of the same protocols and thus have some methods in common which we'll enumerate here.

## HeaderList protocol

Headers are just key/value tuples: `typealias Header = (String, String)`.

Both the Request and Response implement the HeaderList protocol which exposes methods for reading and writing headers:

``` swift
  var headers: [Header] { get set }
  func getHeader (key: String) -> String?
  func setHeader (key: String, _: String?) -> Self
  func deleteHeader (key: String) -> Self
  func appendHeader (key: String, _: String) -> Self
  func updateHeader (key: String, _: String? -> String?) -> Self
```

**Important**: Header keys are case-insensitive. `req.getHeader("user-agent")`
and `req.getHeader("USER-AGENT")` and `req.setHeader("User-Agent", "foo")` all
refer to the same header.

#### var headers: [Header] { get }

e.g. `request.headers.count`

While accessible, you should instead prefer to use the following methods
instead of reading/updating the `headers` property directly.

#### func getHeader (key: String) -> String?

e.g. `request.getHeader("user-agent")`

If there are multiple headers with the same key, it returns the first one.

#### func setHeader (key: String, _: String?) -> Self

Deletes all the headers of this key and then creates one.

``` swift
response
  .setHeader("X-Test", "aaa")
  .setHeader("X-Test", "bbb")

response.headers // [("X-Test", "bbb")]
```

#### func deleteHeader (key: String) -> Self

Deletes all headers of this key.

#### func appendHeader (key: String, _ val: String) -> Self

Unlike `setHeader`, this always just concats a header to the list. Doesn't
touch the others, doesn't overwrite anything.

``` swift
response
  .appendHeader("X-Test", "aaa")
  .appendHeader("X-Test", "bbb")

response.headers // [("X-Test", "aaa"), ("X-Test", "bbb")]
```

#### func updateHeader (key: String, _ f: String? -> String?) -> Self

Pass it a function that takes the old value and returns the new value
at this header.

If no header of this key exists, it sets the header.

If multiple headers of this key exist, it acts on the first one and
deletes the rest.

``` swift
response
  .appendHeader("X-Test", "aaa")
  .appendHeader("X-Test", "bbb")
  .updateHeader("X-Test", { old in old.uppercaseString })

response.headers // [("X-Test", "AAA")]
```
