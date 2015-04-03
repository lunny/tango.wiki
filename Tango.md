`Tango` is the entry of all things. For a general usage, you just need use `Classic`, it will satisfy many of your requirement.

```Go
func main() {
    t := tango.Classic()
    t.Use(...)
    t.Get(...)
    t.Run()
}
```

默认的tango实例是debug模式，如果想运行在产品模式，则可以采用如下代码：
```Go
t := tango.Classic()
t.Mode = tango.Prod
```

The default tango has a default Logger, it will output the logs to io.StdOut. If you want to custom it, you can give a logger param.
```Go
import "github.com/lunny/log"

...

t := tango.Classic(log.Std)
```

Classic accepts a `Logger` interface, you should implement `Debug`, `Warn`, `Error` methods.

If you only want to make a static web server, just:
```Go
func main() {
    t := tango.New(tango.Static(tango.StaticOptions{Prefix:"public"}))
    t.Run()
}
```
then put your files on `./public` folder, and you can visit them directly as a `public` prefix.

If you want to custom your Logger library, you can use:

* `NewWithLog(Logger, ...tango.Handler)`