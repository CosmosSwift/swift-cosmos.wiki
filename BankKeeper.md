# BankKeeper

``` swift
public protocol BankKeeper: SendKeeper 
```

## Inheritance

[`SendKeeper`](./SendKeeper)

## Requirements

### delegateCoins(request:​delegatorAddress:​moduleAccountAddress:​amount:​)

``` swift
func delegateCoins(
        request: Request,
        delegatorAddress: AccountAddress,
        moduleAccountAddress: AccountAddress,
        amount: Coins
    ) throws
```

### undelegateCoins(request:​moduleAccountAddress:​delegatorAddress:​amount:​)

``` swift
func undelegateCoins(
        request: Request,
        moduleAccountAddress: AccountAddress,
        delegatorAddress: AccountAddress,
        amount: Coins
    ) throws
```
