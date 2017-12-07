Overview
====

`Item Pipeline` is one of the Antch core components to process a sequence of input values. 

`Item` is an interface type, so you can passed any value into the item pipeline.

<a href="https://raw.githubusercontent.com/wiki/antchfx/antch/imgs/pipeline_01.png"><img src="https://raw.githubusercontent.com/wiki/antchfx/antch/imgs/pipeline_01.png" data-canonical-src="https://raw.githubusercontent.com/wiki/antchfx/antch/imgs/pipeline_01.png" width="680" /></a>


Customize Item Pipeline
====

`Pipeline` Interface:

```go
type PipelineHandler interface {
	ServePipeline(Item)
}

type Pipeline func(PipelineHandler) PipelineHandler
```

```go
type OutputPipeline struct {
	next antch.PipelineHandler
}

func (p *OutputPipeline) ServePipeline(v antch.Item) {
	fmt.Println(v)
	p.next.ServePipeline(v)
}
```

And then register you pipeline into the crawler via `UsePipeline()`.

```go
pipeline := func() antch.Pipeline {
    return func(next antch.PipelineHandler) antch.PipelineHandler {
        return &OutputPipeline{next}
    }
}
crawler := antch.NewCrawler()
crawler.UsePipeline(pipeline())
```