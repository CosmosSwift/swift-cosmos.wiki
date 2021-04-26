# ServerOptions

``` swift
public struct ServerOptions: ParsableArguments 
```

## Inheritance

`ParsableArguments`

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `invariantCheckPeriod`

``` swift
@Option(name: .customLong("inv-check-period"), help: "Assert registered invariants every N blocks")
    public var invariantCheckPeriod: UInt = 0
```

### `home`

``` swift
@Option(name: .long, help: "directory for config and data")
    public var home: String?
```
