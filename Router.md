# Router

``` swift
public protocol Router: class 
```

## Inheritance

`class`

## Requirements

### addRoute(path:​handler:​)

``` swift
func addRoute(path: String, handler: @escaping Handler)
```

### route(request:​path:​)

``` swift
func route(request: Request, path: String) -> Handler?
```
