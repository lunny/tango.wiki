* Static

Static lets you make an one line web server.

```Go
func main() {
    t := tango.New(Static("./public", "", []string{"index.html", "index.htm"}))
    t.Run()
}
```

Then, put your files on `./public` folder. You can visit them directly.
For example:
```
http://localhost/images/logo.png  --> ./public/images/logo.png
```

Of course, you can add yourself `handler` to specify the process.
```Go
func main() {
    t := tango.New()
    t.Use(AuthHandler)
    t.Use(Static("./public", "", []string{"index.html", "index.htm"}))
    t.Run()
}
```