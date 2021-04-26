# KeyInfo

``` swift
public protocol KeyInfo: ProtocolCodable 
```

## Inheritance

`ProtocolCodable`

## Requirements

### type

``` swift
var type: KeyType 
```

### name

``` swift
var name: String 
```

### publicKey

``` swift
var publicKey: PublicKeyProtocol 
```

### address

``` swift
var address: AccountAddress 
```

### path()

``` swift
func path() throws -> BIP44Params
```

### algorithm

``` swift
var algorithm: SigningAlgorithm 
```
