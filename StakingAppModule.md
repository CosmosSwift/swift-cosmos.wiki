# StakingAppModule

``` swift
public final class StakingAppModule: StakingAppModuleBasic, AppModule 
```

## Inheritance

[`StakingAppModuleBasic`](./StakingAppModuleBasic), [`AppModule`](./AppModule)

## Initializers

### `init(keeper:accountKeeper:supplyKeeper:)`

``` swift
public init(
        keeper: StakingKeeper,
        accountKeeper: AccountKeeper,
        supplyKeeper: SupplyKeeper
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

InitGenesis sets the pool and parameters for the provided keeper.  For each
validator in data, it sets that validator in the keeper along with manually
setting the indexes. In addition, it also sets any delegations found in
data. Finally, it updates the bonded validators.
Returns final validator set after applying all declaration and delegations

``` swift
public func initGenesis(request: Request, json: JSON) -> [ValidatorUpdate] 
```

### `exportGenesis(request:)`

``` swift
public func exportGenesis(request: Request) -> JSON 
```
