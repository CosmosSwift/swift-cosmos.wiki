# Coin

``` swift
public struct Coin: Codable 
```

## Inheritance

`Codable`, `Comparable`, `CustomStringConvertible`, `ExpressibleByArgument`

## Initializers

### `init?(argument:)`

``` swift
public init?(argument: String) 
```

### `init(denomination:amount:)`

``` swift
public init(denomination: String, amount: UInt) 
```

### `init(_:)`

``` swift
init(_ coin: Cosmos_Base_V1beta1_Coin) 
```

### `init?(string:)`

``` swift
public init?(string: String) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `denomination`

``` swift
public let denomination: String
```

### `amount`

``` swift
@StringBackedInt
    public var amount: UInt
```

### `isValid`

``` swift
public var isValid: Bool 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

## Operators

### `-`

``` swift
public static func - (lhs: Coin, rhs: Coin) -> Coin 
```

### `+`

``` swift
public static func + (lhs: Coin, rhs: Coin) -> Coin 
```

### `<`

``` swift
public static func < (lhs: Coin, rhs: Coin) -> Bool 
```
