# Configuration

``` swift
public class Configuration: Sealable
```

## Inheritance

`Sealable`

## Properties

### `defaultKeyringServiceName`

``` swift
let defaultKeyringServiceName = "cosmos"
```

### `addressVerifier`

``` swift
var addressVerifier: ((Data) throws -> Void)?
```

### `configuration`

``` swift
let configuration
```

### `bech32AccountAddressPrefix`

``` swift
var bech32AccountAddressPrefix: String
```

### `bech32ValidatorAddressPrefix`

``` swift
var bech32ValidatorAddressPrefix: String
```

### `bech32ConsensusAddressPrefix`

``` swift
var bech32ConsensusAddressPrefix: String
```

### `bech32AccountPublicKeyPrefix`

``` swift
var bech32AccountPublicKeyPrefix: String
```

### `bech32ValidatorPublicKeyPrefix`

``` swift
var bech32ValidatorPublicKeyPrefix: String
```

### `bech32ConsensusPublicKeyPrefix`

``` swift
var bech32ConsensusPublicKeyPrefix: String
```

### `keyringServiceName`

``` swift
var keyringServiceName: String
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
