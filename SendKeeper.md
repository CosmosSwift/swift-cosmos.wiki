# SendKeeper

``` swift
public protocol SendKeeper: ViewKeeper 
```

## Inheritance

[`ViewKeeper`](./ViewKeeper)

## Requirements

### inputOutputCoins(request:​inputs:​outputs:​)

``` swift
func inputOutputCoins(request: Request, inputs: [Input], outputs: [Output]) throws
```

### sendCoins(request:​fromAddress:​toAddress:​amount:​)

``` swift
func sendCoins(request: Request, fromAddress: AccountAddress, toAddress: AccountAddress, amount: Coins) throws
```

### subtractCoins(request:​address:​amount:​)

``` swift
@discardableResult
    func subtractCoins(request: Request, address: AccountAddress, amount: Coins) throws -> Coins
```

### addCoins(request:​address:​amount:​)

``` swift
@discardableResult
    func addCoins(request: Request, address: AccountAddress, amount: Coins) throws -> Coins
```

### setCoins(request:​address:​amount:​)

``` swift
func setCoins(request: Request, address: AccountAddress, amount: Coins) throws
```

### isSendEnabled(request:​)

``` swift
func isSendEnabled(request: Request) -> Bool
```

### setSendEnabled(request:​enabled:​)

``` swift
func setSendEnabled(request: Request, enabled: Bool)
```

### isBlacklisted(address:​)

``` swift
func isBlacklisted(address: AccountAddress) -> Bool
```
