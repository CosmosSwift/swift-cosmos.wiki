# GenUtilAppModule

``` swift
public final class GenUtilAppModule: GenUtilAppModuleBasic, AppModule 
```

## Inheritance

[`GenUtilAppModuleBasic`](./GenUtilAppModuleBasic), [`AppModule`](./AppModule)

## Initializers

### `init(accountKeeper:stakingKeeper:)`

``` swift
public init(
        accountKeeper: AccountKeeper,
        stakingKeeper: StakingKeeper
//        deliverTx: @escaping DeliverTxFunction
    ) 
```

## Methods

### `initGenesis(request:json:)`

``` swift
public func initGenesis(request: Request, json: JSON) -> [ValidatorUpdate] 
```

### `exportGenesis(request:)`

``` swift
public func exportGenesis(request: Request) -> JSON 
```
