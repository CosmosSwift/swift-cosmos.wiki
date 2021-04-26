# StoreKey

``` swift
public class StoreKey: Hashable, CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`, `Hashable`

## Properties

### `name`

``` swift
public let name: String
```

### `description`

``` swift
public var description: String 
```

## Methods

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

## Operators

### `==`

``` swift
public static func == (lhs: StoreKey, rhs: StoreKey) -> Bool 
```
