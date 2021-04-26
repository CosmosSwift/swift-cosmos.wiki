# Flags.QueryFlags

``` swift
public struct QueryFlags: ParsableArguments 
```

## Inheritance

`ParsableArguments`

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `node`

``` swift
@Option(help: "<host>:<port> to Tendermint RPC interface for this chain")
        public var node: NodeURL = .init()!
```

### `height`

``` swift
@Option(help: "Use a specific height to query state at (this can error if the node is pruning state)")
        public var height: Int = 0
```

### `output`

``` swift
@Option(name: .shortAndLong, help: "Output format (text|json)")
        public var output: OutputFormat = .text
```

### `chainId`

``` swift
@Option(help: "The network chain ID")
        public var chainId: String
```
