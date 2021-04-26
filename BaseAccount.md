# BaseAccount

``` swift
public struct BaseAccount: AccountProtocol, GenesisAccount 
```

## Inheritance

[`AccountProtocol`](./AccountProtocol), [`GenesisAccount`](./GenesisAccount)

## Initializers

### `init(address:coins:publicKey:accountNumber:sequence:)`

``` swift
public init(
        address: AccountAddress,
        coins: Coins = [],
        publicKey: PublicKeyProtocol? = nil,
        accountNumber: UInt64 = 0,
        sequence: UInt64 = 0
    ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `metaType`

``` swift
public static let metaType: MetaType 
```

### `address`

``` swift
public private(set) var address: AccountAddress
```

### `coins`

``` swift
public private(set) var coins: Coins
```

### `publicKey`

``` swift
public private(set) var publicKey: PublicKeyProtocol?
```

### `accountNumber`

``` swift
public private(set) var accountNumber: UInt64
```

### `sequence`

``` swift
public private(set) var sequence: UInt64
```

### `description`

``` swift
public var description: String 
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
