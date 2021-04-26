# SupplyKeeper

``` swift
public struct SupplyKeeper 
```

## Initializers

### `init(codec:storeKey:accountKeeper:bankKeeper:moduleAccountPermissions:)`

``` swift
public init(
        codec: Codec,
        storeKey: StoreKey,
        accountKeeper: AccountKeeper,
        bankKeeper: BankKeeper,
        moduleAccountPermissions: [String: [String]]
    ) 
```

## Methods

### `moduleAccount(request:moduleName:)`

``` swift
public func moduleAccount(request: Request, moduleName: String) -> ModuleAccount? 
```

### `setModuleAccount(request:moduleAccount:)`

``` swift
public func setModuleAccount(request: Request, moduleAccount: ModuleAccount) 
```

### `makeQuerier()`

``` swift
public func makeQuerier() -> Querier 
```
