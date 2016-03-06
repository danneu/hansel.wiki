
## URL

#### request.href: String

The full request url including `protocol`, `host`, and `url`.

`request.href //=> http://example.com/foo/bar?q=1`

#### request.url: String

The path + query params after the host.

`request.url //=> /foo/bar?q=1`

#### request.path: String

The resource path without the query params.

``` swift
request.url //=> /foo/bar?q=1
request.path //=> /foo/bar
```