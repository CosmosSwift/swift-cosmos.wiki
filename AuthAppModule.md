# AuthAppModule

``` swift
public class AuthAppModule: AuthAppModuleBasic, AppModule 
```

## Inheritance

[`AuthAppModuleBasic`](./AuthAppModuleBasic), [`AppModule`](./AppModule)

## Initializers

### `init(accountKeeper:)`

``` swift
public init(accountKeeper: AccountKeeper) 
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

BeginBlock returns the begin blocker for the auth module.

``` swift
public func beginBlock(request: Request, beginBlockRequest: RequestBeginBlock) 
```

### `endBlock(request:endBlockRequest:)`

EndBlock returns the end blocker for the auth module. It returns no validator
updates.

``` swift
public func endBlock(request: Request, endBlockRequest: RequestEndBlock) -> [ValidatorUpdate] 
```

### `initGenesis(request:json:)`

InitGenesis performs genesis initialization for the auth module. It returns
no validator updates.

``` swift
public func initGenesis(request: Request, json: JSON) -> [ValidatorUpdate] 
```

### `exportGenesis(request:)`

ExportGenesis returns the exported genesis state as raw bytes for the auth
module.

``` swift
public func exportGenesis(request: Request) -> JSON 
```
