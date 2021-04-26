# ParameterSetPair

``` swift
public struct ParameterSetPair 
```

## Initializers

### `init(key:value:validatorFunction:)`

``` swift
public init<T: Encodable>(
        key: Data,
        value: T,
        validatorFunction: @escaping ValueValidatorFunction
    ) 
```

## Properties

### `key`

``` swift
public let key: Data
```

### `value`

``` swift
public let value: AnyEncodable
```

### `validatorFunction`

``` swift
public let validatorFunction: ValueValidatorFunction
```
