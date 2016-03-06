*Dumped the "JSON Decoder" section from the README here so I can replace it with something more concise*

- Implementation: [Sources/JD.swift](https://github.com/danneu/hansel/blob/master/Sources/JD.swift)
- Elm's [Json.Decode docs](http://package.elm-lang.org/packages/elm-lang/core/3.0.0/Json-Decode)

I really like @evancz's declarative decoder abstraction in [Elm][elm],
so I threw together a Swift impl thanks to @czechboy0's work on [Jay][jay],
the parser.

Hansel's `Decoder<T>` either decodes json into Swift value `T`
or it throws an error which gets converted into a `400 Bad Request` by
default.

It's all in Hansel's `JD` namespace.

``` swift
JD.decode(Decoder<T>, JsonValue) -> Result<ErrorString, T>
```

Some examples:

| JSON                                | Decoder             |     Result         
| ----------------------------------- |--------------------| ----------------------------------------|
| `"foo"`                           | `JD.string`                                                   |  `.Ok("foo")`   
| `42`                              | `JD.int`                                                      |  `.Ok(42)`     
| `[1, 2, 3, 4]`                    | `JD.array(JD.int)`                                            |  `.Ok([1, 2, 3])`   
| `["a", 2, "c", 4]`                | `JD.oneOf([JD.string, JD.int])`                               |  `.Ok(["a", 2, "c", 4])`
| <pre>{<br>  "status": 200,<br>  "headers": []<br>}</pre>  | `("status" => JD.int)`                                        |  `.Ok(200)`             
| `{"a": { "b": { "c": 42 }}}`      | `["a", "b", "c"] => JD.int`                                   |  `.Ok(42)`    
| `{"id": 42, "name": "amy"}`       | <pre>JD.object2(User.init,<br>  "id" => JD.int,<br>  "name" => JD.string)</pre>      |  `.Ok(User(42, "amy"))`
| `[null, "x", null]`               | `JD.array(JD.oneOf([JD.string, JD.null("x")]))`               |  `.Ok(["x", "x", "x"])`  

When reading the request json (`try request.json()`), you can pass in a `Decoder`.
If the decode fails, an error is thrown. If it's successful, the decoded
Swift value returns.

``` swift
let handler: Handler = { request in
  // decodes {"uname": String, "pass": String} into tuple (String, String)
  let decoder = JD.object2({ ($0, $1) }, "uname" => JD.string, "pass" => JD.string)
  let (uname, pass) = try req.json(decoder)
  // authenticate user ...
}
```

Here's a hansel application that expects you to send it a JSON array
of numbers (e.g. `[50, 25, 1]`) and it will respond with the sum
(e.g. `{ "sum": 76 }`):

``` swift
let handler: Handler = { request in 
  let nums = try request.json(JD.array(JD.int))
  let sum = nums.reduce(0, combine: +)
  return try Response().json(["sum": sum])
}
```

```
$ curl -H 'Content-Type: application/json' -d '[1, 2, 3]' http://localhost:3000
HTTP/1.1 200 OK
content-type: application/json
content-length: 9

{
  "sum": 6
}
```

For a more complex example, this handler parses an array of objects from
the request body into `[Shape]`, using the `"tag"` field of each object
to determine the decoder to use.

``` swift
// example request payload: [
//   {"tag": "circle", "radius": 1},
//   {"tag": "rectangle", "width": 8, "height": 2},
//   {"tag": "circle", "radius": 7}
// ]

enum Shape {
  case Rectangle (Double, Double)
  case Circle (Double)
}

let tagToShape = { tag in 
  switch tag {
  case "rectangle":
    return JD.object2({ .Rectangle($0, $1) },
      "width" => JD.double,
      "height" => JD.double)
  case "circle":
    return JD.object1({ .Circle($0) }, "radius" => JD.double)
  }
}

let handler: Handler = { request in
  let decoder = JD.andThen("tag" => JD.string, tagToShape)
  let shape = try request.json(decoder)

}
```


[elm]: http://elm-lang.org/
[evancz]: https://github.com/evancz
[jay]: https://github.com/czechboy0/Jay
