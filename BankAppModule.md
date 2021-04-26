# BankAppModule

``` swift
public final class BankAppModule: BankAppModuleBasic, AppModule 
```

## Inheritance

[`BankAppModuleBasic`](./BankAppModuleBasic), [`AppModule`](./AppModule)

## Initializers

### `init(keeper:accountKeeper:)`

``` swift
public init(
        keeper: BankKeeper,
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

BeginBlock performs a no-op.

``` swift
public func beginBlock(request: Request, beginBlockRequest: RequestBeginBlock) 
```

### `endBlock(request:endBlockRequest:)`

EndBlock returns the end blocker for the bank module. It returns no validator
updates.

``` swift
public func endBlock(request: Request, endBlockRequest: RequestEndBlock) -> [ValidatorUpdate] 
```

### `initGenesis(request:json:)`

InitGenesis performs genesis initialization for the bank module. It returns
no validator updates.

``` swift
public func initGenesis(request: Request, json: JSON) -> [ValidatorUpdate] 
```

### `exportGenesis(request:)`

ExportGenesis returns the exported genesis state as raw bytes for the bank
module.

``` swift
public func exportGenesis(request: Request) -> JSON 
```
