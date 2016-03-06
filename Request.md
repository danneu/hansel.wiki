
## Read URL parts

#### request.href: String

The full request url, `host` + `url`. (TODO: Prefix with scheme `http://`/`https://`)

`request.href //=> example.com/foo/bar?q=1`

#### request.url: String

The path + query params after the host.

`request.url //=> /foo/bar?q=1`

#### request.path: String

The resource path without the query params.

``` swift
request.url //=> /foo/bar?q=1
request.path //=> /foo/bar
```

#### request.query: [String: String]

Parses url query params into a dictionary.

``` swift
request.url //=> /foo/bar?a=1&b=2
request.query //=> ["a": "1", "b": "2"]
```

#### request.querystring: String

Unparsed url query params (without the `?`).

``` swift
request.querystring //=> a=1&b=2
request.query //=> ["a": "1", "b": "2"]
```

## Update request

#### request.setMethod(Method) -> Request

Changes the method ("GET", "POST", etc.) of the request.

`request.setMethod(.Get).setMethod(.Head).method //=> .Head`