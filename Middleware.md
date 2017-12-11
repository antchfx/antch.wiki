Overview
====

`Middleware` is one of the Antch core components for HTTP download. `Middleware` component can changes HTTP Request/HTTP Response behavior for web spider.

<a href="https://raw.githubusercontent.com/wiki/antchfx/antch/imgs/middleware_01.png"><img src="https://raw.githubusercontent.com/wiki/antchfx/antch/imgs/middleware_01.png" data-canonical-src="https://raw.githubusercontent.com/wiki/antchfx/antch/imgs/middleware_01.png" width="680" /></a>

Built-in Middleware List
====

* [Cookies](https://github.com/antchfx/antch/blob/master/cookies.go)
* [Proxy](https://github.com/antchfx/antch/blob/master/proxy.go)
* [Robotstxt](https://github.com/antchfx/antch/blob/master/robotstxt.go)
* [Compression](https://github.com/antchfx/antch/blob/master/compression.go)

Contribution Middleware
====
* [RFPDupeFilter](https://github.com/antchfx/antch/blob/master/contrib/dupefilter/rfp.go) - For filter duplicate Requests.

Customize Middleware
====

This section represents about how to write your middleware.

The Middleware interface:

```go
type HttpMessageHandler interface {
	Send(*http.Request) (*http.Response, error)
}

type Middleware func(HttpMessageHandler) HttpMessageHandler
```

Create your middleware that will customize HTTP `User-Agent` header.

```go
type UserAgent struct{
    next antch.HttpMessageHandler
}

func (ua *UserAgent) Send(req *http.Request) (*http.Response, error){
    req.Header.Set("User-Agent","antbot")
    // passed req to the next middleware.
    return ua.next.Send(req)
}
```

Next is to register your middleware to crawler via `UseMiddleware()`.

```go
useragentMiddleware := func() antch.Middleware {
    return func(next antch.HttpMessageHandler) antch.HttpMessageHandler {
        return &UserAgent{next}
    }
}
crawler := antch.NewCrawler()
crawler.UseMiddleware(useragentMiddleware())
```



