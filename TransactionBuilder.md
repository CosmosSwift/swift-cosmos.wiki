# TransactionBuilder

``` swift
public struct TransactionBuilder<Tx: Transaction>
```

## Initializers

### `init(transactionEncoder:accountNumber:sequence:gas:gasAdjustment:simulateAndExecute:chainID:memo:feeStructure:)`

``` swift
public init(transactionEncoder: @escaping TransactionEncoder, accountNumber: UInt64, sequence: UInt64, gas: Flags.TransactionFlags.GasLimitPerTransaction, gasAdjustment: Double, simulateAndExecute: Bool, chainID: String, memo: String, feeStructure: FeeStructure) throws
```

## Properties

### `transactionEncoder`

``` swift
let transactionEncoder: TransactionEncoder
```

### `keybase`

``` swift
var keybase: Keybase?
```

### `accountNumber`

``` swift
let accountNumber: UInt64
```

### `sequence`

``` swift
let sequence: UInt64
```

### `gas`

``` swift
let gas: Flags.TransactionFlags.GasLimitPerTransaction
```

### `chainID`

``` swift
let chainID: String
```

### `memo`

``` swift
let memo: String
```

### `feeStructure`

``` swift
let feeStructure: FeeStructure
```

## Methods

### `buildAndSign(name:passPhrase:messages:)`

``` swift
public func buildAndSign(name: String, passPhrase: String, messages: [Message]) throws -> Data
```
