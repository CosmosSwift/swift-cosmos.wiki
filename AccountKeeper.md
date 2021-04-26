# AccountKeeper

``` swift
public struct AccountKeeper 
```

## Initializers

### `init(codec:key:paramstore:proto:)`

``` swift
public init(
        codec: Codec,
        key: StoreKey,
        paramstore: Subspace,
        proto: @escaping () -> AccountProtocol
    ) 
```

## Methods

### `makeAccountWithAddress(request:address:)`

``` swift
public func makeAccountWithAddress(request: Request, address: AccountAddress) -> BaseAccount 
```

### `makeAccount(request:account:)`

``` swift
public func makeAccount(request: Request, account: AccountProtocol) -> AccountProtocol 
```

### `account(request:address:)`

``` swift
public func account(request: Request, address: AccountAddress) -> AccountProtocol? 
```

### `allAccounts(request:)`

``` swift
public func allAccounts(request: Request) -> [AccountProtocol] 
```

### `setAccount(request:account:)`

``` swift
public func setAccount<A: AccountProtocol>(request: Request, account: A) 
```

### `iterateAccounts(request:process:)`

``` swift
public func iterateAccounts(request: Request, process: (AccountProtocol) -> Bool) 
```

### `makeQuerier()`

``` swift
public func makeQuerier() -> Querier 
```
