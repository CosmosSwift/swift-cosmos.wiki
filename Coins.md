# Extensions on Coins

## Initializers

### `init(_:)`

``` swift
public init(_ coin: Coin) 
```

### `init(_:)`

``` swift
public init(_ coins: Coins) 
```

### `init?(string:)`

``` swift
public init?(string: String) 
```

## Methods

### `==`

``` swift
public static func == (lhs: Coins, rhs: Coins) -> Bool 
```

### `validate(denomination:)`

``` swift
public static func validate(denomination: String) throws 
```
