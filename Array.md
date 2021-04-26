# Extensions on Array

## Properties

### `isAllPositive`

``` swift
public var isAllPositive: Bool 
```

### `isValid`

``` swift
public var isValid: Bool 
```

## Methods

### `random(count:)`

``` swift
public static func random(count: Int) -> [Element] 
```

### `random(count:using:)`

``` swift
public static func random<T>(count: Int, using generator: inout T) -> [Element]
        where T: RandomNumberGenerator
```

### `marshalJSON()`

``` swift
public func marshalJSON() throws -> Data 
```

### `isAllGreaterThan(coins:)`

``` swift
public func isAllGreaterThan(coins: Coins) -> Bool 
```

### `+`

``` swift
public static func +(lhs: Coins, rhs: Coins) -> Coins 
```

### `substract(from:this:)`

``` swift
public static func substract(from lhs: Coins, this rhs: Coins) throws -> Coins 
```

### `amountOf(denomination:)`

``` swift
public func amountOf(denomination: String) -> UInt 
```
