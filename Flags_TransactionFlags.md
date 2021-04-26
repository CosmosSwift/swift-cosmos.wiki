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
@Option(help: "<host>:<port> to Tendermint RPC interface for this chain")
        public var node: NodeURL = .init()!
```

### `height`

``` swift
@Option(help: "Use a specific height to query state at (this can error if the node is pruning state)")
        public var height: Int = 0
```

### `chainId`

``` swift
@Option(help: "The network chain ID")
        public var chainId: String 
```

### `keyringDir`

``` swift
@Option(help: "The client Keyring directory; if omitted, the default 'home' directory will be used")
        public var keyringDir: String? 
```

### `from`

``` swift
@Option(help: "Name or address of private key with which to sign")
        public var from: AddressOrName 
```

### `accountNumber`

``` swift
@Option(name: .customShort("a"), help:"The account number of the signing account (offline mode only)")
        public var accountNumber: UInt64? 
```

### `sequence`

``` swift
@Option(name: .customShort("s"), help: "The sequence number of the signing account (offline mode only)")
        public var sequence: UInt64? 
```

### `memo`

``` swift
@Option(help: "Memo to send along with transaction")
        public var memo: String? 
```

### `fees`

``` swift
@Option(help: "Fees to pay along with transaction; eg: 10uatom")
        public var fees: Coin? 
```

### `gasPrice`

``` swift
@Option(help: "Gas prices in decimal format to determine the transaction fee (e.g. 0.1uatom)")
        public var gasPrice: DecimalCoin?
```

### `useLedger`

``` swift
@Flag(help: "Use a connected Ledger device")
        public var useLedger: Bool = false
```

### `gasAdjustment`

``` swift
@Option(help: "adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored ")
        public var gasAdjustment: Float64 = 1.0
```

### `broadcastMode`

``` swift
@Option(name: .customShort("b"), help: "Transaction broadcasting mode (sync|async|block)")
        public var broadcastMode: BroadcastMode = .sync 
```

### `dryRun`

``` swift
@Flag(help: "ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it")
        public var dryRun: Bool = false
```

### `generateOnly`

``` swift
@Flag(help: "Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)")
        public var generateOnly: Bool = false
```

### `offline`

``` swift
@Flag(help: "Offline mode (does not allow any online functionality")
        public var offline: Bool = false
```

### `skipConfirmation`

``` swift
@Flag(name: .customShort("y"), help: "Skip tx broadcasting prompt confirmation")
        public var skipConfirmation: Bool = false
```

### `keyringBackend`

``` swift
@Option(help: "Select keyring's backend (os|file|kwallet|pass|test)")
        public var keyringBackend: KeyringBackend = .os
```

### `signMode`

``` swift
@Option(help: "Choose sign mode (direct|amino-json), this is an advanced feature")
        public var signMode: SignMode = .direct 
```

### `timeOutHeight`

``` swift
@Option(help: "Set a block timeout height to prevent the tx from being committed past a certain height")
        public var timeOutHeight: UInt64? 
```

### `gas`

``` swift
@Option(help: "gas limit to set per-transaction; set to \(GasLimitPerTransaction.auto) to calculate sufficient gas automatically (default \(GasLimitPerTransaction.limit)")
        public var gas: GasLimitPerTransaction 
```
