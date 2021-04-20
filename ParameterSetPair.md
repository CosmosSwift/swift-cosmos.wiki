# ParameterSetPair

``` swift
public struct ParameterSetPair
```

## Initializers

### `init(key:value:validatorFunction:)`

``` swift
public init<T: Encodable>(key: Data, value: T, validatorFunction: @escaping ValueValidatorFunction)
```

## Properties

### `key`

``` swift
let key: Data
```

### `value`

``` swift
let value: AnyEncodable
```

### `validatorFunction`

``` swift
let validatorFunction: ValueValidatorFunction
```
