# TransactionResponse

``` swift
public struct TransactionResponse : Codable  
```

## Inheritance

`Codable`

## Initializers

### `init(_:_:_:)`

``` swift
public init(_ result: Tendermint.TransactionResponse, _ transaction: TransactionBytes, _ timestamp: Date) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
