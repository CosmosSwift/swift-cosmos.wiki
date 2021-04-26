# Flags.TransactionFlags.AddressOrName

``` swift
public enum AddressOrName: ExpressibleByArgument 
```

## Inheritance

`ExpressibleByArgument`

## Initializers

### `init?(argument:)`

``` swift
public init?(argument: String) 
```

## Enumeration Cases

### `name`

``` swift
case name(String)
```

### `address`

``` swift
case address(AccountAddress)
```
