# JSON

``` swift
public enum JSON : Codable 
```

## Inheritance

`Codable`, `CustomStringConvertible`

## Initializers

### `init?(_:)`

``` swift
public init?(_ value: Any?) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Enumeration Cases

### `null`

``` swift
case null
```

### `boolean`

``` swift
case boolean(Bool)
```

### `integer`

``` swift
case integer(Int)
```

### `double`

``` swift
case double(Double)
```

### `string`

``` swift
case string(String)
```

### `array`

``` swift
case array([JSON])
```

### `object`

``` swift
case object([String: JSON])
```

## Properties

### `value`

``` swift
public var value: Any? 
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
