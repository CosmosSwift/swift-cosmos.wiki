# TransactionBuilder

``` swift
public struct TransactionBuilder<Tx: Transaction> 
```

## Initializers

### `init(transactionEncoder:accountNumber:sequence:gas:gasAdjustment:simulateAndExecute:chainID:memo:feeStructure:)`

``` swift
public init(
        transactionEncoder: @escaping TransactionEncoder,
        accountNumber: UInt64,
        sequence: UInt64,
        gas: Flags.TransactionFlags.GasLimitPerTransaction,
        gasAdjustment: Double,
        simulateAndExecute: Bool,
        chainID: String,
        memo: String,
        feeStructure: FeeStructure
    ) throws 
```

## Properties

### `transactionEncoder`

``` swift
public let transactionEncoder: TransactionEncoder
```

### `keybase`

``` swift
public var keybase: Keybase?
```

### `accountNumber`

``` swift
public let accountNumber: UInt64
```

### `sequence`

``` swift
public let sequence: UInt64
```

### `gas`

``` swift
public let gas: Flags.TransactionFlags.GasLimitPerTransaction
```

### `chainID`

``` swift
public let chainID: String
```

### `memo`

``` swift
public let memo: String
```

### `feeStructure`

``` swift
public let feeStructure: FeeStructure
```

## Methods

### `buildAndSign(name:passPhrase:messages:)`

``` swift
public func buildAndSign(name: String, passPhrase: String, messages: [Message]) throws -> Data 
```
