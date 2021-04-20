# ModuleAccount

``` swift
public struct ModuleAccount: GenesisAccount
```

## Inheritance

[`AccountProtocol`](./AccountProtocol), [`GenesisAccount`](./GenesisAccount)

## Initializers

### `init(name:permissions:)`

``` swift
public init(name: String, permissions: [String])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `metaType`

``` swift
var metaType: MetaType
```

### `address`

``` swift
var address: AccountAddress
```

### `coins`

``` swift
var coins: Coins
```

### `publicKey`

``` swift
var publicKey: PublicKeyProtocol?
```

### `accountNumber`

``` swift
var accountNumber: UInt64
```

### `sequence`

``` swift
var sequence: UInt64
```

### `description`

``` swift
var description: String
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `set(address:)`

``` swift
public mutating func set(address: AccountAddress) throws
```

### `set(publicKey:)`

``` swift
public mutating func set(publicKey: PublicKeyProtocol) throws
```

### `set(accountNumber:)`

``` swift
public mutating func set(accountNumber: UInt64) throws
```

### `set(sequence:)`

``` swift
public mutating func set(sequence: UInt64) throws
```

### `set(coins:)`

``` swift
public mutating func set(coins: Coins) throws
```

### `validate()`

``` swift
public func validate() throws
```

### `spendableCoins(blockTime:)`

``` swift
public func spendableCoins(blockTime: TimeInterval) -> Coins
```

## Requirements

### name

``` swift
var name: String
```

### permissions

``` swift
var permissions: [String]
```

### has(permission:​)

``` swift
func has(permission: String) -> Bool
```
