# Routers

## Path

Tango supports 3 forms path:

* static path
`tg.Get("/", new(Action))`
* named path
`tg.Get("/:name", new(Action))`
* regexp path
`tg.Get("/(.*)", new(Action))`

## Params

The matched params can get By *Context
For Named Path: `ctx.Params().Get(":name")`
For Regexp Path: `ctx.Params().Get(":0")` for all matched params and `ctx.Params().Get(":name")` for named params

## Funcs & Actions

Tango supports 5 forms functions or struct methods:

* func()
* func(http.ResponseWriter, *http.Request)
* func(*tango.Context)
* func(http.Response.Writer)
* func(*http.Request)
* struct.Get()

## func()
```Go
t := tango.Classic()
t.Get("/", func() string {
    return "hello tango"
})
```

## func(http.ResponseWriter, *http.Request)
```Go
t := tango.Classic()
t.Post("/", func(w http.ResponseWriter, *http.Request) {
    w.Write([]byte("hello tango"))
})
```

## func(http.ResponseWriter)
```Go
t := tango.Classic()
t.Post("/", func(w http.ResponseWriter) {
    w.Write([]byte("hello tango"))
})
```

## func(*http.Request)
```Go
t := tango.Classic()
t.Post("/", func(req *http.Request) string {
    return req.FormValue("key")
})
```

## func(*tango.Context)
```Go
t := tango.Classic()
t.Get("/:name", func(ctx *tango.Context) {
    ctx.Write([]byte("hello " + ctx.Params().Get(":name")))
})
```

## structs
```Go
type Action struct {}
func (a *Action) Get() string {
    return "haha"
}
t := tango.Classic()
t.Get("/:name", new(Action))
```

## More routes support

### GET route
```Go
t.Route("GET", "/", new(Action))
```

### custom method route
```Go
type Action struct {}
func (Action) MyPost() {}

t.Route("POST:MyPost", "/", new(Action))
```

### define more route once
```Go
t.Route([]string{"GET:MyGet", "POST"}, "/", new(Action))
```

### define more route once via map
```Go
t.Route(map[string]string{"GET":"MyGet", "POST":"MyPost"}, "/", new(Action))
```