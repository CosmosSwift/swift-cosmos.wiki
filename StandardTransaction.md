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
let metaType: MetaType
```

### `maxGasWanted`

``` swift
let maxGasWanted
```

### `messages`

``` swift
let messages: [Message]
```

### `fee`

``` swift
let fee: StandardFee
```

### `signatures`

``` swift
let signatures: [StandardSignature]
```

### `memo`

``` swift
let memo: String
```

### `gas`

``` swift
var gas: UInt64
```

### `encoded`

``` swift
var encoded: Data?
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
