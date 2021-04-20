# Flags.TransactionFlags

``` swift
public struct TransactionFlags: ParsableArguments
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
var node: NodeURL = .init()!
```

### `height`

``` swift
var height: Int = 0
```

### `chainId`

``` swift
var chainId: String
```

### `keyringDir`

``` swift
var keyringDir: String?
```

### `from`

``` swift
var from: AddressOrName
```

### `accountNumber`

``` swift
var accountNumber: UInt64?
```

### `sequence`

``` swift
var sequence: UInt64?
```

### `memo`

``` swift
var memo: String?
```

### `fees`

``` swift
var fees: Coin?
```

### `gasPrice`

``` swift
var gasPrice: DecimalCoin?
```

### `useLedger`

``` swift
var useLedger: Bool = false
```

### `gasAdjustment`

``` swift
var gasAdjustment: Float64 = 1.0
```

### `broadcastMode`

``` swift
var broadcastMode: BroadcastMode = .sync
```

### `dryRun`

``` swift
var dryRun: Bool = false
```

### `generateOnly`

``` swift
var generateOnly: Bool = false
```

### `offline`

``` swift
var offline: Bool = false
```

### `skipConfirmation`

``` swift
var skipConfirmation: Bool = false
```

### `keyringBackend`

``` swift
var keyringBackend: KeyringBackend = .os
```

### `signMode`

``` swift
var signMode: SignMode = .direct
```

### `timeOutHeight`

``` swift
var timeOutHeight: UInt64?
```

### `gas`

``` swift
var gas: GasLimitPerTransaction
```
