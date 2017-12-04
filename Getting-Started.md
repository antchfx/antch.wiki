## Install

```go
go get github.com/antchfx/antch
```

## Defining our Item

```go
type item struct {
    Title string `json:"title"`
    Link  string `json:"link"`
    Desc  string `json:"desc"`
}
```


## Our first Spider


Create a struct called `dmozSpider` that implement `Handler` interface. 

```go
type dmozSpider struct {}

func (s *dmozSpider) ServeSpider(c chan<- antch.Item, res *http.Response) {}
```

`dmozSpider` will extracting data from received pages and pass data into Pipeline.

```go
doc, err := antch.ParseHTML(res)
for _, node := range htmlquery.Find(doc, "//div[@id='site-list-content']/div") {
    v := new(item)
    v.Title = htmlquery.InnerText(htmlquery.FindOne(node, "//div[@class='site-title']"))
    v.Link = htmlquery.SelectAttr(htmlquery.FindOne(node, "//a"), "href")
    v.Desc = htmlquery.InnerText(htmlquery.FindOne(node, "//div[contains(@class,'site-descr')]"))
    c <- v
}
```

[htmlquery](https://github.com/antchfx/xquery) package, that supports [XPath](https://en.wikipedia.org/wiki/XPath) expression extracting data, 
and then send Item to`Go'Channel c`.

```go
c <- item
```


## Our first Pipeline

Create new Pipeline called `jsonOutputPipeline`, implements `PipelineHandler` interface. 

`jsonOutputPipeline` serialize received Item data as JSON format print into console.

```go
type jsonOutputPipeline struct {}

func (p *jsonOutputPipeline) ServePipeline(v Item) {
	b, err := json.Marshal(v)
	if err != nil {
		panic(err)
	}
	os.Stdout.Write(b)
}
```

## Crawler

Create a new web crawler instance.

```go
crawler := antch.NewCrawler()
```

You can enables middleware for HTTP cookies or robots.txt if you want.

- enable cookies middleware for web crawler.

```go
crawler.UseCookies()
```

- you even registers custom middleware for web crawler.

```go
crawler.UseMiddleware(CustomMiddleware())
```


## Register Spider and Pipeline

Register `dmozSpider` to the web crawler instance.

`dmozSpider` will process all matches pages if its matches by `dmoztools.net` pattern.

```go
crawler.Handle("dmoztools.net", &dmozSpider{})
```

Register `jsonOutputPipeline` to the web crawler instance.

```go
crawler.UsePipeline(newTrimSpacePipeline(), newJsonOutputPipeline())
```

## Running

```go
startURLs := []string{
    "http://dmoztools.net/Computers/Programming/Languages/Python/Books/",
    "http://dmoztools.net/Computers/Programming/Languages/Python/Resources/",
}
crawler.StartURLs(startURLs)
```

## END

```go
go run main.go
```

Enjoy it.

### Source Code

[https://github.com/antchfx/antch/tree/master/examples/get_started](https://github.com/antchfx/antch/tree/master/examples/get_started)
