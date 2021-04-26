# AccountAddress

``` swift
public struct AccountAddress: Equatable, Address 
```

## Inheritance

[`Address`](./Address), `Equatable`, `ExpressibleByArgument`

## Initializers

### `init?(argument:)`

``` swift
public init?(argument: String) 
```

### `init(data:)`

``` swift
public init(data: Data = Data()) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

### `init(hexEncoded:)`

``` swift
public init(hexEncoded: String) throws 
```

### `init(bech32Encoded:)`

``` swift
public init(bech32Encoded: String) throws 
```

## Properties

### `data`

``` swift
public let data: Data
```

### `isEmpty`

``` swift
public var isEmpty: Bool 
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

### `equals(_:)`

``` swift
public func equals(_ other: Address) -> Bool 
```

### `marshal()`

``` swift
public func marshal() throws -> Data 
```

### `marshalJSON()`

``` swift
public func marshalJSON() throws -> Data 
```
