# InfiniteGasMeter

``` swift
public struct InfiniteGasMeter: GasMeter 
```

## Inheritance

[`GasMeter`](./GasMeter)

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `consumed`

``` swift
public var consumed: Gas
```

### `gasConsumed`

``` swift
public var gasConsumed: Gas 
```

### `gasConsumedToLimit`

``` swift
public var gasConsumedToLimit: Gas 
```

### `limit`

``` swift
public var limit: Gas 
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
public mutating func consumeGas(amount: Gas, descriptor: String) 
```
