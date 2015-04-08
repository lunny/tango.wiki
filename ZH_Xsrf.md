Xsrf中间件是一个xsrf检测 [Tango](https://github.com/lunny/tango) 中间件。

## 安装

    go get github.com/tango-contrib/xsrf

## 示例

```Go
type XsrfAction struct {
    render.Render
    xsrf.Checker
}

func (x *XsrfAction) Get() error {
    return x.Render("test.html", render.T{
        "XsrfFormHtml": x.XsrfFormHtml(),
    })
}

func (x *XsrfAction) Post() {
    // xsrf will be checked before this being called
}

func main() {
    t := tango.Classic()
    t.Use(xsrf.New(expireTime))
    t.Run()
}
```

如果你希望某个Action不进行检测xsrf，则可以使用`xsrf.NoCheck`：
```Go
type NoCheckAction struct {
    xsrf.NoCheck
}

func (x *NoCheckAction) Post() {
    // xsrf will NOT be checked before this being called
}
```