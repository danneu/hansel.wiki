## Redirection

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