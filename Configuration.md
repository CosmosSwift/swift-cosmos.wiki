# Configuration

``` swift
public class Configuration: Sealable 
```

## Inheritance

[`Sealable`](./Sealable)

## Properties

### `defaultKeyringServiceName`

``` swift
public static let defaultKeyringServiceName = "cosmos"
```

### `addressVerifier`

``` swift
public var addressVerifier: ((Data) throws -> Void)?
```

### `configuration`

``` swift
public static let configuration 
```

### `bech32AccountAddressPrefix`

``` swift
public static var bech32AccountAddressPrefix: String 
```

### `bech32ValidatorAddressPrefix`

``` swift
public static var bech32ValidatorAddressPrefix: String 
```

### `bech32ConsensusAddressPrefix`

``` swift
public static var bech32ConsensusAddressPrefix: String 
```

### `bech32AccountPublicKeyPrefix`

``` swift
public static var bech32AccountPublicKeyPrefix: String 
```

### `bech32ValidatorPublicKeyPrefix`

``` swift
public static var bech32ValidatorPublicKeyPrefix: String 
```

### `bech32ConsensusPublicKeyPrefix`

``` swift
public static var bech32ConsensusPublicKeyPrefix: String 
```

### `keyringServiceName`

``` swift
public static var keyringServiceName: String 
```

## Methods

### `setBech32PrefixForAccount(addressPrefix:publicKeyPrefix:)`

``` swift
public static func setBech32PrefixForAccount(addressPrefix: String, publicKeyPrefix: String) 
```

### `setBech32PrefixForValidator(addressPrefix:publicKeyPrefix:)`

``` swift
public static func setBech32PrefixForValidator(addressPrefix: String, publicKeyPrefix: String) 
```

### `setBech32PrefixForConsensusNode(addressPrefix:publicKeyPrefix:)`

``` swift
public static func setBech32PrefixForConsensusNode(addressPrefix: String, publicKeyPrefix: String) 
```

### `seal()`

``` swift
public static func seal() 
```
