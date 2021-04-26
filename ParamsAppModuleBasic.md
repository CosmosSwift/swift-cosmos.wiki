# ParamsAppModuleBasic

``` swift
public struct ParamsAppModuleBasic: AppModuleBasic 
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
public var name: String = ParamsKeys.moduleName
```

## Methods

### `register(codec:)`

``` swift
public func register(codec: Codec) 
```

### `defaultGenesis()`

DefaultGenesis returns default genesis state as raw bytes for the params
module.

``` swift
public func defaultGenesis() -> JSON? 
```

### `validateGenesis(json:)`

ValidateGenesis performs genesis state validation for the params module.

``` swift
public func validateGenesis(json: JSON) throws 
```
