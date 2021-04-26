# SupplyAppModuleBasic

``` swift
public class SupplyAppModuleBasic: AppModuleBasic 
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
public let name: String = SupplyKeys.moduleName
```

## Methods

### `register(codec:)`

``` swift
public func register(codec: Codec) 
```

### `defaultGenesis()`

``` swift
public func defaultGenesis() -> JSON? 
```

### `validateGenesis(json:)`

``` swift
public func validateGenesis(json: JSON) throws 
```
