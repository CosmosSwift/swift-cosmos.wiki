# BIP39

``` swift
public enum BIP39 
```

## Methods

### `makeEntropy(bitSize:)`

``` swift
public static func makeEntropy(bitSize: Int) throws -> Data 
```

### `makeMnemonic(entropy:)`

``` swift
public static func makeMnemonic(entropy: Data) throws -> String 
```

### `makeSeed(mnemonic:password:)`

``` swift
public static func makeSeed(mnemonic: String, password: String) throws -> Data 
```
