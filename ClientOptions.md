# ClientOptions

``` swift
public struct ClientOptions: ParsableArguments 
```

## Inheritance

`ParsableArguments`

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `defaultHome`

``` swift
public static var defaultHome: String = ""
```

### `output`

``` swift
@Option(
        name: [.customShort("o"), .customLong("output")],
        help: "Output format (text|json)"
    )
    public var output: OutputFormat = .text
```

### `home`

``` swift
@Option(
        name: [.customLong("home")],
        help: "directory for config and data"
    )
    public var home: String = Self.defaultHome
```
