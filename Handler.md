# Handler

In tango, almost anything will be Handler. Write your Handlers are easy.

```Go
type Handler interface {
    Handle(*tango.Context)
}
```

For example:
```Go
type HelloHandler struct {
}

func (h *HelloHandler) Handle(ctx *tango.Context) {
    fmt.Println("before")
    ctx.Next()
    fmt.Println("after")
}

t := tango.Classic()
t.Use(new(HelloHandler))
t.Run()
```

Also, tango support your old form handler via UseHandler()

```
func (t *Tango) UseHandler(handler http.Handler)
```

# Call stack
When a request call by tango, below is the call stack:
```
tango.ServeHttp
|--Handler1
      |--Handler2
            |-- ...HandlerN
                      |---Action(If matched)
                ...HandlerN--|
         Handler2 ----|
   Handler1--|
(end)--|
```

In your Handler, all codes before `ctx.Next()` will be called before Action(If matched) will be called. All codes after `ctx.Next()` will be called after Action(If matched) called.

Of course, If your handler **DO NOT** call `ctx.Next()`. All call stack will be end directly.