# Routers

## Path

Tango支持4种形式的路由匹配规则：

* 静态路由
```Go
tg.Get("/", new(Action))
tg.Get("/static", new(Action))
```

* 命名路由
```Go
tg.Get("/:name", new(Action))
tg.Get("/(:name)", new(Action))
tg.Get("/:name1/:name2", new(Action))
tg.Get("/:name1-:name2", new(Action))
tg.Get("/(:name1)sss(:name2)", new(Action))
```

* Catch-All路由
```Go
tg.Get("/*name", new(Action))
tg.Get("/ttt/*name", new(Action))
tg.Get("/sss(*name)", new(Action))
```

* 正则路由
```Go
tg.Get("/(:name.*)", new(Action))
tg.Get("/(:name[0-9]+)", new(Action))
tg.Get("/(:name1)-(:name2[0-9]+)", new(Action))
```

## 路由优先级

1. 静态路由和其它路由都匹配时，静态路由优先，跟添加的顺序无关；
2. 其它路由之间根据添加的顺序，先添加的优先。

例如:
```Go
t := tango.Classic()
t.Get("/:name", new(Others))
t.Get("/admin", new(Admin))
t.Run()
```
以上代码，当请求 `/admin` 时, `Admin` 的 `Get` 方法将被执行。

```Go
t := tango.Classic()
t.Get("/:name", new(Admin))
t.Get("/*name", new(Others))
t.Run()
```
以上代码，当请求 `/admin` 时, `Admin` 的 `Get` 方法将被执行；当请求 `/admin/ui`, `Others` 的 `Get` 方法将被执行。

```Go
t := tango.Classic()
t.Get("/*name", new(Admin))
t.Get("/:name", new(Others))
t.Run()
```

以上代码， `Others` 的 `Get` 方法将永远不会被执行, 因为所有匹配的请求均会调用 `Admin` 的 `Get` 方法。

## Params

请求路径匹配后的参数可以通过*Context获得：

* 命名路由和正则路由: `ctx.Params().Get(":name")`
* Catch-All路由：`ctx.Params().Get("*name")`

## Funcs & Actions

Tango 支持 5 种形式的函数或结构体方法作为执行体：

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

## 也可以使用Route来支持路由，形式更灵活

### GET请求
```Go
t.Route("GET", "/", new(Action))
```

### 自定义方法名
```Go
type Action struct {}
func (Action) MyPost() {}

t.Route("POST:MyPost", "/", new(Action))
```

### 一次定义多个
```Go
t.Route([]string{"GET:MyGet", "POST"}, "/", new(Action))
```

### 自定义多个
```Go
t.Route(map[string]string{"GET":"MyGet", "POST":"MyPost"}, "/", new(Action))
```