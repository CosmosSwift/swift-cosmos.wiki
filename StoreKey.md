# StoreKey

``` swift
public class StoreKey: Hashable, CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`, `Hashable`

## Properties

### `name`

``` swift
let name: String
```

### `description`

``` swift
var description: String
```

## Methods

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher)
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: StoreKey, rhs: StoreKey) -> Bool
```
