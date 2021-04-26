# BaseApp.QueryRouter

``` swift
public final class QueryRouter: Cosmos.QueryRouter 
```

## Inheritance

`Cosmos.QueryRouter`

## Methods

### `addRoute(path:querier:)`

``` swift
public func addRoute(path: String, querier: @escaping Querier) 
```

### `route(path:)`

``` swift
public func route(path: String) -> Querier? 
```
