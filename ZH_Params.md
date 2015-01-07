* Params
Params让你能够获得路由匹配的参数。对于命名路由：

```Go
type Action struct {
    tango.Params
}
func (a *Action) Get() string {
    return a.Params.Get(":name")
}

func main() {
    t := tango.Classic()
    t.Get("/:name", new(Action))
    t.Run()
}
```

对于正则路由，则通过 `:0`, `:1` 来获得.
```Go
type Action struct {
    tango.Params
}
func (a *Action) Get() string {
    return a.Params.Get(":0")
}

func main() {
    t := tango.Classic()
    t.Post("/(.*)", new(Action))
    t.Run()
}
```