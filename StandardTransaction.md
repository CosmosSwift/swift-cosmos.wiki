# StandardTransaction

``` swift
public struct StandardTransaction: Transaction 
```

## Inheritance

[`Transaction`](./Transaction)

## Initializers

### `init(messages:fee:signatures:memo:)`

``` swift
public init(messages: [Message], fee: StandardFee, signatures: [StandardSignature], memo: String) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `metaType`

``` swift
static public let metaType: MetaType 
```

### `maxGasWanted`

``` swift
static public let maxGasWanted 
```

### `messages`

``` swift
public let messages: [Message]
```

### `fee`

``` swift
public let fee: StandardFee
```

### `signatures`

``` swift
public let signatures: [StandardSignature]
```

### `memo`

``` swift
public let memo: String
```

### `gas`

``` swift
public var gas: UInt64 
```

### `encoded`

``` swift
public var encoded: Data? 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

### `validateBasic()`

``` swift
public func validateBasic() throws 
```
