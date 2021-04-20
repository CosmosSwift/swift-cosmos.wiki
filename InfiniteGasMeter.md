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
var consumed: Gas
```

### `gasConsumed`

``` swift
var gasConsumed: Gas
```

### `gasConsumedToLimit`

``` swift
var gasConsumedToLimit: Gas
```

### `limit`

``` swift
var limit: Gas
```

### `isPastLimit`

``` swift
var isPastLimit: Bool
```

### `isOutOfGas`

``` swift
var isOutOfGas: Bool
```

## Methods

### `consumeGas(amount:descriptor:)`

``` swift
public mutating func consumeGas(amount: Gas, descriptor: String)
```
