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
public let scheme: URLScheme
```

### `host`

``` swift
public let host: String
```

### `port`

``` swift
public let port: Int
```

### `description`

``` swift
public var description: String 
```
