`Tango` 对象是所有事情的开始。通常，我们只通过调用```tango.Classic()```就可以创建一个Tango对象，大多数情况都可以满足。如：

```Go
func main() {
    t := tango.Classic()
    t.Use(...)
    t.Get(...)
    t.Run()
}
```

当然可扩展性体现在你可以zidingi，比如你只是想要提供一个静态文件服务，则：
```Go
func main() {
    t := tango.New(Static("./public", "", []string{"index.html", "index.htm"}))
    t.Run()
}
```
然后，你只需将要访问的文件放到 `./public` 目录下，就可以通过浏览器来访问了。

如果您希望使用第三方的Logger，那么可以调用以下函数。只要这个Logger实现了```tango.Logger```接口即可。

* `NewWithLog(Logger, ...tango.Handler)`