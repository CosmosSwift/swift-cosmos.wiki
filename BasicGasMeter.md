# BasicGasMeter

``` swift
public struct BasicGasMeter: GasMeter 
```

## Inheritance

[`GasMeter`](./GasMeter)

## Initializers

### `init(limit:)`

``` swift
public init(limit: Gas) 
```

## Properties

### `limit`

``` swift
public let limit: Gas
```

### `gasConsumed`

``` swift
public var gasConsumed: Gas
```

### `gasConsumedToLimit`

``` swift
public var gasConsumedToLimit: Gas 
```

### `isPastLimit`

``` swift
public var isPastLimit: Bool 
```

### `isOutOfGas`

``` swift
public var isOutOfGas: Bool 
```

## Methods

### `consumeGas(amount:descriptor:)`

``` swift
public mutating func consumeGas(amount: Gas, descriptor: String) throws 
```
