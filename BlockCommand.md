# BlockCommand

``` swift
public struct BlockCommand: ParsableCommand 
```

## Inheritance

`ParsableCommand`

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `configuration`

``` swift
public static let configuration 
```

### `node`

``` swift
@Option(name: .shortAndLong, help: "<host>:<port> Node to connect to")
    public var node: Flags.NodeURL = .init()!
```

## Methods

### `run()`

``` swift
public mutating func run() throws 
```
