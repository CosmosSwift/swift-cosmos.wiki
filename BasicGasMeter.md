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
let limit: Gas
```

### `gasConsumed`

``` swift
var gasConsumed: Gas
```

### `gasConsumedToLimit`

``` swift
var gasConsumedToLimit: Gas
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
public mutating func consumeGas(amount: Gas, descriptor: String) throws
```
