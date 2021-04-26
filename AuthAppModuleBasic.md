# AuthAppModuleBasic

``` swift
public class AuthAppModuleBasic: AppModuleBasic 
```

## Inheritance

[`AppModuleBasic`](./AppModuleBasic)

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `name`

``` swift
public let name: String = AuthKeys.moduleName
```

## Methods

### `register(codec:)`

``` swift
public func register(codec: Codec) 
```

### `defaultGenesis()`

DefaultGenesis returns default genesis state as raw bytes for the auth
module.

``` swift
public func defaultGenesis() -> JSON? 
```

### `validateGenesis(json:)`

ValidateGenesis performs genesis state validation for the auth module.

``` swift
public func validateGenesis(json: JSON) throws 
```
