# StandardSignature

``` swift
public struct StandardSignature 
```

## Inheritance

`Codable`

## Initializers

### `init(publicKey:signature:)`

``` swift
public init(publicKey: PublicKeyProtocol, signature: Data) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `publicKey`

``` swift
public let publicKey: PublicKeyProtocol? 
```

### `signature`

``` swift
public let signature: Data
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
