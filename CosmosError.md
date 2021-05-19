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
public static let `internal` 
```

### `unknownRequest`

``` swift
public static let unknownRequest 
```

### `invalidAddress`

``` swift
public static let invalidAddress 
```

### `invalidCoins`

``` swift
public static let invalidCoins 
```

### `outOfGas`

``` swift
public static let outOfGas 
```

### `invalidRequest`

``` swift
public static let invalidRequest 
```

### `invalidVersion`

``` swift
public static let invalidVersion 
```

### `invalidTransaction`

``` swift
public static let invalidTransaction 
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
