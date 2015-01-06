`Tango` is the entry of all things. For a general usage, you just need use `Classic`, it will satisfy many of your requirement.

```Go
func main() {
    t := tango.Classic()
    t.Use(...)
    t.Get(...)
    t.Run()
}
```

If you only want to make a static web server, just:
```Go
func main() {
    t := tango.New(Static("./public", "", []string{"index.html", "index.htm"}))
    t.Run()
}
```
then put your files on `./public` folder, and you can visit them directly.

If you want to custom your Logger library, you can use:

* `NewWithLog(Logger, ...tango.Handler)`