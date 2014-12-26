# In tango, almost anything will be Handler. Write your Handlers are easy.

```Go
type Handler interface {
    Handle(*Context)
}
```

Also, tango support your old form handler via UseHandler()

```
func (t *Tango) UseHandler(handler http.Handler)
```