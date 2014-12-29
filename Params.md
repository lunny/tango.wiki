* Params
Params let you access router's matched parameters.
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

For regexp parameters, use `:0`, `:1` to Get.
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