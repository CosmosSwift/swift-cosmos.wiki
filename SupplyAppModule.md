# SupplyAppModule

``` swift
public final class SupplyAppModule: SupplyAppModuleBasic, AppModule 
```

## Inheritance

[`SupplyAppModuleBasic`](./SupplyAppModuleBasic), [`AppModule`](./AppModule)

## Initializers

### `init(keeper:accountKeeper:)`

``` swift
public init(
        keeper: SupplyKeeper,
        accountKeeper: AccountKeeper
    ) 
```

## Properties

### `route`

``` swift
public var route: String 
```

### `querierRoute`

``` swift
public var querierRoute: String 
```

## Methods

### `registerInvariants(in:)`

``` swift
public func registerInvariants(in invariantRegistry: InvariantRegistry) 
```

### `makeHandler()`

``` swift
public func makeHandler() -> Handler? 
```

### `makeQuerier()`

``` swift
public func makeQuerier() -> Querier? 
```

### `beginBlock(request:beginBlockRequest:)`

``` swift
public func beginBlock(request: Request, beginBlockRequest: RequestBeginBlock) 
```

### `endBlock(request:endBlockRequest:)`

``` swift
public func endBlock(request: Request, endBlockRequest: RequestEndBlock) -> [ValidatorUpdate] 
```

### `initGenesis(request:json:)`

``` swift
public func initGenesis(request: Request, json: JSON) -> [ValidatorUpdate] 
```

### `exportGenesis(request:)`

``` swift
public func exportGenesis(request: Request) -> JSON 
```
