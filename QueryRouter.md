# QueryRouter

``` swift
public protocol QueryRouter: class 
```

## Inheritance

`class`

## Requirements

### addRoute(path:​querier:​)

``` swift
func addRoute(path: String, querier: @escaping Querier)
```

### route(path:​)

``` swift
func route(path: String) -> Querier?
```
