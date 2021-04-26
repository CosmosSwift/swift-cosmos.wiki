# BaseApp.Router

``` swift
public final class Router: Cosmos.Router 
```

## Inheritance

`Cosmos.Router`

## Methods

### `addRoute(path:handler:)`

``` swift
public func addRoute(path: String, handler: @escaping Handler) 
```

### `route(request:path:)`

``` swift
public func route(request: Request, path: String) -> Handler? 
```
