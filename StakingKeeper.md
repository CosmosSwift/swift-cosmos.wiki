# StakingKeeper

``` swift
public class StakingKeeper 
```

## Initializers

### `init(codec:key:supplyKeeper:paramstore:)`

``` swift
public init(
        codec: Codec,
        key: StoreKey,
        supplyKeeper: SupplyKeeper,
        paramstore: Subspace
    ) 
```

## Methods

### `setHooks(_:)`

``` swift
@discardableResult
    public func setHooks(_ hooks: StakingHooks) -> StakingKeeper 
```
