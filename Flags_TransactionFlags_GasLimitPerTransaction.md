# Flags.TransactionFlags.GasLimitPerTransaction

``` swift
public enum GasLimitPerTransaction: CustomStringConvertible, ExpressibleByArgument 
```

## Inheritance

`CustomStringConvertible`, `ExpressibleByArgument`

## Initializers

### `init?(argument:)`

``` swift
public init?(argument: String) 
```

## Enumeration Cases

### `auto`

``` swift
case auto
```

### `limit`

``` swift
case limit(perTransaction: UInt64 = 20000)
```

## Properties

### `description`

``` swift
public var description: String 
```
