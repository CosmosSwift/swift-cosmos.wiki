# Flags.NodeURL

``` swift
public struct NodeURL: ExpressibleByArgument, CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`, `ExpressibleByArgument`

## Initializers

### `init?(argument:)`

``` swift
public init?(argument: String = "http://localhost:26557")
```

## Properties

### `scheme`

``` swift
let scheme: URLScheme
```

### `host`

``` swift
let host: String
```

### `port`

``` swift
let port: Int
```

### `description`

``` swift
var description: String
```
