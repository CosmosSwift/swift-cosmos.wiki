# KeysOptions

``` swift
public struct KeysOptions: ParsableArguments 
```

## Inheritance

`ParsableArguments`

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `keyringBackend`

``` swift
@Option(name: .customLong("keyring-backend"), help: "Select keyring's backend (os|file|test)")
    public var keyringBackend: KeyringBackend = .os
```
