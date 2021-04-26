# ModuleAccount

``` swift
public protocol ModuleAccount: AccountProtocol 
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
public static var metaType: MetaType 
```

### `address`

``` swift
public var address: AccountAddress 
```

### `coins`

``` swift
public var coins: Coins 
```

### `publicKey`

``` swift
public var publicKey: PublicKeyProtocol? 
```

### `accountNumber`

``` swift
public var accountNumber: UInt64 
```

### `sequence`

``` swift
public var sequence: UInt64 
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

### `moduleAddress(name:)`

``` swift
public static func moduleAddress(name: String) -> AccountAddress 
```

## Default Implementations

### `moduleAddress(name:)`

``` swift
public static func moduleAddress(name: String) -> AccountAddress 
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
