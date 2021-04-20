# CosmosError

``` swift
public struct CosmosError: Swift.Error, Equatable
```

## Inheritance

`Equatable`, `Swift.Error`

## Initializers

### `init(codespace:code:description:)`

``` swift
public init(codespace: String, code: UInt32, description: String)
```

## Properties

### `` `internal` ``

``` swift
let `internal`
```

### `unknownRequest`

``` swift
let unknownRequest
```

### `invalidAddress`

``` swift
let invalidAddress
```

### `invalidCoins`

``` swift
let invalidCoins
```

### `outOfGas`

``` swift
let outOfGas
```

### `invalidRequest`

``` swift
let invalidRequest
```

### `invalidTransaction`

``` swift
let invalidTransaction
```

## Methods

### `register(codespace:code:description:)`

``` swift
public static func register(codespace: String, code: UInt32, description: String) -> CosmosError
```

### `wrap(error:description:)`

``` swift
static public func wrap(error: Swift.Error, description: String) -> Swift.Error
```
