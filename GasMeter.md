# GasMeter

``` swift
public protocol GasMeter 
```

## Requirements

### gasConsumed

``` swift
var gasConsumed: Gas 
```

### gasConsumedToLimit

``` swift
var gasConsumedToLimit: Gas 
```

### limit

``` swift
var limit: Gas 
```

### consumeGas(amount:​descriptor:​)

``` swift
mutating func consumeGas(amount: Gas, descriptor: String) throws
```

### isPastLimit

``` swift
var isPastLimit: Bool 
```

### isOutOfGas

``` swift
var isOutOfGas: Bool 
```
